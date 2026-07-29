# Pintos — Project 3: Virtual Memory

KAIST Pintos의 가상 메모리 계층을 구현했습니다. 프로그램이 실행될 때 실행 파일 전체를 메모리에 올리는 대신, **실제로 접근하는 순간에만 페이지를 채워 넣는 구조**로 바꾸는 작업입니다.

크래프톤 정글 12기 9주차 · 2026.05

> **이 저장소는 팀 프로젝트 [`wonu1/pintos`](https://github.com/wonu1/pintos)의 포크입니다.**
> 아래에 정리한 것은 제가 작업한 **Project 3 가상 메모리** 영역입니다 — 커밋 23개, `vm/` 전체와 `userprog/process.c`의 로딩·종료 경로.
> [제 커밋만 보기 →](https://github.com/wonu1/pintos/commits?author=galatea999)

---

## 무엇을 만들었나

`load()`가 실행 파일을 통째로 읽어 물리 메모리에 복사하던 것을, 다음 흐름으로 교체했습니다.

```
load_segment      페이지를 "약속"만 하고 등록 (UNINIT 상태, 물리 메모리 미할당)
      ↓
   page fault     프로그램이 그 주소를 실제로 건드림
      ↓
vm_try_handle_fault  SPT에서 약속을 찾아 유효성 판정
      ↓
 vm_do_claim_page  물리 프레임 확보
      ↓
lazy_load_segment  이제야 파일에서 읽어 채움
```

### 1. 보조 페이지 테이블 (SPT)

가상 주소마다 "이 페이지는 어디서 와야 하는가"를 기억하는 해시 테이블입니다.

조회할 때 힙에 임시 페이지를 만들지 않고 **지역 변수로 검색용 키를 세우는** 방식을 썼습니다. `hash_find`는 `hash_elem`의 주소만 필요하고, 그 안에서 `page_hash`가 `va`만 읽기 때문입니다.

```c
struct page *
spt_find_page (struct supplemental_page_table *spt, void *va) {
    struct page p;                       /* 스택에 세우는 검색용 키 */
    p.va = pg_round_down (va);           /* 페이지 경계로 내림 */
    struct hash_elem *e = hash_find (&spt->hash_table, &p.hash_elem);
    return e != NULL ? hash_entry (e, struct page, hash_elem) : NULL;
}
```

`pg_round_down`이 핵심입니다. 폴트는 페이지 중간 주소에서 나는데 SPT의 키는 페이지 시작 주소라서, 내림을 빼먹으면 멀쩡히 등록된 페이지를 못 찾습니다.

### 2. 지연 초기화 — UNINIT 페이지

`vm_alloc_page_with_initializer`는 페이지를 **UNINIT 타입으로** 만들고, "나중에 이 타입으로 깨어나라"는 초기화 함수를 같이 심어둡니다.

```c
switch (type) {
case VM_FILE:
    uninit_new (page, upage, init, type, aux, file_backed_initializer);
    break;
case VM_ANON:
default:
    uninit_new (page, upage, init, type, aux, anon_initializer);
}
page->writable = writable;
return spt_insert_page (spt, page);
```

파일에서 읽어올 정보(`file_name` · `ofs` · `read_bytes` · `zero_bytes`)는 `struct file_info`에 담아 `aux`로 넘깁니다. 폴트가 났을 때 `lazy_load_segment`가 그걸 받아 파일을 열고 해당 오프셋을 읽습니다.

### 3. 폴트 핸들링

폴트가 났다고 전부 채워주면 안 됩니다. 정당한 접근과 잘못된 접근을 갈라야 합니다.

```c
if (not_present == false)                     return false;  /* 권한 위반 — 페이지는 있는데 못 쓰는 것 */
if (page == NULL) {
    if (addr < f->rsp && addr >= f->rsp - 8)  /* 스택 확장으로 볼 수 있는 범위 */
        { vm_stack_growth (addr); return true; }
    return false;
}
if (write && !page->writable)                 return false;  /* 읽기 전용에 쓰기 */
if (user && is_kernel_vaddr (addr))           return false;  /* 유저가 커널 주소 접근 */
return vm_do_claim_page (page);
```

`not_present`가 false면 페이지 자체는 존재한다는 뜻이므로, 채워줄 게 아니라 권한 문제로 거절해야 합니다. 이 구분을 놓치면 read-only 페이지에 쓰기를 시도해도 통과됩니다.

### 4. fork — SPT 복사

자식 프로세스는 부모의 주소 공간을 물려받아야 합니다. 부모의 SPT를 순회하며 **UNINIT 상태로 다시 만든 뒤**, 부모가 이미 물리 프레임을 갖고 있던 페이지만 즉시 claim해서 내용을 복사합니다.

```c
uninit_new (dst_page, src_page->va, src_page->uninit.init, page_get_type (src_page),
            src_page->uninit.aux, src_page->uninit.page_initializer);
dst_page->writable = src_page->writable;
spt_insert_page (dst, dst_page);

if (src_page->frame != NULL && src_page->frame->kva != NULL) {
    vm_do_claim_page (dst_page);
    memcpy (dst_page->frame->kva, src_page->frame->kva, PGSIZE);
}
```

아직 로드되지 않은 페이지까지 복사하려 들면 지연 로딩의 의미가 없어집니다. 그래서 **약속은 그대로 복제하고, 이미 실현된 것만 실제로 복사**합니다.

### 5. 정리 — destroy 체인

프로세스가 끝날 때 SPT가 붙들고 있던 자원을 놓아야 합니다. 타입마다 해제할 것이 달라서, `hash_clear`의 콜백에서 페이지별 `destroy` 연산으로 넘기는 구조로 만들었습니다.

```c
void supplemental_page_table_kill (struct supplemental_page_table *spt) {
    hash_clear (&spt->hash_table, page_destroy);
}

void page_destroy (struct hash_elem *e, void *aux) {
    struct page *p = hash_entry (e, struct page, hash_elem);
    if (p == NULL) return;
    destroy (p);              /* → uninit_destroy / anon_destroy */
}
```

`uninit_destroy`는 끝내 한 번도 폴트가 안 난 페이지의 `aux`를, `anon_destroy`는 실제로 할당됐던 프레임을 해제합니다. 그리고 `process_exit`에서 이 정리를 호출하도록 연결했습니다.

---

## 구현 범위

| 항목 | 상태 |
|---|---|
| SPT (해시 테이블 기반) | ✅ |
| UNINIT 페이지 · 지연 로딩 | ✅ |
| 페이지 폴트 핸들링 · 유효성 판정 | ✅ |
| 스택 확장 | ✅ |
| `fork` 시 SPT 복사 | ✅ |
| 종료 시 destroy 체인 | ✅ |
| **스왑 인/아웃 · 프레임 교체** | ❌ 미구현 |
| **Copy-on-Write** | ❌ 미구현 |
| **메모리 맵 파일 (`mmap`)** | ❌ 미구현 |

USERPROG 테스트를 통과했고 VM 테스트는 일부까지 진행했습니다.

---

## 알려진 한계

**1. 물리 메모리가 고갈되면 커널이 죽습니다** — `vm_get_frame`

```c
void *new_page_va = palloc_get_page (PAL_USER);
if (new_page_va == NULL) {
    PANIC ("todo");        /* 여기서 스왑 아웃을 했어야 한다 */
}
```

`vm_get_victim`은 아직 `NULL`을 반환하고 `vm_evict_frame`도 비어 있습니다. 유저 풀이 가득 차면 희생 페이지를 골라 스왑 디스크로 내려야 하는데, 그 자리가 `PANIC`으로 남아 있습니다. 시간 배분상 지연 로딩과 fork 정리를 먼저 끝내기로 한 결과입니다.

**2. 스택 확장 판정이 좁습니다** — `vm_try_handle_fault`

`addr >= f->rsp - 8` 조건은 `PUSH` 한 번으로 8바이트 아래를 건드리는 경우만 커버합니다. 컴파일러가 `sub rsp, N`으로 스택을 크게 내린 뒤 그 안쪽을 먼저 접근하면 정당한 확장인데도 거절됩니다. 스택 최대 크기(1MB) 상한 검사도 없습니다.

**3. `lazy_load_segment`가 파일을 이름으로 다시 엽니다**

```c
file = filesys_open (info->file_name);
```

`struct file *`를 넘겨 재사용하지 않고 매 폴트마다 경로로 다시 여는 방식이라, 파일 디스크립터가 누적되고 실행 중 파일이 삭제·교체되면 동작이 달라집니다. 또 `file_read`가 실패했을 때 확보한 프레임을 되돌리는 처리가 TODO로 남아 있습니다.

**4. `spt_remove_page`의 반환 타입이 어긋나 있습니다** — 선언은 `void`인데 본문에서 `return true`를 합니다.

---

## 빌드 · 실행

```bash
cd pintos/vm
make
make check                    # VM 테스트 전체
pintos -- -q run alarm-single # 개별 실행
```

## 내가 손댄 파일

```
pintos/
├── vm/
│   ├── vm.c            # SPT, 프레임 관리, 폴트 핸들링, fork 복사, kill
│   ├── anon.c          # anon_initializer, anon_destroy
│   └── uninit.c        # uninit_initialize, uninit_destroy
├── userprog/
│   └── process.c       # load_segment, lazy_load_segment, setup_stack, process_exit
└── include/
    ├── vm/vm.h
    └── threads/thread.h
```
