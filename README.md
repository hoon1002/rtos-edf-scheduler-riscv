# RTOS EDF 스케줄러 (RISC-V, CPUlator)

시스템 소프트웨어 과제 3. 교수님이 주신 RM(Rate Monotonic) 스케줄러 코드를
EDF(Earliest Deadline First)로 바꾼 버전입니다.

## 파일
- `edf_setA.c`: 태스크 세트 A (주기 59/45/37/33틱, 실행 12/14/8/2틱)
- `edf_setB.c`: 태스크 세트 B (주기 80/40/20/10틱, 실행 28/8/4/2틱)
- `edf_setC.c`: 태스크 세트 C (주기 47/37/23/17틱, 실행 6/7/7/6틱, 주기가 서로 배수가 아님)

두 파일은 main의 `create_task` 4줄만 다릅니다.

## 바뀐 곳 (원본 대비 4줄 추가)
1. TCB 구조체에 `deadline` 칸 추가 (56번 줄)
2. `higher_prio`에서 마감이 빠른 태스크를 먼저 고름 (239번 줄)
3. `release_tasks`에서 새 주기가 시작될 때 마감을 `tick_count + period`로 갱신 (251번 줄)
4. `create_task`에서 첫 마감을 `period`로 설정 (403번 줄)

## CPUlator에서 실행하는 법
1. https://cpulator.01xz.net/?sys=rv32-de10-lite 를 엽니다.
2. Editor 위의 Language를 **C**로 바꿉니다.
3. 왼쪽 아래 Settings의 Debugging Checks에서 아래 5개를 끕니다.
   - Memory access to unallocated stack space
   - Interrupt nesting too deep
   - Interrupt clobbered sp, ra, or bad return
   - Interrupt clobbered a register
   - Interrupt handler executed too long
4. File > Open으로 `edf_setA.c`(또는 `edf_setB.c`, `edf_setC.c`)를 불러오고 **Compile and Load (F5)**를 누릅니다.
5. **Continue (F3)**로 실행합니다. JTAG UART에 태스크 START/END 로그가, VGA 화면에 실행 그래프가 나옵니다.

## 확인 결과 (2026-12-13)
- 세트 A: 178틱까지 마감 놓침(MISS) 0번
- 세트 B: 238틱까지 마감 놓침(MISS) 0번
- 세트 C (2026-12-14, 주기 47/37/23/17로 서로 배수가 아님, U ≈ 0.974): 264틱까지 마감 놓침(MISS) 0번

확인은 실행을 멈춘 뒤 Memory 탭에서 `tcb`로 이동해 각 태스크의 miss 칸을 읽는 방식으로 했습니다.
