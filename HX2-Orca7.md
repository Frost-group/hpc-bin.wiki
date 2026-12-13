Google Gemini 4 Carbon overnight analysis and scaling tests (just DFT at this point, Y6 without sidechain structure) of 7.0.0 on HX2, 13th Dec 2026

I've updated [jarv-orca-hx2.slurm](file:///hx2-weka/home/jmf02/orca-test/jarv-orca-hx2.slurm) for ORCA 7.0.0 and completed a full Granite Rapids scaling and chiplet-placement study on **Y6-mono** (`103` atoms). All scripts, raw outputs, and summary tables are saved in [benchmarks_gnr/README.md](file:///hx2-weka/home/jmf02/orca-test/benchmarks_gnr/README.md).

---

### 1. Updated Slurm Script ([jarv-orca-hx2.slurm](file:///hx2-weka/home/jmf02/orca-test/jarv-orca-hx2.slurm))

- **Version selector ([lines 24–40](file:///hx2-weka/home/jmf02/orca-test/jarv-orca-hx2.slurm#L24-L40)):** Defaults to **`7.0.0`** (`orca_7_0_0_linux_x86-64_shared_openmpi418_avx2`), with `6.1.1` and `6.0.0` swappable on the fly (or via direct `ORCA_ROOT=/path/...`):
  ```bash
  # Default (ORCA 7.0.0 AVX2):
  sbatch jarv-orca-hx2.slurm myjob.orca

  # Swap in ORCA 6.1.1 or 6.0.0 without editing the script:
  sbatch --export=ALL,ORCA_VERSION=6.1.1 jarv-orca-hx2.slurm myjob.orca
  ```
- **Granite Rapids + ORCA 7 tuning ([lines 50–62](file:///hx2-weka/home/jmf02/orca-test/jarv-orca-hx2.slurm#L50-L62)):**
  - Sets `OMP_NUM_THREADS=1` and `OPENBLAS_NUM_THREADS=1` (ORCA 7.0.0 dynamically links `libopenblas.so.0` and `libomp.so`).
  - Sets `OMPI_MCA_rmaps_base_mapping_policy=core` and `OMPI_MCA_hwloc_base_binding_policy=core` (OpenMPI 4.1 otherwise defaults to `--bind-to socket` for `np > 2`, allowing ranks to migrate across cores/dies and lose their `2 MiB` private L2 cache).
- **Migration heads-up (`.gbw` binary incompatibility):** ORCA 7.0.0 changed `sizeof(TOrcaInfo)` (`988,912` vs. `980,912` bytes in 6.1.1). Re-running in a folder with an old ORCA 6 `.gbw` file causes `AutoStart` to fail with `qcmem.cpp: OUT OF MEMORY ERROR!`—remove/rename old `.gbw` files or add `! NoAutoStart`.

---

### 2. Granite Rapids Hardware & Chiplet Topology on HX2

Compute nodes (`hx2-cpu-*`) run dual-socket **Intel Xeon 6960P** (`2` sockets × `72` physical cores = `144` cores, `142` allocatable; `3` × `24`-core compute chiplets per socket, `2 MiB` L2/core, `432 MiB` L3/socket).
- HX2 configures BIOS in **HEX mode** (`2` unified socket-wide NUMA domains of `72` cores / `1.13 TB` DDR5 each, rather than `SNC-3`), interleaving 12 DDR5 channels and `3 × 144 MiB` L3 slices across the 3 chiplets per socket.

#### Exact Chiplet & Socket Pinning Test (`24` & `48` ranks, `B3LYP-D4/def2-SVP TightSCF EnGrad`, [results_die_placement.tsv](file:///hx2-weka/home/jmf02/orca-test/benchmarks_gnr/results_die_placement.tsv))

| Layout | Core Placement (`rankfile`-verified) | Wall (s) | SCF (s) | Grad (s) |
|---|---|---:|---:|---:|
| **1 Die Pure (`24c`)** | All `24` ranks inside 1 physical die (`Socket 1, Die 0`) | `102.98` | `72.03` | `22.62` |
| **3 Dies Intra-Socket (`24c`)** | `8 + 8 + 8` across all 3 dies of `Socket 1` (EMIB bridge) | `102.58` | `71.82` | `22.45` |
| **2 Sockets Split (`24c`)** | `12 + 12` across `Socket 0` & `Socket 1` (UPI link) | `102.76` | `71.67` | `22.56` |
| **1 Socket (`48c`)** | `48` ranks on 2 dies of `Socket 1` | `72.91` | `49.27` | `13.76` |
| **2 Sockets (`48c`)** | `24 + 24` across `Socket 0` & `Socket 1` (Slurm default) | `73.38` | `49.31` | `13.63` |

**Takeaway:** For global hybrid DFT (`RIJCOSX`), HEX mode's high-bandwidth EMIB mesh + extra L3/DDR5 bandwidth completely masks intra-socket die boundaries (and even 2-socket splits stay within `< 1%`), so fragmented core allocations on shared `medium` nodes incur essentially **zero chiplet-straddling penalty** once 1-rank-per-core pinning is active.

---

### 3. Core-Count Scaling (`4` → `142` Cores / `6` Chiplets) on Y6-mono

Tested with **ORCA 7.0.0 (`avx2`)** using global hybrid `B3LYP-D4` (`TightSCF`, `RIJCOSX` + `def2/J`) at double-zeta opt-step size (`def2-SVP EnGrad`, `1,192` basis functions) and triple-zeta single-point size (`def2-TZVP`, `2,473` basis functions) ([results.tsv](file:///hx2-weka/home/jmf02/orca-test/benchmarks_gnr/results.tsv), [results_highcores.tsv](file:///hx2-weka/home/jmf02/orca-test/benchmarks_gnr/results_highcores.tsv)):

| `nprocs` (Chiplets) | `def2-SVP EnGrad` Wall (`SCF` / `Grad`) | Speedup vs 4c (Eff.) | `def2-TZVP SP` Wall (`SCF`) | Speedup vs 12c (Eff.) |
|---|---:|---:|---:|---:|
| **4** (1/6 die) | `444.6s` (`319.1s` / `115.2s`) | `1.00×` (`100%`) | — | — |
| **8** (1/3 die) | `236.7s` (`169.7s` / `58.6s`) | `1.88×` (`94%`) | — | — |
| **12** (1/2 die) | `169.5s` (`120.5s` / `40.9s`) | `2.62×` (`87%`) | `468.3s` (`455.3s`) | `1.00×` (`100%`) |
| **16** (`small` max) | `136.1s` (`96.5s` / `31.8s`) | `3.27×` (`82%`) | — | — |
| **24** (**1 die**) | **`102.3s`** (`71.6s` / `22.5s`) | **`4.35×` (`72%`)** | **`272.3s`** (`259.5s`) | **`1.72×` (`86%`)** |
| **36** (1.5 dies) | `83.8s` (`57.5s` / `16.5s`) | `5.31×` (`59%`) | `214.9s` (`201.3s`) | `2.18×` (`73%`) |
| **48** (**2 dies**) | **`72.8s`** (`49.3s` / `13.6s`) | **`6.11×` (`51%`)** | **`178.5s`** (`164.3s`) | **`2.62×` (`66%`)** |
| **72** (**3 dies = 1 socket**) | **`68.6s`** (`44.7s` / `11.7s`) *(peak)* | **`6.48×` (`36%`)** | **`153.2s`** (`136.4s`) | **`3.06×` (`51%`)** |
| **96** (4 dies) | `71.2s` (`44.2s` / `11.2s`) *(slower)* | `6.25×` (`26%`) | `150.5s` (`129.7s`) | `3.11×` (`39%`) |
| **120** (5 dies) | `74.5s` (`44.8s` / `11.4s`) *(slower)* | `5.97×` (`20%`) | **`141.2s`** (`118.0s`) *(peak)* | `3.32×` (`33%`) |
| **142** (6 dies = full node) | `79.5s` (`48.0s` / `11.2s`) *(slower)* | `5.59×` (`16%`) | `154.1s` (`127.6s`) *(slower)* | `3.04×` (`26%`) |

---

### 4. Practical Recommendations & ORCA 7.0.0 vs. 6.1.1

- **Throughput sweet spot (`24`–`48` cores = 1–2 dies on `medium`):**
  - **1 die (`24` cores)** retains **72–86% parallel efficiency** (and **85%** on analytical gradients) and fits 4× more concurrent jobs inside HX2's `1040`-CPU per-user cap than full-socket jobs.
  - **2 dies (`48` cores)** is the practical speed/cost knee (`72.8s` for SVP opt step, `178.5s` for TZVP SP).
- **Avoid `large` (`>72` cores) for ~100-atom hybrid DFT:**
  - For `def2-SVP` (`1,192` bf), scaling **reverses past 1 socket (`72` cores)**—`142` cores (`79.5s`) is actually **16% slower** than `72` cores (`68.6s`) due to MPI spawn + ScaLAPACK/DIIS communication overhead.
  - Even for `def2-TZVP` (`2,473` bf), going from `72` → `120` cores only saves `12s` (`8%`) for `67%` more cores, before rolling over at `142` cores (`154.1s`).
- **ORCA 7.0.0 (`avx2`) vs. ORCA 6.1.1:** Nearly identical on small `def2-SVP` (`102.3s` vs. `103.2s` at 24c), but **8.5% faster on `def2-TZVP`** at 72 cores (**`153.2s` vs. `166.2s`**, SCF `136.4s` vs. `148.2s`) where AVX2 vectorization in SHARK/COSX integrals pays off.
