# MIPS Toy SSD FTL

MIPS 어셈블리어로 구현한 SSD **FTL(Flash Translation Layer)** 시뮬레이터입니다.
LBA→PBA 매핑, out-of-place write, block 단위 GC와 VALID page migration이 실제로 어떻게 움직이는지 MARS에서 단계별로 확인할 수 있습니다.

MIPS 어셈블리를 익히면서 SSD 내부에서 FTL이 하는 일을 직접 구현해 보려고 고른 주제입니다.

`MIPS32` · `MARS 4.5`

![FTL 동작 개요](docs/ftl_overview.png)

> **Run demo(메뉴 8) 시나리오**
> 1. LBA 2, LBA 1에 처음 씁니다.
> 2. LBA 2를 덮어쓰면 PBA 0이 INVALID가 됩니다.
> 3. GC가 block 0을 victim으로 골라 VALID page(LBA 1)를 PBA 3으로 옮깁니다.
> 4. block 0을 erase합니다.
>
> migration 뒤에도 LBA 1은 mapping table을 통해 같은 data를 읽습니다.

## 한눈에 보기

| 항목 | 내용 |
|---|---|
| 주소 공간 | LBA 4개(0–3) · PBA 8개(0–7) · block 4개(block당 PBA 2개) |
| page 상태 | `FREE(0)` · `VALID(1)` · `INVALID(2)` |
| Write | 항상 새 FREE PBA에 쓰고 기존 PBA는 INVALID로 바꿉니다(out-of-place update). FREE PBA가 없으면 기존 mapping을 유지한 채 실패합니다. |
| Read | 전체 PBA를 뒤지지 않고 mapping table(`lba_map`)만 조회합니다. |
| GC | INVALID page가 가장 많은 block(victim)을 고릅니다. 그 안의 VALID page를 다른 block의 FREE page로 옮겨 mapping을 갱신한 뒤, block 전체를 erase합니다. |
| Trace | `WRITE` · `READ` · `MIGRATE` · `GC` · `RESET` 이벤트를 순서대로 기록합니다. |

## 실행 방법

1. [MARS 4.5](https://dpetersanderson.github.io/)를 실행합니다(Java 필요).
2. `toy_ftl.asm`을 열고 **Assemble(F3)** → **Run(F5)** 을 누릅니다.
3. Run I/O 창에 메뉴 번호를 입력합니다. 전체 흐름은 `8. Run demo`로 한 번에 볼 수 있습니다.

```
=== SSD FTL Simulator ===
 1. Write request
 2. Read request
 3. Show mapping table
 4. Show physical pages
 5. Show statistics
 6. Show trace log
 7. Show full status
 8. Run demo
 9. Reset SSD
10. Run GC
 0. Exit
```

## 실행 예시

아래 명령을 차례로 입력했을 때의 출력입니다.

1. `Write LBA 2 = 100`
2. `Read LBA 2`
3. `Write LBA 1 = 200`
4. `Write LBA 2 = 500`
5. `Run GC`
6. `Read LBA 1`

```
[GC] Scanning blocks...
[GC] Victim block: 0
[GC] Move valid page PBA 1 -> PBA 3
[GC] Erase block 0 -> FREE pages
[GC] Freed page count: 1
[GC] Done

[Trace Log]
0 | WRITE | LBA 2 | PBA 0 | DATA 100
1 | READ  | LBA 2 | PBA 0 | DATA 100
2 | WRITE | LBA 1 | PBA 1 | DATA 200
3 | WRITE | LBA 2 | PBA 2 | DATA 500       ← PBA 0은 INVALID
4 | MIGRATE | LBA 1 | PBA 1 -> PBA 3       ← 다른 block으로 이동
5 | GC    | Freed pages: 1
6 | READ  | LBA 1 | PBA 3 | DATA 200       ← migration 후에도 같은 data
```

## 구조

```mermaid
flowchart TD
    main["main.asm<br/>메뉴 루프"] --> cmd["command.asm<br/>메뉴 → 기능 연결"]
    cmd --> core
    subgraph core["FTL 핵심 로직"]
        W["ftl_write.asm"]
        R["ftl_read.asm"]
        G["gc.asm"]
    end
    core --> model
    subgraph model["내부 모델"]
        M["ftl_mapping.asm<br/>lba_map"]
        N["nand_model.asm<br/>pba_state · erase"]
    end
    model --> out
    subgraph out["출력 / 로그"]
        S["status.asm"]
        T["trace.asm"]
    end
```

| 파일 | 역할 |
|---|---|
| `toy_ftl.asm` | MARS에서 바로 실행하는 **합본 파일**(`src/` 모듈을 하나로 합친 것) |
| `src/data.asm` | 상수(`LBA_COUNT`, `PBA_COUNT`, `BLOCK_SIZE`), `lba_map` · `pba_state` · `pba_data` · trace 배열 |
| `src/ftl_write.asm` / `ftl_read.asm` | 입력 검사 → `ftl_write_core` / `ftl_read_core` |
| `src/ftl_mapping.asm` | `get_lba_mapping` · `set_lba_mapping` · `find_lba_by_pba` |
| `src/nand_model.asm` | FREE PBA 탐색(victim block 제외), `erase_block`, page 수 재계산 |
| `src/gc.asm` | victim 선택 → migration 공간 사전 확인 → VALID page 이동 → erase |
| `src/trace.asm` | 이벤트 기록과 trace log 출력 |
| `src/command.asm` · `main.asm` · `demo.asm` · `reset.asm` · `status.asm` · `util.asm` | 메뉴, 데모, 초기화, 상태 출력, syscall 입출력 래퍼 |
| `toy_ftl_readable.c` | 같은 로직을 C로 먼저 설계한 참고 코드 |

## 구현 포인트

- **옮길 자리가 부족하면 GC를 시작하지 않습니다.** victim block의 VALID page 수와 다른 block의 FREE page 수를 먼저 비교합니다. 자리가 모자라면 아무 상태도 바꾸지 않고 멈춥니다.
- **VALID page는 다른 block으로 옮깁니다.** 같은 block 안의 빈 page로 옮기면, 곧이어 그 block을 erase할 때 옮긴 data까지 지워지기 때문입니다.
- **INVALID page 수가 같은 block이 여러 개면 먼저 찾은 block을 victim으로 고릅니다.** 개수가 더 많을 때만 victim을 바꾸기 때문입니다.
- **MIPS로 직접 처리한 부분**
  - 배열 접근은 `base + index × 4`로 주소를 계산한 뒤 load/store합니다.
  - `jal`을 다시 호출하는 함수는 `$ra`를 stack에 저장했다가 복구합니다.
  - 입출력은 syscall을 감싼 `print_string` · `print_int` · `read_int`를 씁니다.

## 범위

FTL의 기본 흐름을 이해하는 데 필요한 기능만 구현했습니다.

- **구현함**: mapping, out-of-place write, page 상태 전이, block GC, migration, trace
- **구현하지 않음**: wear leveling, bad block 관리처럼 실제 SSD에 있는 기능
