# Decision Log: `wavey-rt` Rust vs. Pure-Safe Blood & Hardware / Kernel I/O Fixes (`2026-12-23`)

> **Reference-only branch:** This branch (`evidence/wavey-rt-lab-2026-12-23`) holds the complete chronological decision log, lab report ([`LAB-LOG.md`](LAB-LOG.md)), and all 7 verbatim raw JSON benchmark datasets ([`lab-results/`](lab-results/)) from tonight's dedicated-CPU Linode real-WAN experiments. It is intentionally **excluded** from the proposed merge diffs of PR [`#1`](https://github.com/wavey-ai/blood/pull/1) (`fix/uring-linux68-pbuf-ring`) and PR [`#2`](https://github.com/wavey-ai/blood/pull/2) (`feat/std-udp-batch-mmsg`).

**Scope:** Rewriting the `wavey-rt` real-time 4K media transport protocol in 100% safe, zero-dependency Blood (`v0.0.19`), co-optimizing both Rust and Blood fairly across real intercontinental dedicated-CPU Linodes (`London ↔ Frankfurt ↔ Newark`), isolating kernel I/O gaps from compiler IR gaps, landing two Hardware / Kernel I/O stdlib fixes, and re-benchmarking end-to-end.

**Cloud Testbed & Total Cost:** 3× dedicated bare-CPU Linode AMD EPYC (`g6-dedicated-4`, 4 vCPU / 8 GB RAM, Ubuntu 24.04 `Linux 6.8.0-155-generic`, `0.0%` CPU steal) across London (`gb-lon`), Frankfurt (`eu-central`, `~12.8 ms` RTT), and Newark (`us-east`, `~65–71 ms` RTT). **143 live real-WAN runs** + 5 full 12-case 4K `netsim` sweeps. Total billed cloud cost: **`$0.97`** (`$0.65` for Iterations 0–3 + `$0.32` for Iteration 4; all nodes torn down cleanly).

---

## Chronological Decision Register (`BD-01` → `BD-12`)

### BD-01 — Full Protocol Rewrite in 100% Safe, Zero-Dependency Blood
- **Decision:** Port the full `wavey-rt` protocol (`wire`, `gf256`, `fec`, `pacer`, `rtt`, `crypto`, `session`, `engine`, plus multi-core WAN harness) to Blood using **zero `std.Unsafe`** and **zero third-party packages**, declaring only 5 libc socket symbols (`setsockopt`, `connect`, `send`, `recv`, `recvfrom`) in `wavey-rt-blood/package.blood`.
- **Rationale:** Evaluate Blood honestly under its intended safety and capability model (effect typing, linear `Fd` ownership, `std.simd`, `std.crypto`, `std.tasks.PoolTasks`) rather than bypassing safety with raw pointers.
- **Outcome:** Achieved **100% bit-exact wire and protocol parity** with Rust across >1.2M deterministic 4K `netsim` packets (`pro`, `carq`, `rxm`, `fec_rec`, `tails`, `bad` identical on all 12 cases) and live transatlantic cross-interop (`blood → rust`, `rust → blood`, 4-server fanout, and 32-viewer dual-continent swarm under 3% loss — `0` bad frames, `0` bad stamps).

### BD-02 — Fair Co-Optimization Rule (No Sandbagging Either Language)
- **Decision:** Every algorithmic or I/O win discovered while profiling either side must be implemented on **both** Rust (`RUSTFLAGS="-C target-cpu=native"`, ThinLTO, `opt-level = 3`, `unsafe` AVX2 + `recvmmsg`/`sendmmsg` + GSO) and Blood (`--release --opt 3 --lto thin`), then re-measured interleaved back-to-back on dedicated bare-CPU hosts.
- **Rationale:** Ensures differences reflect real language/runtime/stdlib boundaries rather than unequal engineering effort.
- **Outcome:** Both Rust and Blood improved substantially across Iterations 0 → 3.

### BD-03 — Iteration 0–1 Discovery: Monolithic 48 MiB Slabs Caused Page-Fault Storms in Both Languages
- **Evidence:** [`results-iter0-baseline.json`](lab-results/results-iter0-baseline.json), [`results-iter1-slabs-avx2.json`](lab-results/results-iter1-slabs-avx2.json)
- **Discovery:** Porting monolithic 48 MiB contiguous slabs to Rust actually slowed Rust `netsim` from `1,518 → 2,325 ms`. Linux `perf record` exposed >15% kernel `asm_exc_page_fault` + `clear_page_erms` overhead on **both** Rust and Blood.
- **Decision:** Replace monolithic slabs with **recycled 64-slot (`92 KiB`) chunk pools (`SlabRing`)** in **both** Rust and Blood, and add O(1) `holes_max_key` fast path + fix Blood `expire_head`/`emit_feedback` `BTreeMap` churn.
- **Outcome (Iter 2):** Single-stream RSS dropped **-81%** (`~50 → 8–10 MB`); EPYC 12-case `netsim` dropped to Rust `1,272 / 732 ms` and **Blood `1,241 / 830 ms` (`2.80×` faster than Iter 0)** — beating Rust on wall time.

### BD-04 — Iteration 2: Connected UDP, Linux `UDP_SEGMENT` GSO, and `ifb0` RX Loss Methodology
- **Evidence:** [`results-iter2-chunked-conn-gso.json`](lab-results/results-iter2-chunked-conn-gso.json)
- **Discovery:** Applying `tc netem` loss on TX egress drops unsegmented Linux `UDP_SEGMENT` GSO super-skbs as 16–44 packet bursts instead of independent datagram drops.
- **Decision:** Add connected UDP (`sk_dst_cache`), 32 MiB socket buffers, and Linux `UDP_SEGMENT` GSO to **both** Rust and Blood; for all GSO loss tests (Suite 6 `RxIfb` and Suites 7–8), apply `tc netem` strictly on **RX ingress via `ifb0`** so the sender NIC segments GSO frames before independent packet loss occurs.
- **Outcome:** With GSO enabled (`320M` 4K mezzanine), 100% safe Blood matched or swept Rust (`600 / 750 ms` vs `700 / 860 ms` in Iter 2) at lower single-stream RSS.

### BD-05 — Iteration 3: Idiomatic Passes, High-Concurrency Contended Swarms (16–128 Streams), and `VmHWM` Peak RSS Fix
- **Evidence:** [`results-iter3-idiomatic-contended.json`](lab-results/results-iter3-idiomatic-contended.json), [`results-iter3-extreme-stress.json`](lab-results/results-iter3-extreme-stress.json)
- **Decision:**
  - **Rust:** Compile-time `#[cfg(target_feature = "avx2")]` + 64B/iter GF(256) unroll, single-pass RX `SessionCrypto::decrypt_into` directly into `rcv_slab`, zero-rewrite `LinuxBatchRx`, 4-core `std::thread::scope` cross-stream GSO/`sendmmsg`.
  - **Blood:** `@overflow(wrap)` on hot leaf loops, pre-sliced `encode_repair_chunks` (removing 67 bounds traps exposed by `blood profile --static`), `@cold` slow paths, 4-core `std.tasks.PoolTasks` `par_map` cross-stream GSO.
  - **RSS parity fix:** Fixed Rust's `rss_mb()` to read `/proc/self/status` `VmHWM:` (matching Blood's `getrusage` peak RSS) after noticing Suite 7 Rust read `VmRSS` post-drop (`3.2 MB`).
- **Outcome:** Both Rust and Blood delivered `100.0%` (`0` bad frames) up to **128 concurrent encrypted streams @ `530 Mbps`** across 2 continents. On AMD EPYC `perf record`, Blood's 100% safe auto-vectorized GF(256) (`2.30%`) actually used less CPU than Rust's hand-written `unsafe` AVX2 (`2.63%`). However, stock Blood `v0.0.19` still trailed Rust by **`+28.5%` total (`+40.3%` TX / `+16.1%` RX)** on non-GSO paths (`+7.5%` across all 18 paired WAN cases) and showed `7.95 ms` p99 tail jitter on 32-contrib 5% loss.

### BD-06 — Categorize Remaining Gaps Cleanly: Hardware / Kernel I/O Fixes vs. Compiler / IR Fixes
- **Decision:** Separate engineering follow-ups strictly into two tracks rather than bundling compiler internals with OS bindings:
  - **Track A — Hardware / Kernel I/O Fixes (stdlib only, builds in ~10 s via `blood build --std-store`):**
    1. Fix `std.sys.Uring.open` returning `None` (`EINVAL`) on Ubuntu 24.04 Linux `6.8.0-155`.
    2. Add a 100% safe `std.os.UdpBatch` (`sendmmsg`/`recvmmsg`) API to eliminate the non-GSO per-packet syscall tax and RX burst-drain jitter without requiring `std.Unsafe` or extra caller FFI symbols.
  - **Track B — Compiler / IR Fixes (tracked separately, NOT modified in our stdlib PRs):**
    1. `@overflow(wrap)` block expansion (`compiler/cfg/expand_cfg/splice.blood:668`, `x_same_overflow`) — `BirFunction` stores a single function-level overflow mode rather than per-op semantics; tracked upstream (`#366`, `#670`, `#1044`, `#1047`).
    2. `Vec<linear Fd>` indexing inside `try` blocks (`compiler/prove/verify_bir_own.blood`, `FillOccupied`).
- **Rationale:** Upstream `anomalyco/blood` explicitly states *"We're not taking outside pull requests; bug reports and ideas are welcome in issues."* Forking under `wavey-ai/blood` with one clean stdlib branch per Hardware / Kernel I/O fix + an integration branch + matching upstream bug reports keeps each change reviewable, isolated, and directly testable.

### BD-07 — Hardware / Kernel I/O Fix #1: Live Root-Cause & `IORING_OP_PROVIDE_BUFFERS` Fallback (`wavey-ai/blood#1`, `anomalyco/blood#1131`)
- **Branch / Commit:** `fix/uring-linux68-pbuf-ring` (`c74ce51`)
- **Live Root Cause on `lon-tx` (`Ubuntu 24.04, Linux 6.8.0-155-generic x86_64`, `kernel.io_uring_disabled = 0`, `Seccomp = 0`):**
  - Confirmed even pure C and official `liburing` (`io_uring_setup_buf_ring`) fail with `-22 (EINVAL)` on `io_uring_register(fd, IORING_REGISTER_PBUF_RING, ...)` for **both** user-allocated (`flags = 0`) and kernel-allocated (`IOU_PBUF_RING_MMAP`) rings across all `ring_entries` (`1..1024`).
  - Meanwhile, `IORING_REGISTER_PROBE` (`op = 8`) reports `IORING_OP_PROVIDE_BUFFERS` (`op = 31`) supported, and classic `IORING_OP_PROVIDE_BUFFERS` + `IORING_RECV_MULTISHOT` + `IOSQE_CQE_SKIP_SUCCESS` works natively on UDP sockets.
  - Because `std/sys/uring_tests.blood` returns early when `!ut_uring_available()`, the breakage was silently skipped on affected runners.
- **Design Decision (preserving 100% of existing `uring_tests` assertions unmodified):**
  - Rejected submitting an `IORING_OP_PROVIDE_BUFFERS` SQE eagerly inside `Uring.open()` because fresh-ring tests assert `sq_head == sq_tail == 0` and `has_submitted == false`.
  - Instead: probe via `IORING_REGISTER_PROBE` (0 SQEs consumed), lazily enqueue the initial 128 × 16 KiB pool via `IOSQE_IO_LINK | IOSQE_CQE_SKIP_SUCCESS` on the first `push_recv_mshot`, track `internal_sq_pending` so caller-visible `sq_pending_count()` stays exact, and coalesce recycled buffers in `publish_pbuf`.
- **Verification:** **`16/16` passed** on macOS arm64 AND **`16/16` passed live on Ubuntu 24.04 `Linux 6.8.0-155-generic`** (`blood test std/sys/uring_tests.blood`, zero edits to existing assertions, plus a new 200-datagram multishot UDP recv + buffer-recycling wraparound regression test).

### BD-08 — Hardware / Kernel I/O Fix #2: Safe `std.os.UdpBatch` (`sendmmsg`/`recvmmsg`) (`wavey-ai/blood#2`, `anomalyco/blood#1132`)
- **Branch / Commit:** `feat/std-udp-batch-mmsg` (`7c60436`)
- **Design Decision:** Encapsulate Linux `struct mmsghdr` (64 B) / `struct iovec` / `sockaddr_storage` privately inside `std/os/net.blood` (`NetMmsgSys`), exposing a reusable, 100% safe, zero-`Unsafe` `std.os.UdpBatch` with:
  - Zero-rewrite RX fast path (only resets `0..last_rx` lengths/flags between calls; sets `msg_name = NULL` when connected).
  - Portable non-blocking POSIX fallback on macOS (tested with explicit `SO_RCVBUF`/`SO_SNDBUF` + brief `poll(20ms)` drain to account for Darwin `netisr` async loopback delivery).
  - **Zero new FFI symbols** required in caller `package.blood` (still just the original 5 symbols).
- **Verification:** Passed on macOS arm64 and live Ubuntu 24.04 `Linux 6.8.0-155-generic` (`blood test -k UdpBatch std/os/net_tests.blood`), confirmed under `strace` executing single-syscall `sendmmsg(4, ..., 20, MSG_DONTWAIT|MSG_NOSIGNAL) = 20` and `recvmmsg(3, ..., 64, MSG_DONTWAIT, NULL) = 20`.

### BD-09 — Integration Branch & Iteration 4 Full Real-WAN Re-Test (`integration/wavey-rt-lab`, `dd1d60d`)
- **Evidence:** [`results-iter4-hw-fixes.json`](lab-results/results-iter4-hw-fixes.json), [`results-iter4-hw-fixes-extreme.json`](lab-results/results-iter4-hw-fixes-extreme.json)
- **Decision:** Merge both Hardware / Kernel I/O PR branches into `wavey-ai/blood@integration/wavey-rt-lab`, seal `/opt/wrt/std-store` via `blood build --std-store`, wire `wavey-rt-blood/wan_lab.blood` TX/RX/relay/swarm loops to `std.os.UdpBatch`, and re-run all Suites 0–8 (40 live WAN cases + 12-case EPYC `netsim`) interleaved against Rust on a fresh 3-node dedicated Linode lab.
- **Measured Before → After Results (Iter 3 Stock `v0.0.19` → Iter 4 Patched `wavey-ai/blood`, 18 paired WAN cases):**
  - **Non-GSO Single / Relay / 4-Fanout (`n=8`):** TX **`+40.3% → +3.3%`** (**12× smaller gap**), pure RX **`+16.1% → +8.7%`**, Total **`+28.5% → +8.5%`** (**3.4× smaller gap**).
  - **Single-Stream `UDP_SEGMENT` GSO (`n=3`):** Flipped from **`+5.0%` → `-3.2%`** (patched Blood beats Rust overall: `-1.3%` TX, `-5.0%` RX; `320M` 4K `640/640` vs `700/790 ms`).
  - **Contended 16-Contributor No-GSO (`7B`, 4 cores, 3% loss):** Flipped from **`+0.3%` → `-5.5%`** (patched Blood sweeps Rust TX `1,270` vs `1,300 ms` & RX `1,640` vs `1,780 ms`).
  - **Dual-Continent 32-Contributor 5% Loss (`8A`, `362 Mbps`):** Safe `recvmmsg(64)` slashed Blood's p99 jitter **`6.7×` (`7.95 ms → 1.19 ms`** vs Rust `0.96 ms`) while beating Rust RX (`6,900` vs `6,910 ms`, `6,144/6,144 bad=0`).
  - **128 Concurrent Audience Streams (`8C`, `529 Mbps`, 4 cores):** `18,432/18,432` (`bad=0`) — Blood beat Rust on both **p99 (`1.55` vs `1.67 ms`)** and **RX CPU (`3,700` vs `3,710 ms`)**.
  - **All 18 Paired WAN Cases Combined:** Total CPU gap cut nearly in half (**`+7.5% → +4.1%`**; TX `+15.5% → +6.5%`, pure RX `+2.6% → +1.7%`), and Blood reached an exact **9–9 (50/50) split on RX CPU wins** (`4/18 → 9/18`) and **9–9 on p99 wins**.

### BD-10 — Production Recommendation (Rust Remains Production Stack)
- **Decision:** Keep Rust (`wavey-rt`) as the sole production transport implementation; keep `wavey-rt-blood` on the experimental `blood` branch (documenting `BLOOD_STD_STORE` build steps until upstream merges `#1131`/`#1132`).
- **Rationale:**
  1. **Hard blocker:** Blood `v0.0.19` is pre-alpha and `std.crypto` / `std.hash` BLAKE3 are explicitly **unaudited**.
  2. **Remaining performance / memory deltas:** Even after the Hardware / Kernel I/O fixes, Rust retains a `-4.1%` aggregate CPU edge (mainly multi-core GSO TX `+10.9%` and 2-hop relay middle hop `900` vs `1,250 ms`), tighter p99 on 64-audience 5% loss (`1.00` vs `2.98 ms`), and `-12–18%` lower peak `VmHWM` RSS at 32–128 concurrent streams (`180.9/100.2 MB` vs `214.3/115.8 MB` at 128 streams).

### BD-11 — Separate Reference-Only Evidence Branch for PRs
- **Decision:** Store this decision log, [`LAB-LOG.md`](LAB-LOG.md), and all 7 verbatim JSON datasets on dedicated reference branch `evidence/wavey-rt-lab-2026-12-23` in `wavey-ai/blood` (Markdown + JSON only; zero `.html`) and link to it from PRs `#1` and `#2` (and upstream issues `#1131` and `#1132`) without adding benchmark artifacts to either proposed merge diff.
- **Rationale:** Keeps PR diffs surgical and reviewable (`std/sys/uring*` only in `#1`; `std/os/net*` only in `#2`) while preserving full, immutable empirical provenance for reviewers.

### BD-12 — Independent Audit: `UdpBatch` Reuse Bugfix, `uring` Indent, C Reproducer & Noise Discipline
- **Review findings addressed (`wavey-ai/blood@dev` commit `23c0bb6`):**
  1. **`UdpBatch` Linux send-then-recv reuse bug:** `send_connected` and `send_to_all` shrank `iov_len` (and cleared `msg_name` in `send_connected`) on slots `0..n` without updating `b.last_rx`, so reusing one `UdpBatch` to send then receive would silently truncate incoming datagrams on slots `last_rx..n` and break `peer()` on unconnected sockets. Fixed by updating `if n > b.last_rx { b.last_rx = n }` before `sendmmsg` in both send methods (and resetting `b.last_rx = 0` after the `recv` reset loop), plus adding same-batch `send_connected -> recv(false)` and `send_to_all -> recv(false)` regression tests in `std/os/net_tests.blood`. (Did not affect our lab runs because `wan_lab.blood` used separate RX and TX batches.)
  2. **`std/sys/uring.blood` whitespace:** Fixed 4-space mis-indentation on `let reg_ok`.
  3. **Precision on `#1131`:** Narrowed wording from generic "Linux 6.8" to **Ubuntu 24.04's `6.8.0-155-generic` kernel**, clarified `15 existing + 1 new = 16/16` `uring_tests`, and attached the exact `liburing` C reproducer + verbatim `EINVAL` output.
  4. **Statistical discipline on `#1132`:** Separated the rock-solid **9/9 monotonic non-GSO TX drop (`+40.3% → +3.3%`, 13–66 pts on every case; plus 6/6 1-hop non-GSO RX drops of 11–26 pts)** from single-run session-to-session noise (unchanged Rust shifted `-4.1%` mean / `4.9%` stdev across separate Iter 3 vs Iter 4 sessions; multi-core GSO drifted `+1.6% → +4.4%`; single-stream GSO `-3.2%` was carried by 1 of 3 cases with 1 dropped frame; `8A` p99 was 1 run where Rust also shifted `2.22 → 0.96 ms`).
  5. **JSON metadata note:** Kept `results-iter4-hw-fixes-extreme.json` verbatim; documented that its internal `"tag"` string still reads `"iter3-extreme-stress"` from the script template while its timestamp and node IPs (`172.236.22.11`) are Iteration 4.
