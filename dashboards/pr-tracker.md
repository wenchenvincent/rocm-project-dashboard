# PR Tracker

All tracked PRs across projects, grouped by project.

## pytorch (Upstream Watch)
Repo: `pytorch/pytorch` | Last collected: 2026-12-13T23:16:51Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#205964](https://github.com/pytorch/pytorch/pull/205964) | [inductor] enable dual_index_dtype_kernels by default | @laithsakka | open | 2026-11-21 | 2026-12-13 |
| [#198436](https://github.com/pytorch/pytorch/pull/198436) | [Testcase Refactoring] Declare TestStaticTritonLauncherUnit ... | @gavinwang269 | open | 2026-09-24 | 2026-12-13 |
| [#207394](https://github.com/pytorch/pytorch/pull/207394) | [ROCm][inductor] Split wide short reductions out of shared-c... | @haowu14 | open | 2026-12-01 | 2026-12-13 |
| [#208204](https://github.com/pytorch/pytorch/pull/208204) | [inductor][rocm] Share the static launcher's static-LDS chec... | @haowu14 | open | 2026-12-05 | 2026-12-13 |
| [#209432](https://github.com/pytorch/pytorch/pull/209432) | [ROCm][inductor] Add 1- and 2-wave pointwise and short-row r... | @haowu14 | open | 2026-12-13 | 2026-12-13 |
| [#207382](https://github.com/pytorch/pytorch/pull/207382) | [ROCm][inductor] Divide by a per-row reciprocal on gfx1250 | @haowu14 | open | 2026-12-01 | 2026-12-13 |
| [#209431](https://github.com/pytorch/pytorch/pull/209431) | [ROCm][inductor] Offer 1- and 2-wave persistent reduction co... | @haowu14 | open | 2026-12-13 | 2026-12-13 |
| [#209273](https://github.com/pytorch/pytorch/pull/209273) | [Kineto] Parse GpuInfo deviceProperties and emit device chai... | @dreveman | open | 2026-12-11 | 2026-12-13 |
| [#209275](https://github.com/pytorch/pytorch/pull/209275) | [Kineto] Add GPU kernel launch metadata visitor and compute ... | @dreveman | open | 2026-12-11 | 2026-12-13 |
| [#196733](https://github.com/pytorch/pytorch/pull/196733) | [docs] CUDA generator output depends on the device's SM coun... | @iamgahr | open | 2026-09-11 | 2026-12-13 |
| [#209276](https://github.com/pytorch/pytorch/pull/209276) | [Kineto] Add GPU render-stage, logical-queue, annotation, an... | @dreveman | open | 2026-12-11 | 2026-12-13 |
| [#209355](https://github.com/pytorch/pytorch/pull/209355) | Use warp-shuffle scan in CUDA cummax/cummin innermost-dim ke... | @djsaunde | open | 2026-12-12 | 2026-12-13 |
| [#115316](https://github.com/pytorch/pytorch/pull/115316) | Automated submodule update: FBGEMM | @facebook-github-bot | open | 2023-12-07 | 2026-12-13 |
| [#204974](https://github.com/pytorch/pytorch/pull/204974) | Add MXFP8 TokenSwitch transport | @crcrpar | open | 2026-11-15 | 2026-12-13 |
| [#209363](https://github.com/pytorch/pytorch/pull/209363) | [quack] Re-vendor QuACK v0.6.5 to add the SM120 PDL wait | @AndreasBis | open | 2026-12-12 | 2026-12-13 |
| [#208695](https://github.com/pytorch/pytorch/pull/208695) | [Inductor][XPU] Optimize triton.native_matmul with Xe2 heuri... | @chunhuanMeng | draft | 2026-12-09 | 2026-12-13 |
| [#200611](https://github.com/pytorch/pytorch/pull/200611) | Add Event IPC support on OpenReg | @guangyey | draft | 2026-10-12 | 2026-12-13 |
| [#209312](https://github.com/pytorch/pytorch/pull/209312) | [dlpack] Report the real error kind from managed_tensor_allo... | @rohitkrchandoliya | draft | 2026-12-12 | 2026-12-13 |
| [#207018](https://github.com/pytorch/pytorch/pull/207018) | [Testcase Refactoring] Make test_subgraph_choice device-agno... | @iambowen | open | 2026-11-29 | 2026-12-13 |
| [#209318](https://github.com/pytorch/pytorch/pull/209318) | [bugfix] for additional autotuning added in #207843 broke co... | @Roger-ZRZ | open | 2026-12-12 | 2026-12-13 |
| [#209377](https://github.com/pytorch/pytorch/pull/209377) | Update inductor expected accuracy files | @pytorchbot | open | 2026-12-13 | 2026-12-13 |
| [#207297](https://github.com/pytorch/pytorch/pull/207297) | [inductor] Rewrite GEMMs on a copied strided activation into... | @eellison | open | 2026-12-01 | 2026-12-13 |
| [#209378](https://github.com/pytorch/pytorch/pull/209378) | [inductor] Sanitize lambda __name__ in SubgraphTemplate._gen... | @Junead04 | open | 2026-12-13 | 2026-12-13 |
| [#208612](https://github.com/pytorch/pytorch/pull/208612) | [ROCm][CI] Run the MI350 1-GPU benchmark and periodic tests ... | @amdfaa | draft | 2026-12-08 | 2026-12-13 |
| [#190514](https://github.com/pytorch/pytorch/pull/190514) | [Testcase Refactoring] Decouple test_b2b_gemm.py from CUDA-s... | @pengyeqing | open | 2026-07-20 | 2026-12-13 |
| [#193116](https://github.com/pytorch/pytorch/pull/193116) | [Test] Enable XPU for test_decomp cross-reference tests | @libohao1201 | open | 2026-08-12 | 2026-12-13 |
| [#189335](https://github.com/pytorch/pytorch/pull/189335) | [Test] Using TEST_MULTIACCELERATOR for multi-gpu checking | @libohao1201 | open | 2026-07-09 | 2026-12-13 |
| [#207189](https://github.com/pytorch/pytorch/pull/207189) | [Inductor] `reduction_rule_group`: add in-group R0_BLOCK con... | @jhou-jpg | open | 2026-11-30 | 2026-12-13 |
| [#192959](https://github.com/pytorch/pytorch/pull/192959) | [Testcase Refactoring] Decouple hardware coupling and add hw... | @zjq-86 | open | 2026-08-11 | 2026-12-13 |
| [#192208](https://github.com/pytorch/pytorch/pull/192208) | [Testcase Refactoring] Migrate test_fsdp_tp_integration to d... | @li-lizhe | open | 2026-08-05 | 2026-12-13 |
| [#205278](https://github.com/pytorch/pytorch/pull/205278) | [CPU] Fix BF16 int8pack_mm for unaligned inputs and K tails | @Super262 | open | 2026-11-17 | 2026-12-12 |
| [#209353](https://github.com/pytorch/pytorch/pull/209353) | [ROCm] Bound the buffer reuse search in test_hook_exception ... | @pablo-garay | draft | 2026-12-12 | 2026-12-12 |
| [#206620](https://github.com/pytorch/pytorch/pull/206620) | [ATen] Pack narrow rows per block in vectorized layer_norm/r... | @FelixFrenchFry | open | 2026-11-25 | 2026-12-12 |
| [#207273](https://github.com/pytorch/pytorch/pull/207273) | [ROCm] Build without roctx when roctx64 is not found | @Ijtihed | open | 2026-12-01 | 2026-12-12 |
| [#203779](https://github.com/pytorch/pytorch/pull/203779) | [cat] Split large non-contiguous cat on dim != 0 into dim-0 ... | @chsu-amd | open | 2026-11-06 | 2026-12-12 |
| [#209302](https://github.com/pytorch/pytorch/pull/209302) | [ROCm] Raise the single-precision SVD recompute threshold | @demandal25 | open | 2026-12-12 | 2026-12-12 |
| [#208192](https://github.com/pytorch/pytorch/pull/208192) | [ROCm] Speed up cumsum/cumprod/logcumsumexp on a few long ro... | @anatoliylitv | draft | 2026-12-04 | 2026-12-12 |
| [#209245](https://github.com/pytorch/pytorch/pull/209245) | [ROCm] Gate cat elements-per-thread on launch bytes | @anatoliylitv | draft | 2026-12-11 | 2026-12-12 |
| [#208615](https://github.com/pytorch/pytorch/pull/208615) | [ROCm] Fix CK SDPA dropout bugs (varlen memory fault, debug ... | @alugorey | open | 2026-12-08 | 2026-12-12 |
| [#208606](https://github.com/pytorch/pytorch/pull/208606) | [ROCm] Run MI300 tests on the no-dind test workflow | @amdfaa | draft | 2026-12-08 | 2026-12-11 |
| [#188276](https://github.com/pytorch/pytorch/pull/188276) | [FSDP2] Add backend-owned all-gather outputs on the layout c... | @wuyl1 | open | 2026-06-26 | 2026-12-11 |
| [#205196](https://github.com/pytorch/pytorch/pull/205196) | [ROCm] Add torchtitan features CI on linux.rocm.gpu.mi350.8 ... | @akashveramd | open | 2026-11-16 | 2026-12-11 |
| [#209218](https://github.com/pytorch/pytorch/pull/209218) | [ROCm] Launch the test extension kernels on the current stre... | @pablo-garay | open | 2026-12-11 | 2026-12-11 |
| [#208621](https://github.com/pytorch/pytorch/pull/208621) | [dynamo] Stub the scan's rejection in the aot_compile re-che... | @pablo-garay | open | 2026-12-08 | 2026-12-11 |
| [#208502](https://github.com/pytorch/pytorch/pull/208502) | [ROCm] Use wall_clock64 for torch.cuda._sleep on all AMD GPU... | @pablo-garay | open | 2026-12-07 | 2026-12-11 |
| [#208927](https://github.com/pytorch/pytorch/pull/208927) | [ROCm] Hold peers instead of sleeping in test_work_wait_is_s... | @pablo-garay | open | 2026-12-09 | 2026-12-11 |
| [#209133](https://github.com/pytorch/pytorch/pull/209133) | [ROCm] Sorted index_add_: unroll long-run passes, fall back ... | @hongxiayang | open | 2026-12-11 | 2026-12-11 |
| [#207736](https://github.com/pytorch/pytorch/pull/207736) | [ROCm][Inductor] Fix LDS overflow in gfx1250 TDM reduction k... | @naromero77amd | open | 2026-12-03 | 2026-12-11 |
| [#208613](https://github.com/pytorch/pytorch/pull/208613) | [ROCm][CI] Run the manywheel ROCm binary test in the builder... | @amdfaa | draft | 2026-12-08 | 2026-12-11 |
| [#200320](https://github.com/pytorch/pytorch/pull/200320) | [CD] Depend on triton for Python 3.15 wheels and smoke-test ... | @pytorchbot | merged | 2026-10-08 | 2026-12-10 |
| [#200157](https://github.com/pytorch/pytorch/pull/200157) | [ROCm] Remove stale exp/silu inductor_default xfails after T... | @pytorchbot | merged | 2026-10-07 | 2026-12-09 |
| [#208522](https://github.com/pytorch/pytorch/pull/208522) | [CachingHostAllocator] Register thread route cleanup with a ... | @pytorchbot | merged | 2026-12-08 | 2026-12-08 |
| [#208484](https://github.com/pytorch/pytorch/pull/208484) | [ROCm] Use the MI200 fp16 grad tolerance in test_sdpa_rewrit... | @pytorchbot | merged | 2026-12-07 | 2026-12-07 |
| [#208483](https://github.com/pytorch/pytorch/pull/208483) | [ROCm] Loosen bf16 tolerance in CK SDPA head-dim gradient te... | @pytorchbot | merged | 2026-12-07 | 2026-12-07 |
| [#194821](https://github.com/pytorch/pytorch/pull/194821) | Bump the Python 3.15 numpy pin to 2.5.2 | @pytorchbot | merged | 2026-08-25 | 2026-11-10 |
| [#193836](https://github.com/pytorch/pytorch/pull/193836) | [pytorch][PR] Migrate fastAtomicAdd to headeronly (#193176) ... | @pytorchbot | merged | 2026-08-17 | 2026-11-05 |
| [#193601](https://github.com/pytorch/pytorch/pull/193601) | [ROCm] Retry VecISA dlopen probe with import torch on cold l... | @pytorchbot | merged | 2026-08-14 | 2026-11-05 |
| [#193600](https://github.com/pytorch/pytorch/pull/193600) | [ROCm] Rewrite bundled-lib NEEDED entries after all libs are... | @pytorchbot | merged | 2026-08-14 | 2026-11-05 |
| [#193596](https://github.com/pytorch/pytorch/pull/193596) | [ROCm][libtorch] Bundle ROCm SDK deps for shared-with-deps e... | @pytorchbot | merged | 2026-08-14 | 2026-11-05 |
| [#193443](https://github.com/pytorch/pytorch/pull/193443) | [torch][autograd] Fix Python refcount leaks in autograd C++ ... | @pytorchbot | merged | 2026-08-13 | 2026-11-04 |
| [#193089](https://github.com/pytorch/pytorch/pull/193089) | [ROCm][CI] Update MI300 GPU runner labels and re-enable MI30... | @pytorchbot | merged | 2026-08-12 | 2026-11-04 |
| [#193083](https://github.com/pytorch/pytorch/pull/193083) | Add current_device_idx_expr to XPUDeviceOpOverrides | @pytorchbot | merged | 2026-08-12 | 2026-11-04 |
| [#193018](https://github.com/pytorch/pytorch/pull/193018) | [release 2.14] Apply Release only changes to 2.14 branch | @atalman | merged | 2026-08-11 | 2026-11-03 |
| [#190902](https://github.com/pytorch/pytorch/pull/190902) | [Inductor] Add FlyDSL template compilation infrastructure | @XiaobingSuper | merged | 2026-07-23 | 2026-10-31 |
| [#201578](https://github.com/pytorch/pytorch/pull/201578) | Bump pillow from 12.3.0 to 13.0.0 in /.ci/docker | @dependabot[bot] | merged | 2026-10-20 | 2026-10-27 |
| [#201197](https://github.com/pytorch/pytorch/pull/201197) | [Pipeline] Use microbatched reference in test_schedule_relea... | @pytorchbot | merged | 2026-10-16 | 2026-10-19 |
| [#201037](https://github.com/pytorch/pytorch/pull/201037) | [MPS] Prescale Jacobi SVD by the largest entry (#200776) | @Isalia20 | merged | 2026-10-15 | 2026-10-19 |
| [#200896](https://github.com/pytorch/pytorch/pull/200896) | [c10d][nccl2] Fix nccl symmetric mempool registration for nc... | @pytorchbot | merged | 2026-10-14 | 2026-10-14 |
| [#200681](https://github.com/pytorch/pytorch/pull/200681) | [CD] Remove redundant CPython 3.15 builds from all affected ... | @pytorchbot | merged | 2026-10-12 | 2026-10-13 |
| [#198666](https://github.com/pytorch/pytorch/pull/198666) | [release/2.14] Run the release runner-group reconcile in pyt... | @atalman | merged | 2026-09-25 | 2026-09-29 |
| [#198644](https://github.com/pytorch/pytorch/pull/198644) | [release/2.14] [CD] Update to CUDA 13.2.2 for Linux binaries | @atalman | merged | 2026-09-25 | 2026-09-25 |
| [#194235](https://github.com/pytorch/pytorch/pull/194235) | [release/2.14] Update torch-xpu-ops commit pin | @chuanqi129 | merged | 2026-08-20 | 2026-08-24 |
| [#194374](https://github.com/pytorch/pytorch/pull/194374) | [release/2.14] Remove CUDA 13.4 from the binary build matrix | @atalman | merged | 2026-08-21 | 2026-08-21 |
| [#192019](https://github.com/pytorch/pytorch/pull/192019) | Bump aiohttp from 3.14.1 to 3.14.3 in /.ci/docker | @dependabot[bot] | merged | 2026-08-04 | 2026-08-14 |
| [#193148](https://github.com/pytorch/pytorch/pull/193148) | [release/2.14] Revert "Migrate fastAtomicAdd to headeronly (... | @atalman | merged | 2026-08-12 | 2026-08-12 |
| [#189318](https://github.com/pytorch/pytorch/pull/189318) | Bump pip from 26.0.1 to 26.1.2 in /.ci/docker | @dependabot[bot] | merged | 2026-07-08 | 2026-07-29 |
| [#188160](https://github.com/pytorch/pytorch/pull/188160) | [MPS] Migrate argmin/argmax from MPSGraph to Metal | @malfet | merged | 2026-06-25 | 2026-07-26 |
| [#187983](https://github.com/pytorch/pytorch/pull/187983) | Fix bmm outer product Triton launch on non-current CUDA devi... | @pytorchbot | merged | 2026-06-23 | 2026-07-24 |
| [#187973](https://github.com/pytorch/pytorch/pull/187973) | Fix Windows libtorch x86_64 and arm64 packages overwriting e... | @pytorchbot | merged | 2026-06-23 | 2026-07-24 |
| [#180903](https://github.com/pytorch/pytorch/pull/180903) | [ROCm][UT] Remove previously retained Triton 3.7 skip for to... | @pytorchbot | merged | 2026-04-20 | 2026-05-23 |
| [#180897](https://github.com/pytorch/pytorch/pull/180897) | [ROCm] Run test_scaled_mm_deepseek_error_messages on mi350 a... | @pytorchbot | merged | 2026-04-20 | 2026-05-23 |
| [#180715](https://github.com/pytorch/pytorch/pull/180715) | [ROCm] Fix evaluate_platform_supports_fp8 false-positive | @pytorchbot | merged | 2026-04-17 | 2026-05-21 |
| [#180692](https://github.com/pytorch/pytorch/pull/180692) | [ROCm] Resolve timeouts caused due to hipblasLT module creat... | @pytorchbot | merged | 2026-04-17 | 2026-05-21 |
| [#180691](https://github.com/pytorch/pytorch/pull/180691) | [ROCm] Enable ROCm swizzle check and update scaled_mm swizzl... | @pytorchbot | merged | 2026-04-17 | 2026-05-20 |
| [#180690](https://github.com/pytorch/pytorch/pull/180690) | [ROCm] Update scaled_mm DeepSeek error message | @pytorchbot | merged | 2026-04-17 | 2026-05-20 |
| [#180687](https://github.com/pytorch/pytorch/pull/180687) | [UT][ROCm][inductor] ROCm-specific XFAILS list for torchindu... | @pytorchbot | merged | 2026-04-17 | 2026-05-20 |
| [#180600](https://github.com/pytorch/pytorch/pull/180600) | [ROCm] Fix inline_asm_elementwise for ROCm | @pytorchbot | merged | 2026-04-16 | 2026-05-20 |
| [#180927](https://github.com/pytorch/pytorch/pull/180927) | [ROCm][RELEASE_ONLY] skip test_autoheuristic in-code (alread... | @pragupta | merged | 2026-04-20 | 2026-04-22 |
| [#175767](https://github.com/pytorch/pytorch/pull/175767) | [ROCm][CI] Upgrade ROCm CI to 7.2 - 4/N | @pytorchbot | merged | 2026-02-25 | 2026-03-28 |
| [#175766](https://github.com/pytorch/pytorch/pull/175766) | [ROCm] Added CUDA check to test_pattern_matcher | @pytorchbot | merged | 2026-02-25 | 2026-03-28 |
| [#175159](https://github.com/pytorch/pytorch/pull/175159) | [ROCm] forward fix #174087, take 4 | @pytorchbot | merged | 2026-02-17 | 2026-03-23 |
| [#178006](https://github.com/pytorch/pytorch/pull/178006) | [release only] Increase timeout for rocm libtorch and manywh... | @atalman | merged | 2026-03-20 | 2026-03-21 |
| [#171147](https://github.com/pytorch/pytorch/pull/171147) | [ROCm][CI] additional PLATFORM_SUPPORTS_SYMM_MEM skips | @pytorchbot | merged | 2025-12-23 | 2026-01-23 |
| [#170731](https://github.com/pytorch/pytorch/pull/170731) | Add check for GPU/cuDNN compatibility on import | @pytorchbot | merged | 2025-12-18 | 2026-01-22 |
| [#171140](https://github.com/pytorch/pytorch/pull/171140) | [ROCm] Make grouped GEMM CK opt‑in via env and default to fa... | @jagadish-amd | merged | 2025-12-22 | 2026-01-19 |
| [#170190](https://github.com/pytorch/pytorch/pull/170190) | [ROCm] Enable shared memory based pruning for Triton configs | @pytorchbot | merged | 2025-12-11 | 2026-01-16 |
| [#170112](https://github.com/pytorch/pytorch/pull/170112) | [RELEASE 2.10] Release only changes | @atalman | merged | 2025-12-10 | 2026-01-10 |
| [#164770](https://github.com/pytorch/pytorch/pull/164770) | [ROCm] Increase binary build timeout to 5 hours (300 minutes... | @pytorchbot | merged | 2025-10-06 | 2025-11-06 |
| [#164369](https://github.com/pytorch/pytorch/pull/164369) | Update Microsoft C++ Redistributable to the latest version | @pytorchbot | merged | 2025-10-01 | 2025-11-01 |
| [#164163](https://github.com/pytorch/pytorch/pull/164163) | Skip test_conv3d_cudnn_broken on ROCM | @pytorchbot | merged | 2025-09-29 | 2025-10-30 |

## jax (Upstream Watch)
Repo: `jax-ml/jax` | Last collected: 2026-12-13T23:16:57Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#43159](https://github.com/jax-ml/jax/pull/43159) | [ROCm] Add amd internal rbe config that can be used within a... | @alekstheod | open | 2026-12-03 | 2026-12-13 |
| [#42746](https://github.com/jax-ml/jax/pull/42746) | [ROCm] Edit testScaledMatmul against an fp32 accumulation bo... | @shurale-nkn | open | 2026-11-18 | 2026-12-10 |
| [#43305](https://github.com/jax-ml/jax/pull/43305) | [jax-buildcop] Accept OCI manifests and retry GHCR lookup in... | @copybara-service[bot] | merged | 2026-12-08 | 2026-12-08 |
| [#43252](https://github.com/jax-ml/jax/pull/43252) | [ROCm] Accept OCI manifests when resolving the RBE image dig... | @AratiGanesh | open | 2026-12-07 | 2026-12-08 |
| [#43161](https://github.com/jax-ml/jax/pull/43161) | [ROCm] Cap pytest workers by host memory | @mminutoli | open | 2026-12-03 | 2026-12-07 |
| [#41702](https://github.com/jax-ml/jax/pull/41702) | [ROCm] Trim wheel RUNPATH: drop per-family, tarball, cross-P... | @gulsumgudukbay | merged | 2026-10-16 | 2026-12-07 |
| [#43247](https://github.com/jax-ml/jax/pull/43247) | [jax-buildcop] Retry Bazelisk download in `build_rocm_artifa... | @copybara-service[bot] | merged | 2026-12-07 | 2026-12-07 |
| [#43164](https://github.com/jax-ml/jax/pull/43164) | [ROCm] Compare testPoly's eigenvalue case relative to the la... | @AratiGanesh | open | 2026-12-03 | 2026-12-03 |
| [#42753](https://github.com/jax-ml/jax/pull/42753) |  ROCm-from-pip install in the top-level install docs | @AratiGanesh | merged | 2026-11-19 | 2026-12-03 |
| [#42612](https://github.com/jax-ml/jax/pull/42612) | [ROCm] Build debug-symbol and ASAN ROCm wheels in nightly an... | @gulsumgudukbay | open | 2026-11-14 | 2026-12-01 |
| [#43007](https://github.com/jax-ml/jax/pull/43007) | [ROCm] Skip the GPU topology fingerprint check in ROCm CI te... | @AratiGanesh | merged | 2026-11-30 | 2026-11-30 |
| [#42992](https://github.com/jax-ml/jax/pull/42992) | Don't hard-code Ubuntu's clang in rocm_clang_local | @haampie | draft | 2026-11-30 | 2026-11-30 |
| [#42843](https://github.com/jax-ml/jax/pull/42843) | [ROCm] Allow post-release versions in the JAX version test r... | @zahiqbal | merged | 2026-11-23 | 2026-11-25 |
| [#42735](https://github.com/jax-ml/jax/pull/42735) | [ROCm] Switch the pinned ROCm CI legs from 10.1 to 10.2 | @magaonka-amd | merged | 2026-11-18 | 2026-11-23 |
| [#42709](https://github.com/jax-ml/jax/pull/42709) | [ROCm] Move remaining Bazel ROCm test jobs to the dedicated ... | @psanal35 | merged | 2026-11-17 | 2026-11-17 |
| [#42698](https://github.com/jax-ml/jax/pull/42698) | [Build] Read JAX version from `jax/version.py` in `rocm_whee... | @copybara-service[bot] | open | 2026-11-17 | 2026-11-17 |
| [#42668](https://github.com/jax-ml/jax/pull/42668) | [ROCm] Use static libc++ and C++20 for hermetic ROCm builds | @psanal35 | merged | 2026-11-16 | 2026-11-16 |
| [#42552](https://github.com/jax-ml/jax/pull/42552) | [ROCm] Fix tests that assume exactly 8 devices | @magaonka-amd | merged | 2026-11-12 | 2026-11-16 |
| [#41703](https://github.com/jax-ml/jax/pull/41703) | [ROCm] Build and test the ROCm wheels in the rocmless contai... | @gulsumgudukbay | merged | 2026-10-16 | 2026-11-12 |
| [#42311](https://github.com/jax-ml/jax/pull/42311) | [ROCm] Temporarily skip failing buffer callback tests | @psanal35 | open | 2026-11-04 | 2026-11-12 |
| [#42394](https://github.com/jax-ml/jax/pull/42394) | [ROCm] Compile IFRT IR MPMD programs on PJRT-backed IFRT cli... | @i-chaochen | open | 2026-11-06 | 2026-11-11 |
| [#42404](https://github.com/jax-ml/jax/pull/42404) | [jax-buildcop] Remove workflow-level `permissions: {}` from ... | @copybara-service[bot] | merged | 2026-11-06 | 2026-11-06 |
| [#42366](https://github.com/jax-ml/jax/pull/42366) | Run Bazel ROCm presubmit on the dedicated 1-GPU runner | @psanal35 | merged | 2026-11-05 | 2026-11-06 |
| [#42351](https://github.com/jax-ml/jax/pull/42351) | [CI] Forward `x64` and free-threaded Python flags in `ci/run... | @copybara-service[bot] | merged | 2026-11-05 | 2026-11-05 |
| [#42360](https://github.com/jax-ml/jax/pull/42360) | [CI] Fix ROCm presubmit fork gating and `actionlint` runner ... | @copybara-service[bot] | merged | 2026-11-05 | 2026-11-05 |
| [#41815](https://github.com/jax-ml/jax/pull/41815) | [ROCm] Switch the pinned ROCm CI legs from 10.0 to 10.1 | @magaonka-amd | merged | 2026-10-20 | 2026-11-05 |
| [#42294](https://github.com/jax-ml/jax/pull/42294) | [ROCm] : Remove volume mount on Bazel runner | @pelumi1163 | merged | 2026-11-04 | 2026-11-05 |
| [#42141](https://github.com/jax-ml/jax/pull/42141) | [ROCm] Run wheel packaging locally with remote compilation | @psanal35 | merged | 2026-10-30 | 2026-11-02 |
| [#42127](https://github.com/jax-ml/jax/pull/42127) | [jax-buildcop] Fix ROCm/oneAPI `static_libcxx` and CUDA 13 `... | @copybara-service[bot] | merged | 2026-10-29 | 2026-10-30 |
| [#42067](https://github.com/jax-ml/jax/pull/42067) | [ROCm] Enable remote compilation for jax | @alekstheod | merged | 2026-10-28 | 2026-10-29 |
| [#41986](https://github.com/jax-ml/jax/pull/41986) | [ROCm] Exclude lax_scipy_special_functions_test_gpu from ROC... | @psanal35 | merged | 2026-10-26 | 2026-10-27 |
| [#41230](https://github.com/jax-ml/jax/pull/41230) | [ROCM]  Add TheRock `rocm_sysdeps/lib` to wheel RUNPATHs nee... | @pemeliya | merged | 2026-10-02 | 2026-10-21 |
| [#41331](https://github.com/jax-ml/jax/pull/41331) | Add jax[rocm] extras that install ROCm from AMD's package in... | @AratiGanesh | merged | 2026-10-07 | 2026-10-17 |
| [#41660](https://github.com/jax-ml/jax/pull/41660) | [ROCm][Triton] Fix race on the HSACO file in GetModuleImage | @mminutoli | merged | 2026-10-15 | 2026-10-16 |
| [#41341](https://github.com/jax-ml/jax/pull/41341) | [ROCm] dev mxfp4 recipe | @ScXfjiang | merged | 2026-10-07 | 2026-10-14 |
| [#41508](https://github.com/jax-ml/jax/pull/41508) | [ROCm] Scale pytest workers by compute partition mode | @magaonka-amd | merged | 2026-10-12 | 2026-10-13 |
| [#41233](https://github.com/jax-ml/jax/pull/41233) | Switch to new RBE cluster for ROCm Bazel tests | @charleshofer | merged | 2026-10-02 | 2026-10-06 |
| [#39419](https://github.com/jax-ml/jax/pull/39419) | [ROCm] Fix invalid parallel local jobs execution | @alekstheod | open | 2026-07-24 | 2026-10-06 |
| [#41305](https://github.com/jax-ml/jax/pull/41305) | [ROCm] Enable thunky on ROCm | @gulsumgudukbay | merged | 2026-10-06 | 2026-10-06 |
| [#41310](https://github.com/jax-ml/jax/pull/41310) | [ROCm] Switch to rocm_library from rules_ml_toolchain | @alekstheod | merged | 2026-10-06 | 2026-10-06 |
| [#41231](https://github.com/jax-ml/jax/pull/41231) | [ROCm] Fix copy file build to fix rbe build failures with no... | @alekstheod | open | 2026-10-02 | 2026-10-06 |
| [#41187](https://github.com/jax-ml/jax/pull/41187) | [ROCm] Drop gfx1250-strict from the default ROCm targets | @gulsumgudukbay | merged | 2026-10-01 | 2026-10-01 |
| [#40972](https://github.com/jax-ml/jax/pull/40972) | [ROCm] Enable build on rocm rbe and switch to dpx runners | @alekstheod | draft | 2026-09-25 | 2026-09-25 |
| [#36572](https://github.com/jax-ml/jax/pull/36572) | [ROCm] LSTM fix MIOpen wights layout | @shurale-nkn | open | 2026-04-07 | 2026-09-18 |
| [#40706](https://github.com/jax-ml/jax/pull/40706) | [ROCm] Skip torch dependency for Python 3.15 until wheels ar... | @pelumi1163 | open | 2026-09-15 | 2026-09-17 |
| [#38296](https://github.com/jax-ml/jax/pull/38296) | [ROCm] Bypass hipSOLVER for Cholesky: route `jnp.linalg.chol... | @cj401-amd | open | 2026-06-09 | 2026-06-15 |
| [#37186](https://github.com/jax-ml/jax/pull/37186) | [ROCm] aiter mha kernels (ASM+CK) integration (#747) | @zahiqbal | open | 2026-04-27 | 2026-04-30 |
| [#37085](https://github.com/jax-ml/jax/pull/37085) | Upgrade upstream ROCm CI from 7.2.0 to 7.2.2 | @Ruturaj4 | draft | 2026-04-22 | 2026-04-29 |

## vllm (Upstream Watch)
Repo: `vllm-project/vllm` | Last collected: 2026-12-13T23:17:06Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#74083](https://github.com/vllm-project/vllm/pull/74083) | [Bugfix][Worker] Save the startup plan under the fingerprint... | @roiblum1 | open | 2026-12-13 | 2026-12-13 |
| [#73265](https://github.com/vllm-project/vllm/pull/73265) | [Perf][RL] Support LoadPlan in-place GPU scatter for sparse_... | @zqc214 | open | 2026-12-10 | 2026-12-13 |
| [#72934](https://github.com/vllm-project/vllm/pull/72934) | [KV Transfer] Add PCP and DCP context parallelism support to... | @lhy-loveworld | draft | 2026-12-08 | 2026-12-13 |
| [#70848](https://github.com/vllm-project/vllm/pull/70848) | [ROCm][Model] Inkling 2 mini | @GodRishUniverse | merged | 2026-11-30 | 2026-12-13 |
| [#72323](https://github.com/vllm-project/vllm/pull/72323) | [ROCm][Bugfix] Inkling 2: back the conv state a KV-connector... | @AndreasKaratzas | closed | 2026-12-07 | 2026-12-13 |
| [#59102](https://github.com/vllm-project/vllm/pull/59102) | [Bugfix][NIXL] Re-save the block that straddles a chunked-pr... | @sohom-cs | open | 2026-09-28 | 2026-12-13 |
| [#73172](https://github.com/vllm-project/vllm/pull/73172) | [ROCm][CI] Add non-eager GPT-OSS GSM8K steps for Strix Halo ... | @aarushjain29 | merged | 2026-12-09 | 2026-12-13 |
| [#66569](https://github.com/vllm-project/vllm/pull/66569) | [Feature][KV Connector] Add a KV compatibility identity enfo... | @albertoperdomo2 | open | 2026-11-09 | 2026-12-13 |
| [#71129](https://github.com/vllm-project/vllm/pull/71129) | [Perf] Add SM121 (GB10) skinny GEMM plans for Qwen3 dense sh... | @carmenlok | open | 2026-12-01 | 2026-12-13 |
| [#69979](https://github.com/vllm-project/vllm/pull/69979) | [Perf][Distributed] Opt-in pinned-host all-reduce for small ... | @LDD19 | open | 2026-11-25 | 2026-12-13 |
| [#70113](https://github.com/vllm-project/vllm/pull/70113) | [Spec Decode] DNeo parallel drafter on the DFlash runtime | @olka-amd | open | 2026-11-26 | 2026-12-13 |
| [#70835](https://github.com/vllm-project/vllm/pull/70835) | [KV Offload] Store finish-time checkpoints with eager Simple... | @SherifWaly | open | 2026-11-30 | 2026-12-13 |
| [#74090](https://github.com/vllm-project/vllm/pull/74090) | [Test][LoRA] Cover pipeline-parallel direct reload | @kacytran1122 | open | 2026-12-13 | 2026-12-13 |
| [#74091](https://github.com/vllm-project/vllm/pull/74091) | [ROCm][Perf][Inkling 2]: Tuned configs for Triton MoE BMM Ke... | @rahulbatra85 | open | 2026-12-13 | 2026-12-13 |
| [#60324](https://github.com/vllm-project/vllm/pull/60324) | [Core] Update PyTorch to 2.15.0, torchvision to 0.29.1, trit... | @atalman | open | 2026-10-07 | 2026-12-13 |
| [#66808](https://github.com/vllm-project/vllm/pull/66808) | [Bugfix] Preserve valid candidates in structured beam search | @bzsuni | open | 2026-11-10 | 2026-12-13 |
| [#67642](https://github.com/vllm-project/vllm/pull/67642) | [ROCm][Perf] gfx942 AITER a16w4 MoE: STRIP16 weight layout a... | @ishara0925 | draft | 2026-11-14 | 2026-12-13 |
| [#67525](https://github.com/vllm-project/vllm/pull/67525) | [Compile][Quantization] Add RMSNorm fusion for dynamic per-t... | @mocias | draft | 2026-11-13 | 2026-12-13 |
| [#69008](https://github.com/vllm-project/vllm/pull/69008) | [NIXL][HiSparse] Support P/D into a HiSparse decoder for GLM... | @ssghost | open | 2026-11-20 | 2026-12-13 |
| [#74076](https://github.com/vllm-project/vllm/pull/74076) | [ROCm][Perf] Route full top-k sparse MLA prefill to AITER sp... | @phambinhfin | draft | 2026-12-13 | 2026-12-13 |
| [#65419](https://github.com/vllm-project/vllm/pull/65419) | [ROCm][Perf][Attention] AITER Gluon paged attention reduce +... | @eky-amd | draft | 2026-11-03 | 2026-12-13 |
| [#71466](https://github.com/vllm-project/vllm/pull/71466) | [Core] Add parallelism groups for per-layer TP, PCP and DCP ... | @LucasWilkinson | open | 2026-12-03 | 2026-12-13 |
| [#73358](https://github.com/vllm-project/vllm/pull/73358) | [Bugfix] Validate lora_alpha and alpha_pattern are numeric i... | @shivakumar777-web | open | 2026-12-10 | 2026-12-13 |
| [#73081](https://github.com/vllm-project/vllm/pull/73081) | [Feature][Qwen4Exp] Keep leading PLE rows in GPU memory when... | @abhiram1809 | open | 2026-12-09 | 2026-12-13 |
| [#71474](https://github.com/vllm-project/vllm/pull/71474) | [Bugfix][EPLB] Load weight updates into the experts' current... | @hao-aaron | open | 2026-12-03 | 2026-12-13 |
| [#70970](https://github.com/vllm-project/vllm/pull/70970) | [Bugfix][Frontend] Preserve weight_versions in chat derender... | @raymondpee | open | 2026-12-01 | 2026-12-13 |
| [#65562](https://github.com/vllm-project/vllm/pull/65562) | [Bugfix] Keep KV-cache scale defaults under dummy loading | @hao-aaron | open | 2026-11-04 | 2026-12-13 |
| [#74080](https://github.com/vllm-project/vllm/pull/74080) | [Perf][Attention] Fuse RHT into INT4 KV cache and attention ... | @itdevwu | open | 2026-12-13 | 2026-12-13 |
| [#65248](https://github.com/vllm-project/vllm/pull/65248) | [ROCm][Perf][Attention] AITER gluon attention backend for Qw... | @eky-amd | open | 2026-11-02 | 2026-12-13 |
| [#74079](https://github.com/vllm-project/vllm/pull/74079) | [Perf][GDN] Stage every GDN group's FULL-graph state indices... | @terafin | open | 2026-12-13 | 2026-12-13 |
| [#67512](https://github.com/vllm-project/vllm/pull/67512) | [Model] Add GLiNER2.5 Decide | @maxdswain | open | 2026-11-13 | 2026-12-13 |
| [#73904](https://github.com/vllm-project/vllm/pull/73904) | [Test][ROCm] Cover the gfx942 mono and large-step decode han... | @bojiang-li | closed | 2026-12-12 | 2026-12-13 |
| [#74000](https://github.com/vllm-project/vllm/pull/74000) | [Bugfix][Compile] Keep Inductor non-owning backing buffers i... | @VikingDeng | open | 2026-12-13 | 2026-12-13 |
| [#70278](https://github.com/vllm-project/vllm/pull/70278) | [Frontend] Enable cache reset without developer mode | @Karthikvenugopal | open | 2026-11-27 | 2026-12-13 |
| [#72364](https://github.com/vllm-project/vllm/pull/72364) | [Model][SpecDecode] Enable auxiliary hidden states and DSpar... | @Liuchenbing-2026 | open | 2026-12-07 | 2026-12-13 |
| [#66157](https://github.com/vllm-project/vllm/pull/66157) | [Frontend] Serve PelaAI/KnowLine-35B-A3B-Gen1.5 on /v1/syste... | @rooty0 | open | 2026-11-06 | 2026-12-13 |
| [#71141](https://github.com/vllm-project/vllm/pull/71141) | [Feature][Frontend] Add --http-max-request-body-size limit t... | @yan028 | open | 2026-12-01 | 2026-12-13 |
| [#61923](https://github.com/vllm-project/vllm/pull/61923) | fix(quantization): filter gpt_oss mxfp4 priority backends by... | @PatrickRibbsaeter | open | 2026-10-15 | 2026-12-13 |
| [#73185](https://github.com/vllm-project/vllm/pull/73185) | [ROCm][CI] Move the ROCm base image to Ubuntu 24.04 | @rasmith | open | 2026-12-09 | 2026-12-13 |
| [#71957](https://github.com/vllm-project/vllm/pull/71957) | [ROCm][Perf] Fuse Ergo top-8 routing for DP8+EP8 decode grap... | @haic0 | open | 2026-12-04 | 2026-12-13 |
| [#71956](https://github.com/vllm-project/vllm/pull/71956) | [ROCm][Perf] Automatically select fused DP8+EP8 for Ergo on ... | @haic0 | open | 2026-12-04 | 2026-12-13 |
| [#71955](https://github.com/vllm-project/vllm/pull/71955) | [ROCm][Perf] Fuse Ergo rank-local MXFP4 MoE and expert RMSNo... | @haic0 | draft | 2026-12-04 | 2026-12-13 |
| [#69191](https://github.com/vllm-project/vllm/pull/69191) | [ROCm][Attention] FlyDSL FP8 extend kernel for the FP8-query... | @mawong-amd | open | 2026-11-22 | 2026-12-13 |
| [#71245](https://github.com/vllm-project/vllm/pull/71245) | [ROCm][Model] Add Amazon-FMR Ergo | @haic0 | open | 2026-12-02 | 2026-12-13 |
| [#72534](https://github.com/vllm-project/vllm/pull/72534) | [Bugfix][XPU][KV Offload] Share a single non-default stream ... | @tianmu-li | open | 2026-12-07 | 2026-12-13 |
| [#71505](https://github.com/vllm-project/vllm/pull/71505) | [ROCm][Perf][DSv4.1] Mono: TP4/TP8 decode seam mailbox, fuse... | @chao-xu-spec | open | 2026-12-03 | 2026-12-13 |
| [#73204](https://github.com/vllm-project/vllm/pull/73204) | [ROCm][Perf][Muse Spark] Monokernel: request-count dispatch,... | @mawong-amd | open | 2026-12-09 | 2026-12-13 |
| [#73200](https://github.com/vllm-project/vllm/pull/73200) | [ROCm][Perf][Muse Spark] Monokernel K3: EP ring1, a faster 8... | @mawong-amd | open | 2026-12-09 | 2026-12-13 |
| [#71788](https://github.com/vllm-project/vllm/pull/71788) | [ROCm][Muse Spark] Monokernel: FP8 dense weights and FP8 (e4... | @mawong-amd | open | 2026-12-04 | 2026-12-13 |
| [#74070](https://github.com/vllm-project/vllm/pull/74070) | [Kernel] Deterministic, index-ordered top_k_per_row without ... | @carmenlok | open | 2026-12-13 | 2026-12-13 |
| [#71789](https://github.com/vllm-project/vllm/pull/71789) | [ROCm][Muse Spark] Fused all-reduces, a fused qkv GEMM epilo... | @mawong-amd | open | 2026-12-04 | 2026-12-13 |
| [#73143](https://github.com/vllm-project/vllm/pull/73143) | [ROCm][Perf][Muse Spark] Ulysses prefill exchanges on the co... | @mawong-amd | open | 2026-12-09 | 2026-12-13 |
| [#71308](https://github.com/vllm-project/vllm/pull/71308) | [KV offload] Don't time CPU offload transfers under Confiden... | @chizuchizu | merged | 2026-12-02 | 2026-12-13 |
| [#73263](https://github.com/vllm-project/vllm/pull/73263) | [ROCm][Kernel] Fuse dense NVFP4 emulation on gfx1151 and gfx... | @big-yellow-duck | open | 2026-12-10 | 2026-12-13 |
| [#73862](https://github.com/vllm-project/vllm/pull/73862) | [Bugfix][KV Offload] Don't leave the manager locked after a ... | @javascript-jones | merged | 2026-12-12 | 2026-12-13 |
| [#72908](https://github.com/vllm-project/vllm/pull/72908) | [Bugfix][KV Offload] Release an unscheduled plan's pins when... | @Ankit1478 | merged | 2026-12-08 | 2026-12-13 |
| [#74054](https://github.com/vllm-project/vllm/pull/74054) | [Perf][Spec Decode] Skip draft sampling at K=0 in full CUDA ... | @QinXi-ai | open | 2026-12-13 | 2026-12-13 |
| [#72625](https://github.com/vllm-project/vllm/pull/72625) | [ROCm][Kernel] Add W4A4 MXFP4 MoE prefill kernels for RDNA4 | @tanpinsiang | open | 2026-12-08 | 2026-12-13 |
| [#72613](https://github.com/vllm-project/vllm/pull/72613) | [ROCm][Kernel] Add W4A4 MXFP4 MoE decode kernel for RDNA4 | @tanpinsiang | open | 2026-12-08 | 2026-12-13 |
| [#72492](https://github.com/vllm-project/vllm/pull/72492) | [Bugfix][Determinism] Tile mean_kernel's launch grid over (M... | @vllmellm | open | 2026-12-07 | 2026-12-13 |
| [#74024](https://github.com/vllm-project/vllm/pull/74024) | [Bugfix][ROCm] Describe the visible GPU, not an amdsmi index... | @klin-amd | open | 2026-12-13 | 2026-12-13 |
| [#70391](https://github.com/vllm-project/vllm/pull/70391) | [ROCm][Kernel] Migrate rocm paged attention to torch stable ... | @giuseppegrossi | open | 2026-11-27 | 2026-12-13 |
| [#67561](https://github.com/vllm-project/vllm/pull/67561) | [Bugfix][Multimodal] Hash image decode options for video/jpe... | @deavgprime | merged | 2026-11-13 | 2026-12-13 |
| [#66967](https://github.com/vllm-project/vllm/pull/66967) | [ROCm][Perf] RDNA: head-first grid, vectorized stores and sp... | @Shan2L | open | 2026-11-11 | 2026-12-13 |
| [#69488](https://github.com/vllm-project/vllm/pull/69488) | [Feature] Batch invariance for the Qwen GatedDeltaNet (GDN_A... | @bfoing | merged | 2026-11-23 | 2026-12-13 |
| [#72046](https://github.com/vllm-project/vllm/pull/72046) | [ROCm] Keep the D2H output copies on the producer stream on ... | @Shan2L | draft | 2026-12-05 | 2026-12-13 |
| [#73835](https://github.com/vllm-project/vllm/pull/73835) | [KV Offload] Count CPU-tier KV hint key outcomes | @sssqqeer | merged | 2026-12-12 | 2026-12-13 |
| [#73777](https://github.com/vllm-project/vllm/pull/73777) | [Bugfix][KV Offload] Size a drain's partial store by the chu... | @chieh006 | merged | 2026-12-12 | 2026-12-13 |
| [#72527](https://github.com/vllm-project/vllm/pull/72527) | [Bugfix][ROCm][Qwen4Exp] Pin the offloaded PLE table at its ... | @tanpinsiang | merged | 2026-12-07 | 2026-12-13 |
| [#72566](https://github.com/vllm-project/vllm/pull/72566) | [Bugfix] Limit the KV-sizing spread step to max_num_active_s... | @indivats | open | 2026-12-07 | 2026-12-13 |
| [#73369](https://github.com/vllm-project/vllm/pull/73369) | [KV Offload] Count CPU-tier KV hint action outcomes | @evan7ang | merged | 2026-12-10 | 2026-12-13 |
| [#71301](https://github.com/vllm-project/vllm/pull/71301) | [Perf][KV Offload] Take store copies off the host critical p... | @amirfr3 | merged | 2026-12-02 | 2026-12-13 |
| [#56928](https://github.com/vllm-project/vllm/pull/56928) | [Bugfix][KV Offload] Derive the namespace cache dtype from t... | @he-yufeng | merged | 2026-09-15 | 2026-12-13 |
| [#73213](https://github.com/vllm-project/vllm/pull/73213) | [Bugfix][KV Offload] Match HiSparse's KV layout for non-MLA ... | @javascript-jones | merged | 2026-12-09 | 2026-12-13 |
| [#72178](https://github.com/vllm-project/vllm/pull/72178) | [Bugfix][Kernel] Fix --linear-backend kernel map omissions a... | @gwokhou | open | 2026-12-06 | 2026-12-13 |
| [#73351](https://github.com/vllm-project/vllm/pull/73351) | [Bugfix][KV Offload] Release prior pending commit when looku... | @TongLiu678 | merged | 2026-12-10 | 2026-12-13 |
| [#73729](https://github.com/vllm-project/vllm/pull/73729) | [ROCm][Muse Spark] Monokernel: fused verify and decode tail ... | @azaidy | draft | 2026-12-11 | 2026-12-13 |
| [#73728](https://github.com/vllm-project/vllm/pull/73728) | [ROCm][Perf][Muse Spark] DSpark drafter monokernel: FP8 / 32... | @azaidy | draft | 2026-12-11 | 2026-12-13 |
| [#73321](https://github.com/vllm-project/vllm/pull/73321) | [KV Cache] Revert #67941: refuse mixed page sizes in a multi... | @roigarnettNvidia | merged | 2026-12-10 | 2026-12-13 |
| [#54240](https://github.com/vllm-project/vllm/pull/54240) | [KV Connector] Support piecewise prefix loading in MultiConn... | @z-zanez | merged | 2026-08-28 | 2026-12-13 |
| [#73919](https://github.com/vllm-project/vllm/pull/73919) | [Bugfix][EC] Fix KeyError when a filesystem read lands after... | @Wh-tjsxi | merged | 2026-12-12 | 2026-12-13 |
| [#71778](https://github.com/vllm-project/vllm/pull/71778) | [ROCm][Muse Spark] Monokernel: compile launchers once, fail-... | @mawong-amd | merged | 2026-12-04 | 2026-12-13 |
| [#68970](https://github.com/vllm-project/vllm/pull/68970) | [Bugfix][Model] Skip unbuilt indexer weights in DeepseekV32M... | @devtyagi3909 | merged | 2026-11-20 | 2026-12-13 |
| [#73381](https://github.com/vllm-project/vllm/pull/73381) | [CI][CPU] Avoid deferred PP sampled-token broadcast deadlock... | @hlin99 | merged | 2026-12-10 | 2026-12-13 |
| [#73953](https://github.com/vllm-project/vllm/pull/73953) | [Bugfix][Frontend] Allow empty token IDs only on abort in no... | @OppenL | open | 2026-12-13 | 2026-12-13 |
| [#73946](https://github.com/vllm-project/vllm/pull/73946) | [ROCm][Perf] Integrate iter-67-gelu-mul-fp8-group-quant-fusi... | @mpashkovskii | draft | 2026-12-13 | 2026-12-13 |
| [#71547](https://github.com/vllm-project/vllm/pull/71547) | [Bugfix][EC] Count load completion reports from every Ray ra... | @Mike-AI-Agent | merged | 2026-12-03 | 2026-12-13 |
| [#71548](https://github.com/vllm-project/vllm/pull/71548) | [Bugfix][EC] Fall back when a remote encoding exceeds the CP... | @Mike-AI-Agent | merged | 2026-12-03 | 2026-12-13 |
| [#63568](https://github.com/vllm-project/vllm/pull/63568) | [ROCm][Perf] Add AITER FlashKDA prefill backend for GLM KDA | @eppaneamd | open | 2026-10-25 | 2026-12-13 |
| [#49321](https://github.com/vllm-project/vllm/pull/49321) | [Feature][MoE]W4A16 cold-expert CPU offload via in-graph HIP... | @JartX | draft | 2026-07-21 | 2026-12-13 |
| [#73517](https://github.com/vllm-project/vllm/pull/73517) | [Kernel] Remove gptq_gemm and ExllamaLinearKernel | @yewentao256 | merged | 2026-12-11 | 2026-12-12 |
| [#66944](https://github.com/vllm-project/vllm/pull/66944) | [Bugfix][RL] Stop sparse weight patches from storing NaN mar... | @saikrn112 | merged | 2026-11-11 | 2026-12-12 |
| [#57134](https://github.com/vllm-project/vllm/pull/57134) | [ROCm][Bugfix] Support FP8 KV cache for NoPE sparse MLA | @amd-dlimpus | open | 2026-09-16 | 2026-12-12 |
| [#70436](https://github.com/vllm-project/vllm/pull/70436) | [ROCm][Kernel] Migrate Octave ops to libtorch stable and rem... | @giuseppegrossi | open | 2026-11-27 | 2026-12-12 |
| [#70220](https://github.com/vllm-project/vllm/pull/70220) | [ROCm][Perf] Use CDNA paged attention for dense LBHNC KV cac... | @Super262 | open | 2026-11-26 | 2026-12-12 |
| [#61283](https://github.com/vllm-project/vllm/pull/61283) | [Build] Tag wheels cp311-abi3 and look up release wheel URLs... | @fangchenli | merged | 2026-10-12 | 2026-12-12 |
| [#73394](https://github.com/vllm-project/vllm/pull/73394) | [Bugfix][Frontend] Keep the DP rank on Whisper temperature f... | @dundysm | merged | 2026-12-10 | 2026-12-12 |
| [#73426](https://github.com/vllm-project/vllm/pull/73426) | [Model][Spec Decode] ZAYA1.5-8B-Diffusion: single- and doubl... | @zixi-qi | merged | 2026-12-10 | 2026-12-12 |
| [#68878](https://github.com/vllm-project/vllm/pull/68878) | [Model] Add Kanana-2-v-decide to structured decisions | @zealota | merged | 2026-11-20 | 2026-12-12 |
| [#70304](https://github.com/vllm-project/vllm/pull/70304) | [Bugfix][Parser] Return 400 for malformed Cohere tool schema... | @denelbjohn18 | merged | 2026-11-27 | 2026-12-12 |
| [#69547](https://github.com/vllm-project/vllm/pull/69547) | [ROCm] Check skinny-GEMM kernel launches instead of returnin... | @fululi12 | open | 2026-11-24 | 2026-12-12 |
| [#64424](https://github.com/vllm-project/vllm/pull/64424) | [ROCm] Enable Gemma 4 image-prefix attention in ROCM_SEGMENT... | @big-yellow-duck | open | 2026-10-29 | 2026-12-12 |
| [#70238](https://github.com/vllm-project/vllm/pull/70238) | [ROCm][KV Offload] SimpleCPUOffload: keep the CPU KV cache u... | @Fangzhou-Ai | draft | 2026-11-27 | 2026-12-12 |
| [#60909](https://github.com/vllm-project/vllm/pull/60909) | [Bugfix] Pin long-lived host buffers at their exact size | @lobo235 | open | 2026-10-09 | 2026-12-12 |
| [#72588](https://github.com/vllm-project/vllm/pull/72588) | [Perf][ROCm] Use HIP skinny GEMM for 6–8 W4A16 decode rows o... | @plasticchris | open | 2026-12-08 | 2026-12-12 |
| [#69686](https://github.com/vllm-project/vllm/pull/69686) | [ROCm][RDNA][MoE] Hybrid W4A16 MoE: Triton 3.9 prep | @stoivonen-amd | open | 2026-11-24 | 2026-12-12 |
| [#71180](https://github.com/vllm-project/vllm/pull/71180) | [Bugfix][Frontend] Don't start structured outputs at the fir... | @laviier | merged | 2026-12-02 | 2026-12-12 |
| [#70002](https://github.com/vllm-project/vllm/pull/70002) | [ROCm][Kernel] Migrate skinny gemms to libtorch stable | @giuseppegrossi | merged | 2026-11-25 | 2026-12-12 |
| [#72578](https://github.com/vllm-project/vllm/pull/72578) | [DeepSeek-V4] Stop runtime JIT of CombineTopkSwaIndicesKerne... | @HangruiCao2000 | merged | 2026-12-07 | 2026-12-12 |
| [#71490](https://github.com/vllm-project/vllm/pull/71490) | [Perf][V1] Avoid filling ones tensor in single-token sampler... | @QRMM | merged | 2026-12-03 | 2026-12-12 |
| [#58979](https://github.com/vllm-project/vllm/pull/58979) | [Bugfix][Model] Avoid rank-local compilation of GLM indexer ... | @SiluPanda | merged | 2026-09-28 | 2026-12-12 |
| [#67376](https://github.com/vllm-project/vllm/pull/67376) | [Perf][BatchInvariant] Add generic Hopper matmul fallback | @imthomp | merged | 2026-11-13 | 2026-12-12 |
| [#66200](https://github.com/vllm-project/vllm/pull/66200) | [Bugfix] Use 64-bit row offsets in the block-FP8 Triton GEMM | @waynehacking8 | merged | 2026-11-07 | 2026-12-12 |
| [#71073](https://github.com/vllm-project/vllm/pull/71073) | [Bugfix][Core] Preserve deferred sampling before DP dummy fo... | @Crzax | merged | 2026-12-01 | 2026-12-12 |
| [#70371](https://github.com/vllm-project/vllm/pull/70371) | [Bugfix][Batch Invariance] Make CUDA reduce-scatter independ... | @brucechen-ux | merged | 2026-11-27 | 2026-12-12 |
| [#73389](https://github.com/vllm-project/vllm/pull/73389) | [Doc] Document peer-to-peer weight loading and RL rollout fa... | @aoshen02 | merged | 2026-12-10 | 2026-12-12 |
| [#71891](https://github.com/vllm-project/vllm/pull/71891) | [Recipe][ROCm] DeepSeek-V4.1-Flash MI355X AgentX PD disaggre... | @whx-sjtu | merged | 2026-12-04 | 2026-12-12 |
| [#69180](https://github.com/vllm-project/vllm/pull/69180) | [Spec Decode][Mamba] GDN ReplaySSM for Qwen3.5/3.6 speculati... | @jhaotingc | merged | 2026-11-21 | 2026-12-12 |
| [#60732](https://github.com/vllm-project/vllm/pull/60732) | [Bugfix][DBO] Plan DSA indexer schedule for the microbatch's... | @aniravich | merged | 2026-10-08 | 2026-12-12 |
| [#71530](https://github.com/vllm-project/vllm/pull/71530) | [HiSparse][HY4 Flash] Fix fp8_ds_mla KV cache with HiSparse | @yeshihai | merged | 2026-12-03 | 2026-12-12 |
| [#69538](https://github.com/vllm-project/vllm/pull/69538) | [Perf][Attention] Apply the causal sliding window in the V l... | @devanshi-code18 | merged | 2026-11-24 | 2026-12-12 |
| [#73737](https://github.com/vllm-project/vllm/pull/73737) | [CI][ROCm] Spawn engine processes in the AMD V1 Attention st... | @stoivonen-amd | merged | 2026-12-11 | 2026-12-11 |
| [#69442](https://github.com/vllm-project/vllm/pull/69442) | [ROCm] Bump AITER to v0.1.30.post2 | @josh-schell-amd | merged | 2026-11-23 | 2026-12-11 |
| [#73689](https://github.com/vllm-project/vllm/pull/73689) | [CI][ROCm] Allow 1.25% PPL tolerance for Qwen2.5-VL-3B with ... | @stefankoncarevic | merged | 2026-12-11 | 2026-12-11 |
| [#55098](https://github.com/vllm-project/vllm/pull/55098) | [ROCm] Route AWQ linear through choose_mp_linear_kernel | @mgehre-amd | merged | 2026-09-03 | 2026-12-11 |
| [#65154](https://github.com/vllm-project/vllm/pull/65154) | [Bugfix][XPU] Make layer_norm batch invariant under VLLM_BAT... | @tzielinski-habana | merged | 2026-11-02 | 2026-12-11 |
| [#71064](https://github.com/vllm-project/vllm/pull/71064) | [Bugfix][CPU] Fix FP16 GDN prefill crash from CUDA-only stat... | @Rakul-Chauhan | merged | 2026-12-01 | 2026-12-11 |
| [#72349](https://github.com/vllm-project/vllm/pull/72349) | [Perf][Spec Decode] Qwen3 DFlash/DSpark draft: fuse QK-norm/... | @gau-nernst | merged | 2026-12-07 | 2026-12-11 |
| [#65280](https://github.com/vllm-project/vllm/pull/65280) | [XPU] Support Extensible KV cache | @zhenwei-intel | merged | 2026-11-03 | 2026-12-11 |
| [#71603](https://github.com/vllm-project/vllm/pull/71603) | [Bugfix][Hy4] Fix PP buffer slicing for M-RoPE positions | @anolbn | merged | 2026-12-03 | 2026-12-11 |
| [#69719](https://github.com/vllm-project/vllm/pull/69719) | [ROCm][CI] Add an aiter unified attention decode test mirror... | @aarushjain29 | merged | 2026-11-24 | 2026-12-11 |
| [#70311](https://github.com/vllm-project/vllm/pull/70311) | [ROCm][Perf] Fuse GeluAndMul(tanh) with per-token FP8 quanti... | @mpashkovskii | merged | 2026-11-27 | 2026-12-11 |
| [#65554](https://github.com/vllm-project/vllm/pull/65554) | [Bugfix] Fix startup illegal memory access from unaligned ex... | @xsxszab | merged | 2026-11-04 | 2026-12-10 |
| [#73171](https://github.com/vllm-project/vllm/pull/73171) | [ROCm][CI] Add Attention Kernels steps for Strix Halo and R9... | @aarushjain29 | merged | 2026-12-09 | 2026-12-10 |
| [#73399](https://github.com/vllm-project/vllm/pull/73399) | [Bugfix][CI] Wait for KV checksum copies in test_kv_checksum... | @mirza-halilcevic | merged | 2026-12-10 | 2026-12-10 |
| [#52979](https://github.com/vllm-project/vllm/pull/52979) | [ROCm][MoE] Pack UE8M0 scales directly in Triton silu_mul_qu... | @AndreasKaratzas | merged | 2026-08-19 | 2026-12-10 |
| [#73270](https://github.com/vllm-project/vllm/pull/73270) | [ROCm] Add include/hipccl to the LMCache HIP build | @AndreasKaratzas | merged | 2026-12-10 | 2026-12-10 |
| [#69266](https://github.com/vllm-project/vllm/pull/69266) | [ROCm][Perf] QSA: run FP8 K/V sparse attention as FP8 MFMA o... | @mjkvaak-amd | merged | 2026-11-22 | 2026-12-10 |
| [#60911](https://github.com/vllm-project/vllm/pull/60911) | [ROCm][Bugfix] Fix mixed-ROCm import crash while preserving ... | @hyjuunn | merged | 2026-10-09 | 2026-12-10 |
| [#70085](https://github.com/vllm-project/vllm/pull/70085) | [Bugfix][ROCm] Skip unavailable all-reduce fusion without AI... | @lunarwhite | merged | 2026-11-26 | 2026-12-10 |
| [#70087](https://github.com/vllm-project/vllm/pull/70087) | [ROCm][AITER] Support in-place fused add RMSNorm | @lunarwhite | merged | 2026-11-26 | 2026-12-10 |
| [#70550](https://github.com/vllm-project/vllm/pull/70550) | [Bugfix] Clear the pending CUDA/HIP error after a failed hos... | @AndreasKaratzas | merged | 2026-11-28 | 2026-12-09 |
| [#72507](https://github.com/vllm-project/vllm/pull/72507) | [ROCm][CI] Run the Qwen4Exp monokernel tests on a whole MI35... | @mirza-halilcevic | merged | 2026-12-07 | 2026-12-09 |
| [#67327](https://github.com/vllm-project/vllm/pull/67327) | [Feat] [AMD] ultraquant: Add MTP verify decode | @amd-preetesh | merged | 2026-11-12 | 2026-12-09 |
| [#71402](https://github.com/vllm-project/vllm/pull/71402) | [ROCm][Perf] Add quantized FlyDSL all-reduce for large eager... | @mpashkovskii | merged | 2026-12-02 | 2026-12-09 |
| [#72893](https://github.com/vllm-project/vllm/pull/72893) | [Bugfix][MRV2] Set the current stream before the model runne... | @bogdan-petkovic | merged | 2026-12-08 | 2026-12-09 |
| [#66095](https://github.com/vllm-project/vllm/pull/66095) | [Build] Rewrite CUDA arch selection per target and preserve ... | @Harry-Chen | merged | 2026-11-06 | 2026-12-09 |
| [#69950](https://github.com/vllm-project/vllm/pull/69950) | [ROCm][Kernel] Migrate quick reduce to libtorch stable | @giuseppegrossi | merged | 2026-11-25 | 2026-12-09 |
| [#67354](https://github.com/vllm-project/vllm/pull/67354) | [CI][ROCm] Mirror PP equivalence tests on AMD | @AndreasKaratzas | merged | 2026-11-13 | 2026-12-08 |
| [#69172](https://github.com/vllm-project/vllm/pull/69172) | [ROCm][Kimi-K3.1] amd_kernels routes for Kimi-K3.1-Pro TP8/D... | @Fangzhou-Ai | merged | 2026-11-21 | 2026-12-08 |
| [#68124](https://github.com/vllm-project/vllm/pull/68124) | [ROCm][Perf][DSv4.1] Mono: tuned K1/K2 for every compress ra... | @ZhengGong-amd | merged | 2026-11-17 | 2026-12-08 |
| [#71880](https://github.com/vllm-project/vllm/pull/71880) | [CI] Fix flaky encoder CUDA graph check in the Mooncake EC E... | @gchinora | merged | 2026-12-04 | 2026-12-08 |
| [#72230](https://github.com/vllm-project/vllm/pull/72230) | [Bugfix][ROCm] Octave KV: no scratch in RDNA decode kernels ... | @JartX | merged | 2026-12-06 | 2026-12-08 |
| [#70882](https://github.com/vllm-project/vllm/pull/70882) | [ROCm] Support `nvfp4_per_token` quantization on MI350, used... | @fxmarty-amd | merged | 2026-11-30 | 2026-12-08 |

## sglang (Upstream Watch)
Repo: `sgl-project/sglang` | Last collected: 2026-12-13T23:17:18Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#48679](https://github.com/sgl-project/sglang/pull/48679) | [Feat] scheduler: Include per-request time stats in schedule... | @saitarrun | open | 2026-11-05 | 2026-12-13 |
| [#55555](https://github.com/sgl-project/sglang/pull/55555) | [Perf] mamba: Add an opt-in prompt-end checkpoint at checkpo... | @mickqian | open | 2026-12-05 | 2026-12-13 |
| [#51066](https://github.com/sgl-project/sglang/pull/51066) | [Perf] spec: one launch each for the verify commit's conv-wi... | @YAMY1234 | open | 2026-11-17 | 2026-12-13 |
| [#54313](https://github.com/sgl-project/sglang/pull/54313) | [Feat] scheduler: Support priority scheduling with the short... | @phphlio1 | open | 2026-12-01 | 2026-12-13 |
| [#53436](https://github.com/sgl-project/sglang/pull/53436) | [Perf] gemma4: Replace dense one_hot with F.embedding in Gem... | @KaKasher | open | 2026-11-26 | 2026-12-13 |
| [#52061](https://github.com/sgl-project/sglang/pull/52061) | [Fix] triton: Add constexpr wrapping for next_power_of_2 and... | @labAxiaoming | open | 2026-11-21 | 2026-12-13 |
| [#46906](https://github.com/sgl-project/sglang/pull/46906) | [Feat] dflash: Support Bolt E4B NVFP4 DFlash checkpoints | @rystewart-nvidia | open | 2026-10-28 | 2026-12-13 |
| [#55653](https://github.com/sgl-project/sglang/pull/55653) | [Fix] mem_cache: Free hybrid window rows that no stored stat... | @alphabetc1 | open | 2026-12-05 | 2026-12-13 |
| [#57809](https://github.com/sgl-project/sglang/pull/57809) | [Fix] [Apple] mlx: Forward --trust-remote-code to mlx-lm's l... | @CuriousDima | open | 2026-12-13 | 2026-12-13 |
| [#57810](https://github.com/sgl-project/sglang/pull/57810) | [Fix] spec: Fold the GDN ReplaySSM ring on every commit unde... | @mani1106 | draft | 2026-12-13 | 2026-12-13 |
| [#57078](https://github.com/sgl-project/sglang/pull/57078) | [Perf] [AMD] muse-spark: Run gfx950 decode layers on TLX col... | @zztbit | open | 2026-12-10 | 2026-12-13 |
| [#56728](https://github.com/sgl-project/sglang/pull/56728) | [Fix] [SM100] flashinfer-autotune: Skip solo warmup forward ... | @shangrilar | open | 2026-12-09 | 2026-12-13 |
| [#56096](https://github.com/sgl-project/sglang/pull/56096) | [Perf] [AMD] muse-spark: Run the attention and DFlash draft ... | @RolaoDenthu | open | 2026-12-07 | 2026-12-13 |
| [#37918](https://github.com/sgl-project/sglang/pull/37918) | [Feat] diffusion: Apply, validate and roll back calibrated r... | @mickqian | open | 2026-09-04 | 2026-12-13 |
| [#55481](https://github.com/sgl-project/sglang/pull/55481) | [Feat] HiCache: support token-scaled FP4 KV caches (MHAToken... | @vincentzed | open | 2026-12-05 | 2026-12-13 |
| [#51371](https://github.com/sgl-project/sglang/pull/51371) | [Perf] DSpark: reuse the accept's target probs for the simul... | @zijiexia | open | 2026-11-18 | 2026-12-13 |
| [#57808](https://github.com/sgl-project/sglang/pull/57808) | [Perf] dsv41-flash: Score a verification request's candidate... | @zijiexia | open | 2026-12-13 | 2026-12-13 |
| [#57804](https://github.com/sgl-project/sglang/pull/57804) | [Feat] kv: Choose the unified page layout by flag, and admit... | @caihuali95 | draft | 2026-12-13 | 2026-12-13 |
| [#57807](https://github.com/sgl-project/sglang/pull/57807) | [Test] kv: Qualify layer-major Triton, model parity and HiCa... | @caihuali95 | draft | 2026-12-13 | 2026-12-13 |
| [#57798](https://github.com/sgl-project/sglang/pull/57798) | [Refactor] kv: Decide host copies, bands and planned entries... | @caihuali95 | draft | 2026-12-13 | 2026-12-13 |
| [#57805](https://github.com/sgl-project/sglang/pull/57805) | [Feat] kv: Lay MHA, window and plain MLA sub-pools out layer... | @caihuali95 | draft | 2026-12-13 | 2026-12-13 |
| [#57801](https://github.com/sgl-project/sglang/pull/57801) | [Refactor] kv: Lay out every token sub-pool from its declare... | @caihuali95 | draft | 2026-12-13 | 2026-12-13 |
| [#57802](https://github.com/sgl-project/sglang/pull/57802) | [Refactor] kv: Place a fused draft as declared parts | @caihuali95 | draft | 2026-12-13 | 2026-12-13 |
| [#57803](https://github.com/sgl-project/sglang/pull/57803) | [Feat] kv: Keep one more part in every token sub-pool | @caihuali95 | draft | 2026-12-13 | 2026-12-13 |
| [#57796](https://github.com/sgl-project/sglang/pull/57796) | [Feat] disaggregation: A unified decode checks its prefill's... | @caihuali95 | draft | 2026-12-13 | 2026-12-13 |
| [#57799](https://github.com/sgl-project/sglang/pull/57799) | [Feat] kv: Declared parts, their row families and the three ... | @caihuali95 | draft | 2026-12-13 | 2026-12-13 |
| [#57797](https://github.com/sgl-project/sglang/pull/57797) | [Refactor] kv: Read every token view's rows from its unit la... | @caihuali95 | draft | 2026-12-13 | 2026-12-13 |
| [#57800](https://github.com/sgl-project/sglang/pull/57800) | [Test] kv: Pin each packing rule's bytes with a literal orac... | @caihuali95 | draft | 2026-12-13 | 2026-12-13 |
| [#57806](https://github.com/sgl-project/sglang/pull/57806) | [Feat] kv: Serve layer-major MHA, window and MLA pages with ... | @caihuali95 | draft | 2026-12-13 | 2026-12-13 |
| [#56010](https://github.com/sgl-project/sglang/pull/56010) | [Perf] dspark: Split dense top-p accept sampling across the ... | @nvsamlu | open | 2026-12-07 | 2026-12-13 |
| [#49014](https://github.com/sgl-project/sglang/pull/49014) | [Feat] nemotron_labs_diffusion: Add self-speculative decodin... | @rystewart-nvidia | open | 2026-11-07 | 2026-12-13 |
| [#55896](https://github.com/sgl-project/sglang/pull/55896) | [Feat] hicache: Add int8 temporal state storage for MambaPoo... | @Kh4L | open | 2026-12-07 | 2026-12-13 |
| [#57792](https://github.com/sgl-project/sglang/pull/57792) | [Feat] attention: The DFlash, DLLM and HIP readers take page... | @caihuali95 | draft | 2026-12-13 | 2026-12-13 |
| [#57787](https://github.com/sgl-project/sglang/pull/57787) | [Feat] attention: Triton verify kernels read K/V rows paged | @caihuali95 | draft | 2026-12-13 | 2026-12-13 |
| [#57786](https://github.com/sgl-project/sglang/pull/57786) | [Feat] attention: Triton reads K/V rows paged where a layout... | @caihuali95 | draft | 2026-12-13 | 2026-12-13 |
| [#57784](https://github.com/sgl-project/sglang/pull/57784) | [Feat] attention: Triton decode and extend read paged K/V vi... | @caihuali95 | draft | 2026-12-13 | 2026-12-13 |
| [#51604](https://github.com/sgl-project/sglang/pull/51604) | [Perf] dspark: Split the eager verify accept over a TP2 grou... | @zcnrex | merged | 2026-11-19 | 2026-12-13 |
| [#47413](https://github.com/sgl-project/sglang/pull/47413) | [Fix] deterministic: Batch-invariant Kimi Delta Attention | @aarnetalman | open | 2026-10-30 | 2026-12-13 |
| [#57764](https://github.com/sgl-project/sglang/pull/57764) | [Fix] kvcache: Triton KV readers and writers widen a slot be... | @caihuali95 | draft | 2026-12-13 | 2026-12-13 |
| [#57763](https://github.com/sgl-project/sglang/pull/57763) | [Fix] attention: The CUDA fused RoPE store requires one row ... | @caihuali95 | draft | 2026-12-13 | 2026-12-13 |
| [#46059](https://github.com/sgl-project/sglang/pull/46059) | [Fix] [AMD] qwen3_5: Rotate the online MXFP4 GDN projections... | @omirosh | open | 2026-10-23 | 2026-12-13 |
| [#57359](https://github.com/sgl-project/sglang/pull/57359) | [Doc] [AMD] glm-5.2: PD disaggregation on MI355X with the SG... | @jiejingzhangamd | merged | 2026-12-11 | 2026-12-13 |
| [#54788](https://github.com/sgl-project/sglang/pull/54788) | [Feat] model/ergo: Add host-backed routed experts for single... | @JustinTong0323 | open | 2026-12-02 | 2026-12-13 |
| [#55136](https://github.com/sgl-project/sglang/pull/55136) | [Perf] [AMD] muse-spark: Use a wider tile in the MXFP4 row q... | @RolaoDenthu | open | 2026-12-03 | 2026-12-13 |
| [#56218](https://github.com/sgl-project/sglang/pull/56218) | [Perf] [AMD] dflash: Fuse the Domino corrector rollout launc... | @kevin-mii | open | 2026-12-08 | 2026-12-13 |
| [#56315](https://github.com/sgl-project/sglang/pull/56315) | [Perf] diffusion: Fuse Cosmos3-LiDAR QK L2-norm, AxialRoPE, ... | @jiayaozhang | open | 2026-12-08 | 2026-12-13 |
| [#51068](https://github.com/sgl-project/sglang/pull/51068) | [Perf] hicache: split HiCache Mamba state loads over a CTA q... | @YAMY1234 | open | 2026-11-17 | 2026-12-13 |
| [#56948](https://github.com/sgl-project/sglang/pull/56948) | [Perf] [NVIDIA] dsv4: write fp8 q directly from the norm+RoP... | @cognaiger9 | open | 2026-12-10 | 2026-12-13 |
| [#50953](https://github.com/sgl-project/sglang/pull/50953) | [Perf] disagg: Build PD DCP Mooncake descriptors from NumPy ... | @YAMY1234 | merged | 2026-11-17 | 2026-12-13 |
| [#46632](https://github.com/sgl-project/sglang/pull/46632) | [Perf] [NVIDIA] qwen3.8: Fuse MoE finalize with the shared-e... | @YAMY1234 | merged | 2026-10-26 | 2026-12-13 |
| [#51054](https://github.com/sgl-project/sglang/pull/51054) | [Perf] spec: compute the compact verify support's top-p boun... | @YAMY1234 | merged | 2026-11-17 | 2026-12-13 |
| [#51055](https://github.com/sgl-project/sglang/pull/51055) | [Perf] graph: stage graph inputs through a copy plan cached ... | @YAMY1234 | merged | 2026-11-17 | 2026-12-13 |
| [#51053](https://github.com/sgl-project/sglang/pull/51053) | [Perf] spec: add a tiled GDN ReplaySSM compact commit | @YAMY1234 | merged | 2026-11-17 | 2026-12-13 |
| [#51062](https://github.com/sgl-project/sglang/pull/51062) | [Perf] hicache: run the per-layer HiCache KV load on a confi... | @YAMY1234 | merged | 2026-11-17 | 2026-12-13 |
| [#51058](https://github.com/sgl-project/sglang/pull/51058) | [Perf] hicache: fetch a host-only Mamba state beside its anc... | @YAMY1234 | merged | 2026-11-17 | 2026-12-13 |
| [#51056](https://github.com/sgl-project/sglang/pull/51056) | [Perf] forward: build a text-only extend batch's mrope rows ... | @YAMY1234 | merged | 2026-11-17 | 2026-12-13 |
| [#51051](https://github.com/sgl-project/sglang/pull/51051) | [Perf] spec: sample the EAGLE verify tree over multiple CTAs | @YAMY1234 | merged | 2026-11-17 | 2026-12-13 |
| [#51059](https://github.com/sgl-project/sglang/pull/51059) | [Perf] hicache: back Mamba side-state rows up with a stream-... | @YAMY1234 | merged | 2026-11-17 | 2026-12-13 |
| [#55921](https://github.com/sgl-project/sglang/pull/55921) | [Feat] pd: Speak a versioned control-plane wire format on Mo... | @jambow0320 | merged | 2026-12-07 | 2026-12-13 |
| [#52890](https://github.com/sgl-project/sglang/pull/52890) | [Fix] hicache: Drain cache-mode PP storage queues only up to... | @YAMY1234 | merged | 2026-11-24 | 2026-12-13 |
| [#52741](https://github.com/sgl-project/sglang/pull/52741) | [Fix] disaggregation: Stage a PP prefill's KV by position wh... | @YAMY1234 | merged | 2026-11-24 | 2026-12-13 |
| [#52197](https://github.com/sgl-project/sglang/pull/52197) | [Fix] pp: Send async host messages with RecordFunctions off ... | @YAMY1234 | merged | 2026-11-22 | 2026-12-13 |
| [#49824](https://github.com/sgl-project/sglang/pull/49824) | [Fix] realtime: Preserve omitted transcription settings in p... | @shub-garg | merged | 2026-11-11 | 2026-12-13 |
| [#54703](https://github.com/sgl-project/sglang/pull/54703) | [Fix] quantization: Skip FP8 requantization for identical sc... | @labAxiaoming | merged | 2026-12-02 | 2026-12-13 |
| [#50350](https://github.com/sgl-project/sglang/pull/50350) | [Feat] scheduler: Allow priority preemption under unified me... | @tanish-malekar | open | 2026-11-13 | 2026-12-13 |
| [#56148](https://github.com/sgl-project/sglang/pull/56148) | [Perf] torch_symm_mem: Per-device all-reduce cutoff and size... | @zijiexia | merged | 2026-12-08 | 2026-12-13 |
| [#55498](https://github.com/sgl-project/sglang/pull/55498) | [Perf] [AMD] muse-spark: Fuse the split-K QKV and router/poo... | @plotfi | open | 2026-12-05 | 2026-12-13 |
| [#54704](https://github.com/sgl-project/sglang/pull/54704) | [Feat] diffusion/pi05: Accept RTC guidance in action request... | @ChihTsungLu | merged | 2026-12-02 | 2026-12-13 |
| [#56438](https://github.com/sgl-project/sglang/pull/56438) | [Feat] flashinfer-autotune: Use the per-rank managed v2 stor... | @leejnau | merged | 2026-12-08 | 2026-12-13 |
| [#57689](https://github.com/sgl-project/sglang/pull/57689) | [Fix] server-args: Preserve eager prefill headroom with DP a... | @alphabetc1 | merged | 2026-12-13 | 2026-12-13 |
| [#54989](https://github.com/sgl-project/sglang/pull/54989) | [Fix] mamba: Preserve prompt-tail checkpoints after prefix f... | @alphabetc1 | merged | 2026-12-03 | 2026-12-13 |
| [#54807](https://github.com/sgl-project/sglang/pull/54807) | [Feat] model/ergo: Enable guarded Prims-TS attention and pro... | @JustinTong0323 | open | 2026-12-02 | 2026-12-13 |
| [#55145](https://github.com/sgl-project/sglang/pull/55145) | [Fix] Diffusion: Keep auto residency consistent on cold Hub ... | @mickqian | merged | 2026-12-03 | 2026-12-13 |
| [#56712](https://github.com/sgl-project/sglang/pull/56712) | [Perf] hisparse: Copy speculative misses in host-address ord... | @huangtingwei9988 | open | 2026-12-09 | 2026-12-13 |
| [#57045](https://github.com/sgl-project/sglang/pull/57045) | [Fix] kvcache: Skip reserved slot 0 writes in fused_fp8_qkv_... | @Ronnie-Rui | merged | 2026-12-10 | 2026-12-13 |
| [#54831](https://github.com/sgl-project/sglang/pull/54831) | [Doc] cookbook: Reorganize sidebar and add interactive model... | @rwang5203 | merged | 2026-12-02 | 2026-12-13 |
| [#57718](https://github.com/sgl-project/sglang/pull/57718) | [Perf] [AMD] sampling: Skip the vocabulary-wide sort for top... | @G1en-114 | open | 2026-12-13 | 2026-12-13 |
| [#52822](https://github.com/sgl-project/sglang/pull/52822) | [Perf] [NVIDIA] attention: Add opt-in FlashTopK prefill inde... | @Ma1oneZhang | open | 2026-11-24 | 2026-12-13 |
| [#57139](https://github.com/sgl-project/sglang/pull/57139) | [Fix] diffusion: Enforce local media paths and action image ... | @mickqian | merged | 2026-12-11 | 2026-12-13 |
| [#57424](https://github.com/sgl-project/sglang/pull/57424) | [Fix] diffusion-residency: Run mixed-dtype component uses on... | @mickqian | merged | 2026-12-12 | 2026-12-13 |
| [#57558](https://github.com/sgl-project/sglang/pull/57558) | [Fix] diffusion: Keep permanent layerwise layers on the devi... | @mickqian | merged | 2026-12-12 | 2026-12-13 |
| [#57586](https://github.com/sgl-project/sglang/pull/57586) | [Fix] diffusion: Gate the Ulysses copy-engine transport on a... | @mickqian | merged | 2026-12-13 | 2026-12-13 |
| [#56178](https://github.com/sgl-project/sglang/pull/56178) | [Perf] [AMD] dflash: Kimi-K3.1 MI35x runtime master with dra... | @kevin-mii | open | 2026-12-08 | 2026-12-13 |
| [#54690](https://github.com/sgl-project/sglang/pull/54690) | [Feat] [AMD] dsa: Wire opt-in mxfp4_ds_mla latent KV cache f... | @matthewygf | open | 2026-12-02 | 2026-12-13 |
| [#57708](https://github.com/sgl-project/sglang/pull/57708) | [Feat] [AMD] dsa: Enable DCP > 1 for mxfp4_ds_mla latent KV ... | @matthewygf | draft | 2026-12-13 | 2026-12-13 |
| [#55187](https://github.com/sgl-project/sglang/pull/55187) | [Perf] dspark: Run 5-step Markov and verify accept on NVLink... | @weireweire | open | 2026-12-04 | 2026-12-13 |
| [#57707](https://github.com/sgl-project/sglang/pull/57707) | [Fix] model_loader: Reject a checkpoint wider than the shard... | @ankitgala007 | open | 2026-12-13 | 2026-12-13 |
| [#56899](https://github.com/sgl-project/sglang/pull/56899) | [Feat] deepseek-v4: Add compressor_ops plugin binding to low... | @weireweire | merged | 2026-12-10 | 2026-12-13 |
| [#56165](https://github.com/sgl-project/sglang/pull/56165) | [Fix] VLM: Keep Kimi-K2.5/K3 image preprocessing on the GPU ... | @mickqian | merged | 2026-12-08 | 2026-12-13 |
| [#54178](https://github.com/sgl-project/sglang/pull/54178) | [Feat] [AMD] dsa: Add MXFP4 latent KV encoder and Triton spa... | @matthewygf | merged | 2026-11-30 | 2026-12-13 |
| [#57652](https://github.com/sgl-project/sglang/pull/57652) | [Chore] [AMD] monokernels: Pin sgl-amd-mono at 5956eaf9 | @sglang-bot | open | 2026-12-13 | 2026-12-13 |
| [#49283](https://github.com/sgl-project/sglang/pull/49283) | [Perf] [AMD] deepseek-v4.1: Run the closed mHC seams through... | @amd-pedghazi | merged | 2026-11-09 | 2026-12-13 |
| [#57451](https://github.com/sgl-project/sglang/pull/57451) | [Feat] [AMD] profiler: Support rocprofv3 --selected-regions ... | @zx3xyy | merged | 2026-12-12 | 2026-12-13 |
| [#57025](https://github.com/sgl-project/sglang/pull/57025) | [CI] [AMD] agentx: Sync nightly recipes with InferenceX main | @michaelzhang-ai | merged | 2026-12-10 | 2026-12-12 |
| [#49552](https://github.com/sgl-project/sglang/pull/49552) | [Feat] diffusion/model: Support MiniMaxAI/MiniMax-H3-Image | @yz-wqf | merged | 2026-11-10 | 2026-12-12 |
| [#54696](https://github.com/sgl-project/sglang/pull/54696) | [Perf] attention: Load V in K's orientation for single-reque... | @yz-wqf | merged | 2026-12-02 | 2026-12-12 |
| [#56443](https://github.com/sgl-project/sglang/pull/56443) | [Perf] [AMD] dsa: Prefill indexer top-k without the logits m... | @kevin-mii | merged | 2026-12-08 | 2026-12-12 |
| [#49506](https://github.com/sgl-project/sglang/pull/49506) | [Perf] [AMD] carv2: Fused all-reduce + add + RMSNorm for cus... | @mqhc2020 | merged | 2026-11-10 | 2026-12-11 |
| [#49784](https://github.com/sgl-project/sglang/pull/49784) | [Fix] dsv4: Turn the V4.1 candidate scheme off when candidat... | @Eliaaazzz | merged | 2026-11-11 | 2026-12-11 |
| [#56376](https://github.com/sgl-project/sglang/pull/56376) | [Feat] flashinfer-autotune: Use the per-rank managed v2 stor... | @leejnau | merged | 2026-12-08 | 2026-12-11 |
| [#54692](https://github.com/sgl-project/sglang/pull/54692) | [Feat] model: Add core Day-0 support for Amazon Ergo | @JustinTong0323 | merged | 2026-12-02 | 2026-12-11 |
| [#57247](https://github.com/sgl-project/sglang/pull/57247) | [Fix] [AMD] dflash: Skip the SWA draft verify path for MLA d... | @zx3xyy | merged | 2026-12-11 | 2026-12-11 |
| [#55475](https://github.com/sgl-project/sglang/pull/55475) | [Fix] [AMD] jit: Fall back to rocminfo for compile targets | @zx3xyy | merged | 2026-12-04 | 2026-12-11 |
| [#54581](https://github.com/sgl-project/sglang/pull/54581) | [Feat] [SM80] deepseek_v4: Decode e4m3 bytes in the KV dequa... | @syang-genai | merged | 2026-12-02 | 2026-12-11 |
| [#44702](https://github.com/sgl-project/sglang/pull/44702) | [Feat] model-loader: Add model-aware checkpoint shard select... | @Niubility12133 | merged | 2026-10-16 | 2026-12-11 |
| [#55616](https://github.com/sgl-project/sglang/pull/55616) | [Fix] sampling: Import Self from typing_extensions for Pytho... | @Arist12 | merged | 2026-12-05 | 2026-12-11 |
| [#56537](https://github.com/sgl-project/sglang/pull/56537) | [Perf] [AMD] dsa: fold the DCP top-k localize-compact into t... | @kevin-mii | merged | 2026-12-09 | 2026-12-10 |
| [#56547](https://github.com/sgl-project/sglang/pull/56547) | [Perf] [AMD] dsa: Address gfx950 sparse MLA KV rows with 64-... | @kevin-mii | merged | 2026-12-09 | 2026-12-10 |
| [#41573](https://github.com/sgl-project/sglang/pull/41573) | [Fix] [AMD] mimo-v2.6: Enable MXFP4 on ROCm | @pbkowalski | merged | 2026-09-28 | 2026-12-10 |
| [#53424](https://github.com/sgl-project/sglang/pull/53424) | [Perf] [AMD] dsa: Enable --enable-dsa-fp4-indexer on DCP1 fo... | @yuychang | merged | 2026-11-26 | 2026-12-10 |
| [#53817](https://github.com/sgl-project/sglang/pull/53817) | [Feat] plugins: [RSI] Add opt-in forward hot reload for kern... | @Monstertail | merged | 2026-11-29 | 2026-12-10 |
| [#56745](https://github.com/sgl-project/sglang/pull/56745) | [Fix] [AMD] dsv4: Share breakable prefill-graph metadata row... | @akao-amd | merged | 2026-12-09 | 2026-12-10 |
| [#55412](https://github.com/sgl-project/sglang/pull/55412) | [Fix] [AMD] docker: Bump TileLang to v0.1.14 for its HIP stu... | @aarnetalman | merged | 2026-12-04 | 2026-12-09 |
| [#56689](https://github.com/sgl-project/sglang/pull/56689) | [Fix] qwen4_exp: Read the AITER switch through use_aiter() | @nvpohanh | merged | 2026-12-09 | 2026-12-09 |

## triton (Upstream Watch)
Repo: `triton-lang/triton` | Last collected: 2026-12-13T23:17:24Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#13246](https://github.com/triton-lang/triton/pull/13246) | [AMD] Drop the per-element NaN select after scaled upcasts o... | @njriasan | open | 2026-12-12 | 2026-12-12 |
| [#13236](https://github.com/triton-lang/triton/pull/13236) | [AMD] Fold negated accumulator into the WMMA C modifier | @zhanglx13 | draft | 2026-12-12 | 2026-12-12 |
| [#13234](https://github.com/triton-lang/triton/pull/13234) | [AMD] [gfx1251] gfx1251 target basic enablement | @erizheng-amd | open | 2026-12-11 | 2026-12-11 |
| [#13233](https://github.com/triton-lang/triton/pull/13233) | [AMD] Propagate AxisInfo through amdg.buffer_load results | @haowu14 | open | 2026-12-11 | 2026-12-11 |
| [#13232](https://github.com/triton-lang/triton/pull/13232) | [AMD][GSan] Initial GSan support for gfx1250 | @willghatch | open | 2026-12-11 | 2026-12-11 |
| [#13173](https://github.com/triton-lang/triton/pull/13173) | [AMD] Account for native MXFP4 accuracy in gfx1250 matmul te... | @erizheng-amd | merged | 2026-12-08 | 2026-12-11 |
| [#13193](https://github.com/triton-lang/triton/pull/13193) | [AMD] Enable intra-wave atomic reduction on gfx1250 | @umangyadav | open | 2026-12-10 | 2026-12-11 |
| [#13132](https://github.com/triton-lang/triton/pull/13132) | [AMD][GLUON] Count ds_read_tr* bank conflicts on the address... | @njriasan | open | 2026-12-05 | 2026-12-11 |
| [#12133](https://github.com/triton-lang/triton/pull/12133) | [AMD] Allow chain-dot detection across one level of scf.if | @amd-sonsingh | open | 2026-10-05 | 2026-12-10 |
| [#13203](https://github.com/triton-lang/triton/pull/13203) | [AMD] Verify row-major shared layout for TDM load/store into... | @tnguyeng | open | 2026-12-10 | 2026-12-10 |
| [#12948](https://github.com/triton-lang/triton/pull/12948) | [AMD] Fix signed tl.atomic_max / tl.atomic_min in intra-wave... | @shotsan | merged | 2026-11-25 | 2026-12-10 |
| [#13200](https://github.com/triton-lang/triton/pull/13200) | [AMD] Fuse TDM subtiled loads into whole-tile copies | @plognjen | open | 2026-12-10 | 2026-12-10 |
| [#12967](https://github.com/triton-lang/triton/pull/12967) | [AMD] Lower eviction_policy in tt.cache_policy to LLVM IR | @znwang-gpu | open | 2026-11-27 | 2026-12-10 |
| [#12877](https://github.com/triton-lang/triton/pull/12877) | [AMD] Enable ConSan on gfx950 with warp-scheduling guards | @Max191 | open | 2026-11-20 | 2026-12-10 |
| [#13062](https://github.com/triton-lang/triton/pull/13062) | [AMD] Saturate nested loop trip count in range analysis | @Liang-jianhao97 | merged | 2026-12-03 | 2026-12-10 |
| [#13128](https://github.com/triton-lang/triton/pull/13128) | [AMD] Use shapePerCTA in AMDRotatingSharedEncodingAttr::toLi... | @djsaunde | open | 2026-12-05 | 2026-12-10 |
| [#13069](https://github.com/triton-lang/triton/pull/13069) | [AMD] Convert bool loads and stores to buffer ops | @reger-men | open | 2026-12-03 | 2026-12-10 |
| [#12734](https://github.com/triton-lang/triton/pull/12734) | [AMD]Support FP6 in Gluon on CDNA4 | @knwng | draft | 2026-11-13 | 2026-12-10 |
| [#12233](https://github.com/triton-lang/triton/pull/12233) | [AMD] Support scheduling and LDS prefetch for sliced GEMM ke... | @plognjen | merged | 2026-10-12 | 2026-12-09 |
| [#13174](https://github.com/triton-lang/triton/pull/13174) | [AMD] Prevent overflow when checking buffer offsets | @hgl71964 | merged | 2026-12-08 | 2026-12-09 |
| [#12938](https://github.com/triton-lang/triton/pull/12938) | [AMD] Fix multi-instruction partitioned TDM copies across CT... | @PMylon | merged | 2026-11-24 | 2026-12-09 |
| [#13072](https://github.com/triton-lang/triton/pull/13072) | [AMD][NFC] Clean up the FpToFpOp lowering | @umangyadav | merged | 2026-12-03 | 2026-12-09 |
| [#13183](https://github.com/triton-lang/triton/pull/13183) | [AMD] Scale CDNA3 software MXFP4 upcast in f32 before the si... | @tnguyeng | open | 2026-12-09 | 2026-12-09 |
| [#12887](https://github.com/triton-lang/triton/pull/12887) | [LLVM] Update LLVM to 7c265aff and AMD CodeGen to 1cc81891 | @antiagainst | draft | 2026-11-21 | 2026-12-09 |
| [#13057](https://github.com/triton-lang/triton/pull/13057) | [AMD] Derive TargetFeatures capabilities from LLVM feature b... | @krzysz00 | open | 2026-12-02 | 2026-12-08 |
| [#13166](https://github.com/triton-lang/triton/pull/13166) | [AMD] Support packed ScaledUpcastFp8Op | @alefimov-amd | open | 2026-12-08 | 2026-12-08 |
| [#10154](https://github.com/triton-lang/triton/pull/10154) | [AMD][Tests] Move part of ISA checks to aggregate functions | @alefimov-amd | draft | 2026-04-28 | 2026-12-08 |
| [#13021](https://github.com/triton-lang/triton/pull/13021) | [AMD][Backend] Improve GL2 Prefetch Lowering | @sriakrish | merged | 2026-12-01 | 2026-12-08 |
| [#12943](https://github.com/triton-lang/triton/pull/12943) | [AMD] Allow TDM loads into one piece of a partitioned buffer | @ppalaniappan-amd | merged | 2026-11-24 | 2026-12-07 |
| [#12814](https://github.com/triton-lang/triton/pull/12814) | [AMD][NFC] Table-driven FpToFpOp lowering | @umangyadav | merged | 2026-11-18 | 2026-12-07 |
| [#13066](https://github.com/triton-lang/triton/pull/13066) | [AMD][TRITON_KERNELS] Improve MXFP4 matmul_ogs config on CDN... | @tnguyeng | merged | 2026-12-03 | 2026-12-06 |
| [#12782](https://github.com/triton-lang/triton/pull/12782) | [AMD] Avoid hashing stale cluster iterators in initSchedule | @kazhang2 | merged | 2026-11-16 | 2026-12-06 |
| [#12992](https://github.com/triton-lang/triton/pull/12992) | [AMD] Make acquire atomics invalidate every wave's L0 in WGP... | @antiagainst | merged | 2026-11-28 | 2026-12-06 |
| [#13142](https://github.com/triton-lang/triton/pull/13142) | [AMD] Order replicated global loads before owner-only stores... | @jgong5 | open | 2026-12-06 | 2026-12-06 |
| [#12961](https://github.com/triton-lang/triton/pull/12961) | [CONSAN][AMD][CDNA5] Instrument split cluster barriers | @PMylon | open | 2026-11-26 | 2026-12-04 |
| [#13008](https://github.com/triton-lang/triton/pull/13008) | [AMD][Gluon] Add descriptor-based buffer atomic RMW/CAS Gluo... | @justinrosner | merged | 2026-11-30 | 2026-12-04 |
| [#12809](https://github.com/triton-lang/triton/pull/12809) | [AMD] Remove preshuffle overhead from MXFP4 GEMM on gfx950 | @leonling-ll | open | 2026-11-17 | 2026-12-03 |
| [#12634](https://github.com/triton-lang/triton/pull/12634) | [AMD] Revert the change to masked offset for pointer-based b... | @Liang-jianhao97 | merged | 2026-11-05 | 2026-12-03 |
| [#12553](https://github.com/triton-lang/triton/pull/12553) | [AMD][IR] Implement InferIntRangeInterface for MakeRangeOp | @Betelgeu | open | 2026-10-30 | 2026-12-03 |
| [#12686](https://github.com/triton-lang/triton/pull/12686) | [AMD] Implement TargetFeatures with mlir::ROCDL::TargetInfo | @krzysz00 | merged | 2026-11-09 | 2026-12-02 |
| [#12587](https://github.com/triton-lang/triton/pull/12587) | [AMD] Add warp_pipeline_stage(schedule_hint="mfma-valu") and... | @zhanglx13 | merged | 2026-11-02 | 2026-12-02 |
| [#12929](https://github.com/triton-lang/triton/pull/12929) | [AMD] Support rank-reducing TDM stores | @justinrosner | draft | 2026-11-23 | 2026-12-02 |
| [#12781](https://github.com/triton-lang/triton/pull/12781) | [AMD][GLUON] Add AMD gluon tutorials | @borontion | open | 2026-11-16 | 2026-12-02 |
| [#13014](https://github.com/triton-lang/triton/pull/13014) | [AMD] Count async loads issued by redundant warps in wait co... | @umangyadav | merged | 2026-11-30 | 2026-12-01 |
| [#12813](https://github.com/triton-lang/triton/pull/12813) | [AMD] Fix rounding-mode handling in FpToFpOp lowering | @umangyadav | merged | 2026-11-17 | 2026-11-30 |
| [#12838](https://github.com/triton-lang/triton/pull/12838) | [AMD] Load the mbarrier state atomically in the wait loop | @jammm | merged | 2026-11-19 | 2026-11-28 |
| [#12964](https://github.com/triton-lang/triton/pull/12964) | [AMD] Accept buffer descriptors and soffset in buffer atomic... | @justinrosner | merged | 2026-11-26 | 2026-11-27 |
| [#12857](https://github.com/triton-lang/triton/pull/12857) | [AMD] Remove MoveUpPrologueLoads pass | @lijinpei-amd | merged | 2026-11-20 | 2026-11-27 |
| [#12691](https://github.com/triton-lang/triton/pull/12691) | [AMD][Gluon] Fix scaled_downcast for CDNA4 verification and ... | @lijinpei-amd | merged | 2026-11-10 | 2026-11-27 |
| [#12828](https://github.com/triton-lang/triton/pull/12828) | [AMD] Swizzle the LDS buffer of a dot operand reached throug... | @klin-amd | open | 2026-11-18 | 2026-11-27 |
| [#12937](https://github.com/triton-lang/triton/pull/12937) | [AMD][BUILD] Add missing amd build script for `dev-install-l... | @AlexAUT | merged | 2026-11-24 | 2026-11-26 |
| [#12835](https://github.com/triton-lang/triton/pull/12835) | [Build] Fix TRITON_AMD_CODEGEN_PATH to copy codegen library ... | @benrichard-amd | merged | 2026-11-19 | 2026-11-26 |
| [#12593](https://github.com/triton-lang/triton/pull/12593) | [AMD][CDNA5] Emulate descriptor reductions with global atomi... | @nzaghen | open | 2026-11-02 | 2026-11-25 |
| [#12604](https://github.com/triton-lang/triton/pull/12604) | [AMD][gfx1250] Keep whole-line epilogue stores for WMMA | @reger-men | open | 2026-11-03 | 2026-11-25 |
| [#12880](https://github.com/triton-lang/triton/pull/12880) | [AMD][gfx1250] Extend the TDM copy reorder to non-scaled dot... | @yiqian1 | merged | 2026-11-20 | 2026-11-25 |
| [#12928](https://github.com/triton-lang/triton/pull/12928) | [AMD] Apply target CPU and features to bundled device librar... | @justinrosner | merged | 2026-11-23 | 2026-11-24 |
| [#12747](https://github.com/triton-lang/triton/pull/12747) | [AMD] Add RDNA1/RDNA2 (gfx10) target support | @PelaGB17 | open | 2026-11-13 | 2026-11-24 |
| [#12356](https://github.com/triton-lang/triton/pull/12356) | [QoL] Extend llvm build targets to support building AMD code... | @AlexAUT | merged | 2026-10-19 | 2026-11-24 |
| [#12884](https://github.com/triton-lang/triton/pull/12884) | [AMD] Build LLVM @1cc8189160e9 for CodeGen | @antiagainst | merged | 2026-11-21 | 2026-11-21 |
| [#12852](https://github.com/triton-lang/triton/pull/12852) | [AMD] Scope the CDNA5 WMMA FileCheck assertion | @bartek-openai | merged | 2026-11-20 | 2026-11-20 |

## migraphx (Active Development)
Repo: `ROCm/AMDMIGraphX` | Last collected: 2026-12-13T23:17:27Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#5709](https://github.com/ROCm/AMDMIGraphX/pull/5709) | Keep quantize/dequantize pairs on returned values in simplif... | @SanjayAMD | open | 2026-12-11 | 2026-12-13 |
| [#5708](https://github.com/ROCm/AMDMIGraphX/pull/5708) | Remove unit ops after dequantizelinear in simplify_qdq  | @SanjayAMD | open | 2026-12-11 | 2026-12-13 |
| [#5713](https://github.com/ROCm/AMDMIGraphX/pull/5713) | Calculate auto_pad pooling padding when parsing if only the ... | @menglcai-amd | draft | 2026-12-12 | 2026-12-13 |
| [#5664](https://github.com/ROCm/AMDMIGraphX/pull/5664) | Keep constant Resize scales and sizes when the input is dyna... | @menglcai-amd | open | 2026-12-06 | 2026-12-13 |
| [#5520](https://github.com/ROCm/AMDMIGraphX/pull/5520) | Resolve Slice bounds computed from a comparison of the axis ... | @klin-amd | open | 2026-11-13 | 2026-12-13 |
| [#5702](https://github.com/ROCm/AMDMIGraphX/pull/5702) | Skip rewrite_reshapes when the chain drops a non-unit axis | @tanzeel-amd | open | 2026-12-10 | 2026-12-13 |
| [#5712](https://github.com/ROCm/AMDMIGraphX/pull/5712) | fix(gpu): emit each fused concat pointwise helper once | @mvanhorn | open | 2026-12-12 | 2026-12-13 |
| [#5714](https://github.com/ROCm/AMDMIGraphX/pull/5714) | Compute the mean/variance rewrite in float for low precision... | @menglcai-amd | draft | 2026-12-13 | 2026-12-13 |
| [#5523](https://github.com/ROCm/AMDMIGraphX/pull/5523) | Run a topk on the host when it exceeds the GPU kernel | @klin-amd | open | 2026-11-13 | 2026-12-13 |
| [#5573](https://github.com/ROCm/AMDMIGraphX/pull/5573) | Parse ONNX Expand of a dynamic input with constant dims | @klin-amd | open | 2026-11-18 | 2026-12-13 |
| [#5554](https://github.com/ROCm/AMDMIGraphX/pull/5554) | Unify the symbolic dims an elementwise op requires to be equ... | @klin-amd | open | 2026-11-17 | 2026-12-13 |
| [#5555](https://github.com/ROCm/AMDMIGraphX/pull/5555) | Keep the rank of a one-element tensor in rewrites that meet ... | @klin-amd | open | 2026-11-17 | 2026-12-13 |
| [#5533](https://github.com/ROCm/AMDMIGraphX/pull/5533) | Skip tuple parameters when the driver warns about unset inpu... | @klin-amd | open | 2026-11-13 | 2026-12-13 |
| [#5521](https://github.com/ROCm/AMDMIGraphX/pull/5521) | Accept Loop body outputs with fixed symbolic shapes | @klin-amd | open | 2026-11-13 | 2026-12-13 |
| [#5538](https://github.com/ROCm/AMDMIGraphX/pull/5538) | Fix a GPU Loop body that returns a fixed_pad | @klin-amd | open | 2026-11-14 | 2026-12-13 |
| [#5574](https://github.com/ROCm/AMDMIGraphX/pull/5574) | Parse ONNX Tile of a symbolic input | @klin-amd | open | 2026-11-18 | 2026-12-13 |
| [#5561](https://github.com/ROCm/AMDMIGraphX/pull/5561) | Read the values of an enclosing module as the canonical shap... | @klin-amd | open | 2026-11-17 | 2026-12-13 |
| [#5583](https://github.com/ROCm/AMDMIGraphX/pull/5583) | Write fp32 scores for unfused fp16 attention blocks to preve... | @menglcai-amd | open | 2026-11-20 | 2026-12-13 |
| [#5522](https://github.com/ROCm/AMDMIGraphX/pull/5522) | Lower a bounded dynamic_range to the host on the GPU | @klin-amd | open | 2026-11-13 | 2026-12-13 |
| [#3222](https://github.com/ROCm/AMDMIGraphX/pull/3222) | Add weight streaming | @eddieliao | draft | 2024-06-26 | 2026-12-13 |
| [#4381](https://github.com/ROCm/AMDMIGraphX/pull/4381) | Enable pointwise fusion for dynamic IR | @shivadbhavsar | draft | 2025-10-13 | 2026-12-12 |
| [#5539](https://github.com/ROCm/AMDMIGraphX/pull/5539) | Fix split_sym_dim blocks in loop bodies: outer-module inputs... | @klin-amd | open | 2026-11-14 | 2026-12-12 |
| [#5562](https://github.com/ROCm/AMDMIGraphX/pull/5562) | split_sym_dim: specialize the branches of an If with a run-t... | @klin-amd | open | 2026-11-17 | 2026-12-12 |
| [#3478](https://github.com/ROCm/AMDMIGraphX/pull/3478) | reorder_slice_add_mul matcher | @aarushjain29 | draft | 2024-09-25 | 2026-12-11 |
| [#5669](https://github.com/ROCm/AMDMIGraphX/pull/5669) | Fix MaskRCNN int8 QDQ with dynamic shapes on GPU | @urpetkov-amd | open | 2026-12-07 | 2026-12-11 |
| [#5631](https://github.com/ROCm/AMDMIGraphX/pull/5631) | Added tests for testing migraphx-driver as a tool | @gkrivor | draft | 2026-12-02 | 2026-12-11 |
| [#5671](https://github.com/ROCm/AMDMIGraphX/pull/5671) | [AIRADSW-1072] Skip non-fp16 dots in fuse_int4_gemv (gpuep-r... | @aditya-dl | open | 2026-12-07 | 2026-12-11 |
| [#5707](https://github.com/ROCm/AMDMIGraphX/pull/5707) | Run Jenkins CI for fork PRs only after a maintainer approves... | @apinapak-amd | open | 2026-12-10 | 2026-12-11 |
| [#5658](https://github.com/ROCm/AMDMIGraphX/pull/5658) | Bump the github-actions group across 1 directory with 15 upd... | @dependabot[bot] | open | 2026-12-05 | 2026-12-11 |
| [#5685](https://github.com/ROCm/AMDMIGraphX/pull/5685) | [DRAFT] support gqa flash decoding and auto-flash decode bas... | @bdevorem | draft | 2026-12-08 | 2026-12-11 |
| [#3416](https://github.com/ROCm/AMDMIGraphX/pull/3416) | Weight stripping | @simberg-amd | draft | 2024-09-04 | 2026-12-11 |
| [#5514](https://github.com/ROCm/AMDMIGraphX/pull/5514) | Support symbolic pads in pad and parse Pad with pads that re... | @klin-amd | open | 2026-11-13 | 2026-12-11 |
| [#5412](https://github.com/ROCm/AMDMIGraphX/pull/5412) | Apply MatMulInteger zero-point corrections in int32 | @royzhang-amd | open | 2026-10-20 | 2026-12-11 |
| [#5556](https://github.com/ROCm/AMDMIGraphX/pull/5556) | split_sym_dim: specialize attention over a variable KV cache | @klin-amd | open | 2026-11-17 | 2026-12-11 |
| [#5566](https://github.com/ROCm/AMDMIGraphX/pull/5566) | Free shared weight literals with the last program that uses ... | @danieyan-amd | open | 2026-11-17 | 2026-12-11 |
| [#5661](https://github.com/ROCm/AMDMIGraphX/pull/5661) | Enable the FP16 Winograd F(2,3) kernel on gfx1100 | @klin-amd | open | 2026-12-06 | 2026-12-11 |
| [#5498](https://github.com/ROCm/AMDMIGraphX/pull/5498) | Add rewrite_gather_dot pass to compute MoE expert dots as on... | @pfultz2 | open | 2026-11-11 | 2026-12-10 |
| [#5295](https://github.com/ROCm/AMDMIGraphX/pull/5295) | Suggest license changes as well | @pfultz2 | draft | 2026-09-21 | 2026-12-10 |
| [#5449](https://github.com/ROCm/AMDMIGraphX/pull/5449) | Fix lowering for eval_expr_from_shape | @shivadbhavsar | draft | 2026-10-27 | 2026-12-10 |
| [#5457](https://github.com/ROCm/AMDMIGraphX/pull/5457) | [AIMIGRAPHX-595] NVFP4 E4M3-scaled GEMM on gfx1250 | @anupsing-amd | draft | 2026-10-29 | 2026-12-10 |
| [#5670](https://github.com/ROCm/AMDMIGraphX/pull/5670) | [DO NOT MERGE] Dump subgraph tensor inputs and outputs with ... | @SushmitaThakallapalli1980 | open | 2026-12-07 | 2026-12-10 |
| [#5560](https://github.com/ROCm/AMDMIGraphX/pull/5560) | Allow If branches with different symbolic output shapes | @klin-amd | open | 2026-11-17 | 2026-12-10 |
| [#5656](https://github.com/ROCm/AMDMIGraphX/pull/5656) | Gate conv3x3s2 on gfx11 and gfx12 and run its GPU test there | @klin-amd | open | 2026-12-05 | 2026-12-10 |
| [#5700](https://github.com/ROCm/AMDMIGraphX/pull/5700) | fix for all vision variant models with two sets of changes | @tamahedi | draft | 2026-12-09 | 2026-12-10 |
| [#5660](https://github.com/ROCm/AMDMIGraphX/pull/5660) | Tune the FP32 Winograd selection for gfx1151 | @klin-amd | open | 2026-12-05 | 2026-12-10 |
| [#5696](https://github.com/ROCm/AMDMIGraphX/pull/5696) | [AIRADSW-1247] Keep the attention head-dim limit when attent... | @ppetrovi-amd | open | 2026-12-09 | 2026-12-09 |
| [#5697](https://github.com/ROCm/AMDMIGraphX/pull/5697) | [AIRADSW-1247] Compute GroupNorm x - mean in the input type | @ppetrovi-amd | open | 2026-12-09 | 2026-12-09 |
| [#5692](https://github.com/ROCm/AMDMIGraphX/pull/5692) | simplify_qdq: keep quantizelinear saturation when removing Q... | @GraceWangA | draft | 2026-12-09 | 2026-12-09 |
| [#5694](https://github.com/ROCm/AMDMIGraphX/pull/5694) | [AIRADSW-1247] Score fp16 grouped convolutions channels-firs... | @ppetrovi-amd | open | 2026-12-09 | 2026-12-09 |
| [#5695](https://github.com/ROCm/AMDMIGraphX/pull/5695) | [AIRADSW-1247] Do not fuse concat inputs whose other users f... | @ppetrovi-amd | draft | 2026-12-09 | 2026-12-09 |
| [#5691](https://github.com/ROCm/AMDMIGraphX/pull/5691) | prepare_mlir: merge adjacent constant clips before rocMLIR | @GraceWangA | draft | 2026-12-09 | 2026-12-09 |
| [#5693](https://github.com/ROCm/AMDMIGraphX/pull/5693) | gpu: reuse pinned host buffers for offload copies | @GraceWangA | draft | 2026-12-09 | 2026-12-09 |
| [#5227](https://github.com/ROCm/AMDMIGraphX/pull/5227) | fix: enable Linux build hardening flags and CI checksec gate | @causten | open | 2026-08-31 | 2026-12-09 |
| [#5688](https://github.com/ROCm/AMDMIGraphX/pull/5688) | Sink data-dependent dyn_slice past row-independent ops in sp... | @kazhang2 | open | 2026-12-09 | 2026-12-09 |
| [#5686](https://github.com/ROCm/AMDMIGraphX/pull/5686) | Sort only the boxes that reach the score threshold in the GP... | @klin-amd | draft | 2026-12-08 | 2026-12-09 |
| [#5684](https://github.com/ROCm/AMDMIGraphX/pull/5684) | Compare boxes only with selected boxes in the GPU NonMaxSupp... | @klin-amd | draft | 2026-12-08 | 2026-12-08 |
| [#5683](https://github.com/ROCm/AMDMIGraphX/pull/5683) | Use hip::load_scalar for single-element slice bounds on the ... | @klin-amd | draft | 2026-12-08 | 2026-12-08 |
| [#5682](https://github.com/ROCm/AMDMIGraphX/pull/5682) | Fix test_verify aborting on Windows when the ref target is l... | @klin-amd | draft | 2026-12-08 | 2026-12-08 |
| [#5680](https://github.com/ROCm/AMDMIGraphX/pull/5680) | Evaluate loops with constant inputs at compile time | @klin-amd | draft | 2026-12-08 | 2026-12-08 |
| [#5677](https://github.com/ROCm/AMDMIGraphX/pull/5677) | CI: Save the cppcheck cache with the key that the restore st... | @menglcai-amd | draft | 2026-12-08 | 2026-12-08 |
| [#3938](https://github.com/ROCm/AMDMIGraphX/pull/3938) | Add GPU onnx support for com.microsoft.SparseAttention | @music-dino | draft | 2025-04-09 | 2026-12-08 |
| [#5676](https://github.com/ROCm/AMDMIGraphX/pull/5676) | Don't materialize broadcast block scales and zero points in ... | @aditya-dl | draft | 2026-12-07 | 2026-12-07 |
| [#5675](https://github.com/ROCm/AMDMIGraphX/pull/5675) | Skip rewrite_gelu when the module has no tanh or erf | @aditya-dl | draft | 2026-12-07 | 2026-12-07 |
| [#5652](https://github.com/ROCm/AMDMIGraphX/pull/5652) | Share gpu copies of literals between programs | @pfultz2 | open | 2026-12-04 | 2026-12-07 |
| [#5210](https://github.com/ROCm/AMDMIGraphX/pull/5210) | Fix credential issue for performance tests | @ahsan-ca | open | 2026-08-28 | 2026-12-06 |
| [#5638](https://github.com/ROCm/AMDMIGraphX/pull/5638) | Fix ConvTranspose output_padding when pads are not zero | @menglcai-amd | open | 2026-12-02 | 2026-12-05 |
| [#5646](https://github.com/ROCm/AMDMIGraphX/pull/5646) | Infer concrete outputs for symbolic fused reductions | @jtuyls | open | 2026-12-03 | 2026-12-04 |
| [#5333](https://github.com/ROCm/AMDMIGraphX/pull/5333) | Give the TensorFlow protobuf unique package and file names | @fwyzard | open | 2026-09-29 | 2026-12-04 |
| [#4573](https://github.com/ROCm/AMDMIGraphX/pull/4573) | Allow running in the driver a pass from a backend target usi... | @pfultz2 | open | 2026-01-26 | 2026-12-04 |
| [#3766](https://github.com/ROCm/AMDMIGraphX/pull/3766) | Remove rocmlir unsupported reduce types | @dhernandez0 | draft | 2025-01-17 | 2026-12-03 |
| [#5623](https://github.com/ROCm/AMDMIGraphX/pull/5623) | Add int16 support to quant ops and simplify_qdq | @hemelroy-amd | open | 2026-11-30 | 2026-12-03 |
| [#5621](https://github.com/ROCm/AMDMIGraphX/pull/5621) | Error about mismatched output shapes thrown by if operator r... | @tamahedi | open | 2026-11-30 | 2026-12-03 |
| [#5186](https://github.com/ROCm/AMDMIGraphX/pull/5186) | Jenkins: retry checkout scm with backoff and debug diagnosti... | @causten | open | 2026-08-24 | 2026-12-03 |
| [#5629](https://github.com/ROCm/AMDMIGraphX/pull/5629) | Reduce compile time of programs with symbolic shapes by cach... | @kazhang2 | open | 2026-12-02 | 2026-12-03 |
| [#5639](https://github.com/ROCm/AMDMIGraphX/pull/5639) | Fix/ref convert bool | @GraceWangA | draft | 2026-12-02 | 2026-12-02 |
| [#3725](https://github.com/ROCm/AMDMIGraphX/pull/3725) | Issue with int8 for MaxPool  | @taylding-amd | draft | 2024-12-19 | 2026-12-02 |
| [#5624](https://github.com/ROCm/AMDMIGraphX/pull/5624) | Parse ONNX with symbolic shapes by default | @kazhang2 | open | 2026-12-01 | 2026-12-02 |
| [#5599](https://github.com/ROCm/AMDMIGraphX/pull/5599) | Memory map ONNX external data instead of copying it into lit... | @pfultz2 | open | 2026-11-25 | 2026-12-01 |
| [#5593](https://github.com/ROCm/AMDMIGraphX/pull/5593) | Eliminate nested concats and gate the conv concat split fusi... | @pfultz2 | open | 2026-11-24 | 2026-11-30 |
| [#4787](https://github.com/ROCm/AMDMIGraphX/pull/4787) | Rewrite mul reduce to use fdot2 instructions | @pfultz2 | open | 2026-04-15 | 2026-11-30 |
| [#3468](https://github.com/ROCm/AMDMIGraphX/pull/3468) | Fix for Lower unsupported pooling sizes for the CPU to Refer... | @aditya-167 | draft | 2024-09-22 | 2026-11-29 |
| [#5612](https://github.com/ROCm/AMDMIGraphX/pull/5612) | docs(conf): bump ROCm version to 7.14.2 | @peterjunpark | draft | 2026-11-27 | 2026-11-27 |
| [#5568](https://github.com/ROCm/AMDMIGraphX/pull/5568) | [DO NOT REVIEW] Free shared weight literals with the last pr... | @danieyan-amd | open | 2026-11-17 | 2026-11-24 |
| [#5567](https://github.com/ROCm/AMDMIGraphX/pull/5567) | [DO NOT REVIEW] Free shared weight literals with the last pr... | @danieyan-amd | open | 2026-11-17 | 2026-11-24 |
| [#5595](https://github.com/ROCm/AMDMIGraphX/pull/5595) | Add support for fp32 winograd for gfx11 | @pfultz2 | open | 2026-11-24 | 2026-11-24 |
| [#4376](https://github.com/ROCm/AMDMIGraphX/pull/4376) | failure of test_topk<migraphx::shape::float_type, 1000, 1200... | @lakhinderwalia | draft | 2025-10-10 | 2026-11-22 |
| [#5590](https://github.com/ROCm/AMDMIGraphX/pull/5590) | Fix linear ONNX Resize indexing for strided inputs on ROCm 7... | @varyagnord | open | 2026-11-22 | 2026-11-22 |
| [#5582](https://github.com/ROCm/AMDMIGraphX/pull/5582) | Report the configured commit in the version string | @causten | open | 2026-11-19 | 2026-11-20 |
| [#5482](https://github.com/ROCm/AMDMIGraphX/pull/5482) | Fuse the chunked linear attention recurrence into one kernel | @pfultz2 | open | 2026-11-05 | 2026-11-20 |
| [#5458](https://github.com/ROCm/AMDMIGraphX/pull/5458) | Fix GPU compile for deep graphs, wide concats, and long stat... | @cliffcai | open | 2026-10-30 | 2026-11-20 |
| [#5447](https://github.com/ROCm/AMDMIGraphX/pull/5447) | Parse LinearAttention and fuse causal gemm-elementwise-gemm ... | @pfultz2 | open | 2026-10-27 | 2026-11-19 |
| [#5570](https://github.com/ROCm/AMDMIGraphX/pull/5570) | Fix negative ScatterND indices with symbolic dimensions on t... | @tanzeel-amd | draft | 2026-11-18 | 2026-11-18 |
| [#5540](https://github.com/ROCm/AMDMIGraphX/pull/5540) | Fuse expert gather dot | @pfultz2 | open | 2026-11-14 | 2026-11-14 |
| [#5304](https://github.com/ROCm/AMDMIGraphX/pull/5304) | Support for operators with data-depdendent shape functions | @CharlieL7 | draft | 2026-09-24 | 2026-11-14 |
| [#5489](https://github.com/ROCm/AMDMIGraphX/pull/5489) | Port the CPU target to oneDNN 3 | @adityas-amd | open | 2026-11-07 | 2026-11-09 |
| [#3873](https://github.com/ROCm/AMDMIGraphX/pull/3873) | wait() failing for the default stream 0 | @lakhinderwalia | draft | 2025-03-07 | 2026-11-09 |
| [#5028](https://github.com/ROCm/AMDMIGraphX/pull/5028) | split_single_dyn_dim: add bucket_by_optimals to cut dyn-shap... | @chun-wan | open | 2026-07-01 | 2026-11-07 |
| [#5488](https://github.com/ROCm/AMDMIGraphX/pull/5488) | Sink layout copies into concat buffers and fold layouts into... | @pfultz2 | open | 2026-11-07 | 2026-11-07 |
| [#4994](https://github.com/ROCm/AMDMIGraphX/pull/4994) | simplify_reshapes: skip find_reshape_dot when it would chang... | @ycastill2-amd | draft | 2026-06-19 | 2026-11-07 |
| [#4941](https://github.com/ROCm/AMDMIGraphX/pull/4941) | Default HIP multi-arch workaround on Windows clang-cl | @DanyiLin | draft | 2026-06-04 | 2026-11-05 |
| [#5469](https://github.com/ROCm/AMDMIGraphX/pull/5469) | Check driver input names against the program parameters | @pfultz2 | open | 2026-11-03 | 2026-11-03 |
| [#5448](https://github.com/ROCm/AMDMIGraphX/pull/5448) | Check runtime dependent ops for symbol simplification | @shivadbhavsar | draft | 2026-10-27 | 2026-10-30 |
| [#5340](https://github.com/ROCm/AMDMIGraphX/pull/5340) | Split_sym_dim prefill+decode support | @turneram | open | 2026-09-30 | 2026-10-24 |
| [#5377](https://github.com/ROCm/AMDMIGraphX/pull/5377) | Use small_vector | @pfultz2 | draft | 2026-10-12 | 2026-10-12 |
| [#5369](https://github.com/ROCm/AMDMIGraphX/pull/5369) | Claude code review | @pfultz2 | draft | 2026-10-08 | 2026-10-09 |
| [#5260](https://github.com/ROCm/AMDMIGraphX/pull/5260) | gqa/fuse_attention: attention sinks + sliding-window decode ... | @rlegithub | open | 2026-09-13 | 2026-09-30 |
| [#5336](https://github.com/ROCm/AMDMIGraphX/pull/5336) | Asymnetric padding | @pfultz2 | open | 2026-09-29 | 2026-09-29 |
| [#5259](https://github.com/ROCm/AMDMIGraphX/pull/5259) | layernorm: FP32 SimplifiedLayerNorm/SkipSLN to prevent MoE r... | @rlegithub | open | 2026-09-13 | 2026-09-27 |
| [#5258](https://github.com/ROCm/AMDMIGraphX/pull/5258) | gpu: fused GptOssMoE op (sparse top-4 INT4 MoE) for GPT-OSS-... | @rlegithub | open | 2026-09-13 | 2026-09-27 |
| [#5256](https://github.com/ROCm/AMDMIGraphX/pull/5256) | gpu/hip: fall back to hipHostMalloc when hipHostRegister fai... | @rlegithub | open | 2026-09-13 | 2026-09-27 |
| [#5257](https://github.com/ROCm/AMDMIGraphX/pull/5257) | cse: skip merging >64MB single-output ops | @rlegithub | open | 2026-09-13 | 2026-09-27 |
| [#5255](https://github.com/ROCm/AMDMIGraphX/pull/5255) | fuse_attention: exclude side-input reductions from the decod... | @rlegithub | open | 2026-09-13 | 2026-09-27 |
| [#5272](https://github.com/ROCm/AMDMIGraphX/pull/5272) | Add fused M=1 INT4 GEMV kernel for LLM decode (opt-in) | @aditya-dl | draft | 2026-09-16 | 2026-09-25 |
| [#5278](https://github.com/ROCm/AMDMIGraphX/pull/5278) | Share identical weight literals across programs on the same ... | @aditya-dl | draft | 2026-09-17 | 2026-09-24 |
| [#5254](https://github.com/ROCm/AMDMIGraphX/pull/5254) | gpu/compile_ops: make tuning-config computation exception-sa... | @rlegithub | open | 2026-09-13 | 2026-09-24 |
| [#5309](https://github.com/ROCm/AMDMIGraphX/pull/5309) | [CI][Diagnostic] Isolate MI300 MLIR attention flake | @kentqian | draft | 2026-09-24 | 2026-09-24 |
| [#5284](https://github.com/ROCm/AMDMIGraphX/pull/5284) | Update mlir problem key with a md5 sum | @pfultz2 | open | 2026-09-18 | 2026-09-18 |
| [#5270](https://github.com/ROCm/AMDMIGraphX/pull/5270) | Cache HIP code object compilation | @dhernandez0 | open | 2026-09-16 | 2026-09-16 |
| [#5064](https://github.com/ROCm/AMDMIGraphX/pull/5064) | Fix MLIR conv-pointwise-layout fusion splitting | @justinrosner | open | 2026-07-14 | 2026-09-16 |
| [#5264](https://github.com/ROCm/AMDMIGraphX/pull/5264) | Opt int4 2 | @pfultz2 | draft | 2026-09-14 | 2026-09-14 |
| [#5261](https://github.com/ROCm/AMDMIGraphX/pull/5261) | gpu: opt-in GPU graph capture/replay for the async eval path... | @rlegithub | open | 2026-09-14 | 2026-09-14 |
| [#5236](https://github.com/ROCm/AMDMIGraphX/pull/5236) | Unify prefill and decode | @pfultz2 | draft | 2026-09-03 | 2026-09-03 |
| [#3770](https://github.com/ROCm/AMDMIGraphX/pull/3770) | Fix: Driver --batch option sets Window Dimensions. | @lakhinderwalia | draft | 2025-01-20 | 2026-08-29 |
| [#3666](https://github.com/ROCm/AMDMIGraphX/pull/3666) | Llama2 7b model C++ example | @ototh-htec | draft | 2024-11-29 | 2026-08-29 |
| [#3753](https://github.com/ROCm/AMDMIGraphX/pull/3753) | Propagate layout in reshape operator and broadcasting in bin... | @pfultz2 | draft | 2025-01-09 | 2026-08-29 |
| [#2224](https://github.com/ROCm/AMDMIGraphX/pull/2224) | Added mutex locks in register_target.cpp and created a multi... | @bpickrel | draft | 2023-09-20 | 2026-08-29 |
| [#1417](https://github.com/ROCm/AMDMIGraphX/pull/1417) | Warnings upon tuning  information mismatch for Convolutions | @umangyadav | draft | 2022-10-19 | 2026-08-29 |
| [#5008](https://github.com/ROCm/AMDMIGraphX/pull/5008) | Change amdmlss option to be activated via compile option | @Zhaeong | draft | 2026-06-24 | 2026-08-29 |
| [#5007](https://github.com/ROCm/AMDMIGraphX/pull/5007) | Fix ref average pooling divisor for count_include_pad with a... | @HamzaIkhurram | open | 2026-06-24 | 2026-08-29 |
| [#4992](https://github.com/ROCm/AMDMIGraphX/pull/4992) | adjust_allocation: reallocate undersized aliased output buff... | @ycastill2-amd | open | 2026-06-18 | 2026-08-29 |
| [#4983](https://github.com/ROCm/AMDMIGraphX/pull/4983) | NOT TO BE MERGED: Python script to benchmark mxr files - con... | @ahsan-ca | draft | 2026-06-17 | 2026-08-29 |
| [#4931](https://github.com/ROCm/AMDMIGraphX/pull/4931) | Add support for 3d kernel launches | @music-dino | draft | 2026-06-02 | 2026-08-29 |
| [#4924](https://github.com/ROCm/AMDMIGraphX/pull/4924) | concat: treat fully-unconstrained dynamic dim as a wildcard | @chun-wan | open | 2026-05-30 | 2026-08-29 |
| [#4911](https://github.com/ROCm/AMDMIGraphX/pull/4911) | Reduce dynamic-shape compile cost and select_module dispatch... | @chun-wan | open | 2026-05-26 | 2026-08-29 |
| [#4895](https://github.com/ROCm/AMDMIGraphX/pull/4895) | Use fp16 for convolution on navi | @pfultz2 | draft | 2026-05-19 | 2026-08-29 |
| [#4892](https://github.com/ROCm/AMDMIGraphX/pull/4892) | Add builds for static lib on windows | @pfultz2 | draft | 2026-05-18 | 2026-08-29 |
| [#4776](https://github.com/ROCm/AMDMIGraphX/pull/4776) | Add insert_slice op and remove concat_past_present | @turneram | draft | 2026-04-10 | 2026-08-29 |
| [#4718](https://github.com/ROCm/AMDMIGraphX/pull/4718) | Fuse avg pooling with convolution | @pfultz2 | draft | 2026-03-30 | 2026-08-29 |
| [#4710](https://github.com/ROCm/AMDMIGraphX/pull/4710) | Fix GPU MLIR-off builds and extend MLIR pointwise support | @Rolaand-Jayz | open | 2026-03-26 | 2026-08-29 |
| [#4709](https://github.com/ROCm/AMDMIGraphX/pull/4709) | Tune GPU scheduling, return copies, and pointwise launch bou... | @Rolaand-Jayz | open | 2026-03-26 | 2026-08-29 |
| [#4707](https://github.com/ROCm/AMDMIGraphX/pull/4707) | Improve adaptive GPU defaults and device feature caching | @Rolaand-Jayz | open | 2026-03-26 | 2026-08-29 |
| [#4697](https://github.com/ROCm/AMDMIGraphX/pull/4697) | Add symbolic expression | @pfultz2 | draft | 2026-03-23 | 2026-08-29 |
| [#4676](https://github.com/ROCm/AMDMIGraphX/pull/4676) | Reduce fusion with multi-output | @pfultz2 | draft | 2026-03-16 | 2026-08-29 |
| [#4616](https://github.com/ROCm/AMDMIGraphX/pull/4616) | [AIMIGRAPHX-544] Parallel compilation for dynamic graphs | @shivadbhavsar | draft | 2026-02-17 | 2026-08-29 |
| [#4577](https://github.com/ROCm/AMDMIGraphX/pull/4577) | Create op. builders (6.) (AI generated) | @gchinora | draft | 2026-01-28 | 2026-08-29 |
| [#4571](https://github.com/ROCm/AMDMIGraphX/pull/4571) |  ONNX: Added support for `SplitToSequence` and `ConcatFromSe... | @RajBarshikar | draft | 2026-01-26 | 2026-08-29 |
| [#4563](https://github.com/ROCm/AMDMIGraphX/pull/4563) | Add Windows build documentation for TheRock ROCm | @ppetrovi-amd | draft | 2026-01-21 | 2026-08-29 |
| [#4456](https://github.com/ROCm/AMDMIGraphX/pull/4456) | Horizontally fuse pointwise with more than 2 arguments in fi... | @pfultz2 | draft | 2025-11-20 | 2026-08-29 |
| [#4448](https://github.com/ROCm/AMDMIGraphX/pull/4448) | Gpu concat kernel improvements(scratch) | @pfultz2 | draft | 2025-11-19 | 2026-08-29 |
| [#4312](https://github.com/ROCm/AMDMIGraphX/pull/4312) | Add ONNX model testing workflow | @danieyan-amd | draft | 2025-09-23 | 2026-08-29 |
| [#4275](https://github.com/ROCm/AMDMIGraphX/pull/4275) | SparseAttention ONNX Contrib Op Implementation | @music-dino | draft | 2025-09-03 | 2026-08-29 |
| [#4217](https://github.com/ROCm/AMDMIGraphX/pull/4217) | Set attribute to help bypass the warning about amdgpu_waves_... | @lakhinderwalia | draft | 2025-08-08 | 2026-08-29 |
| [#4154](https://github.com/ROCm/AMDMIGraphX/pull/4154) | Switch to c++23 | @pfultz2 | draft | 2025-07-21 | 2026-08-29 |
| [#3752](https://github.com/ROCm/AMDMIGraphX/pull/3752) | Fuse multiple outputs for pointwise and reductions | @pfultz2 | draft | 2025-01-09 | 2026-08-29 |
| [#3750](https://github.com/ROCm/AMDMIGraphX/pull/3750) | Tile channels for group norm and also fuse output reshapes i... | @pfultz2 | draft | 2025-01-09 | 2026-08-29 |
| [#3721](https://github.com/ROCm/AMDMIGraphX/pull/3721) | Introduce export feature to TensorRT JSON format | @mirza-halilcevic | draft | 2024-12-18 | 2026-08-29 |
| [#3718](https://github.com/ROCm/AMDMIGraphX/pull/3718) | Tile scale and bias for block quantization | @pfultz2 | draft | 2024-12-16 | 2026-08-29 |
| [#2687](https://github.com/ROCm/AMDMIGraphX/pull/2687) | Add optional fp16 rmsnorm conversion pass to fix fp16 accura... | @attila-dusnoki-htec | draft | 2024-01-25 | 2026-08-29 |
| [#5147](https://github.com/ROCm/AMDMIGraphX/pull/5147) | Common api | @pfultz2 | draft | 2026-08-17 | 2026-08-29 |
| [#5128](https://github.com/ROCm/AMDMIGraphX/pull/5128) | Split prefill/decode within single mxr | @turneram | draft | 2026-08-11 | 2026-08-29 |
| [#5041](https://github.com/ROCm/AMDMIGraphX/pull/5041) | Fix `security_gate` workflow semantics for blocked external ... | @Copilot | draft | 2026-07-07 | 2026-08-29 |
| [#4958](https://github.com/ROCm/AMDMIGraphX/pull/4958) | Improve picking max block size | @pfultz2 | draft | 2026-06-12 | 2026-08-29 |
| [#4921](https://github.com/ROCm/AMDMIGraphX/pull/4921) | tools README | @aarushjain29 | draft | 2026-05-29 | 2026-08-29 |
| [#4303](https://github.com/ROCm/AMDMIGraphX/pull/4303) | Add initial integration of amdmlss mha | @Zhaeong | draft | 2025-09-18 | 2026-04-26 |
| [#5572](https://github.com/ROCm/AMDMIGraphX/pull/5572) | Parse LayerNormalization with a dynamic input and a 1-D scal... | @klin-amd | merged | 2026-11-18 | 2026-12-13 |
| [#5710](https://github.com/ROCm/AMDMIGraphX/pull/5710) | Onnxruntime Weekly Sync 2026-12-11 | @github-actions[bot] | merged | 2026-12-11 | 2026-12-13 |
| [#5477](https://github.com/ROCm/AMDMIGraphX/pull/5477) | Binary cache read only option | @pnikolic-amd | merged | 2026-11-04 | 2026-12-12 |
| [#5536](https://github.com/ROCm/AMDMIGraphX/pull/5536) | Read the output index of a GPU loop body from padded paramet... | @klin-amd | merged | 2026-11-14 | 2026-12-12 |
| [#5704](https://github.com/ROCm/AMDMIGraphX/pull/5704) | Skip GEG fusion for gemm types rocMLIR cannot key | @tanzeel-amd | merged | 2026-12-10 | 2026-12-12 |
| [#5711](https://github.com/ROCm/AMDMIGraphX/pull/5711) | Revert "Keep the main module output names unpadded for outpu... | @menglcai-amd | merged | 2026-12-11 | 2026-12-12 |
| [#5530](https://github.com/ROCm/AMDMIGraphX/pull/5530) | Convert to bool as nonzero on ref | @klin-amd | merged | 2026-11-13 | 2026-12-12 |
| [#5701](https://github.com/ROCm/AMDMIGraphX/pull/5701) | Parse ONNX HardSigmoid and HardSwish with a dynamic input | @menglcai-amd | merged | 2026-12-10 | 2026-12-11 |
| [#5628](https://github.com/ROCm/AMDMIGraphX/pull/5628) | Keep the main module output names unpadded for output index ... | @menglcai-amd | merged | 2026-12-02 | 2026-12-11 |
| [#5662](https://github.com/ROCm/AMDMIGraphX/pull/5662) | Copy a two-input reshape into its output buffer on the GPU i... | @klin-amd | merged | 2026-12-06 | 2026-12-11 |
| [#5515](https://github.com/ROCm/AMDMIGraphX/pull/5515) | Compute symbolic values through a float min of a size | @klin-amd | merged | 2026-11-13 | 2026-12-11 |
| [#5513](https://github.com/ROCm/AMDMIGraphX/pull/5513) | Give gather a symbolic value when the data repeats one value | @klin-amd | merged | 2026-11-13 | 2026-12-11 |
| [#5542](https://github.com/ROCm/AMDMIGraphX/pull/5542) | Add a direct convolution kernel for convolutions with few ou... | @pfultz2 | merged | 2026-11-14 | 2026-12-11 |
| [#5667](https://github.com/ROCm/AMDMIGraphX/pull/5667) | Add instruction::sym_eval_bounds and bound the length of a R... | @klin-amd | merged | 2026-12-06 | 2026-12-10 |
| [#5705](https://github.com/ROCm/AMDMIGraphX/pull/5705) | Remove the duplicated process::read_write | @ppetrovi-amd | merged | 2026-12-10 | 2026-12-10 |
| [#5678](https://github.com/ROCm/AMDMIGraphX/pull/5678) | Reflect the parameter order and sort get_parameters by it | @kazhang2 | merged | 2026-12-08 | 2026-12-10 |
| [#5698](https://github.com/ROCm/AMDMIGraphX/pull/5698) | Remove the dead precompile_op from dumped split-K benchmark ... | @VishalX | merged | 2026-12-09 | 2026-12-10 |
| [#5627](https://github.com/ROCm/AMDMIGraphX/pull/5627) | [ROCM-34829] Parse ONNX Flatten of a symbolic input as a run... | @SanjayAMD | merged | 2026-12-01 | 2026-12-10 |
| [#5485](https://github.com/ROCm/AMDMIGraphX/pull/5485) | Time benchmark candidates as HIP graphs  | @kazhang2 | merged | 2026-11-06 | 2026-12-10 |
| [#5699](https://github.com/ROCm/AMDMIGraphX/pull/5699) | Set CHANGELOG for ROCm 10.3 | @VishalX | merged | 2026-12-09 | 2026-12-10 |
| [#5641](https://github.com/ROCm/AMDMIGraphX/pull/5641) | Keep the rounding and clamping before a quantized average po... | @SanjayAMD | merged | 2026-12-03 | 2026-12-10 |
| [#5687](https://github.com/ROCm/AMDMIGraphX/pull/5687) | Pin pipx below 1.19.3 to fix the CI docker build | @VishalX | merged | 2026-12-09 | 2026-12-09 |
| [#5501](https://github.com/ROCm/AMDMIGraphX/pull/5501) | Parse ONNX FLOAT8E4M3FN and FLOAT8E5M2 tensors | @ppetrovi-amd | merged | 2026-11-11 | 2026-12-09 |
| [#5673](https://github.com/ROCm/AMDMIGraphX/pull/5673) | Bump version to 2.21.0 | @VishalX | merged | 2026-12-07 | 2026-12-08 |
| [#5672](https://github.com/ROCm/AMDMIGraphX/pull/5672) | CI: switch ORT image back to microsoft/onnxruntime | @VishalX | merged | 2026-12-07 | 2026-12-08 |
| [#5503](https://github.com/ROCm/AMDMIGraphX/pull/5503) | Weigh channels_auto layout copies by the bytes they move | @ppetrovi-amd | merged | 2026-11-11 | 2026-12-08 |
| [#5674](https://github.com/ROCm/AMDMIGraphX/pull/5674) | Add a move constructor to value | @psakhamo | merged | 2026-12-07 | 2026-12-08 |
| [#5679](https://github.com/ROCm/AMDMIGraphX/pull/5679) | Add dynamic TinyLlama and Qwen examples  | @anilmartha | merged | 2026-12-08 | 2026-12-08 |
| [#5400](https://github.com/ROCm/AMDMIGraphX/pull/5400) | Support quantized concat in simplify_qdq | @pfultz2 | merged | 2026-10-15 | 2026-12-08 |
| [#5681](https://github.com/ROCm/AMDMIGraphX/pull/5681) | Fix/airadsw 1261 literal buffer owner P1 | @ivarusic-amd | merged | 2026-12-08 | 2026-12-08 |
| [#5644](https://github.com/ROCm/AMDMIGraphX/pull/5644) | [ROCM-35296] Use the channelwise convolution kernel for dept... | @SanjayAMD | merged | 2026-12-03 | 2026-12-08 |
| [#5643](https://github.com/ROCm/AMDMIGraphX/pull/5643) | Keep the parameter order when saving and loading a program | @kazhang2 | merged | 2026-12-03 | 2026-12-08 |
| [#5659](https://github.com/ROCm/AMDMIGraphX/pull/5659) | Bump onnx from 1.21.0 to 1.22.0 in /examples/object_detectio... | @dependabot[bot] | merged | 2026-12-05 | 2026-12-07 |
| [#5511](https://github.com/ROCm/AMDMIGraphX/pull/5511) | Compute symbolic values for int32 shape arithmetic | @klin-amd | merged | 2026-11-13 | 2026-12-06 |
| [#5576](https://github.com/ROCm/AMDMIGraphX/pull/5576) | Parse ONNX GatherElements with indices dynamic on the gather... | @klin-amd | merged | 2026-11-18 | 2026-12-06 |
| [#5657](https://github.com/ROCm/AMDMIGraphX/pull/5657) | Bump ROCm/rocm-security-gh/.github/workflows/security-baseli... | @dependabot[bot] | merged | 2026-12-05 | 2026-12-06 |
| [#5299](https://github.com/ROCm/AMDMIGraphX/pull/5299) | chore: add security scanning workflows | @haribabug | merged | 2026-09-22 | 2026-12-05 |
| [#5651](https://github.com/ROCm/AMDMIGraphX/pull/5651) | fix(security): address zizmor high findings in workflows for... | @VishalX | merged | 2026-12-04 | 2026-12-05 |
| [#5650](https://github.com/ROCm/AMDMIGraphX/pull/5650) | fix(security): bump vulnerable Python pins (trivy) for #5299 | @VishalX | merged | 2026-12-04 | 2026-12-05 |
| [#5655](https://github.com/ROCm/AMDMIGraphX/pull/5655) | TheRock packaging: amdrocm<ROCm major>-migraphx package name... | @CSkmd | merged | 2026-12-04 | 2026-12-05 |
| [#5575](https://github.com/ROCm/AMDMIGraphX/pull/5575) | Read ONNX Tile repeats from sym_eval when eval is empty | @klin-amd | merged | 2026-11-18 | 2026-12-05 |
| [#5620](https://github.com/ROCm/AMDMIGraphX/pull/5620) | [ROCM-34555] Fix dynamic_loader treating a successful dlopen... | @tanzeel-amd | merged | 2026-11-30 | 2026-12-05 |
| [#5597](https://github.com/ROCm/AMDMIGraphX/pull/5597) | Symbolic LLM Support  | @shivadbhavsar | merged | 2026-11-24 | 2026-12-05 |
| [#5649](https://github.com/ROCm/AMDMIGraphX/pull/5649) | fix(security): run git_tools commands without a shell (bandi... | @VishalX | merged | 2026-12-04 | 2026-12-05 |
| [#5648](https://github.com/ROCm/AMDMIGraphX/pull/5648) | fix(security): gitleaks allowlists for #5299 | @VishalX | merged | 2026-12-04 | 2026-12-05 |
| [#5637](https://github.com/ROCm/AMDMIGraphX/pull/5637) | Default MIGRAPHX_BUNDLE_TRITON_AMD_CODEGEN to OFF and instal... | @VishalX | merged | 2026-12-02 | 2026-12-04 |
| [#5619](https://github.com/ROCm/AMDMIGraphX/pull/5619) | Bump rocm-docs-core from 1.41.0 to 1.42.0 in /docs/sphinx | @dependabot[bot] | merged | 2026-11-30 | 2026-12-04 |
| [#5103](https://github.com/ROCm/AMDMIGraphX/pull/5103) | Loop subgraph support | @weizhu12-amd | merged | 2026-07-30 | 2026-12-04 |
| [#5645](https://github.com/ROCm/AMDMIGraphX/pull/5645) | Size pointwise tile LDS by the tiled argument's type | @anupsing-amd | merged | 2026-12-03 | 2026-12-04 |
| [#5475](https://github.com/ROCm/AMDMIGraphX/pull/5475) | Support per-channel quantized models with expanded QDQ param... | @royzhang-amd | merged | 2026-11-04 | 2026-12-03 |
| [#5496](https://github.com/ROCm/AMDMIGraphX/pull/5496) | Write a Loop scan output that the body returns as a paramete... | @klin-amd | merged | 2026-11-09 | 2026-12-03 |
| [#5642](https://github.com/ROCm/AMDMIGraphX/pull/5642) | [ROCM-35350] Set MIGRAPHX_GPU_HIP_FLAGS in test_gpu_compile_... | @tanzeel-amd | merged | 2026-12-03 | 2026-12-03 |
| [#5630](https://github.com/ROCm/AMDMIGraphX/pull/5630) | Changed recompile+external weights default behavior | @gkrivor | merged | 2026-12-02 | 2026-12-03 |
| [#5493](https://github.com/ROCm/AMDMIGraphX/pull/5493) | Direct FP32 3x3 stride-2 convolution kernel for gfx12 (conv3... | @kazhang2 | merged | 2026-11-09 | 2026-12-03 |
| [#5633](https://github.com/ROCm/AMDMIGraphX/pull/5633) | Update CI for 10.2 | @VishalX | merged | 2026-12-02 | 2026-12-03 |
| [#5512](https://github.com/ROCm/AMDMIGraphX/pull/5512) | MaskRCNN and SSD examples | @CharlieL7 | merged | 2026-11-13 | 2026-12-03 |
| [#5506](https://github.com/ROCm/AMDMIGraphX/pull/5506) | Support in-memory external initializers and avoid stack over... | @ivarusic-amd | merged | 2026-11-12 | 2026-12-03 |
| [#5502](https://github.com/ROCm/AMDMIGraphX/pull/5502) | Enable OCP fp8 for gfx117x | @ppetrovi-amd | merged | 2026-11-11 | 2026-12-03 |
| [#5618](https://github.com/ROCm/AMDMIGraphX/pull/5618) | Refuse external library kernels in a recompilable compile | @anilmartha | merged | 2026-11-30 | 2026-12-03 |
| [#5636](https://github.com/ROCm/AMDMIGraphX/pull/5636) | Jenkins: fetch only the commit being built on checkout | @VishalX | merged | 2026-12-02 | 2026-12-03 |
| [#5634](https://github.com/ROCm/AMDMIGraphX/pull/5634) | Move SLES and Windows CI to ROCm 10.2 | @VishalX | merged | 2026-12-02 | 2026-12-03 |
| [#5569](https://github.com/ROCm/AMDMIGraphX/pull/5569) | Parse Slice with run-time bounds over a static input as dyn_... | @kazhang2 | merged | 2026-11-18 | 2026-12-03 |
| [#5547](https://github.com/ROCm/AMDMIGraphX/pull/5547) | Keep inputs from enclosing modules when fusing into MLIR | @klin-amd | merged | 2026-11-17 | 2026-12-02 |
| [#5450](https://github.com/ROCm/AMDMIGraphX/pull/5450) | Combined data dependent support branches | @CharlieL7 | merged | 2026-10-28 | 2026-12-02 |
| [#5281](https://github.com/ROCm/AMDMIGraphX/pull/5281) | Bump soupsieve from 2.8.4 to 2.9 in /docs/sphinx | @dependabot[bot] | merged | 2026-09-18 | 2026-12-02 |
| [#5578](https://github.com/ROCm/AMDMIGraphX/pull/5578) | gpu: declare gfx_default_rocblas unconditionally to support ... | @akshat-lakhera | merged | 2026-11-18 | 2026-12-02 |
| [#5558](https://github.com/ROCm/AMDMIGraphX/pull/5558) | Keep the broadcast of a sliced 1-D tensor in find_slice_shap... | @klin-amd | merged | 2026-11-17 | 2026-12-02 |
| [#5548](https://github.com/ROCm/AMDMIGraphX/pull/5548) | Let the ONNX parser use given values for an input | @klin-amd | merged | 2026-11-17 | 2026-12-02 |
| [#5534](https://github.com/ROCm/AMDMIGraphX/pull/5534) | Keep nested converts that change the values | @klin-amd | merged | 2026-11-14 | 2026-12-02 |
| [#5611](https://github.com/ROCm/AMDMIGraphX/pull/5611) | [AIMIGRAPHX-1318] Add ATG zoo golden-value check to model zo... | @anupsing-amd | merged | 2026-11-27 | 2026-12-02 |
| [#5626](https://github.com/ROCm/AMDMIGraphX/pull/5626) | Install triton_amd_codegen privately with MIGraphX | @ilango100 | merged | 2026-12-01 | 2026-12-02 |
| [#5625](https://github.com/ROCm/AMDMIGraphX/pull/5625) | [ROCM-34829] Fix GPU gathernd reading non-standard indices t... | @SanjayAMD | merged | 2026-12-01 | 2026-12-02 |
| [#5524](https://github.com/ROCm/AMDMIGraphX/pull/5524) | Accept every type in GPU fixed_pad of a non-standard input | @klin-amd | merged | 2026-11-13 | 2026-12-01 |
| [#5598](https://github.com/ROCm/AMDMIGraphX/pull/5598) | Add a compile option to save the weights to an external file | @pfultz2 | merged | 2026-11-25 | 2026-12-01 |
| [#5613](https://github.com/ROCm/AMDMIGraphX/pull/5613) | gpu: launch clustered MLIR kernels correctly; add lds_carveo... | @anilmartha | merged | 2026-11-27 | 2026-12-01 |
| [#5591](https://github.com/ROCm/AMDMIGraphX/pull/5591) | [AIMIGRAPHX-1328] MXR Enhancements: external weights and sha... | @gkrivor | merged | 2026-11-23 | 2026-12-01 |
| [#5559](https://github.com/ROCm/AMDMIGraphX/pull/5559) | Skip GPU copies of empty arguments with offload copy | @klin-amd | merged | 2026-11-17 | 2026-12-01 |
| [#5546](https://github.com/ROCm/AMDMIGraphX/pull/5546) | Only fuse and split the users of an instruction in its own m... | @klin-amd | merged | 2026-11-17 | 2026-12-01 |
| [#5495](https://github.com/ROCm/AMDMIGraphX/pull/5495) | Fold single-element widening converts in propagate_constant ... | @klin-amd | merged | 2026-11-09 | 2026-12-01 |
| [#5516](https://github.com/ROCm/AMDMIGraphX/pull/5516) | Skip the slice-squeeze rewrite for a squeeze to a scalar (re... | @klin-amd | merged | 2026-11-13 | 2026-12-01 |
| [#5608](https://github.com/ROCm/AMDMIGraphX/pull/5608) | Default uninitialized_buffer to 16-byte alignment (fixes FP3... | @kazhang2 | merged | 2026-11-27 | 2026-12-01 |
| [#5617](https://github.com/ROCm/AMDMIGraphX/pull/5617) | Update RocMlirTriton revision | @ilango100 | merged | 2026-11-30 | 2026-12-01 |

## aiter (Active Development)
Repo: `ROCm/aiter` | Last collected: 2026-12-13T23:17:45Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#8239](https://github.com/ROCm/aiter/pull/8239) | [Triton/Gluon] Tune gfx1151 MHA forward configs and add opti... | @klin-amd | open | 2026-11-18 | 2026-12-13 |
| [#7994](https://github.com/ROCm/aiter/pull/7994) | [Triton/Gluon] Tune gfx1150 MHA forward configs and add opti... | @klin-amd | open | 2026-11-15 | 2026-12-13 |
| [#9639](https://github.com/ROCm/aiter/pull/9639) | [FlyDSL] [Perf] MegaMoEV2 DeepSeek-V4.1-Flash EP8 draft MoE:... | @ZhangLirong-amd | open | 2026-12-13 | 2026-12-13 |
| [#9667](https://github.com/ROCm/aiter/pull/9667) | [FlyDSL] [Kernel] [MLA] Add gfx1250 split-K sparse MLA decod... | @matthewygf | draft | 2026-12-13 | 2026-12-13 |
| [#9669](https://github.com/ROCm/aiter/pull/9669) | [Triton/Gluon] [Config] Tune gfx1201 MHA forward pe configs | @klin-amd | draft | 2026-12-13 | 2026-12-13 |
| [#6814](https://github.com/ROCm/aiter/pull/6814) | [Triton/Gluon] : Benchmarks model config changes | @rahulbatra85 | open | 2026-10-22 | 2026-12-13 |
| [#9666](https://github.com/ROCm/aiter/pull/9666) | [FlyDSL] [Perf] Fuse the DSv4.1 wq_b query RoPE and MXFP8 qu... | @radwivedula | open | 2026-12-13 | 2026-12-13 |
| [#9605](https://github.com/ROCm/aiter/pull/9605) | MHA v4: causal kv_splits="auto" models the launch's work-gro... | @jcaraban | open | 2026-12-11 | 2026-12-13 |
| [#9593](https://github.com/ROCm/aiter/pull/9593) | [ASM] MHA v4: causal rows for the hd128 dense recipes | @jcaraban | open | 2026-12-11 | 2026-12-13 |
| [#7307](https://github.com/ROCm/aiter/pull/7307) | [Triton] Add channel_rmsnorm: RMS norm over dim 1 + activati... | @klin-amd | draft | 2026-11-02 | 2026-12-13 |
| [#5897](https://github.com/ROCm/aiter/pull/5897) | [Triton/Gluon] gfx950 a16w16: compute-bound Gluon kernel sch... | @zhanglx13 | open | 2026-09-28 | 2026-12-13 |
| [#9654](https://github.com/ROCm/aiter/pull/9654) | [ASM] MHA v4: causal and block-causal BF16 hd256 on BSHD (gf... | @jcaraban | open | 2026-12-13 | 2026-12-13 |
| [#9149](https://github.com/ROCm/aiter/pull/9149) | [HIP] MHA v4: dense hd256 MX calls slice their keys with kv_... | @jcaraban | open | 2026-12-03 | 2026-12-13 |
| [#9636](https://github.com/ROCm/aiter/pull/9636) | [ASM] gfx942 MHA v4 BF16 sparse: the dense BF16 softmax sche... | @jcaraban | open | 2026-12-12 | 2026-12-13 |
| [#9248](https://github.com/ROCm/aiter/pull/9248) | [Triton/Gluon] [CI] [gfx1250] gemm_afp4wfp4_preshuffle: run ... | @azaidy | open | 2026-12-04 | 2026-12-13 |
| [#8787](https://github.com/ROCm/aiter/pull/8787) | [Triton/Gluon] Add gfx1100 MHA forward configs and optional ... | @klin-amd | open | 2026-11-26 | 2026-12-13 |
| [#9668](https://github.com/ROCm/aiter/pull/9668) | [Bugfix] sparse_mla_pp: 64-bit KV row addresses for pools ov... | @phambinhfin | draft | 2026-12-13 | 2026-12-13 |
| [#8257](https://github.com/ROCm/aiter/pull/8257) | [Triton/Gluon] [Feature] Add all_reduce_add_rmsnorm: fused a... | @amgddm | open | 2026-11-19 | 2026-12-13 |
| [#7530](https://github.com/ROCm/aiter/pull/7530) | [Triton/Gluon] [Kernel] Add a Triton fallback for paged_mxfp... | @Ragua1 | open | 2026-11-05 | 2026-12-13 |
| [#7281](https://github.com/ROCm/aiter/pull/7281) | [Triton/Gluon] Mask OOB e8m0 scales on the ragged-K path of ... | @Ragua1 | open | 2026-11-01 | 2026-12-13 |
| [#8511](https://github.com/ROCm/aiter/pull/8511) | test(mha): deterministic dQ at long seqlen with batch = nhea... | @riptide-compute | open | 2026-11-23 | 2026-12-13 |
| [#9494](https://github.com/ROCm/aiter/pull/9494) | [Docs] gfx1250 FFM emulator setup and debugging note | @riptide-compute | open | 2026-12-09 | 2026-12-13 |
| [#9490](https://github.com/ROCm/aiter/pull/9490) | [JIT] Add AITER_JIT_PREBUILT_ONLY, and a clear error when th... | @riptide-compute | open | 2026-12-09 | 2026-12-13 |
| [#9491](https://github.com/ROCm/aiter/pull/9491) | [RFC] [Bugfix] Deterministic mode for tuned split-K a8w8 GEM... | @riptide-compute | open | 2026-12-09 | 2026-12-13 |
| [#9495](https://github.com/ROCm/aiter/pull/9495) | [ASM] [Bugfix] gfx1250 bf16 FMHA fwd: keep the TDM descripto... | @riptide-compute | open | 2026-12-09 | 2026-12-13 |
| [#8217](https://github.com/ROCm/aiter/pull/8217) | [JIT] develop=True ops launch on their tensors' device strea... | @jcaraban | open | 2026-11-18 | 2026-12-13 |
| [#9421](https://github.com/ROCm/aiter/pull/9421) | [HIP] [CK] [JIT] Serve smoothquant_fwd and moe_smoothquant_f... | @Bernard-Liu | open | 2026-12-08 | 2026-12-13 |
| [#9665](https://github.com/ROCm/aiter/pull/9665) | [Bugfix] Pack INT4 values along the last dimension | @Zhuoxi2000 | open | 2026-12-13 | 2026-12-13 |
| [#9664](https://github.com/ROCm/aiter/pull/9664) | [ROCm][Perf] Integrate iter-71-small-kernel-fusion-bundle in... | @mpashkovskii | draft | 2026-12-13 | 2026-12-13 |
| [#9640](https://github.com/ROCm/aiter/pull/9640) | [FlyDSL] [Perf] MegaMoEV2 DeepSeek-V4.1-Flash EP8 A4W4 MTPR ... | @ZhangLirong-amd | open | 2026-12-13 | 2026-12-13 |
| [#9115](https://github.com/ROCm/aiter/pull/9115) | [HIP] [JIT] Update default gfx950 H64/H32 wide-cache decode ... | @yzhou103 | open | 2026-12-03 | 2026-12-13 |
| [#7538](https://github.com/ROCm/aiter/pull/7538) | [CK] [JIT] [Feature] Add model-specific MXFP4 A4W4 tuning pr... | @DaiXindi-AMD | open | 2026-11-06 | 2026-12-13 |
| [#9663](https://github.com/ROCm/aiter/pull/9663) | [Triton/Gluon] [Bugfix] Stop the pre-routed MoE token-count ... | @DaiXindi-AMD | open | 2026-12-13 | 2026-12-13 |
| [#9534](https://github.com/ROCm/aiter/pull/9534) | [Config] [Perf] Add swiglu_limit=10 fused-MoE rows for GLM-5... | @phambinhfin | draft | 2026-12-09 | 2026-12-13 |
| [#9643](https://github.com/ROCm/aiter/pull/9643) | [Triton/Gluon] [Bugfix] Keep the raw E8M0 254 scale from flu... | @DaiXindi-AMD | open | 2026-12-13 | 2026-12-13 |
| [#6124](https://github.com/ROCm/aiter/pull/6124) | [Triton/Gluon] [Bugfix] Guard SiLU backward on unsupported a... | @DaiXindi-AMD | open | 2026-10-03 | 2026-12-13 |
| [#9445](https://github.com/ROCm/aiter/pull/9445) | [Config] Tune Qwen3.5 & Qwen3.8 BF16 and FP8 PTPC GEMMs on M... | @sammysun0711 | open | 2026-12-08 | 2026-12-13 |
| [#7988](https://github.com/ROCm/aiter/pull/7988) | [FlyDSL] [gfx1250] Tune MXFP8 bpreshuffle GEMM | @jli-melchior | open | 2026-11-15 | 2026-12-13 |
| [#8026](https://github.com/ROCm/aiter/pull/8026) | [HIP] [OPUS] Add opus gfx950 a8w8 mxfp8 1x32 gemm bpreshuffl... | @Fyzyukk | open | 2026-11-16 | 2026-12-13 |
| [#7979](https://github.com/ROCm/aiter/pull/7979) | [HIP] [CK] [OPUS] Add opus mxfp4 bpreshuffle nt gemm | @Fyzyukk | open | 2026-11-15 | 2026-12-13 |
| [#9303](https://github.com/ROCm/aiter/pull/9303) | [HIP] [OPUS] Run the MXFP8 bpreshuffle OPUS GEMM at any M, r... | @Fyzyukk | open | 2026-12-05 | 2026-12-13 |
| [#7320](https://github.com/ROCm/aiter/pull/7320) | [Triton/Gluon] Add conv2d_depthwise with a fused bias, activ... | @klin-amd | open | 2026-11-02 | 2026-12-13 |
| [#9564](https://github.com/ROCm/aiter/pull/9564) | [HIP] [Bugfix] bf16 GEMM bpreshuffle: fall back to FlyDSL wh... | @yzhou103 | open | 2026-12-10 | 2026-12-13 |
| [#9084](https://github.com/ROCm/aiter/pull/9084) | [Triton/Gluon] [Kernel] Pack dual-orientation MXFP4 expert w... | @DaiXindi-AMD | draft | 2026-12-02 | 2026-12-13 |
| [#7983](https://github.com/ROCm/aiter/pull/7983) | [HIP] [OPUS] Add opus gfx950 a4w4 no-shuffle nt gemm | @Fyzyukk | open | 2026-11-15 | 2026-12-13 |
| [#8541](https://github.com/ROCm/aiter/pull/8541) | [CK] [Bugfix] Make a8w8 blockscale split-K deterministic | @AndreasKaratzas | open | 2026-11-24 | 2026-12-13 |
| [#9644](https://github.com/ROCm/aiter/pull/9644) | [Config] [Perf] gfx950 DeepSeek-V4.1-Flash lm_head BF16 (N=1... | @ZhangLirong-amd | open | 2026-12-13 | 2026-12-13 |
| [#9582](https://github.com/ROCm/aiter/pull/9582) | [ASM] [HIP] feat(mha): paged KV and sliding window for the g... | @fangche123 | open | 2026-12-11 | 2026-12-13 |
| [#8698](https://github.com/ROCm/aiter/pull/8698) | [Triton/Gluon] Dynamic per-token FP8 outputs for the DiT Ada... | @Shan2L | open | 2026-11-25 | 2026-12-13 |
| [#7277](https://github.com/ROCm/aiter/pull/7277) | [Triton/Gluon] MHA fp8 prefill: run the fp16 kernel on archs... | @Ragua1 | open | 2026-11-01 | 2026-12-13 |
| [#7088](https://github.com/ROCm/aiter/pull/7088) | [Triton/Gluon] [Perf] unified_attention: split KV by actual ... | @yuychang | open | 2026-10-28 | 2026-12-13 |
| [#7629](https://github.com/ROCm/aiter/pull/7629) | [Triton/Gluon] fused_clamp_act_mul: Do not recompile per row... | @eppaneamd | open | 2026-11-08 | 2026-12-13 |
| [#7821](https://github.com/ROCm/aiter/pull/7821) | [Triton/Gluon] [HIP] [OPUS] FP8 DMA deepseek prefill | @Chi-Chu319 | open | 2026-11-11 | 2026-12-13 |
| [#7891](https://github.com/ROCm/aiter/pull/7891) | [Triton/Gluon] [GFX12] sparse_mla_fwd wiring for 640-B align... | @k50112113 | open | 2026-11-12 | 2026-12-13 |
| [#7997](https://github.com/ROCm/aiter/pull/7997) | [Triton/Gluon] [Perf] sparse_mla_fwd: optional fused Q RoPE ... | @Fangzhou-Ai | open | 2026-11-15 | 2026-12-13 |
| [#6830](https://github.com/ROCm/aiter/pull/6830) | [Triton/Gluon] [Kernel] Add an eight-row FP8 MQA logits path... | @iraj465 | open | 2026-10-22 | 2026-12-13 |
| [#7637](https://github.com/ROCm/aiter/pull/7637) | [Triton/Gluon] gemm_a16w16_atomic: fix wrong results when th... | @klin-amd | open | 2026-11-09 | 2026-12-13 |
| [#7910](https://github.com/ROCm/aiter/pull/7910) | [Triton] [Bugfix] gemm_afp4wfp4: run short K loops with a ma... | @xiaobochen-amd | open | 2026-11-13 | 2026-12-13 |
| [#7564](https://github.com/ROCm/aiter/pull/7564) | [Triton/Gluon] gfx950: add opt-in ping-pong Gluon kernel for... | @nidal567 | open | 2026-11-06 | 2026-12-13 |
| [#7554](https://github.com/ROCm/aiter/pull/7554) | [Triton/Gluon] [Bugfix] gemm_afp4wfp4: mask K-tail scales wi... | @vorapolsiloai | open | 2026-11-06 | 2026-12-13 |
| [#7090](https://github.com/ROCm/aiter/pull/7090) | [Triton/Gluon] Cache gfx1250 GEMM layout metadata on the hos... | @xytpai | open | 2026-10-28 | 2026-12-13 |
| [#7033](https://github.com/ROCm/aiter/pull/7033) | [Triton/Gluon] Fix GLM-5.3 FP8 GEMM batch consistency | @Qubitium | open | 2026-10-27 | 2026-12-13 |
| [#9317](https://github.com/ROCm/aiter/pull/9317) | [HIP] perf(mla/fp8): eliminate gfx950 KV LDS bank conflicts | @djsaunde | open | 2026-12-06 | 2026-12-13 |
| [#7031](https://github.com/ROCm/aiter/pull/7031) | [Triton/Gluon] [HIP] [OPUS] [GEMM] Keep GLM-5.3 BF16 project... | @Qubitium | open | 2026-10-27 | 2026-12-13 |
| [#7594](https://github.com/ROCm/aiter/pull/7594) | [Triton/Gluon] mha variant for varlen | @omuhamma | open | 2026-11-06 | 2026-12-13 |
| [#6868](https://github.com/ROCm/aiter/pull/6868) | [Triton/Gluon] Support non-causal right sliding window in Tr... | @Abdennacer-Badaoui | open | 2026-10-23 | 2026-12-13 |
| [#6753](https://github.com/ROCm/aiter/pull/6753) | [Triton/Gluon] [Config] [gfx950] unified_attention: num_stag... | @azaidy | open | 2026-10-21 | 2026-12-13 |
| [#6867](https://github.com/ROCm/aiter/pull/6867) | [Triton/Gluon] Allow a right window with causal sliding-wind... | @Abdennacer-Badaoui | open | 2026-10-23 | 2026-12-13 |
| [#6851](https://github.com/ROCm/aiter/pull/6851) | [Triton/Gluon] perf(triton): tune gfx950 one-kernel MHA back... | @sunxxuns | open | 2026-10-22 | 2026-12-13 |
| [#7680](https://github.com/ROCm/aiter/pull/7680) | [Triton/Gluon] pa_prefill_sparse: single-pass gluon kernel f... | @eppaneamd | open | 2026-11-09 | 2026-12-13 |
| [#6445](https://github.com/ROCm/aiter/pull/6445) | [Triton/Gluon] Gluon PA decode: ragged (varlen) query suppor... | @andrei-kochin | open | 2026-10-12 | 2026-12-13 |
| [#7027](https://github.com/ROCm/aiter/pull/7027) | [Triton/Gluon] [gfx950] unified_attention: two-chunk QK dot ... | @tkarttunen | open | 2026-10-27 | 2026-12-13 |
| [#6755](https://github.com/ROCm/aiter/pull/6755) | [Triton/Gluon] gfx950 Gluon unified attention: mask stale V ... | @WhatGhost | open | 2026-10-21 | 2026-12-13 |
| [#6143](https://github.com/ROCm/aiter/pull/6143) | [Triton/Gluon] [Config] [Perf] Tune MiMo-V2.6 unified-attent... | @pbkowalski | open | 2026-10-05 | 2026-12-13 |
| [#6475](https://github.com/ROCm/aiter/pull/6475) | [Triton/Gluon] [Bugfix] unified_attention: mask the V page t... | @aaab8b | open | 2026-10-13 | 2026-12-13 |
| [#6108](https://github.com/ROCm/aiter/pull/6108) | [Triton/Gluon] Add non-causal support to unified attention | @amd-xavierwang | open | 2026-10-02 | 2026-12-13 |
| [#5868](https://github.com/ROCm/aiter/pull/5868) | [Triton/Gluon] unified_attention 2D: optional block skipping... | @amd-sonsingh | open | 2026-09-26 | 2026-12-13 |
| [#7065](https://github.com/ROCm/aiter/pull/7065) | [Triton/Gluon] [MoE] One-launch decode sort that also zeroes... | @micah-wil | open | 2026-10-28 | 2026-12-13 |
| [#6816](https://github.com/ROCm/aiter/pull/6816) | [Triton/Gluon] [GFX1250] Add bench MOE EP with no-mega suppo... | @k50112113 | open | 2026-10-22 | 2026-12-13 |
| [#7906](https://github.com/ROCm/aiter/pull/7906) | [Triton/Gluon] Flashkda k2 pipelined pass a doc | @Liang-jianhao97 | open | 2026-11-13 | 2026-12-13 |
| [#7413](https://github.com/ROCm/aiter/pull/7413) | [Triton/Gluon] [Feature] FlashKDA: store the recurrent state... | @davzhuAMD | open | 2026-11-03 | 2026-12-13 |
| [#7360](https://github.com/ROCm/aiter/pull/7360) | [Triton/Gluon] [Perf] [KDA] Optimize the gfx950 FlashKDA pre... | @waqahmed-amd-fi | open | 2026-11-02 | 2026-12-13 |
| [#7069](https://github.com/ROCm/aiter/pull/7069) | [Triton/Gluon] GDR decode: optional deferred spec-decode sta... | @zhentaocc | open | 2026-10-28 | 2026-12-13 |
| [#6912](https://github.com/ROCm/aiter/pull/6912) | [Triton/Gluon] [Bugfix] KDA: keep empty sequences in the chu... | @eppaneamd | open | 2026-10-25 | 2026-12-13 |
| [#6498](https://github.com/ROCm/aiter/pull/6498) | [Triton/Gluon] KDA: add the chunk_delta_attn backward pass | @Micky774 | open | 2026-10-13 | 2026-12-13 |
| [#7815](https://github.com/ROCm/aiter/pull/7815) | [Triton/Gluon] [QSA] Add qsa_select_paged_groups for row-sha... | @zovonoir | open | 2026-11-11 | 2026-12-13 |
| [#7614](https://github.com/ROCm/aiter/pull/7614) | [Triton/Gluon] [Config] [Perf] Tune gfx950 FP8 blockscale se... | @XinyuJiangCMU | open | 2026-11-07 | 2026-12-13 |
| [#6961](https://github.com/ROCm/aiter/pull/6961) | [Triton/Gluon] [ASM] [HIP] [MLA] Add Kimi-K3 HipKittens MLA ... | @aryatsc | open | 2026-10-26 | 2026-12-13 |
| [#6848](https://github.com/ROCm/aiter/pull/6848) | [Triton/Gluon] feat(triton): add M-FALCON candidate attentio... | @sunxxuns | open | 2026-10-22 | 2026-12-13 |
| [#5090](https://github.com/ROCm/aiter/pull/5090) | [Triton/Gluon] [Bugfix] fwd_decode: only one K-block program... | @mark14wu | open | 2026-08-28 | 2026-12-13 |
| [#7406](https://github.com/ROCm/aiter/pull/7406) | [Triton/Gluon] Add pa_mqa_logits_shared_pages as a paged_mqa... | @akii96 | open | 2026-11-03 | 2026-12-13 |
| [#7966](https://github.com/ROCm/aiter/pull/7966) | [Triton/Gluon] gfx942 a16w4: optional STRIP16 weight layout ... | @ishara0925 | open | 2026-11-14 | 2026-12-13 |
| [#7965](https://github.com/ROCm/aiter/pull/7965) | [Triton/Gluon] gfx942 a16w4: tuned prefill launch configs (b... | @ishara0925 | open | 2026-11-14 | 2026-12-13 |
| [#7964](https://github.com/ROCm/aiter/pull/7964) | [Triton/Gluon] gfx942 a16w4: fp16 B operand with the e8m0 sc... | @ishara0925 | open | 2026-11-14 | 2026-12-13 |
| [#6908](https://github.com/ROCm/aiter/pull/6908) | [Triton/Gluon] gfx942: A16W4 (bf16 x MXFP4) MoE GEMM with v_... | @ishara0925 | open | 2026-10-25 | 2026-12-13 |
| [#7120](https://github.com/ROCm/aiter/pull/7120) | [Triton/Gluon] gfx1250 fused Q/K Gemma RMSNorm + MRoPE + KV ... | @Boss2002n | open | 2026-10-29 | 2026-12-13 |
| [#6967](https://github.com/ROCm/aiter/pull/6967) | [Triton/Gluon] Add fused MoE routing kernel | @azaidy | open | 2026-10-26 | 2026-12-13 |
| [#7902](https://github.com/ROCm/aiter/pull/7902) | [Triton/Gluon] Tune gfx1250 Gluon A4W4 MoE prefill GEMM1 BLO... | @Liang-jianhao97 | open | 2026-11-13 | 2026-12-13 |
| [#7789](https://github.com/ROCm/aiter/pull/7789) | [Triton/Gluon] [CI] attn_res_gate: gfx1250 Gluon TDM and arc... | @yanxuer-999 | open | 2026-11-11 | 2026-12-13 |
| [#7632](https://github.com/ROCm/aiter/pull/7632) | [Triton/Gluon] [Bugfix] gfx1250 a4w4 MoE decode: store the o... | @hubertlu-tw | open | 2026-11-08 | 2026-12-13 |
| [#7417](https://github.com/ROCm/aiter/pull/7417) | [Triton/Gluon] fixed a moe bug related to swiglu on gfx1250 | @scxiao | open | 2026-11-03 | 2026-12-13 |
| [#7256](https://github.com/ROCm/aiter/pull/7256) | [Triton/Gluon] [CI] [gfx1250] fused_rmsnorm_add: row kernel,... | @Boss2002n | open | 2026-10-31 | 2026-12-13 |
| [#7118](https://github.com/ROCm/aiter/pull/7118) | [Triton/Gluon] gfx1250 fused Q/K Gemma RMSNorm + MRoPE for Q... | @Boss2002n | open | 2026-10-28 | 2026-12-13 |
| [#7975](https://github.com/ROCm/aiter/pull/7975) | [Triton/Gluon] Feat/gfx1250 replayssm kda verify | @Liang-jianhao97 | open | 2026-11-15 | 2026-12-13 |
| [#7916](https://github.com/ROCm/aiter/pull/7916) | [Triton/Gluon] Optimize gfx1250 KDA decode with cached launc... | @Liang-jianhao97 | open | 2026-11-13 | 2026-12-13 |
| [#7107](https://github.com/ROCm/aiter/pull/7107) | [Triton/Gluon] [gfx1250] Fused GDN speculative-verify step o... | @ahmed-bsod | open | 2026-10-28 | 2026-12-13 |
| [#6905](https://github.com/ROCm/aiter/pull/6905) | [Triton/Gluon] [gfx1250] Fused GDN decode for Qwen3.5/3.8 on... | @ahmed-bsod | open | 2026-10-24 | 2026-12-13 |
| [#7836](https://github.com/ROCm/aiter/pull/7836) | [Triton/Gluon] [gfx1250] unified_attention: bound 2D gathere... | @ahmed-bsod | open | 2026-11-11 | 2026-12-13 |
| [#7743](https://github.com/ROCm/aiter/pull/7743) | [Triton/Gluon] [Config] [Perf] [gfx1250] unified attention 3... | @akao-amd | open | 2026-11-10 | 2026-12-13 |
| [#7607](https://github.com/ROCm/aiter/pull/7607) | [Triton/Gluon] [gfx1250] MLA decode: tune H64 and TP8, add s... | @justinrosner | open | 2026-11-07 | 2026-12-13 |
| [#7603](https://github.com/ROCm/aiter/pull/7603) | [Triton/Gluon] Add more support to mxfp8 attention | @lburzawa | open | 2026-11-07 | 2026-12-13 |
| [#6241](https://github.com/ROCm/aiter/pull/6241) | [Triton/Gluon] Add improved fused kv cache kernel for DSR1 | @azaidy | open | 2026-10-08 | 2026-12-13 |
| [#6081](https://github.com/ROCm/aiter/pull/6081) | [Triton/Gluon] Fix: gfx1250 unified attention faults and NaN... | @mqhc2020 | open | 2026-10-02 | 2026-12-13 |
| [#5010](https://github.com/ROCm/aiter/pull/5010) | [Triton/Gluon] Support caller-defined padding cache slot in ... | @tanth47 | open | 2026-08-26 | 2026-12-13 |
| [#7768](https://github.com/ROCm/aiter/pull/7768) | [Triton/Gluon] [gfx1250] gemm_a16w16: workgroup clusters on ... | @azaidy | open | 2026-11-10 | 2026-12-13 |
| [#7697](https://github.com/ROCm/aiter/pull/7697) | [Triton/Gluon] [gfx1250] gemm_a16w16: add compute_bound_clus... | @ahmed-bsod | open | 2026-11-10 | 2026-12-13 |
| [#7420](https://github.com/ROCm/aiter/pull/7420) | [Triton/Gluon] [Config] [gfx1250] Qwen3.5-35B-A3B DP: retune... | @Boss2002n | open | 2026-11-03 | 2026-12-13 |
| [#7364](https://github.com/ROCm/aiter/pull/7364) | [Triton/Gluon] [gfx1250] Add WG cluster stream-k GEMM `gemm_... | @xiaohuguo2023 | open | 2026-11-02 | 2026-12-13 |
| [#7122](https://github.com/ROCm/aiter/pull/7122) | [Triton/Gluon] Add a gfx1250 Gluon gemm_a16w16 + all-reduce ... | @Boss2002n | open | 2026-10-29 | 2026-12-13 |
| [#6043](https://github.com/ROCm/aiter/pull/6043) | [Triton/Gluon] Tune bf16 a16w16 GEMM for Qwen3.5-397B on gfx... | @mqhc2020 | open | 2026-10-01 | 2026-12-13 |
| [#6372](https://github.com/ROCm/aiter/pull/6372) | [Triton/Gluon] Add gfx1201 Triton support for per-channel FP... | @jyohukuchan | open | 2026-10-10 | 2026-12-13 |
| [#7339](https://github.com/ROCm/aiter/pull/7339) | [Triton/Gluon] Add conv2d_nearest_up2x_3x3: nearest x2 upsam... | @klin-amd | open | 2026-11-02 | 2026-12-13 |
| [#6710](https://github.com/ROCm/aiter/pull/6710) | [Triton/Gluon] Add fused_layernorm_indexed_adaln for diffusi... | @klin-amd | open | 2026-10-20 | 2026-12-13 |
| [#7585](https://github.com/ROCm/aiter/pull/7585) | [Triton/Gluon] [Config] Add gfx1201 SonicMoE config | @klin-amd | open | 2026-11-06 | 2026-12-13 |
| [#7843](https://github.com/ROCm/aiter/pull/7843) | [Triton/Gluon] [Config] Add gfx1201 ff_a16w16_fused configs | @klin-amd | open | 2026-11-12 | 2026-12-13 |
| [#7782](https://github.com/ROCm/aiter/pull/7782) | [Triton/Gluon] [Config] Add gfx1201 gemm_a16w16_persistent c... | @klin-amd | open | 2026-11-10 | 2026-12-13 |
| [#7502](https://github.com/ROCm/aiter/pull/7502) | [Triton/Gluon] [Config] Add gfx1201 batched_gemm_a16w16 conf... | @klin-amd | open | 2026-11-05 | 2026-12-13 |
| [#7492](https://github.com/ROCm/aiter/pull/7492) | [Triton/Gluon] [Config] [gfx1201] Add tuned gemm_a16w16 shap... | @klin-amd | open | 2026-11-05 | 2026-12-13 |
| [#7378](https://github.com/ROCm/aiter/pull/7378) | [Triton/Gluon] [Config] Tune gfx1201 gemm_a16w16 DEFAULT.jso... | @klin-amd | open | 2026-11-03 | 2026-12-13 |
| [#7628](https://github.com/ROCm/aiter/pull/7628) | [Triton/Gluon] [Config] gfx1151 gemm_a16w16: shape-specific ... | @klin-amd | open | 2026-11-08 | 2026-12-13 |
| [#7467](https://github.com/ROCm/aiter/pull/7467) | [Triton/Gluon] [Config] gfx1151 batched_gemm_a16w16: B-speci... | @klin-amd | open | 2026-11-04 | 2026-12-13 |
| [#6986](https://github.com/ROCm/aiter/pull/6986) | [Triton/Gluon] batched_gemm_bf16: tile-major grid on gfx1151 | @klin-amd | open | 2026-10-27 | 2026-12-13 |
| [#7998](https://github.com/ROCm/aiter/pull/7998) | [Triton/Gluon] [Config] Tune gfx1150 unified_attention confi... | @klin-amd | open | 2026-11-15 | 2026-12-13 |
| [#7154](https://github.com/ROCm/aiter/pull/7154) | [Triton/Gluon] [Config] Add gfx1150 Conv3D configs | @klin-amd | open | 2026-10-29 | 2026-12-13 |
| [#7627](https://github.com/ROCm/aiter/pull/7627) | [Triton/Gluon] [Config] Add gfx1150 batched_gemm_a16w16 conf... | @klin-amd | open | 2026-11-08 | 2026-12-13 |
| [#7312](https://github.com/ROCm/aiter/pull/7312) | [Triton] Add fused_qk_norm_rope_across_heads: cross-head Q/K... | @klin-amd | draft | 2026-11-02 | 2026-12-13 |
| [#9552](https://github.com/ROCm/aiter/pull/9552) | [FlyDSL] [Perf] Apply Group-M order on all gfx950 A16W16 gri... | @xiaohuguo2023 | open | 2026-12-10 | 2026-12-13 |
| [#9642](https://github.com/ROCm/aiter/pull/9642) | [Triton/Gluon] [Config] Add gfx1100 ff_a16w16_fused configs | @klin-amd | open | 2026-12-13 | 2026-12-13 |
| [#7345](https://github.com/ROCm/aiter/pull/7345) | [FlyDSL] perf(mega_moe): gfx1250 decode megakernel - dispatc... | @GwilliamHu | open | 2026-11-02 | 2026-12-13 |
| [#9461](https://github.com/ROCm/aiter/pull/9461) | [FlyDSL] [gfx1250] Add four-stage MegaMoE for EP4 prefill (T... | @yanguahe | open | 2026-12-08 | 2026-12-13 |
| [#9508](https://github.com/ROCm/aiter/pull/9508) | [Triton/Gluon] [Perf] gfx1250: route compute-bound batched B... | @Liang-jianhao97 | open | 2026-12-09 | 2026-12-13 |
| [#8778](https://github.com/ROCm/aiter/pull/8778) | [HIP] [CK] [FlyDSL] [gfx1250] K3 TP1 a8w8 GEMM: compute N ta... | @aoli26 | open | 2026-11-26 | 2026-12-13 |
| [#7244](https://github.com/ROCm/aiter/pull/7244) | [Triton/Gluon] [Feature] unified_attention: support causal=F... | @yuychang | open | 2026-10-31 | 2026-12-13 |
| [#9612](https://github.com/ROCm/aiter/pull/9612) | [Triton/Gluon] gfx950 unified attention: don't split FP8 pre... | @mjkvaak-amd | open | 2026-12-11 | 2026-12-13 |
| [#8512](https://github.com/ROCm/aiter/pull/8512) | [FlyDSL] Count tile2_pad in the stage-1 XCD remap grid | @peymanr | open | 2026-11-23 | 2026-12-13 |
| [#8475](https://github.com/ROCm/aiter/pull/8475) | [Fix] skinny_gemm: make strided input contiguous before skin... | @peymanr | open | 2026-11-23 | 2026-12-13 |
| [#8059](https://github.com/ROCm/aiter/pull/8059) | [HIP] [Fix] Keep mha_bwd's deterministic split clamp compili... | @Ruturaj4 | open | 2026-11-16 | 2026-12-13 |
| [#7913](https://github.com/ROCm/aiter/pull/7913) | [HIP] [FlyDSL] [gfx1250] MLA PS1: take 32/64-head multi-toke... | @gbyu-amd | open | 2026-11-13 | 2026-12-13 |
| [#7849](https://github.com/ROCm/aiter/pull/7849) | [CI] Re-enable single-node multi-GPU MoE tests | @gyohuangxin | open | 2026-11-12 | 2026-12-13 |
| [#7705](https://github.com/ROCm/aiter/pull/7705) | [Triton/Gluon] [Config] Add gfx1150 fused_reduce_add_rmsnorm... | @klin-amd | open | 2026-11-10 | 2026-12-13 |
| [#7704](https://github.com/ROCm/aiter/pull/7704) | [Triton/Gluon] [Config] Add gfx1150 gemm_a16w16_atomic confi... | @klin-amd | open | 2026-11-10 | 2026-12-13 |
| [#7369](https://github.com/ROCm/aiter/pull/7369) | [Triton/Gluon] [Config] Add gfx1201 RMSNorm large-M/small-N ... | @klin-amd | open | 2026-11-03 | 2026-12-13 |
| [#9599](https://github.com/ROCm/aiter/pull/9599) | dist: close MessageQueue sockets before destroying the conte... | @yitingw1 | open | 2026-12-11 | 2026-12-13 |
| [#7059](https://github.com/ROCm/aiter/pull/7059) | [Triton/Gluon] [Config] Add gfx1150 RMSNorm large-M/small-N ... | @klin-amd | open | 2026-10-28 | 2026-12-13 |
| [#7001](https://github.com/ROCm/aiter/pull/7001) | [FlyDSL] [Perf] MegaMoE: faster compact Stage1 producer and ... | @chushic | open | 2026-10-27 | 2026-12-13 |
| [#9627](https://github.com/ROCm/aiter/pull/9627) | [Triton/Gluon] [Config] [Perf] Tune gfx1250 Gluon a16w16 and... | @amd-jrosas | open | 2026-12-12 | 2026-12-13 |
| [#9628](https://github.com/ROCm/aiter/pull/9628) | [Triton/Gluon] [Config] [Perf] Tune gfx1250 Gluon a4w4 MoE f... | @amd-jrosas | open | 2026-12-12 | 2026-12-13 |
| [#9337](https://github.com/ROCm/aiter/pull/9337) | [Triton/Gluon] : Add rep field for RotatingBuffer bench func... | @rahulbatra85 | open | 2026-12-06 | 2026-12-13 |
| [#9433](https://github.com/ROCm/aiter/pull/9433) | Fix padded queries and output contracts in gfx1250 FP8 split... | @ZLkanyo009 | open | 2026-12-08 | 2026-12-13 |
| [#6712](https://github.com/ROCm/aiter/pull/6712) | [CI] [Test] Check that an A16W16 AOT replay cache serves a R... | @yuychang | open | 2026-10-20 | 2026-12-13 |
| [#9286](https://github.com/ROCm/aiter/pull/9286) | [ASM] [Bugfix] Set the query-length mask registers before th... | @jgong5 | open | 2026-12-05 | 2026-12-13 |
| [#9427](https://github.com/ROCm/aiter/pull/9427) | [Bugfix] Time the selected GEMM1 epilogue in explicit MXMOE ... | @yuychang | draft | 2026-12-08 | 2026-12-13 |
| [#9394](https://github.com/ROCm/aiter/pull/9394) | [FlyDSL] [CI] [Perf] MegaMoEV2 staged route: faster DeepSeek... | @chao-xu-spec | open | 2026-12-07 | 2026-12-13 |
| [#7497](https://github.com/ROCm/aiter/pull/7497) | [FlyDSL] [CI] [MoE] Intra-node EP dispatch/combine without t... | @yhl-amd | open | 2026-11-05 | 2026-12-13 |
| [#9592](https://github.com/ROCm/aiter/pull/9592) | [Triton/Gluon] [Kernel] Add grouped column-wise MXFP4 quanti... | @DaiXindi-AMD | open | 2026-12-11 | 2026-12-13 |
| [#9596](https://github.com/ROCm/aiter/pull/9596) | [Triton/Gluon] [Bugfix] Fix Sonic grouped GEMM compile failu... | @DaiXindi-AMD | open | 2026-12-11 | 2026-12-13 |
| [#8501](https://github.com/ROCm/aiter/pull/8501) | [HIP] [OPUS] Add gfx950 bf16 grouped gemm (m_grouped / k_gro... | @Fyzyukk | open | 2026-11-23 | 2026-12-13 |
| [#8502](https://github.com/ROCm/aiter/pull/8502) | [HIP] [OPUS] Add gfx950 blockscale grouped gemm (m_grouped /... | @Fyzyukk | open | 2026-11-23 | 2026-12-13 |
| [#9631](https://github.com/ROCm/aiter/pull/9631) | [ASM] [Bugfix] mla_a8w8_qh64_qseqlen1_gqaratio64: wait for t... | @jgong5 | open | 2026-12-12 | 2026-12-13 |
| [#9558](https://github.com/ROCm/aiter/pull/9558) | [FlyDSL] [CI] MegaMoEV2: fused routes only; delete the stage... | @GwilliamHu | open | 2026-12-10 | 2026-12-13 |
| [#9630](https://github.com/ROCm/aiter/pull/9630) | [ASM] [Bugfix] pa_bf16_noquant_gqa16_1tg_4w: retire the bloc... | @jgong5 | open | 2026-12-12 | 2026-12-13 |
| [#8658](https://github.com/ROCm/aiter/pull/8658) | [FlyDSL] [MoE] [Perf] DeepSeek-V4.1-Flash TP4 A8W4: stage 1 ... | @amd-pedghazi | open | 2026-11-25 | 2026-12-13 |
| [#9075](https://github.com/ROCm/aiter/pull/9075) | [HIP] [FlyDSL] Small-M decode GEMM kernels as hgemm policies... | @vedenev-amd | open | 2026-12-02 | 2026-12-13 |
| [#9547](https://github.com/ROCm/aiter/pull/9547) | [FlyDSL] [CI] [Perf] Add gfx950 A16W16 tile sizes and partia... | @xiaohuguo2023 | open | 2026-12-10 | 2026-12-13 |
| [#8888](https://github.com/ROCm/aiter/pull/8888) | [Triton/Gluon] Add gfx1100 fused_gemm_a16w16_mul_add config ... | @klin-amd | open | 2026-11-29 | 2026-12-13 |
| [#9455](https://github.com/ROCm/aiter/pull/9455) | [FlyDSL] [Perf] Add resident compact STREAM MegaMoE for gfx1... | @yanguahe | open | 2026-12-08 | 2026-12-13 |
| [#9452](https://github.com/ROCm/aiter/pull/9452) | [FlyDSL] [Perf] Tune MegaMoE S1F shared-expert prefill on gf... | @yanguahe | open | 2026-12-08 | 2026-12-13 |
| [#9211](https://github.com/ROCm/aiter/pull/9211) | [Config] Muse Spark Open gfx950 FlyDSL tuned rows: EP prefil... | @mawong-amd | open | 2026-12-04 | 2026-12-13 |
| [#7293](https://github.com/ROCm/aiter/pull/7293) | [Triton/Gluon] Add gfx1150 fused_gemm_a16w16_mul_add config ... | @klin-amd | open | 2026-11-02 | 2026-12-13 |
| [#9269](https://github.com/ROCm/aiter/pull/9269) | [Triton/Gluon] gfx950 unified attention: scale FP8 P to 256 | @mawong-amd | open | 2026-12-04 | 2026-12-13 |
| [#9500](https://github.com/ROCm/aiter/pull/9500) | [FlyDSL] MoE stage 2: optional sorted-order A rows (a_sorted... | @mawong-amd | open | 2026-12-09 | 2026-12-13 |
| [#8069](https://github.com/ROCm/aiter/pull/8069) | [Triton/Gluon] [gfx1250] DSA indexer prefill top-k (k=2048) | @omuhamma | open | 2026-11-17 | 2026-12-13 |
| [#6904](https://github.com/ROCm/aiter/pull/6904) | [HIP] Add gfx1101 to allowed_archs in csrc/cpp_itfs/utils.py | @Ragua1 | open | 2026-10-24 | 2026-12-13 |
| [#7248](https://github.com/ROCm/aiter/pull/7248) | [FlyDSL] [Perf] Avoid empty Tensor construction for omitted ... | @xytpai | open | 2026-10-31 | 2026-12-13 |
| [#7261](https://github.com/ROCm/aiter/pull/7261) | [FlyDSL] [Perf] Cache immutable grouped MoE integer config p... | @xytpai | open | 2026-11-01 | 2026-12-13 |
| [#7764](https://github.com/ROCm/aiter/pull/7764) | [JIT] Bind load_hip_runtime to the HIP runtime already loade... | @Ragua1 | open | 2026-11-10 | 2026-12-13 |
| [#7905](https://github.com/ROCm/aiter/pull/7905) | [Triton/Gluon] gfx950: recover three regressions from the LL... | @yanxuer-999 | open | 2026-11-13 | 2026-12-13 |
| [#8010](https://github.com/ROCm/aiter/pull/8010) | [HIP] [JIT] Fuse gfx950 FP8 MQA prefill logits and exact top... | @sumin-hong | open | 2026-11-16 | 2026-12-13 |
| [#8021](https://github.com/ROCm/aiter/pull/8021) | [Triton/Gluon] Capture MiniMax-M3 UTs and reproducible basel... | @Liang-jianhao97 | open | 2026-11-16 | 2026-12-13 |
| [#8727](https://github.com/ROCm/aiter/pull/8727) | [Triton/Gluon] [Bugfix] Fix zero outputs of RMSNorm forward ... | @menglcai-amd | open | 2026-11-26 | 2026-12-13 |
| [#8780](https://github.com/ROCm/aiter/pull/8780) | [Python] Use get_gfx_runtime() for the fp8_mqa_logits arch g... | @amd-ruitang3 | open | 2026-11-26 | 2026-12-13 |
| [#9637](https://github.com/ROCm/aiter/pull/9637) | [CK] [FlyDSL] [MoE] moev2 PR5: the v2 tuner, v2's own tuned ... | @qli88 | open | 2026-12-12 | 2026-12-13 |
| [#9616](https://github.com/ROCm/aiter/pull/9616) | [ASM] MHA v4: hd128 FP8 and INT8/FP8 objects keep P in range... | @jcaraban | open | 2026-12-11 | 2026-12-13 |
| [#9635](https://github.com/ROCm/aiter/pull/9635) | [Triton/Gluon] [Config] gfx950 gemm_afp4wfp4: eliminate VGPR... | @AviralGoelAMD | open | 2026-12-12 | 2026-12-13 |
| [#9308](https://github.com/ROCm/aiter/pull/9308) | [ROCm][Perf] Integrate iter-09-prefill-full-attn into the pl... | @mpashkovskii | draft | 2026-12-05 | 2026-12-12 |
| [#9548](https://github.com/ROCm/aiter/pull/9548) | [FlyDSL] [Perf] Add BF16 split-K workspace reduction for gfx... | @xiaohuguo2023 | open | 2026-12-10 | 2026-12-12 |
| [#9638](https://github.com/ROCm/aiter/pull/9638) | [ROCm][Perf] Integrate iter-62-verify-gemm-hip-m66-192-step-... | @mpashkovskii | draft | 2026-12-12 | 2026-12-12 |
| [#8122](https://github.com/ROCm/aiter/pull/8122) | [Triton/Gluon] Mask OOB e8m0 scales on the ragged-K path of ... | @Ragua1 | open | 2026-11-17 | 2026-12-12 |
| [#7189](https://github.com/ROCm/aiter/pull/7189) | [Triton/Gluon] [Config] [gfx1250] Kimi-K3/K3.1 tuning: a16w1... | @omuhamma | draft | 2026-10-30 | 2026-12-12 |
| [#8071](https://github.com/ROCm/aiter/pull/8071) | [Triton/Gluon] [gfx1250] Sparse MLA with a 640 B FP8 KV reco... | @omuhamma | draft | 2026-11-17 | 2026-12-12 |
| [#8858](https://github.com/ROCm/aiter/pull/8858) | [Triton/Gluon] gfx1250 KDA decode updates | @omuhamma | draft | 2026-11-27 | 2026-12-12 |
| [#6832](https://github.com/ROCm/aiter/pull/6832) | [Triton/Gluon] [Kernel] Add gfx950 prefill modes to the fuse... | @iraj465 | open | 2026-10-22 | 2026-12-12 |
| [#9623](https://github.com/ROCm/aiter/pull/9623) | [Triton/Gluon] [Config] gfx950 gemm_afp4wfp4: eliminate VGPR... | @AviralGoelAMD | open | 2026-12-11 | 2026-12-12 |
| [#9624](https://github.com/ROCm/aiter/pull/9624) | [Config] [Perf] Muse Spark Open gfx950 GEMM rows: BF16 dense... | @mawong-amd | draft | 2026-12-11 | 2026-12-12 |
| [#9634](https://github.com/ROCm/aiter/pull/9634) | [ROCm][Perf] Integrate iter-60-hd512-verify-hip-combine-kasv... | @mpashkovskii | draft | 2026-12-12 | 2026-12-12 |
| [#9354](https://github.com/ROCm/aiter/pull/9354) | [FlyDSL] [JIT] [Build] AOT warm-up of tuned MoE shapes and M... | @coderfeli | open | 2026-12-07 | 2026-12-12 |
| [#9366](https://github.com/ROCm/aiter/pull/9366) | [CK] [FlyDSL] [MoE] gfx942 FP8 block-scale MoE via FlyDSL: f... | @LuweiZhou2025 | open | 2026-12-07 | 2026-12-12 |
| [#8545](https://github.com/ROCm/aiter/pull/8545) | [Triton/Gluon] [Bugfix] Fix VarCtx paged MQA grid for batche... | @Ruye-aa | open | 2026-11-24 | 2026-12-12 |
| [#9559](https://github.com/ROCm/aiter/pull/9559) | [FlyDSL] [CI] MegaMoEV2: EP8 DeepSeek-R1 (A4W4) / V3 (A8W4) ... | @Yaowu-Xiong | open | 2026-12-10 | 2026-12-12 |
| [#9457](https://github.com/ROCm/aiter/pull/9457) | [Triton/Gluon] [Bugfix] unified_attention split-KV: a segmen... | @olka-amd | open | 2026-12-08 | 2026-12-12 |
| [#9597](https://github.com/ROCm/aiter/pull/9597) | [HIP] [JIT] [Perf] Two-rank quantized reduce-scatter with an... | @radwivedula | open | 2026-12-11 | 2026-12-12 |
| [#9440](https://github.com/ROCm/aiter/pull/9440) | [FlyDSL] [Perf] Pull AR + Gemma RMSNorm: MXFP8 output in the... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-12 |
| [#6920](https://github.com/ROCm/aiter/pull/6920) | [HIP] [Bugfix] Fix LDS races in HIP chunk_gated_delta_rule_f... | @eppaneamd | open | 2026-10-25 | 2026-12-12 |
| [#9047](https://github.com/ROCm/aiter/pull/9047) | [FlyDSL] Add FP8 shared experts to gfx1250 MegaMoE | @yadaish | open | 2026-12-02 | 2026-12-12 |
| [#9632](https://github.com/ROCm/aiter/pull/9632) | [Triton/Gluon] [Config] Add gfx1151 fused_gemm_a16w16_mul_ad... | @klin-amd | draft | 2026-12-12 | 2026-12-12 |
| [#9318](https://github.com/ROCm/aiter/pull/9318) | [HIP] fix(gdr): fix BK=256 uninitialized LDS, K<BK OOB reads... | @djsaunde | open | 2026-12-06 | 2026-12-12 |
| [#9570](https://github.com/ROCm/aiter/pull/9570) | [Triton/Gluon] unified_attention: use the 3D split-KV kernel... | @azaidy | open | 2026-12-10 | 2026-12-12 |
| [#9532](https://github.com/ROCm/aiter/pull/9532) | [Triton/Gluon] [Config] [Perf] gfx1250 Gluon a4w4 MoE: tuned... | @nsusanto | open | 2026-12-09 | 2026-12-12 |
| [#7129](https://github.com/ROCm/aiter/pull/7129) | [CK] [MoE] Run FP8 MoE on any multiple-of-8 intermediate siz... | @rasmith | open | 2026-10-29 | 2026-12-12 |
| [#8283](https://github.com/ROCm/aiter/pull/8283) | [HIP] [OPUS] Add opus gfx950 blockscale_mxfp8 nn/tt/tn layou... | @Fyzyukk | open | 2026-11-19 | 2026-12-12 |
| [#8650](https://github.com/ROCm/aiter/pull/8650) | [FlyDSL] [Perf] Add DeepSeek-V4.1-Flash TP4 A8W4 MoE rows fo... | @amd-pedghazi | open | 2026-11-25 | 2026-12-12 |
| [#7822](https://github.com/ROCm/aiter/pull/7822) | [MoE] [Bugfix] Give stage 1 only the padding columns its sta... | @eppaneamd | open | 2026-11-11 | 2026-12-12 |
| [#8660](https://github.com/ROCm/aiter/pull/8660) | [Triton/Gluon] [Bugfix] Fused add + rmsnorm/layernorm: pass ... | @merrittttt | open | 2026-11-25 | 2026-12-12 |
| [#9540](https://github.com/ROCm/aiter/pull/9540) | [FlyDSL] [Perf] HC gated residual: split-K MFMA decode path ... | @LiuYinfeng01 | open | 2026-12-10 | 2026-12-12 |
| [#9470](https://github.com/ROCm/aiter/pull/9470) | [CI] Run MI300 GPU jobs as container jobs | @amdfaa | open | 2026-12-08 | 2026-12-12 |
| [#9386](https://github.com/ROCm/aiter/pull/9386) | [FlyDSL] Attention output A2A: serve e4m3_external_scale on ... | @ksikiric | open | 2026-12-07 | 2026-12-12 |
| [#9535](https://github.com/ROCm/aiter/pull/9535) | [Triton/Gluon] Add gfx1250 Gluon LDS/TDM forward kernel for ... | @NimitPtl | open | 2026-12-10 | 2026-12-12 |
| [#8411](https://github.com/ROCm/aiter/pull/8411) | [FlyDSL] [JIT] [MoE] [Perf] gfx942: skip a padded BF16 inter... | @frida-andersson | open | 2026-11-20 | 2026-12-12 |
| [#9480](https://github.com/ROCm/aiter/pull/9480) | [CI] chore(deps): bump the github-actions group across 1 dir... | @dependabot[bot] | open | 2026-12-08 | 2026-12-12 |
| [#8160](https://github.com/ROCm/aiter/pull/8160) | [HIP] [Feature] OPUS hd128: paged KV, split-KV and attention... | @siqiy-cerebras | open | 2026-11-18 | 2026-12-12 |
| [#9608](https://github.com/ROCm/aiter/pull/9608) | [FlyDSL] [Perf] QSA sparse decode: 16-byte fp8 V loads and s... | @Arist12 | open | 2026-12-11 | 2026-12-12 |
| [#7567](https://github.com/ROCm/aiter/pull/7567) | [FlyDSL] [Bugfix] Fix MoE XCD swizzle on grids not divisible... | @eppaneamd | open | 2026-11-06 | 2026-12-12 |
| [#9598](https://github.com/ROCm/aiter/pull/9598) | [Perf] gfx950 stable decode top-k: drop the unverified 8193.... | @ZhiweiYan-96 | open | 2026-12-11 | 2026-12-12 |
| [#7436](https://github.com/ROCm/aiter/pull/7436) | [HIP] [CK] [FlyDSL] SwiGLU-step activation and exact FP8 blo... | @akii96 | open | 2026-11-04 | 2026-12-12 |
| [#9051](https://github.com/ROCm/aiter/pull/9051) | [Triton/Gluon] gfx950: small-M Gluon gemm_a16w16 kernel for ... | @rbrugaro-amd | open | 2026-12-02 | 2026-12-12 |
| [#9620](https://github.com/ROCm/aiter/pull/9620) | [FlyDSL] gfx1250 pa_decode: NVFP4 K/V payloads as strided vi... | @nsusanto | open | 2026-12-11 | 2026-12-12 |
| [#9619](https://github.com/ROCm/aiter/pull/9619) | [FlyDSL] [Fix] gfx1250 NVFP4 index kernels: ROCDL attributes... | @nsusanto | open | 2026-12-11 | 2026-12-12 |
| [#9614](https://github.com/ROCm/aiter/pull/9614) | [FlyDSL] MegaMoEV2: EP8 Kimi-K3 (A8W4 / A4W4) on the fused r... | @Yaowu-Xiong | open | 2026-12-11 | 2026-12-12 |
| [#9589](https://github.com/ROCm/aiter/pull/9589) | [FlyDSL] [Perf] gfx950: decode split-K MXFP8 GEMM (decsk) fo... | @solinzby1 | open | 2026-12-11 | 2026-12-12 |
| [#9579](https://github.com/ROCm/aiter/pull/9579) | [HIP] Avoid LDS bank conflicts in situv2_and_mul_quant_kerne... | @djsaunde | open | 2026-12-11 | 2026-12-12 |
| [#9577](https://github.com/ROCm/aiter/pull/9577) | [Config] [MoE] Kimi K3 A4W4: FP8 route output per row | @nehmathe2 | open | 2026-12-10 | 2026-12-12 |
| [#9562](https://github.com/ROCm/aiter/pull/9562) | [Config] Kimi-K3.1 gfx950: FlyDSL BF16 GEMM rows for decode ... | @whx-sjtu | open | 2026-12-10 | 2026-12-12 |
| [#9509](https://github.com/ROCm/aiter/pull/9509) | [HIP] [gfx1250] comms: CU and SDMA all-to-all for the DP lm_... | @TennyWang1223 | open | 2026-12-09 | 2026-12-12 |
| [#8634](https://github.com/ROCm/aiter/pull/8634) | [Config] [gfx1250] Kimi-K3 TP1 decode: BF16 router, latent a... | @zejunchen-zejun | open | 2026-11-25 | 2026-12-12 |
| [#9629](https://github.com/ROCm/aiter/pull/9629) | [TEST] run-ci gate workflow validation | @gyohuangxin | open | 2026-12-12 | 2026-12-12 |
| [#8414](https://github.com/ROCm/aiter/pull/8414) | [Triton/Gluon] [Config] Add a gfx1150 fav3_sage table | @klin-amd | open | 2026-11-21 | 2026-12-12 |
| [#8413](https://github.com/ROCm/aiter/pull/8413) | [Triton/Gluon] [Config] Add gfx1150 mla_decode launch values... | @klin-amd | open | 2026-11-21 | 2026-12-12 |
| [#8199](https://github.com/ROCm/aiter/pull/8199) | [Triton/Gluon] [Config] gfx1150 Conv3D: prepack and Winograd... | @klin-amd | open | 2026-11-18 | 2026-12-12 |
| [#8077](https://github.com/ROCm/aiter/pull/8077) | [Triton/Gluon] [Config] Tune the gfx1150 conv2d configs | @klin-amd | open | 2026-11-17 | 2026-12-12 |
| [#7978](https://github.com/ROCm/aiter/pull/7978) | [Triton/Gluon] [Config] Add gfx1150 gemm_a16w16_persistent c... | @klin-amd | open | 2026-11-15 | 2026-12-12 |
| [#7977](https://github.com/ROCm/aiter/pull/7977) | [Triton/Gluon] [Config] Add gfx1150 mla_decode_rope config | @klin-amd | open | 2026-11-15 | 2026-12-12 |
| [#9536](https://github.com/ROCm/aiter/pull/9536) | [CI] Gate heavy CI with TEAM_AITER run-ci label | @gyohuangxin | draft | 2026-12-10 | 2026-12-12 |
| [#8500](https://github.com/ROCm/aiter/pull/8500) | [FlyDSL] Pre-attention monokernel: fused Q/K/V projection, Q... | @ksikiric | open | 2026-11-23 | 2026-12-12 |
| [#7876](https://github.com/ROCm/aiter/pull/7876) | [HIP] [Perf] Wave-per-head MLA reduce for wave32 (gfx1250) d... | @gbyu-amd | open | 2026-11-12 | 2026-12-12 |
| [#8416](https://github.com/ROCm/aiter/pull/8416) | [Triton/Gluon] [Perf] Add an optional out argument to the MH... | @phambinhfin | open | 2026-11-21 | 2026-12-12 |
| [#7736](https://github.com/ROCm/aiter/pull/7736) | [JIT] [Bugfix] Exclude FP8 kernels from BF16 varlen attentio... | @lauri9 | open | 2026-11-10 | 2026-12-12 |
| [#7752](https://github.com/ROCm/aiter/pull/7752) | [Config] [Perf] Retune gfx942 Qwen3.8-27B a8w8 blockscale de... | @phambinhfin | open | 2026-11-10 | 2026-12-12 |
| [#8899](https://github.com/ROCm/aiter/pull/8899) | [HIP] [MC] gfx1250 Lamport AR + RMSNorm: any hidden size tha... | @xiaohuguo2023 | open | 2026-11-29 | 2026-12-12 |
| [#8683](https://github.com/ROCm/aiter/pull/8683) | [Triton/Gluon] Sol-Attn: hd256 pooled K/V packing, value til... | @nsakkine | open | 2026-11-25 | 2026-12-12 |
| [#7741](https://github.com/ROCm/aiter/pull/7741) | [JIT] [fix] Treat runtime GPU architecture as a compile-time... | @lauri9 | open | 2026-11-10 | 2026-12-12 |
| [#8756](https://github.com/ROCm/aiter/pull/8756) | [FlyDSL] Block-FP8 MoE ping-pong kernels as a fused_moe back... | @hellozhuo-amd | open | 2026-11-26 | 2026-12-12 |
| [#9485](https://github.com/ROCm/aiter/pull/9485) | [Perf] mHC: tuned fused post+pre for 304-CU gfx942 at hidden... | @phambinhfin | open | 2026-12-08 | 2026-12-12 |
| [#9541](https://github.com/ROCm/aiter/pull/9541) | [Config] [Bugfix] Retune 12 gfx950 MXFP4 fused-MoE rows away... | @Arist12 | open | 2026-12-10 | 2026-12-12 |
| [#9549](https://github.com/ROCm/aiter/pull/9549) | [FlyDSL] [Feature] Add a public `uses_fly_ar` flag to the Qu... | @amd-pedghazi | open | 2026-12-10 | 2026-12-12 |
| [#9141](https://github.com/ROCm/aiter/pull/9141) | [FlyDSL] [CI] [Bugfix] MoE stage 1: fix wrong output for hid... | @msaffari-amd | open | 2026-12-03 | 2026-12-12 |
| [#6883](https://github.com/ROCm/aiter/pull/6883) | [Test] Stop test_kvcache from counting uninitialized cache b... | @KHassanQazi | open | 2026-10-23 | 2026-12-12 |
| [#7565](https://github.com/ROCm/aiter/pull/7565) | [FlyDSL] [MOE] Rotate the SwiGLU output between the two GEMM... | @jimmy-adams | open | 2026-11-06 | 2026-12-12 |
| [#8624](https://github.com/ROCm/aiter/pull/8624) | [FlyDSL] [Bugfix] [gfx950] Fix LDS races in the A16W16 GEMM ... | @thechenli | open | 2026-11-25 | 2026-12-12 |
| [#8654](https://github.com/ROCm/aiter/pull/8654) | [Triton/Gluon] Enable moe_gemm_a16w4 on software-emulated FP... | @tangzzycc | open | 2026-11-25 | 2026-12-12 |
| [#8659](https://github.com/ROCm/aiter/pull/8659) | [Triton/Gluon] [Bugfix] MHA: treat window_size=(0, -1) as a ... | @merrittttt | open | 2026-11-25 | 2026-12-12 |
| [#8666](https://github.com/ROCm/aiter/pull/8666) | [HIP] fmha_v3_bwd: accept rng_state=None without dropout | @JohnNikolay84 | open | 2026-11-25 | 2026-12-12 |
| [#8667](https://github.com/ROCm/aiter/pull/8667) | [FlyDSL] [gfx1250] MegaMoE: split cross-rank sync out of the... | @XingerZhu | open | 2026-11-25 | 2026-12-12 |
| [#8723](https://github.com/ROCm/aiter/pull/8723) | [Config] perf(gfx1250): tune DSV4.1-Flash mono-TP4 grouped M... | @vecheruk-amd | open | 2026-11-26 | 2026-12-12 |
| [#9613](https://github.com/ROCm/aiter/pull/9613) | [HIP] hip_reduce: keep wave32 reductions out of the caller's... | @RichardChamberlain1 | open | 2026-12-11 | 2026-12-12 |
| [#9560](https://github.com/ROCm/aiter/pull/9560) | [Triton/Gluon] fix(attention): scale sparse decode scores af... | @ZhiweiYan-96 | open | 2026-12-10 | 2026-12-12 |
| [#9546](https://github.com/ROCm/aiter/pull/9546) | [HIP] [Bugfix] Fix MLA qh8 single-split decode and planner a... | @kaiyang-1 | open | 2026-12-10 | 2026-12-12 |
| [#7981](https://github.com/ROCm/aiter/pull/7981) | [Config] [GLM-5.3] gfx950 FP8 fused_moe: swiglu_limit=10 row... | @eppaneamd | open | 2026-11-15 | 2026-12-12 |
| [#9565](https://github.com/ROCm/aiter/pull/9565) | [FlyDSL] [MoE][Bug] Temp patch for issue #9070 | @qli88 | open | 2026-12-10 | 2026-12-12 |
| [#8483](https://github.com/ROCm/aiter/pull/8483) | [FlyDSL] MegaMoE gfx1250 S1F: fix the stage-1 plan's LDS ove... | @zejunchen-zejun | open | 2026-11-23 | 2026-12-12 |
| [#9569](https://github.com/ROCm/aiter/pull/9569) | [Triton/Gluon] [gfx1250] gemm_a16w32: split-K in one launch,... | @nsusanto | open | 2026-12-10 | 2026-12-12 |
| [#9581](https://github.com/ROCm/aiter/pull/9581) | [CI] Clear stale PR self-review warnings while CI is pending | @zufayu | open | 2026-12-11 | 2026-12-12 |
| [#9585](https://github.com/ROCm/aiter/pull/9585) | [Plugin] Make provider arbitration framework-controlled | @zufayu | open | 2026-12-11 | 2026-12-12 |
| [#9618](https://github.com/ROCm/aiter/pull/9618) | [Triton/Gluon] [Bugfix] Preserve running max for masked rows... | @hyjuunn | open | 2026-12-11 | 2026-12-12 |
| [#9626](https://github.com/ROCm/aiter/pull/9626) | [ROCm][Perf] Integrate iter-53-sliding-hd256-prefill-attn in... | @mpashkovskii | draft | 2026-12-11 | 2026-12-11 |
| [#9625](https://github.com/ROCm/aiter/pull/9625) | Stacked moe kernel for inkling2small | @JohnNikolay84 | draft | 2026-12-11 | 2026-12-11 |
| [#8662](https://github.com/ROCm/aiter/pull/8662) | [Triton/Gluon] [Bugfix] softmax, rms_norm, layer_norm: copy ... | @merrittttt | open | 2026-11-25 | 2026-12-11 |
| [#9622](https://github.com/ROCm/aiter/pull/9622) | [FlyDSL] [Perf] pa_decode_plan: single-warp DPP minimax, ful... | @samremes | draft | 2026-12-11 | 2026-12-11 |
| [#9181](https://github.com/ROCm/aiter/pull/9181) | [Config] [Perf] Kimi-K3.1 TP8/DCP8 decode and mixed-step BF1... | @nehmathe2 | open | 2026-12-03 | 2026-12-11 |
| [#9178](https://github.com/ROCm/aiter/pull/9178) | [OPUS] [MLA] mla_flat: supports(), min_batch() and capacity ... | @nehmathe2 | open | 2026-12-03 | 2026-12-11 |
| [#8218](https://github.com/ROCm/aiter/pull/8218) | [Triton/Gluon] Add fused MLA qkv_a projection + q/kv RMSNorm... | @rbrugaro-amd | open | 2026-11-18 | 2026-12-11 |
| [#8886](https://github.com/ROCm/aiter/pull/8886) | [OPUS] [JIT] [Feature] Add fp8-folded A8W8 GEMM for gfx1201 | @shaoycuhao | draft | 2026-11-28 | 2026-12-11 |
| [#7681](https://github.com/ROCm/aiter/pull/7681) | [Triton/Gluon] mla_sparse_prefill: triton backend on gfx950,... | @eppaneamd | open | 2026-11-09 | 2026-12-11 |
| [#9393](https://github.com/ROCm/aiter/pull/9393) | [Tuning] Add a per-element acceptance rule for tuned GEMM ca... | @amd-bartgips | draft | 2026-12-07 | 2026-12-11 |
| [#7111](https://github.com/ROCm/aiter/pull/7111) | Alizaidy/gfx1250 qwen support | @Boss2002n | draft | 2026-10-28 | 2026-12-11 |
| [#7157](https://github.com/ROCm/aiter/pull/7157) | [FlyDSL] Fuse the TP all-reduce with the Kimi-K3 AttnRes rea... | @vedenev-amd | draft | 2026-10-29 | 2026-12-11 |
| [#8307](https://github.com/ROCm/aiter/pull/8307) | [ASM] [CI] [Bugfix] Apply kv_scale to the output of the gfx9... | @alexioslyrakis-amd | open | 2026-11-19 | 2026-12-11 |
| [#9609](https://github.com/ROCm/aiter/pull/9609) | [Triton/Gluon] [Draft] Improve model benchmarking tool cover... | @brunomazzottiamd | draft | 2026-12-11 | 2026-12-11 |
| [#7819](https://github.com/ROCm/aiter/pull/7819) | [FlyDSL] route sequence-parallel reduce-scatter / all-gather... | @eppaneamd | open | 2026-11-11 | 2026-12-11 |
| [#9257](https://github.com/ROCm/aiter/pull/9257) | [Triton/Gluon] Sparse mla dsv4 prefill | @jamesETsmith | open | 2026-12-04 | 2026-12-11 |
| [#8104](https://github.com/ROCm/aiter/pull/8104) | [Config] [MoE] [gfx950] MiMo-V2.6-Pro MXFP4: FlyDSL fused-Mo... | @tkarttunen | open | 2026-11-17 | 2026-12-11 |
| [#8883](https://github.com/ROCm/aiter/pull/8883) | [Triton/Gluon] [Perf] [gfx1250] unified attention: two-KV-he... | @akao-amd | open | 2026-11-28 | 2026-12-11 |
| [#9488](https://github.com/ROCm/aiter/pull/9488) | [HIP] MLA metadata v1.2 XCD planner: cap the plan at whole w... | @whx-sjtu | open | 2026-12-09 | 2026-12-11 |
| [#9375](https://github.com/ROCm/aiter/pull/9375) | [Triton/Gluon] KDA: serve a paged state_cache and out off Fl... | @whx-sjtu | open | 2026-12-07 | 2026-12-11 |
| [#7941](https://github.com/ROCm/aiter/pull/7941) | [ASM] [gfx950] Add single-launch fused TP MXFP4/MXFP8 MoE + ... | @samremes | draft | 2026-11-13 | 2026-12-11 |
| [#9229](https://github.com/ROCm/aiter/pull/9229) | [FlyDSL] [Perf] unified attention: serve 16- and 32-token KV... | @mjkvaak-amd | open | 2026-12-04 | 2026-12-11 |
| [#9147](https://github.com/ROCm/aiter/pull/9147) | [HIP] [JIT] [Perf] Add bf16 head-dim-32 FMHA forward kernel ... | @samutamm | open | 2026-12-03 | 2026-12-11 |
| [#9557](https://github.com/ROCm/aiter/pull/9557) | [ASM] feat(mla): publish the fused DeepSeek V4.1 prefill API | @junhaha666 | open | 2026-12-10 | 2026-12-11 |
| [#9134](https://github.com/ROCm/aiter/pull/9134) | [Feature] custom all-reduce: AITER_CUSTOM_AR_RECAPTURE so CU... | @TennyWang1223 | open | 2026-12-03 | 2026-12-11 |
| [#9606](https://github.com/ROCm/aiter/pull/9606) | [Triton][Perf] Optimize Qwen4 BF16 sparse paged GQA on gfx94... | @apinge | draft | 2026-12-11 | 2026-12-11 |
| [#9339](https://github.com/ROCm/aiter/pull/9339) | [FlyDSL] [CI] [Perf] gfx1250 grouped MoE with FP8 activation... | @xiaohuguo2023 | open | 2026-12-06 | 2026-12-11 |
| [#8412](https://github.com/ROCm/aiter/pull/8412) | [Triton/Gluon] [Bugfix] [gfx1250] a8w4 MoE: scatter the EP r... | @xiaohuguo2023 | open | 2026-11-20 | 2026-12-11 |
| [#9244](https://github.com/ROCm/aiter/pull/9244) | [Bugfix] fused_moe MXFP8: raise a clear error for gate_mode=... | @msaffari-amd | draft | 2026-12-04 | 2026-12-11 |
| [#9601](https://github.com/ROCm/aiter/pull/9601) | [ASM] Add gfx950 sparse MLA splitkv ping-pong | @juuso-oskari | draft | 2026-12-11 | 2026-12-11 |
| [#9522](https://github.com/ROCm/aiter/pull/9522) | [FlyDSL] Lamport quick reduce-scatter and all-gather | @vpietila-amd | draft | 2026-12-09 | 2026-12-11 |
| [#9381](https://github.com/ROCm/aiter/pull/9381) | [Triton/Gluon] [gfx1250] gemm_a16w16: gpt-oss MoE router (N=... | @akao-amd | open | 2026-12-07 | 2026-12-11 |
| [#8301](https://github.com/ROCm/aiter/pull/8301) | [CK] [CI] [Tune] Split the FMoE tuner into aiter.tuning.moe | @a-canadasruiz | open | 2026-11-19 | 2026-12-11 |
| [#6612](https://github.com/ROCm/aiter/pull/6612) | [Config] [Qwen3.5][Tuning] Add TP8 (inter_dim=128) fused-MoE... | @chuyeh | open | 2026-10-16 | 2026-12-11 |
| [#9389](https://github.com/ROCm/aiter/pull/9389) | [Tuning] [CI] Put A16W16 GEMM tuning on the selection contra... | @amd-bartgips | draft | 2026-12-07 | 2026-12-11 |
| [#9396](https://github.com/ROCm/aiter/pull/9396) | [FlyDSL] [CI] [Tune] Put the MX GEMM tuner on the shared sel... | @amd-bartgips | draft | 2026-12-07 | 2026-12-11 |
| [#8792](https://github.com/ROCm/aiter/pull/8792) | [FlyDSL] [gfx942] Fused GDN decode and MTP verify with an fp... | @yicyang | open | 2026-11-27 | 2026-12-11 |
| [#7735](https://github.com/ROCm/aiter/pull/7735) | [Build] Prebuild opus fwd and three more mha_varlen_fwd vari... | @stefankoncarevic | open | 2026-11-10 | 2026-12-11 |
| [#7753](https://github.com/ROCm/aiter/pull/7753) | [CK] [CI] [Bugfix] perftest: time candidates on cold inputs ... | @JH-Leon-KIM-AMD | open | 2026-11-10 | 2026-12-11 |
| [#9505](https://github.com/ROCm/aiter/pull/9505) | [JIT] [Perf] Reduce eager FP8 GEMM and per-token quant dispa... | @ZLkanyo009 | open | 2026-12-09 | 2026-12-11 |
| [#8608](https://github.com/ROCm/aiter/pull/8608) | [FlyDSL] Add a W4A16 MoE for gfx115x (RDNA3.5) | @mgehre-amd | open | 2026-11-24 | 2026-12-11 |
| [#9449](https://github.com/ROCm/aiter/pull/9449) | [FlyDSL] a8w4 on gfx950: register fp8 x fp4 mxpsh tiles, gem... | @huizzhan | draft | 2026-12-08 | 2026-12-11 |
| [#8804](https://github.com/ROCm/aiter/pull/8804) | [FlyDSL] [gfx942] GDN prefill front: conv + split + q/k L2 n... | @yicyang | open | 2026-11-27 | 2026-12-11 |
| [#9591](https://github.com/ROCm/aiter/pull/9591) | [MoE] Align serving CSV keys across lookup and merge validat... | @ZhiweiYan-96 | draft | 2026-12-11 | 2026-12-11 |
| [#8729](https://github.com/ROCm/aiter/pull/8729) | [Config] [Perf] Consolidate Kimi K3 TP1 GEMM tuning on gfx12... | @ZLkanyo009 | open | 2026-11-26 | 2026-12-11 |
| [#8784](https://github.com/ROCm/aiter/pull/8784) | [HIP] [Feature] minimax_qk_norm_rope: rows of up to 4096 pac... | @hiteshK03 | open | 2026-11-26 | 2026-12-11 |
| [#8781](https://github.com/ROCm/aiter/pull/8781) | [Triton/Gluon] [Feature] RMSNorm: optional input bias and ac... | @hiteshK03 | open | 2026-11-26 | 2026-12-11 |
| [#9576](https://github.com/ROCm/aiter/pull/9576) | [MoE tuner] Replay captured routes and validate E2E winners ... | @ZhiweiYan-96 | draft | 2026-12-10 | 2026-12-11 |
| [#9228](https://github.com/ROCm/aiter/pull/9228) | [FlyDSL] [Perf] unified attention: serve strided paged K/V a... | @mjkvaak-amd | open | 2026-12-04 | 2026-12-11 |
| [#5778](https://github.com/ROCm/aiter/pull/5778) | [OPUS] [JIT] Exp/mx32 plain | @yzhou103 | draft | 2026-09-23 | 2026-12-11 |
| [#8944](https://github.com/ROCm/aiter/pull/8944) | [Config] [Perf] gfx942: MiniMax-M3.1-Flash a8w8_blockscale T... | @tnguyeng | open | 2026-11-30 | 2026-12-11 |
| [#8769](https://github.com/ROCm/aiter/pull/8769) | [HIP] [FlyDSL] [MLA] Add gfx942 FlyDSL decode kernel for low... | @amd-meskelin | open | 2026-11-26 | 2026-12-11 |
| [#9531](https://github.com/ROCm/aiter/pull/9531) | [Config] [Tuning] Qwen3.8-Flash-Next hyper-connection BF16 G... | @ZLkanyo009 | open | 2026-12-09 | 2026-12-11 |
| [#9587](https://github.com/ROCm/aiter/pull/9587) | fix(quant): include the first row in per-tensor Triton quant... | @ZhiweiYan-96 | draft | 2026-12-11 | 2026-12-11 |
| [#8952](https://github.com/ROCm/aiter/pull/8952) | [Triton/Gluon] gfx942 unified_attention: configs for head 64... | @vpremseth23 | open | 2026-11-30 | 2026-12-11 |
| [#9029](https://github.com/ROCm/aiter/pull/9029) | [HIP] [JIT] [Bugfix] Read PCI chip IDs from KFD before ROCm ... | @vpremseth23 | open | 2026-12-01 | 2026-12-11 |
| [#6356](https://github.com/ROCm/aiter/pull/6356) | [CK] [CI] [Bugfix] Fix gfx1250 grouped MoE tuning and re-tun... | @jhinpan | open | 2026-10-10 | 2026-12-11 |
| [#9588](https://github.com/ROCm/aiter/pull/9588) | [A16W16] Preserve strided inputs and padded output views in ... | @ZhiweiYan-96 | draft | 2026-12-11 | 2026-12-11 |
| [#9516](https://github.com/ROCm/aiter/pull/9516) | [CI] fea: multi-GPU tests run one world size, one dtype and ... | @TennyWang1223 | open | 2026-12-09 | 2026-12-11 |
| [#7473](https://github.com/ROCm/aiter/pull/7473) | [Build] [MHA] Stop flash_attn_varlen_func from dropping sequ... | @AndreasKaratzas | open | 2026-11-04 | 2026-12-11 |
| [#8673](https://github.com/ROCm/aiter/pull/8673) | [FlyDSL] [Feature] [Perf] Fused MoE routing (sqrt-softplus t... | @amd-pedghazi | draft | 2026-11-25 | 2026-12-11 |
| [#9594](https://github.com/ROCm/aiter/pull/9594) | [FlyDSL] [MoE] Gate-only ReLU² experts (a16w4, a8w4) with un... | @cpersson-amd | draft | 2026-12-11 | 2026-12-11 |
| [#5379](https://github.com/ROCm/aiter/pull/5379) | [Config] [MoE] Add Qwen3.8 Flash Next FP8 tuned config for P... | @sammysun0711 | open | 2026-09-09 | 2026-12-11 |
| [#8627](https://github.com/ROCm/aiter/pull/8627) | [Triton/Gluon] bench_unified_attention: -max_sk for a CUDA-g... | @amd-mghanimi | open | 2026-11-25 | 2026-12-11 |
| [#8835](https://github.com/ROCm/aiter/pull/8835) | [FlyDSL] [Kernel] Add gfx1151 FlyDSL dense MXFP4 W4A16 GEMM | @big-yellow-duck | draft | 2026-11-27 | 2026-12-11 |
| [#8906](https://github.com/ROCm/aiter/pull/8906) | [FlyDSL] [gfx1250] FP8 prefill FMHA: carry_state, persistent... | @gbyu-amd | open | 2026-11-30 | 2026-12-11 |
| [#9450](https://github.com/ROCm/aiter/pull/9450) | [Config] Tune DeepSeek-V4.1-Flash BF16 GEMMs on MI308X | @ZhiweiYan-96 | open | 2026-12-08 | 2026-12-11 |
| [#9586](https://github.com/ROCm/aiter/pull/9586) | perf(moe): use the shifted E384 top-six router on MI308X | @ZhiweiYan-96 | draft | 2026-12-11 | 2026-12-11 |
| [#9590](https://github.com/ROCm/aiter/pull/9590) | [FlyDSL] Enable the gfx942 M32 Down tile for per-token FP8 K... | @ZhiweiYan-96 | draft | 2026-12-11 | 2026-12-11 |
| [#7612](https://github.com/ROCm/aiter/pull/7612) | [Bugfix] MHA varlen forward: keep zero token strides away fr... | @AndreasKaratzas | open | 2026-11-07 | 2026-12-11 |
| [#9545](https://github.com/ROCm/aiter/pull/9545) | [FlyDSL] Add greedy grouped MoE tuner and optimize gfx1250 F... | @yadaish | open | 2026-12-10 | 2026-12-11 |
| [#9525](https://github.com/ROCm/aiter/pull/9525) | [Test] Run the FlyDSL all-reduce tests on persistent rank wo... | @vpietila-amd | open | 2026-12-09 | 2026-12-11 |
| [#8570](https://github.com/ROCm/aiter/pull/8570) | [Triton/Gluon] [FlyDSL] Add gfx942 QSA indexer with full and... | @apinge | open | 2026-11-24 | 2026-12-11 |
| [#8246](https://github.com/ROCm/aiter/pull/8246) | [HIP] [CK] [FlyDSL] [gfx1250] Fused split-K for the generic ... | @aoli26 | open | 2026-11-19 | 2026-12-11 |
| [#8166](https://github.com/ROCm/aiter/pull/8166) | [hipBLASLt] [Bugfix] Skip tuned BF16 rows whose solution ind... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-11 |
| [#7355](https://github.com/ROCm/aiter/pull/7355) | [FlyDSL] [CI] [Bugfix] MoE sorting: allocate the multiphase ... | @yelkhamra | open | 2026-11-02 | 2026-12-11 |
| [#8181](https://github.com/ROCm/aiter/pull/8181) | [MLA] Add get_mla_decode_num_heads: the head count to pad a ... | @gbyu-amd | open | 2026-11-18 | 2026-12-11 |
| [#6016](https://github.com/ROCm/aiter/pull/6016) | [CK] [CI] [Bugfix] Align FMoE tuning token buckets with runt... | @yuzhouo7 | open | 2026-09-30 | 2026-12-11 |
| [#6764](https://github.com/ROCm/aiter/pull/6764) | [FlyDSL] Add non-causal mode to multi-token PA decode | @rebklee | open | 2026-10-21 | 2026-12-11 |
| [#8907](https://github.com/ROCm/aiter/pull/8907) | [FlyDSL] [gfx1250] gather_kv_b_proj: A-resident head-loop ke... | @gbyu-amd | open | 2026-11-30 | 2026-12-11 |
| [#8622](https://github.com/ROCm/aiter/pull/8622) | [Config] [Perf] Add gfx942 a8w8_bpreshuffle CK tunings for L... | @gwokhou | open | 2026-11-25 | 2026-12-11 |
| [#6397](https://github.com/ROCm/aiter/pull/6397) | Use the FlyDSL BF16 GEMM by default for large untuned gfx125... | @jhinpan | open | 2026-10-11 | 2026-12-11 |
| [#9383](https://github.com/ROCm/aiter/pull/9383) | perf(moe): skip gfx942 block-scale stage-1 split-K above one... | @tc3oliver | open | 2026-12-07 | 2026-12-11 |
| [#9584](https://github.com/ROCm/aiter/pull/9584) | fix(quant): return unit scales for zero rows in Triton per-t... | @ZhiweiYan-96 | draft | 2026-12-11 | 2026-12-11 |
| [#9237](https://github.com/ROCm/aiter/pull/9237) | [FlyDSL] MegaMoeTP ar: fused tail on the two-shot bf16 all-r... | @ganyi1996ppo | draft | 2026-12-04 | 2026-12-11 |
| [#9507](https://github.com/ROCm/aiter/pull/9507) | [HIP] mega_mhc gfx950: remove token-count cliffs at T=513, 1... | @junhaha666 | open | 2026-12-09 | 2026-12-11 |
| [#8763](https://github.com/ROCm/aiter/pull/8763) | [CI] Kimi-K3.1: MoE prefill tuned-row tier per shape, row-st... | @whx-sjtu | open | 2026-11-26 | 2026-12-11 |
| [#9320](https://github.com/ROCm/aiter/pull/9320) | [MoE] fused_moe_run_stage2: per-slot output and replaced ope... | @MengqingCao | open | 2026-12-06 | 2026-12-11 |
| [#6358](https://github.com/ROCm/aiter/pull/6358) | [Config] [gfx1250] Select the FlyDSL kernel for 20 BF16 GEMM... | @jhinpan | open | 2026-10-10 | 2026-12-11 |
| [#8674](https://github.com/ROCm/aiter/pull/8674) | [Fix] Add gfx1250 K3 lm_head M128 tuning with strict TDM fal... | @ZLkanyo009 | open | 2026-11-25 | 2026-12-11 |
| [#8791](https://github.com/ROCm/aiter/pull/8791) | [Triton/Gluon] [gfx942] GDN chunk_o opt_vk: default tile for... | @yicyang | open | 2026-11-27 | 2026-12-11 |
| [#5336](https://github.com/ROCm/aiter/pull/5336) | [HIP] [Bugfix] Fix gfx90a module_custom builds by guarding F... | @Mazukiri | open | 2026-09-08 | 2026-12-11 |
| [#9380](https://github.com/ROCm/aiter/pull/9380) | [Triton/Gluon] [Perf] [gfx1250] Fuse decode histogram and st... | @akao-amd | open | 2026-12-07 | 2026-12-11 |
| [#9568](https://github.com/ROCm/aiter/pull/9568) | [HIP] Fix dynamic per-token FP8 and INT8 scales for all-zero... | @ZhiweiYan-96 | draft | 2026-12-10 | 2026-12-11 |
| [#4782](https://github.com/ROCm/aiter/pull/4782) | [gfx950][FlyDSL] Add direct dense A4W4 MXFP4 GEMM | @LiuYinfeng01 | draft | 2026-08-16 | 2026-12-11 |
| [#9575](https://github.com/ROCm/aiter/pull/9575) | [Triton/Gluon] [Bugfix] Avoid NaN when the first softmax blo... | @LiRunGuo | open | 2026-12-10 | 2026-12-11 |
| [#7744](https://github.com/ROCm/aiter/pull/7744) | [Config] [gfx1250] gpt-oss prefill a8w4: 128x256x256, no clu... | @akao-amd | open | 2026-11-10 | 2026-12-11 |
| [#8726](https://github.com/ROCm/aiter/pull/8726) | [FlyDSL] [MI350X] causal conv1d backward support for Kimi-K3 | @huizzhan | open | 2026-11-26 | 2026-12-11 |
| [#8757](https://github.com/ROCm/aiter/pull/8757) | KDA layer: gemm_precision="mxfp8" (Megatron-LM / TE MXFP8 re... | @huizzhan | draft | 2026-11-26 | 2026-12-11 |
| [#8754](https://github.com/ROCm/aiter/pull/8754) | [WIP] KDA projection GEMMs: full-tile epilogues (determinist... | @huizzhan | draft | 2026-11-26 | 2026-12-11 |
| [#8739](https://github.com/ROCm/aiter/pull/8739) | [FlyDSL] [gfx950] Kimi-K3 KDA layer backward ops | @huizzhan | draft | 2026-11-26 | 2026-12-11 |
| [#8744](https://github.com/ROCm/aiter/pull/8744) | [FlyDSL] [gfx950] KDA chunk forward for Kimi-K3 | @huizzhan | draft | 2026-11-26 | 2026-12-11 |
| [#8755](https://github.com/ROCm/aiter/pull/8755) | [KDA] Recurrence-level KDA API with chunkwise CP and a Megat... | @huizzhan | draft | 2026-11-26 | 2026-12-11 |
| [#8740](https://github.com/ROCm/aiter/pull/8740) | [FlyDSL] [gfx950] Kimi-K3 KDA chunk backward (96 heads) | @huizzhan | draft | 2026-11-26 | 2026-12-11 |
| [#8741](https://github.com/ROCm/aiter/pull/8741) | [FlyDSL] [gfx950] Kimi-K3 KDA gated RMSNorm backward | @huizzhan | draft | 2026-11-26 | 2026-12-11 |
| [#7746](https://github.com/ROCm/aiter/pull/7746) | [Triton/Gluon] [Perf] [gfx1250] RMSNorm forward: 4 programs ... | @akao-amd | open | 2026-11-10 | 2026-12-11 |
| [#9511](https://github.com/ROCm/aiter/pull/9511) | [CK] [Bugfix] CK-Tile blockscale bpreshuffle GEMM takes a co... | @bingxche | open | 2026-12-09 | 2026-12-11 |
| [#9475](https://github.com/ROCm/aiter/pull/9475) | [Config] [Perf] MiniMax-M3.1 TP4 lm_head BF16 (N50016 K6144)... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-11 |
| [#6340](https://github.com/ROCm/aiter/pull/6340) | [HIP] Avoid duplicate binary-op instantiation in the dispatc... | @kainanpeace666 | open | 2026-10-09 | 2026-12-11 |
| [#7071](https://github.com/ROCm/aiter/pull/7071) | [Triton/Gluon] [Config] Add gfx1150 fused_sigmoid_mul config | @klin-amd | open | 2026-10-28 | 2026-12-11 |
| [#8336](https://github.com/ROCm/aiter/pull/8336) | [HIP] Use type aliases for the vector types of mha_v4_quant'... | @echen4096 | open | 2026-11-20 | 2026-12-11 |
| [#8549](https://github.com/ROCm/aiter/pull/8549) | [Triton/Gluon] ​ Add gfx1151 GDN decode tuning configs | @tangzzycc | open | 2026-11-24 | 2026-12-11 |
| [#8619](https://github.com/ROCm/aiter/pull/8619) | [Triton/Gluon] Implementing depthwise conv on Triton conv2d | @saeid-rostami | open | 2026-11-24 | 2026-12-11 |
| [#7260](https://github.com/ROCm/aiter/pull/7260) | [Triton/Gluon] Add gfx1150 gemm_a16w4 configs | @klin-amd | open | 2026-11-01 | 2026-12-11 |
| [#8073](https://github.com/ROCm/aiter/pull/8073) | [Triton/Gluon] [Config] Tune the gfx1150 gemm_a8w8 DEFAULT.j... | @klin-amd | open | 2026-11-17 | 2026-12-11 |
| [#8183](https://github.com/ROCm/aiter/pull/8183) | [Triton/Gluon] [Config] Tune the gfx1150 gemm_afp4wfp4 DEFAU... | @klin-amd | open | 2026-11-18 | 2026-12-11 |
| [#8198](https://github.com/ROCm/aiter/pull/8198) | [Triton/Gluon] [Config] gfx1150 SonicMoE: measured forward g... | @klin-amd | open | 2026-11-18 | 2026-12-11 |
| [#8268](https://github.com/ROCm/aiter/pull/8268) | [Bugfix] top-k-first sampling: pass deterministic to the top... | @PerryZhang01 | open | 2026-11-19 | 2026-12-11 |
| [#8269](https://github.com/ROCm/aiter/pull/8269) | [Triton/Gluon] PA decode: start PS splits on 256-token parti... | @PerryZhang01 | open | 2026-11-19 | 2026-12-11 |
| [#8275](https://github.com/ROCm/aiter/pull/8275) | [Triton/Gluon] [Config] Tune the gfx1150 gemm_a8w8_blockscal... | @klin-amd | open | 2026-11-19 | 2026-12-11 |
| [#8280](https://github.com/ROCm/aiter/pull/8280) | [Triton/Gluon] [Config] Tune gfx1150 pa_decode launch and di... | @klin-amd | open | 2026-11-19 | 2026-12-11 |
| [#9460](https://github.com/ROCm/aiter/pull/9460) | [FlyDSL] [Perf] Adaptive decode Top-K without a stated bound | @JH-Leon-KIM-AMD | open | 2026-12-08 | 2026-12-11 |
| [#9537](https://github.com/ROCm/aiter/pull/9537) | [Perf] MI308X: 32/64-row tiles for untuned BF16/FP16 MoE wit... | @LiuYinfeng01 | open | 2026-12-10 | 2026-12-11 |
| [#9550](https://github.com/ROCm/aiter/pull/9550) | [FlyDSL] [Kernel] [MLA] Sparse MLA prefill on the fp8_ds_mla... | @xaguilar-amd | open | 2026-12-10 | 2026-12-11 |
| [#9571](https://github.com/ROCm/aiter/pull/9571) | [FlyDSL] [MoE] Top-1 reduce stage 2: write out directly, ski... | @azaidy | open | 2026-12-10 | 2026-12-11 |
| [#9010](https://github.com/ROCm/aiter/pull/9010) | [gfx1250][MegaMoE] bench_mega_moe: stage-1 / total overlap r... | @yanboshao | open | 2026-12-01 | 2026-12-11 |
| [#9356](https://github.com/ROCm/aiter/pull/9356) | [CK] [FlyDSL] gfx950: tuned CK GEMM and MoE rows move to Fly... | @zhiding512 | draft | 2026-12-07 | 2026-12-11 |
| [#8222](https://github.com/ROCm/aiter/pull/8222) | [Triton/Gluon] [Feature] Fused DSA indexer prepare for block... | @rbrugaro-amd | open | 2026-11-18 | 2026-12-11 |
| [#8220](https://github.com/ROCm/aiter/pull/8220) | [Triton/Gluon] sparse_mla_fwd: 64-head fp8 decode kernels fo... | @rbrugaro-amd | open | 2026-11-18 | 2026-12-11 |
| [#9048](https://github.com/ROCm/aiter/pull/9048) | [Triton/Gluon] MoE: Gluon kernels for 1- and 2-token DeepSee... | @rbrugaro-amd | open | 2026-12-02 | 2026-12-11 |
| [#9578](https://github.com/ROCm/aiter/pull/9578) | [ROCm][Perf] Integrate iter-52-hd512-prefill-pipe-m2 into th... | @mpashkovskii | draft | 2026-12-10 | 2026-12-10 |
| [#9301](https://github.com/ROCm/aiter/pull/9301) | [FlyDSL] [Bugfix] Run routed ops' bodies under FlyDSL AOT dr... | @josh-schell-amd | draft | 2026-12-05 | 2026-12-10 |
| [#8873](https://github.com/ROCm/aiter/pull/8873) | [Triton/Gluon] Optimize GFX1250 A4W4 MoE | @farlukas | open | 2026-11-27 | 2026-12-10 |
| [#9544](https://github.com/ROCm/aiter/pull/9544) | Fuse mHC gate completion and RMSNorm on 80-CU gfx942 | @ZhiweiYan-96 | open | 2026-12-10 | 2026-12-10 |
| [#9283](https://github.com/ROCm/aiter/pull/9283) | [ROCm][Perf] Integrate iter-15-verify-attn-decode-cost into ... | @mpashkovskii | draft | 2026-12-05 | 2026-12-10 |
| [#9572](https://github.com/ROCm/aiter/pull/9572) | Catch subtle FP8 GEMM defects on gfx942: no-miss and error-b... | @KHassanQazi | draft | 2026-12-10 | 2026-12-10 |
| [#9019](https://github.com/ROCm/aiter/pull/9019) | Compare fp8 GEMM tolerance rules on identical kernel outputs... | @KHassanQazi | draft | 2026-12-01 | 2026-12-10 |
| [#9246](https://github.com/ROCm/aiter/pull/9246) | [Triton/Gluon] [Bugfix] gather_kv_b_proj: Use one stage on g... | @Bye-legumes | open | 2026-12-04 | 2026-12-10 |
| [#9186](https://github.com/ROCm/aiter/pull/9186) | [Triton/Gluon] [Bugfix] normalization: Cap the rmsnorm block... | @Bye-legumes | open | 2026-12-03 | 2026-12-10 |
| [#6237](https://github.com/ROCm/aiter/pull/6237) | [CK] Catch MoE accuracy failures that CI currently logs and ... | @KHassanQazi | open | 2026-10-07 | 2026-12-10 |
| [#8008](https://github.com/ROCm/aiter/pull/8008) | [Config] [Tuning] Kimi-K3.1 DSA merged hidden GEMM bf16 conf... | @nsusanto | open | 2026-11-16 | 2026-12-10 |
| [#8682](https://github.com/ROCm/aiter/pull/8682) | [ASM] Fix Q/KV LDS race in gfx950 FP8 QH32 qseqlen4 persiste... | @stefankoncarevic | open | 2026-11-25 | 2026-12-10 |
| [#8180](https://github.com/ROCm/aiter/pull/8180) | [Triton/Gluon] gfx1250 bf16 MHA forward: subtiled, warp-pipe... | @nsusanto | open | 2026-11-18 | 2026-12-10 |
| [#9566](https://github.com/ROCm/aiter/pull/9566) | [HIP] [Bugfix] MoE MX quant + sort: fix the abort for hidden... | @msaffari-amd | draft | 2026-12-10 | 2026-12-10 |
| [#8037](https://github.com/ROCm/aiter/pull/8037) | [FlyDSL] Add finite_only and compact modes to one-workgroup ... | @SamiAario-AMD | open | 2026-11-16 | 2026-12-10 |
| [#8001](https://github.com/ROCm/aiter/pull/8001) | [Triton/Gluon] [Feature] fused_qk_rope_reshape_and_cache: op... | @chelnnexy | open | 2026-11-16 | 2026-12-10 |
| [#9563](https://github.com/ROCm/aiter/pull/9563) | Defer gfx1250 MegaMoE stage imports to avoid optional Mori d... | @qli88 | draft | 2026-12-10 | 2026-12-10 |
| [#9245](https://github.com/ROCm/aiter/pull/9245) | [Triton/Gluon] Improve model benchmarking tool coverage | @brunomazzottiamd | open | 2026-12-04 | 2026-12-10 |
| [#9561](https://github.com/ROCm/aiter/pull/9561) | [ROCm][Perf] Integrate iter-49-hd512-prefill-softmax-bound i... | @mpashkovskii | draft | 2026-12-10 | 2026-12-10 |
| [#9183](https://github.com/ROCm/aiter/pull/9183) | [FlyDSL] W4A16 RDNA MoE: enable gfx1152 and gfx1153 | @mgehre-amd | draft | 2026-12-03 | 2026-12-10 |
| [#9513](https://github.com/ROCm/aiter/pull/9513) | [FlyDSL] [Perf] HC skinny decode: accumulate the down GEMV w... | @mjkvaak-amd | open | 2026-12-09 | 2026-12-10 |
| [#9448](https://github.com/ROCm/aiter/pull/9448) | [gfx942] Emit per-token FP8 from the Mega-MHC ASM seam | @ZhiweiYan-96 | open | 2026-12-08 | 2026-12-10 |
| [#9225](https://github.com/ROCm/aiter/pull/9225) | [Perf] gfx1250 TP4 AR + RMSNorm: Lamport two-shot AR + RMSNo... | @xiaohuguo2023 | open | 2026-12-04 | 2026-12-10 |
| [#9473](https://github.com/ROCm/aiter/pull/9473) | [FlyDSL] FusedGatherAttention 3/3: Attention2D with the K/V ... | @nsakkine | draft | 2026-12-08 | 2026-12-10 |
| [#9464](https://github.com/ROCm/aiter/pull/9464) | [ASM] FusedGatherAttention 2/3: MHA v4 hd128 ARRIVAL_WAIT bu... | @nsakkine | draft | 2026-12-08 | 2026-12-10 |
| [#7888](https://github.com/ROCm/aiter/pull/7888) | fused_moe: make fused_moe_2stages respect metadata.run_1stag... | @sahirema | open | 2026-11-12 | 2026-12-10 |
| [#8811](https://github.com/ROCm/aiter/pull/8811) | [Triton/Gluon] MHA v4: quantize strided BSHD views in the Tr... | @nsakkine | open | 2026-11-27 | 2026-12-10 |
| [#9554](https://github.com/ROCm/aiter/pull/9554) | [FlyDSL] [Config] Retune the Kimi-K3 BF16 GEMM table on MI35... | @xiaohuguo2023 | draft | 2026-12-10 | 2026-12-10 |
| [#8815](https://github.com/ROCm/aiter/pull/8815) | [HIP] MHA v4: read strided BSHD rows in the HIP quantizers a... | @nsakkine | open | 2026-11-27 | 2026-12-10 |
| [#6083](https://github.com/ROCm/aiter/pull/6083) | [FlyDSL] FlyDSL QSA indexer scorer + sparse GQA gfx942 perfo... | @SamiAario-AMD | open | 2026-10-02 | 2026-12-10 |
| [#5996](https://github.com/ROCm/aiter/pull/5996) | [FlyDSL] FlyDSL QSA indexer scorer + sparse GQA | @SamiAario-AMD | open | 2026-09-30 | 2026-12-10 |
| [#9138](https://github.com/ROCm/aiter/pull/9138) | [FlyDSL] [CI] [Feature] MegaMoEV2: EP8 and EP4 Muse Spark on... | @amd-mghanimi | open | 2026-12-03 | 2026-12-10 |
| [#8688](https://github.com/ROCm/aiter/pull/8688) | [JIT] [Bugfix] Exclude native builds from mp_tuner execution... | @yzhou103 | open | 2026-11-25 | 2026-12-10 |
| [#8454](https://github.com/ROCm/aiter/pull/8454) | [Triton/Gluon] [Amnaro][AMD][MI300X][DS V4.1 Flash] moe_gemm... | @Qam2ng | open | 2026-11-22 | 2026-12-10 |
| [#9127](https://github.com/ROCm/aiter/pull/9127) | [Triton/Gluon] Optimize gfx1250 MXFP8 MHA | @leonling-ll | open | 2026-12-03 | 2026-12-10 |
| [#9275](https://github.com/ROCm/aiter/pull/9275) | [gfx908] Add tuned gfx908 INT8 rows to a8w8_tuned_gemm.csv | @curvedinf | open | 2026-12-04 | 2026-12-10 |
| [#9262](https://github.com/ROCm/aiter/pull/9262) | [OPUS] [Bugfix] Guard packed FP8 conversion builtins in opus... | @curvedinf | open | 2026-12-04 | 2026-12-10 |
| [#8338](https://github.com/ROCm/aiter/pull/8338) | [HIP] Let several ctypes modules be linked into one library ... | @echen4096 | open | 2026-11-20 | 2026-12-10 |
| [#9351](https://github.com/ROCm/aiter/pull/9351) | [HIP] [Bugfix] Reject page sizes above 1 in the gfx950 asm M... | @jgong5 | open | 2026-12-07 | 2026-12-10 |
| [#9329](https://github.com/ROCm/aiter/pull/9329) | [ASM] [Bugfix] Order the LDS reloads and Q reads before KV l... | @jgong5 | open | 2026-12-06 | 2026-12-10 |
| [#8265](https://github.com/ROCm/aiter/pull/8265) | [HIP] [Bugfix] Fall back to the mp sort when the moe_sorting... | @yuychang | draft | 2026-11-19 | 2026-12-10 |
| [#8424](https://github.com/ROCm/aiter/pull/8424) | [Triton] [Bugfix] unified_attention: store zero for a kv_len... | @yuychang | draft | 2026-11-21 | 2026-12-10 |
| [#9390](https://github.com/ROCm/aiter/pull/9390) | [FlyDSL] [Perf] Kimi MXMOE stage 1: 1-rcp SiTUv2 and opt-in ... | @yuychang | draft | 2026-12-07 | 2026-12-10 |
| [#9510](https://github.com/ROCm/aiter/pull/9510) | [HIP] [JIT] gfx1201 paged causal prefill attention op (paged... | @stevenshenyj | draft | 2026-12-09 | 2026-12-10 |
| [#9538](https://github.com/ROCm/aiter/pull/9538) | [ASM] [Bugfix] gfx942 mla_a8w8 qh16 qseqlen4 ps: wait for th... | @jgong5 | open | 2026-12-10 | 2026-12-10 |
| [#6100](https://github.com/ROCm/aiter/pull/6100) | [ASM] [HIP] [JIT] Fuse the router GEMM and top-k softmax int... | @maeehart | open | 2026-10-02 | 2026-12-10 |
| [#5747](https://github.com/ROCm/aiter/pull/5747) | [CK] Fix/moe ck2stages dim alignment | @yzhou103 | open | 2026-09-22 | 2026-12-10 |
| [#6022](https://github.com/ROCm/aiter/pull/6022) | [CK] [bug fix] Fix wrong cktile 2stages `moe_gemm1_heuristic... | @fxmarty-amd | open | 2026-09-30 | 2026-12-10 |
| [#9395](https://github.com/ROCm/aiter/pull/9395) | [CI] [Build] Pin FlyDSL to v0.6.0.dev1114 | @coderfeli | open | 2026-12-07 | 2026-12-10 |
| [#4708](https://github.com/ROCm/aiter/pull/4708) | [JIT] feat: Support LoongArch64, LoongArch64 not support Cod... | @Xinmudotmoe | open | 2026-08-12 | 2026-12-10 |
| [#5893](https://github.com/ROCm/aiter/pull/5893) | [HIP] fix(mla): stop gfx950 MLA decode from reading wrong KV... | @vanshbhatia-amd | open | 2026-09-27 | 2026-12-10 |
| [#8261](https://github.com/ROCm/aiter/pull/8261) | [FlyDSL] [gfx1250] Fuse the MLA KV split-cat into the A16W16... | @XiaobingSuper | open | 2026-11-19 | 2026-12-10 |
| [#9193](https://github.com/ROCm/aiter/pull/9193) | [FlyDSL] Support native Int64 addressing in MXFP8 8-wave GEM... | @XiaobingSuper | open | 2026-12-04 | 2026-12-10 |
| [#8273](https://github.com/ROCm/aiter/pull/8273) | [HIP] [FlyDSL] [gfx1250] Optimize native MXFP8 GEMM across M... | @XiaobingSuper | open | 2026-11-19 | 2026-12-10 |
| [#8431](https://github.com/ROCm/aiter/pull/8431) | [HIP] [FlyDSL] [JIT] [Perf] gfx1250 MoE router GEMM + top-k ... | @XiaobingSuper | open | 2026-11-21 | 2026-12-10 |
| [#8107](https://github.com/ROCm/aiter/pull/8107) | [Triton/Gluon] [Bugfix] Derive split-K params for explicit g... | @Woody-Hu | open | 2026-11-17 | 2026-12-10 |
| [#8953](https://github.com/ROCm/aiter/pull/8953) | [Config] [Perf] [AMD] Add Gemma 4 26B padded BF16 CK MoE tun... | @vpremseth23 | open | 2026-11-30 | 2026-12-10 |
| [#7283](https://github.com/ROCm/aiter/pull/7283) | [HIP] [Bugfix] Reject non-contiguous mixes and out in mhc_po... | @ASHMEET555 | open | 2026-11-01 | 2026-12-10 |
| [#9333](https://github.com/ROCm/aiter/pull/9333) | [HIP] perf(mha_native): replace padded V LDS layout with Gra... | @djsaunde | open | 2026-12-06 | 2026-12-10 |
| [#9100](https://github.com/ROCm/aiter/pull/9100) | [CK] [CI] Reject a8w4 MoE block_m=64: wrong results on gfx95... | @andyluo7 | open | 2026-12-02 | 2026-12-10 |
| [#6798](https://github.com/ROCm/aiter/pull/6798) | [HIP] [Bugfix] paged_attention_ll4mi: fix query-head offset ... | @Arist12 | open | 2026-10-21 | 2026-12-10 |
| [#8609](https://github.com/ROCm/aiter/pull/8609) | [CK] [Perf] Deterministic slice-K a8w8 blockscale kernels fo... | @AndreasKaratzas | open | 2026-11-24 | 2026-12-10 |
| [#9268](https://github.com/ROCm/aiter/pull/9268) | [CK] [Hardware] Skip FP8 instances when building ck_gemm_a8w... | @curvedinf | open | 2026-12-04 | 2026-12-10 |
| [#7986](https://github.com/ROCm/aiter/pull/7986) | [Triton/Gluon] [Config] Add gfx1150 grouped GEMM (gmm / ptgm... | @klin-amd | open | 2026-11-15 | 2026-12-10 |
| [#7976](https://github.com/ROCm/aiter/pull/7976) | [Triton/Gluon] [Config] Add gfx1150 extend_attention config | @klin-amd | open | 2026-11-15 | 2026-12-10 |
| [#9187](https://github.com/ROCm/aiter/pull/9187) | [FlyDSL] One-stage fused MoE for many small experts: bf16, M... | @nholmber | open | 2026-12-03 | 2026-12-10 |
| [#9477](https://github.com/ROCm/aiter/pull/9477) | [ASM] [Bugfix] gfx950 MLA a8w8 qh16 qseqlen1 msk0: barriers ... | @jgong5 | open | 2026-12-08 | 2026-12-10 |
| [#9489](https://github.com/ROCm/aiter/pull/9489) | [FlyDSL] dcp_lse_combine: optional sigmoid output gate in th... | @whx-sjtu | open | 2026-12-09 | 2026-12-10 |
| [#9498](https://github.com/ROCm/aiter/pull/9498) | [Tuner] Fix production compare config scope and FP8 scales | @yzhou103 | open | 2026-12-09 | 2026-12-10 |
| [#9506](https://github.com/ROCm/aiter/pull/9506) | [Config] [Bugfix] dsv4 bpreshuffle: M=192 N=7168 K=768 on gf... | @bingxche | open | 2026-12-09 | 2026-12-10 |
| [#9519](https://github.com/ROCm/aiter/pull/9519) | [FlyDSL] Mla gfx950 flydsl qh64 decode | @IzacharyI | open | 2026-12-09 | 2026-12-10 |
| [#9521](https://github.com/ROCm/aiter/pull/9521) | [FlyDSL] [Perf] gfx942 MoE batch-1: 64-channel Gate/Up tile ... | @LiuYinfeng01 | open | 2026-12-09 | 2026-12-10 |
| [#5159](https://github.com/ROCm/aiter/pull/5159) | [Config] gptoss bf16 tuned gemm: drop the losing large-M QKV... | @alexnails | open | 2026-09-01 | 2026-12-10 |
| [#9126](https://github.com/ROCm/aiter/pull/9126) | [Config] [Perf] Tune Muse Spark Open BF16 GEMMs on gfx1250 | @amd-ruitang3 | open | 2026-12-03 | 2026-12-10 |
| [#7220](https://github.com/ROCm/aiter/pull/7220) | [CI] fix the _fold_seqlen_indptr perf error | @minmengdie | open | 2026-10-30 | 2026-12-10 |
| [#6558](https://github.com/ROCm/aiter/pull/6558) | [FlyDSL] [CI] [MoonEP] Run the planner and weight pool on gf... | @JiaoliangYu | open | 2026-10-15 | 2026-12-10 |
| [#6605](https://github.com/ROCm/aiter/pull/6605) | [FlyDSL] [Perf] [gfx950] Swap A/B in the mxfp8 8-wave epilog... | @yangyuhuiling | open | 2026-10-16 | 2026-12-10 |
| [#7148](https://github.com/ROCm/aiter/pull/7148) | [JIT] fix(jit): treat a zombie lock holder as dead in FileBa... | @Woody-Hu | open | 2026-10-29 | 2026-12-10 |
| [#7153](https://github.com/ROCm/aiter/pull/7153) | [FlyDSL] a16w4 gfx942: opt-in fp8 MFMA mode, and fallback ti... | @MHYangAMD | open | 2026-10-29 | 2026-12-10 |
| [#7867](https://github.com/ROCm/aiter/pull/7867) | [FlyDSL] MegaMoEV2 EP4 V4.1-Flash: fix the large-input scale... | @zhiding512 | open | 2026-11-12 | 2026-12-10 |
| [#8108](https://github.com/ROCm/aiter/pull/8108) | [Triton/Gluon] [Config] [Perf] Replace seeded gfx1151 gemm_a... | @Woody-Hu | open | 2026-11-17 | 2026-12-10 |
| [#8259](https://github.com/ROCm/aiter/pull/8259) | [Config] Kimi-K3 gfx1250 grouped MoE: EP8 rows for the non-f... | @qichu-yun | open | 2026-11-19 | 2026-12-10 |
| [#8386](https://github.com/ROCm/aiter/pull/8386) | [FlyDSL] [Test] pa_decode: cover four bugs the suite let thr... | @fsx950223 | open | 2026-11-20 | 2026-12-10 |
| [#8572](https://github.com/ROCm/aiter/pull/8572) | [Triton/Gluon] Add gfx1151 3D-tiled wave32 na3d_flash forwar... | @tangzzycc | open | 2026-11-24 | 2026-12-10 |
| [#8362](https://github.com/ROCm/aiter/pull/8362) | [Triton/Gluon] Opt gptoss120b long context attention | @Emmanuel0612 | open | 2026-11-20 | 2026-12-10 |
| [#4136](https://github.com/ROCm/aiter/pull/4136) | [FlyDSL] [JIT] jagged_dense_bmm_broadcast_add (MI300X, MI355... | @anhminhnguyenhoang | open | 2026-07-08 | 2026-12-10 |
| [#7596](https://github.com/ROCm/aiter/pull/7596) | [HIP] [FlyDSL] [Perf] gfx950 A16W16: non-power-of-two tile s... | @xiaohuguo2023 | open | 2026-11-06 | 2026-12-10 |
| [#7431](https://github.com/ROCm/aiter/pull/7431) | [FlyDSL] [JIT] [gfx1250] Optimize grouped MXFP4 native prefi... | @yanguahe | draft | 2026-11-04 | 2026-12-09 |
| [#9453](https://github.com/ROCm/aiter/pull/9453) | [FlyDSL] [MI300X] MegaMoEGfx942: Muse Spark layer, per-chann... | @mjkvaak-amd | draft | 2026-12-08 | 2026-12-09 |
| [#8515](https://github.com/ROCm/aiter/pull/8515) | [Triton/Gluon] Add config-driven Triton A16W16 MoE backend a... | @keneoneth | open | 2026-11-23 | 2026-12-09 |
| [#9458](https://github.com/ROCm/aiter/pull/9458) | [FlyDSL] [CI] [Perf] MegaMoE EP2 small-input: balance the GE... | @radwivedula | open | 2026-12-08 | 2026-12-09 |
| [#8040](https://github.com/ROCm/aiter/pull/8040) | [CI] Cache fused_moe plans and bypass eager op dispatch | @ZLkanyo009 | open | 2026-11-16 | 2026-12-09 |
| [#8509](https://github.com/ROCm/aiter/pull/8509) | [FlyDSL] Lamport quick-allreduce | @vpietila-amd | open | 2026-11-23 | 2026-12-09 |
| [#9432](https://github.com/ROCm/aiter/pull/9432) | [FlyDSL] [Perf] QKV front chain: read the preshuffled MXFP8 ... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-09 |
| [#8114](https://github.com/ROCm/aiter/pull/8114) | [Triton/Gluon] [gfx950] unified_attention: keep head-192 spe... | @tkarttunen | open | 2026-11-17 | 2026-12-09 |
| [#8388](https://github.com/ROCm/aiter/pull/8388) | [FlyDSL] FP8 Block-Scale GEMM Optimization (MiMo) | @damien-lejeune | draft | 2026-11-20 | 2026-12-09 |
| [#8530](https://github.com/ROCm/aiter/pull/8530) | [FlyDSL] [CI] [MI300X] MegaMoEGfx942: EP4 / EP8 a8w4 MegaMoE... | @tingqli | open | 2026-11-24 | 2026-12-09 |
| [#9479](https://github.com/ROCm/aiter/pull/9479) | [FlyDSL] MegaMoeTP small chain: slot + shared reduce inside ... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-09 |
| [#9428](https://github.com/ROCm/aiter/pull/9428) | [FlyDSL] [Perf] MiniMax-M3 split4 scorer: half-run work spli... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-09 |
| [#8656](https://github.com/ROCm/aiter/pull/8656) | [HIP] [quant] per_group_quant_hip: allocate the padded MX-sh... | @ganyi1996ppo | open | 2026-11-25 | 2026-12-09 |
| [#9476](https://github.com/ROCm/aiter/pull/9476) | [FlyDSL] MiniMax-M3 NVFP4 decode index score: scan scorer at... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-09 |
| [#9444](https://github.com/ROCm/aiter/pull/9444) | [FlyDSL] [Perf] QKV split chain: 129-512 decode rows on the ... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-09 |
| [#5592](https://github.com/ROCm/aiter/pull/5592) | [ASM] [HIP] [CI] [gfx942] Optimize long-context FMHA with sp... | @amd-yashagar | open | 2026-09-16 | 2026-12-09 |
| [#9517](https://github.com/ROCm/aiter/pull/9517) | [HIP] [MLA] Metadata v1.2: plan whole-row batches in one par... | @whx-sjtu | draft | 2026-12-09 | 2026-12-09 |
| [#8322](https://github.com/ROCm/aiter/pull/8322) | [Config] [Tuning] Qwen3-VL MXFP4: scatter stage-2 at block_m... | @sahirema | open | 2026-11-19 | 2026-12-09 |
| [#9515](https://github.com/ROCm/aiter/pull/9515) | [Triton] fused_qk_cat_and_cache_mla: q_nope_prestored for No... | @whx-sjtu | draft | 2026-12-09 | 2026-12-09 |
| [#7817](https://github.com/ROCm/aiter/pull/7817) | [Triton/Gluon] unified_attention: run causal=False on the gf... | @WhatGhost | open | 2026-11-11 | 2026-12-09 |
| [#9397](https://github.com/ROCm/aiter/pull/9397) | MHA v4 Sol-Attn: route and pool pre-quantized MX operands fr... | @ksikiric | draft | 2026-12-07 | 2026-12-09 |
| [#9239](https://github.com/ROCm/aiter/pull/9239) | [Triton/Gluon] [MLA] Add masked keys to the gfx950 FP8 spars... | @juuso-oskari | open | 2026-12-04 | 2026-12-09 |
| [#7657](https://github.com/ROCm/aiter/pull/7657) | [CK] [Tuner] fmoe FlyDSL: random routing for v2 tuning data,... | @cpersson-amd | open | 2026-11-09 | 2026-12-09 |
| [#7184](https://github.com/ROCm/aiter/pull/7184) | [HIP] [JIT] Add gfx950 paged FP8 MQA logits | @sumin-hong | open | 2026-10-30 | 2026-12-09 |
| [#8514](https://github.com/ROCm/aiter/pull/8514) | [HIP] [CI] [IQ2R] IQ2R-v2 for GLM-5.3: 512/1,024-entry codeb... | @ssharma4-amd | open | 2026-11-23 | 2026-12-09 |
| [#9342](https://github.com/ROCm/aiter/pull/9342) | [Docs] aiter-config-shape skill: check candidate OPUS kernel... | @demonsan | draft | 2026-12-07 | 2026-12-09 |
| [#9497](https://github.com/ROCm/aiter/pull/9497) | feat(review-pr): REVIEW.md, manual reviews, and standalone k... | @zufayu | draft | 2026-12-09 | 2026-12-09 |
| [#9405](https://github.com/ROCm/aiter/pull/9405) | [Test] test_moe_combine_reduce_scatter: default time limit a... | @peizhang56 | open | 2026-12-07 | 2026-12-09 |
| [#8111](https://github.com/ROCm/aiter/pull/8111) | [Triton/Gluon] [gfx1250] Gluon a4w4 DP MoE: fused EP sort, o... | @Boss2002n | open | 2026-11-17 | 2026-12-09 |
| [#8942](https://github.com/ROCm/aiter/pull/8942) | [FlyDSL] MXFP6 grouped MoE (A6W6 / A8W6) for gfx950 | @msaffari-amd | open | 2026-11-30 | 2026-12-09 |
| [#9442](https://github.com/ROCm/aiter/pull/9442) | [Triton/Gluon] [JIT] [Bugfix] Triton-only import: FP8 dtype ... | @klin-amd | open | 2026-12-08 | 2026-12-09 |
| [#9478](https://github.com/ROCm/aiter/pull/9478) | [ASM] [Bugfix] gfx950 MLA a16w16 qh16: wait for the KV page-... | @jgong5 | open | 2026-12-08 | 2026-12-09 |
| [#9481](https://github.com/ROCm/aiter/pull/9481) | [Triton/Gluon] Add non-causal support to unified attention | @hyjuunn | open | 2026-12-08 | 2026-12-09 |
| [#9482](https://github.com/ROCm/aiter/pull/9482) | [Config] [gfx950] Llama-3.3-70B / Llama-3.1-405B BF16 small-... | @afriedri-amd | open | 2026-12-08 | 2026-12-09 |
| [#9486](https://github.com/ROCm/aiter/pull/9486) | [Triton/Gluon] [Bugfix] Pack strided GDN/KDA l2norm inputs a... | @yhna940 | open | 2026-12-08 | 2026-12-09 |
| [#9392](https://github.com/ROCm/aiter/pull/9392) | [Triton/Gluon] [gfx1250] unified attention: Address missing ... | @cagrikymk | open | 2026-12-07 | 2026-12-09 |
| [#8459](https://github.com/ROCm/aiter/pull/8459) | [FlyDSL] [Perf] gfx1250 NVFP4 sparse prefill attention with ... | @XiaobingSuper | draft | 2026-11-23 | 2026-12-09 |
| [#9454](https://github.com/ROCm/aiter/pull/9454) | [HIP] [JIT] fea: gfx1250 two-shot AR + RMSNorm for large inp... | @TennyWang1223 | open | 2026-12-08 | 2026-12-09 |
| [#6268](https://github.com/ROCm/aiter/pull/6268) | [FlyDSL] [CI] [MoonEP] Balance MegaMoE v2 prefill with MoonE... | @JiaoliangYu | open | 2026-10-08 | 2026-12-09 |
| [#7063](https://github.com/ROCm/aiter/pull/7063) | [FlyDSL] [Feature] Precompile MoE deployments (EP and TP), d... | @zhiding512 | open | 2026-10-28 | 2026-12-09 |
| [#7196](https://github.com/ROCm/aiter/pull/7196) | [FlyDSL] MegaMoEV2: opt-in Stage2 + combine over SDMA with a... | @yangyuhuiling | open | 2026-10-30 | 2026-12-09 |
| [#7264](https://github.com/ROCm/aiter/pull/7264) | [FlyDSL] [JIT] optimize mega moe tp for small token | @binding7012 | open | 2026-11-01 | 2026-12-09 |
| [#7556](https://github.com/ROCm/aiter/pull/7556) | [FlyDSL] [QSA] Sparse prefill attention on gfx950: union and... | @eppaneamd | open | 2026-11-06 | 2026-12-09 |
| [#7762](https://github.com/ROCm/aiter/pull/7762) | [Kimi-K3] Tune a8w8 bpreshuffle 6144x7168 prefill buckets on... | @jakki-amd | open | 2026-11-10 | 2026-12-09 |
| [#8358](https://github.com/ROCm/aiter/pull/8358) | [FlyDSL] MegaMoE small-M: DeepSeek-V4.1-Flash, any experts p... | @zovonoir | open | 2026-11-20 | 2026-12-09 |
| [#8360](https://github.com/ROCm/aiter/pull/8360) | [FlyDSL] [Perf] MegaMoE small-M: pipelined GEMM2, lower per-... | @zovonoir | open | 2026-11-20 | 2026-12-09 |
| [#8396](https://github.com/ROCm/aiter/pull/8396) | [FlyDSL] perf(mega_moe): gfx1250 megakernel with s1f | @XingerZhu | open | 2026-11-20 | 2026-12-09 |
| [#8422](https://github.com/ROCm/aiter/pull/8422) | [FlyDSL] fp8_mqa_logits: caller-owned output | @reger-men | open | 2026-11-21 | 2026-12-09 |
| [#7188](https://github.com/ROCm/aiter/pull/7188) | Tune gfx1250 A4W4 MoE prefill TDM GEMM, retune E96 and add E... | @yanguahe | draft | 2026-10-30 | 2026-12-09 |
| [#7589](https://github.com/ROCm/aiter/pull/7589) | [CK] [CI] [JIT] [Bugfix] Give every GPU_ARCHS arch its own c... | @aarushjain29 | open | 2026-11-06 | 2026-12-09 |
| [#8950](https://github.com/ROCm/aiter/pull/8950) | [HIP] [OPUS] [Kernels] Fix clang<20 BF16 value conversions a... | @vpremseth23 | open | 2026-11-30 | 2026-12-08 |
| [#9429](https://github.com/ROCm/aiter/pull/9429) | [FlyDSL] MXFP4 MoE GEMM1: shared-exponential SiTUv2 epilogue... | @whx-sjtu | draft | 2026-12-08 | 2026-12-08 |
| [#6580](https://github.com/ROCm/aiter/pull/6580) | [MHA] Tune MHA forward across every backend on the shared tu... | @amd-bartgips | draft | 2026-10-15 | 2026-12-08 |
| [#9463](https://github.com/ROCm/aiter/pull/9463) | [Triton/Gluon] FusedGatherAttention 1/3: copy_heads, K smoot... | @nsakkine | draft | 2026-12-08 | 2026-12-08 |
| [#8089](https://github.com/ROCm/aiter/pull/8089) | [Triton/Gluon] unified_attention decode one query block per ... | @amd-mghanimi | open | 2026-11-17 | 2026-12-08 |
| [#9111](https://github.com/ROCm/aiter/pull/9111) | [Triton/Gluon] [Bugfix] ep_sort_routing: keep padding and ou... | @ajassani | open | 2026-12-03 | 2026-12-08 |
| [#9385](https://github.com/ROCm/aiter/pull/9385) | [FlyDSL] MXFP6 MoE tuner, tuned config and AOT prebuild for ... | @msaffari-amd | draft | 2026-12-07 | 2026-12-08 |
| [#8124](https://github.com/ROCm/aiter/pull/8124) | [Triton/Gluon] [gfx1250] Gluon a8w4 MoE: warp layouts, TDM s... | @Boss2002n | open | 2026-11-17 | 2026-12-08 |
| [#5454](https://github.com/ROCm/aiter/pull/5454) | [Perf][gfx1250] Add combined benchmark driver | @JiaoliangYu | draft | 2026-09-11 | 2026-12-08 |
| [#9343](https://github.com/ROCm/aiter/pull/9343) | [ASM] [Bugfix] Wait for the A-scale LDS reads before the bar... | @jgong5 | open | 2026-12-07 | 2026-12-08 |
| [#8471](https://github.com/ROCm/aiter/pull/8471) | [Triton/Gluon] [Bugfix] gfx1250 moe_gemm_a8w4: size GFX1250_... | @YingZhang-ML | open | 2026-11-23 | 2026-12-08 |
| [#9466](https://github.com/ROCm/aiter/pull/9466) | [gfx1250] Tune Muse Spark's EP experts: grouped a4w4 rows an... | @amd-ruitang3 | draft | 2026-12-08 | 2026-12-08 |
| [#9465](https://github.com/ROCm/aiter/pull/9465) | [FlyDSL] Muse post-expert combine: read the slots from group... | @amd-ruitang3 | draft | 2026-12-08 | 2026-12-08 |
| [#9199](https://github.com/ROCm/aiter/pull/9199) | [FlyDSL] gfx1250 grouped a8w4 MoE: return unweighted TP expe... | @amd-ruitang3 | draft | 2026-12-04 | 2026-12-08 |
| [#8829](https://github.com/ROCm/aiter/pull/8829) | [FlyDSL] [MoE] Read the stage2 FP8 row table also for AITER_... | @omirosh | open | 2026-11-27 | 2026-12-08 |
| [#7526](https://github.com/ROCm/aiter/pull/7526) | [OPUS] [Build] Extract C++ code in generators to jinja templ... | @jbelloncastro | open | 2026-11-05 | 2026-12-08 |
| [#7409](https://github.com/ROCm/aiter/pull/7409) | [FlyDSL] gfx942 a16wi4: faster int4 MoE dequant via v_perm_b... | @xaguilar-amd | open | 2026-11-03 | 2026-12-08 |
| [#6837](https://github.com/ROCm/aiter/pull/6837) | [FlyDSL] Select a16w4 stage2 reduce for fp4 | @zjin-lcf | open | 2026-10-22 | 2026-12-08 |
| [#6697](https://github.com/ROCm/aiter/pull/6697) | [FlyDSL] [Perf] Fold the MXFP4 MoE sort into GEMM1 for GLM-5... | @chushic | open | 2026-10-20 | 2026-12-08 |
| [#7222](https://github.com/ROCm/aiter/pull/7222) | [FlyDSL] [Fix] Guard dropped expert IDs in fused MoE route a... | @xytpai | open | 2026-10-30 | 2026-12-08 |
| [#7262](https://github.com/ROCm/aiter/pull/7262) | [FlyDSL] [Perf] Avoid allocating an unread MoE quantizer pla... | @xytpai | open | 2026-11-01 | 2026-12-08 |
| [#7263](https://github.com/ROCm/aiter/pull/7263) | [FlyDSL] [Fix] Use legal buffer access widths for vec8 MoE g... | @xytpai | open | 2026-11-01 | 2026-12-08 |
| [#7274](https://github.com/ROCm/aiter/pull/7274) | [FlyDSL] [Test] Honor the requested grouped MoE activation f... | @xytpai | open | 2026-11-01 | 2026-12-08 |
| [#8697](https://github.com/ROCm/aiter/pull/8697) | [Bugfix] Fix fp8 kv_cache comparisons in MLA kernel tests | @amd-meskelin | open | 2026-11-25 | 2026-12-08 |
| [#9447](https://github.com/ROCm/aiter/pull/9447) | [FlyDSL] gfx1201 Sage attention: INT8 Q K^T, FP8 P V kernel,... | @klin-amd | draft | 2026-12-08 | 2026-12-08 |
| [#4577](https://github.com/ROCm/aiter/pull/4577) | [FlyDSL] [Feature] Add the Kimi-K3 KDA per-channel decay gat... | @waqahmed-amd-fi | open | 2026-08-05 | 2026-12-08 |
| [#6123](https://github.com/ROCm/aiter/pull/6123) | [FlyDSL] fp8 unified attention for gfx942 | @waqahmed-amd-fi | open | 2026-10-03 | 2026-12-08 |
| [#9446](https://github.com/ROCm/aiter/pull/9446) | [JIT] Generate CK FMHA kernels only for the gfx9 build archs | @lauri9 | draft | 2026-12-08 | 2026-12-08 |
| [#9367](https://github.com/ROCm/aiter/pull/9367) | [Config] [MoE] Add gfx1250 Muse Spark tuning for non-EP and ... | @yadaish | open | 2026-12-07 | 2026-12-08 |
| [#7453](https://github.com/ROCm/aiter/pull/7453) | [CK] [MoE] Speed up the a16w16 CK 2-stage MoE: build without... | @waqahmed-amd-fi | draft | 2026-11-04 | 2026-12-08 |
| [#9419](https://github.com/ROCm/aiter/pull/9419) | [FlyDSL] [QSA] Add a 304-CU MI300X entry to the sparse prefi... | @tc3oliver | draft | 2026-12-08 | 2026-12-08 |
| [#9384](https://github.com/ROCm/aiter/pull/9384) | [FlyDSL] QSA sparse prefill: head-major packed K/V for HK>1 ... | @tc3oliver | draft | 2026-12-07 | 2026-12-08 |
| [#9391](https://github.com/ROCm/aiter/pull/9391) | [FlyDSL] [Bugfix] Fix a hang in the exact one-shot all-reduc... | @vpietila-amd | draft | 2026-12-07 | 2026-12-08 |
| [#9121](https://github.com/ROCm/aiter/pull/9121) | [ASM] [Bugfix] Add the missing barrier before the P write in... | @maeehart | open | 2026-12-03 | 2026-12-08 |
| [#9307](https://github.com/ROCm/aiter/pull/9307) | [FlyDSL] HC gated-residual: skinny and single-launch decode ... | @Shan2L | open | 2026-12-05 | 2026-12-08 |
| [#7372](https://github.com/ROCm/aiter/pull/7372) | [HIP] [FlyDSL] conv3d gfx950: kernel-only timing in tuner an... | @huizzhan | open | 2026-11-03 | 2026-12-08 |
| [#9406](https://github.com/ROCm/aiter/pull/9406) | [Config] [Perf] Kimi-K3 gfx950: use torch for the BF16 GEMM ... | @jhinpan | open | 2026-12-07 | 2026-12-08 |
| [#8728](https://github.com/ROCm/aiter/pull/8728) | [FlyDSL] [CI] [GFX1250] [MoE] IOD-local MoE weight placement... | @Boss2002n | open | 2026-11-26 | 2026-12-08 |
| [#9288](https://github.com/ROCm/aiter/pull/9288) | [ASM] [Bugfix] Add s_nop before gfx942 flatmm f16f8 MFMA res... | @jgong5 | open | 2026-12-05 | 2026-12-08 |
| [#9439](https://github.com/ROCm/aiter/pull/9439) | [ROCm][Perf] Integrate iter-47-hd512-long-prefill-hip-pipeli... | @mpashkovskii | draft | 2026-12-08 | 2026-12-08 |
| [#7608](https://github.com/ROCm/aiter/pull/7608) | [FlyDSL] gfx1201 flash attention: head_dim % 8, GQA, packed ... | @klin-amd | open | 2026-11-07 | 2026-12-08 |
| [#9355](https://github.com/ROCm/aiter/pull/9355) | [CI] CI: auto-update split test times | @aiter-gh-app[bot] | open | 2026-12-07 | 2026-12-08 |
| [#9357](https://github.com/ROCm/aiter/pull/9357) | [FlyDSL] [Bugfix] Split-qkv causal conv1d: read x with its t... | @Arist12 | open | 2026-12-07 | 2026-12-08 |
| [#9358](https://github.com/ROCm/aiter/pull/9358) | [FlyDSL] MegaMoE: large-input schedule for V4.1-Flash with r... | @GwilliamHu | open | 2026-12-07 | 2026-12-08 |
| [#9361](https://github.com/ROCm/aiter/pull/9361) | [Triton/Gluon] [Bugfix] Materialize scalar and non-contiguou... | @Zhu-Jingwen | open | 2026-12-07 | 2026-12-08 |
| [#9370](https://github.com/ROCm/aiter/pull/9370) | [Triton/Gluon] [Bugfix] pa_decode: 64-bit KV page offsets to... | @klin-amd | open | 2026-12-07 | 2026-12-08 |
| [#9371](https://github.com/ROCm/aiter/pull/9371) | [Triton/Gluon] MXFP8 convert: Transformer Engine scale mode ... | @huizzhan | open | 2026-12-07 | 2026-12-08 |
| [#9372](https://github.com/ROCm/aiter/pull/9372) | [ASM] [Bugfix] Wait for the page-index load before the first... | @jgong5 | open | 2026-12-07 | 2026-12-08 |
| [#9374](https://github.com/ROCm/aiter/pull/9374) | [Triton/Gluon] [Bugfix] SmoothQuant/DynamicQuant RMSNorm and... | @yhna940 | open | 2026-12-07 | 2026-12-08 |
| [#9377](https://github.com/ROCm/aiter/pull/9377) | [HIP] [Bugfix] Reject page sizes above 1 in the gfx942 bf16 ... | @jgong5 | open | 2026-12-07 | 2026-12-08 |
| [#8544](https://github.com/ROCm/aiter/pull/8544) | mega_moe bench: fix mixed DPX/SPX weights, bf16 ref cache | @yanboshao | open | 2026-11-24 | 2026-12-08 |
| [#9430](https://github.com/ROCm/aiter/pull/9430) | [HIP] mxfp4_moe_sort: gfx950 112-byte scale rows always take... | @whx-sjtu | draft | 2026-12-08 | 2026-12-08 |
| [#7989](https://github.com/ROCm/aiter/pull/7989) | Dev/ms ep32 m4096 bm96 | @Bernard-Liu | draft | 2026-11-15 | 2026-12-08 |
| [#9435](https://github.com/ROCm/aiter/pull/9435) | [FlyDSL] gfx950 MoE: move tuned rows and the untuned bf16 de... | @Bernard-Liu | draft | 2026-12-08 | 2026-12-08 |
| [#9431](https://github.com/ROCm/aiter/pull/9431) | [Triton/Gluon] [Config] Kimi-K3.1: W_UV batched GEMM config ... | @whx-sjtu | draft | 2026-12-08 | 2026-12-08 |
| [#9315](https://github.com/ROCm/aiter/pull/9315) | [Triton/Gluon] [Feature] Add Mamba2 selective_state_update k... | @arcusbuilds | open | 2026-12-05 | 2026-12-08 |
| [#9422](https://github.com/ROCm/aiter/pull/9422) | [FlyDSL] [gfx1250] MXFP8 256x256 PGL GEMM with exact_schedul... | @jli-melchior | draft | 2026-12-08 | 2026-12-08 |
| [#8226](https://github.com/ROCm/aiter/pull/8226) | [Triton/Gluon] [HIP] [CK] Use the full-chip tuned rows for C... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-08 |
| [#8447](https://github.com/ROCm/aiter/pull/8447) | [Triton/Gluon] [Perf] Do not specialize the MHA forward on b... | @phambinhfin | open | 2026-11-22 | 2026-12-08 |
| [#8639](https://github.com/ROCm/aiter/pull/8639) | [Triton/Gluon] [Attention] Deterministic sink gradient in th... | @Z-Y00 | open | 2026-11-25 | 2026-12-08 |
| [#8503](https://github.com/ROCm/aiter/pull/8503) | [Triton/Gluon] [Perf] unified_attention: 128-row query block... | @Arist12 | open | 2026-11-23 | 2026-12-08 |
| [#8232](https://github.com/ROCm/aiter/pull/8232) | [FlyDSL] [CI] [JIT] [MoE] Use the full-chip tuned rows for f... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-08 |
| [#9230](https://github.com/ROCm/aiter/pull/9230) | [ASM] Restore FP8-Q/BF16-O MLA v4.1 alongside fused Q/O | @yzhou103 | draft | 2026-12-04 | 2026-12-07 |
| [#9247](https://github.com/ROCm/aiter/pull/9247) | [FlyDSL] split4: docstring: the bounded wait catches missing... | @ganyi1996ppo | draft | 2026-12-04 | 2026-12-07 |
| [#9153](https://github.com/ROCm/aiter/pull/9153) | [JIT] [Bugfix] Config merge: leave _tag blank for tables wit... | @Arist12 | open | 2026-12-03 | 2026-12-07 |
| [#9280](https://github.com/ROCm/aiter/pull/9280) | [JIT] [Bugfix] Import aiter when AITER_JIT_DIR is read-only ... | @Arist12 | open | 2026-12-05 | 2026-12-07 |
| [#8290](https://github.com/ROCm/aiter/pull/8290) | [HIP] fused_qknorm_idxrqknorm: write NVFP4 K/V and the index... | @lirui927 | open | 2026-11-19 | 2026-12-07 |
| [#8221](https://github.com/ROCm/aiter/pull/8221) | [Triton/Gluon] [Bugfix] unified_attention: Round P to neares... | @eppaneamd | draft | 2026-11-18 | 2026-12-07 |
| [#7720](https://github.com/ROCm/aiter/pull/7720) | [JIT] [Bugfix] Config merge: catch live duplicates that diff... | @eppaneamd | open | 2026-11-10 | 2026-12-07 |
| [#9264](https://github.com/ROCm/aiter/pull/9264) | [HIP] [Hardware] Allow gfx908 in cpp_itfs JIT arch validatio... | @curvedinf | open | 2026-12-04 | 2026-12-07 |
| [#9261](https://github.com/ROCm/aiter/pull/9261) | [HIP] [Bugfix] Restrict v_pk_mul_f32 inline asm guards to CD... | @curvedinf | open | 2026-12-04 | 2026-12-07 |
| [#9398](https://github.com/ROCm/aiter/pull/9398) | [ROCm][Perf] Integrate iter-39-hd512-long-prefill-kernel-75p... | @mpashkovskii | draft | 2026-12-07 | 2026-12-07 |
| [#8347](https://github.com/ROCm/aiter/pull/8347) | [Triton/Gluon] [GFX12] Add a gfx1250 Gluon FP8 PTPC GEMM for... | @omuhamma | draft | 2026-11-20 | 2026-12-07 |
| [#9336](https://github.com/ROCm/aiter/pull/9336) | [MoE] [Bugfix] Run SiLU a16w4 fused_moe on the FlyDSL a16w4 ... | @xiaohong42 | draft | 2026-12-06 | 2026-12-07 |
| [#9335](https://github.com/ROCm/aiter/pull/9335) | [MoE] [Bugfix] Keep fp8-activation MoE weights with separate... | @xiaohong42 | draft | 2026-12-06 | 2026-12-07 |
| [#9334](https://github.com/ROCm/aiter/pull/9334) | [Triton/Gluon] [Bugfix] dynamic_mxfp4_quant: honour scaling_... | @xiaohong42 | draft | 2026-12-06 | 2026-12-07 |
| [#9388](https://github.com/ROCm/aiter/pull/9388) | [Triton/Gluon] [Tune] gfx1250: DeepSeek-V4.1-Flash gemm_a16w... | @Boss2002n | draft | 2026-12-07 | 2026-12-07 |
| [#8115](https://github.com/ROCm/aiter/pull/8115) | [FlyDSL] (feat) BF16 unified attention for MiMo V2.6 on gfx9... | @damien-lejeune | draft | 2026-11-17 | 2026-12-07 |
| [#7091](https://github.com/ROCm/aiter/pull/7091) | [CK] Check fmoe tuning candidates and run_config results aga... | @RElbers | open | 2026-10-28 | 2026-12-07 |
| [#8681](https://github.com/ROCm/aiter/pull/8681) | [Triton/Gluon] fused_indexed_gated_residual: reject overlapp... | @Shan2L | open | 2026-11-25 | 2026-12-07 |
| [#9387](https://github.com/ROCm/aiter/pull/9387) | [gfx950] mHC fused post-pre: M<=64 config TILE_K 16, num_war... | @akash-amd | draft | 2026-12-07 | 2026-12-07 |
| [#9249](https://github.com/ROCm/aiter/pull/9249) | Add an operation catalog  | @RElbers | draft | 2026-12-04 | 2026-12-07 |
| [#8924](https://github.com/ROCm/aiter/pull/8924) | [Triton/Gluon] fused_indexed_gated_residual: make column blo... | @Shan2L | open | 2026-11-30 | 2026-12-07 |
| [#8032](https://github.com/ROCm/aiter/pull/8032) | [CK] [FlyDSL] MoE stage 2: pick FP8 route output per tuned r... | @cpersson-amd | open | 2026-11-16 | 2026-12-07 |
| [#7577](https://github.com/ROCm/aiter/pull/7577) | [Triton/Gluon] Add gfx1201 gemm_a16w4 configs | @klin-amd | open | 2026-11-06 | 2026-12-07 |
| [#8426](https://github.com/ROCm/aiter/pull/8426) | [Triton/Gluon] [Config] Tune the gfx1151 gemm_afp4wfp4 DEFAU... | @klin-amd | open | 2026-11-21 | 2026-12-07 |
| [#8421](https://github.com/ROCm/aiter/pull/8421) | [Triton/Gluon] [Config] Tune the gfx1151 gemm_a8w8_blockscal... | @klin-amd | open | 2026-11-21 | 2026-12-07 |
| [#7703](https://github.com/ROCm/aiter/pull/7703) | [Triton/Gluon] [Config] Add gfx1151 gemm_a16w16_persistent c... | @klin-amd | open | 2026-11-10 | 2026-12-07 |
| [#7635](https://github.com/ROCm/aiter/pull/7635) | [Triton/Gluon] [Config] Add gfx1151 gemm_a16w16_atomic confi... | @klin-amd | open | 2026-11-09 | 2026-12-07 |
| [#7734](https://github.com/ROCm/aiter/pull/7734) | [Triton/Gluon] [Config] Add gfx1201 gemm_a16w16_atomic confi... | @klin-amd | open | 2026-11-10 | 2026-12-07 |
| [#9378](https://github.com/ROCm/aiter/pull/9378) | [HIP] [QuickReduce] Add the INT4 mesh all-reduce (AITER_QR_M... | @haoyangli0109 | draft | 2026-12-07 | 2026-12-07 |
| [#9373](https://github.com/ROCm/aiter/pull/9373) | [FlyDSL] gemm_a16w16: opt-in K tails on the gfx950 full-tile... | @huizzhan | draft | 2026-12-07 | 2026-12-07 |
| [#5732](https://github.com/ROCm/aiter/pull/5732) | [FlyDSL] [JIT] Add adaptive-blocked K5 prefill h-recurrence ... | @johannes-graner | open | 2026-09-21 | 2026-12-07 |
| [#8798](https://github.com/ROCm/aiter/pull/8798) | [Triton/Gluon] [Config] Add gfx1100 gemm_a8w8 DEFAULT.json | @klin-amd | open | 2026-11-27 | 2026-12-07 |
| [#9034](https://github.com/ROCm/aiter/pull/9034) | [Triton/Gluon] [Config] Retune the gfx1100 gemm_a16w4 per-sh... | @klin-amd | open | 2026-12-02 | 2026-12-07 |
| [#9033](https://github.com/ROCm/aiter/pull/9033) | [Triton/Gluon] [Config] Retune the gfx1100 gemm_a16w16 per-s... | @klin-amd | open | 2026-12-02 | 2026-12-07 |
| [#8935](https://github.com/ROCm/aiter/pull/8935) | [Triton/Gluon] [Config] Add gfx1100 gemm_a16w16_atomic confi... | @klin-amd | open | 2026-11-30 | 2026-12-07 |
| [#8854](https://github.com/ROCm/aiter/pull/8854) | [Triton/Gluon] [Config] Add gfx1100 gemm_a16w16_persistent D... | @klin-amd | open | 2026-11-27 | 2026-12-07 |
| [#8803](https://github.com/ROCm/aiter/pull/8803) | [Triton/Gluon] [Config] Add gfx1100 gemm_a8w8_preshuffled DE... | @klin-amd | open | 2026-11-27 | 2026-12-07 |
| [#8789](https://github.com/ROCm/aiter/pull/8789) | [Triton/Gluon] [Config] Add gfx1100 batched_gemm_a16w16 DEFA... | @klin-amd | open | 2026-11-27 | 2026-12-07 |
| [#8229](https://github.com/ROCm/aiter/pull/8229) | [OPUS] [FlyDSL] [CI] Use the full-chip tuned rows for the MX... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-07 |
| [#8228](https://github.com/ROCm/aiter/pull/8228) | [FlyDSL] [CI] [JIT] Use the full-chip tuned rows for A4W4 GE... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-07 |
| [#8227](https://github.com/ROCm/aiter/pull/8227) | [FlyDSL] [CI] [JIT] Use the full-chip tuned rows for MXFP8 a... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-07 |
| [#8225](https://github.com/ROCm/aiter/pull/8225) | [FlyDSL] [CI] [JIT] Add the partition rule for tuned CU coun... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-07 |
| [#8224](https://github.com/ROCm/aiter/pull/8224) | [FlyDSL] [CI] [JIT] Read the CU count and partition of the c... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-07 |
| [#9313](https://github.com/ROCm/aiter/pull/9313) | [FlyDSL] [Perf] gfx942 MoE: int8 per_Tensor on the whole-MoE... | @coderfeli | open | 2026-12-05 | 2026-12-07 |
| [#8152](https://github.com/ROCm/aiter/pull/8152) | [OPUS] [Bugfix] Run OPUS GEMM on compute partitions and othe... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-07 |
| [#8233](https://github.com/ROCm/aiter/pull/8233) | [FlyDSL] [CI] [JIT] [Attention] Use the full-chip tuned rows... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-07 |
| [#5762](https://github.com/ROCm/aiter/pull/5762) | [FlyDSL] [CI] [JIT] [MHA] Route MHA forward through a tuned ... | @amd-bartgips | open | 2026-09-22 | 2026-12-07 |
| [#8761](https://github.com/ROCm/aiter/pull/8761) | [FlyDSL] gemm_a16w16 gfx950 HTI: fix the unsplit C-store rac... | @huizzhan | draft | 2026-11-26 | 2026-12-07 |
| [#9287](https://github.com/ROCm/aiter/pull/9287) | [ASM] [Bugfix] Add s_nop before gfx942 fmoe_stage1 blockscal... | @jgong5 | open | 2026-12-05 | 2026-12-07 |
| [#9212](https://github.com/ROCm/aiter/pull/9212) | [FlyDSL] [Perf] Fuse Muse residual gating and expert combine... | @junhaha666 | open | 2026-12-04 | 2026-12-07 |
| [#8230](https://github.com/ROCm/aiter/pull/8230) | [FlyDSL] [CI] [JIT] Use the full-chip tuned rows for A6W6, A... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-07 |
| [#6742](https://github.com/ROCm/aiter/pull/6742) | [HIP] [JIT] [Kernel] Add HipKittens block-FP8 MoE for gfx950 | @willhu-jpg | open | 2026-10-20 | 2026-12-07 |
| [#8011](https://github.com/ROCm/aiter/pull/8011) | [HIP] [FlyDSL] [Perf] fused_qknorm_idxrqknorm: faster on gfx... | @lirui927 | open | 2026-11-16 | 2026-12-07 |
| [#9285](https://github.com/ROCm/aiter/pull/9285) | [ASM] [Bugfix] Wait for buffer loads before their reads in g... | @jgong5 | open | 2026-12-05 | 2026-12-07 |
| [#8959](https://github.com/ROCm/aiter/pull/8959) | [ASM] [Feature] MHA v4: low-rank pooled value tilt on the gf... | @nsakkine | open | 2026-11-30 | 2026-12-07 |
| [#8957](https://github.com/ROCm/aiter/pull/8957) | [Triton/Gluon] [Feature] Sol tilt: build the e4m3 planes in ... | @nsakkine | open | 2026-11-30 | 2026-12-07 |
| [#8219](https://github.com/ROCm/aiter/pull/8219) | [CK] [Feature] ck2stages MoE: NK-padded bf16/fp16 instances ... | @Concurrensee | open | 2026-11-18 | 2026-12-07 |
| [#8710](https://github.com/ROCm/aiter/pull/8710) | [Config] [Perf] Tune gfx1250 Kimi K3 TP1 DSpark down at M96 | @ZLkanyo009 | open | 2026-11-25 | 2026-12-07 |
| [#8706](https://github.com/ROCm/aiter/pull/8706) | [Config] [Perf] Tune gfx1250 Kimi K3 TP1 DSpark gate_up at M... | @ZLkanyo009 | open | 2026-11-25 | 2026-12-07 |
| [#8703](https://github.com/ROCm/aiter/pull/8703) | [Config] [Perf] Tune gfx1250 Kimi K3 TP1 q_b at M3072 | @ZLkanyo009 | open | 2026-11-25 | 2026-12-07 |
| [#8677](https://github.com/ROCm/aiter/pull/8677) | [Config] Add three gfx1250 K3 DSpark prefill and decode tuni... | @ZLkanyo009 | open | 2026-11-25 | 2026-12-07 |
| [#8626](https://github.com/ROCm/aiter/pull/8626) | [Config] [Perf] Add Kimi K3 PTPC M128 tuning for gfx1250 | @ZLkanyo009 | open | 2026-11-25 | 2026-12-07 |
| [#8561](https://github.com/ROCm/aiter/pull/8561) | [Config] [Perf] Tune Kimi K3 TP1 f_b E8M0 GEMM on gfx1250 | @ZLkanyo009 | open | 2026-11-24 | 2026-12-07 |
| [#8364](https://github.com/ROCm/aiter/pull/8364) | [FlyDSL] gfx1250 MoE A1 quant: emit the shared expert's MXFP... | @lirui927 | open | 2026-11-20 | 2026-12-07 |
| [#9362](https://github.com/ROCm/aiter/pull/9362) | [FlyDSL] Unroll the nt0 accumulator split with range_constex... | @sjfeng1999 | open | 2026-12-07 | 2026-12-07 |
| [#7580](https://github.com/ROCm/aiter/pull/7580) | [HIP] [Tune] GLM-5 MQA logits: retune with clean_logits=Fals... | @amd-sriram | open | 2026-11-06 | 2026-12-07 |
| [#9222](https://github.com/ROCm/aiter/pull/9222) | [FlyDSL] [gfx1250] MegaMoE compact plan: decode keeps its ro... | @XiaobingSuper | draft | 2026-12-04 | 2026-12-07 |
| [#8823](https://github.com/ROCm/aiter/pull/8823) | [HIP] [CI] [JIT] [Bugfix] gemm_a16w16: select the ASM kernel... | @demonsan | open | 2026-11-27 | 2026-12-07 |
| [#9215](https://github.com/ROCm/aiter/pull/9215) | [HIP] [Perf] Fuse split router logits into HIP biased groupe... | @junhaha666 | open | 2026-12-04 | 2026-12-07 |
| [#9345](https://github.com/ROCm/aiter/pull/9345) | [ASM] [Bugfix] gfx950 hd192 MHA v3 forward: barrier before t... | @jgong5 | open | 2026-12-07 | 2026-12-07 |
| [#8365](https://github.com/ROCm/aiter/pull/8365) | [FlyDSL] gfx1250 PA decode: MXFP8 (E8M0 group-32) output for... | @lirui927 | draft | 2026-11-20 | 2026-12-07 |
| [#9232](https://github.com/ROCm/aiter/pull/9232) | [FlyDSL] [gfx1250] Fused MXFP8 BMM: use the tuned row's kern... | @yhl-amd | open | 2026-12-04 | 2026-12-07 |
| [#7667](https://github.com/ROCm/aiter/pull/7667) | [FlyDSL] [gfx1250] Batched mxfp8 GEMM fused-quant epilogue: ... | @yhl-amd | open | 2026-11-09 | 2026-12-07 |
| [#9344](https://github.com/ROCm/aiter/pull/9344) | [ASM] [Bugfix] Add barriers before LDS reuse in gfx950 fmoe ... | @jgong5 | open | 2026-12-07 | 2026-12-07 |
| [#8880](https://github.com/ROCm/aiter/pull/8880) | [FlyDSL] [gfx1250] MegaMoE compact plan: flush LDS stores be... | @yhl-amd | open | 2026-11-28 | 2026-12-07 |
| [#9340](https://github.com/ROCm/aiter/pull/9340) | [ASM] [Bugfix] Barrier before the KV loads in each stage of ... | @jgong5 | open | 2026-12-07 | 2026-12-07 |
| [#9348](https://github.com/ROCm/aiter/pull/9348) | [Triton/Gluon] [Tune] gfx1250: GLM-5.3 gemm_a8w8_blockscale_... | @Boss2002n | draft | 2026-12-07 | 2026-12-07 |
| [#8968](https://github.com/ROCm/aiter/pull/8968) | [HIP] QuickReduce reduce-scatter: support 8 ranks and ragged... | @peizhang56 | open | 2026-11-30 | 2026-12-07 |
| [#7597](https://github.com/ROCm/aiter/pull/7597) | [Triton/Gluon] [Config] Add gfx1201 sparse_mla_dsv4_train co... | @klin-amd | open | 2026-11-07 | 2026-12-07 |
| [#7763](https://github.com/ROCm/aiter/pull/7763) | [Triton/Gluon] [Config] Add gfx1151 mla_decode_rope config | @klin-amd | open | 2026-11-10 | 2026-12-07 |
| [#7831](https://github.com/ROCm/aiter/pull/7831) | [Triton/Gluon] [Config] Add gfx1201 fused_reduce_add_rmsnorm... | @klin-amd | open | 2026-11-11 | 2026-12-07 |
| [#7845](https://github.com/ROCm/aiter/pull/7845) | [Triton/Gluon] [Config] Add gfx1201 grouped GEMM (gmm / ptgm... | @klin-amd | open | 2026-11-12 | 2026-12-07 |
| [#7852](https://github.com/ROCm/aiter/pull/7852) | [Triton/Gluon] [Config] Add gfx1201 mla_decode_rope config | @klin-amd | open | 2026-11-12 | 2026-12-07 |
| [#7873](https://github.com/ROCm/aiter/pull/7873) | [Triton/Gluon] [Config] Add gfx1201 extend_attention config | @klin-amd | open | 2026-11-12 | 2026-12-07 |
| [#8241](https://github.com/ROCm/aiter/pull/8241) | [Triton/Gluon] [Config] Tune gfx1151 pa_decode launch and di... | @klin-amd | open | 2026-11-18 | 2026-12-07 |
| [#8372](https://github.com/ROCm/aiter/pull/8372) | [Triton/Gluon] [Config] Tune the gfx1151 conv2d configs | @klin-amd | open | 2026-11-20 | 2026-12-07 |
| [#8446](https://github.com/ROCm/aiter/pull/8446) | [Triton/Gluon] Add fused_indexed_gated_residual_layernorm_ad... | @klin-amd | open | 2026-11-22 | 2026-12-07 |
| [#9319](https://github.com/ROCm/aiter/pull/9319) | [Config] [MoE] Tuned FlyDSL MXFP4 fused-MoE rows for Muse Sp... | @yhl-amd | open | 2026-12-06 | 2026-12-07 |
| [#8346](https://github.com/ROCm/aiter/pull/8346) | [Triton/Gluon] [Perf] Tune fused_silu_mul_fp8_per_tensor_sta... | @amd-jrosas | open | 2026-11-20 | 2026-12-07 |
| [#9331](https://github.com/ROCm/aiter/pull/9331) | [FlyDSL] [Bugfix] MXMOE GEMM2 scatter: barrier before the od... | @jgong5 | open | 2026-12-06 | 2026-12-07 |
| [#8371](https://github.com/ROCm/aiter/pull/8371) | [FlyDSL] [gfx1151] Add GDN prefill support | @tangzzycc | open | 2026-11-20 | 2026-12-07 |
| [#7382](https://github.com/ROCm/aiter/pull/7382) | [Triton/Gluon] [Config] Add gfx1201 gemm_a16w16_gated config | @klin-amd | open | 2026-11-03 | 2026-12-07 |
| [#7511](https://github.com/ROCm/aiter/pull/7511) | [Triton/Gluon] [Config] Add gfx1201 fused_sigmoid_mul config | @klin-amd | open | 2026-11-05 | 2026-12-07 |
| [#7689](https://github.com/ROCm/aiter/pull/7689) | [Triton/Gluon] [Config] Add gfx1151 fused_reduce_add_rmsnorm... | @klin-amd | open | 2026-11-09 | 2026-12-07 |
| [#7738](https://github.com/ROCm/aiter/pull/7738) | [Triton/Gluon] [Config] Add gfx1151 extend_attention config | @klin-amd | open | 2026-11-10 | 2026-12-07 |
| [#7740](https://github.com/ROCm/aiter/pull/7740) | [Triton/Gluon] [Config] Add gfx1151 grouped GEMM (gmm / ptgm... | @klin-amd | open | 2026-11-10 | 2026-12-07 |
| [#8440](https://github.com/ROCm/aiter/pull/8440) | [Triton/Gluon] [Config] Add gfx1151 mla_decode launch values... | @klin-amd | open | 2026-11-22 | 2026-12-07 |
| [#8442](https://github.com/ROCm/aiter/pull/8442) | [Triton/Gluon] [Config] Add a gfx1151 fav3_sage table | @klin-amd | open | 2026-11-22 | 2026-12-07 |
| [#8828](https://github.com/ROCm/aiter/pull/8828) | [Triton/Gluon] [Config] Add gfx1100 fused_sigmoid_mul DEFAUL... | @klin-amd | open | 2026-11-27 | 2026-12-07 |
| [#8836](https://github.com/ROCm/aiter/pull/8836) | [Triton/Gluon] [Config] Add gfx1100 fused_indexed_gated_resi... | @klin-amd | open | 2026-11-27 | 2026-12-07 |
| [#8843](https://github.com/ROCm/aiter/pull/8843) | [Triton/Gluon] [Config] Add gfx1100 batched_gemm_a8w8_a_per_... | @klin-amd | open | 2026-11-27 | 2026-12-07 |
| [#8845](https://github.com/ROCm/aiter/pull/8845) | [Triton/Gluon] [Config] Add gfx1100 batched_gemm_a8w8 prequa... | @klin-amd | open | 2026-11-27 | 2026-12-07 |
| [#8856](https://github.com/ROCm/aiter/pull/8856) | [Triton/Gluon] [Config] Add gfx1100 fused_reduce_add_rmsnorm... | @klin-amd | open | 2026-11-27 | 2026-12-07 |
| [#8860](https://github.com/ROCm/aiter/pull/8860) | [Triton/Gluon] [Config] Add gfx1100 grouped GEMM (gmm / ptgm... | @klin-amd | open | 2026-11-27 | 2026-12-07 |
| [#8861](https://github.com/ROCm/aiter/pull/8861) | [Triton/Gluon] [Config] Add gfx1100 SonicMoE (sonicmoe_bf16)... | @klin-amd | open | 2026-11-27 | 2026-12-07 |
| [#8866](https://github.com/ROCm/aiter/pull/8866) | [Triton/Gluon] [Config] Add gfx1100 extend_attention DEFAULT... | @klin-amd | open | 2026-11-27 | 2026-12-07 |
| [#8872](https://github.com/ROCm/aiter/pull/8872) | [Triton/Gluon] [Config] Add gfx1100 mla_decode_rope DEFAULT.... | @klin-amd | open | 2026-11-27 | 2026-12-07 |
| [#8882](https://github.com/ROCm/aiter/pull/8882) | [Triton/Gluon] Add gfx1100 gemm_afp4wfp4 config and enable t... | @klin-amd | open | 2026-11-28 | 2026-12-07 |
| [#9278](https://github.com/ROCm/aiter/pull/9278) | [Triton/Gluon] [Kernel] gfx950: fused all-reduce + RMSNorm +... | @amd-jrosas | open | 2026-12-04 | 2026-12-07 |
| [#9284](https://github.com/ROCm/aiter/pull/9284) | [ASM] [Bugfix] Wait for the LDS reads before the dq stores i... | @jgong5 | open | 2026-12-05 | 2026-12-07 |
| [#9289](https://github.com/ROCm/aiter/pull/9289) | [ASM] [Bugfix] Add barriers before LDS reuse in gfx942 fmoe ... | @jgong5 | open | 2026-12-05 | 2026-12-07 |
| [#9297](https://github.com/ROCm/aiter/pull/9297) | [Triton/Gluon] [QSA] Fit the >256-row scorer's FP32 key tile... | @Shan2L | open | 2026-12-05 | 2026-12-07 |
| [#9298](https://github.com/ROCm/aiter/pull/9298) | [Triton/Gluon] [QSA] gfx1201 tiles; let an arch config omit ... | @Shan2L | open | 2026-12-05 | 2026-12-07 |
| [#9299](https://github.com/ROCm/aiter/pull/9299) | [Triton/Gluon] [QSA] Select tokens without the HIP/FlyDSL to... | @Shan2L | open | 2026-12-05 | 2026-12-07 |
| [#9304](https://github.com/ROCm/aiter/pull/9304) | [FlyDSL] MegaMoEV2 staged prepare: plan the tile metadata on... | @AMD-yanfeiwang | open | 2026-12-05 | 2026-12-07 |
| [#9305](https://github.com/ROCm/aiter/pull/9305) | [FlyDSL] MegaMoEV2 gfx950: EP8 V4.1-Flash large-input plans ... | @AMD-yanfeiwang | open | 2026-12-05 | 2026-12-07 |
| [#9306](https://github.com/ROCm/aiter/pull/9306) | [FlyDSL] MegaMoEV2 large route: spread the plan's tile loop ... | @AMD-yanfeiwang | open | 2026-12-05 | 2026-12-07 |
| [#8320](https://github.com/ROCm/aiter/pull/8320) | [Triton/Gluon] [GFX12] UA3D Tunning for real number of CUs | @k50112113 | open | 2026-11-19 | 2026-12-07 |
| [#8979](https://github.com/ROCm/aiter/pull/8979) | [Triton/Gluon] RMSNorm backward: compute dx without rsigma a... | @huizzhan | open | 2026-12-01 | 2026-12-07 |
| [#8980](https://github.com/ROCm/aiter/pull/8980) | [Triton/Gluon] AdaLN: add a LayerNorm mode and a backward to... | @huizzhan | open | 2026-12-01 | 2026-12-07 |
| [#9001](https://github.com/ROCm/aiter/pull/9001) | [Triton/Gluon] RoPE cached sbhd forward: share cos and sin o... | @huizzhan | open | 2026-12-01 | 2026-12-07 |
| [#9146](https://github.com/ROCm/aiter/pull/9146) | [Triton/Gluon] unified_attention: one query block per short ... | @ajassani | open | 2026-12-03 | 2026-12-07 |
| [#9210](https://github.com/ROCm/aiter/pull/9210) | [FlyDSL] Add opt-in vector softmax for gfx1250 16-bit FMHA | @ZLkanyo009 | open | 2026-12-04 | 2026-12-07 |
| [#9213](https://github.com/ROCm/aiter/pull/9213) | [HIP] [Perf] Tune the HIP BF16 prefill RMSNorm on gfx1250 | @junhaha666 | open | 2026-12-04 | 2026-12-07 |
| [#9214](https://github.com/ROCm/aiter/pull/9214) | [Triton/Gluon] [Perf] Fuse grouped RMSNorm and the attention... | @junhaha666 | open | 2026-12-04 | 2026-12-07 |
| [#9224](https://github.com/ROCm/aiter/pull/9224) | [CI] [Experiment] Multi-GPU tests on amd-mori-nightly with M... | @jhchouuu | open | 2026-12-04 | 2026-12-07 |
| [#9233](https://github.com/ROCm/aiter/pull/9233) | [FlyDSL] [gfx1250] DSv4.1 bmm mx32 rows: pick the pipelined ... | @yhl-amd | open | 2026-12-04 | 2026-12-07 |
| [#9259](https://github.com/ROCm/aiter/pull/9259) | [Triton/Gluon] [JIT] [Hardware] Add gfx908 arch support | @curvedinf | open | 2026-12-04 | 2026-12-07 |
| [#9263](https://github.com/ROCm/aiter/pull/9263) | [Triton/Gluon] [Config] [gfx908] Add gemm_a16w16 DEFAULT.jso... | @curvedinf | open | 2026-12-04 | 2026-12-07 |
| [#9265](https://github.com/ROCm/aiter/pull/9265) | [Triton/Gluon] [Config] [gfx908] Add unified_attention DEFAU... | @curvedinf | open | 2026-12-04 | 2026-12-07 |
| [#9266](https://github.com/ROCm/aiter/pull/9266) | [Triton/Gluon] [gfx908] Add gemm_a8w8_blockscale DEFAULT.jso... | @curvedinf | open | 2026-12-04 | 2026-12-07 |
| [#9267](https://github.com/ROCm/aiter/pull/9267) | [Triton/Gluon] [Config] [gfx908] Add mha DEFAULT.json config | @curvedinf | open | 2026-12-04 | 2026-12-07 |
| [#9271](https://github.com/ROCm/aiter/pull/9271) | [Triton/Gluon] [Config] [gfx908] Add INT8 and batched GEMM D... | @curvedinf | open | 2026-12-04 | 2026-12-07 |
| [#9272](https://github.com/ROCm/aiter/pull/9272) | [Triton/Gluon] [Config] [gfx908] Add pa_decode, mla_decode_r... | @curvedinf | open | 2026-12-04 | 2026-12-07 |
| [#9273](https://github.com/ROCm/aiter/pull/9273) | [Triton/Gluon] [Bugfix] Zero-initialize dk/dv for causal fus... | @curvedinf | open | 2026-12-04 | 2026-12-07 |
| [#2818](https://github.com/ROCm/aiter/pull/2818) | [FlyDSL] Flydsl implementation of a8w8 blockscale for gfx125... | @omuhamma | open | 2026-04-20 | 2026-12-07 |
| [#9341](https://github.com/ROCm/aiter/pull/9341) | [ROCm][Perf] Integrate iter-37-hd512-verify-attn-read-once i... | @mpashkovskii | draft | 2026-12-07 | 2026-12-07 |
| [#8863](https://github.com/ROCm/aiter/pull/8863) | [Triton/Gluon] [GFX12] Add a gfx1250 Gluon AttnRes path | @omuhamma | open | 2026-11-27 | 2026-12-07 |
| [#8070](https://github.com/ROCm/aiter/pull/8070) | [Triton/Gluon] [gfx1250] fp8_mqa_logits: row-group kernel an... | @omuhamma | open | 2026-11-17 | 2026-12-07 |
| [#9106](https://github.com/ROCm/aiter/pull/9106) | [FlyDSL] [Perf] Stream the GDN MTP verify snapshots on MI355... | @radwivedula | open | 2026-12-03 | 2026-12-06 |
| [#8770](https://github.com/ROCm/aiter/pull/8770) | [Triton/Gluon] [Feature] [Perf] unified_attention: support s... | @omoisis-dn | open | 2026-11-26 | 2026-12-06 |
| [#9321](https://github.com/ROCm/aiter/pull/9321) | [FlyDSL] aiter picks the kernel: pull AR + Gemma RMSNorm MXF... | @ganyi1996ppo | draft | 2026-12-06 | 2026-12-06 |
| [#9324](https://github.com/ROCm/aiter/pull/9324) | [ROCm][Perf] Integrate iter-36-hd512-fp8-16k-prefill-attn-ke... | @mpashkovskii | draft | 2026-12-06 | 2026-12-06 |
| [#8058](https://github.com/ROCm/aiter/pull/8058) | [FlyDSL] [gfx1250] mx32 GEMM: the _pl K loop also runs at ti... | @yhl-amd | open | 2026-11-16 | 2026-12-06 |
| [#8057](https://github.com/ROCm/aiter/pull/8057) | [FlyDSL] [gfx1250] gate_up GEMM with a fused SwiGLU + MXFP8 ... | @yhl-amd | open | 2026-11-16 | 2026-12-06 |
| [#7668](https://github.com/ROCm/aiter/pull/7668) | [FlyDSL] [gfx1250] mx32 GEMM: software-pipelined K loop; DSv... | @yhl-amd | open | 2026-11-09 | 2026-12-06 |
| [#5776](https://github.com/ROCm/aiter/pull/5776) | MLA v4 nm: faster cross-split merge for small decode grids | @AMD-yanfeiwang | open | 2026-09-23 | 2026-12-06 |
| [#5788](https://github.com/ROCm/aiter/pull/5788) | [HIP] [JIT] Topk index score minimax m3 | @demonsan | open | 2026-09-23 | 2026-12-06 |
| [#6524](https://github.com/ROCm/aiter/pull/6524) | [HIP] [MLA][gfx942] Fix BF16 decode dispatch for GQA 64 | @chandankumr | open | 2026-10-14 | 2026-12-06 |
| [#6627](https://github.com/ROCm/aiter/pull/6627) | [ASM] [HIP] [JIT] gfx1201: SageAttention H3 backend (BF16 Q,... | @kaijiliu | open | 2026-10-16 | 2026-12-06 |
| [#7082](https://github.com/ROCm/aiter/pull/7082) | [HIP] Fuse gfx1250 LL all-reduce RMSNorm FP8 epilogue | @xytpai | open | 2026-10-28 | 2026-12-06 |
| [#9282](https://github.com/ROCm/aiter/pull/9282) | [Triton/Gluon] Optimize UA2D k4v4pt | @lburzawa | open | 2026-12-05 | 2026-12-05 |
| [#9314](https://github.com/ROCm/aiter/pull/9314) | [Triton/Gluon] [Tune] gfx1250: GLM-5.3 gemm_afp4wfp4_preshuf... | @Boss2002n | draft | 2026-12-05 | 2026-12-05 |
| [#7391](https://github.com/ROCm/aiter/pull/7391) |  [Triton/Gluon] gfx950 a16w16: Stream-K for compute-bound sh... | @jamesbowley | draft | 2026-11-03 | 2026-12-05 |
| [#9312](https://github.com/ROCm/aiter/pull/9312) | [ROCm][Perf] Integrate iter-03-hd512-mfma-prefill-kernel int... | @mpashkovskii | draft | 2026-12-05 | 2026-12-05 |
| [#9311](https://github.com/ROCm/aiter/pull/9311) | [ROCm][Perf] Final gates I55 and I62: scale P before the FP8... | @mpashkovskii | draft | 2026-12-05 | 2026-12-05 |
| [#8987](https://github.com/ROCm/aiter/pull/8987) | [Triton/Gluon] [Config] Tune gfx1100 unified_attention confi... | @klin-amd | open | 2026-12-01 | 2026-12-05 |
| [#9035](https://github.com/ROCm/aiter/pull/9035) | [Triton/Gluon] [Config] Tune the gfx1100 conv2d configs | @klin-amd | open | 2026-12-02 | 2026-12-05 |
| [#8977](https://github.com/ROCm/aiter/pull/8977) | [Triton/Gluon] [Config] Re-select the gfx1100 fav3_sage tabl... | @klin-amd | open | 2026-12-01 | 2026-12-05 |
| [#8972](https://github.com/ROCm/aiter/pull/8972) | [Triton/Gluon] [Config] Tune gfx1100 pa_decode launch and di... | @klin-amd | open | 2026-12-01 | 2026-12-05 |
| [#8846](https://github.com/ROCm/aiter/pull/8846) | [Triton/Gluon] [Config] Add gfx1100 sparse_mla_dsv4_train DE... | @klin-amd | open | 2026-11-27 | 2026-12-05 |
| [#8788](https://github.com/ROCm/aiter/pull/8788) | [Triton/Gluon] [Config] Add gfx1100 gemm_a16w16_gated DEFAUL... | @klin-amd | open | 2026-11-27 | 2026-12-05 |
| [#9309](https://github.com/ROCm/aiter/pull/9309) | [Config] [Perf] Add gfx950 block-FP8 fMoE rows for Qwen4-35B... | @hongxiayang | draft | 2026-12-05 | 2026-12-05 |
| [#9044](https://github.com/ROCm/aiter/pull/9044) | [Triton/Gluon] Reduce the tuning search space | @Boss2002n | open | 2026-12-02 | 2026-12-05 |
| [#7041](https://github.com/ROCm/aiter/pull/7041) | [Triton/Gluon] tuning_on_benchmarks | @Boss2002n | open | 2026-10-27 | 2026-12-05 |
| [#7558](https://github.com/ROCm/aiter/pull/7558) | [fused_moe] Keep Swiglu MXFP4 A4W4 off a numerically-broken ... | @sahirema | open | 2026-11-06 | 2026-12-07 |
| [#6218](https://github.com/ROCm/aiter/pull/6218) | [CK] [FlyDSL] FlyDSL A4W4 decode GEMM for M<=16 on gfx950 | @johannes-graner | open | 2026-10-07 | 2026-12-05 |
| [#6295](https://github.com/ROCm/aiter/pull/6295) | fix(fused_moe): rank get_block_size_M candidates by useful w... | @jiaweche | open | 2026-10-09 | 2026-12-05 |
| [#6891](https://github.com/ROCm/aiter/pull/6891) | [HIP] [MLA] Fix dropped and misplaced KV ranges in v1_0 and ... | @m8than | open | 2026-10-23 | 2026-12-05 |
| [#7000](https://github.com/ROCm/aiter/pull/7000) | [HIP] [Perf] OPUS sparse MLA v4 prefill: warp-specialized fp... | @chushic | open | 2026-10-27 | 2026-12-05 |
| [#7179](https://github.com/ROCm/aiter/pull/7179) | [HIP] [Bugfix] Raise a clear error when hipconfig is missing... | @zoroyihan7 | open | 2026-10-29 | 2026-12-05 |
| [#7691](https://github.com/ROCm/aiter/pull/7691) | [Config] [MoE] [gfx950] MXFP4 TP1 rows for Qwen3.5-397B and ... | @ZhengGong-amd | open | 2026-11-10 | 2026-12-05 |
| [#7783](https://github.com/ROCm/aiter/pull/7783) | [MLA] [RFC #7240] Route mla_sparse_prefill_v41 through the k... | @zhiding512 | open | 2026-11-11 | 2026-12-05 |
| [#7911](https://github.com/ROCm/aiter/pull/7911) | [CI] [Build] [DO NOT MERGE] Use amd-triton/amd-triton-kernel... | @mengfei-jiang | open | 2026-11-13 | 2026-12-05 |
| [#8079](https://github.com/ROCm/aiter/pull/8079) | [FlyDSL] [gfx1250] mxfp8_128 bpreshuffle GEMM: read a row-ma... | @ZLkanyo009 | open | 2026-11-17 | 2026-12-05 |
| [#8156](https://github.com/ROCm/aiter/pull/8156) | [FlyDSL] [MoE] Define W4A4 scratch on every HIP graph replay | @zjin-lcf | open | 2026-11-18 | 2026-12-05 |
| [#8271](https://github.com/ROCm/aiter/pull/8271) | [FlyDSL] [Perf] MI308X clamped A16W4 small-M decode | @LiuYinfeng01 | open | 2026-11-19 | 2026-12-05 |
| [#8292](https://github.com/ROCm/aiter/pull/8292) | [CI] [DO NOT MERGE] ci: run Triton tests on DPX 1-GPU runner | @gyohuangxin | open | 2026-11-19 | 2026-12-05 |
| [#9279](https://github.com/ROCm/aiter/pull/9279) | [Docs] docs: note when roofline analysis doesn't apply to a ... | @zufayu | draft | 2026-12-04 | 2026-12-04 |
| [#9254](https://github.com/ROCm/aiter/pull/9254) | Add moe sorting to catalog  | @RElbers | draft | 2026-12-04 | 2026-12-04 |
| [#7412](https://github.com/ROCm/aiter/pull/7412) | [FlyDSL] FP8 MQA logits improvements for gfx950 | @vpietila-amd | open | 2026-11-03 | 2026-12-04 |
| [#7587](https://github.com/ROCm/aiter/pull/7587) | [Triton/Gluon] [GFX12] Optimize mxfp8 gfx1250 gluon | @k50112113 | draft | 2026-11-06 | 2026-12-04 |
| [#8505](https://github.com/ROCm/aiter/pull/8505) | [Triton/Gluon] [gfx1250] Batched mxfp8 GEMM: fused fp8 outpu... | @ahmed-bsod | open | 2026-11-23 | 2026-12-04 |
| [#8312](https://github.com/ROCm/aiter/pull/8312) | [Triton/Gluon] [GFX12] Add batched mxfp8 gfx1250 gluon | @eky-amd | draft | 2026-11-19 | 2026-12-04 |
| [#8315](https://github.com/ROCm/aiter/pull/8315) | [ASM] MXFP4 MoE stage-2 t1: parametric shape + hook the v2 s... | @sahirema | open | 2026-11-19 | 2026-12-04 |
| [#7326](https://github.com/ROCm/aiter/pull/7326) | [FlyDSL] QuickAllReduce INT4/INT5/INT6: fp32 divisor and pai... | @samremes | draft | 2026-11-02 | 2026-12-04 |
| [#8936](https://github.com/ROCm/aiter/pull/8936) | [MoE] gfx942: enable end-to-end MXFP4 a16w4 MoE via FlyDSL | @samremes | draft | 2026-11-30 | 2026-12-04 |
| [#6743](https://github.com/ROCm/aiter/pull/6743) | [HIP] [JIT] [Kernel] Add HipKittens H32 sparse MLA for gfx95... | @willhu-jpg | open | 2026-10-20 | 2026-12-04 |
| [#5504](https://github.com/ROCm/aiter/pull/5504) | [FlyDSL] Fix the hardcoded die and CU counts in the FlyDSL k... | @RElbers | open | 2026-09-14 | 2026-12-04 |
| [#6236](https://github.com/ROCm/aiter/pull/6236) | [FlyDSL] TP2 quick all-reduce through a passive xGMI relay | @samremes | open | 2026-10-07 | 2026-12-04 |
| [#9234](https://github.com/ROCm/aiter/pull/9234) | [Triton][gfx1250] Speed up small K=5120 RoPE/MXFP4 query pro... | @junhaha666 | draft | 2026-12-04 | 2026-12-04 |
| [#9016](https://github.com/ROCm/aiter/pull/9016) | [Triton/Gluon] [gfx1201] Add D_LEQ_256 decode buckets and tu... | @Zhu-Jingwen | open | 2026-12-01 | 2026-12-04 |
| [#6877](https://github.com/ROCm/aiter/pull/6877) | [HIP] Fix the hardcoded die count in the HIP kernels | @RElbers | open | 2026-10-23 | 2026-12-04 |
| [#9241](https://github.com/ROCm/aiter/pull/9241) | [FlyDSL] Allow >4 GiB stage2 reduce outputs with 64-bit addr... | @samremes | draft | 2026-12-04 | 2026-12-04 |
| [#6175](https://github.com/ROCm/aiter/pull/6175) | [FlyDSL] HSTU Backward performance improvement | @damien-lejeune | draft | 2026-10-06 | 2026-12-04 |
| [#9240](https://github.com/ROCm/aiter/pull/9240) | [ROCm][Perf] Integrate iter-08-mtp-spec-decode into the plug... | @mpashkovskii | draft | 2026-12-04 | 2026-12-04 |
| [#8768](https://github.com/ROCm/aiter/pull/8768) | [Triton/Gluon] Fix a16wfp4 GEMM NaN flake: mask the b_scales... | @ganyi1996ppo | open | 2026-11-26 | 2026-12-04 |
| [#8335](https://github.com/ROCm/aiter/pull/8335) | [Config] Add tuned gfx950 BF16 GEMM configs for Qwen3-14B de... | @WhatGhost | open | 2026-11-20 | 2026-12-04 |
| [#9223](https://github.com/ROCm/aiter/pull/9223) | [FlyDSL] [CI] MegaMoeTP: act_dtype auto takes its a16w4 rang... | @ganyi1996ppo | draft | 2026-12-04 | 2026-12-04 |
| [#7870](https://github.com/ROCm/aiter/pull/7870) | [HIP] Add Muse Spark one-launch mega attention kernel (TP4, ... | @IzacharyI | open | 2026-11-12 | 2026-12-04 |
| [#9219](https://github.com/ROCm/aiter/pull/9219) | Add gfx1250 paged attention decode kernel and optimizations | @mengfei-jiang | draft | 2026-12-04 | 2026-12-04 |
| [#5975](https://github.com/ROCm/aiter/pull/5975) | [Triton/Gluon] [Bugfix] Decouple pure-Torch FP6 packers from... | @adenzhou1350 | open | 2026-09-30 | 2026-12-04 |
| [#8062](https://github.com/ROCm/aiter/pull/8062) | [FlyDSL] HSTU Forward performance improvement with ping-pong... | @hellozhuo-amd | draft | 2026-11-16 | 2026-12-04 |
| [#9092](https://github.com/ROCm/aiter/pull/9092) | [Triton/Gluon] [Kernel] Fuse MORI receive-side local routing | @DaiXindi-AMD | draft | 2026-12-02 | 2026-12-04 |
| [#9094](https://github.com/ROCm/aiter/pull/9094) | [Triton/Gluon] [Bugfix] Zero dK/dV before the fused MHA back... | @DaiXindi-AMD | draft | 2026-12-02 | 2026-12-04 |
| [#9079](https://github.com/ROCm/aiter/pull/9079) | [Triton/Gluon] [Feature] Add shared MXFP4 Wgrad metadata hel... | @DaiXindi-AMD | draft | 2026-12-02 | 2026-12-04 |
| [#8038](https://github.com/ROCm/aiter/pull/8038) | [Perf] Add an eager fast path for FP8 per-token linear ops | @ZLkanyo009 | open | 2026-11-16 | 2026-12-04 |
| [#8690](https://github.com/ROCm/aiter/pull/8690) | [FlyDSL] [Perf] gfx1250 TP4 decode: o_proj + all-reduce + re... | @XiaobingSuper | draft | 2026-11-25 | 2026-12-04 |
| [#8457](https://github.com/ROCm/aiter/pull/8457) | [FlyDSL] [Perf] gfx1250 MoE: defer the decode gather-reduce ... | @XiaobingSuper | draft | 2026-11-23 | 2026-12-04 |
| [#8456](https://github.com/ROCm/aiter/pull/8456) | [HIP] [Perf] gfx1250 TP4 one-shot decode AR + RMSNorm (+ MXF... | @XiaobingSuper | draft | 2026-11-23 | 2026-12-04 |
| [#9022](https://github.com/ROCm/aiter/pull/9022) | [HIP] Add check for has_sink when decide V3 FWD attn eligibi... | @ipanfilo | open | 2026-12-01 | 2026-12-04 |
| [#9192](https://github.com/ROCm/aiter/pull/9192) | [k3-455-dev] fix(rope): RotaryEmbedding.forward_triton with ... | @zejunchen-zejun | open | 2026-12-04 | 2026-12-04 |
| [#8464](https://github.com/ROCm/aiter/pull/8464) | [OPUS] Define Latent MoE grouped-GEMM backward for Kimi-K3/K... | @minmengdie | draft | 2026-11-23 | 2026-12-04 |
| [#5549](https://github.com/ROCm/aiter/pull/5549) | [CK] [FlyDSL] [FMoE] Enable Silu A16W4 INTERLEAVE fused_moe ... | @SamiAario-AMD | open | 2026-09-15 | 2026-12-04 |
| [#5571](https://github.com/ROCm/aiter/pull/5571) | [CK] Yzhou/fmoe runcfg gatemode verify | @yzhou103 | open | 2026-09-16 | 2026-12-04 |
| [#7346](https://github.com/ROCm/aiter/pull/7346) | [FlyDSL] dist: public SP APIs: PCP graph_capture, head excha... | @whx-sjtu | open | 2026-11-02 | 2026-12-04 |
| [#7444](https://github.com/ROCm/aiter/pull/7444) | [FlyDSL] FlyQuickAllReduce: reduce-scatter and all-gather mo... | @eppaneamd | open | 2026-11-04 | 2026-12-04 |
| [#8045](https://github.com/ROCm/aiter/pull/8045) | [Feature][MoE] fused_moe: Accept a caller's plain-layout MoE... | @EricKing626 | open | 2026-11-16 | 2026-12-04 |
| [#8110](https://github.com/ROCm/aiter/pull/8110) | [Triton/Gluon] Add scale-only MXFP4 benchmarks and tune gfx9... | @leonling-ll | open | 2026-11-17 | 2026-12-04 |
| [#8145](https://github.com/ROCm/aiter/pull/8145) | [Triton/Gluon] [gfx1250] Add tuned TP4 FP4 all-gather | @vgokhale | open | 2026-11-18 | 2026-12-04 |
| [#8147](https://github.com/ROCm/aiter/pull/8147) | [Triton/Gluon] [gfx1250] Optimize TP4 BF16 all-reduce for la... | @vgokhale | open | 2026-11-18 | 2026-12-04 |
| [#9105](https://github.com/ROCm/aiter/pull/9105) | [JIT] [Bugfix] Keep symlinks in executable_path so a symlink... | @Bye-legumes | open | 2026-12-03 | 2026-12-04 |
| [#9157](https://github.com/ROCm/aiter/pull/9157) | [FlyDSL] [Bugfix] MegaMoEInternode: read peer expert_tile_ma... | @rbrugaro-amd | open | 2026-12-03 | 2026-12-04 |
| [#8672](https://github.com/ROCm/aiter/pull/8672) | [Config] Tune seven gfx1250 K3 TP1 DSpark rows | @ZLkanyo009 | open | 2026-11-25 | 2026-12-04 |
| [#8242](https://github.com/ROCm/aiter/pull/8242) | [Triton/Gluon] [Config] Tune gfx1151 unified_attention confi... | @klin-amd | open | 2026-11-18 | 2026-12-03 |
| [#7243](https://github.com/ROCm/aiter/pull/7243) | [Build] Reuse preshuffle_on ck2stages modules for non-fp4 Mo... | @AndreasKaratzas | draft | 2026-10-31 | 2026-12-03 |
| [#8236](https://github.com/ROCm/aiter/pull/8236) | [FlyDSL] [CI] [JIT] Use the full-chip tuned BV for chunk GDN... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-03 |
| [#9039](https://github.com/ROCm/aiter/pull/9039) | [CI] Add a ROCm hipCCL compile smoke test | @zufayu | draft | 2026-12-02 | 2026-12-03 |
| [#8210](https://github.com/ROCm/aiter/pull/8210) | [Test] Compute the qk_norm_rope e8m0 reference scale in the ... | @KHassanQazi | draft | 2026-11-18 | 2026-12-03 |
| [#8209](https://github.com/ROCm/aiter/pull/8209) | [HIP] Reject the 2-way per-head fp8 quant off gfx942 | @KHassanQazi | draft | 2026-11-18 | 2026-12-03 |
| [#8208](https://github.com/ROCm/aiter/pull/8208) | [Test] Accept equal-probability top-k ties in test_moeTopkSo... | @KHassanQazi | draft | 2026-11-18 | 2026-12-03 |
| [#8207](https://github.com/ROCm/aiter/pull/8207) | [Test] Quantize the compress-attn fp8 group reference in the... | @KHassanQazi | draft | 2026-11-18 | 2026-12-03 |
| [#8973](https://github.com/ROCm/aiter/pull/8973) | [HIP] [OPUS] Qr reduce scatter route fold | @peizhang56 | open | 2026-12-01 | 2026-12-03 |
| [#9182](https://github.com/ROCm/aiter/pull/9182) | [ROCm][Perf] Integrate iter-13-fp8-kv-cache into the plugin | @mpashkovskii | draft | 2026-12-03 | 2026-12-03 |
| [#7053](https://github.com/ROCm/aiter/pull/7053) | [FlyDSL] [Bugfix] gfx950 A16W16: reduce split-K and slice-K ... | @AndreasKaratzas | open | 2026-10-28 | 2026-12-03 |
| [#8967](https://github.com/ROCm/aiter/pull/8967) | [CK] [Bugfix] Key the A8W8 tuned lookup by weight dtype | @AndreasKaratzas | draft | 2026-11-30 | 2026-12-03 |
| [#8876](https://github.com/ROCm/aiter/pull/8876) | [MoE] Use the full-chip tuned rows for MoE v2 on compute par... | @AndreasKaratzas | draft | 2026-11-27 | 2026-12-03 |
| [#9179](https://github.com/ROCm/aiter/pull/9179) | Omuhamma/a16w16 tail | @omuhamma | draft | 2026-12-03 | 2026-12-03 |
| [#8238](https://github.com/ROCm/aiter/pull/8238) | [FlyDSL] [CI] [JIT] [MHC] Use the full-chip tuned policy for... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-03 |
| [#8237](https://github.com/ROCm/aiter/pull/8237) | [OPUS] [FlyDSL] [CI] Use the full-chip tuned rows for OPUS A... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-03 |
| [#8234](https://github.com/ROCm/aiter/pull/8234) | [FlyDSL] [CI] [JIT] Use the full-chip tuned rows for IQ2R GL... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-03 |
| [#8235](https://github.com/ROCm/aiter/pull/8235) | [FlyDSL] [CI] [JIT] Use the full-chip tuned tiles for conv3d... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-03 |
| [#8231](https://github.com/ROCm/aiter/pull/8231) | [FlyDSL] [CI] [JIT] Use the full-chip tuned rows for BF16 GE... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-03 |
| [#9158](https://github.com/ROCm/aiter/pull/9158) | [CK] [Bugfix] gemm_a8w8: add the bias once when splitK > 0 | @AndreasKaratzas | draft | 2026-12-03 | 2026-12-03 |
| [#8100](https://github.com/ROCm/aiter/pull/8100) | [Triton/Gluon] Probe the arch from KFD sysfs so import aiter... | @AndreasKaratzas | open | 2026-11-17 | 2026-12-03 |
| [#7959](https://github.com/ROCm/aiter/pull/7959) | [MLA] mla_decode_fwd: size persistent split buffers by the p... | @AndreasKaratzas | open | 2026-11-14 | 2026-12-03 |
| [#7621](https://github.com/ROCm/aiter/pull/7621) | [MLA] [Test] Check the gfx950 FP8 QH16 qseqlen2 MLA decode f... | @AndreasKaratzas | open | 2026-11-08 | 2026-12-03 |
| [#7106](https://github.com/ROCm/aiter/pull/7106) | [Tuning] Skip run_config tests that have no tuned rows for t... | @RElbers | open | 2026-10-28 | 2026-12-03 |
| [#6509](https://github.com/ROCm/aiter/pull/6509) | [Config] Add gfx950 bf16 GEMM tunings for Qwen3 480B shapes | @jbelloncastro | open | 2026-10-14 | 2026-12-03 |
| [#7011](https://github.com/ROCm/aiter/pull/7011) | [FlyDSL] [JIT] GEMM bf16 gfx942 | @damien-lejeune | open | 2026-10-27 | 2026-12-03 |
| [#9103](https://github.com/ROCm/aiter/pull/9103) | HSTU bwd: fix the prologue LDS race by zeroing the Q/dO tile... | @hellozhuo-amd | open | 2026-12-02 | 2026-12-03 |
| [#8707](https://github.com/ROCm/aiter/pull/8707) | [HIP] [JIT] [Perf] Fuse MoE route sort and MXFP8 activation ... | @cpersson-amd | open | 2026-11-25 | 2026-12-03 |
| [#5025](https://github.com/ROCm/aiter/pull/5025) | [FlyDSL] jdbmm backward pass | @SamiAario-AMD | draft | 2026-08-26 | 2026-12-03 |
| [#8635](https://github.com/ROCm/aiter/pull/8635) | [Perf] Integrate Kimi K3 TP1 GEMM tuning and dependencies on... | @ZLkanyo009 | open | 2026-11-25 | 2026-12-03 |
| [#9078](https://github.com/ROCm/aiter/pull/9078) | [HIP] [Feature] Support H2560 in fused MXFP4 MoE sort and qu... | @giovanniguastiamd | draft | 2026-12-02 | 2026-12-03 |
| [#7961](https://github.com/ROCm/aiter/pull/7961) | [FlyDSL] [Config] [gfx1250] Kimi-K2 a4w4 MoE rows, and the p... | @xiaohuguo2023 | draft | 2026-11-14 | 2026-12-03 |
| [#8092](https://github.com/ROCm/aiter/pull/8092) | [FlyDSL] DSR1 EP4 fused-shared: uncap S1F at top-9 and retun... | @XingerZhu | open | 2026-11-17 | 2026-12-03 |
| [#4610](https://github.com/ROCm/aiter/pull/4610) | [FlyDSL] Add Kimi K3 Attention Residual kernel | @anhminhnguyenhoang | open | 2026-08-06 | 2026-12-03 |
| [#8736](https://github.com/ROCm/aiter/pull/8736) | [ASM] [HIP] [FlyDSL] Optimize gfx1250 PS1 FP8 MLA decode for... | @xiangM99 | open | 2026-11-26 | 2026-12-03 |
| [#7980](https://github.com/ROCm/aiter/pull/7980) | [Perf] [MoE] fused_moe: keep CK split-K under swiglu_limit | @eppaneamd | open | 2026-11-15 | 2026-12-03 |
| [#9050](https://github.com/ROCm/aiter/pull/9050) | [ASM] [HIP] [JIT] [gfx1250] Add Muse Spark FP8 paged attenti... | @fangche123 | open | 2026-12-02 | 2026-12-03 |
| [#7543](https://github.com/ROCm/aiter/pull/7543) | [FlyDSL] perf(flydsl): fold the gfx1250 TP MoE route into th... | @lirui927 | open | 2026-11-06 | 2026-12-03 |
| [#7547](https://github.com/ROCm/aiter/pull/7547) | [FlyDSL] perf(flydsl): route the gfx1250 TP prefill MoE in o... | @lirui927 | open | 2026-11-06 | 2026-12-03 |
| [#8765](https://github.com/ROCm/aiter/pull/8765) | [CK] [FlyDSL] Optimize fp8 legacy blockscale gemm kernel via... | @LuweiZhou2025 | open | 2026-11-26 | 2026-12-03 |
| [#7918](https://github.com/ROCm/aiter/pull/7918) | [FlyDSL] MoE stage 1: XCD remap over the valid rows only | @cpersson-amd | draft | 2026-11-13 | 2026-12-03 |
| [#9117](https://github.com/ROCm/aiter/pull/9117) | [ROCm][Perf] Integrate iter-27-spec-decode-dspark-pp2 into t... | @mpashkovskii | draft | 2026-12-03 | 2026-12-03 |
| [#8432](https://github.com/ROCm/aiter/pull/8432) | [FlyDSL] [Perf] gfx1250 fused decode QKV chain: MXFP8 GEMM +... | @XiaobingSuper | draft | 2026-11-21 | 2026-12-03 |
| [#6754](https://github.com/ROCm/aiter/pull/6754) | [FlyDSL] [Muse Spark] Muse MoE GEMM and finalize on MXFP4 we... | @azaidy | open | 2026-10-21 | 2026-12-03 |
| [#6810](https://github.com/ROCm/aiter/pull/6810) | [FlyDSL] FlyDSL FCA | @Boss2002n | open | 2026-10-21 | 2026-12-03 |
| [#6914](https://github.com/ROCm/aiter/pull/6914) | [FlyDSL] Match ep_fused=1 grouped MoE config rows after the ... | @Boss2002n | open | 2026-10-25 | 2026-12-03 |
| [#7005](https://github.com/ROCm/aiter/pull/7005) | [DSV4.1Flash][MoE tuning] MoE tuner fixes for DEP | @heachary | open | 2026-10-27 | 2026-12-03 |
| [#7721](https://github.com/ROCm/aiter/pull/7721) | [CK] [Bugfix] MoE tuner: skip v2 stage-1 k_wave splits that ... | @eppaneamd | open | 2026-11-10 | 2026-12-03 |
| [#7864](https://github.com/ROCm/aiter/pull/7864) | [FlyDSL] [Perf] pa_decode: K/V streaming, MTP query split an... | @fsx950223 | open | 2026-11-12 | 2026-12-03 |
| [#8088](https://github.com/ROCm/aiter/pull/8088) | [FlyDSL] [gfx1250] mxfp8_128 bpreshuffle GEMM: read a row-ma... | @ZLkanyo009 | open | 2026-11-17 | 2026-12-03 |
| [#8125](https://github.com/ROCm/aiter/pull/8125) | [Triton/Gluon] [gfx1250] fused_qk_norm_mrope_cache: A8K4V4PT... | @k50112113 | open | 2026-11-17 | 2026-12-03 |
| [#9046](https://github.com/ROCm/aiter/pull/9046) | topk_select: enable gfx1100 | @Shan2L | open | 2026-12-02 | 2026-12-03 |
| [#9068](https://github.com/ROCm/aiter/pull/9068) | [Triton/Gluon] Add fused cluster split-K for gfx1250 A16W16 ... | @AlexAUT | open | 2026-12-02 | 2026-12-02 |
| [#6855](https://github.com/ROCm/aiter/pull/6855) | [HIP] fused_qk_norm_rope_group_quant: multi-row TDM kernel f... | @Boss2002n | open | 2026-10-23 | 2026-12-02 |
| [#8642](https://github.com/ROCm/aiter/pull/8642) | [FlyDSL] mxfp8 8-wave GEMM: SwiGLU-OAI + MXFP8 (w4) epilogue... | @Jasen2201 | draft | 2026-11-25 | 2026-12-02 |
| [#8643](https://github.com/ROCm/aiter/pull/8643) | [HIP] [JIT] [Perf] [MoE] MiniMax-M3.1 TP1: one-launch MoE so... | @Jasen2201 | draft | 2026-11-25 | 2026-12-02 |
| [#8593](https://github.com/ROCm/aiter/pull/8593) | [HIP] [JIT] [Perf] [MoE] MiniMax-M3.1 TP1: ragged-tile MXFP4... | @Jasen2201 | draft | 2026-11-24 | 2026-12-02 |
| [#8641](https://github.com/ROCm/aiter/pull/8641) | [FlyDSL] [MoE] [Config] MXMOE GEMM1 _ks2_ad1_ps for MiniMax-... | @Jasen2201 | draft | 2026-11-25 | 2026-12-02 |
| [#8590](https://github.com/ROCm/aiter/pull/8590) | [Config] MiniMax-M3 / M3.1 TP1: MXFP4 MoE prefill rows (128 ... | @Jasen2201 | draft | 2026-11-24 | 2026-12-02 |
| [#9056](https://github.com/ROCm/aiter/pull/9056) | [ROCm][Perf] Global hd512 decode attention on gfx942: XCD-aw... | @mpashkovskii | draft | 2026-12-02 | 2026-12-02 |
| [#9053](https://github.com/ROCm/aiter/pull/9053) | [FlyDSL] [gfx1250] 1x32 full-M: 3-rank K split; MiniMax-M3 D... | @XiaobingSuper | draft | 2026-12-02 | 2026-12-02 |
| [#8818](https://github.com/ROCm/aiter/pull/8818) | [HIP] [Bugfix] Never launch a split-K bf16 asm GEMM kernel o... | @demonsan | open | 2026-11-27 | 2026-12-02 |
| [#8506](https://github.com/ROCm/aiter/pull/8506) | [FlyDSL] gfx1250: Qwen3.8 decode fusions: route+psum for up ... | @minmengdie | open | 2026-11-23 | 2026-12-02 |
| [#8462](https://github.com/ROCm/aiter/pull/8462) | [FlyDSL] [Perf] gfx1250 NVFP4 sparse decode: plan-free launc... | @XiaobingSuper | draft | 2026-11-23 | 2026-12-02 |
| [#8592](https://github.com/ROCm/aiter/pull/8592) | [HIP] [JIT] [Perf] MiniMax-M3.1 TP1: add+RMSNorm with MXFP8/... | @Jasen2201 | draft | 2026-11-24 | 2026-12-02 |
| [#7890](https://github.com/ROCm/aiter/pull/7890) | [FlyDSL] Remove padding copies from gfx1201 attention | @pds-amd | open | 2026-11-12 | 2026-12-02 |
| [#8323](https://github.com/ROCm/aiter/pull/8323) | [Triton/Gluon] [Config] [Perf] gfx950: tune gemm_afp4wfp4_pr... | @amd-jrosas | open | 2026-11-19 | 2026-12-02 |
| [#9043](https://github.com/ROCm/aiter/pull/9043) | [HIP] gfx1201 Sage attention: hand-scheduled core kernel in ... | @Shan2L | draft | 2026-12-02 | 2026-12-02 |
| [#8602](https://github.com/ROCm/aiter/pull/8602) | [Config] MiniMax-M3.1 TP1: MXFP8 linear rows (8-wave, mxpsh ... | @Jasen2201 | draft | 2026-11-24 | 2026-12-02 |
| [#8834](https://github.com/ROCm/aiter/pull/8834) | [HIP] [OPUS] [JIT] [Bugfix] Fall back when a tuned row names... | @demonsan | open | 2026-11-27 | 2026-12-02 |
| [#5024](https://github.com/ROCm/aiter/pull/5024) | [HIP] [CK] [CI] Add MHA forward tuning scripts and kernel-in... | @huishi-hs | open | 2026-08-26 | 2026-12-02 |
| [#9038](https://github.com/ROCm/aiter/pull/9038) | kimi-k31 pd megamoe ep | @billishyahao | draft | 2026-12-02 | 2026-12-02 |
| [#9036](https://github.com/ROCm/aiter/pull/9036) | [ROCm][Perf] Integrate iter-05-mi350p-fmoe-tuned-rows into t... | @mpashkovskii | draft | 2026-12-02 | 2026-12-02 |
| [#8868](https://github.com/ROCm/aiter/pull/8868) | [FlyDSL] gfx11 paged attention (unified_attention form): pre... | @klin-amd | draft | 2026-11-27 | 2026-12-02 |
| [#5163](https://github.com/ROCm/aiter/pull/5163) | [gfx1250] feat(mega_moe): add operand init modes and b2b tim... | @arakowsk-amd | open | 2026-09-01 | 2026-12-02 |
| [#5211](https://github.com/ROCm/aiter/pull/5211) | [ASM] [HIP] fix(mla): mark bf16 mla_pfl prefill CSV/lookup a... | @amd-yashagar | open | 2026-09-02 | 2026-12-02 |
| [#5220](https://github.com/ROCm/aiter/pull/5220) | [HIP] pa_sparse_prefill: address out with its own strides | @kevin-mii | open | 2026-09-03 | 2026-12-02 |
| [#5278](https://github.com/ROCm/aiter/pull/5278) | [Config] Add gfx950 a8w8_blockscale tunings for GLM-5.3 shap... | @stefanskiasan | open | 2026-09-04 | 2026-12-02 |
| [#5887](https://github.com/ROCm/aiter/pull/5887) | [FlyDSL] [PA] Extend pa decode tile to support Qlen8 and SWA... | @sammysun0711 | open | 2026-09-27 | 2026-12-02 |
| [#6766](https://github.com/ROCm/aiter/pull/6766) | Add a routing-independence test for persistent fused_moe | @siliangchen-amd | open | 2026-10-21 | 2026-12-02 |
| [#7210](https://github.com/ROCm/aiter/pull/7210) | [Perf] Reduce fused MoE dispatcher keyword matching overhead | @xytpai | open | 2026-10-30 | 2026-12-02 |
| [#8000](https://github.com/ROCm/aiter/pull/8000) | [FlyDSL] [Perf] pa_decode: gfx950 MXFP4 KV — MTP, large grou... | @zhiding512 | open | 2026-11-16 | 2026-12-02 |
| [#8024](https://github.com/ROCm/aiter/pull/8024) | [FlyDSL][gfx950] Tune DSV4.1 MXFP8 Q-a+KV prefill at four M ... | @xytpai | open | 2026-11-16 | 2026-12-02 |
| [#8714](https://github.com/ROCm/aiter/pull/8714) | [HIP] [JIT] [Build] [gfx1201] FP8 per-token GEMM with a pres... | @Shan2L | open | 2026-11-25 | 2026-12-02 |
| [#8989](https://github.com/ROCm/aiter/pull/8989) | [FlyDSL] [MoE] MegaMoEV2 large_m: pre-reduce the combine per... | @ZhangLirong-amd | open | 2026-12-01 | 2026-12-02 |
| [#9007](https://github.com/ROCm/aiter/pull/9007) | [Triton/Gluon] [Bugfix] Mask padded heads in the RoPE 2c equ... | @thanhnx12 | open | 2026-12-01 | 2026-12-02 |
| [#9025](https://github.com/ROCm/aiter/pull/9025) | [ASM] [HIP] [Perf] Fuse output inverse RoPE + MXFP8 quant in... | @ahmed-bsod | open | 2026-12-01 | 2026-12-02 |
| [#8564](https://github.com/ROCm/aiter/pull/8564) | [ASM] [Bugfix] Scale softmax P before the FP8 cast in gfx942... | @alexioslyrakis-amd | open | 2026-11-24 | 2026-12-01 |
| [#9027](https://github.com/ROCm/aiter/pull/9027) | [Triton/Gluon] [MHA] bench_mha: time the backward with do_be... | @micmelesse | draft | 2026-12-01 | 2026-12-01 |
| [#8898](https://github.com/ROCm/aiter/pull/8898) | [ASM] [Bugfix] gemm_a4w4: opt-in batch-invariant mode | @josh-schell-amd | draft | 2026-11-29 | 2026-12-01 |
| [#9028](https://github.com/ROCm/aiter/pull/9028) | [FlyDSL] sparse_mla_fwd: route rope-free prefill to an 8-wav... | @hellozhuo-amd | draft | 2026-12-01 | 2026-12-01 |
| [#3854](https://github.com/ROCm/aiter/pull/3854) | Add conv2d implicit GEMM kernel (gfx942) | @chuanbowang2026 | open | 2026-06-22 | 2026-12-01 |
| [#8128](https://github.com/ROCm/aiter/pull/8128) | [Triton/Gluon] Migrate Conv2D/Conv3D benchmarks to rotating ... | @saeid-rostami | open | 2026-11-17 | 2026-12-01 |
| [#6919](https://github.com/ROCm/aiter/pull/6919) | [FlyDSL] [JIT] Add Mamba-2 SSD chunked scan for RDNA3 and RD... | @kashif | open | 2026-10-25 | 2026-12-01 |
| [#8711](https://github.com/ROCm/aiter/pull/8711) | [Config] [Perf] Tune gfx1250 Kimi K3 TP1 DSpark down at M192 | @ZLkanyo009 | open | 2026-11-25 | 2026-12-01 |
| [#6909](https://github.com/ROCm/aiter/pull/6909) | [ASM] [gfx942] Use AI-tuned FP8 blockscale GEMM code objects | @feifei14119 | open | 2026-10-25 | 2026-12-01 |
| [#8874](https://github.com/ROCm/aiter/pull/8874) | [JIT] Specify target arch to CK blob generator | @ipanfilo | open | 2026-11-27 | 2026-12-01 |
| [#6824](https://github.com/ROCm/aiter/pull/6824) | [OPUS] support 1x32 bmm bpreshuffle | @yzhou103 | open | 2026-10-22 | 2026-12-01 |
| [#9021](https://github.com/ROCm/aiter/pull/9021) | [Triton/Gluon] [Perf] gfx1250 unified attention: token-block... | @xiaohuguo2023 | draft | 2026-12-01 | 2026-12-01 |
| [#7300](https://github.com/ROCm/aiter/pull/7300) | [Config] feat(minimax-m3.1): add TP4 tuned gfx950 GEMM confi... | @kevin-mii | open | 2026-11-02 | 2026-12-01 |
| [#8513](https://github.com/ROCm/aiter/pull/8513) | [Triton/Gluon] Optimize GFX1250 MLA Decode | @farlukas | open | 2026-11-23 | 2026-12-01 |
| [#8392](https://github.com/ROCm/aiter/pull/8392) | [Misc] review-pr: Check new tuned workload input coverage | @samremes | open | 2026-11-20 | 2026-12-01 |
| [#8801](https://github.com/ROCm/aiter/pull/8801) | [HIP] [Fix] MHAv4: refuse pooled K scales in 64x64 MXFP8 Sol... | @nsakkine | open | 2026-11-27 | 2026-12-01 |
| [#8800](https://github.com/ROCm/aiter/pull/8800) | [Triton/Gluon] [Fix] Sol-Attn: back pooled E8M0 K scales wit... | @nsakkine | open | 2026-11-27 | 2026-12-01 |
| [#9005](https://github.com/ROCm/aiter/pull/9005) | [ROCm][Perf] gfx942 prefill launch configs for hd512/hd256 u... | @mpashkovskii | draft | 2026-12-01 | 2026-12-01 |
| [#8732](https://github.com/ROCm/aiter/pull/8732) | [FlyDSL] gfx11 flash attention: varlen forward and ViT qkv +... | @klin-amd | draft | 2026-11-26 | 2026-12-01 |
| [#8050](https://github.com/ROCm/aiter/pull/8050) | Waqahmed/silotiger 1364 base (Do not merge) | @waqahmed-amd-fi | draft | 2026-11-16 | 2026-12-01 |
| [#8009](https://github.com/ROCm/aiter/pull/8009) | [Triton/Gluon] KDA packed decode: fold gate projections on g... | @sumin-hong | open | 2026-11-16 | 2026-12-01 |
| [#6089](https://github.com/ROCm/aiter/pull/6089) | [Config] [Perf] [gfx950] Add Kimi-K3 BF16 decode GEMM config... | @xiaohuguo2023 | open | 2026-10-02 | 2026-12-01 |
| [#6111](https://github.com/ROCm/aiter/pull/6111) | [op_tests] test_gemm_a8w8_blockscale: --graph/--graph-replay... | @arakowsk-amd | open | 2026-10-02 | 2026-12-01 |
| [#8557](https://github.com/ROCm/aiter/pull/8557) | [Config] [Perf] Tune eight Kimi K3 TP1 dense E8M0 GEMM rows ... | @ZLkanyo009 | open | 2026-11-24 | 2026-12-01 |
| [#8705](https://github.com/ROCm/aiter/pull/8705) | [Config] [Perf] Tune gfx1250 Kimi K3 TP1 DSpark q_b at M192 | @ZLkanyo009 | open | 2026-11-25 | 2026-12-01 |
| [#8709](https://github.com/ROCm/aiter/pull/8709) | [Config] [Perf] Tune gfx1250 Kimi K3 TP1 DSpark o_proj at M9... | @ZLkanyo009 | open | 2026-11-25 | 2026-12-01 |
| [#8932](https://github.com/ROCm/aiter/pull/8932) | [Config] Tune gfx950 Kimi BF16 GEMM at M16384 | @whx-sjtu | open | 2026-11-30 | 2026-12-01 |
| [#6669](https://github.com/ROCm/aiter/pull/6669) | [FlyDSL] Add gfx11 (RDNA3 / RDNA3.5) flash attention forward | @klin-amd | open | 2026-10-19 | 2026-12-01 |
| [#8646](https://github.com/ROCm/aiter/pull/8646) | [HIP] [OPUS] [JIT] [Feature] MoE token permute/unpermute, fo... | @Fyzyukk | open | 2026-11-25 | 2026-12-01 |
| [#8810](https://github.com/ROCm/aiter/pull/8810) | [HIP] [Bugfix] mrope cache-quant: stop GPT-J cos/sin loads r... | @menglcai-amd | open | 2026-11-27 | 2026-12-01 |
| [#8822](https://github.com/ROCm/aiter/pull/8822) | [CI] [Misc] Log GEMM tuned-config misses once per N/K unless... | @demonsan | open | 2026-11-27 | 2026-12-01 |
| [#8825](https://github.com/ROCm/aiter/pull/8825) | [CK] [CI] [Feature] a4w4 blockscale tuner: add --libtype bac... | @demonsan | open | 2026-11-27 | 2026-12-01 |
| [#8833](https://github.com/ROCm/aiter/pull/8833) | [HIP] [Bugfix] gated RMSNorm FP8 per-token quant: reduce the... | @menglcai-amd | open | 2026-11-27 | 2026-12-01 |
| [#8842](https://github.com/ROCm/aiter/pull/8842) | [FlyDSL] Fix >2 GiB and >4 GiB KV cache addressing in gfx950... | @samremes | open | 2026-11-27 | 2026-12-01 |
| [#8865](https://github.com/ROCm/aiter/pull/8865) | [Test] Seed test_grouped_topk inputs in test_moeTopkSoftmax | @samremes | open | 2026-11-27 | 2026-12-01 |
| [#8762](https://github.com/ROCm/aiter/pull/8762) | [ASM] [HIP] [OPUS] [Feature] Add the Kimi-K3 gated MLA backw... | @JingPhil | draft | 2026-11-26 | 2026-12-01 |
| [#4519](https://github.com/ROCm/aiter/pull/4519) | [Triton] Fix gfx950 small-M AFP4WFP4 correctness | @LiuYinfeng01 | draft | 2026-08-03 | 2026-12-01 |
| [#6932](https://github.com/ROCm/aiter/pull/6932) | [Config] [Perf] Add DSV4 EP8 MXFP4 (a4w4) fused-MoE rows for... | @jbelofamd | open | 2026-10-26 | 2026-12-01 |
| [#7076](https://github.com/ROCm/aiter/pull/7076) | [HIP] [FlyDSL] [JIT] GDN K5 opt: fix tuner BV override; add ... | @yicyang | open | 2026-10-28 | 2026-12-01 |
| [#7108](https://github.com/ROCm/aiter/pull/7108) | [HIP] [Feature] Allow explicit Even activation-scale selecti... | @XinyuJiangCMU | open | 2026-10-28 | 2026-12-01 |
| [#7533](https://github.com/ROCm/aiter/pull/7533) | [Triton/Gluon] [Hardware] Enable batched and fused FP4 GEMMs... | @Ragua1 | open | 2026-11-05 | 2026-12-01 |
| [#7992](https://github.com/ROCm/aiter/pull/7992) | [gfx1250] Add gfx1250 ReplaySSM KDA verification | @Liang-jianhao97 | open | 2026-11-15 | 2026-12-01 |
| [#8955](https://github.com/ROCm/aiter/pull/8955) | [Backport] [JIT] [Bugfix] Add hipccl include path for libhip... | @amd-mcieslak | open | 2026-11-30 | 2026-11-30 |
| [#8948](https://github.com/ROCm/aiter/pull/8948) | [CI] PR self-review: read check runs past the first page | @AndreasKaratzas | draft | 2026-11-30 | 2026-11-30 |
| [#5148](https://github.com/ROCm/aiter/pull/5148) | [FlyDSL] Single-launch decode GEMM: in-kernel blockscale, ra... | @johannes-graner | draft | 2026-08-31 | 2026-11-30 |
| [#7830](https://github.com/ROCm/aiter/pull/7830) | [Triton] gemm_afp4wfp4: enable the software-emulated FP4 pat... | @klin-amd | draft | 2026-11-11 | 2026-11-30 |
| [#7343](https://github.com/ROCm/aiter/pull/7343) | [FlyDSL] [Perf] fn-resident mHC pre GEMM for gfx950 prefill | @anhminhnguyenhoang | draft | 2026-11-02 | 2026-11-30 |
| [#7024](https://github.com/ROCm/aiter/pull/7024) | [FlyDSL] [Feature] mega_moe_tp: Make the cross-rank wait tim... | @eppaneamd | open | 2026-10-27 | 2026-11-30 |
| [#7714](https://github.com/ROCm/aiter/pull/7714) | [FlyDSL] Add hc_seam: fused hyper-connection gated-residual ... | @johannes-graner | draft | 2026-11-10 | 2026-11-30 |
| [#7461](https://github.com/ROCm/aiter/pull/7461) | [Triton/Gluon] gfx942 MXFP4-KV sparse paged-attention decode | @akii96 | draft | 2026-11-04 | 2026-11-30 |
| [#8684](https://github.com/ROCm/aiter/pull/8684) | [ASM] [HIP] MHA v4: hd256 block-sparse and Sol-Attn on gfx95... | @nsakkine | open | 2026-11-25 | 2026-11-30 |
| [#7470](https://github.com/ROCm/aiter/pull/7470) | [Triton/Gluon] [Perf] Add optional gfx942 small-M MoE sorter | @LiuYinfeng01 | draft | 2026-11-04 | 2026-11-30 |
| [#8919](https://github.com/ROCm/aiter/pull/8919) | [Test] Config collision guard: check every runtime-registere... | @demonsan | draft | 2026-11-30 | 2026-11-30 |
| [#8379](https://github.com/ROCm/aiter/pull/8379) | [MoE] gfx942: fall back MXFP4 MoE activation to bf16 (no FP4... | @tnguyeng | draft | 2026-11-20 | 2026-11-30 |
| [#8742](https://github.com/ROCm/aiter/pull/8742) | [FlyDSL] MoE stage 1: rotate the SwiGLU output before the fu... | @jimmy-adams | open | 2026-11-26 | 2026-11-30 |
| [#8910](https://github.com/ROCm/aiter/pull/8910) | [FlyDSL] [Bugfix] pa_decode: order the first tile's V page-i... | @fsx950223 | open | 2026-11-30 | 2026-11-30 |
| [#6172](https://github.com/ROCm/aiter/pull/6172) | [ASM] [HIP] [JIT] [Hardware][MI300X] gfx942 asm GEMM with BF... | @jhartika-amd | open | 2026-10-06 | 2026-11-30 |
| [#8909](https://github.com/ROCm/aiter/pull/8909) | [Triton/Gluon] attn_res_gate gfx1250: chunked rows, prefetch... | @gbyu-amd | draft | 2026-11-30 | 2026-11-30 |
| [#5244](https://github.com/ROCm/aiter/pull/5244) | [FlyDSL] Dev/ubench gemm | @yadaish | open | 2026-09-03 | 2026-11-30 |
| [#5260](https://github.com/ROCm/aiter/pull/5260) | [FlyDSL] Add tuned BF16 GEMM configs for GLM-5.2 decode shap... | @nehaprakriya | open | 2026-09-03 | 2026-11-30 |
| [#5787](https://github.com/ROCm/aiter/pull/5787) | [HIP] Enable CK fmha LLC head grouping on RDNA (batch mode) | @qiangpan2 | open | 2026-09-23 | 2026-11-30 |
| [#6139](https://github.com/ROCm/aiter/pull/6139) | [ASM] [Bugfix] Scale gfx942 v3 FP8 FMHA probabilities before... | @akshatvishu | open | 2026-10-04 | 2026-11-30 |
| [#7422](https://github.com/ROCm/aiter/pull/7422) | [FlyDSL] Add opt-in geometry-only PA decode partition prepar... | @zhiding512 | open | 2026-11-04 | 2026-11-30 |
| [#8569](https://github.com/ROCm/aiter/pull/8569) | [FlyDSL] pa_decode: GPU grouping planner for cascade decode | @mpashkovskii | draft | 2026-11-24 | 2026-11-30 |
| [#8900](https://github.com/ROCm/aiter/pull/8900) | [CK] [Tune] [Bugfix] a4w4: whole CK N tiles only, CK rows il... | @demonsan | draft | 2026-11-30 | 2026-11-30 |
| [#8847](https://github.com/ROCm/aiter/pull/8847) | [ASM] [Bugfix] a4w4: skip f4gemm kernels wrong at a partial ... | @demonsan | draft | 2026-11-27 | 2026-11-30 |
| [#7633](https://github.com/ROCm/aiter/pull/7633) | [Config] [FlyDSL] MiniMax-M3.1 EP4/EP8 fused-MoE tuned rows ... | @ganyi1996ppo | draft | 2026-11-09 | 2026-11-29 |
| [#5141](https://github.com/ROCm/aiter/pull/5141) | [CK] [FlyDSL] FP8 block-scale B-preshuffle GEMM and tuned Qw... | @RElbers | open | 2026-08-31 | 2026-11-29 |
| [#3757](https://github.com/ROCm/aiter/pull/3757) | ASM support for AITERKER-112 | @JohnNikolay84 | open | 2026-06-16 | 2026-11-29 |
| [#3243](https://github.com/ROCm/aiter/pull/3243) | [FIX] fmha bwd test coverage | @JaxChen29 | open | 2026-05-18 | 2026-11-29 |
| [#8887](https://github.com/ROCm/aiter/pull/8887) | [Triton/Gluon] attn_res benchmark: separate timing and repor... | @yanxuer-999 | draft | 2026-11-29 | 2026-11-29 |
| [#7223](https://github.com/ROCm/aiter/pull/7223) | [FlyDSL] [Perf] Keep FP4 quantization K-splits before select... | @xytpai | open | 2026-10-30 | 2026-11-29 |
| [#7785](https://github.com/ROCm/aiter/pull/7785) | [Config] Add gfx950 BF16 GEMM tunings for Muse Spark | @zijiecode | open | 2026-11-11 | 2026-11-29 |
| [#7904](https://github.com/ROCm/aiter/pull/7904) | [FlyDSL] Prune gfx1250 TDM GEMM tuning search space | @xytpai | open | 2026-11-13 | 2026-11-29 |
| [#7929](https://github.com/ROCm/aiter/pull/7929) | [FlyDSL] Reduce gfx1250 TDM split-K synchronization overhead... | @xytpai | open | 2026-11-13 | 2026-11-29 |
| [#5301](https://github.com/ROCm/aiter/pull/5301) | [FlyDSL] [Kernel] gfx950 FP8 sparse MLA prefill and decode (... | @JohnQin-llm | open | 2026-09-07 | 2026-11-28 |
| [#6164](https://github.com/ROCm/aiter/pull/6164) | [FlyDSL] fp8_mqa_logits gfx942: add LDS-staged variant, use ... | @akii96 | open | 2026-10-06 | 2026-11-28 |
| [#7698](https://github.com/ROCm/aiter/pull/7698) | [HIP] [FlyDSL] conv3d gfx1250: fold small-C convs, FlyDSL pr... | @huizzhan | open | 2026-11-10 | 2026-11-28 |
| [#7840](https://github.com/ROCm/aiter/pull/7840) | fix: set _layout_ = "ms" on packed ctypes structs in mla_dec... | @anish-01 | open | 2026-11-11 | 2026-11-28 |
| [#7895](https://github.com/ROCm/aiter/pull/7895) | [FlyDSL] [Perf] Use transposed V loads in gfx1201 Flash Atte... | @zlf111 | open | 2026-11-12 | 2026-11-28 |
| [#6510](https://github.com/ROCm/aiter/pull/6510) | [Triton/Gluon] [GFX12] 8-wave-ping-pong mxfp8 GEMM | @k50112113 | draft | 2026-10-14 | 2026-11-27 |
| [#7677](https://github.com/ROCm/aiter/pull/7677) | [Triton/Gluon] [gfx1250] unified_attention 2D: bound gathere... | @vgokhale | open | 2026-11-09 | 2026-11-27 |
| [#7342](https://github.com/ROCm/aiter/pull/7342) | [Triton/Gluon] [CI] [DO NOT MERGE] : Migrating Triton tests ... | @pelumi1163 | open | 2026-11-02 | 2026-11-27 |
| [#8857](https://github.com/ROCm/aiter/pull/8857) | [Tune] [Bugfix] --run_config <tuned_csv> runs without the de... | @demonsan | draft | 2026-11-27 | 2026-11-27 |
| [#7658](https://github.com/ROCm/aiter/pull/7658) | [FlyDSL] [Bugfix] Reject gate/up-interleaved w1 on the a16w4... | @amd-mvarjoka | draft | 2026-11-09 | 2026-11-27 |
| [#8851](https://github.com/ROCm/aiter/pull/8851) | [FlyDSL] TP2 multi-relay (K=1..3) and TP4 sender-owned xGMI ... | @samremes | draft | 2026-11-27 | 2026-11-27 |
| [#8327](https://github.com/ROCm/aiter/pull/8327) | [FlyDSL] gfx950 paged FP8 MQA logits: write -inf past each M... | @amd-sriram | draft | 2026-11-19 | 2026-11-27 |
| [#6375](https://github.com/ROCm/aiter/pull/6375) | [ASM] Rebuild gfx950 fp8 block-scale fused-MoE 64x128, 64x25... | @samremes | open | 2026-10-10 | 2026-11-27 |
| [#8824](https://github.com/ROCm/aiter/pull/8824) | [Tune][MoE] gfx1250 grouped tuner: search both GEMMs' knobs,... | @gbyu-amd | draft | 2026-11-27 | 2026-11-27 |
| [#7623](https://github.com/ROCm/aiter/pull/7623) | [ASM] Fix MFMA operand race in gfx950 FP8 QH16 qseqlen4 v3 M... | @AndreasKaratzas | open | 2026-11-08 | 2026-12-03 |
| [#8465](https://github.com/ROCm/aiter/pull/8465) | [FlyDSL] [Perf] MiniMax-M3 prefill scorer and sparse attenti... | @ganyi1996ppo | draft | 2026-11-23 | 2026-11-27 |
| [#8717](https://github.com/ROCm/aiter/pull/8717) | [Triton/Gluon] bench_fused_indexed_gated_residual: time the ... | @Shan2L | open | 2026-11-26 | 2026-11-30 |
| [#5543](https://github.com/ROCm/aiter/pull/5543) | [FlyDSL] Add token-major layout option to GDN prefill h kern... | @johannes-graner | open | 2026-09-15 | 2026-11-27 |
| [#5767](https://github.com/ROCm/aiter/pull/5767) | [HIP] Mask partial vectors in sampling kernels | @UD-mmcminn | open | 2026-09-22 | 2026-11-27 |
| [#5801](https://github.com/ROCm/aiter/pull/5801) | [FlyDSL] Fix gfx1250 TDM grouped GEMM bias index missing in ... | @JadenMathias | open | 2026-09-23 | 2026-11-27 |
| [#5882](https://github.com/ROCm/aiter/pull/5882) | [FlyDSL] [MLA] DeepSeek-V4 fp8 MLA decode (v4 nm) in one Fly... | @AMD-yanfeiwang | open | 2026-09-27 | 2026-11-27 |
| [#6267](https://github.com/ROCm/aiter/pull/6267) | [FlyDSL] [Build] [GEMM] Add optional RDNA3 FlyDSL A8W8 backe... | @Yasei-no-otoko | open | 2026-10-08 | 2026-11-27 |
| [#6433](https://github.com/ROCm/aiter/pull/6433) | [Config] [Perf] Add gfx950 DSV4.1 Flash TP4 fused-shared-exp... | @kevin-mii | open | 2026-10-12 | 2026-11-27 |
| [#6861](https://github.com/ROCm/aiter/pull/6861) | [FlyDSL] [MoE] Add optional per_slot_output for fused_moe | @kliuae | open | 2026-10-23 | 2026-11-27 |
| [#7017](https://github.com/ROCm/aiter/pull/7017) | [FlyDSL] Add gfx942 FP4 paged MQA logits for decode and pref... | @akii96 | open | 2026-10-27 | 2026-11-27 |
| [#7119](https://github.com/ROCm/aiter/pull/7119) | [FlyDSL] Fix gfx1250 GEMM output offset overflow | @chandankumr | open | 2026-10-29 | 2026-11-27 |
| [#7206](https://github.com/ROCm/aiter/pull/7206) | [FlyDSL] feat(flydsl pa_decode): expose can_use_flydsl_pa_de... | @ZhiweiYan-96 | open | 2026-10-30 | 2026-11-27 |
| [#7269](https://github.com/ROCm/aiter/pull/7269) | [FlyDSL] Generalize gfx1250 BF16 wave query tiles | @zhiding512 | open | 2026-11-01 | 2026-11-27 |
| [#7319](https://github.com/ROCm/aiter/pull/7319) | [FlyDSL] Support independent output layouts in gfx1250 PA de... | @zhiding512 | open | 2026-11-02 | 2026-11-27 |
| [#7423](https://github.com/ROCm/aiter/pull/7423) | [FlyDSL] [PA] Avoid unused arrival counters and direct-outpu... | @zhiding512 | open | 2026-11-04 | 2026-11-27 |
| [#7447](https://github.com/ROCm/aiter/pull/7447) | [FlyDSL] Generalize gfx1250 FP8 PA to two and three query ti... | @zhiding512 | open | 2026-11-04 | 2026-11-27 |
| [#7548](https://github.com/ROCm/aiter/pull/7548) | [HIP] [FlyDSL] Port gfx1250 TDM HGEMM and source tuning spac... | @xytpai | open | 2026-11-06 | 2026-11-27 |
| [#7674](https://github.com/ROCm/aiter/pull/7674) | [FlyDSL] Add FP32 output to gfx950 skinny HGEMM | @xytpai | open | 2026-11-09 | 2026-11-27 |
| [#7805](https://github.com/ROCm/aiter/pull/7805) | [FlyDSL] [AOT] Assign into FakeTensor slices without reachin... | @zhiding512 | open | 2026-11-11 | 2026-11-27 |
| [#7839](https://github.com/ROCm/aiter/pull/7839) | [FlyDSL] [Fix] Preserve inverse route map for gfx1250 TP A-p... | @xytpai | open | 2026-11-11 | 2026-11-27 |
| [#6390](https://github.com/ROCm/aiter/pull/6390) | [HIP] [JIT] [Build] gfx1201: SageAttention forward (INT8 QK,... | @Shan2L | open | 2026-10-10 | 2026-11-26 |
| [#4539](https://github.com/ROCm/aiter/pull/4539) | [HIP] Cache the paged_attention_v1 launch plan to fix batch=... | @zjin-lcf | open | 2026-08-03 | 2026-11-26 |
| [#7605](https://github.com/ROCm/aiter/pull/7605) | [FlyDSL] [Bugfix] gfx1250 grouped MoE GEMM: store the output... | @hubertlu-tw | open | 2026-11-07 | 2026-11-26 |
| [#5556](https://github.com/ROCm/aiter/pull/5556) | [FlyDSL] [CI] gfx950 FP8 paged-prefill attention with asymme... | @sammysun0711 | open | 2026-09-15 | 2026-11-26 |
| [#8589](https://github.com/ROCm/aiter/pull/8589) | [HIP] [FlyDSL] [CI] [MoE] MXMOE GEMM1 _bf16q: round to bf16 ... | @Jasen2201 | draft | 2026-11-24 | 2026-12-02 |
| [#8591](https://github.com/ROCm/aiter/pull/8591) | [HIP] [JIT] MiniMax-M3.1 TP1: qknorm_v3, the q/k/index norm,... | @Jasen2201 | draft | 2026-11-24 | 2026-11-25 |
| [#8594](https://github.com/ROCm/aiter/pull/8594) | [HIP] [JIT] MiniMax-M3 TP1: token-tiled FP8 sparse prefill a... | @Jasen2201 | draft | 2026-11-24 | 2026-11-25 |
| [#8595](https://github.com/ROCm/aiter/pull/8595) | [HIP] [JIT] MiniMax-M3 TP1: fused FP8 index block scorer wit... | @Jasen2201 | draft | 2026-11-24 | 2026-11-25 |
| [#8700](https://github.com/ROCm/aiter/pull/8700) | [Perf][gfx942] Route MI300X/MI325X decode top-k to the FlyDS... | @xaguilar-amd | draft | 2026-11-25 | 2026-11-25 |
| [#8695](https://github.com/ROCm/aiter/pull/8695) | [FlyDSL] [Perf] gfx1250 decode MoE GEMM1: wave-level route, ... | @XiaobingSuper | draft | 2026-11-25 | 2026-11-25 |
| [#7879](https://github.com/ROCm/aiter/pull/7879) | [FlyDSL] [Bugfix] Support gfx950 GEMM operands of 4 GiB or m... | @amd-bartgips | draft | 2026-11-12 | 2026-11-25 |
| [#8468](https://github.com/ROCm/aiter/pull/8468) | Feat/ms ep32 opt | @Bernard-Liu | draft | 2026-11-23 | 2026-11-25 |
| [#8568](https://github.com/ROCm/aiter/pull/8568) | [FlyDSL] pa_decode: cascade (shared-prefix) decode attention... | @mpashkovskii | draft | 2026-11-24 | 2026-11-25 |
| [#8605](https://github.com/ROCm/aiter/pull/8605) | [RDNA] Port vLLM's ROCM_RDNA_ATTN attention kernels to aiter | @roberteg16 | draft | 2026-11-24 | 2026-11-25 |
| [#5910](https://github.com/ROCm/aiter/pull/5910) | [fix] Make dropout-free varlen attention inference CUDA-grap... | @lauri9 | open | 2026-09-28 | 2026-11-25 |
| [#8461](https://github.com/ROCm/aiter/pull/8461) | [FlyDSL] [Perf] gfx1250 MoE: router writes MXFP4 token rows,... | @XiaobingSuper | draft | 2026-11-23 | 2026-11-25 |
| [#8538](https://github.com/ROCm/aiter/pull/8538) | [Triton/Gluon] [gfx1250] KDA gating: take an FP16 or BF16 st... | @gbyu-amd | draft | 2026-11-24 | 2026-11-25 |
| [#8645](https://github.com/ROCm/aiter/pull/8645) | [Config] MiniMax-M3 router GEMM: fp32-accumulating 4096 and ... | @Jasen2201 | draft | 2026-11-25 | 2026-11-25 |
| [#8644](https://github.com/ROCm/aiter/pull/8644) | [HIP] [JIT] [Perf] MiniMax-M3 TP1 token-tiled sparse prefill... | @Jasen2201 | draft | 2026-11-25 | 2026-11-25 |
| [#8640](https://github.com/ROCm/aiter/pull/8640) | [HIP] [JIT] [Perf] [MoE] MiniMax-M3.1 TP1: 8-wave ragged-til... | @Jasen2201 | draft | 2026-11-25 | 2026-12-02 |
| [#8586](https://github.com/ROCm/aiter/pull/8586) | [FlyDSL] [gfx1250] Kimi-K3 TP1 decode: mxfp8_128 rows for ev... | @zejunchen-zejun | draft | 2026-11-24 | 2026-11-25 |
| [#4863](https://github.com/ROCm/aiter/pull/4863) | [ASM] [FlyDSL] [Kernel][Feature] Add Kimi-K3 AttnResidual sc... | @nehaprakriya | open | 2026-08-19 | 2026-11-25 |
| [#5955](https://github.com/ROCm/aiter/pull/5955) | [HIP] [JIT] Fuse six-way split-K reduction and q/KV RMSNorm | @heslami | open | 2026-09-29 | 2026-11-25 |
| [#4962](https://github.com/ROCm/aiter/pull/4962) | [CI] ci: add Kimi and MiniMax to ATOM DI matrix | @JiaoliangYu | open | 2026-08-24 | 2026-11-25 |
| [#6141](https://github.com/ROCm/aiter/pull/6141) | [CI] [gfx950] Execute pytest regressions in standard shards ... | @chandankumr | open | 2026-10-05 | 2026-11-25 |
| [#8415](https://github.com/ROCm/aiter/pull/8415) | [HIP] Fix pa_v1 workspace region offsets for MTP | @fsx950223 | draft | 2026-11-21 | 2026-11-25 |
| [#8601](https://github.com/ROCm/aiter/pull/8601) | [Config] [gfx1250] Kimi-K3 TP1 prefill: mxfp8_128 rows at M ... | @zejunchen-zejun | draft | 2026-11-24 | 2026-11-24 |
| [#8563](https://github.com/ROCm/aiter/pull/8563) | [HIP] [JIT] hipb_w4a16: tuned kernel table for known W4A16 l... | @roberteg16 | draft | 2026-11-24 | 2026-11-24 |
| [#8579](https://github.com/ROCm/aiter/pull/8579) | [Config] [FlyDSL] [gfx1250] Kimi-K3 TP1 decode mx128 rows (o... | @zejunchen-zejun | draft | 2026-11-24 | 2026-11-24 |
| [#6623](https://github.com/ROCm/aiter/pull/6623) | [Config][GEMM][gfx950] Qwen3.8-27B ViT BF16 GEMM shapes (tun... | @vorapolsiloai | draft | 2026-10-16 | 2026-11-24 |
| [#7117](https://github.com/ROCm/aiter/pull/7117) | [Triton/Gluon] [Config] a4w4: dispatch triton_preshuffle tun... | @vorapolsiloai | draft | 2026-10-28 | 2026-11-24 |
| [#7280](https://github.com/ROCm/aiter/pull/7280) | [Perf] mha: flash_attn_varlen_fp8_pertensor_func writes into... | @vorapolsiloai | draft | 2026-11-01 | 2026-11-24 |
| [#8191](https://github.com/ROCm/aiter/pull/8191) | [Config] [Perf] MiniMax-M3.1 TP2 MXFP8 GEMM: qkv_proj rows a... | @vorapolsiloai | draft | 2026-11-18 | 2026-11-24 |
| [#8192](https://github.com/ROCm/aiter/pull/8192) | [Config] [Perf] MiniMax-M3.1 TP2 MXFP4 MoE (E=128): use the ... | @vorapolsiloai | draft | 2026-11-18 | 2026-11-24 |
| [#8193](https://github.com/ROCm/aiter/pull/8193) | [ASM] [Perf] MXFP4 MoE stage 2: opt-in gfx950 flat/dense ker... | @vorapolsiloai | draft | 2026-11-18 | 2026-11-24 |
| [#8542](https://github.com/ROCm/aiter/pull/8542) | [FlyDSL] gfx1250 mha bwd: hdim 128 FlyDSL backward (opt-in) | @slippedJim | draft | 2026-11-24 | 2026-11-24 |
| [#8543](https://github.com/ROCm/aiter/pull/8543) | [Triton/Gluon] [gfx1250] ReplaySSM KDA: take an FP16 or BF16... | @gbyu-amd | draft | 2026-11-24 | 2026-11-24 |
| [#8408](https://github.com/ROCm/aiter/pull/8408) | [CK] [Bugfix] gemm_moe_tune: give FLAT asm candidates fused_... | @eppaneamd | draft | 2026-11-20 | 2026-11-24 |
| [#8536](https://github.com/ROCm/aiter/pull/8536) | [FlyDSL] [gfx1250-strict] Fix grouped FP4 MoE WMMA on A0 | @JiaoliangYu | draft | 2026-11-24 | 2026-11-24 |
| [#5268](https://github.com/ROCm/aiter/pull/5268) | feat(tune): record untuned shapes for every GEMM family, not... | @ThomasNing | open | 2026-09-03 | 2026-11-24 |
| [#5358](https://github.com/ROCm/aiter/pull/5358) | [HIP] [FlyDSL] [JIT] Add a6w4 preshuffle GEMM from FlyDSL | @amd-satre | open | 2026-09-08 | 2026-11-24 |
| [#5269](https://github.com/ROCm/aiter/pull/5269) | [HIP] [OPUS] [CI] fix(jit): baton liveness is undecidable fr... | @ThomasNing | open | 2026-09-03 | 2026-11-24 |
| [#5588](https://github.com/ROCm/aiter/pull/5588) | [FlyDSL] remove g2l for ep and accepts local_expert_hash as ... | @yadaish | open | 2026-09-16 | 2026-11-24 |
| [#5891](https://github.com/ROCm/aiter/pull/5891) | [HIP] [FlyDSL] [CI] [MoE]: Optimize MiMo MXFP4 EP8/EP16 on g... | @sammysun0711 | open | 2026-09-27 | 2026-11-24 |
| [#8477](https://github.com/ROCm/aiter/pull/8477) | [WIP] Add SiTU-and-mul backward for Kimi-K3/K3.1 | @xiangM99 | draft | 2026-11-23 | 2026-11-23 |
| [#8390](https://github.com/ROCm/aiter/pull/8390) | [Feature] Add whole-row MLA metadata range updates | @whx-sjtu | draft | 2026-11-20 | 2026-11-23 |
| [#5742](https://github.com/ROCm/aiter/pull/5742) | Guard unsupported layouts in unary operator dispatch | @UD-mmcminn | open | 2026-09-22 | 2026-11-23 |
| [#8453](https://github.com/ROCm/aiter/pull/8453) | [FlyDSL] [MegaMoE] Tune DeepSeek-V4.1-Flash EP8 at 49 expert... | @Fangzhou-Ai | draft | 2026-11-22 | 2026-11-22 |
| [#7081](https://github.com/ROCm/aiter/pull/7081) | [FlyDSL] Optimize gfx1250 PA partitions and packed attention | @fsx950223 | open | 2026-10-28 | 2026-11-22 |
| [#4741](https://github.com/ROCm/aiter/pull/4741) | [FlyDSL] [Build] Add gfx950 Kimi Delta Attention prefill ker... | @amd-wsung102 | open | 2026-08-13 | 2026-11-21 |
| [#6511](https://github.com/ROCm/aiter/pull/6511) | [CK] [FlyDSL] fix(fused_moe): make the MXFP4 MoE stage2 epil... | @Qubitium | open | 2026-10-14 | 2026-11-21 |
| [#8410](https://github.com/ROCm/aiter/pull/8410) | [CK] [Feature] gemm_moe_tune: tune the swiglu_limit asm 1-st... | @eppaneamd | draft | 2026-11-20 | 2026-11-20 |
| [#8409](https://github.com/ROCm/aiter/pull/8409) | [ASM] [HIP] [Kernel] swiglu_limit in gfx950 FP8-input ps_64x... | @eppaneamd | draft | 2026-11-20 | 2026-11-20 |
| [#8407](https://github.com/ROCm/aiter/pull/8407) | [ASM] [HIP] [Kernel] swiglu_limit in gfx950 FP8 asm 1-stage ... | @eppaneamd | draft | 2026-11-20 | 2026-11-20 |
| [#3962](https://github.com/ROCm/aiter/pull/3962) | [Triton/Gluon] [Kernel][Perf] split-K long-context decode fo... | @reger-men | open | 2026-06-26 | 2026-11-20 |
| [#3959](https://github.com/ROCm/aiter/pull/3959) | [Triton/Gluon] [Kernel] sliding-window decode over shuffled ... | @reger-men | open | 2026-06-26 | 2026-11-20 |
| [#8345](https://github.com/ROCm/aiter/pull/8345) | [Misc] tuned_gemm: log an untuned a16w16 shape once, not onc... | @ZhengGong-amd | draft | 2026-11-20 | 2026-11-20 |
| [#5513](https://github.com/ROCm/aiter/pull/5513) | [CI] Add Some vLLM lm_eval Nightly Tests | @micah-wil | open | 2026-09-14 | 2026-11-20 |
| [#8329](https://github.com/ROCm/aiter/pull/8329) | [FlyDSL] [Perf] GDN fused prefill: parallel prep + serial st... | @eppaneamd | draft | 2026-11-20 | 2026-11-20 |
| [#8328](https://github.com/ROCm/aiter/pull/8328) | [FlyDSL] [gfx950] Add opt-in vectorized prefill causal conv1... | @eppaneamd | draft | 2026-11-19 | 2026-11-19 |
| [#7909](https://github.com/ROCm/aiter/pull/7909) | [ASM] [HIP] fix(mla): use native MI350 Q32 kernel for BF16 Q... | @fangche123 | draft | 2026-11-13 | 2026-11-19 |
| [#5849](https://github.com/ROCm/aiter/pull/5849) | [Tuning] A family-agnostic race for large candidate fields (... | @amd-bartgips | draft | 2026-09-25 | 2026-11-19 |
| [#8256](https://github.com/ROCm/aiter/pull/8256) | Dev/dsv41 flash ep8 ep16 | @yadaish | draft | 2026-11-19 | 2026-11-19 |
| [#4566](https://github.com/ROCm/aiter/pull/4566) | fix(jit): isolate AITER extensions from HIP interposers | @JohnQin-llm | open | 2026-08-05 | 2026-11-19 |
| [#5524](https://github.com/ROCm/aiter/pull/5524) | Test ci:extended-test dispatch | @gyohuangxin | open | 2026-09-15 | 2026-11-19 |
| [#4616](https://github.com/ROCm/aiter/pull/4616) | [FlyDSL] MLA kernel flydsl bf16 | @ahmed-bsod | open | 2026-08-06 | 2026-11-19 |
| [#4998](https://github.com/ROCm/aiter/pull/4998) | [bugfix] Fix caching of dynamic FlyDSL stage2 tensors | @RolaoDenthu | open | 2026-08-25 | 2026-11-19 |
| [#5460](https://github.com/ROCm/aiter/pull/5460) | [FlyDSL] Store fp8 MoE stage2 output through 64-bit pointers | @jamesbowley | open | 2026-09-11 | 2026-11-19 |
| [#7035](https://github.com/ROCm/aiter/pull/7035) | [OPUS] [CI] [GEMM] Keep GLM-5.3 indexer prefills consistent ... | @Qubitium | open | 2026-10-27 | 2026-11-19 |
| [#6969](https://github.com/ROCm/aiter/pull/6969) | Feat/proxy model gfx1250 1023 | @kkHuang-amd | draft | 2026-10-26 | 2026-11-19 |
| [#8243](https://github.com/ROCm/aiter/pull/8243) | [Triton/Gluon] [GFX12] UA3D Tunning | @k50112113 | draft | 2026-11-18 | 2026-11-18 |
| [#8132](https://github.com/ROCm/aiter/pull/8132) | [Triton/Gluon] unified_attention decode bf16 query over fp8 ... | @amd-mghanimi | draft | 2026-11-17 | 2026-11-18 |
| [#5525](https://github.com/ROCm/aiter/pull/5525) | [FlyDSL] gfx950 FP8 paged DSA indexer score-plus-local-TopK | @samremes | draft | 2026-09-15 | 2026-11-18 |
| [#8212](https://github.com/ROCm/aiter/pull/8212) | [Test] Check fp8 GEMM against a derived per-element and aggr... | @KHassanQazi | draft | 2026-11-18 | 2026-11-18 |
| [#8206](https://github.com/ROCm/aiter/pull/8206) | Add embedded sorting moe kernel for conc128 | @antsaukk | draft | 2026-11-18 | 2026-11-18 |
| [#8174](https://github.com/ROCm/aiter/pull/8174) | [MoE] Add fused_moe(stage2_fp8=True): per-call FP8 stage-2 r... | @eppaneamd | draft | 2026-11-18 | 2026-11-18 |
| [#7946](https://github.com/ROCm/aiter/pull/7946) | [gfx1250] [Perf] FP8 varlen ASM prefill: split the keys of a... | @gbyu-amd | draft | 2026-11-13 | 2026-11-18 |
| [#7207](https://github.com/ROCm/aiter/pull/7207) | [Build] [Misc] Add create-pr skill for review-ready aiter PR... | @fsx950223 | open | 2026-10-30 | 2026-11-18 |
| [#8130](https://github.com/ROCm/aiter/pull/8130) | [Triton/Gluon] [gfx1250] Unified attention 2D prefill: fixed... | @michael604work | draft | 2026-11-17 | 2026-11-17 |
| [#8129](https://github.com/ROCm/aiter/pull/8129) | [Triton/Gluon] [gfx1250] Unified attention 2D: K/V TDM ring ... | @michael604work | draft | 2026-11-17 | 2026-11-17 |
| [#8120](https://github.com/ROCm/aiter/pull/8120) | [Triton/Gluon] [Perf] GDN prefill: Do not specialize kernels... | @eppaneamd | draft | 2026-11-17 | 2026-11-17 |
| [#8065](https://github.com/ROCm/aiter/pull/8065) | [Gluon] KDA: batch-invariant decode (kda_bi_decode) | @indianspeedster | draft | 2026-11-16 | 2026-11-17 |
| [#8113](https://github.com/ROCm/aiter/pull/8113) | [Gluon] Attention: batch-invariant sparse MLA forward (spars... | @indianspeedster | draft | 2026-11-17 | 2026-11-17 |
| [#8112](https://github.com/ROCm/aiter/pull/8112) | [Triton/Gluon] Attention: batch-invariant DSA indexer (dsa_i... | @indianspeedster | draft | 2026-11-17 | 2026-11-17 |
| [#4884](https://github.com/ROCm/aiter/pull/4884) | [Triton/Gluon] [FlyDSL] Fused K5 + K6 gfx942 kernel for line... | @vpietila-amd | open | 2026-08-20 | 2026-11-17 |
| [#6714](https://github.com/ROCm/aiter/pull/6714) | [Triton/Gluon] Avoid attn_fwd recompiles for new varlen max ... | @umarkovi-amd | draft | 2026-10-20 | 2026-11-17 |
| [#5563](https://github.com/ROCm/aiter/pull/5563) | [JIT] Undefine __HIP_NO_HALF_{OPERATORS,CONVERSIONS}__ in CO... | @MohitAMD | open | 2026-09-15 | 2026-11-17 |
| [#7216](https://github.com/ROCm/aiter/pull/7216) | [Docs] Persist FlyDSL kernel caches across containers | @xytpai | open | 2026-10-30 | 2026-11-17 |
| [#7251](https://github.com/ROCm/aiter/pull/7251) | [FlyDSL] [Fix] Honor omitted valid-route counts in EP routin... | @xytpai | open | 2026-10-31 | 2026-11-17 |
| [#7252](https://github.com/ROCm/aiter/pull/7252) | [FlyDSL] [Perf] Reduce scan barriers in gfx1250 fused TP rou... | @xytpai | open | 2026-10-31 | 2026-11-17 |
| [#8063](https://github.com/ROCm/aiter/pull/8063) | [Gluon] KDA: batch-invariant chunk forward (kda_bi) | @indianspeedster | draft | 2026-11-16 | 2026-11-17 |
| [#7823](https://github.com/ROCm/aiter/pull/7823) | [Triton/Gluon] [gfx950] Fix LDS WAR race in single-warp fp8_... | @akii96 | draft | 2026-11-11 | 2026-11-16 |
| [#7894](https://github.com/ROCm/aiter/pull/7894) | [OPUS] [Bugfix] Refuse A16W16 operands of 4 GiB or more on k... | @amd-bartgips | draft | 2026-11-12 | 2026-11-16 |
| [#7884](https://github.com/ROCm/aiter/pull/7884) | [Bugfix] Apply scale_a and scale_b in BF16 tgemm.mm instead ... | @amd-bartgips | draft | 2026-11-12 | 2026-11-16 |
| [#8025](https://github.com/ROCm/aiter/pull/8025) | [Config] Add gfx950 MXFP4 GEMM tuning candidates for FLUX.3 ... | @jackyhkust | draft | 2026-11-16 | 2026-11-16 |
| [#8004](https://github.com/ROCm/aiter/pull/8004) | Give an empty MLA decode work item no weight in mla_reduce_v... | @whx-sjtu | draft | 2026-11-16 | 2026-11-16 |
| [#8005](https://github.com/ROCm/aiter/pull/8005) | Measure a strided tensor's span in the MoE output overlap ch... | @whx-sjtu | draft | 2026-11-16 | 2026-11-16 |
| [#5706](https://github.com/ROCm/aiter/pull/5706) | [tuning] Add DSv4 EP16 a4w4 fused-MoE tables and MXFP4 auxil... | @JiaoliangYu | draft | 2026-09-20 | 2026-11-16 |
| [#7808](https://github.com/ROCm/aiter/pull/7808) | custom all-reduce: MXFP8 mode for fused AR + RMSNorm + per-g... | @zhuyuhua-v | draft | 2026-11-11 | 2026-11-16 |
| [#4581](https://github.com/ROCm/aiter/pull/4581) | [Bug] Make blockscale split-K deterministic | @maeehart | open | 2026-08-05 | 2026-11-16 |
| [#8012](https://github.com/ROCm/aiter/pull/8012) | [HIP] gfx1250: INT4 / INT8-coded Lamport two-shot all-reduce... | @gbyu-amd | draft | 2026-11-16 | 2026-11-16 |
| [#8015](https://github.com/ROCm/aiter/pull/8015) | [HIP] gfx1250: Lamport inbox on the torch.symm_mem transport... | @gbyu-amd | draft | 2026-11-16 | 2026-11-16 |
| [#4371](https://github.com/ROCm/aiter/pull/4371) | [FlyDSL] Implement FlyDSL version of fused_qk_norm_mrope_3d_... | @amd-meskelin | open | 2026-07-24 | 2026-11-16 |
| [#7996](https://github.com/ROCm/aiter/pull/7996) | [FlyDSL] Causal conv1d prefill: accept strided one-element i... | @eppaneamd | draft | 2026-11-15 | 2026-11-15 |
| [#4810](https://github.com/ROCm/aiter/pull/4810) | [FlyDSL] registering ops in pytorch | @mohbasit | open | 2026-08-17 | 2026-11-14 |
| [#4905](https://github.com/ROCm/aiter/pull/4905) | [FlyDSL] [Build] Use upstream parallel scheduler for AOT bui... | @zhiding512 | open | 2026-08-21 | 2026-11-14 |
| [#4999](https://github.com/ROCm/aiter/pull/4999) | [Triton/Gluon] Fix AMDGCN codegen abort in fp8_mqa_logits pa... | @kzjeef | open | 2026-08-25 | 2026-11-14 |
| [#7064](https://github.com/ROCm/aiter/pull/7064) | [HIP] Optimize gfx1250 no-quant RMSNorm dispatch for wave32 | @xytpai | open | 2026-10-28 | 2026-11-14 |
| [#7146](https://github.com/ROCm/aiter/pull/7146) | [FlyDSL] Dev/yadai prefill clean | @yadaish | open | 2026-10-29 | 2026-11-14 |
| [#7954](https://github.com/ROCm/aiter/pull/7954) | Route the a2a_gemm_fused v1 contract with a pure-torch SP4 r... | @demonsan | draft | 2026-11-14 | 2026-11-14 |
| [#7953](https://github.com/ROCm/aiter/pull/7953) | [Triton/Gluon] [gfx1250] IOD-local KV cache and LM head plac... | @vgokhale | draft | 2026-11-14 | 2026-11-14 |
| [#7951](https://github.com/ROCm/aiter/pull/7951) | gfx1250: HIP kernel for the KDA ReplaySSM decode / verify st... | @gbyu-amd | draft | 2026-11-13 | 2026-11-13 |
| [#7950](https://github.com/ROCm/aiter/pull/7950) | [FlyDSL] MoE reduce: drop padded (negative topk id) slots | @cpersson-amd | draft | 2026-11-13 | 2026-11-13 |
| [#7932](https://github.com/ROCm/aiter/pull/7932) | [Tuning] Add MiMo V2.6 A8W8 prefill configs for gfx950 | @pbkowalski | draft | 2026-11-13 | 2026-11-13 |
| [#7914](https://github.com/ROCm/aiter/pull/7914) | [HIP] [gfx1250] MLA reduce: run kn_mla_reduce_v1_wide on wav... | @gbyu-amd | draft | 2026-11-13 | 2026-11-13 |
| [#6894](https://github.com/ROCm/aiter/pull/6894) | [FlyDSL] [Perf] gfx1250 grouped MoE: route small TP batches ... | @ahmed-bsod | open | 2026-10-23 | 2026-11-13 |
| [#7899](https://github.com/ROCm/aiter/pull/7899) | [Triton/Gluon] sparse_mla_dsv4_train: chunked backward with ... | @wangye805 | draft | 2026-11-12 | 2026-11-12 |
| [#7898](https://github.com/ROCm/aiter/pull/7898) | [Triton/Gluon] [gfx942] sparse_mla_dsv4_train: retune the fo... | @wangye805 | draft | 2026-11-12 | 2026-11-12 |
| [#7887](https://github.com/ROCm/aiter/pull/7887) | [Triton/Gluon] [Config] [Perf] Retune gfx1250 96-CU Gluon bf... | @mqhc2020 | draft | 2026-11-12 | 2026-11-12 |
| [#7377](https://github.com/ROCm/aiter/pull/7377) | Qsa index scorer/stage2 | @demonsan | draft | 2026-11-03 | 2026-11-12 |
| [#5855](https://github.com/ROCm/aiter/pull/5855) | [MORI] Multi-node + MORI_V2 | @k50112113 | open | 2026-09-25 | 2026-11-12 |
| [#6955](https://github.com/ROCm/aiter/pull/6955) | [Triton/Gluon] Take sparse MLA's native fp8 dtype from get_f... | @jin-amd | draft | 2026-10-26 | 2026-11-11 |
| [#7835](https://github.com/ROCm/aiter/pull/7835) | [Feature] gfx1250 MLA: MXFP4 packed KV cache formats (writer... | @ppalanga | draft | 2026-11-11 | 2026-11-11 |
| [#7834](https://github.com/ROCm/aiter/pull/7834) | [Bugfix] gfx1250 MLA decode: fix the NVFP4 KV cache's PV tok... | @ppalanga | draft | 2026-11-11 | 2026-11-11 |
| [#7795](https://github.com/ROCm/aiter/pull/7795) | [FlyDSL] Cache gfx1250 decode MoE gather routes within each ... | @xytpai | draft | 2026-11-11 | 2026-11-11 |
| [#7810](https://github.com/ROCm/aiter/pull/7810) | [Comm] Prefetch gfx1250 TP4 PullQ4 peer loads; M3 prefill-se... | @xytpai | draft | 2026-11-11 | 2026-11-11 |
| [#7806](https://github.com/ROCm/aiter/pull/7806) | fused_moe: take a caller presort on moe_sorting-layout pipel... | @zhuyuhua-v | draft | 2026-11-11 | 2026-11-11 |
| [#4864](https://github.com/ROCm/aiter/pull/4864) | [ASM] [FlyDSL] perf(flydsl): tuned BF16 TN GEMM for Kimi-K3 ... | @nehaprakriya | open | 2026-08-19 | 2026-11-11 |
| [#6812](https://github.com/ROCm/aiter/pull/6812) | [CI] Include tests/ directory in test sharding | @okakarpa | open | 2026-10-22 | 2026-11-11 |
| [#7766](https://github.com/ROCm/aiter/pull/7766) | [Triton/Gluon] [gfx1250] unified_attention 3D: causal-mask o... | @michael604work | draft | 2026-11-10 | 2026-11-10 |
| [#7761](https://github.com/ROCm/aiter/pull/7761) | [FlyDSL] Fuse a two-norm residual boundary into INT4 QuickRe... | @amd-mghanimi | draft | 2026-11-10 | 2026-11-10 |
| [#7749](https://github.com/ROCm/aiter/pull/7749) | [Triton/Gluon] [Config] [gfx950] unified_attention: 128-CU s... | @mpashkovskii | draft | 2026-11-10 | 2026-11-10 |
| [#7732](https://github.com/ROCm/aiter/pull/7732) | [Triton][MoE] Add a16w16 Triton stages to the fused_moe 2-st... | @amd-mghanimi | draft | 2026-11-10 | 2026-11-10 |
| [#7722](https://github.com/ROCm/aiter/pull/7722) | [Triton/Gluon] [GFX12] MLA decode: partitioned-LDS kernel fo... | @Dewei-Wang-sh | draft | 2026-11-10 | 2026-11-10 |
| [#7693](https://github.com/ROCm/aiter/pull/7693) | [FlyDSL] Add static-ring BF16 projection GEMM for gfx950 | @xytpai | draft | 2026-11-10 | 2026-11-10 |
| [#7322](https://github.com/ROCm/aiter/pull/7322) | [Build] Ci/test marker classification | @gyohuangxin | draft | 2026-11-02 | 2026-11-10 |
| [#7678](https://github.com/ROCm/aiter/pull/7678) | [Triton/Gluon] [gfx1250] fused_qk_norm_mrope_cache: A8K4V8 c... | @vgokhale | draft | 2026-11-09 | 2026-11-09 |
| [#7618](https://github.com/ROCm/aiter/pull/7618) | [FlyDSL] Optimize gfx1250 MiniMax-M3 paged attention and pla... | @zhiding512 | draft | 2026-11-08 | 2026-11-09 |
| [#4647](https://github.com/ROCm/aiter/pull/4647) | [FlyDSL] [MoE]: reuse stage-1(gate up) scratch buffer across... | @xiaohuguo2023 | open | 2026-08-09 | 2026-11-08 |
| [#7368](https://github.com/ROCm/aiter/pull/7368) | Decouple MoE public names from backends (#7150 batch 1) | @zufayu | draft | 2026-11-03 | 2026-11-07 |
| [#7454](https://github.com/ROCm/aiter/pull/7454) | [Triton/Gluon] Allow pa_decode_gluon query length 8 | @amd-mghanimi | draft | 2026-11-04 | 2026-11-06 |
| [#7537](https://github.com/ROCm/aiter/pull/7537) | [FlyDSL] FP4 row-group MQA logits: opt-in |s| epilogue and 1... | @AMD-yanfeiwang | draft | 2026-11-06 | 2026-11-06 |
| [#6482](https://github.com/ROCm/aiter/pull/6482) | [Tune] Make pretune fail on tuner errors and rebuild every i... | @a-canadasruiz | draft | 2026-10-13 | 2026-11-06 |
| [#6532](https://github.com/ROCm/aiter/pull/6532) | [Tune] Report online fmoe tune failures and share one tune p... | @a-canadasruiz | draft | 2026-10-14 | 2026-11-06 |
| [#5058](https://github.com/ROCm/aiter/pull/5058) | [FlyDSL] [ROCm] Keep untuned SiLU A4W4 on native CK | @andyluo7 | open | 2026-08-27 | 2026-11-06 |
| [#7471](https://github.com/ROCm/aiter/pull/7471) | [Triton] fp8_mqa_logits: add a deterministic option | @aarnetalman | draft | 2026-11-04 | 2026-11-06 |
| [#7304](https://github.com/ROCm/aiter/pull/7304) | [CI] Rebalance slow op tests across shards | @zufayu | draft | 2026-11-02 | 2026-11-06 |
| [#6526](https://github.com/ROCm/aiter/pull/6526) | [FlyDSL] [gfx1250] [MoE] Copy each prequantized a1 row once ... | @lalala-sh | open | 2026-10-14 | 2026-11-05 |
| [#6305](https://github.com/ROCm/aiter/pull/6305) | [Test] Time with cuda.Event when the torch build has no Kine... | @zufayu | draft | 2026-10-09 | 2026-11-05 |
| [#7478](https://github.com/ROCm/aiter/pull/7478) | [Config] Add Gemma-4-E4B bf16 GEMM configs for gfx950 (MI350... | @mpashkovskii | draft | 2026-11-04 | 2026-11-04 |
| [#4365](https://github.com/ROCm/aiter/pull/4365) | [Bugfix][MLA] Gate gfx942 native qh64 fp8 decode to page_siz... | @MohitAMD | open | 2026-07-24 | 2026-11-04 |
| [#7448](https://github.com/ROCm/aiter/pull/7448) | [Triton/Gluon] [Config] [gfx950] unified_attention: bf16 hea... | @mpashkovskii | draft | 2026-11-04 | 2026-11-04 |
| [#7180](https://github.com/ROCm/aiter/pull/7180) | [CI] Cache compiled objects across builds with ccache (2h16m... | @zufayu | draft | 2026-10-30 | 2026-11-04 |
| [#6598](https://github.com/ROCm/aiter/pull/6598) | [FlyDSL] [MoE] Fix stage-1 grid leaving padded intermediate ... | @micah-wil | open | 2026-10-15 | 2026-11-04 |
| [#7419](https://github.com/ROCm/aiter/pull/7419) | [FlyDSL] [gfx1250] Fix a K-split race in the fused EP psum-q... | @k50112113 | draft | 2026-11-03 | 2026-11-03 |
| [#5751](https://github.com/ROCm/aiter/pull/5751) | [FlyDSL] Add gfx950 FHMoE tuner in fhmoe_tune.py | @a-canadasruiz | draft | 2026-09-22 | 2026-11-03 |
| [#7386](https://github.com/ROCm/aiter/pull/7386) | [Bugfix] Allow gfx942 FlyDSL a16w4 and a16wi4 MoE tuning | @amd-oshkarav | draft | 2026-11-03 | 2026-11-03 |
| [#4023](https://github.com/ROCm/aiter/pull/4023) | feat(prezero): fuse split-K GEMM output zeroing into the pre... | @ColorsWind | open | 2026-06-30 | 2026-11-03 |
| [#7380](https://github.com/ROCm/aiter/pull/7380) | [Triton] gfx950 unified attention: do not specialize on num_... | @vorapolsiloai | draft | 2026-11-03 | 2026-11-03 |
| [#5120](https://github.com/ROCm/aiter/pull/5120) | [HIP] Guard MLA decode output dtype before kernel launch | @tanth47 | open | 2026-08-30 | 2026-11-03 |
| [#7084](https://github.com/ROCm/aiter/pull/7084) | [Triton/Gluon] [Perf] [KDA] Optimize the gfx950 FlashKDA pre... | @waqahmed-amd-fi | draft | 2026-10-28 | 2026-11-02 |
| [#7114](https://github.com/ROCm/aiter/pull/7114) | [HIP] [Perf] fn-resident mHC pre GEMM and bf16 hi/lo split f... | @anhminhnguyenhoang | draft | 2026-10-28 | 2026-11-02 |
| [#7199](https://github.com/ROCm/aiter/pull/7199) | perf(flydsl pa_decode): let the head-256 FP8 pipe take three... | @ZhiweiYan-96 | draft | 2026-10-30 | 2026-11-02 |
| [#7286](https://github.com/ROCm/aiter/pull/7286) | Fail the MXMOE shape on a fatal GPU error in pruned and full... | @Bernard-Liu | draft | 2026-11-02 | 2026-11-02 |
| [#7285](https://github.com/ROCm/aiter/pull/7285) | Validate the timed output in ordinary MXMOE coupled search | @Bernard-Liu | draft | 2026-11-02 | 2026-11-02 |
| [#7284](https://github.com/ROCm/aiter/pull/7284) | [FlyDSL] [MoE] Support expert parallel for MXMOE a4w4 GEMM1 ... | @Bernard-Liu | draft | 2026-11-02 | 2026-11-02 |
| [#4872](https://github.com/ROCm/aiter/pull/4872) | [HIP] fix(mla): fold fp8 qlen 2 onto the qseqlen-4 kernel on... | @JohnQin-llm | open | 2026-08-20 | 2026-11-02 |
| [#5297](https://github.com/ROCm/aiter/pull/5297) | [HIP] [Bugfix] asm_mla: route ctypes entrypoint failures thr... | @wjabbour | open | 2026-09-06 | 2026-11-02 |
| [#7275](https://github.com/ROCm/aiter/pull/7275) | [FlyDSL] [Perf] Use wave32 ballots for small persistent expe... | @xytpai | draft | 2026-11-01 | 2026-11-01 |
| [#7268](https://github.com/ROCm/aiter/pull/7268) | [Triton] ep_sort_routing: grid size at run time, no compile ... | @Boss2002n | draft | 2026-11-01 | 2026-11-01 |
| [#7266](https://github.com/ROCm/aiter/pull/7266) | [Triton] ep_sort_routing: barrier before the last-CTA ticket... | @Boss2002n | draft | 2026-11-01 | 2026-11-01 |
| [#7267](https://github.com/ROCm/aiter/pull/7267) | [Triton/Gluon] [gfx1250] a4w4 MoE configs for Qwen3.5-35B-A3... | @Boss2002n | draft | 2026-11-01 | 2026-11-01 |
| [#4072](https://github.com/ROCm/aiter/pull/4072) | [FlyDSL] [Bugfix] Grouped MoE build should respect GPU_ARCHS | @simondanielsson | open | 2026-07-03 | 2026-11-01 |
| [#4219](https://github.com/ROCm/aiter/pull/4219) | support test csv | @yadaish | open | 2026-07-13 | 2026-11-01 |
| [#4378](https://github.com/ROCm/aiter/pull/4378) | [CI] [MLA] Deterministic single-split decode option for repr... | @MohitAMD | open | 2026-07-24 | 2026-11-01 |
| [#4848](https://github.com/ROCm/aiter/pull/4848) | [FlyDSL] [MoE] Address expert weights past 4 GB in the MoE G... | @dianzhan0124 | open | 2026-08-19 | 2026-11-01 |
| [#5450](https://github.com/ROCm/aiter/pull/5450) | [FlyDSL] [CI] [Bugfix] Rebase large MoE expert weights | @xudonlyu | open | 2026-09-11 | 2026-11-01 |
| [#5559](https://github.com/ROCm/aiter/pull/5559) | [Bugfix][MLA] Fix reduce_partial_map over-allocation when ma... | @xiaohuguo2023 | open | 2026-09-15 | 2026-11-01 |
| [#5752](https://github.com/ROCm/aiter/pull/5752) | [FlyDSL] [gfx1250] Optimize A4W4 MoE prefill with A preshuff... | @yanguahe | open | 2026-09-22 | 2026-11-01 |
| [#5779](https://github.com/ROCm/aiter/pull/5779) | [HIP] [JIT] Remove unintended CK dependency from plain top-k | @UD-mmcminn | open | 2026-09-23 | 2026-11-01 |
| [#5884](https://github.com/ROCm/aiter/pull/5884) | [FlyDSL] Respect GPU_ARCHS for Grouped MoE AOT builds | @chandankumr | open | 2026-09-27 | 2026-11-01 |
| [#6047](https://github.com/ROCm/aiter/pull/6047) | [FlyDSL] MiniMax-M3 fused sparse-layer decode | @akii96 | draft | 2026-10-01 | 2026-11-01 |
| [#7259](https://github.com/ROCm/aiter/pull/7259) | [Config] [Perf] [gfx950] MiniMax-M3 MoE tuned rows: TP2 a4w4... | @vorapolsiloai | draft | 2026-10-31 | 2026-10-31 |
| [#6054](https://github.com/ROCm/aiter/pull/6054) | fix: diverge on active chunks in topk decode | @simondanielsson | draft | 2026-10-01 | 2026-10-31 |
| [#7242](https://github.com/ROCm/aiter/pull/7242) | [Triton/Gluon] [gfx950] Read DeepSeek-V4.1 KV records in spa... | @JohnQin-llm | draft | 2026-10-31 | 2026-10-31 |
| [#6483](https://github.com/ROCm/aiter/pull/6483) | [FlyDSL] Add gfx950 SonicMoE forward and backward | @jayzlee147 | open | 2026-10-13 | 2026-10-31 |
| [#6064](https://github.com/ROCm/aiter/pull/6064) | [FlyDSL] [Perf] Add exact-M4 native MXFP4 GLM MoE pipeline | @heslami | open | 2026-10-01 | 2026-10-31 |
| [#6065](https://github.com/ROCm/aiter/pull/6065) | [FlyDSL] [Perf] Add exact-M8 native MXFP4 GLM MoE route merg... | @heslami | open | 2026-10-01 | 2026-10-31 |
| [#6113](https://github.com/ROCm/aiter/pull/6113) | [FlyDSL] Fix force-reduce Stage-2 dispatch | @chandankumr | open | 2026-10-03 | 2026-10-31 |
| [#6136](https://github.com/ROCm/aiter/pull/6136) | [FlyDSL] Optimize gfx1250 A4W4 MoE prefill with fused GEMM1 ... | @yanguahe | open | 2026-10-04 | 2026-10-31 |
| [#6170](https://github.com/ROCm/aiter/pull/6170) | [FlyDSL] [MoE] Fix a race in the async stage-1 LDS pipeline;... | @jiaweche | open | 2026-10-06 | 2026-10-31 |
| [#6342](https://github.com/ROCm/aiter/pull/6342) | [FlyDSL] fix: handle float strings in _as_int for CSV config... | @srinivamd | open | 2026-10-09 | 2026-10-31 |
| [#6020](https://github.com/ROCm/aiter/pull/6020) | [FlyDSL] Add a GFX11 wave32 FlashAttention variant for gfx11... | @weimin023 | draft | 2026-09-30 | 2026-10-30 |
| [#7195](https://github.com/ROCm/aiter/pull/7195) | [DO NOT MERGE] [CI] Add a manual gfx1201 DevLab Dispatch smo... | @keerthana-bidar | draft | 2026-10-30 | 2026-10-30 |
| [#6248](https://github.com/ROCm/aiter/pull/6248) | [WIP] [HIP] [FlyDSL] [CI] Feat/topk select tuner | @MHYangAMD | open | 2026-10-08 | 2026-10-30 |
| [#7165](https://github.com/ROCm/aiter/pull/7165) | [CI] Select aiter op_tests from the PR diff (dry run) | @zufayu | draft | 2026-10-29 | 2026-10-29 |
| [#3583](https://github.com/ROCm/aiter/pull/3583) | [feat] FP8 (DeepSeek-V4 layout) sparse paged prefill attenti... | @carlushuang | open | 2026-06-07 | 2026-10-28 |
| [#5561](https://github.com/ROCm/aiter/pull/5561) | [Bugfix] Drain FlyDSL stage-1 LDS-DMA loads before the tile ... | @kevin-mii | draft | 2026-09-15 | 2026-10-28 |
| [#6786](https://github.com/ROCm/aiter/pull/6786) | [HIP] [Feature] a8w8 blockscale asm: out_zeroed skips the sp... | @kevin-mii | draft | 2026-10-21 | 2026-10-28 |
| [#4327](https://github.com/ROCm/aiter/pull/4327) | [HIP] [MLA v4 nm] Drop kv_last_page_lens from ABI + self-con... | @amd-ruitang3 | open | 2026-07-21 | 2026-10-27 |
| [#4923](https://github.com/ROCm/aiter/pull/4923) | [Docs] : fix MI300A gfx target in attention docs (gfx942, no... | @zjin-lcf | open | 2026-08-23 | 2026-10-27 |
| [#6971](https://github.com/ROCm/aiter/pull/6971) | [MLA] Return a valid LSE from single-split BF16 QH64/QH128 d... | @maeehart | draft | 2026-10-26 | 2026-10-26 |
| [#6613](https://github.com/ROCm/aiter/pull/6613) | [Triton][MHA] Proposal: Triton harness tunes MHA tiles for t... | @amd-bartgips | draft | 2026-10-16 | 2026-10-26 |
| [#4713](https://github.com/ROCm/aiter/pull/4713) | [mla] fp8: don't KeyError on unlisted folded query widths in... | @xiaohuguo2023 | open | 2026-08-12 | 2026-10-26 |
| [#6759](https://github.com/ROCm/aiter/pull/6759) | [Triton/Gluon] Retune gfx950 Triton ops that regressed with ... | @yanxuer-999 | draft | 2026-10-21 | 2026-10-25 |
| [#6882](https://github.com/ROCm/aiter/pull/6882) | [CI] Upgrade shared PyTorch images to ROCm 10.1 and PyTorch ... | @rkayaith | draft | 2026-10-23 | 2026-10-23 |
| [#2912](https://github.com/ROCm/aiter/pull/2912) | [Triton/Gluon] rmsnorm gluon kernel created for gfx1250 | @amd-jrosas | open | 2026-04-24 | 2026-10-23 |
| [#3200](https://github.com/ROCm/aiter/pull/3200) | hsa/codegen: guard pd.set_option for unsupported pandas vers... | @tenpercent | open | 2026-05-14 | 2026-10-22 |
| [#5384](https://github.com/ROCm/aiter/pull/5384) | [Triton/Gluon] Move gluon mla_gluon kernel into _gluon_kerne... | @vgokhale | draft | 2026-09-09 | 2026-10-22 |
| [#6698](https://github.com/ROCm/aiter/pull/6698) | add bmm apf8wfp8 gemm and inverse rope quant kernel | @ahmed-bsod | draft | 2026-10-20 | 2026-10-20 |
| [#6052](https://github.com/ROCm/aiter/pull/6052) | [FlyDSL] [CI] MegaMoE: stage1_fused/stage2_fused switches, m... | @yanboshao | draft | 2026-10-01 | 2026-10-20 |
| [#6628](https://github.com/ROCm/aiter/pull/6628) | Optimize mxfp4 gfx1250 gluon | @azaidy | draft | 2026-10-16 | 2026-10-19 |
| [#5532](https://github.com/ROCm/aiter/pull/5532) | Add --fused-expert option to 2stage moe tests | @JohnNikolay84 | draft | 2026-09-15 | 2026-10-18 |
| [#5654](https://github.com/ROCm/aiter/pull/5654) | [ASM] Fix gfx950 GQA16 FP8 paged attention short-tail NaNs | @fangche123 | draft | 2026-09-18 | 2026-10-16 |
| [#6555](https://github.com/ROCm/aiter/pull/6555) | Satya/tuning rel to default | @Boss2002n | draft | 2026-10-15 | 2026-10-15 |
| [#6553](https://github.com/ROCm/aiter/pull/6553) | Satya/tuning preempt local best | @Boss2002n | draft | 2026-10-15 | 2026-10-15 |
| [#6554](https://github.com/ROCm/aiter/pull/6554) | satya/tuning_search_space | @Boss2002n | draft | 2026-10-15 | 2026-10-15 |
| [#5347](https://github.com/ROCm/aiter/pull/5347) | [Feature] Add manifest-driven static-page batch prefill disp... | @vstakhov-amd | draft | 2026-09-08 | 2026-10-14 |
| [#6292](https://github.com/ROCm/aiter/pull/6292) | [ASM] [HIP] [JIT] gfx1201: Sol sparse attention for MiniMax-... | @Shan2L | draft | 2026-10-08 | 2026-10-14 |
| [#5692](https://github.com/ROCm/aiter/pull/5692) | [Triton/Gluon] [ASM] [HIP] Chefang/fix pa gqa16 short tail p... | @fangche123 | draft | 2026-09-20 | 2026-10-14 |
| [#5900](https://github.com/ROCm/aiter/pull/5900) | [ASM] [HIP] [JIT] [Feature] Add gfx1201 SageAttention operat... | @Shan2L | draft | 2026-09-28 | 2026-10-14 |
| [#6066](https://github.com/ROCm/aiter/pull/6066) | gfx1201: MiniMax-H3 multi-GPU (Ulysses SP2/4/8) ops | @Shan2L | draft | 2026-10-01 | 2026-10-14 |
| [#6311](https://github.com/ROCm/aiter/pull/6311) | [Perf][gfx1250] Add  ubench for atlas runner | @JiaoliangYu | draft | 2026-10-09 | 2026-10-13 |
| [#6434](https://github.com/ROCm/aiter/pull/6434) | [Triton/Gluon] PA decode: split PS work on whole partitions,... | @jiaqiang-dot-liu | draft | 2026-10-12 | 2026-10-12 |
| [#6330](https://github.com/ROCm/aiter/pull/6330) | [FlyDSL] A4W4 compact MoE: MXFP4 prefill MoE for gfx950 (Min... | @akii96 | draft | 2026-10-09 | 2026-10-10 |
| [#5745](https://github.com/ROCm/aiter/pull/5745) | [HIP] Guard GroupNorm vectorization at channel boundaries | @UD-mmcminn | open | 2026-09-22 | 2026-10-10 |
| [#4641](https://github.com/ROCm/aiter/pull/4641) | [FlyDSL] Add SwiGLU activation to moe_gemm_2stage stage1 ker... | @akii96 | draft | 2026-08-08 | 2026-10-10 |
| [#6186](https://github.com/ROCm/aiter/pull/6186) | testintel: add missing test for kernel (created by lixzhang) | @jiagaoxiang | draft | 2026-10-06 | 2026-10-09 |
| [#6155](https://github.com/ROCm/aiter/pull/6155) | [Triton/Gluon] [Do Not Merge] add multimodal prefix support ... | @amd-xavierwang | draft | 2026-10-05 | 2026-10-09 |
| [#6314](https://github.com/ROCm/aiter/pull/6314) | [FlyDSL] gfx942 a16w4: route SwiGLU through the kernel that ... | @msaffari-amd | draft | 2026-10-09 | 2026-10-09 |
| [#5773](https://github.com/ROCm/aiter/pull/5773) | [SMI] Add opt-in summary plots and raw-sample timelines | @arakowsk-amd | open | 2026-09-22 | 2026-10-09 |
| [#5445](https://github.com/ROCm/aiter/pull/5445) | [Test] Sweep the per-row top-k kernels across M, N and top_k | @zufayu | draft | 2026-09-11 | 2026-10-08 |
| [#2277](https://github.com/ROCm/aiter/pull/2277) | [Triton MoE] Add optimized Gluon kernel for AMD CDNA3 with K... | @jwu10003 | open | 2026-03-14 | 2026-10-07 |
| [#2483](https://github.com/ROCm/aiter/pull/2483) | [ROCM] Add support with Infinity Cache (LLC) awareness for p... | @tianwyan | open | 2026-03-26 | 2026-10-07 |
| [#2610](https://github.com/ROCm/aiter/pull/2610) | [TRITON] Fix pa_decode_gluon temporary_output dtype contract... | @zhenhantech | open | 2026-04-03 | 2026-10-07 |
| [#2790](https://github.com/ROCm/aiter/pull/2790) | fix(pa_mqa_logits): handle ChunkQ > heads-per-GPU for high t... | @jatseng-ai | open | 2026-04-19 | 2026-10-07 |
| [#2865](https://github.com/ROCm/aiter/pull/2865) | Add qwen3.5 397b mxfp4 fmoe tuning | @mqhc2020 | open | 2026-04-22 | 2026-10-07 |
| [#2891](https://github.com/ROCm/aiter/pull/2891) | [Bug] Default value of ChunkQ in deepgemm could lead to divi... | @qli88 | draft | 2026-04-24 | 2026-10-07 |
| [#2919](https://github.com/ROCm/aiter/pull/2919) | Add paged_attention_ragged_nhd | @apinge | draft | 2026-04-27 | 2026-10-07 |
| [#3079](https://github.com/ROCm/aiter/pull/3079) | Add fused inv_rope + FP8 block-scaled quantization kernel fo... | @bobofang11235 | open | 2026-05-08 | 2026-10-07 |
| [#3355](https://github.com/ROCm/aiter/pull/3355) | [gluon gemm_afp4wfp4] Fix data access pattern to remove redu... | @Arech8 | open | 2026-05-26 | 2026-10-07 |
| [#3556](https://github.com/ROCm/aiter/pull/3556) | Fix e8m0 conversion to fp32 | @Arech8 | open | 2026-06-05 | 2026-10-07 |
| [#3600](https://github.com/ROCm/aiter/pull/3600) | Update flydsl to 0.2.0.dev20260608+c957349 | @xudoyuan | open | 2026-06-08 | 2026-10-07 |
| [#3706](https://github.com/ROCm/aiter/pull/3706) | [fix](pa): add prebuild for pa_ps | @PerryZhang01 | open | 2026-06-13 | 2026-10-07 |
| [#3763](https://github.com/ROCm/aiter/pull/3763) | Update flydsl to 0.2.2.dev658 | @xudoyuan | open | 2026-06-17 | 2026-10-07 |
| [#3766](https://github.com/ROCm/aiter/pull/3766) | Fix batched_gemm_a16wfp4 split-K garbage output / OOB for sm... | @srinivamd | open | 2026-06-17 | 2026-10-07 |
| [#4061](https://github.com/ROCm/aiter/pull/4061) | docs(csrc): condense verbose comments (comments-only, no cod... | @carlushuang | draft | 2026-07-02 | 2026-10-07 |
| [#4062](https://github.com/ROCm/aiter/pull/4062) | docs(python): condense verbose comments (comments-only, no c... | @carlushuang | draft | 2026-07-02 | 2026-10-07 |
| [#4127](https://github.com/ROCm/aiter/pull/4127) | Add Opus PA decode skeleton with self-contained sp3 MFMA ker... | @fangche123 | draft | 2026-07-08 | 2026-10-07 |
| [#4180](https://github.com/ROCm/aiter/pull/4180) | feat(gfx950): config-gated BLOCK_Q fp8_mqa_logits for DSA in... | @YukioZzz | open | 2026-07-10 | 2026-10-07 |
| [#4182](https://github.com/ROCm/aiter/pull/4182) | CI: add SGLang DSV4Pro FP8 1P1D workflow | @gyohuangxin | draft | 2026-07-10 | 2026-10-07 |
| [#4238](https://github.com/ROCm/aiter/pull/4238) | fix gemm a16w8/a8w8 scale regression | @yanxuer-999 | draft | 2026-07-14 | 2026-10-07 |
| [#4255](https://github.com/ROCm/aiter/pull/4255) | fix(triton): support paged MQA logits on gfx1201 | @liminfei-amd | open | 2026-07-16 | 2026-10-07 |
| [#4292](https://github.com/ROCm/aiter/pull/4292) | [Bugfix][Triton] Quantize zero SageAttention V channels with... | @morluto | open | 2026-07-19 | 2026-10-07 |
| [#4385](https://github.com/ROCm/aiter/pull/4385) | [Bugfix][Triton] Avoid RDNA4 unified attention LDS overflow | @hogeheer499-commits | open | 2026-07-25 | 2026-10-07 |
| [#4466](https://github.com/ROCm/aiter/pull/4466) | [NO MERGE] Add gfx942 FWD split kv | @ipanfilo | draft | 2026-07-30 | 2026-10-07 |
| [#4535](https://github.com/ROCm/aiter/pull/4535) | [Bugfix][Kernel][Hardware][AMD] Add gfx1201 RDNA4 architectu... | @lowbob84 | open | 2026-08-03 | 2026-10-07 |
| [#4582](https://github.com/ROCm/aiter/pull/4582) | [Triton/Gluon] [MLA][gfx942] Add CDNA3 decode kernel | @maeehart | open | 2026-08-05 | 2026-10-07 |
| [#4637](https://github.com/ROCm/aiter/pull/4637) | fix(quant): use saturating RNE for scaled int8 casts | @skyguan92 | open | 2026-08-07 | 2026-10-07 |
| [#4640](https://github.com/ROCm/aiter/pull/4640) | feat(triton): enable gfx1100 MXFP4 MoE | @skyguan92 | open | 2026-08-08 | 2026-10-07 |
| [#4648](https://github.com/ROCm/aiter/pull/4648) | [Triton][Hardware] Add gfx1100 A8W8 tuning config | @01xjw | open | 2026-08-10 | 2026-10-07 |
| [#4663](https://github.com/ROCm/aiter/pull/4663) | [tune] DSv4 bf16: add gfx950 LM-head GEMM configs (N=129280,... | @jiacao-amd | draft | 2026-08-10 | 2026-10-07 |
| [#4681](https://github.com/ROCm/aiter/pull/4681) | [gluon][mla][gfx950] add M-pack MTP regime (bh16mpack) | @yanxuer-999 | draft | 2026-08-11 | 2026-10-07 |
| [#4686](https://github.com/ROCm/aiter/pull/4686) | [cpp_itfs] Harden the C++ JIT loader: no shell, validated pa... | @fjankovi | draft | 2026-08-11 | 2026-10-07 |
| [#4689](https://github.com/ROCm/aiter/pull/4689) | [triton][gemm] gemm_a16wfp4: mask the b_scales load when EVE... | @lijinpei-amd | open | 2026-08-11 | 2026-10-07 |
| [#4698](https://github.com/ROCm/aiter/pull/4698) | [Triton/Gluon] [GDN] Accept token-major w/u/g in opt-VK pref... | @JohnQin-llm | open | 2026-08-12 | 2026-10-07 |
| [#4739](https://github.com/ROCm/aiter/pull/4739) | [Misc] Harden AITER_ASM_DIR code-object loading | @fjankovi | draft | 2026-08-13 | 2026-10-07 |
| [#4758](https://github.com/ROCm/aiter/pull/4758) | [Gluon][MLA] Deeper async-copy pipeline in the bh16 stage-1 ... | @amd-ethany | open | 2026-08-14 | 2026-10-07 |
| [#4762](https://github.com/ROCm/aiter/pull/4762) | feat(moe): consume prepared stage1 activation scales | @JohnQin-llm | open | 2026-08-14 | 2026-10-07 |
| [#4771](https://github.com/ROCm/aiter/pull/4771) | [Triton][FMHA] Fused paged-prefill kernel for page_size=1, h... | @amd-ethany | open | 2026-08-15 | 2026-10-07 |
| [#4775](https://github.com/ROCm/aiter/pull/4775) | [Attention] Expose paged MQA SplitKV override | @AMD-yanfeiwang | draft | 2026-08-15 | 2026-10-07 |
| [#4778](https://github.com/ROCm/aiter/pull/4778) | [gfx1100] Enable RDNA3 in arch allow-list + Triton GEMM A8W8... | @okone1995 | open | 2026-08-15 | 2026-10-07 |
| [#4802](https://github.com/ROCm/aiter/pull/4802) | Refactor bench_mha to use -o as boolean flag | @AlexeySachkov | open | 2026-08-17 | 2026-10-07 |
| [#4812](https://github.com/ROCm/aiter/pull/4812) | Fix gfx1250 (NPS2, DPX mode) custom all-reduce input publica... | @hubertlu-tw | draft | 2026-08-17 | 2026-10-07 |
| [#4845](https://github.com/ROCm/aiter/pull/4845) | [HIP] Support mixed-dtype inputs in biased grouped top-k | @BadrBasowid | open | 2026-08-19 | 2026-10-07 |
| [#4881](https://github.com/ROCm/aiter/pull/4881) | [CI] ci: add DCO signoff check | @gyohuangxin | draft | 2026-08-20 | 2026-10-07 |
| [#4993](https://github.com/ROCm/aiter/pull/4993) | [Triton/Gluon] Fix PR#4562 and PR#4470 for GPT-OSS-120b on g... | @sogalin | open | 2026-08-25 | 2026-10-07 |
| [#5122](https://github.com/ROCm/aiter/pull/5122) | [HIP] topk: fuse the DSA page-table transform into a coopera... | @xiaobochen-amd | open | 2026-08-30 | 2026-10-07 |
| [#5126](https://github.com/ROCm/aiter/pull/5126) | [FlyDSL] Keep FP4 prefill modules alive across async dispatc... | @AMD-yanfeiwang | open | 2026-08-30 | 2026-10-07 |
| [#5208](https://github.com/ROCm/aiter/pull/5208) | DO NOT MERGE: test extended CI dispatch flow | @gyohuangxin | open | 2026-09-02 | 2026-10-07 |
| [#5290](https://github.com/ROCm/aiter/pull/5290) | [HIP] Fix rmsnorm_quant cross-row reads and writes for rows ... | @rk9595 | open | 2026-09-05 | 2026-10-07 |
| [#5597](https://github.com/ROCm/aiter/pull/5597) | [CI] docs: refresh onboarding and enforce source-backed refe... | @sunway513 | open | 2026-09-16 | 2026-10-07 |
| [#5645](https://github.com/ROCm/aiter/pull/5645) | [CI] Remove stale `rocm/vllm-dev:nightly` image | @micah-wil | open | 2026-09-17 | 2026-10-07 |
| [#5701](https://github.com/ROCm/aiter/pull/5701) | [Config] [GFX1250][Moe] ep8 tuned config setup | @Zzz9990 | open | 2026-09-20 | 2026-10-07 |
| [#6194](https://github.com/ROCm/aiter/pull/6194) | [AMD] AgentX draft slot 3 | @chien-an-chen | draft | 2026-10-07 | 2026-10-07 |
| [#6193](https://github.com/ROCm/aiter/pull/6193) | [AMD] AgentX draft slot 2 | @chien-an-chen | draft | 2026-10-07 | 2026-10-07 |
| [#6192](https://github.com/ROCm/aiter/pull/6192) | [AMD] AgentX draft slot 1 | @chien-an-chen | draft | 2026-10-07 | 2026-10-07 |
| [#5719](https://github.com/ROCm/aiter/pull/5719) | [HIP] [JIT] [Build] Add GLM-5.3-Flash IQ2R 2-bit MoE support | @ssharma4-amd | draft | 2026-09-21 | 2026-10-06 |
| [#6112](https://github.com/ROCm/aiter/pull/6112) | [MLA gluon] Optional kv_len_hint to pick the bh16 KV split b... | @chien-an-chen | draft | 2026-10-02 | 2026-10-03 |
| [#6086](https://github.com/ROCm/aiter/pull/6086) | [cktile BF16-MXFP4 MOE][bug] Fix wrong output with `model_di... | @fxmarty-amd | draft | 2026-10-02 | 2026-10-02 |
| [#5920](https://github.com/ROCm/aiter/pull/5920) | [Perf] Add SPLIT_UNMASKED_LOOP=true to fp8 Gemma4 prefill un... | @simondanielsson | draft | 2026-09-28 | 2026-10-02 |
| [#6029](https://github.com/ROCm/aiter/pull/6029) | [Triton][CK][DSv4] wq_b / wo_b fp8 blockscale GEMMs (N=8192 ... | @AMD-yanfeiwang | draft | 2026-10-01 | 2026-10-01 |
| [#6005](https://github.com/ROCm/aiter/pull/6005) | [FlyDSL] HGEMM: keep the C shuffle in fp32 for fp32 output; ... | @AMD-yanfeiwang | draft | 2026-09-30 | 2026-09-30 |
| [#6004](https://github.com/ROCm/aiter/pull/6004) | [Triton][DSv4] wqkv_a fp8 blockscale GEMM (N=2048, K=7168): ... | @AMD-yanfeiwang | draft | 2026-09-30 | 2026-09-30 |
| [#5983](https://github.com/ROCm/aiter/pull/5983) | [Triton/Gluon] [Config] Fix gfx950 FP8 preshuffle shared-mem... | @whx-sjtu | draft | 2026-09-30 | 2026-09-30 |
| [#5950](https://github.com/ROCm/aiter/pull/5950) | [DO NOT MERGE] Add GPU ASan CI | @leo-automation | draft | 2026-09-29 | 2026-09-29 |
| [#5924](https://github.com/ROCm/aiter/pull/5924) | [HIP] [Bugfix] Guard gfx942 BF16 MLA KV address span | @BANANASJIM | draft | 2026-09-29 | 2026-09-29 |
| [#5727](https://github.com/ROCm/aiter/pull/5727) | [WIP] Add MoonEP prefill and decode planning policies | @JiaoliangYu | draft | 2026-09-21 | 2026-09-28 |
| [#5707](https://github.com/ROCm/aiter/pull/5707) | [FlyDSL][gfx950] Optimize FP4 MQA prefill and decode | @jiacao-amd | draft | 2026-09-20 | 2026-09-24 |
| [#5756](https://github.com/ROCm/aiter/pull/5756) | [Config] Restore accurate Kimi-K3 A4W4 FMoE decode tiles | @amd-mghanimi | draft | 2026-09-22 | 2026-09-22 |
| [#5625](https://github.com/ROCm/aiter/pull/5625) | [Config] [tuning] Add DSv4 a4w4 fused-MoE tuning tables for ... | @JiaoliangYu | draft | 2026-09-17 | 2026-09-19 |
| [#5068](https://github.com/ROCm/aiter/pull/5068) | Add gfx1250 a8w8 mxscale BMM scaffold with preshuffled B. | @yzhou103 | draft | 2026-08-28 | 2026-09-17 |
| [#5455](https://github.com/ROCm/aiter/pull/5455) | .agent_loop: orchestration layer driving review-pr and valid... | @demonsan | draft | 2026-09-11 | 2026-09-17 |
| [#5604](https://github.com/ROCm/aiter/pull/5604) | [HIP] [ROCm] Observe P2P AR flags with SYSTEM scope and spli... | @maeehart | draft | 2026-09-16 | 2026-09-16 |
| [#5495](https://github.com/ROCm/aiter/pull/5495) | [HIP] [FlyDSL] [JIT] [gfx950] Integrate layout-dynamic MXFP8... | @xytpai | draft | 2026-09-14 | 2026-09-16 |
| [#5236](https://github.com/ROCm/aiter/pull/5236) | [Kernel] [Perf] Fold an optional bias into the A6W6 MXFP6 GE... | @jasainio | draft | 2026-09-03 | 2026-09-16 |
| [#5487](https://github.com/ROCm/aiter/pull/5487) | [FlyDSL] K3 latent FHMoE prototype (eager decode path) | @xiaohuguo2023 | draft | 2026-09-13 | 2026-09-15 |
| [#5514](https://github.com/ROCm/aiter/pull/5514) | Mxfp4 glm53 tunning | @JohnNikolay84 | draft | 2026-09-14 | 2026-09-14 |
| [#5498](https://github.com/ROCm/aiter/pull/5498) | [Enhancement] adjust quickreduce max block for mi355X | @haoyangli0109 | draft | 2026-09-14 | 2026-09-14 |
| [#5368](https://github.com/ROCm/aiter/pull/5368) | [Draft][Config] Update Kimi K3 a8w4 MOE TP8 tuned config for... | @jamesbowley | draft | 2026-09-09 | 2026-09-14 |
| [#5435](https://github.com/ROCm/aiter/pull/5435) | Dev/yadai a4w4 bench | @yadaish | draft | 2026-09-11 | 2026-09-11 |
| [#5415](https://github.com/ROCm/aiter/pull/5415) | Tune gfx942 BF16 sliding-window unified-attention decode | @tantara | draft | 2026-09-10 | 2026-09-10 |
| [#5389](https://github.com/ROCm/aiter/pull/5389) | [FlyDSL] [gfx950] Ragged MXFP4 grouped GEMM and wgrad | @indianspeedster | draft | 2026-09-09 | 2026-09-10 |
| [#5348](https://github.com/ROCm/aiter/pull/5348) | [FlyDSL] Add FP8 LiteTopK prefill operator | @AMD-yanfeiwang | draft | 2026-09-08 | 2026-09-09 |
| [#5309](https://github.com/ROCm/aiter/pull/5309) | [FlyDSL] Add FP4 LiteTopK prefill operator | @AMD-yanfeiwang | draft | 2026-09-07 | 2026-09-09 |
| [#5362](https://github.com/ROCm/aiter/pull/5362) | [FlyDSL] Add gfx950 split Softmax and FP32 split-K BF16 GEMM | @sunway513 | draft | 2026-09-08 | 2026-09-08 |
| [#5361](https://github.com/ROCm/aiter/pull/5361) | [uBench] Add MI355X gfx950 dense-operator benchmarks | @sunway513 | draft | 2026-09-08 | 2026-09-08 |
| [#5179](https://github.com/ROCm/aiter/pull/5179) | [Flydsl] standalone FlyDSL K6 output kernel | @huizzhan | draft | 2026-09-01 | 2026-09-07 |
| [#5282](https://github.com/ROCm/aiter/pull/5282) | [FlyDSL][DSv4] Prototype FP4 MQA streaming TopK | @AMD-yanfeiwang | draft | 2026-09-05 | 2026-09-06 |
| [#5200](https://github.com/ROCm/aiter/pull/5200) | [Triton/Gluon] Pa decode config json | @yanxuer-999 | draft | 2026-09-02 | 2026-09-02 |
| [#5199](https://github.com/ROCm/aiter/pull/5199) | [WIP][Feat][Hip]: Enable and optimize wave32 for chunk_gated... | @stevenshenyj | draft | 2026-09-02 | 2026-09-02 |
| [#5077](https://github.com/ROCm/aiter/pull/5077) | Revert "[TRITON][GLUON] Prefill MQA Logits kernel tuning for... | @zhuyuhua-v | draft | 2026-08-28 | 2026-09-01 |
| [#5167](https://github.com/ROCm/aiter/pull/5167) | [Kernel] Add gfx950 DSV4 FlyDSL sparse-MLA prefill | @jiacao-amd | draft | 2026-09-01 | 2026-09-01 |
| [#5127](https://github.com/ROCm/aiter/pull/5127) | Fix/opus jit catalog sync | @jamesETsmith | draft | 2026-08-30 | 2026-08-31 |
| [#5117](https://github.com/ROCm/aiter/pull/5117) | [Kernel] [Perf] MXFP6 non-temporal-store GEMM variants and F... | @jasainio | draft | 2026-08-30 | 2026-08-30 |
| [#4992](https://github.com/ROCm/aiter/pull/4992) | [FlyDSL] gfx950 hd=72 varlen FMHA for Qwen3-VL prefill | @msaffari-amd | draft | 2026-08-25 | 2026-08-27 |
| [#4981](https://github.com/ROCm/aiter/pull/4981) | [FlyDSL] mega all gather merge stage1 | @Bernard-Liu | draft | 2026-08-25 | 2026-08-25 |
| [#8945](https://github.com/ROCm/aiter/pull/8945) | [CI] [MoE] [Bugfix] CK-Tile split-k stage 1: trim only up's ... | @amd-bishwoadhikari | merged | 2026-11-30 | 2026-12-13 |
| [#9602](https://github.com/ROCm/aiter/pull/9602) | [ASM] gfx942 sparse FMHA v4: take the border-mask position f... | @jcaraban | merged | 2026-12-11 | 2026-12-13 |
| [#6705](https://github.com/ROCm/aiter/pull/6705) | [Triton/Gluon] [JIT] Fix imports under AITER_TRITON_ONLY=1: ... | @MHYangAMD | merged | 2026-10-20 | 2026-12-13 |
| [#9426](https://github.com/ROCm/aiter/pull/9426) | [FlyDSL] Serve the layernorm interfaces with FlyDSL kernels ... | @Bernard-Liu | merged | 2026-12-08 | 2026-12-13 |
| [#9574](https://github.com/ROCm/aiter/pull/9574) | [ASM] gfx942 sparse FMHA v4: keep the mask-index LUT load in... | @jcaraban | merged | 2026-12-10 | 2026-12-13 |
| [#9603](https://github.com/ROCm/aiter/pull/9603) | [ASM] gfx942 MHA v4 dense: faster BF16, BF16/FP8, FP8 and IN... | @jcaraban | merged | 2026-12-11 | 2026-12-13 |
| [#8223](https://github.com/ROCm/aiter/pull/8223) | [Triton/Gluon] Add triton_ar: Lamport all-reduce for gfx950 ... | @amgddm | merged | 2026-11-18 | 2026-12-12 |
| [#9110](https://github.com/ROCm/aiter/pull/9110) | [Triton/Gluon] [Feature] Add DFlash2 conv and unified-attent... | @ZhangDanyang-AMD | merged | 2026-12-03 | 2026-12-12 |
| [#9133](https://github.com/ROCm/aiter/pull/9133) | [ASM] [HIP] MHA v4: BSHD causal and block-causal for hd256 M... | @jcaraban | merged | 2026-12-03 | 2026-12-12 |
| [#9621](https://github.com/ROCm/aiter/pull/9621) | [Config] [Tune] Add Ergo TP4/TP8 BF16 GEMM configs for gfx95... | @andyluo7 | merged | 2026-12-11 | 2026-12-12 |
| [#9617](https://github.com/ROCm/aiter/pull/9617) | [Triton/Gluon] [CI] FA dao_ai: default autotune to off | @micmelesse | merged | 2026-12-11 | 2026-12-12 |
| [#9595](https://github.com/ROCm/aiter/pull/9595) | [Config] [Perf] Add gfx950 BF16 GEMM configs for Amazon-FMR/... | @ndegirme | merged | 2026-12-11 | 2026-12-12 |
| [#9543](https://github.com/ROCm/aiter/pull/9543) | [FlyDSL] [Bugfix] Fix two LDS races in gfx950 A16W16 half-ti... | @xiaohuguo2023 | merged | 2026-12-10 | 2026-12-11 |
| [#8340](https://github.com/ROCm/aiter/pull/8340) | [Config] [MoE] Retune Beam FP8 fused-MoE decode buckets for ... | @jamesETsmith | merged | 2026-11-20 | 2026-12-11 |
| [#9438](https://github.com/ROCm/aiter/pull/9438) | [Triton/Gluon] Add gfx1151 block-paged MQA regression covera... | @keneoneth | merged | 2026-12-08 | 2026-12-11 |
| [#8177](https://github.com/ROCm/aiter/pull/8177) | [FlyDSL] pa_mqa_logits_fp4_rowgroup: accept physical page st... | @nsusanto | merged | 2026-11-18 | 2026-12-11 |
| [#9615](https://github.com/ROCm/aiter/pull/9615) | [gfx1250] Qwen3.6 low- and mid-concurrency decode kernels an... | @azaidy | merged | 2026-12-11 | 2026-12-11 |
| [#8044](https://github.com/ROCm/aiter/pull/8044) | [ASM] Add gfx950 Qwen3.8-Flash-Next fused MXFP4 prefill prod... | @vstakhov-amd | merged | 2026-11-16 | 2026-12-11 |
| [#8153](https://github.com/ROCm/aiter/pull/8153) | Include zero-tag rows in fused-MoE CSV tests | @yifehuan | merged | 2026-11-18 | 2026-12-11 |
| [#8725](https://github.com/ROCm/aiter/pull/8725) | [Config] Add gfx942 DSV4.1 Flash BF16 and FP8 bpreshuffle tu... | @bobofang11235 | merged | 2026-11-26 | 2026-12-11 |
| [#9130](https://github.com/ROCm/aiter/pull/9130) | [HIP] [OPUS] [JIT] Add gfx950 MXFP4 K-grouped gemm (grouped ... | @Fyzyukk | merged | 2026-12-03 | 2026-12-11 |
| [#8799](https://github.com/ROCm/aiter/pull/8799) | [Config] [Perf] Qwen3.8-Flash-Next FP8 gfx950: tuned MoE (51... | @chuyeh | merged | 2026-11-27 | 2026-12-11 |
| [#8498](https://github.com/ROCm/aiter/pull/8498) | [HIP] [CK] [FlyDSL] INT8 4-wave GEMM: fused bias, Q/K prep e... | @ksikiric | merged | 2026-11-23 | 2026-12-11 |
| [#9553](https://github.com/ROCm/aiter/pull/9553) | [FlyDSL] [gfx942] FlyDSL whole-MoE: fix 0-token calls and ha... | @coderfeli | merged | 2026-12-10 | 2026-12-11 |
| [#9382](https://github.com/ROCm/aiter/pull/9382) | [HIP] [dsv4] rotate kernels: honour the row stride inside a ... | @RichardChamberlain1 | merged | 2026-12-07 | 2026-12-11 |
| [#9030](https://github.com/ROCm/aiter/pull/9030) | [FlyDSL] [CI] [MoE] [Bugfix] MegaMoE TP big-M: reject a MORI... | @amd-bishwoadhikari | merged | 2026-12-01 | 2026-12-11 |
| [#8996](https://github.com/ROCm/aiter/pull/8996) | Return an empty result for a zero batch/row count in batched... | @zufayu | merged | 2026-12-01 | 2026-12-11 |
| [#8992](https://github.com/ROCm/aiter/pull/8992) | Return an empty result for M=0 in a16w8/a4w6/a6w4/a6w6/a8w4 ... | @zufayu | merged | 2026-12-01 | 2026-12-11 |
| [#8499](https://github.com/ROCm/aiter/pull/8499) | [FlyDSL] gfx950 4-wave MXFP6 (A6W6) GEMM: gemm_a6w6's defaul... | @ksikiric | merged | 2026-11-23 | 2026-12-11 |
| [#9580](https://github.com/ROCm/aiter/pull/9580) | [Test] Allow dense fallback in V4.1 MegaMoE shared-tile swee... | @yifehuan | merged | 2026-12-11 | 2026-12-11 |
| [#8574](https://github.com/ROCm/aiter/pull/8574) | [FlyDSL] [CI] fused all-reduce + Gemma RMSNorm: exact bf16 p... | @ganyi1996ppo | merged | 2026-11-24 | 2026-12-11 |
| [#7882](https://github.com/ROCm/aiter/pull/7882) | [CK] [Bugfix] Reject K that is not a multiple of the CKTile ... | @amd-bartgips | merged | 2026-11-12 | 2026-12-11 |
| [#9484](https://github.com/ROCm/aiter/pull/9484) | [CI] Run the RDNA3 benchmark steps in the container job | @amdfaa | merged | 2026-12-08 | 2026-12-11 |
| [#9487](https://github.com/ROCm/aiter/pull/9487) | [ASM] [Bugfix] gfx950 MLA a16w16 qh8 qseqlen2: synchronize t... | @jgong5 | merged | 2026-12-09 | 2026-12-11 |
| [#9206](https://github.com/ROCm/aiter/pull/9206) | Register mla_decode_fwd_v4_nm_ps, mla_decode_fwd_v4_nm, mla_... | @zufayu | merged | 2026-12-04 | 2026-12-11 |
| [#9530](https://github.com/ROCm/aiter/pull/9530) | [FlyDSL] [MoE] moev2 PR4: segments run themselves, per-call ... | @qli88 | merged | 2026-12-09 | 2026-12-11 |
| [#8417](https://github.com/ROCm/aiter/pull/8417) | [Triton/Gluon] [CI] FA dao_ai: fix varlen dropout without at... | @micmelesse | merged | 2026-11-21 | 2026-12-10 |
| [#9472](https://github.com/ROCm/aiter/pull/9472) | [Perf] mha_v4: kv_splits="auto" runs a lone tail tile apart | @jcaraban | merged | 2026-12-08 | 2026-12-10 |
| [#9551](https://github.com/ROCm/aiter/pull/9551) | [FlyDSL] [CI] Slim MegaMoE multi-GPU CI from 30+ min to ~5 m... | @GwilliamHu | merged | 2026-12-10 | 2026-12-10 |
| [#9556](https://github.com/ROCm/aiter/pull/9556) | [k3-455-dev] Kimi-K3 gfx1250 decode: MLA q5 planner + reduce... | @zejunchen-zejun | merged | 2026-12-10 | 2026-12-10 |
| [#9555](https://github.com/ROCm/aiter/pull/9555) | [Triton/Gluon] [Feature] Restore bidirectional query blocks;... | @ZhuoBohang-AMD | merged | 2026-12-10 | 2026-12-10 |
| [#9236](https://github.com/ROCm/aiter/pull/9236) | [k3-455-dev][Config] Kimi-K3 gfx1250 BF16 rows for the merge... | @qichu-yun | merged | 2026-12-04 | 2026-12-10 |
| [#6487](https://github.com/ROCm/aiter/pull/6487) | [Triton/Gluon] Add `-dv` option to bench_pa_decode for asymm... | @sammysun0711 | merged | 2026-10-13 | 2026-12-10 |
| [#9518](https://github.com/ROCm/aiter/pull/9518) | [ASM] [Bugfix] gfx950 MLA a8w8 qh32 qseqlen1 ps: barriers ar... | @jgong5 | merged | 2026-12-09 | 2026-12-10 |
| [#9253](https://github.com/ROCm/aiter/pull/9253) | [Config] [Perf] Mistral Large 4 gfx950: tuned a8w8 block-sca... | @amd-bishwoadhikari | merged | 2026-12-04 | 2026-12-10 |
| [#9437](https://github.com/ROCm/aiter/pull/9437) | [FlyDSL] MegaMoEV2: EP8 tuning for Kimi-K2.6 and V4-Pro A8W4 | @Yaowu-Xiong | merged | 2026-12-08 | 2026-12-10 |
| [#9402](https://github.com/ROCm/aiter/pull/9402) | [CK] [Bugfix] Handle a strided x_scale in the 4-warp CK-Tile... | @Arist12 | merged | 2026-12-07 | 2026-12-10 |
| [#9451](https://github.com/ROCm/aiter/pull/9451) | [Config] Tune DeepSeek-V4.1-Flash TP4 routed and draft MoE o... | @ZhiweiYan-96 | merged | 2026-12-08 | 2026-12-10 |
| [#9471](https://github.com/ROCm/aiter/pull/9471) | [Bugfix] Break the fused MoE metadata resolver reference cyc... | @sammysun0711 | merged | 2026-12-08 | 2026-12-10 |
| [#9504](https://github.com/ROCm/aiter/pull/9504) | [Config] [Perf] Mistral Large 4 gfx950: tuned a4w4 MoE rows | @amd-bishwoadhikari | merged | 2026-12-09 | 2026-12-10 |
| [#8387](https://github.com/ROCm/aiter/pull/8387) | [Docs] [Misc] Prevent hipBLASLt entries in shared tuning fil... | @samremes | merged | 2026-11-20 | 2026-12-10 |
| [#9529](https://github.com/ROCm/aiter/pull/9529) | [Config] Tune GLM-5.3 TP4/TP8 FP8 blockscale MoE on MI325X | @sammysun0711 | merged | 2026-12-09 | 2026-12-10 |
| [#9467](https://github.com/ROCm/aiter/pull/9467) | [ASM] [HIP] MHA v4: gfx950 hd256 objects address past 4 GiB ... | @jcaraban | merged | 2026-12-08 | 2026-12-10 |
| [#9221](https://github.com/ROCm/aiter/pull/9221) | [FlyDSL] [Perf] gfx950: DSv4.1 decode MXFP8 GEMM speedups | @solinzby1 | merged | 2026-12-04 | 2026-12-10 |
| [#9363](https://github.com/ROCm/aiter/pull/9363) | [FlyDSL] mega_moe gfx1250: K3 tuning, fused FP8 shared exper... | @XingerZhu | merged | 2026-12-07 | 2026-12-10 |
| [#9376](https://github.com/ROCm/aiter/pull/9376) | [gradlib] GemmTuner: fix --indtype/--outdtype (KeyError) and... | @mpashkovskii | merged | 2026-12-07 | 2026-12-10 |
| [#9524](https://github.com/ROCm/aiter/pull/9524) | [Config] [Perf] Kimi-K3 int4 TP8 MoE on gfx942: reduce-mode ... | @xaguilar-amd | merged | 2026-12-09 | 2026-12-10 |
| [#8786](https://github.com/ROCm/aiter/pull/8786) | [ASM] Qwen38 emsort stk xscale fix | @JohnNikolay84 | merged | 2026-11-26 | 2026-12-10 |
| [#9200](https://github.com/ROCm/aiter/pull/9200) | [FlyDSL] [gfx1250] Fuse a SwiGLU epilogue into the BF16/FP16... | @yichiche | merged | 2026-12-04 | 2026-12-10 |
| [#9502](https://github.com/ROCm/aiter/pull/9502) | [FlyDSL] MegaMoEInternode: document CCO_UNCACHED_WINDOW | @james-huang09 | merged | 2026-12-09 | 2026-12-10 |
| [#8995](https://github.com/ROCm/aiter/pull/8995) | Return an empty result for M=0 in the a8w8 GEMM family | @zufayu | merged | 2026-12-01 | 2026-12-10 |
| [#7933](https://github.com/ROCm/aiter/pull/7933) | [OPUS] Add gfx950 opus a16w16 NT/NN/TT/TN layout gemm | @Fyzyukk | merged | 2026-11-13 | 2026-12-10 |
| [#8998](https://github.com/ROCm/aiter/pull/8998) | Return an empty result for a zero token count in MoE entry p... | @zufayu | merged | 2026-12-01 | 2026-12-10 |
| [#9185](https://github.com/ROCm/aiter/pull/9185) | aiter#6643: enable Relu2 for static per-tensor FP8 MoE | @shantipriya-amd | merged | 2026-12-03 | 2026-12-10 |
| [#9205](https://github.com/ROCm/aiter/pull/9205) | [Triton/Gluon] [OPUS] Register sp_qkv_fused, mla_sparse_pref... | @zufayu | merged | 2026-12-04 | 2026-12-10 |
| [#9207](https://github.com/ROCm/aiter/pull/9207) | Add local telemetry persistence sink for the kernel provider... | @zufayu | merged | 2026-12-04 | 2026-12-10 |
| [#8474](https://github.com/ROCm/aiter/pull/8474) | [Bugfix] Fix A4W4 mutation schemas under torch.compile | @zufayu | merged | 2026-11-23 | 2026-12-10 |
| [#9493](https://github.com/ROCm/aiter/pull/9493) | [FlyDSL] [CI] [Perf] MegaMoEV2 DeepSeek-V4.1-Flash EP8 draft... | @ZhangLirong-amd | merged | 2026-12-09 | 2026-12-10 |
| [#8785](https://github.com/ROCm/aiter/pull/8785) | [Triton/Gluon] [Feature] ff_a16w16_fused_ungated: optional u... | @hiteshK03 | merged | 2026-11-26 | 2026-12-10 |
| [#9352](https://github.com/ROCm/aiter/pull/9352) | [FlyDSL] MegaMoE optimization for the decode shape | @binding7012 | merged | 2026-12-07 | 2026-12-09 |
| [#9459](https://github.com/ROCm/aiter/pull/9459) | [Triton/Gluon] [HIP] MHA v4: refuse buffers past 4 GiB inste... | @jcaraban | merged | 2026-12-08 | 2026-12-09 |
| [#9124](https://github.com/ROCm/aiter/pull/9124) | [FlyDSL] [gfx1250][MegaMoE] DSv4.1-Flash EP16: decode tiles ... | @yanboshao | merged | 2026-12-03 | 2026-12-09 |
| [#8185](https://github.com/ROCm/aiter/pull/8185) | [FlyDSL] gfx942 a16w4 gemm2: size the atomic-epilog LDS to t... | @MHYangAMD | merged | 2026-11-18 | 2026-12-09 |
| [#8184](https://github.com/ROCm/aiter/pull/8184) | [FlyDSL] gfx942 a16w4: decode MXFP4 with a negative LUT, v_p... | @MHYangAMD | merged | 2026-11-18 | 2026-12-09 |
| [#9349](https://github.com/ROCm/aiter/pull/9349) | [Config] Tune gfx942 Qwen3.5-35B FP8 PTPC TP2 MoE configs | @apinge | merged | 2026-12-07 | 2026-12-09 |
| [#9496](https://github.com/ROCm/aiter/pull/9496) | [FlyDSL] gfx1250 NVFP4 pa_decode and sparse prefill v3: ROCD... | @XiaobingSuper | merged | 2026-12-09 | 2026-12-09 |
| [#8855](https://github.com/ROCm/aiter/pull/8855) | [HIP] [Bugfix] grouped_topk: score and mask every expert of ... | @djramic | merged | 2026-11-27 | 2026-12-09 |
| [#9326](https://github.com/ROCm/aiter/pull/9326) | [Config] [Perf] Add gfx942 block-FP8 fMoE rows for Qwen3.5/3... | @gwokhou | merged | 2026-12-06 | 2026-12-09 |

## atom (Active Development)
Repo: `ROCm/ATOM` | Last collected: 2026-12-13T23:18:08Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#4457](https://github.com/ROCm/ATOM/pull/4457) | perf(block_pool): keep the free-block LRU in linked lists, n... | @ZhangLirong-amd | open | 2026-12-13 | 2026-12-13 |
| [#3444](https://github.com/ROCm/ATOM/pull/3444) | perf(h2d): upload only the block-table rows the device lacks... | @yhl-amd | open | 2026-11-16 | 2026-12-13 |
| [#4199](https://github.com/ROCm/ATOM/pull/4199) | perf(moe): capture the routed chain first at the shared-expe... | @yhl-amd | open | 2026-12-04 | 2026-12-13 |
| [#4117](https://github.com/ROCm/ATOM/pull/4117) | [DSV4.1 Mono] standalone paged indexer: multi-CTA long-row s... | @junhaha666 | open | 2026-12-02 | 2026-12-13 |
| [#4459](https://github.com/ROCm/ATOM/pull/4459) | [455-CI] guide: confirm a performance regression before chas... | @qichu-yun | draft | 2026-12-13 | 2026-12-13 |
| [#4190](https://github.com/ROCm/ATOM/pull/4190) | Fix gfx1250 fused A8W4 attention for DeepSeek-V4.1 | @junhaha666 | open | 2026-12-04 | 2026-12-13 |
| [#4125](https://github.com/ROCm/ATOM/pull/4125) | [Model] Add multi-family DFlash2 speculative decoding | @ZhangDanyang-AMD | open | 2026-12-03 | 2026-12-13 |
| [#4446](https://github.com/ROCm/ATOM/pull/4446) | fix(mesh): reconcile a vLLM P/D request with the cached toke... | @wanzhenchn | draft | 2026-12-12 | 2026-12-13 |
| [#4449](https://github.com/ROCm/ATOM/pull/4449) | feat(mesh): shadow policy beside the prefill pool's policy (... | @wanzhenchn | draft | 2026-12-12 | 2026-12-13 |
| [#4447](https://github.com/ROCm/ATOM/pull/4447) | feat(mesh): decision record of each routing decision, dispat... | @wanzhenchn | draft | 2026-12-12 | 2026-12-13 |
| [#4201](https://github.com/ROCm/ATOM/pull/4201) | perf(loader): return the pinned staging once the batched MoE... | @yhl-amd | open | 2026-12-04 | 2026-12-13 |
| [#4200](https://github.com/ROCm/ATOM/pull/4200) | perf(engram): drop the checkpoint pages from the ranks as th... | @yhl-amd | open | 2026-12-04 | 2026-12-13 |
| [#4433](https://github.com/ROCm/ATOM/pull/4433) | [MegaMoE] CI and runtime: fully fused MegaMoE only (no stage... | @GwilliamHu | open | 2026-12-11 | 2026-12-13 |
| [#4451](https://github.com/ROCm/ATOM/pull/4451) | feat(mesh): atomesh-mocker calibrate, service-time tables fi... | @wanzhenchn | draft | 2026-12-12 | 2026-12-12 |
| [#4445](https://github.com/ROCm/ATOM/pull/4445) | feat(mesh): doctor, the routing scorecard of a run, with com... | @wanzhenchn | draft | 2026-12-12 | 2026-12-12 |
| [#4444](https://github.com/ROCm/ATOM/pull/4444) | feat(mesh): mocker trace format, AgentX import, replay drive... | @wanzhenchn | draft | 2026-12-12 | 2026-12-12 |
| [#4443](https://github.com/ROCm/ATOM/pull/4443) | feat(mesh): mocker virtual workers model a KV cache, KV even... | @wanzhenchn | draft | 2026-12-12 | 2026-12-12 |
| [#4431](https://github.com/ROCm/ATOM/pull/4431) | perf(spec): reduce DSpark ratio verification overhead | @junhaha666 | open | 2026-12-11 | 2026-12-12 |
| [#4450](https://github.com/ROCm/ATOM/pull/4450) | fix(mesh): a streamed P/D response does not declare its deco... | @wanzhenchn | draft | 2026-12-12 | 2026-12-12 |
| [#4363](https://github.com/ROCm/ATOM/pull/4363) | feat(mesh): agentic prices a load from the store and caps a ... | @wanzhenchn | draft | 2026-12-09 | 2026-12-12 |
| [#4362](https://github.com/ROCm/ATOM/pull/4362) | feat(mesh): a worker's KV event sources can be declared to t... | @wanzhenchn | open | 2026-12-09 | 2026-12-12 |
| [#4217](https://github.com/ROCm/ATOM/pull/4217) | feat(mesh): a declared store's key rule is held to its reade... | @wanzhenchn | open | 2026-12-04 | 2026-12-12 |
| [#4216](https://github.com/ROCm/ATOM/pull/4216) | feat(mesh): a store vLLM engines share is declared to the ro... | @wanzhenchn | open | 2026-12-04 | 2026-12-12 |
| [#4215](https://github.com/ROCm/ATOM/pull/4215) | feat(mesh): the keys vLLM's Mooncake Store connector gives a... | @wanzhenchn | open | 2026-12-04 | 2026-12-12 |
| [#4214](https://github.com/ROCm/ATOM/pull/4214) | feat(mesh): KV events follow a hybrid model's full-attention... | @wanzhenchn | open | 2026-12-04 | 2026-12-12 |
| [#4213](https://github.com/ROCm/ATOM/pull/4213) | feat(mesh): power_of_two reads each instance's engine load (... | @wanzhenchn | open | 2026-12-04 | 2026-12-12 |
| [#3567](https://github.com/ROCm/ATOM/pull/3567) | feat(mesh): charge decode prompt tokens on the decode guard;... | @MengqingCao | open | 2026-11-19 | 2026-12-12 |
| [#4083](https://github.com/ROCm/ATOM/pull/4083) | feat(mesh): --least-load-order requests places decode by in-... | @wanzhenchn | open | 2026-12-02 | 2026-12-12 |
| [#3888](https://github.com/ROCm/ATOM/pull/3888) | [SGL ATOM] Upgrade SGLang to 0.5.23 | @zhangxinyuanliuhengyu | open | 2026-11-26 | 2026-12-12 |
| [#4271](https://github.com/ROCm/ATOM/pull/4271) | [feat] Extensions: load ATOM_EXTENSIONS and key compile cach... | @demonsan | open | 2026-12-07 | 2026-12-12 |
| [#4335](https://github.com/ROCm/ATOM/pull/4335) | Scheduler: busy decode interval, shortest-first admission an... | @whx-sjtu | open | 2026-12-08 | 2026-12-12 |
| [#4347](https://github.com/ROCm/ATOM/pull/4347) | feat(weight_cache): load writes the drafter, post_load hooks... | @HaonanWang98 | open | 2026-12-09 | 2026-12-12 |
| [#4365](https://github.com/ROCm/ATOM/pull/4365) | [Kimi-K3.1] Fused KDA decode: two waves, launched lean past ... | @whx-sjtu | open | 2026-12-09 | 2026-12-12 |
| [#4372](https://github.com/ROCm/ATOM/pull/4372) | Scheduler: keep waiting prefixes and prompt-end state checkp... | @whx-sjtu | open | 2026-12-09 | 2026-12-12 |
| [#4375](https://github.com/ROCm/ATOM/pull/4375) | Memory: hold DCP's FP4 prefill indexer plane and cap torch's... | @whx-sjtu | open | 2026-12-10 | 2026-12-12 |
| [#4403](https://github.com/ROCm/ATOM/pull/4403) | [Kimi-K3.1] DSpark window ring: the per-step draft prep in a... | @whx-sjtu | open | 2026-12-10 | 2026-12-12 |
| [#4422](https://github.com/ROCm/ATOM/pull/4422) | perf(loader): reuse per-expert checkpoint name matches acros... | @ZhiweiYan-96 | open | 2026-12-10 | 2026-12-12 |
| [#4432](https://github.com/ROCm/ATOM/pull/4432) | Mooncake Store: let session affinity move a session off a cr... | @yitingw1 | open | 2026-12-11 | 2026-12-12 |
| [#4438](https://github.com/ROCm/ATOM/pull/4438) | [atomrl] GRPOPerf: GRPO performance cases on MI355X, with th... | @xysheng-AMD | open | 2026-12-11 | 2026-12-12 |
| [#3644](https://github.com/ROCm/ATOM/pull/3644) | perf(dp): opt-in short-first prefill and confirmed prefix-ow... | @xytpai | open | 2026-11-20 | 2026-12-11 |
| [#4373](https://github.com/ROCm/ATOM/pull/4373) | perf(dsa-indexer): dense HIP prefill scoring for the packed ... | @rbrugaro-amd | open | 2026-12-09 | 2026-12-11 |
| [#4297](https://github.com/ROCm/ATOM/pull/4297) | feat: enable Kimi-K3 pipeline prefill token graphs | @ZLkanyo009 | draft | 2026-12-08 | 2026-12-11 |
| [#3629](https://github.com/ROCm/ATOM/pull/3629) | feat(kimi-k3.1): send a PP prefill's index cache to a DCP de... | @MengqingCao | open | 2026-11-20 | 2026-12-11 |
| [#4382](https://github.com/ROCm/ATOM/pull/4382) | fix(mesh): a MiniMax-M3 thinking prompt opens reasoning at <... | @MengqingCao | open | 2026-12-10 | 2026-12-11 |
| [#3206](https://github.com/ROCm/ATOM/pull/3206) | feat(mesh): session affinity 3/4 — configurable session keys... | @MengqingCao | open | 2026-11-11 | 2026-12-11 |
| [#4381](https://github.com/ROCm/ATOM/pull/4381) | feat(mesh): MiniMax-M3 nested tool-call parameters and mm:th... | @MengqingCao | open | 2026-12-10 | 2026-12-11 |
| [#3384](https://github.com/ROCm/ATOM/pull/3384) | refactor(runner): check the KV connector reserve after agree... | @MengqingCao | open | 2026-11-16 | 2026-12-11 |
| [#4058](https://github.com/ROCm/ATOM/pull/4058) | [atomesh] Rust frontend: /v1/messages, /v1/responses, /beta ... | @Yuechguo | open | 2026-12-01 | 2026-12-11 |
| [#4393](https://github.com/ROCm/ATOM/pull/4393) | perf(dp-lm-head): measure the DP-sharded decode head's token... | @ZhangLirong-amd | open | 2026-12-10 | 2026-12-11 |
| [#2800](https://github.com/ROCm/ATOM/pull/2800) | Alizaidy/gfx1250 qwen support | @Boss2002n | draft | 2026-10-28 | 2026-12-11 |
| [#4374](https://github.com/ROCm/ATOM/pull/4374) | qwen4_exp: keep the PLE n-gram table on host in SGLang plugi... | @bobofang11235 | open | 2026-12-10 | 2026-12-11 |
| [#4323](https://github.com/ROCm/ATOM/pull/4323) | MLA prefill: skip dense cached-prefix metadata on sparse-onl... | @whx-sjtu | open | 2026-12-08 | 2026-12-11 |
| [#4094](https://github.com/ROCm/ATOM/pull/4094) | [Kimi-K3.1] recipe: agentic serving configuration (draft) | @whx-sjtu | draft | 2026-12-02 | 2026-12-11 |
| [#4411](https://github.com/ROCm/ATOM/pull/4411) | refactor(mesh): KV tiers — one TieredHit per worker from the... | @wanzhenchn | open | 2026-12-10 | 2026-12-11 |
| [#3831](https://github.com/ROCm/ATOM/pull/3831) | perf(deepseek-v41): fuse and capture quantized prefill atten... | @yzhou103 | open | 2026-11-25 | 2026-12-11 |
| [#2994](https://github.com/ROCm/ATOM/pull/2994) | feat(kimi-k3): fuse o_proj's E8M0 activation quant into the ... | @qichu-yun | open | 2026-11-04 | 2026-12-11 |
| [#4356](https://github.com/ROCm/ATOM/pull/4356) | feat(mesh): UMBP L1 + DRAM 2/2 — cache_aware counts prefixes... | @wanzhenchn | open | 2026-12-09 | 2026-12-11 |
| [#4394](https://github.com/ROCm/ATOM/pull/4394) | feat(kv): UMBP L1 + DRAM 1/2 — a rank reports the DRAM store... | @wanzhenchn | open | 2026-12-10 | 2026-12-11 |
| [#2274](https://github.com/ROCm/ATOM/pull/2274) | [atom-rl] Enable Rollout Router Replay (R3) | @sudhu2k | open | 2026-09-17 | 2026-12-11 |
| [#4389](https://github.com/ROCm/ATOM/pull/4389) | [DSA indexer] State the plane width as the top-k row bound o... | @ZhiweiYan-96 | open | 2026-12-10 | 2026-12-11 |
| [#4091](https://github.com/ROCm/ATOM/pull/4091) | fix(mesh): MoRI-IO READ stops dispatching to an unreadable p... | @whx-sjtu | open | 2026-12-02 | 2026-12-11 |
| [#4288](https://github.com/ROCm/ATOM/pull/4288) | feat(mesh): a vLLM gRPC model profile that renders and reads... | @whx-sjtu | open | 2026-12-07 | 2026-12-11 |
| [#4090](https://github.com/ROCm/ATOM/pull/4090) | feat(mesh): vLLM MoRI-IO per-node peer addressing; refuse to... | @whx-sjtu | open | 2026-12-02 | 2026-12-11 |
| [#4285](https://github.com/ROCm/ATOM/pull/4285) | feat(mesh): vLLM Mooncake P/D over gRPC | @whx-sjtu | open | 2026-12-07 | 2026-12-11 |
| [#3620](https://github.com/ROCm/ATOM/pull/3620) | feat(mesh): UMBP share groups 2/2 — cache_aware counts prefi... | @wanzhenchn | open | 2026-11-20 | 2026-12-11 |
| [#4427](https://github.com/ROCm/ATOM/pull/4427) | [P/D] A finished prefill's source is given back when no deco... | @wanzhenchn | open | 2026-12-11 | 2026-12-11 |
| [#4370](https://github.com/ROCm/ATOM/pull/4370) | feat(mesh): the gRPC routers tell a policy of the request th... | @wanzhenchn | open | 2026-12-09 | 2026-12-11 |
| [#4360](https://github.com/ROCm/ATOM/pull/4360) | feat(mesh): the gRPC routers record their dispatches and rec... | @wanzhenchn | open | 2026-12-09 | 2026-12-11 |
| [#4357](https://github.com/ROCm/ATOM/pull/4357) | feat(mesh): follow the KV events of ATOM gRPC workers | @wanzhenchn | open | 2026-12-09 | 2026-12-11 |
| [#4018](https://github.com/ROCm/ATOM/pull/4018) | [atomrl] Lumen conv: aiter_conv="flydsl", and the SimWAM Wan... | @huizzhan | open | 2026-12-01 | 2026-12-11 |
| [#4033](https://github.com/ROCm/ATOM/pull/4033) | [atomrl] SimWAM NAVSIM FlowGRPO example, its Lumen SDPA/norm... | @huizzhan | open | 2026-12-01 | 2026-12-11 |
| [#4143](https://github.com/ROCm/ATOM/pull/4143) | [DSV4.1] gfx942: HIP split-KV sparse attention over the FP8 ... | @bobofang11235 | open | 2026-12-03 | 2026-12-11 |
| [#4350](https://github.com/ROCm/ATOM/pull/4350) | perf(atomesh): prepare the decode leg's structured output wh... | @wanzhenchn | open | 2026-12-09 | 2026-12-11 |
| [#4387](https://github.com/ROCm/ATOM/pull/4387) | [GDN] gfx942: add BV 128 configs to the chunk_o autotune lis... | @ZLkanyo009 | open | 2026-12-10 | 2026-12-11 |
| [#4396](https://github.com/ROCm/ATOM/pull/4396) | mono(glm52): indexer-q quant in the refresh norm, a KV-alloc... | @ZhiweiYan-96 | open | 2026-12-10 | 2026-12-11 |
| [#3989](https://github.com/ROCm/ATOM/pull/3989) | [AtomRL] Initialize FSDP2 models with CPU/meta and rank-zero... | @MeiFei-May | open | 2026-11-30 | 2026-12-11 |
| [#4430](https://github.com/ROCm/ATOM/pull/4430) | [Feature] DWDP: Distributed Weight Data Parallelism for MoE ... | @yitingw1 | draft | 2026-12-11 | 2026-12-11 |
| [#4185](https://github.com/ROCm/ATOM/pull/4185) | MiniMax-M3: keep 1/TP of the index K cache per rank under AT... | @georgelin0825 | open | 2026-12-04 | 2026-12-11 |
| [#4434](https://github.com/ROCm/ATOM/pull/4434) | perf(moriio): vectorize fabric _page_batch offsets with NumP... | @amd-ruitang3 | draft | 2026-12-11 | 2026-12-11 |
| [#4388](https://github.com/ROCm/ATOM/pull/4388) | [SGLang] GDN verify: opt-in fused conv + gating front | @ZLkanyo009 | open | 2026-12-10 | 2026-12-11 |
| [#4421](https://github.com/ROCm/ATOM/pull/4421) | perf(dsv41): stage compact KV for full 12288-token MI308X pr... | @ZhiweiYan-96 | draft | 2026-12-10 | 2026-12-11 |
| [#4423](https://github.com/ROCm/ATOM/pull/4423) | perf(attention): specialize complete CSR rows in MI308X V4.1... | @ZhiweiYan-96 | draft | 2026-12-11 | 2026-12-11 |
| [#4424](https://github.com/ROCm/ATOM/pull/4424) | perf(sglang): use block Markov argmax for greedy DeepSeek-V4... | @ZhiweiYan-96 | draft | 2026-12-11 | 2026-12-11 |
| [#4420](https://github.com/ROCm/ATOM/pull/4420) | perf(dspark): address slot-ordered draft keys directly on MI... | @ZhiweiYan-96 | draft | 2026-12-10 | 2026-12-11 |
| [#4316](https://github.com/ROCm/ATOM/pull/4316) | perf(attention): tune MI308X CSA splits and warps for decode... | @ZhiweiYan-96 | open | 2026-12-08 | 2026-12-11 |
| [#3922](https://github.com/ROCm/ATOM/pull/3922) | Perf/kda conv1d opt | @yanxuer-999 | draft | 2026-11-27 | 2026-12-11 |
| [#4135](https://github.com/ROCm/ATOM/pull/4135) | [atomrl] Kimi K3 DSpark draft distillation in bf16 | @ZhuoBohang-AMD | open | 2026-12-03 | 2026-12-11 |
| [#3895](https://github.com/ROCm/ATOM/pull/3895) | [Kimi-K3.1] Mono decode: K1 / K2 hand-offs | @whx-sjtu | open | 2026-11-26 | 2026-12-11 |
| [#4429](https://github.com/ROCm/ATOM/pull/4429) | feat(pool): re-ask and bound a waiting request's prefix copi... | @isytwu | open | 2026-12-11 | 2026-12-11 |
| [#3695](https://github.com/ROCm/ATOM/pull/3695) | fix(mla): 64-bit offsets in the fused QKV quant past 2**31 e... | @zejunchen-zejun | open | 2026-11-22 | 2026-12-11 |
| [#4401](https://github.com/ROCm/ATOM/pull/4401) | fix(moe): fold the routed scale when the all2all dispatch fu... | @jhchouuu | open | 2026-12-10 | 2026-12-11 |
| [#4426](https://github.com/ROCm/ATOM/pull/4426) | perf(quant): decode E2M1 byte pairs together in the eager MX... | @ZhiweiYan-96 | draft | 2026-12-11 | 2026-12-11 |
| [#4232](https://github.com/ROCm/ATOM/pull/4232) | [k3-455-dev] moriio fabric: DeepSeek-V4 P/D over the scale-u... | @arakowsk-amd | open | 2026-12-04 | 2026-12-11 |
| [#4415](https://github.com/ROCm/ATOM/pull/4415) | perf(moe): reduce TP row maxima for online MXFP4 to per-chan... | @ZhiweiYan-96 | draft | 2026-12-10 | 2026-12-11 |
| [#4163](https://github.com/ROCm/ATOM/pull/4163) | [MiniMax-M3] #3788 follow-up: one gfx950 prefill selector ru... | @ganyi1996ppo | open | 2026-12-04 | 2026-12-11 |
| [#4338](https://github.com/ROCm/ATOM/pull/4338) | [MiniMax-M3] SP prefill MegaMoE: MXFP8 reduce-scatter partia... | @ganyi1996ppo | draft | 2026-12-08 | 2026-12-11 |
| [#4298](https://github.com/ROCm/ATOM/pull/4298) | [MiniMax-M3] QKV chain: take the preshuffled MXFP8 activatio... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-11 |
| [#4183](https://github.com/ROCm/ATOM/pull/4183) | [DeepSeek-V4.1] Share H64 work plans across eligible fused F... | @yzhou103 | open | 2026-12-04 | 2026-12-11 |
| [#4034](https://github.com/ROCm/ATOM/pull/4034) | [atomrl] SimWAM NAVSIM: exact gate, Triton RoPE, RMSNorm bac... | @huizzhan | draft | 2026-12-01 | 2026-12-11 |
| [#3460](https://github.com/ROCm/ATOM/pull/3460) | feat(v4): enable prefill TBO for mixed batches | @jiayyu | open | 2026-11-17 | 2026-12-11 |
| [#4428](https://github.com/ROCm/ATOM/pull/4428) | feat(weight_cache): ATOM_PRELOAD=parallel, a first start run... | @HaonanWang98 | draft | 2026-12-11 | 2026-12-11 |
| [#4287](https://github.com/ROCm/ATOM/pull/4287) | [atomrl] Insight P2: offline analysis, RFC-layout reports, m... | @MeiFei-May | open | 2026-12-07 | 2026-12-11 |
| [#4095](https://github.com/ROCm/ATOM/pull/4095) | [MiniMax-M3.1] TP1 prefill: MoE per-route rows summed in the... | @MengqingCao | open | 2026-12-02 | 2026-12-11 |
| [#3421](https://github.com/ROCm/ATOM/pull/3421) | [Offload] Extend UMBP Store with shared-prefix routing and e... | @ZhangLirong-amd | draft | 2026-11-16 | 2026-12-11 |
| [#3590](https://github.com/ROCm/ATOM/pull/3590) | [MoE] Opt in to native FlyDSL A16W4 routed experts for DeepS... | @LiuYinfeng01 | draft | 2026-11-19 | 2026-12-11 |
| [#4313](https://github.com/ROCm/ATOM/pull/4313) | perf(dsv41): speed up long-prompt CSA and BF16 output projec... | @ZhiweiYan-96 | open | 2026-12-08 | 2026-12-11 |
| [#4353](https://github.com/ROCm/ATOM/pull/4353) | perf(dsv41): split-KV for few-token window-only sparse atten... | @LiuYinfeng01 | open | 2026-12-09 | 2026-12-11 |
| [#4278](https://github.com/ROCm/ATOM/pull/4278) | fix(qwen4_exp): gate the FlyDSL QSA scorer on index head cou... | @zovonoir | open | 2026-12-07 | 2026-12-11 |
| [#4327](https://github.com/ROCm/ATOM/pull/4327) | fix(sglang): expose Native weights_mapping on the Qwen4Exp w... | @zovonoir | open | 2026-12-08 | 2026-12-11 |
| [#4405](https://github.com/ROCm/ATOM/pull/4405) | fix(pd): a Mooncake producer reclaims a finished request dec... | @ZhangLirong-amd | open | 2026-12-10 | 2026-12-11 |
| [#4404](https://github.com/ROCm/ATOM/pull/4404) | scheduler: lift the long-prefill clamp for a rank's only pre... | @ZhangLirong-amd | open | 2026-12-10 | 2026-12-11 |
| [#4207](https://github.com/ROCm/ATOM/pull/4207) | perf(dsv41): A8W4 attention adopts aiter's fused Q/O ASM con... | @yhl-amd | open | 2026-12-04 | 2026-12-11 |
| [#4250](https://github.com/ROCm/ATOM/pull/4250) | [Refactor] Keep MiniMax-M3 code out of shared components: M3... | @ganyi1996ppo | open | 2026-12-06 | 2026-12-11 |
| [#4080](https://github.com/ROCm/ATOM/pull/4080) | [feat] recapture: drain, record the CUDA graphs again in pla... | @demonsan | open | 2026-12-02 | 2026-12-11 |
| [#3542](https://github.com/ROCm/ATOM/pull/3542) | fix(kv): under PP prefill an abort before decode's pull reti... | @PerryZhang01 | open | 2026-11-19 | 2026-12-11 |
| [#3560](https://github.com/ROCm/ATOM/pull/3560) | test(mono): name the compile-only builds' target with FLYDSL... | @PerryZhang01 | open | 2026-11-19 | 2026-12-11 |
| [#3744](https://github.com/ROCm/ATOM/pull/3744) | fix(fla): with ATOM_FLA_PIN_AUTOTUNE=1 every autotuned FLA k... | @PerryZhang01 | open | 2026-11-23 | 2026-12-11 |
| [#4368](https://github.com/ROCm/ATOM/pull/4368) | tests: lay out test_compact_moves_weights_out_of_segments_wi... | @PerryZhang01 | open | 2026-12-09 | 2026-12-11 |
| [#3919](https://github.com/ROCm/ATOM/pull/3919) | feat(kv): Mooncake P/D over a shared umbp_pool, and scheduli... | @TianDi101 | draft | 2026-11-27 | 2026-12-11 |
| [#4378](https://github.com/ROCm/ATOM/pull/4378) | [SGLang] Support Qwen3.8 Flash Next FP8 QSA KV on MI308X | @apinge | open | 2026-12-10 | 2026-12-11 |
| [#4380](https://github.com/ROCm/ATOM/pull/4380) | [P/D] Mooncake staging: gather a slot's items in one launch | @PerryZhang01 | open | 2026-12-10 | 2026-12-11 |
| [#4384](https://github.com/ROCm/ATOM/pull/4384) | [DeepSeek V4.1][gfx942] Shard paged FP8 Prefill Indexer rows... | @TianHao65 | open | 2026-12-10 | 2026-12-11 |
| [#4385](https://github.com/ROCm/ATOM/pull/4385) | [DeepSeek V4.1][gfx942] Fuse Decode BF16 grouped output proj... | @TianHao65 | open | 2026-12-10 | 2026-12-11 |
| [#4386](https://github.com/ROCm/ATOM/pull/4386) | [DeepSeek V4.1][gfx942] Fuse single-token query projection, ... | @TianHao65 | open | 2026-12-10 | 2026-12-11 |
| [#4392](https://github.com/ROCm/ATOM/pull/4392) | ci(diag): checksum the loading steps and locate NaN/Inf in w... | @MeiFei-May | open | 2026-12-10 | 2026-12-11 |
| [#4406](https://github.com/ROCm/ATOM/pull/4406) | moe: one prefilled top-k buffer per routing layout of fused ... | @bobofang11235 | open | 2026-12-10 | 2026-12-11 |
| [#4409](https://github.com/ROCm/ATOM/pull/4409) | perf(quant): reuse tiled FP4 decode for online MXFP4 expert ... | @ZhiweiYan-96 | open | 2026-12-10 | 2026-12-11 |
| [#4418](https://github.com/ROCm/ATOM/pull/4418) | Kimi-K3.1 row tail: keep the residual on each rank's rows be... | @whx-sjtu | open | 2026-12-10 | 2026-12-11 |
| [#4419](https://github.com/ROCm/ATOM/pull/4419) | Kimi-K3.1 row tail: run the routed experts without the devic... | @whx-sjtu | open | 2026-12-10 | 2026-12-11 |
| [#4191](https://github.com/ROCm/ATOM/pull/4191) | Support native eager mixed prefill and decode on DeepSeek V4... | @jiayyu | open | 2026-12-04 | 2026-12-11 |
| [#4376](https://github.com/ROCm/ATOM/pull/4376) | [atomrl] MORI pull weight sync: an optimized trainer-to-roll... | @sudhu2k | open | 2026-12-10 | 2026-12-11 |
| [#2961](https://github.com/ROCm/ATOM/pull/2961) | perf(mla): opt-in opus flat-row decode for DCP8/DCP1 MTP (AT... | @nehmathe2 | draft | 2026-11-04 | 2026-12-10 |
| [#4417](https://github.com/ROCm/ATOM/pull/4417) | perf(quant): fuse packed MXFP4 gate/up conversion on MI308X ... | @ZhiweiYan-96 | draft | 2026-12-10 | 2026-12-11 |
| [#4397](https://github.com/ROCm/ATOM/pull/4397) | perf(dsv41): stage BF16 KV by logical page for long MI308X p... | @ZhiweiYan-96 | open | 2026-12-10 | 2026-12-10 |
| [#4416](https://github.com/ROCm/ATOM/pull/4416) | Kimi-K3.1 row tail: reduce-scatter the shared experts on alt... | @whx-sjtu | draft | 2026-12-10 | 2026-12-10 |
| [#4315](https://github.com/ROCm/ATOM/pull/4315) | perf(quant): use power-of-two scales for MXFP4 to E4M3FNUZ e... | @ZhiweiYan-96 | open | 2026-12-08 | 2026-12-10 |
| [#4414](https://github.com/ROCm/ATOM/pull/4414) | perf(moriio): move producer write servicing to a dedicated b... | @JiaoliangYu | draft | 2026-12-10 | 2026-12-10 |
| [#4047](https://github.com/ROCm/ATOM/pull/4047) | feat(pd): MoRIIO P/D KV over the UALoE fabric and DeepSeek-V... | @JiaoliangYu | open | 2026-12-01 | 2026-12-10 |
| [#4319](https://github.com/ROCm/ATOM/pull/4319) | perf(dsv41): feed per-token FP8 from the mHC seam to attenti... | @ZhiweiYan-96 | open | 2026-12-08 | 2026-12-10 |
| [#4318](https://github.com/ROCm/ATOM/pull/4318) | perf(dsv41): fold inverse RoPE into the split-KV combine | @ZhiweiYan-96 | open | 2026-12-08 | 2026-12-10 |
| [#4366](https://github.com/ROCm/ATOM/pull/4366) | lmcache_mp worker: keep interprocess event destroys off the ... | @whx-sjtu | draft | 2026-12-09 | 2026-12-10 |
| [#4281](https://github.com/ROCm/ATOM/pull/4281) | [SGLang plugin] DeepSeek-V4.1-Flash recipe: aiter aa62b8657 ... | @ZhiweiYan-96 | open | 2026-12-07 | 2026-12-10 |
| [#4314](https://github.com/ROCm/ATOM/pull/4314) | fix(dspark): respect the device LDS budget for wide draft at... | @ZhiweiYan-96 | open | 2026-12-08 | 2026-12-10 |
| [#3896](https://github.com/ROCm/ATOM/pull/3896) | Kimi-K3.1 KDA prefill: paged FlashKDA state, aiter tile conv... | @whx-sjtu | open | 2026-11-26 | 2026-12-10 |
| [#4320](https://github.com/ROCm/ATOM/pull/4320) | [Docs] Describe AITER-owned delayed mHC dispatch on MI308X | @ZhiweiYan-96 | open | 2026-12-08 | 2026-12-10 |
| [#4399](https://github.com/ROCm/ATOM/pull/4399) | feat(mooncake_store): save_policy lazy, the Store holds what... | @lirui927 | draft | 2026-12-10 | 2026-12-10 |
| [#3431](https://github.com/ROCm/ATOM/pull/3431) | [Sgl Atom][Native][perf] cut Qwen4Exp prefill host overhead:... | @ZLkanyo009 | open | 2026-11-16 | 2026-12-10 |
| [#4400](https://github.com/ROCm/ATOM/pull/4400) | fix(moriio): an incremental-push receive keeps its prefix hi... | @lirui927 | draft | 2026-12-10 | 2026-12-10 |
| [#2995](https://github.com/ROCm/ATOM/pull/2995) | feat(kimi-k3): fuse down_proj's E8M0 activation quant into S... | @qichu-yun | open | 2026-11-04 | 2026-12-10 |
| [#3053](https://github.com/ROCm/ATOM/pull/3053) | feat(kimi-k3): fuse o_proj's E8M0 activation quant into the ... | @qichu-yun | draft | 2026-11-06 | 2026-12-10 |
| [#3054](https://github.com/ROCm/ATOM/pull/3054) | feat(kimi-k3): fold the consumer's E8M0 activation quant int... | @qichu-yun | draft | 2026-11-06 | 2026-12-10 |
| [#4192](https://github.com/ROCm/ATOM/pull/4192) | Replay DeepSeek V4 mixed prefill and decode with token graph... | @jiayyu | open | 2026-12-04 | 2026-12-10 |
| [#4371](https://github.com/ROCm/ATOM/pull/4371) | fix(mesh): the prefix tree's eviction deadlocks with an inse... | @wanzhenchn | open | 2026-12-09 | 2026-12-10 |
| [#4391](https://github.com/ROCm/ATOM/pull/4391) | [GDN] Opt-in aiter FlyDSL prefill front for SGLang eager bat... | @ZLkanyo009 | draft | 2026-12-10 | 2026-12-10 |
| [#3637](https://github.com/ROCm/ATOM/pull/3637) | Merge Kimi BF16 MoE front and combine its reductions | @whx-sjtu | open | 2026-11-20 | 2026-12-10 |
| [#4174](https://github.com/ROCm/ATOM/pull/4174) | [atomesh] share_cache routing for prefill and regular pools;... | @Yuechguo | open | 2026-12-04 | 2026-12-10 |
| [#3775](https://github.com/ROCm/ATOM/pull/3775) | [Scheduler] Opt-in prefill policies for decode-heavy serving... | @ganyi1996ppo | open | 2026-11-24 | 2026-12-10 |
| [#3741](https://github.com/ROCm/ATOM/pull/3741) | perf(dp): the per-step DP sync packs and reads its rows in o... | @PerryZhang01 | open | 2026-11-23 | 2026-12-10 |
| [#4328](https://github.com/ROCm/ATOM/pull/4328) | [Scheduler] Promote a landed P/D receive to its first decode... | @PerryZhang01 | open | 2026-12-08 | 2026-12-10 |
| [#4346](https://github.com/ROCm/ATOM/pull/4346) | fix(pd): a Mooncake producer connects to each consumer befor... | @PerryZhang01 | open | 2026-12-09 | 2026-12-10 |
| [#4348](https://github.com/ROCm/ATOM/pull/4348) | Engine tracepoints: per-request P/D and PP notes an external... | @Jasen2201 | open | 2026-12-09 | 2026-12-10 |
| [#4349](https://github.com/ROCm/ATOM/pull/4349) | feat(kv): SWA window KV pool beside the Mooncake Store offlo... | @yhl-amd | open | 2026-12-09 | 2026-12-10 |
| [#4358](https://github.com/ROCm/ATOM/pull/4358) | fix(quant): blockscale FP8 constants import with no GPU, fro... | @PerryZhang01 | open | 2026-12-09 | 2026-12-10 |
| [#4359](https://github.com/ROCm/ATOM/pull/4359) | test(ci-gate): tracked_files works on a copy of the tree wit... | @PerryZhang01 | open | 2026-12-09 | 2026-12-10 |
| [#4364](https://github.com/ROCm/ATOM/pull/4364) | test(replayssm): launch-config fixture undoes its patches be... | @PerryZhang01 | open | 2026-12-09 | 2026-12-10 |
| [#4244](https://github.com/ROCm/ATOM/pull/4244) | [Kimi-K3.1] Mono K1: cached in_proj weight loads at one x sl... | @whx-sjtu | draft | 2026-12-05 | 2026-12-09 |
| [#4369](https://github.com/ROCm/ATOM/pull/4369) | Metrics: per-stage PP time, P/D send phases, deferred-free s... | @Jasen2201 | draft | 2026-12-09 | 2026-12-09 |
| [#3953](https://github.com/ROCm/ATOM/pull/3953) | test(mesh): decode least_load on vLLM P/D streaming | @MengqingCao | open | 2026-11-28 | 2026-12-09 |
| [#3568](https://github.com/ROCm/ATOM/pull/3568) | ci(mesh): select agentic prefill and least_load decode on tw... | @MengqingCao | open | 2026-11-19 | 2026-12-09 |
| [#4351](https://github.com/ROCm/ATOM/pull/4351) | feat(kv-transfer): MoRIIO 支持 PP prefill 到 TP+DCP decode 的 KV... | @ZLkanyo009 | draft | 2026-12-09 | 2026-12-09 |
| [#2629](https://github.com/ROCm/ATOM/pull/2629) | follow-up(#2535): mono review items that need no GPU | @ganyi1996ppo | open | 2026-10-19 | 2026-12-09 |
| [#4312](https://github.com/ROCm/ATOM/pull/4312) | [Scheduler] ATOM_PREFILL_DELAYER_MIN_NEW_TOKENS: hold prefil... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-09 |
| [#4324](https://github.com/ROCm/ATOM/pull/4324) | DSA indexer: aiter's sampled stable top-k for wide prefill b... | @whx-sjtu | draft | 2026-12-08 | 2026-12-09 |
| [#4337](https://github.com/ROCm/ATOM/pull/4337) | [MiniMax-M3] SP prefill: SP-prefill MegaMoE steps ignore the... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-09 |
| [#4308](https://github.com/ROCm/ATOM/pull/4308) | [MiniMax-M3] QKV chain: shuffled activation for the split ti... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-09 |
| [#3545](https://github.com/ROCm/ATOM/pull/3545) | fix(compile): a non-first PP stage marks its received tensor... | @PerryZhang01 | open | 2026-11-19 | 2026-12-09 |
| [#3752](https://github.com/ROCm/ATOM/pull/3752) | perf(pp): a PP stage posts a frame's RCCL receives without a... | @PerryZhang01 | open | 2026-11-23 | 2026-12-09 |
| [#3747](https://github.com/ROCm/ATOM/pull/3747) | fix(rapidserve): an eager decode process compiles its model ... | @PerryZhang01 | open | 2026-11-23 | 2026-12-09 |
| [#3746](https://github.com/ROCm/ATOM/pull/3746) | fix(runner): the startup memory profile covers a DP group's ... | @PerryZhang01 | open | 2026-11-23 | 2026-12-09 |
| [#4345](https://github.com/ROCm/ATOM/pull/4345) | Opt into local MXFP8 shared experts on gfx1250 MoRI v2 | @JiaoliangYu | draft | 2026-12-09 | 2026-12-09 |
| [#3937](https://github.com/ROCm/ATOM/pull/3937) | [DO NOT MERGE] AtomRL running NeMo-RL v0.8's GRPO on MI355X:... | @xysheng-AMD | open | 2026-11-27 | 2026-12-09 |
| [#4128](https://github.com/ROCm/ATOM/pull/4128) | perf(minimax-m3): take the greedy Markov block at TP 1 too | @XiaobingSuper | open | 2026-12-03 | 2026-12-09 |
| [#3495](https://github.com/ROCm/ATOM/pull/3495) | perf(minimax-m3): plan cached sparse prefill by prefix satur... | @XiaobingSuper | open | 2026-11-18 | 2026-12-09 |
| [#3996](https://github.com/ROCm/ATOM/pull/3996) | fix(compile): key the torch.compile cache on the traced grap... | @XiaobingSuper | open | 2026-11-30 | 2026-12-09 |
| [#4113](https://github.com/ROCm/ATOM/pull/4113) | fix(triton): keep a runtime eps FP32 in every Triton kernel ... | @XiaobingSuper | open | 2026-12-02 | 2026-12-09 |
| [#3719](https://github.com/ROCm/ATOM/pull/3719) | [vLLM] Make the FlyDSL GDN opt-in require its dependency | @ZLkanyo009 | open | 2026-11-23 | 2026-12-09 |
| [#3559](https://github.com/ROCm/ATOM/pull/3559) | test(gfx1250): skip pa_fwd_asm and gfx950-only FP4 / GLM-5.2... | @PerryZhang01 | open | 2026-11-19 | 2026-12-09 |
| [#3977](https://github.com/ROCm/ATOM/pull/3977) | fix(openai): abort a stream whose client leaves while it wai... | @PerryZhang01 | open | 2026-11-30 | 2026-12-09 |
| [#3196](https://github.com/ROCm/ATOM/pull/3196) | fix(scheduler): a DP prefill rank whose cost sets the step's... | @PerryZhang01 | open | 2026-11-11 | 2026-12-09 |
| [#3200](https://github.com/ROCm/ATOM/pull/3200) | fix(models): the Qwen3.5 MTP drafter loads on a dense target | @PerryZhang01 | open | 2026-11-11 | 2026-12-09 |
| [#3201](https://github.com/ROCm/ATOM/pull/3201) | fix(kv): an abort before decode's pull retires prefill's sen... | @PerryZhang01 | open | 2026-11-11 | 2026-12-09 |
| [#3541](https://github.com/ROCm/ATOM/pull/3541) | fix(pd): a producer's staged state-slot gather waits only fo... | @PerryZhang01 | open | 2026-11-19 | 2026-12-09 |
| [#3543](https://github.com/ROCm/ATOM/pull/3543) | fix(kv): a MoRIIO decode that ends before its transfer frees... | @PerryZhang01 | open | 2026-11-19 | 2026-12-09 |
| [#3546](https://github.com/ROCm/ATOM/pull/3546) | fix(config): DeepSeek-V4 refuses pipeline parallelism by nam... | @PerryZhang01 | open | 2026-11-19 | 2026-12-09 |
| [#3548](https://github.com/ROCm/ATOM/pull/3548) | fix(rapidserve): a request receives the token prefill sample... | @PerryZhang01 | open | 2026-11-19 | 2026-12-09 |
| [#3691](https://github.com/ROCm/ATOM/pull/3691) | fix(offload): an early-load take-back gives back the tier hi... | @PerryZhang01 | open | 2026-11-22 | 2026-12-09 |
| [#3740](https://github.com/ROCm/ATOM/pull/3740) | fix(kv): a MoRIIO prefill frees an unread request's blocks a... | @PerryZhang01 | open | 2026-11-23 | 2026-12-09 |
| [#3743](https://github.com/ROCm/ATOM/pull/3743) | fix(tbo): a released UBatchWrapper's workers stop and join | @PerryZhang01 | open | 2026-11-23 | 2026-12-09 |
| [#3745](https://github.com/ROCm/ATOM/pull/3745) | perf(gdn): an MTP verify lays its metadata out from the prev... | @PerryZhang01 | open | 2026-11-23 | 2026-12-09 |
| [#3749](https://github.com/ROCm/ATOM/pull/3749) | fix(engine): ATOM_WARMUP_PREFILL_BUCKETS=1 builds every pref... | @PerryZhang01 | open | 2026-11-23 | 2026-12-09 |
| [#3751](https://github.com/ROCm/ATOM/pull/3751) | fix(models): each PP stage builds only the embedding, norm a... | @PerryZhang01 | open | 2026-11-23 | 2026-12-09 |
| [#4269](https://github.com/ROCm/ATOM/pull/4269) | Profile EngineCore alongside ModelRunner and merge their tra... | @JiaoliangYu | open | 2026-12-07 | 2026-12-09 |
| [#4325](https://github.com/ROCm/ATOM/pull/4325) | fix(pp): keep a dynamic chunk whose root rounds a few ulp of... | @PerryZhang01 | open | 2026-12-08 | 2026-12-09 |
| [#4306](https://github.com/ROCm/ATOM/pull/4306) | perf(offload): share_cache P-side stack: deferred Store unpa... | @ZhangLirong-amd | draft | 2026-12-08 | 2026-12-09 |
| [#4070](https://github.com/ROCm/ATOM/pull/4070) | [MiniMax-M3.1] TP1 prefill: MXFP8 GEMMs read preshuffled e8m... | @MengqingCao | open | 2026-12-02 | 2026-12-09 |
| [#4342](https://github.com/ROCm/ATOM/pull/4342) | feat(minimax-m3): NVFP4 sparse KV on gfx1250 with plan-free ... | @XiaobingSuper | draft | 2026-12-09 | 2026-12-09 |
| [#3971](https://github.com/ROCm/ATOM/pull/3971) |  fix(moe): run 128x128 block-FP8 experts on aiter's Triton M... | @hubertlu-tw | open | 2026-11-30 | 2026-12-09 |
| [#4334](https://github.com/ROCm/ATOM/pull/4334) | [Kimi-K3.1] Mono K2: peek the down batch's ug flags and plac... | @whx-sjtu | draft | 2026-12-08 | 2026-12-09 |
| [#3550](https://github.com/ROCm/ATOM/pull/3550) | feat(dp): optional RCCL backend for the per-step DP metadata... | @JiaoliangYu | draft | 2026-11-19 | 2026-12-08 |
| [#3770](https://github.com/ROCm/ATOM/pull/3770) | fix(eplb): bring up the migration communicator at the first ... | @JiaoliangYu | draft | 2026-11-24 | 2026-12-08 |
| [#4333](https://github.com/ROCm/ATOM/pull/4333) | [Muse Spark] gfx1250: FP8 KV cache on AITER's head-major FP8... | @amd-ruitang3 | draft | 2026-12-08 | 2026-12-08 |
| [#4332](https://github.com/ROCm/ATOM/pull/4332) | feat(kv): the unified-attention builder admits the SWA windo... | @amd-ruitang3 | draft | 2026-12-08 | 2026-12-08 |
| [#4331](https://github.com/ROCm/ATOM/pull/4331) | [Muse Spark] EP: hand the experts the top-k ids and combine ... | @amd-ruitang3 | draft | 2026-12-08 | 2026-12-08 |
| [#3646](https://github.com/ROCm/ATOM/pull/3646) | [ROCm][ATOMesh][CI] Add MiniMax-M3 MoRIIO write 1P1D and 2P1... | @avininjamay8 | open | 2026-11-20 | 2026-12-08 |
| [#3228](https://github.com/ROCm/ATOM/pull/3228) | feat(moe): add DSv4.1 two-node EP16 MegaMoE | @JiaoliangYu | open | 2026-11-12 | 2026-12-08 |
| [#3203](https://github.com/ROCm/ATOM/pull/3203) | fix(pd): a P/D producer reports its first token from the for... | @PerryZhang01 | open | 2026-11-11 | 2026-12-08 |
| [#3978](https://github.com/ROCm/ATOM/pull/3978) | recipes: the M3.1 P/D Store recipe runs in an image without ... | @PerryZhang01 | open | 2026-11-30 | 2026-12-08 |
| [#4273](https://github.com/ROCm/ATOM/pull/4273) | [MiniMax-M3.1] Recipes: TP4 single node and 1P2D P/D (TP Meg... | @MengqingCao | open | 2026-12-07 | 2026-12-08 |
| [#4317](https://github.com/ROCm/ATOM/pull/4317) | [Muse Spark] gfx1250 TP+EP: run the real top-8 routes with A... | @JiaoliangYu | draft | 2026-12-08 | 2026-12-08 |
| [#4068](https://github.com/ROCm/ATOM/pull/4068) | fix(lmcache): allocate raw KV and state as opaque EC_TD reco... | @ZLkanyo009 | open | 2026-12-02 | 2026-12-08 |
| [#2203](https://github.com/ROCm/ATOM/pull/2203) | [KV-events] match vLLM/SGLang ZMQ framing and per-DP-rank po... | @vMaroon | draft | 2026-09-11 | 2026-12-07 |
| [#2701](https://github.com/ROCm/ATOM/pull/2701) | fix(kimi-k3): load a checkpoint with statically FP8-quantize... | @rbrugaro-amd | open | 2026-10-25 | 2026-12-07 |
| [#4003](https://github.com/ROCm/ATOM/pull/4003) | feat(umbp): enable M3 canonical PP-DP HBM and DRAM sharing | @wuyl1 | draft | 2026-11-30 | 2026-12-07 |
| [#3882](https://github.com/ROCm/ATOM/pull/3882) | [gfx1250] Mxfp4 MoE: shuffle weight and scale with moe_shuff... | @Boss2002n | draft | 2026-11-26 | 2026-12-07 |
| [#4188](https://github.com/ROCm/ATOM/pull/4188) | [Offload] Opt-in pipelined Mooncake Store loads (ATOM_STORE_... | @MengqingCao | open | 2026-12-04 | 2026-12-07 |
| [#4186](https://github.com/ROCm/ATOM/pull/4186) | [Muse][Perf] Integrate the gfx1250 AITER and FlyDSL operator... | @junhaha666 | draft | 2026-12-04 | 2026-12-07 |
| [#4245](https://github.com/ROCm/ATOM/pull/4245) | fix(deepseek_v41 mono): poll peer units at device scope on g... | @jgong5 | open | 2026-12-06 | 2026-12-07 |
| [#4251](https://github.com/ROCm/ATOM/pull/4251) | perf(offload): bound the KV blocks unfinished saves pin, and... | @yhl-amd | open | 2026-12-06 | 2026-12-07 |
| [#4252](https://github.com/ROCm/ATOM/pull/4252) | perf(offload): Mooncake Store over TCP keeps its transfer sl... | @yhl-amd | open | 2026-12-06 | 2026-12-07 |
| [#4255](https://github.com/ROCm/ATOM/pull/4255) | feat(kv): SwaWindowManager and the sliding layers' indirecti... | @yhl-amd | open | 2026-12-06 | 2026-12-07 |
| [#4256](https://github.com/ROCm/ATOM/pull/4256) | feat(kv): BlockManager and Scheduler hooks that hand out SWA... | @yhl-amd | open | 2026-12-06 | 2026-12-07 |
| [#4257](https://github.com/ROCm/ATOM/pull/4257) | feat(kv): the dense attention builder declares the SWA windo... | @yhl-amd | open | 2026-12-06 | 2026-12-07 |
| [#4258](https://github.com/ROCm/ATOM/pull/4258) | perf(offload): dense codec uploads its block ids and tile ta... | @yhl-amd | open | 2026-12-06 | 2026-12-07 |
| [#4259](https://github.com/ROCm/ATOM/pull/4259) | [Muse Spark] gfx950: route the MoE tokens with one FlyDSL ke... | @yhl-amd | open | 2026-12-06 | 2026-12-07 |
| [#4260](https://github.com/ROCm/ATOM/pull/4260) | [Muse Spark] gfx950: fuse the element-wise and norm chains i... | @yhl-amd | open | 2026-12-06 | 2026-12-07 |
| [#4261](https://github.com/ROCm/ATOM/pull/4261) | [Muse Spark] gfx950: row-sharded prefill under TP + EP | @yhl-amd | open | 2026-12-06 | 2026-12-07 |
| [#4262](https://github.com/ROCm/ATOM/pull/4262) | [Muse Spark] gfx950: gather the prefill expert input in MXFP... | @yhl-amd | open | 2026-12-06 | 2026-12-07 |
| [#4263](https://github.com/ROCm/ATOM/pull/4263) | feat(muse-spark): Muse Spark's attention class reads and wri... | @yhl-amd | open | 2026-12-06 | 2026-12-07 |
| [#4264](https://github.com/ROCm/ATOM/pull/4264) | feat(kv): SwaWindowManager pins a window for a connector's s... | @yhl-amd | open | 2026-12-06 | 2026-12-07 |
| [#4265](https://github.com/ROCm/ATOM/pull/4265) | feat(offload): the Mooncake Store moves the SWA window pool'... | @yhl-amd | open | 2026-12-06 | 2026-12-07 |
| [#4266](https://github.com/ROCm/ATOM/pull/4266) | feat(kv): the SWA window pool stays on beside the Mooncake S... | @yhl-amd | open | 2026-12-06 | 2026-12-07 |
| [#4081](https://github.com/ROCm/ATOM/pull/4081) | [KV offload] lmcache_mp: backend protocol (mp/api.py), in-re... | @yhl-amd | open | 2026-12-02 | 2026-12-07 |
| [#4184](https://github.com/ROCm/ATOM/pull/4184) | Add gfx1250 H3 execution options and VideoGenX request compa... | @ZLkanyo009 | open | 2026-12-04 | 2026-12-07 |
| [#4187](https://github.com/ROCm/ATOM/pull/4187) | fix: update ROCDL attribute syntax to match FlyDSL main | @jli-melchior | open | 2026-12-04 | 2026-12-07 |
| [#4228](https://github.com/ROCm/ATOM/pull/4228) | [DeepSeek-V4] MI450 A0: bf16 KV cache and no gfx1250 B0+ ASM... | @azaidy | open | 2026-12-04 | 2026-12-07 |
| [#4249](https://github.com/ROCm/ATOM/pull/4249) | [atomesh] share_cache: charge at selection; balance on the r... | @Yuechguo | open | 2026-12-06 | 2026-12-06 |
| [#3861](https://github.com/ROCm/ATOM/pull/3861) | feat(mesh): charge non-streaming single-worker prefill, rele... | @MengqingCao | open | 2026-11-25 | 2026-12-05 |
| [#3860](https://github.com/ROCm/ATOM/pull/3860) | feat(mesh): charge ext-proc and gRPC single-worker streaming... | @MengqingCao | open | 2026-11-25 | 2026-12-05 |
| [#3525](https://github.com/ROCm/ATOM/pull/3525) | feat(mesh): session affinity 4/4 — the session table around ... | @MengqingCao | open | 2026-11-18 | 2026-12-05 |
| [#3999](https://github.com/ROCm/ATOM/pull/3999) | test | @yifehuan | draft | 2026-11-30 | 2026-12-05 |
| [#4239](https://github.com/ROCm/ATOM/pull/4239) | feat(moe): ATOM_MORI_ZERO_COPY writes the routed experts' ou... | @amirakb89 | draft | 2026-12-05 | 2026-12-05 |
| [#3724](https://github.com/ROCm/ATOM/pull/3724) | [MiniMax-M3.1] Step watchdog and GPU guard for Mono decode s... | @ganyi1996ppo | draft | 2026-11-23 | 2026-12-05 |
| [#4059](https://github.com/ROCm/ATOM/pull/4059) | perf(dsv4): write wo_a's fp8 input from the gfx1250 ASM atte... | @ahmed-bsod | open | 2026-12-01 | 2026-12-04 |
| [#3753](https://github.com/ROCm/ATOM/pull/3753) | perf(dsv4): fuse wo_b's input quant into wo_a's GEMM epilogu... | @ahmed-bsod | open | 2026-11-23 | 2026-12-04 |
| [#4220](https://github.com/ROCm/ATOM/pull/4220) | [Qwen4] Apply the qwen4_moe aliases before SGLang parses the... | @zovonoir | draft | 2026-12-04 | 2026-12-04 |
| [#2074](https://github.com/ROCm/ATOM/pull/2074) | [DO NOT MERGE] bench: fixed-length prompts and no warmup | @JiaoliangYu | draft | 2026-08-28 | 2026-12-04 |
| [#2737](https://github.com/ROCm/ATOM/pull/2737) | [DCP] Prefetch the next MLA layer's cached-prefix KV all-gat... | @ganyi1996ppo | draft | 2026-10-27 | 2026-12-04 |
| [#4079](https://github.com/ROCm/ATOM/pull/4079) | [atomrl] doc: refresh AtomRL docs with current examples, fea... | @ZhangDanyang-AMD | open | 2026-12-02 | 2026-12-04 |
| [#4169](https://github.com/ROCm/ATOM/pull/4169) | [Muse Spark] DFlash2 block draft for DSpark speculative deco... | @amd-ruitang3 | draft | 2026-12-04 | 2026-12-04 |
| [#4171](https://github.com/ROCm/ATOM/pull/4171) | [Muse Spark] gfx1250: fused Q/K norm, RoPE and BF16 cache wr... | @amd-ruitang3 | draft | 2026-12-04 | 2026-12-04 |
| [#4172](https://github.com/ROCm/ATOM/pull/4172) | [Muse Spark] gfx1250 TP4: dispatch the MXFP4 experts once pe... | @amd-ruitang3 | draft | 2026-12-04 | 2026-12-04 |
| [#4170](https://github.com/ROCm/ATOM/pull/4170) | [KV offload] Keep a draft's fixed per-tensor K/V scale out o... | @amd-ruitang3 | draft | 2026-12-04 | 2026-12-04 |
| [#4168](https://github.com/ROCm/ATOM/pull/4168) | [Muse Spark] gfx1250: load the prefill kernels on every rank... | @amd-ruitang3 | draft | 2026-12-04 | 2026-12-04 |
| [#4166](https://github.com/ROCm/ATOM/pull/4166) | [Muse Spark] gfx1250: project QKV and the attention output g... | @amd-ruitang3 | draft | 2026-12-04 | 2026-12-04 |
| [#4167](https://github.com/ROCm/ATOM/pull/4167) | [Muse Spark] Log which experts each rank owns under expert p... | @amd-ruitang3 | draft | 2026-12-04 | 2026-12-04 |
| [#4165](https://github.com/ROCm/ATOM/pull/4165) | [Muse Spark] gfx1250: router logits from one BF16 GEMM, top-... | @amd-ruitang3 | draft | 2026-12-04 | 2026-12-04 |
| [#4164](https://github.com/ROCm/ATOM/pull/4164) | [Muse Spark] gfx1250: run the BF16 expert layers on AITER's ... | @amd-ruitang3 | draft | 2026-12-04 | 2026-12-04 |
| [#3783](https://github.com/ROCm/ATOM/pull/3783) | [MiniMax-M3] Deterministic GPU test: padded prefill token-gr... | @ganyi1996ppo | open | 2026-11-24 | 2026-12-04 |
| [#4057](https://github.com/ROCm/ATOM/pull/4057) | [atomesh] Rust frontend: logprobs, streamed n > 1, grammar-h... | @Yuechguo | open | 2026-12-01 | 2026-12-04 |
| [#4056](https://github.com/ROCm/ATOM/pull/4056) | [atomesh] Rust frontend: /health, /metrics and the engine's ... | @Yuechguo | open | 2026-12-01 | 2026-12-04 |
| [#3910](https://github.com/ROCm/ATOM/pull/3910) | feat(mesh): serve P/D legs from ATOM standalone's Rust front... | @Yuechguo | open | 2026-11-26 | 2026-12-04 |
| [#4123](https://github.com/ROCm/ATOM/pull/4123) | feat(encoder-only): /start_profile and /stop_profile trace t... | @junyyang-amd | open | 2026-12-03 | 2026-12-04 |
| [#4136](https://github.com/ROCm/ATOM/pull/4136) | [atomrl] Kimi K3 DSpark draft distillation in MXFP4 | @ZhuoBohang-AMD | open | 2026-12-03 | 2026-12-04 |
| [#4137](https://github.com/ROCm/ATOM/pull/4137) | [atomrl] Kimi K3.1 Pro DSpark draft distillation in bf16 | @ZhuoBohang-AMD | open | 2026-12-03 | 2026-12-04 |
| [#2605](https://github.com/ROCm/ATOM/pull/2605) | [Scheduler] DP phase lockstep: idle beside a peer's prefill ... | @karverma-amd | open | 2026-10-16 | 2026-12-03 |
| [#2600](https://github.com/ROCm/ATOM/pull/2600) | scheduler: DP prefill-sync — align prefill waves across DP r... | @karverma-amd | open | 2026-10-15 | 2026-12-03 |
| [#4144](https://github.com/ROCm/ATOM/pull/4144) | [k3-455-dev] State checkpoint: a turn that files no anchor p... | @gbyu-amd | draft | 2026-12-03 | 2026-12-03 |
| [#4145](https://github.com/ROCm/ATOM/pull/4145) | [k3-455-dev] umbp_store on the Kimi-K3 prefill node: UMBP DR... | @gbyu-amd | draft | 2026-12-03 | 2026-12-03 |
| [#4052](https://github.com/ROCm/ATOM/pull/4052) | scheduler: preempt by swap to host memory (--preemption-mode... | @gbyu-amd | draft | 2026-12-01 | 2026-12-03 |
| [#4051](https://github.com/ROCm/ATOM/pull/4051) | scheduler: re-pull a preempted P/D request from its producer... | @gbyu-amd | draft | 2026-12-01 | 2026-12-03 |
| [#4050](https://github.com/ROCm/ATOM/pull/4050) | pd_admission: KV-aware admission on a MoRIIO consumer with p... | @gbyu-amd | draft | 2026-12-01 | 2026-12-03 |
| [#4131](https://github.com/ROCm/ATOM/pull/4131) | [P/D] DeepSeek-V4.1 over MoRIIO fabric read: receive only th... | @ZhangLirong-amd | draft | 2026-12-03 | 2026-12-03 |
| [#4132](https://github.com/ROCm/ATOM/pull/4132) | perf(minimax-m3): DSpark Markov block on the DP vocab shards... | @XiaobingSuper | draft | 2026-12-03 | 2026-12-03 |
| [#4078](https://github.com/ROCm/ATOM/pull/4078) | feat(ergo): Amazon Ergo (ErgoForCausalLM), MXFP4 text path | @carlushuang | draft | 2026-12-02 | 2026-12-03 |
| [#4133](https://github.com/ROCm/ATOM/pull/4133) | test(moe): the router-weight routing under DP attention (EP ... | @XiaobingSuper | draft | 2026-12-03 | 2026-12-03 |
| [#3800](https://github.com/ROCm/ATOM/pull/3800) | [MiniMax-M3.1] P/D prefill PP stage boundary over HIP IPC: S... | @Jasen2201 | open | 2026-11-24 | 2026-12-03 |
| [#3536](https://github.com/ROCm/ATOM/pull/3536) | [PD][Mooncake] Hold a failed receive only when a producer ra... | @Jasen2201 | open | 2026-11-19 | 2026-12-03 |
| [#2814](https://github.com/ROCm/ATOM/pull/2814) | kimi-k3: route gfx1250 attention residual through AITER Gluo... | @yanxuer-999 | open | 2026-10-29 | 2026-12-03 |
| [#3876](https://github.com/ROCm/ATOM/pull/3876) | perf(dsv41): run gfx942 prefill mHC seams on a row kernel an... | @bobofang11235 | open | 2026-11-26 | 2026-12-03 |
| [#4105](https://github.com/ROCm/ATOM/pull/4105) | feat(pd): DeepSeek-V4.1: admit a MoRIIO fabric producer besi... | @JiaoliangYu | open | 2026-12-02 | 2026-12-03 |
| [#2988](https://github.com/ROCm/ATOM/pull/2988) | perf(minimax-m3): reduce split-K QKV and gate/up partials in... | @lirui927 | draft | 2026-11-04 | 2026-12-02 |
| [#3630](https://github.com/ROCm/ATOM/pull/3630) | [MiniMax-M3] Shared expert input from the routed MoE quant (... | @lirui927 | draft | 2026-11-20 | 2026-12-02 |
| [#2953](https://github.com/ROCm/ATOM/pull/2953) | perf(kimi-k3): one aiter launch for the DSpark GQA draft's q... | @chelnnexy | open | 2026-11-03 | 2026-12-02 |
| [#3908](https://github.com/ROCm/ATOM/pull/3908) | [3/N atomesh rust runtime] feat(mesh): msgspec EngineCore pr... | @Yuechguo | open | 2026-11-26 | 2026-12-02 |
| [#3911](https://github.com/ROCm/ATOM/pull/3911) | [4/N atomesh rust runtime] feat(engine): EngineCore and Core... | @Yuechguo | open | 2026-11-26 | 2026-12-02 |
| [#3912](https://github.com/ROCm/ATOM/pull/3912) | [5/N atomesh rust runtime] feat(atomesh): --engine-dispatch ... | @Yuechguo | open | 2026-11-26 | 2026-12-02 |
| [#4039](https://github.com/ROCm/ATOM/pull/4039) | [fix] Releasing only the KV pool holds the engine until it i... | @demonsan | draft | 2026-12-01 | 2026-12-02 |
| [#4038](https://github.com/ROCm/ATOM/pull/4038) | [fix] Sleep / wake on DeepSeek-V4.1: a KV pool the attention... | @demonsan | draft | 2026-12-01 | 2026-12-02 |
| [#4027](https://github.com/ROCm/ATOM/pull/4027) | feat(metrics): report early producer lifecycle through conne... | @ZhangLirong-amd | draft | 2026-12-01 | 2026-12-02 |
| [#4107](https://github.com/ROCm/ATOM/pull/4107) | perf(engine): P/D decode consumer places and moves sessions ... | @XiaobingSuper | draft | 2026-12-02 | 2026-12-02 |
| [#4062](https://github.com/ROCm/ATOM/pull/4062) | [AtomRL] Load tied-embedding checkpoints that omit lm_head.w... | @wenchenvincent | open | 2026-12-01 | 2026-12-02 |
| [#3791](https://github.com/ROCm/ATOM/pull/3791) | [MiniMax-M3.1] Sparse prefill on the GQA-16 ASM kernel; gfx9... | @Jasen2201 | draft | 2026-11-24 | 2026-12-02 |
| [#3821](https://github.com/ROCm/ATOM/pull/3821) | [MiniMax-M3.1] TP1 prefill: aiter's one-launch MoE sort as a... | @Jasen2201 | draft | 2026-11-25 | 2026-12-02 |
| [#3820](https://github.com/ROCm/ATOM/pull/3820) | [MiniMax-M3.1] TP1 prefill: SwiGLU-OAI and down's MXFP8 quan... | @Jasen2201 | draft | 2026-11-25 | 2026-12-02 |
| [#3819](https://github.com/ROCm/ATOM/pull/3819) | [MiniMax-M3.1] TP1 prefill: MoE route rows from aiter's 8-wa... | @Jasen2201 | draft | 2026-11-25 | 2026-12-02 |
| [#3799](https://github.com/ROCm/ATOM/pull/3799) | [MiniMax-M3.1] TP1 prefill: MoE route rows from aiter's ragg... | @Jasen2201 | draft | 2026-11-24 | 2026-12-02 |
| [#3798](https://github.com/ROCm/ATOM/pull/3798) | [MiniMax-M3.1] TP1 prefill: MoE per-route rows summed in the... | @Jasen2201 | draft | 2026-11-24 | 2026-12-02 |
| [#3682](https://github.com/ROCm/ATOM/pull/3682) | perf(moe): route from the router weight; MiniMax-M3 router G... | @XiaobingSuper | draft | 2026-11-21 | 2026-12-02 |
| [#4043](https://github.com/ROCm/ATOM/pull/4043) | perf(qwen38): QSA decode preprocessing and sparse-attention ... | @minmengdie | open | 2026-12-01 | 2026-12-02 |
| [#2604](https://github.com/ROCm/ATOM/pull/2604) | fix(cudagraph): run the model runner on a High-priority stre... | @nehmathe2 | open | 2026-10-16 | 2026-12-02 |
| [#4073](https://github.com/ROCm/ATOM/pull/4073) | perf(minimax-m3): routed-first also on the gate GEMM path (E... | @lirui927 | draft | 2026-12-02 | 2026-12-02 |
| [#3949](https://github.com/ROCm/ATOM/pull/3949) | [PP][Kimi-K3] PP mailbox: stage handoff without NCCL send/re... | @zejunchen-zejun | open | 2026-11-27 | 2026-12-02 |
| [#3796](https://github.com/ROCm/ATOM/pull/3796) | [MiniMax-M3.1] TP1 decoder layer: fused add+RMSNorm with MXF... | @Jasen2201 | draft | 2026-11-24 | 2026-12-02 |
| [#4042](https://github.com/ROCm/ATOM/pull/4042) | [MUSE] enable draft model | @amd-ruitang3 | open | 2026-12-01 | 2026-12-02 |
| [#3405](https://github.com/ROCm/ATOM/pull/3405) | perf(mha): Gemma q/k norm + RoPE + KV write through aiter fu... | @lirui927 | draft | 2026-11-16 | 2026-12-01 |
| [#2922](https://github.com/ROCm/ATOM/pull/2922) | [ATOMesh] Add Kimi-K2.6-MXFP4 1P1D TP8 + 2P1D TP8 Mooncake d... | @itej89 | open | 2026-11-02 | 2026-12-01 |
| [#3757](https://github.com/ROCm/ATOM/pull/3757) | [Feature] IQ2R glm53_moe: load IQ2R-v2 checkpoints (glm53-pa... | @ssharma4-amd | open | 2026-11-23 | 2026-12-01 |
| [#4053](https://github.com/ROCm/ATOM/pull/4053) | feat(models): add GLM-OCR and WeMM-Video (image, audio, vide... | @chuanbowang2026 | draft | 2026-12-01 | 2026-12-02 |
| [#3534](https://github.com/ROCm/ATOM/pull/3534) | feat(ci): make ROCm 10.3 the only line, retiring ROCm 7.2.4 | @zufayu | draft | 2026-11-19 | 2026-12-01 |
| [#3859](https://github.com/ROCm/ATOM/pull/3859) | perf(minimax-m3): DSpark draft layer as two launches around ... | @XiaobingSuper | draft | 2026-11-25 | 2026-12-01 |
| [#3680](https://github.com/ROCm/ATOM/pull/3680) | perf(minimax-m3): fold the routed scale and shared-expert ad... | @XiaobingSuper | draft | 2026-11-21 | 2026-12-01 |
| [#3640](https://github.com/ROCm/ATOM/pull/3640) | perf(minimax-m3): overlap independent shared and routed MoE | @XiaobingSuper | draft | 2026-11-20 | 2026-12-01 |
| [#3714](https://github.com/ROCm/ATOM/pull/3714) | perf(minimax-m3): the fused router writes the MoE input as M... | @XiaobingSuper | draft | 2026-11-23 | 2026-12-01 |
| [#3790](https://github.com/ROCm/ATOM/pull/3790) | docs(recipes): MiniMax-M3.1 TP4 AgentX opt-in flags and the ... | @ganyi1996ppo | open | 2026-11-24 | 2026-12-01 |
| [#4036](https://github.com/ROCm/ATOM/pull/4036) | feat(kimi-k3): static expert placement from a file (ATOM_EXP... | @qichu-yun | draft | 2026-12-01 | 2026-12-01 |
| [#3739](https://github.com/ROCm/ATOM/pull/3739) | perf(qwen38): Triton router top-k and fused hyper-connection... | @minmengdie | open | 2026-11-23 | 2026-12-01 |
| [#3858](https://github.com/ROCm/ATOM/pull/3858) | perf(engine): DSpark decode: take the previous verdict on th... | @XiaobingSuper | draft | 2026-11-25 | 2026-12-01 |
| [#3513](https://github.com/ROCm/ATOM/pull/3513) | feat(pd): MoRIIO P/D KV over the UALoE fabric (moriio_backen... | @Yuechguo | open | 2026-11-18 | 2026-12-01 |
| [#4014](https://github.com/ROCm/ATOM/pull/4014) | feat(pd): DeepSeek-V4.1 over MoRI-IO keeps the prefix the de... | @TianDi101 | draft | 2026-12-01 | 2026-12-01 |
| [#4013](https://github.com/ROCm/ATOM/pull/4013) | perf(kv): a pass waits for the pool copies it has started an... | @TianDi101 | draft | 2026-12-01 | 2026-12-01 |
| [#4012](https://github.com/ROCm/ATOM/pull/4012) | feat(kv): MoRI-IO P/D over a shared umbp_pool, and schedulin... | @TianDi101 | draft | 2026-12-01 | 2026-12-01 |
| [#3101](https://github.com/ROCm/ATOM/pull/3101) | [feature] LeapQuant for GDN: int8 recurrent state, with pref... | @haoyangli0109 | open | 2026-11-09 | 2026-12-01 |
| [#3582](https://github.com/ROCm/ATOM/pull/3582) | Split qualified Kimi KDA prefill input projections | @whx-sjtu | open | 2026-11-19 | 2026-12-01 |
| [#3925](https://github.com/ROCm/ATOM/pull/3925) | review-pr: add N7 from ATOM#3353 — no mode-specific attribut... | @yhl-amd | open | 2026-11-27 | 2026-12-01 |
| [#3944](https://github.com/ROCm/ATOM/pull/3944) | fix(engram): mark the page-locked host shards MADV_NOHUGEPAG... | @demonsan | open | 2026-11-27 | 2026-12-01 |
| [#3979](https://github.com/ROCm/ATOM/pull/3979) | fix(mesh): serve a prefill DP rank registered after the ATOM... | @PerryZhang01 | open | 2026-11-30 | 2026-12-01 |
| [#3982](https://github.com/ROCm/ATOM/pull/3982) | fix(dsv4 mono): read launch params from JitFunction.func, no... | @coderfeli | open | 2026-11-30 | 2026-12-01 |
| [#3987](https://github.com/ROCm/ATOM/pull/3987) | feat(sglang): support Qwen4Exp PD prefill prefix caching | @apinge | open | 2026-11-30 | 2026-12-01 |
| [#3880](https://github.com/ROCm/ATOM/pull/3880) | [AtomRL] Release the full-model staging memory after FSDP2 s... | @wenchenvincent | open | 2026-11-26 | 2026-12-01 |
| [#4011](https://github.com/ROCm/ATOM/pull/4011) | feat(v41): DeepSeek-V4.1 P/D over MoRI-IO | @TianDi101 | draft | 2026-12-01 | 2026-12-01 |
| [#3447](https://github.com/ROCm/ATOM/pull/3447) | [Sampling] presence_penalty on decode and speculative-verify... | @vgokhale | open | 2026-11-16 | 2026-11-30 |
| [#3706](https://github.com/ROCm/ATOM/pull/3706) | perf(minimax-m3): MoE glue into the decode all-reduce: route... | @XiaobingSuper | draft | 2026-11-23 | 2026-12-01 |
| [#3625](https://github.com/ROCm/ATOM/pull/3625) | feat(kimi-k3.1): stage a PP stage's MLA rows and KDA state f... | @MengqingCao | open | 2026-11-20 | 2026-11-30 |
| [#3992](https://github.com/ROCm/ATOM/pull/3992) | feat(kimi-k3.1): land a PP stage's MLA rows and KDA state on... | @MengqingCao | open | 2026-11-30 | 2026-11-30 |
| [#3990](https://github.com/ROCm/ATOM/pull/3990) | fix(pd): MoRIIO transfers wait for the forwards that write t... | @Yuechguo | draft | 2026-11-30 | 2026-11-30 |
| [#3835](https://github.com/ROCm/ATOM/pull/3835) | moriio: incremental push and held-prefix verify on the fabri... | @lirui927 | draft | 2026-11-25 | 2026-11-30 |
| [#3488](https://github.com/ROCm/ATOM/pull/3488) | GFX1250 PD fix | @zejunchen-zejun | draft | 2026-11-18 | 2026-11-30 |
| [#3041](https://github.com/ROCm/ATOM/pull/3041) | [Bugfix][Qwen3.5] Give image prompts embedding spans so pref... | @syang-genai | open | 2026-11-05 | 2026-11-30 |
| [#3975](https://github.com/ROCm/ATOM/pull/3975) | [Draft][Feat] ATOMesh + vllm moriio WRITE mode | @tjtanaa | draft | 2026-11-30 | 2026-11-30 |
| [#3833](https://github.com/ROCm/ATOM/pull/3833) | Default ATOM_MORI_V2 to on for gfx1250 | @lirui927 | draft | 2026-11-25 | 2026-11-30 |
| [#2959](https://github.com/ROCm/ATOM/pull/2959) | [Kimi-K3] Midstep KDA state checkpoints from the FlashKDA re... | @davzhuAMD | open | 2026-11-03 | 2026-11-27 |
| [#3761](https://github.com/ROCm/ATOM/pull/3761) | Atom plugin poc | @demonsan | draft | 2026-11-24 | 2026-11-27 |
| [#3934](https://github.com/ROCm/ATOM/pull/3934) | perf(lm-head): TDM-streamed LM head for decode rows on gfx12... | @XiaobingSuper | draft | 2026-11-27 | 2026-11-27 |
| [#3935](https://github.com/ROCm/ATOM/pull/3935) | [MiniMax-M3.1] gfx1250 C4 decode launches under mono/gfx1250... | @XiaobingSuper | draft | 2026-11-27 | 2026-11-27 |
| [#3931](https://github.com/ROCm/ATOM/pull/3931) | perf(minimax-m3): opt-in FlyDSL decode indexer on the NVFP4 ... | @lirui927 | draft | 2026-11-27 | 2026-11-27 |
| [#3367](https://github.com/ROCm/ATOM/pull/3367) | ci(atomesh): kv_events suite — GLM-5.2 1P1D agentic cells ro... | @wanzhenchn | draft | 2026-11-15 | 2026-11-27 |
| [#3636](https://github.com/ROCm/ATOM/pull/3636) | Restore Kimi-K3.1 token graphs and qualify zero-addend stora... | @whx-sjtu | open | 2026-11-20 | 2026-11-27 |
| [#3923](https://github.com/ROCm/ATOM/pull/3923) | [PP] Draft K3 same-host IPC transport with CPU completion me... | @ZLkanyo009 | draft | 2026-11-27 | 2026-11-27 |
| [#3643](https://github.com/ROCm/ATOM/pull/3643) | ci(sglang): add MI308 Qwen3.8 and Qwen3.5 PTPC cases (base, ... | @yicyang | draft | 2026-11-20 | 2026-11-27 |
| [#3905](https://github.com/ROCm/ATOM/pull/3905) | [PP] Opt in to receiving stage tensors on a separate stream | @ZLkanyo009 | draft | 2026-11-26 | 2026-11-26 |
| [#3897](https://github.com/ROCm/ATOM/pull/3897) | [MiniMax-M3] TP 1 norms write the native MXFP8 linear's inpu... | @lirui927 | draft | 2026-11-26 | 2026-11-26 |
| [#3638](https://github.com/ROCm/ATOM/pull/3638) | Port Kimi column-tail and auxiliary dataflow to main | @whx-sjtu | open | 2026-11-20 | 2026-11-26 |
| [#3886](https://github.com/ROCm/ATOM/pull/3886) | feat(kv): umbp_pool under tensor-parallel attention, and for... | @TianDi101 | draft | 2026-11-26 | 2026-11-26 |
| [#1926](https://github.com/ROCm/ATOM/pull/1926) | perf(eplb): remove shared-expert cold-start and decode overh... | @JiaoliangYu | open | 2026-08-17 | 2026-11-26 |
| [#3540](https://github.com/ROCm/ATOM/pull/3540) | fix(tests): the freeze, load-counter and Mooncake-port tests... | @PerryZhang01 | open | 2026-11-19 | 2026-11-26 |
| [#3845](https://github.com/ROCm/ATOM/pull/3845) | feat(eplb): gate-permute EPLB with a swap policy, no redunda... | @zhiding512 | draft | 2026-11-25 | 2026-11-26 |
| [#3794](https://github.com/ROCm/ATOM/pull/3794) | [MiniMax-M3.1] TP1 prefill: aiter qknorm_v3 for the q/k/inde... | @Jasen2201 | draft | 2026-11-24 | 2026-11-25 |
| [#3795](https://github.com/ROCm/ATOM/pull/3795) | [MiniMax-M3.1] Token-tiled sparse prefill attention at TP1 f... | @Jasen2201 | draft | 2026-11-24 | 2026-11-25 |
| [#3801](https://github.com/ROCm/ATOM/pull/3801) | [MiniMax-M3.1] DSpark draft context K/V at TP1: one stacked ... | @Jasen2201 | draft | 2026-11-24 | 2026-12-02 |
| [#3857](https://github.com/ROCm/ATOM/pull/3857) | NVFP4 MLA decode: KV-only update and Q RoPE in the decoder b... | @JiaoliangYu | draft | 2026-11-25 | 2026-11-25 |
| [#2855](https://github.com/ROCm/ATOM/pull/2855) | perf(attn): unified attention for prefix-hit FP8 prefill + s... | @ZhiweiYan-96 | draft | 2026-10-30 | 2026-11-25 |
| [#2854](https://github.com/ROCm/ATOM/pull/2854) | Qwen3.5 MTP: gather the fc output with aiter's custom all-ga... | @ZhiweiYan-96 | draft | 2026-10-30 | 2026-11-25 |
| [#2853](https://github.com/ROCm/ATOM/pull/2853) | Qwen3.5 MTP: capture draft mid-steps (MRoPE opt-in) and reus... | @ZhiweiYan-96 | draft | 2026-10-30 | 2026-11-25 |
| [#2852](https://github.com/ROCm/ATOM/pull/2852) | perf(qwen3.5): prefill all-reduce + norm via INT4 quick-redu... | @ZhiweiYan-96 | draft | 2026-10-30 | 2026-11-25 |
| [#2851](https://github.com/ROCm/ATOM/pull/2851) | perf(qwen3.5): compute the GDN gate inside the ReplaySSM ker... | @ZhiweiYan-96 | draft | 2026-10-30 | 2026-11-25 |
| [#2845](https://github.com/ROCm/ATOM/pull/2845) | perf(flydsl pa_decode): head-256 batch-1/2 plan ceiling and ... | @ZhiweiYan-96 | draft | 2026-10-30 | 2026-11-25 |
| [#2843](https://github.com/ROCm/ATOM/pull/2843) | fix(attention): keep MTP-5 decode on FlyDSL pa_decode past t... | @ZhiweiYan-96 | draft | 2026-10-30 | 2026-11-25 |
| [#2842](https://github.com/ROCm/ATOM/pull/2842) | fix(state checkpoints): keep block 0 a zero null page and ze... | @ZhiweiYan-96 | draft | 2026-10-30 | 2026-11-25 |
| [#2726](https://github.com/ROCm/ATOM/pull/2726) | fix(dsv4): make Mono refusal safe and bound peer waits | @yifehuan | draft | 2026-10-26 | 2026-11-25 |
| [#2585](https://github.com/ROCm/ATOM/pull/2585) | Test ATOM accuracy on DI MI350X8 runner | @gyohuangxin | draft | 2026-10-15 | 2026-11-25 |
| [#2222](https://github.com/ROCm/ATOM/pull/2222) | perf(loader): separate streaming and drain concurrency | @JiaoliangYu | draft | 2026-09-14 | 2026-11-25 |
| [#1952](https://github.com/ROCm/ATOM/pull/1952) | perf(dsv4): let low-concurrency serving turn the side stream... | @zufayu | draft | 2026-08-19 | 2026-11-25 |
| [#3762](https://github.com/ROCm/ATOM/pull/3762) | fix(pd): a failed Mooncake write frees prefill's pages, and ... | @Phi-C | open | 2026-11-24 | 2026-11-25 |
| [#3832](https://github.com/ROCm/ATOM/pull/3832) | PP: receive and send stage payloads through resident row-bou... | @lirui927 | draft | 2026-11-25 | 2026-11-25 |
| [#3554](https://github.com/ROCm/ATOM/pull/3554) | [MLA] [gfx1250] Write BF16 prefill K/V in final layout | @XiaobingSuper | draft | 2026-11-19 | 2026-11-25 |
| [#3702](https://github.com/ROCm/ATOM/pull/3702) | perf(offload): ship in-process LMCache saves as pre-hashed c... | @XiaobingSuper | draft | 2026-11-23 | 2026-11-25 |
| [#3711](https://github.com/ROCm/ATOM/pull/3711) | perf(minimax-m3): merge the NVFP4 sparse decode's top-k wind... | @XiaobingSuper | draft | 2026-11-23 | 2026-11-25 |
| [#3827](https://github.com/ROCm/ATOM/pull/3827) | [MiniMax-M3.1] P/D prefill producer under PP: small prefill ... | @Jasen2201 | draft | 2026-11-25 | 2026-11-25 |
| [#3826](https://github.com/ROCm/ATOM/pull/3826) | [MiniMax-M3.1] Startup warmup: build the step-size and atten... | @Jasen2201 | draft | 2026-11-25 | 2026-11-25 |
| [#3825](https://github.com/ROCm/ATOM/pull/3825) | [MiniMax-M3.1] gfx950 prefill top-k selector: rows of at mos... | @Jasen2201 | draft | 2026-11-25 | 2026-11-25 |
| [#3824](https://github.com/ROCm/ATOM/pull/3824) | [MiniMax-M3.1] Token-tiled prefill steps select without the ... | @Jasen2201 | draft | 2026-11-25 | 2026-11-25 |
| [#3823](https://github.com/ROCm/ATOM/pull/3823) | [MiniMax-M3.1] Token-tiled prefill: the step's row and tile ... | @Jasen2201 | draft | 2026-11-25 | 2026-11-25 |
| [#3822](https://github.com/ROCm/ATOM/pull/3822) | [MiniMax-M3.1] Token-tiled sparse prefill up to 64K context | @Jasen2201 | draft | 2026-11-25 | 2026-11-25 |
| [#3797](https://github.com/ROCm/ATOM/pull/3797) | [MiniMax-M3.1] TP1 prefill: MXFP8 GEMMs read preshuffled e8m... | @Jasen2201 | draft | 2026-11-24 | 2026-12-02 |
| [#3793](https://github.com/ROCm/ATOM/pull/3793) | [MiniMax-M3.1] FP8 index prefill: aiter's fused scorer + top... | @Jasen2201 | draft | 2026-11-24 | 2026-11-25 |
| [#3792](https://github.com/ROCm/ATOM/pull/3792) | [MiniMax-M3.1] FP8 index prefill: one fixed score workspace ... | @Jasen2201 | draft | 2026-11-24 | 2026-11-25 |
| [#3555](https://github.com/ROCm/ATOM/pull/3555) | fix(sglang): support R-Fork (remote_instance) loading for Qw... | @yicyang | open | 2026-11-19 | 2026-11-25 |
| [#3763](https://github.com/ROCm/ATOM/pull/3763) | [Qwen3.8-Flash-Next] Run the QSA FlyDSL prefill attention un... | @zovonoir | open | 2026-11-24 | 2026-11-25 |
| [#3645](https://github.com/ROCm/ATOM/pull/3645) | perf(dsv41): DEP8 kernel/model integration and BF16 guards (... | @xytpai | draft | 2026-11-20 | 2026-11-24 |
| [#3639](https://github.com/ROCm/ATOM/pull/3639) | perf(dsv41): fuse draft embedding gather, indices and block ... | @xytpai | draft | 2026-11-20 | 2026-11-24 |
| [#2747](https://github.com/ROCm/ATOM/pull/2747) | docs(recipe): MiniMax-M3.1-Flash TP4 + DSpark AgentX recipe | @zhuyuhua-v | open | 2026-10-27 | 2026-11-24 |
| [#3779](https://github.com/ROCm/ATOM/pull/3779) | docs(recipes): GLM-5.3-Flash serves with fp8 KV, since bf16 ... | @PerryZhang01 | draft | 2026-11-24 | 2026-11-24 |
| [#3780](https://github.com/ROCm/ATOM/pull/3780) | feat(eplb): gate-permute swap-policy options for a high deco... | @xytpai | draft | 2026-11-24 | 2026-11-24 |
| [#3164](https://github.com/ROCm/ATOM/pull/3164) | [DSV4.1] Fuse the FP8 shared expert into the MXFP4 MoE under... | @JiaoliangYu | open | 2026-11-10 | 2026-11-24 |
| [#3151](https://github.com/ROCm/ATOM/pull/3151) | [Config] Resolve parallel mapping before worker initializati... | @JiaoliangYu | open | 2026-11-10 | 2026-11-24 |
| [#2499](https://github.com/ROCm/ATOM/pull/2499) | [MoonEP] Balance MegaMoE prefill with MoonEP | @JiaoliangYu | open | 2026-10-08 | 2026-11-24 |
| [#2760](https://github.com/ROCm/ATOM/pull/2760) | [DSpark][DCP] Allow speculative decode with DCP on gfx1250's... | @gbyu-amd | open | 2026-10-27 | 2026-11-24 |
| [#3771](https://github.com/ROCm/ATOM/pull/3771) | [gfx1250] Route FP16/BF16 ReplaySSM checkpoints to AITER | @gbyu-amd | draft | 2026-11-24 | 2026-11-24 |
| [#3766](https://github.com/ROCm/ATOM/pull/3766) | feat(offload): lazy LMCache save policy that stores what HBM... | @lirui927 | draft | 2026-11-24 | 2026-11-24 |
| [#3725](https://github.com/ROCm/ATOM/pull/3725) | fix(pd): raise the RLIMIT_MEMLOCK soft limit to the hard lim... | @Jasen2201 | open | 2026-11-23 | 2026-11-24 |
| [#1834](https://github.com/ROCm/ATOM/pull/1834) | [ATOM SGL] [bug fix]fix glm52 regression | @ZhiweiYan-96 | draft | 2026-08-07 | 2026-11-23 |
| [#1891](https://github.com/ROCm/ATOM/pull/1891) | [ATOM SGL] fix ci error | @ZhiweiYan-96 | draft | 2026-08-13 | 2026-11-23 |
| [#3159](https://github.com/ROCm/ATOM/pull/3159) | fix(api): take Kimi-K3 chat prompt ids from its tokenizer's ... | @ZhiweiYan-96 | draft | 2026-11-10 | 2026-11-23 |
| [#3608](https://github.com/ROCm/ATOM/pull/3608) | feat(scheduler): add the protect prefill admit policy | @ZhiweiYan-96 | draft | 2026-11-20 | 2026-11-23 |
| [#3694](https://github.com/ROCm/ATOM/pull/3694) | [Kimi-K3][PP] A per-stage store for PP state checkpoints | @zejunchen-zejun | open | 2026-11-22 | 2026-11-23 |
| [#3705](https://github.com/ROCm/ATOM/pull/3705) | perf(minimax-m3): MoE front on the sequence-parallel owner r... | @XiaobingSuper | draft | 2026-11-23 | 2026-11-23 |
| [#3683](https://github.com/ROCm/ATOM/pull/3683) | perf(minimax-m3): sequence-parallel residual for prefill-siz... | @XiaobingSuper | draft | 2026-11-21 | 2026-11-23 |
| [#3627](https://github.com/ROCm/ATOM/pull/3627) | feat(mesh): RL control plane 3/3 — selector and control fan-... | @junyyang-amd | open | 2026-11-20 | 2026-11-23 |
| [#3623](https://github.com/ROCm/ATOM/pull/3623) | feat(mesh): RL control plane 2/3 — per-worker engine proxy b... | @junyyang-amd | open | 2026-11-20 | 2026-11-23 |
| [#3693](https://github.com/ROCm/ATOM/pull/3693) | kimi_k3: 64-bit row offsets in the SiTUv2-and-mul kernel | @zejunchen-zejun | open | 2026-11-22 | 2026-11-23 |
| [#3458](https://github.com/ROCm/ATOM/pull/3458) | [DSV4.1][gfx950] TP8 decode step in FlyDSL  | @yifehuan | draft | 2026-11-17 | 2026-11-23 |
| [#3697](https://github.com/ROCm/ATOM/pull/3697) | state checkpoints: LRU policy for an anchor's first restore ... | @zejunchen-zejun | open | 2026-11-22 | 2026-11-23 |
| [#3634](https://github.com/ROCm/ATOM/pull/3634) | [MiniMax-M3] NVFP4 sparse attention writes o_proj's MXFP8 in... | @lirui927 | draft | 2026-11-20 | 2026-11-23 |
| [#3650](https://github.com/ROCm/ATOM/pull/3650) | [ATOMesh] Add GLM-5.3-Quark-MXFP4-AttnFP8 disagg tests | @itej89 | open | 2026-11-21 | 2026-11-23 |
| [#3696](https://github.com/ROCm/ATOM/pull/3696) | fix(compile): key the torch.compile cache by each PP stage's... | @zejunchen-zejun | open | 2026-11-22 | 2026-11-23 |
| [#3594](https://github.com/ROCm/ATOM/pull/3594) | [PP] Run one pipeline's stages on several nodes (multi-node ... | @zejunchen-zejun | draft | 2026-11-19 | 2026-11-22 |
| [#3565](https://github.com/ROCm/ATOM/pull/3565) | feat(mesh): RL control plane 1/3 — /v1/rl read routes, capab... | @junyyang-amd | open | 2026-11-19 | 2026-11-21 |
| [#2894](https://github.com/ROCm/ATOM/pull/2894) | feat(kimi-k3): add gfx1250 monokernel | @XiaobingSuper | draft | 2026-11-02 | 2026-11-21 |
| [#3648](https://github.com/ROCm/ATOM/pull/3648) | profiler: clear inherited ROCPROFILER_REGISTER_LIBRARY befor... | @vecheruk-amd | open | 2026-11-20 | 2026-11-21 |
| [#3656](https://github.com/ROCm/ATOM/pull/3656) | [draft][PD][Kimi-K3] moriio: PP prefill producer for TP/DCP/... | @zejunchen-zejun | draft | 2026-11-21 | 2026-11-21 |
| [#3362](https://github.com/ROCm/ATOM/pull/3362) | [gfx1250] KDA Decode with AITER fused gating on GFX1250 | @Liang-jianhao97 | open | 2026-11-15 | 2026-11-21 |
| [#3336](https://github.com/ROCm/ATOM/pull/3336) | fix(dspark): keep the GQA draft's per-tensor KV scale out of... | @rbrugaro-amd | open | 2026-11-14 | 2026-11-21 |
| [#2112](https://github.com/ROCm/ATOM/pull/2112) | Adding support to define profiler window  | @devalshahamd | open | 2026-09-02 | 2026-11-20 |
| [#3572](https://github.com/ROCm/ATOM/pull/3572) | feat(pd): receive only the suffix past the decode's prefix, ... | @Jasen2201 | open | 2026-11-19 | 2026-11-20 |
| [#3529](https://github.com/ROCm/ATOM/pull/3529) | feat(plugins): capture and replay all ATOM plugin seams | @demonsan | draft | 2026-11-18 | 2026-11-20 |
| [#3641](https://github.com/ROCm/ATOM/pull/3641) | feat(mesh): split Entrypoints out of Mesh behind a token-lev... | @MengqingCao | draft | 2026-11-20 | 2026-11-20 |
| [#3551](https://github.com/ROCm/ATOM/pull/3551) | feat(moriio): move ReplaySSM records and cursor with the lin... | @Jasen2201 | open | 2026-11-19 | 2026-11-20 |
| [#3581](https://github.com/ROCm/ATOM/pull/3581) | [MiniMax-M3] NVFP4 sparse KV and FP4 index on gfx1250 (stack... | @lirui927 | draft | 2026-11-19 | 2026-11-20 |
| [#3424](https://github.com/ROCm/ATOM/pull/3424) | [PD] Share the KV staging and landing test fakes | @MengqingCao | draft | 2026-11-16 | 2026-11-20 |
| [#3446](https://github.com/ROCm/ATOM/pull/3446) | perf(dsv4): run the shared expert's SwiGLU and MXFP8 quant i... | @yhl-amd | open | 2026-11-16 | 2026-11-20 |
| [#3532](https://github.com/ROCm/ATOM/pull/3532) | ci(agentic): add the DSv4.1 DEP8 c256 cell (8192-token prefi... | @xytpai | open | 2026-11-19 | 2026-11-20 |
| [#3604](https://github.com/ROCm/ATOM/pull/3604) | feat(pd): Mooncake receives only the suffix past the decode'... | @rbrugaro-amd | draft | 2026-11-19 | 2026-11-19 |
| [#3479](https://github.com/ROCm/ATOM/pull/3479) | fix(pd): apply the decode reserve to every Mooncake P/D rece... | @Jasen2201 | open | 2026-11-17 | 2026-11-19 |
| [#3527](https://github.com/ROCm/ATOM/pull/3527) | fix(dsv41): launch the router GEMV through its compiled func... | @zhiding512 | draft | 2026-11-18 | 2026-11-19 |
| [#3520](https://github.com/ROCm/ATOM/pull/3520) | feat(plugins): v41.block.ffn capability carries the FFN modu... | @zhiding512 | draft | 2026-11-18 | 2026-11-18 |
| [#2656](https://github.com/ROCm/ATOM/pull/2656) | feat(qwen3.5): Qwen3.5-397B mono decode | @amd-weisun | open | 2026-10-20 | 2026-11-18 |
| [#1933](https://github.com/ROCm/ATOM/pull/1933) | ci: prefer commit-specific Aiter S3 manifest | @gyohuangxin | open | 2026-08-17 | 2026-11-18 |
| [#1601](https://github.com/ROCm/ATOM/pull/1601) | Fix(mxfp4): align activation quant rounding with Quark offli... | @thpereir | open | 2026-07-14 | 2026-11-18 |
| [#1890](https://github.com/ROCm/ATOM/pull/1890) | Fuse block-banking cat into attn_res kernel | @yanxuer-999 | open | 2026-08-13 | 2026-11-18 |
| [#3461](https://github.com/ROCm/ATOM/pull/3461) | perf(kimi-k3): fuse the KDA o_norm into the decode recurrenc... | @ZLkanyo009 | open | 2026-11-17 | 2026-11-18 |
| [#3503](https://github.com/ROCm/ATOM/pull/3503) | perf(kimi-k3): fuse the KDA o_norm into the decode recurrenc... | @ZLkanyo009 | draft | 2026-11-18 | 2026-11-18 |
| [#3505](https://github.com/ROCm/ATOM/pull/3505) | perf(kimi-k3): pick the E8M0 x_scale layout per T with its g... | @ZLkanyo009 | draft | 2026-11-18 | 2026-11-18 |
| [#3453](https://github.com/ROCm/ATOM/pull/3453) | perf(kimi-k3): remap attn-res programs to XCDs only from 512... | @ZLkanyo009 | open | 2026-11-17 | 2026-11-18 |
| [#3504](https://github.com/ROCm/ATOM/pull/3504) | perf(kimi-k3): remap attn-res programs to XCDs only from 512... | @ZLkanyo009 | draft | 2026-11-18 | 2026-11-18 |
| [#3502](https://github.com/ROCm/ATOM/pull/3502) | perf(kimi-k3): tile the gfx1250 E8M0 KDA o_norm by T | @ZLkanyo009 | draft | 2026-11-18 | 2026-11-18 |
| [#3452](https://github.com/ROCm/ATOM/pull/3452) | perf(kimi-k3): tile the gfx1250 E8M0 KDA o_norm by T | @ZLkanyo009 | open | 2026-11-17 | 2026-11-18 |
| [#2981](https://github.com/ROCm/ATOM/pull/2981) | Codex/deepinfer dp scheduler | @jiayyu | draft | 2026-11-04 | 2026-11-18 |
| [#2876](https://github.com/ROCm/ATOM/pull/2876) | [MiniMax-M3.1] Run the DSpark draft's MXFP8 linears on AITER... | @zhuyuhua-v | open | 2026-11-01 | 2026-11-18 |
| [#3483](https://github.com/ROCm/ATOM/pull/3483) | fix(dsv41 hi): sgpr_spill_ok resolves an explicit RESIDUAL | @xytpai | open | 2026-11-17 | 2026-11-18 |
| [#3082](https://github.com/ROCm/ATOM/pull/3082) | Share the DeepSeek-V4 target with SGLang's DSpark draft | @vbayanag | draft | 2026-11-06 | 2026-11-17 |
| [#3470](https://github.com/ROCm/ATOM/pull/3470) | feat(mooncake-store): Kimi-K3's KV and KDA state tier on the... | @Jasen2201 | draft | 2026-11-17 | 2026-11-17 |
| [#2620](https://github.com/ROCm/ATOM/pull/2620) | [GFX-1250][DP][Kimi-K3 DSpark] Pad the draft's block decode ... | @zejunchen-zejun | open | 2026-10-17 | 2026-11-17 |
| [#2621](https://github.com/ROCm/ATOM/pull/2621) | feat(offload): run lmcache_mp under multi-node DP with one l... | @zejunchen-zejun | open | 2026-10-17 | 2026-11-17 |
| [#1908](https://github.com/ROCm/ATOM/pull/1908) | Enable Cohere Command-R (CohereForCausalLM / Cohere2ForCausa... | @jatseng-ai | open | 2026-08-15 | 2026-11-17 |
| [#2301](https://github.com/ROCm/ATOM/pull/2301) | [Spec Decode] Add opt-in synthetic forward for forced accept... | @gbyu-amd | open | 2026-09-20 | 2026-11-17 |
| [#2152](https://github.com/ROCm/ATOM/pull/2152) | [CI] Add opt-in paired performance check for pull requests (... | @zufayu | draft | 2026-09-07 | 2026-11-17 |
| [#3454](https://github.com/ROCm/ATOM/pull/3454) | perf(kimi-k3): pick the E8M0 x_scale layout per T with its g... | @ZLkanyo009 | open | 2026-11-17 | 2026-11-18 |
| [#3049](https://github.com/ROCm/ATOM/pull/3049) | perf(minimax-m3): quantize the dense MLP activation in the S... | @lirui927 | draft | 2026-11-06 | 2026-11-17 |
| [#3399](https://github.com/ROCm/ATOM/pull/3399) | feat(plugins): boot-only v41.mono.install seam for a plugin ... | @zhiding512 | draft | 2026-11-16 | 2026-11-17 |
| [#1920](https://github.com/ROCm/ATOM/pull/1920) | Skip duplicate heavy CI runs for same PR SHA | @gyohuangxin | open | 2026-08-17 | 2026-11-17 |
| [#2355](https://github.com/ROCm/ATOM/pull/2355) | CI: allow overriding ATOM inference watchdog threshold | @gyohuangxin | open | 2026-09-22 | 2026-11-17 |
| [#3298](https://github.com/ROCm/ATOM/pull/3298) | test: cover PR welcome CI label table | @gyohuangxin | open | 2026-11-13 | 2026-11-16 |
| [#3193](https://github.com/ROCm/ATOM/pull/3193) | perf(dcp): merge decode partials with aiter's fused DCP merg... | @zejunchen-zejun | open | 2026-11-11 | 2026-11-16 |
| [#3389](https://github.com/ROCm/ATOM/pull/3389) | Fuse Kimi-K3.1's row-sharded MoE tail adds into one kernel | @whx-sjtu | open | 2026-11-16 | 2026-11-16 |
| [#3401](https://github.com/ROCm/ATOM/pull/3401) | Yzhou103/dsv41 planar followup 20261116 | @yzhou103 | draft | 2026-11-16 | 2026-11-16 |
| [#3400](https://github.com/ROCm/ATOM/pull/3400) | Send each DCP rank only the DSA top-k indices it owns | @whx-sjtu | draft | 2026-11-16 | 2026-11-16 |
| [#3199](https://github.com/ROCm/ATOM/pull/3199) | [MiniMax-M3.1] Fused all-reduce + Gemma RMSNorm writes qkv_p... | @zhuyuhua-v | draft | 2026-11-11 | 2026-11-16 |
| [#3398](https://github.com/ROCm/ATOM/pull/3398) | Kimi-K3: fold the KDA f_a gather into the block-FP8 activati... | @gbyu-amd | draft | 2026-11-16 | 2026-11-16 |
| [#3391](https://github.com/ROCm/ATOM/pull/3391) | Write Kimi-K3.1's whole prefill q_out from the absorb q-pack... | @whx-sjtu | open | 2026-11-16 | 2026-11-16 |
| [#3390](https://github.com/ROCm/ATOM/pull/3390) | Fail LLMEngine.generate when an engine core reports failure | @whx-sjtu | open | 2026-11-16 | 2026-11-16 |
| [#3373](https://github.com/ROCm/ATOM/pull/3373) | [gfx1250] Integrate AITER ReplaySSM KDA backend | @Liang-jianhao97 | open | 2026-11-15 | 2026-11-16 |
| [#3388](https://github.com/ROCm/ATOM/pull/3388) | Let Kimi-K3.1's DCP sparse decode take empty work items past... | @whx-sjtu | open | 2026-11-16 | 2026-11-16 |
| [#3188](https://github.com/ROCm/ATOM/pull/3188) | perf(engram): tune quantized UVA lookup geometry on gfx1250 | @amd-ruitang3 | open | 2026-11-11 | 2026-11-15 |
| [#2958](https://github.com/ROCm/ATOM/pull/2958) | Enable DSpark adaptive ragged verification | @ykamiset | open | 2026-11-03 | 2026-11-14 |
| [#2960](https://github.com/ROCm/ATOM/pull/2960) | [Kimi-K3] Prefill token graphs: the KDA/MLA backend takes a ... | @davzhuAMD | open | 2026-11-03 | 2026-11-14 |
| [#3351](https://github.com/ROCm/ATOM/pull/3351) | ReplaySSM: park the prefill record cursors without a device ... | @gbyu-amd | draft | 2026-11-14 | 2026-11-14 |
| [#3267](https://github.com/ROCm/ATOM/pull/3267) | feat(kv): pluggable KV pool backend, with MORI-UMBP owning t... | @TianDi101 | draft | 2026-11-12 | 2026-11-14 |
| [#3338](https://github.com/ROCm/ATOM/pull/3338) | ci: cover the Kimi-K3 DSpark GQA draft (accuracy entry + GPU... | @rbrugaro-amd | draft | 2026-11-14 | 2026-11-14 |
| [#3087](https://github.com/ROCm/ATOM/pull/3087) | refactor(mono): set FlyDSL's target arch through FLYDSL_GPU_... | @coderfeli | open | 2026-11-07 | 2026-11-14 |
| [#3100](https://github.com/ROCm/ATOM/pull/3100) | [kv_transfer] lmcache_mp: pass optional LMCache ATOM adapter... | @yhl-amd | open | 2026-11-09 | 2026-11-14 |
| [#3339](https://github.com/ROCm/ATOM/pull/3339) | feat(aiter-providers): a2a_gemm_fused provider rail + gated ... | @demonsan | draft | 2026-11-14 | 2026-11-14 |
| [#3084](https://github.com/ROCm/ATOM/pull/3084) | [SP] Fuse the MiniMax-M3 QKV GEMM with the Ulysses exchange ... | @whx-sjtu | draft | 2026-11-06 | 2026-11-14 |
| [#3332](https://github.com/ROCm/ATOM/pull/3332) | Kimi-K3: KDA prefill on the state pool in place (FlashKDA pa... | @gbyu-amd | draft | 2026-11-13 | 2026-11-13 |
| [#3330](https://github.com/ROCm/ATOM/pull/3330) | KDA ReplaySSM: optional HIP decode / verify step (ATOM_REPLA... | @gbyu-amd | draft | 2026-11-13 | 2026-11-13 |
| [#2873](https://github.com/ROCm/ATOM/pull/2873) | [Perf] Use finer gfx1250 index-score chunks for small decode... | @xytpai | open | 2026-10-31 | 2026-11-13 |
| [#3088](https://github.com/ROCm/ATOM/pull/3088) | [Docs] Add contributing guide, area contacts and review guid... | @zufayu | draft | 2026-11-07 | 2026-11-13 |
| [#3176](https://github.com/ROCm/ATOM/pull/3176) | [DSV4.1][gfx1250] Extend single-launch decode to C16 with FP... | @yifehuan | draft | 2026-11-10 | 2026-11-13 |
| [#2909](https://github.com/ROCm/ATOM/pull/2909) | feat(dsv41): carry the mHC residual in Mega-MHC's res_preshu... | @junhaha666 | draft | 2026-11-02 | 2026-11-13 |
| [#3258](https://github.com/ROCm/ATOM/pull/3258) | perf(kda): reuse Conv1D state and input registers for decode | @yanxuer-999 | draft | 2026-11-12 | 2026-11-12 |
| [#3251](https://github.com/ROCm/ATOM/pull/3251) | feat(minimax-m3): read DSpark taps from the next layer all-r... | @zhuyuhua-v | draft | 2026-11-12 | 2026-11-12 |
| [#2557](https://github.com/ROCm/ATOM/pull/2557) | fix(mla): plan persistent decode over the rows q/o have | @gbyu-amd | open | 2026-10-13 | 2026-11-12 |
| [#2947](https://github.com/ROCm/ATOM/pull/2947) | Qsa index scorer/stage2 | @demonsan | draft | 2026-11-03 | 2026-11-12 |
| [#2990](https://github.com/ROCm/ATOM/pull/2990) | [Kimi-K3] Video inputs with chunked prefill and bounded visi... | @IvanShan177 | open | 2026-11-04 | 2026-11-12 |
| [#2511](https://github.com/ROCm/ATOM/pull/2511) | feat(attention): add BLASST block skipping to the Triton pre... | @amd-sonsingh | open | 2026-10-10 | 2026-11-12 |
| [#3220](https://github.com/ROCm/ATOM/pull/3220) | feat(mla): packed FP4 KV cache (MXFP4 / NVFP4) for the gfx12... | @ppalanga | draft | 2026-11-11 | 2026-11-11 |
| [#3219](https://github.com/ROCm/ATOM/pull/3219) | fix(mla): pass the Triton decode only the sequences that own... | @ppalanga | draft | 2026-11-11 | 2026-11-11 |
| [#3144](https://github.com/ROCm/ATOM/pull/3144) | [GFX1250][MOE]iod weight preshuffle | @Zzz9990 | open | 2026-11-10 | 2026-11-11 |
| [#3125](https://github.com/ROCm/ATOM/pull/3125) | [kv_transfer] lmcache_mp: name prompts by LMCache chunk hash... | @yhl-amd | open | 2026-11-09 | 2026-11-11 |
| [#3214](https://github.com/ROCm/ATOM/pull/3214) | feat(minimax-m3): run the M3.1 shared gate_up GEMM inside th... | @zhuyuhua-v | draft | 2026-11-11 | 2026-11-11 |
| [#2679](https://github.com/ROCm/ATOM/pull/2679) | refactor(qsa): use aiter QSA kernels instead of vendored cop... | @mengfei-jiang | open | 2026-10-23 | 2026-11-11 |
| [#3205](https://github.com/ROCm/ATOM/pull/3205) | feat(minimax-m3): M3.1 decode router sharing a launch with t... | @zhuyuhua-v | draft | 2026-11-11 | 2026-11-11 |
| [#3207](https://github.com/ROCm/ATOM/pull/3207) | feat(minimax-m3): fold the M3.1 shared expert output into th... | @zhuyuhua-v | draft | 2026-11-11 | 2026-11-11 |
| [#3198](https://github.com/ROCm/ATOM/pull/3198) | [MiniMax-M3.1] Fuse SwiGLU-OAI with the MXFP8 quant of down_... | @zhuyuhua-v | draft | 2026-11-11 | 2026-11-11 |
| [#3195](https://github.com/ROCm/ATOM/pull/3195) | [MiniMax-M3.1] One-launch decode router (GEMV + top-4 gate +... | @zhuyuhua-v | draft | 2026-11-11 | 2026-11-11 |
| [#2728](https://github.com/ROCm/ATOM/pull/2728) | Fix speculative block table capacity | @azaidy | open | 2026-10-26 | 2026-11-11 |
| [#2729](https://github.com/ROCm/ATOM/pull/2729) | Fix GDN draft metadata | @azaidy | open | 2026-10-26 | 2026-11-11 |
| [#2043](https://github.com/ROCm/ATOM/pull/2043) | [Feat] Conform MiniMax-M3 serving to OpenAI API | @kliuae | open | 2026-08-26 | 2026-11-11 |
| [#1973](https://github.com/ROCm/ATOM/pull/1973) | Qwen38 accuracy | @PerryZhang01 | open | 2026-08-20 | 2026-11-11 |
| [#2689](https://github.com/ROCm/ATOM/pull/2689) | perf(qwen3_5): use the fused GDN in_proj GEMM on Quark MXFP4... | @ahmed-bsod | open | 2026-10-23 | 2026-11-11 |
| [#2555](https://github.com/ROCm/ATOM/pull/2555) | perf(deepseek_v41): MI308 gfx942 enablement and decode for V... | @zhangxinyuanliuhengyu | open | 2026-10-13 | 2026-11-11 |
| [#2730](https://github.com/ROCm/ATOM/pull/2730) | Integrate AITER fused MoE routing | @azaidy | open | 2026-10-26 | 2026-11-11 |
| [#2939](https://github.com/ROCm/ATOM/pull/2939) | [MoE] ATOM_MEGA_COMBINE_WIRE applies to decode steps too | @yanboshao | draft | 2026-11-03 | 2026-11-11 |
| [#2358](https://github.com/ROCm/ATOM/pull/2358) | chore: add security scanning workflows | @haribabug | open | 2026-09-22 | 2026-11-10 |
| [#3114](https://github.com/ROCm/ATOM/pull/3114) | feat(gemm_fusion): route MiniMax-M3 SP QKV through aiter.sp_... | @demonsan | draft | 2026-11-09 | 2026-11-10 |
| [#3124](https://github.com/ROCm/ATOM/pull/3124) | fix(api): keep structured-output extras optional at startup | @jiayyu | draft | 2026-11-09 | 2026-11-09 |
| [#1937](https://github.com/ROCm/ATOM/pull/1937) | perf(mtp): defer draft proposal publication | @yhl-amd | open | 2026-08-18 | 2026-11-09 |
| [#2698](https://github.com/ROCm/ATOM/pull/2698) | perf(qwen3.5): one-kernel GDN decode on gfx1250 | @ahmed-bsod | open | 2026-10-24 | 2026-11-09 |
| [#2662](https://github.com/ROCm/ATOM/pull/2662) | feat(mono): Qwen3.8-Flash-Next mono decode | @ssharma4-amd | open | 2026-10-21 | 2026-11-09 |
| [#2403](https://github.com/ROCm/ATOM/pull/2403) | fix(gdn): store the temporal state in the checkpoint's mamba... | @eky-amd | open | 2026-09-25 | 2026-11-09 |
| [#2406](https://github.com/ROCm/ATOM/pull/2406) | fix(offload): include exception type in dense lookup warning... | @kvnloo | open | 2026-09-25 | 2026-11-09 |
| [#2286](https://github.com/ROCm/ATOM/pull/2286) | [FlyDSL] [Gfx1250] mega moe stage1 gfx1250 no overlap | @XingerZhu | open | 2026-09-18 | 2026-11-09 |
| [#2243](https://github.com/ROCm/ATOM/pull/2243) | Size the staging pack grid by the bytes it moves, not the wi... | @PerryZhang01 | open | 2026-09-15 | 2026-11-09 |
| [#1551](https://github.com/ROCm/ATOM/pull/1551) | [sglang+atom] Fix radix-cache crash on MiniMax-M3 | @ningding01 | open | 2026-07-10 | 2026-11-09 |
| [#3081](https://github.com/ROCm/ATOM/pull/3081) | [DO NOT MERGE] [gfx1250][GDN] Prefill chain: conv1d, fused K... | @Boss2002n | draft | 2026-11-06 | 2026-11-06 |
| [#2997](https://github.com/ROCm/ATOM/pull/2997) | feat(mesh): defer ATOM Decode placement until Prefill handof... | @ZhangLirong-amd | draft | 2026-11-04 | 2026-11-06 |
| [#2381](https://github.com/ROCm/ATOM/pull/2381) | [Performance] Reduce TP host-control overhead for C16 | @yhl-amd | draft | 2026-09-24 | 2026-11-06 |
| [#2973](https://github.com/ROCm/ATOM/pull/2973) | [GFX1250][K3][LMCache] Enable LMCache MP for K3 TP8DCP8 on G... | @zejunchen-zejun | draft | 2026-11-04 | 2026-11-05 |
| [#3031](https://github.com/ROCm/ATOM/pull/3031) | [Kimi-K3] docs(recipes): Kimi-K3.1 AgentX recipe on MI355X | @zhuyuhua-v | draft | 2026-11-05 | 2026-11-05 |
| [#3014](https://github.com/ROCm/ATOM/pull/3014) | [DO NOT MERGE] [gfx1250][GDN] chunk_h: last-gate lookup, per... | @Boss2002n | draft | 2026-11-04 | 2026-11-04 |
| [#3010](https://github.com/ROCm/ATOM/pull/3010) | [DO NOT MERGE] [gfx1250][GDN] Fuse KKT + gating into the Glu... | @Boss2002n | draft | 2026-11-04 | 2026-11-04 |
| [#3008](https://github.com/ROCm/ATOM/pull/3008) | [DO NOT MERGE] [gfx1250][GDN] Persistent Gluon conv1d for pr... | @Boss2002n | draft | 2026-11-04 | 2026-11-04 |
| [#3012](https://github.com/ROCm/ATOM/pull/3012) | [DO NOT MERGE] [gfx1250][GDN] chunk_o: K32 q.h panels, V in ... | @Boss2002n | draft | 2026-11-04 | 2026-11-04 |
| [#2970](https://github.com/ROCm/ATOM/pull/2970) | [Qwen3.5] Fused TP4 decode MoE half in one persistent kernel... | @vgokhale | draft | 2026-11-04 | 2026-11-04 |
| [#2998](https://github.com/ROCm/ATOM/pull/2998) | [DSV4.1] Bucket decoder tails by DP final-prefill request co... | @JiaoliangYu | draft | 2026-11-04 | 2026-11-04 |
| [#2996](https://github.com/ROCm/ATOM/pull/2996) | perf(kimi-k3): quantize the shared qkv_a / g_proj input once | @qichu-yun | draft | 2026-11-04 | 2026-11-04 |
| [#2976](https://github.com/ROCm/ATOM/pull/2976) | perf(kimi-k3): no k copy before the DFlash draft's context k... | @davzhuAMD | draft | 2026-11-04 | 2026-11-04 |
| [#2975](https://github.com/ROCm/ATOM/pull/2975) | perf(dspark): one-launch draft KV addressing (context slots ... | @davzhuAMD | draft | 2026-11-04 | 2026-11-04 |
| [#2968](https://github.com/ROCm/ATOM/pull/2968) | [DO NOT MERGE] [Qwen3.5][GDN] chunk_h paired TDM loads + chu... | @Boss2002n | draft | 2026-11-04 | 2026-11-04 |
| [#2967](https://github.com/ROCm/ATOM/pull/2967) | [DO NOT MERGE] [Qwen3.5][GDN] Gluon inverse/WY kernel for gf... | @Boss2002n | draft | 2026-11-04 | 2026-11-04 |
| [#2966](https://github.com/ROCm/ATOM/pull/2966) | [DO NOT MERGE] [Qwen3.5][GDN] Gates inside the KKT kernel (A... | @Boss2002n | draft | 2026-11-04 | 2026-11-04 |
| [#2963](https://github.com/ROCm/ATOM/pull/2963) | [GDN] Write the linear-attention output into the graph buffe... | @Boss2002n | draft | 2026-11-04 | 2026-11-04 |
| [#2901](https://github.com/ROCm/ATOM/pull/2901) | feat(docker): move the ROCm 10 line from 10.0.0 to 10.1.0 (H... | @junyyang-amd | draft | 2026-11-02 | 2026-11-03 |
| [#2899](https://github.com/ROCm/ATOM/pull/2899) | [MLA] Opt-in FP8 prefill attention on gfx1250: ASM or FlyDSL | @gbyu-amd | draft | 2026-11-02 | 2026-11-03 |
| [#1995](https://github.com/ROCm/ATOM/pull/1995) | [ATOM] add persistent path for DCP GLM5.2 | @zhuyuhua-v | open | 2026-08-24 | 2026-11-03 |
| [#2673](https://github.com/ROCm/ATOM/pull/2673) | feat(eplb): add step_peak placement policy | @HaonanWang98 | open | 2026-10-22 | 2026-11-03 |
| [#2887](https://github.com/ROCm/ATOM/pull/2887) | optimize dsv4 flash opt | @binding7012 | draft | 2026-11-01 | 2026-11-03 |
| [#2806](https://github.com/ROCm/ATOM/pull/2806) | [GDN] Fix the KV cache writes of the Gemma Q/K norm + RoPE p... | @Boss2002n | draft | 2026-10-29 | 2026-11-02 |
| [#2860](https://github.com/ROCm/ATOM/pull/2860) | feat(v41): replay the decoder graph on over-band prefills (o... | @carlushuang | draft | 2026-10-30 | 2026-11-02 |
| [#2744](https://github.com/ROCm/ATOM/pull/2744) | [MiniMax-M3.1] FP4 index cache and NVFP4 sparse KV cache | @zhuyuhua-v | open | 2026-10-27 | 2026-11-02 |
| [#2848](https://github.com/ROCm/ATOM/pull/2848) | feat(eplb): add DeepInfer hot expert selection | @JiaoliangYu | open | 2026-10-30 | 2026-11-02 |
| [#2858](https://github.com/ROCm/ATOM/pull/2858) | Fix standalone Inductor/Triton cache persistence across cont... | @xytpai | open | 2026-10-30 | 2026-11-02 |
| [#2815](https://github.com/ROCm/ATOM/pull/2815) | Enable prefix caching for DeepSeek V4 Mono decode | @yifehuan | open | 2026-10-29 | 2026-11-01 |
| [#2881](https://github.com/ROCm/ATOM/pull/2881) | [gfx1250] GemmaRMSNorm: aiter Gluon fused_rmsnorm_add in pla... | @Boss2002n | draft | 2026-11-01 | 2026-11-01 |
| [#2880](https://github.com/ROCm/ATOM/pull/2880) | [gfx1250] Triton MoE over MegaMoE: SwiGLU clamp default 0.0 ... | @Boss2002n | draft | 2026-11-01 | 2026-11-01 |
| [#2563](https://github.com/ROCm/ATOM/pull/2563) | feat(eplb): decode expert swap | @JiaoliangYu | open | 2026-10-14 | 2026-10-31 |
| [#2826](https://github.com/ROCm/ATOM/pull/2826) | [gfx1250] Qwen3.5: o_proj / out_proj + all-reduce + RMSNorm ... | @Boss2002n | draft | 2026-10-29 | 2026-10-30 |
| [#2805](https://github.com/ROCm/ATOM/pull/2805) | [gfx1250] Qwen3.5: Q/K norm + MRoPE + KV cache write in one ... | @Boss2002n | draft | 2026-10-29 | 2026-10-30 |
| [#2793](https://github.com/ROCm/ATOM/pull/2793) | [Triton/Gluon] [GFX12] Add spec_decode flag To Unified Atten... | @k50112113 | draft | 2026-10-28 | 2026-10-30 |
| [#2840](https://github.com/ROCm/ATOM/pull/2840) | feat(dsv41): add gfx1250 mono backend and separate architect... | @yifehuan | draft | 2026-10-30 | 2026-10-30 |
| [#2838](https://github.com/ROCm/ATOM/pull/2838) | [MiniMax M3.1] Add PP4-to-DCP4 Mooncake KV transfer and targ... | @MengqingCao | draft | 2026-10-30 | 2026-10-30 |
| [#2439](https://github.com/ROCm/ATOM/pull/2439) | add more MP LMCache instructions hosting Kimi-K3 from vllm A... | @linsun12 | open | 2026-09-30 | 2026-10-30 |
| [#2797](https://github.com/ROCm/ATOM/pull/2797) | [ATOM] scheduler: one checkpoint-demand cut per prefix per a... | @vgokhale | open | 2026-10-28 | 2026-10-29 |
| [#2802](https://github.com/ROCm/ATOM/pull/2802) | [gfx1250] Qwen3.5: Q/K norm + MRoPE in one aiter kernel | @Boss2002n | draft | 2026-10-28 | 2026-10-28 |
| [#2795](https://github.com/ROCm/ATOM/pull/2795) | [gfx1250] Qwen3.5 MTP under DP attention + EP | @Boss2002n | draft | 2026-10-28 | 2026-10-28 |
| [#2794](https://github.com/ROCm/ATOM/pull/2794) | [gfx1250] Qwen3.5 MoE MXFP4 bring-up (TP1/TP4/EP4) | @Boss2002n | draft | 2026-10-28 | 2026-10-28 |
| [#2720](https://github.com/ROCm/ATOM/pull/2720) | perf(dspark): drop the per-step host sync; measure SPS at st... | @ZhangLirong-amd | open | 2026-10-26 | 2026-10-28 |
| [#2750](https://github.com/ROCm/ATOM/pull/2750) | [MiniMax-M3.1] Add TP4 P/D Mooncake Store benchmarks and NVF... | @MengqingCao | draft | 2026-10-27 | 2026-10-28 |
| [#2141](https://github.com/ROCm/ATOM/pull/2141) | feat: add GLM-5.3-Flash multimodal support | @NJROCmLab | open | 2026-09-04 | 2026-10-28 |
| [#2749](https://github.com/ROCm/ATOM/pull/2749) | fix(docker): multi-arch SGLang+ATOM image path for gfx942/gf... | @zhangxinyuanliuhengyu | open | 2026-10-27 | 2026-10-28 |
| [#2658](https://github.com/ROCm/ATOM/pull/2658) | EAGLE3 speculative decoding support for LLama/Qwen3 models | @kyle-hoffmeyer | open | 2026-10-20 | 2026-10-28 |
| [#2763](https://github.com/ROCm/ATOM/pull/2763) | feat(api): add idle prefix cache reset endpoint | @JiaoliangYu | draft | 2026-10-27 | 2026-10-27 |
| [#2061](https://github.com/ROCm/ATOM/pull/2061) | Glm5.3 flash support | @PerryZhang01 | open | 2026-08-27 | 2026-10-27 |
| [#2529](https://github.com/ROCm/ATOM/pull/2529) | Add Qwen3.8 FlyDSL HC and long-context QSA index CP | @coderfeli | open | 2026-10-11 | 2026-10-27 |
| [#2137](https://github.com/ROCm/ATOM/pull/2137) | [atom-vllm]: enable DSpark speculative decoding for DeepSeek... | @peizhang56 | open | 2026-09-03 | 2026-10-27 |
| [#2687](https://github.com/ROCm/ATOM/pull/2687) | [MiniMax-M3.1] Load the MiniMax-M3.1-Flash release checkpoin... | @wuhuikx | draft | 2026-10-23 | 2026-10-26 |
| [#2694](https://github.com/ROCm/ATOM/pull/2694) | test(observability): allow additional runner startup RPCs | @NidhoggD1 | draft | 2026-10-24 | 2026-10-24 |
| [#2667](https://github.com/ROCm/ATOM/pull/2667) | fix(sglang): keep Flash full decode graph correct with mamba... | @zhangxinyuanliuhengyu | open | 2026-10-21 | 2026-10-22 |
| [#2639](https://github.com/ROCm/ATOM/pull/2639) | refactor(mono): use FlyDSL JIT and typed device APIs | @coderfeli | open | 2026-10-19 | 2026-10-22 |
| [#2608](https://github.com/ROCm/ATOM/pull/2608) | (recipe) Add Qwen3.8-Flash-Next AgentX Recipe | @zhuyuhua-v | draft | 2026-10-16 | 2026-10-16 |
| [#2597](https://github.com/ROCm/ATOM/pull/2597) | add asm mla qh64 kvsf  | @feifei14119 | open | 2026-10-15 | 2026-10-16 |
| [#2596](https://github.com/ROCm/ATOM/pull/2596) | [DP] Decouple prefill cost balancing from PrefillDelayer, ro... | @zejunchen-zejun | draft | 2026-10-15 | 2026-10-16 |
| [#2248](https://github.com/ROCm/ATOM/pull/2248) | [WIP]fix(attention): stabilize MLA/MHA outputs for piecewise... | @MengqingCao | open | 2026-09-15 | 2026-10-16 |
| [#2405](https://github.com/ROCm/ATOM/pull/2405) | [MORI] Multi-node + MORI_V2- #5855 | @k50112113 | open | 2026-09-25 | 2026-10-15 |
| [#2501](https://github.com/ROCm/ATOM/pull/2501) | fix(plugin/dsv4): score 1-token prefill rows on the dense in... | @linsun12 | open | 2026-10-08 | 2026-10-13 |
| [#2544](https://github.com/ROCm/ATOM/pull/2544) | feat(diag): record per-step routed expert counts (ATOM_EXPER... | @JiaoliangYu | draft | 2026-10-12 | 2026-10-12 |
| [#2542](https://github.com/ROCm/ATOM/pull/2542) | ci: tune GLM-5.2 FP8 MTP3 benchmark memory | @gyohuangxin | draft | 2026-10-12 | 2026-10-12 |
| [#1605](https://github.com/ROCm/ATOM/pull/1605) | [feat](gpt-oss): Eagle3 speculative decoding support for gpt... | @ProgMastermind | open | 2026-07-15 | 2026-10-12 |
| [#2500](https://github.com/ROCm/ATOM/pull/2500) | tools/roofline: system-level roofline with per-operator dril... | @zufayu | draft | 2026-10-08 | 2026-10-08 |
| [#2469](https://github.com/ROCm/ATOM/pull/2469) | feat(scheduler): reserve KV for projected decode growth | @amd-ruitang3 | open | 2026-10-04 | 2026-10-08 |
| [#1978](https://github.com/ROCm/ATOM/pull/1978) | feat(eplb):avoid local copy in eplb; move build l2p to devic... | @JiaoliangYu | draft | 2026-08-21 | 2026-10-08 |
| [#2481](https://github.com/ROCm/ATOM/pull/2481) | [ATOM-vLLM] Add support for GLM-5.3-Flash with LMCache offlo... | @kliuae | open | 2026-10-06 | 2026-10-07 |
| [#2295](https://github.com/ROCm/ATOM/pull/2295) | Add GPT-OSS IQ2R 2-bit MoE integration | @ssharma4-amd | open | 2026-09-18 | 2026-10-06 |
| [#2329](https://github.com/ROCm/ATOM/pull/2329) | Add GLM-5.3-Flash IQ2R 2-bit MoE integration | @ssharma4-amd | draft | 2026-09-21 | 2026-10-06 |
| [#2333](https://github.com/ROCm/ATOM/pull/2333) | [WIP] Integrate MoonEP policies with MoRI and fused_moe | @JiaoliangYu | draft | 2026-09-21 | 2026-10-04 |
| [#2369](https://github.com/ROCm/ATOM/pull/2369) | fix(plugin): hold the deferred-save clock on the slotted Seq... | @PerryZhang01 | open | 2026-09-23 | 2026-09-30 |
| [#2416](https://github.com/ROCm/ATOM/pull/2416) | docs(vllm): recompute MiniMax M3 LMCache load misses | @kvnloo | open | 2026-09-28 | 2026-09-29 |
| [#2410](https://github.com/ROCm/ATOM/pull/2410) | [Docs] Qwen3.8-Flash-Next recipe: agentic serving on one MI3... | @mavizao | open | 2026-09-26 | 2026-09-27 |
| [#2013](https://github.com/ROCm/ATOM/pull/2013) | docker: fix ATOM and SGLang release builds | @ThomasNing | open | 2026-08-25 | 2026-09-24 |
| [#2344](https://github.com/ROCm/ATOM/pull/2344) | (doc)GLM-5.3 LMCache: concurrency sweep (8/16/32) and HBM/ti... | @PerryZhang01 | open | 2026-09-22 | 2026-09-23 |
| [#2349](https://github.com/ROCm/ATOM/pull/2349) | Add MiMo V2.5 Pro support to the SGLang plugin | @yucshen | open | 2026-09-22 | 2026-09-23 |
| [#2359](https://github.com/ROCm/ATOM/pull/2359) | [Bugfix][vLLM] Forward unknown kwargs through the Harmony pa... | @npoulad1 | open | 2026-09-22 | 2026-09-23 |
| [#2361](https://github.com/ROCm/ATOM/pull/2361) | [Bugfix][vLLM] Fill padded GDN decode state slots with NULL_... | @npoulad1 | open | 2026-09-22 | 2026-09-23 |
| [#2362](https://github.com/ROCm/ATOM/pull/2362) | [Bugfix][vLLM] Only engage the EAGLE3 heterogeneous KV pool ... | @npoulad1 | open | 2026-09-22 | 2026-09-23 |
| [#2340](https://github.com/ROCm/ATOM/pull/2340) | Enable GLM-5.3-Flash under vllm serve on the ATOM plugin.- #... | @sajandhy | draft | 2026-09-22 | 2026-09-22 |
| [#2044](https://github.com/ROCm/ATOM/pull/2044) | fix(vllm): mark DP lockstep dummy batch as dummy run | @linsun12 | open | 2026-08-27 | 2026-09-20 |
| [#2275](https://github.com/ROCm/ATOM/pull/2275) | fix(plugin/vllm): keep the platform hook from dropping ATOMP... | @linsun12 | open | 2026-09-17 | 2026-09-18 |
| [#2266](https://github.com/ROCm/ATOM/pull/2266) | [ATOM][Metrics]: add decode TTFT stages, GPU sample/propose,... | @MengqingCao | draft | 2026-09-17 | 2026-09-17 |
| [#2262](https://github.com/ROCm/ATOM/pull/2262) | docs: refresh installation, model inventory and publication ... | @sunway513 | open | 2026-09-16 | 2026-09-17 |
| [#2252](https://github.com/ROCm/ATOM/pull/2252) | feat(dsv4-flash): vLLM-plugin in-process LMCache offload for... | @linsun12 | draft | 2026-09-16 | 2026-09-16 |
| [#2241](https://github.com/ROCm/ATOM/pull/2241) | ci: add Copilot code review instructions | @valarLip | open | 2026-09-15 | 2026-09-16 |
| [#2206](https://github.com/ROCm/ATOM/pull/2206) | setting HSA_ENABLE_IPC_MODE_LEGACY=1 to avoid GPU memory pin... | @linsun12 | open | 2026-09-12 | 2026-09-14 |
| [#2212](https://github.com/ROCm/ATOM/pull/2212) | Qichu/allow mtp8 with spec decode | @ZhiweiYan-96 | draft | 2026-09-13 | 2026-09-13 |
| [#2071](https://github.com/ROCm/ATOM/pull/2071) | [Ci]agentic benchmark ci weekly | @ZhangLirong-amd | open | 2026-08-28 | 2026-09-11 |
| [#2196](https://github.com/ROCm/ATOM/pull/2196) | scheduler: make the prefill coalescer work on the TP/DCP pat... | @ZhiweiYan-96 | draft | 2026-09-11 | 2026-09-11 |
| [#1942](https://github.com/ROCm/ATOM/pull/1942) | feat(wideep): multi-node wide expert parallelism on top of #... | @JiaoliangYu | draft | 2026-08-18 | 2026-09-10 |
| [#2142](https://github.com/ROCm/ATOM/pull/2142) | [atom-vllm] LMCache offload for GLM-5.2 | @kliuae | open | 2026-09-04 | 2026-09-07 |
| [#2059](https://github.com/ROCm/ATOM/pull/2059) | docs: Fix duplicated table on atom overview | @timothycarambat | open | 2026-08-27 | 2026-08-29 |
| [#2066](https://github.com/ROCm/ATOM/pull/2066) | [MTP] fix low acceptance rate issue of glm5.2 MTP | @ZhiweiYan-96 | draft | 2026-08-28 | 2026-08-28 |
| [#2011](https://github.com/ROCm/ATOM/pull/2011) | [Feature] Integrate the AITER MK1 persistent decoder | @ssharma4-amd | draft | 2026-08-24 | 2026-08-26 |
| [#2015](https://github.com/ROCm/ATOM/pull/2015) | Optimized Attention Residual for Kimi-K3 | @amd-wsung102 | draft | 2026-08-25 | 2026-08-26 |
| [#1765](https://github.com/ROCm/ATOM/pull/1765) | [Triton] [Gluon] [GFX9] [GFX12] Add triton/gluon support for... | @k50112113 | draft | 2026-08-01 | 2026-08-26 |
| [#475](https://github.com/ROCm/ATOM/pull/475) | enabling flydsl rmsnorm | @kudomcho | open | 2026-04-02 | 2026-08-26 |
| [#781](https://github.com/ROCm/ATOM/pull/781) | ci(benchmark): upgrade Kimi K2.5 to K2.6 | @carlushuang | open | 2026-05-14 | 2026-08-26 |
| [#1217](https://github.com/ROCm/ATOM/pull/1217) | [CI] add performance CI for online quant | @haoyangli0109 | open | 2026-06-15 | 2026-08-26 |
| [#2023](https://github.com/ROCm/ATOM/pull/2023) | feat(mla): optionally run sparse MLA on aiter's Gluon kernel | @cagrikymk | draft | 2026-08-25 | 2026-08-25 |
| [#1901](https://github.com/ROCm/ATOM/pull/1901) | [ATOM-vLLM] Add support for Qwen3.8 | @kliuae | open | 2026-08-14 | 2026-08-25 |
| [#1893](https://github.com/ROCm/ATOM/pull/1893) | [Kimi-K3] Route KDA prefill through the FlyDSL AITER kernel | @amd-wsung102 | open | 2026-08-13 | 2026-08-24 |
| [#1922](https://github.com/ROCm/ATOM/pull/1922) | [DO NOT MERGE] [LONG TERM] Gate heavy CI with reusable workf... | @gyohuangxin | open | 2026-08-17 | 2026-08-18 |
| [#1932](https://github.com/ROCm/ATOM/pull/1932) | fix(moe): preserve FP8 shuffle metadata | @akii96 | draft | 2026-08-17 | 2026-08-17 |
| [#1843](https://github.com/ROCm/ATOM/pull/1843) | [ATOM SGL][feat] K3 dspark | @ZhiweiYan-96 | draft | 2026-08-10 | 2026-08-17 |
| [#1867](https://github.com/ROCm/ATOM/pull/1867) | add new torch base docker | @zhuyuhua-v | draft | 2026-08-12 | 2026-08-17 |
| [#1888](https://github.com/ROCm/ATOM/pull/1888) | [fix](vllm): remove vllm patch | @PerryZhang01 | open | 2026-08-13 | 2026-08-14 |
| [#1892](https://github.com/ROCm/ATOM/pull/1892) | [Feat] Allow passing token ids to /v1/completions  | @simondanielsson | draft | 2026-08-13 | 2026-08-13 |
| [#1808](https://github.com/ROCm/ATOM/pull/1808) | feat: add reliable DP/TP collective RPC support for ATOM wor... | @JiaoliangYu | draft | 2026-08-06 | 2026-08-13 |
| [#1871](https://github.com/ROCm/ATOM/pull/1871) | [ATOM SGL] k3 dspark perf | @ZhiweiYan-96 | draft | 2026-08-12 | 2026-08-12 |
| [#837](https://github.com/ROCm/ATOM/pull/837) | [Triton] remove MOE activation downcast | @k50112113 | draft | 2026-05-19 | 2026-07-03 |
| [#4452](https://github.com/ROCm/ATOM/pull/4452) | [k3-455-dev] MoRIIO write mode: send the consumer's push ask... | @zejunchen-zejun | merged | 2026-12-12 | 2026-12-13 |
| [#4439](https://github.com/ROCm/ATOM/pull/4439) | [k3-455-dev] Kimi-K3 1P1D wide D (DP16 EP16, 24 GPUs): recip... | @zejunchen-zejun | merged | 2026-12-11 | 2026-12-13 |
| [#4460](https://github.com/ROCm/ATOM/pull/4460) | [455-CI] 2026-12-12 result: drop the MiniMax-M3 and Kimi-K3 ... | @qichu-yun | merged | 2026-12-13 | 2026-12-13 |
| [#4454](https://github.com/ROCm/ATOM/pull/4454) | [455-CI] 2026-12-12 session: V4.1-Flash TP4 hang bisected to... | @qichu-yun | merged | 2026-12-12 | 2026-12-13 |
| [#4455](https://github.com/ROCm/ATOM/pull/4455) | [455-CI] DeepSeek-V4.1-Flash TP4 recipe: ATOM_ENGRAM_UVA_SID... | @qichu-yun | merged | 2026-12-12 | 2026-12-13 |
| [#4398](https://github.com/ROCm/ATOM/pull/4398) | fix(loader): stage pageable weight copies (GPU_PINNED_MIN_XF... | @MeiFei-May | merged | 2026-12-10 | 2026-12-13 |
| [#4435](https://github.com/ROCm/ATOM/pull/4435) | EngineCore: close the broadcast queue at exit so the process... | @yitingw1 | merged | 2026-12-11 | 2026-12-13 |
| [#4202](https://github.com/ROCm/ATOM/pull/4202) | perf(spec): shorter lossless-sampling launches for the DSpar... | @yhl-amd | merged | 2026-12-04 | 2026-12-13 |
| [#4442](https://github.com/ROCm/ATOM/pull/4442) | fix(chat): respell the image placeholder when it appears in ... | @yhl-amd | merged | 2026-12-12 | 2026-12-12 |
| [#4238](https://github.com/ROCm/ATOM/pull/4238) | feat(review-pr): REVIEW.md, architecture checks, verifier pa... | @valarLip | merged | 2026-12-05 | 2026-12-12 |
| [#4407](https://github.com/ROCm/ATOM/pull/4407) | [DFlash2] Bonus-token block, faster draft step, DCP spec syn... | @ZhuoBohang-AMD | merged | 2026-12-10 | 2026-12-12 |
| [#4453](https://github.com/ROCm/ATOM/pull/4453) | [455-CI] 2026-12-09 session data: accuracy.csv rows, run fil... | @qichu-yun | merged | 2026-12-12 | 2026-12-12 |
| [#4054](https://github.com/ROCm/ATOM/pull/4054) | fix(layernorm): add Wave32 Triton fallback for GemmaRMSNorm ... | @Zhu-Jingwen | merged | 2026-12-01 | 2026-12-12 |
| [#3980](https://github.com/ROCm/ATOM/pull/3980) | [AtomRL] Add score centering for vLLM rollout, plus Megatron... | @wenchenvincent | merged | 2026-11-30 | 2026-12-12 |
| [#4436](https://github.com/ROCm/ATOM/pull/4436) | [DeepSeek-V4.1] Mono: place every layer build's K2b past the... | @yifehuan | merged | 2026-12-11 | 2026-12-11 |
| [#4437](https://github.com/ROCm/ATOM/pull/4437) | [Qwen3.6] Low-concurrency host, scheduler and decode-path op... | @azaidy | merged | 2026-12-11 | 2026-12-11 |
| [#4295](https://github.com/ROCm/ATOM/pull/4295) | [atomrl] GRPO on the Ray path with Megatron native, and an u... | @xysheng-AMD | merged | 2026-12-08 | 2026-12-11 |
| [#4343](https://github.com/ROCm/ATOM/pull/4343) | spec_decode(mtp): make MTP index sharing take effect under t... | @ZhiweiYan-96 | merged | 2026-12-09 | 2026-12-11 |
| [#4367](https://github.com/ROCm/ATOM/pull/4367) | fix(mesh): the ATOM gRPC client's flow-control windows are f... | @wanzhenchn | merged | 2026-12-09 | 2026-12-11 |
| [#4082](https://github.com/ROCm/ATOM/pull/4082) | feat(mesh): --dp-aware-pools names the pools whose DP ranks ... | @wanzhenchn | merged | 2026-12-02 | 2026-12-11 |
| [#4408](https://github.com/ROCm/ATOM/pull/4408) | mono(v4): no register spill in the index select at a 1M cont... | @yifehuan | merged | 2026-12-10 | 2026-12-11 |
| [#4410](https://github.com/ROCm/ATOM/pull/4410) | perf(block_pool): keep block tokens as untracked bytes, not ... | @ZhangLirong-amd | merged | 2026-12-10 | 2026-12-11 |
| [#4311](https://github.com/ROCm/ATOM/pull/4311) | mono(glm52): serve 128x128 block-FP8 attention checkpoints a... | @ZhiweiYan-96 | merged | 2026-12-08 | 2026-12-11 |
| [#3443](https://github.com/ROCm/ATOM/pull/3443) | perf(dsv41): write the DSpark input taps straight into the d... | @yhl-amd | merged | 2026-11-16 | 2026-12-11 |
| [#4299](https://github.com/ROCm/ATOM/pull/4299) | perf(minimax-m3): mono decode up to 12 rows; mono LM head up... | @ganyi1996ppo | merged | 2026-12-08 | 2026-12-11 |
| [#3810](https://github.com/ROCm/ATOM/pull/3810) | [M3] decode: QKV front chain (1-128 rows, eager and CUDA-gra... | @ganyi1996ppo | merged | 2026-11-24 | 2026-12-11 |
| [#3788](https://github.com/ROCm/ATOM/pull/3788) | [MiniMax-M3] gfx950 aiter prefill index-top-16 gate: 512 wit... | @ganyi1996ppo | merged | 2026-11-24 | 2026-12-11 |
| [#3721](https://github.com/ROCm/ATOM/pull/3721) | [MiniMax-M3.1] DSpark draft: sharded greedy Markov block, on... | @ganyi1996ppo | merged | 2026-11-23 | 2026-12-11 |
| [#4309](https://github.com/ROCm/ATOM/pull/4309) | perf(deepseek-v41): gather final-layer CSR row pointers in o... | @yzhou103 | merged | 2026-12-08 | 2026-12-11 |
| [#3995](https://github.com/ROCm/ATOM/pull/3995) | Fuse SGLang Qwen4Exp QSA page-table metadata fill | @ZLkanyo009 | merged | 2026-11-30 | 2026-12-11 |
| [#4344](https://github.com/ROCm/ATOM/pull/4344) | feat(sglang): add explicit HIP rejection-sampling opt-out | @ZLkanyo009 | merged | 2026-12-09 | 2026-12-11 |
| [#3194](https://github.com/ROCm/ATOM/pull/3194) | [Offload] umbp_pool share_ratio=0: KV offload over a Mori UM... | @yhl-amd | merged | 2026-11-11 | 2026-12-11 |
| [#3930](https://github.com/ROCm/ATOM/pull/3930) | MiniMax-M3.1: MegaMoE decode with SwiGLU-OAI, per-model BF16... | @MengqingCao | merged | 2026-11-27 | 2026-12-11 |
| [#3760](https://github.com/ROCm/ATOM/pull/3760) | [DSV4.1] FP8 KV cache on gfx942 without AITER MXFP8 sparse a... | @bobofang11235 | merged | 2026-11-24 | 2026-12-11 |
| [#4354](https://github.com/ROCm/ATOM/pull/4354) | perf(runner): skip the TP id broadcast on all-greedy steps | @LiuYinfeng01 | merged | 2026-12-09 | 2026-12-11 |
| [#4340](https://github.com/ROCm/ATOM/pull/4340) | [rollout] Requantize MXFP8 weights in an RL weight sync, and... | @xysheng-AMD | merged | 2026-12-09 | 2026-12-11 |
| [#4402](https://github.com/ROCm/ATOM/pull/4402) | perf(engram): cap the side-stream UVA lookup grid at 32 prog... | @ZhangLirong-amd | merged | 2026-12-10 | 2026-12-10 |
| [#4222](https://github.com/ROCm/ATOM/pull/4222) | fix(vllm-plugin): bridge vLLM online FP8 quantization flags ... | @Zhu-Jingwen | merged | 2026-12-04 | 2026-12-10 |
| [#4413](https://github.com/ROCm/ATOM/pull/4413) | [k3-455-dev] Kimi-K3 c192 decode: K2-DP one weight pass at 8... | @zejunchen-zejun | merged | 2026-12-10 | 2026-12-10 |
| [#4284](https://github.com/ROCm/ATOM/pull/4284) | fix(mesh): charge the first worker a pair selects while the ... | @whx-sjtu | merged | 2026-12-07 | 2026-12-10 |
| [#3727](https://github.com/ROCm/ATOM/pull/3727) | Fix FP8 block MoE loading for TP shards smaller than a quant... | @ZLkanyo009 | merged | 2026-11-23 | 2026-12-10 |
| [#4181](https://github.com/ROCm/ATOM/pull/4181) | [Kimi-K3.1] Mono K1: lean staging where the default spills (... | @whx-sjtu | merged | 2026-12-04 | 2026-12-10 |
| [#4063](https://github.com/ROCm/ATOM/pull/4063) | [AtomRL] Insight P1: RL observability core, trainer instrume... | @i-chaochen | merged | 2026-12-02 | 2026-12-10 |
| [#4301](https://github.com/ROCm/ATOM/pull/4301) | Keep decode reservations from restarting the prefill stall t... | @jiayyu | merged | 2026-12-08 | 2026-12-10 |
| [#4209](https://github.com/ROCm/ATOM/pull/4209) | [k3-455-dev] Kimi-K3 latent MoE: router gate + latent down-p... | @qichu-yun | merged | 2026-12-04 | 2026-12-10 |
| [#4000](https://github.com/ROCm/ATOM/pull/4000) | [feat] dp_sync: a utility command that runs the model's coll... | @demonsan | merged | 2026-11-30 | 2026-12-10 |
| [#4055](https://github.com/ROCm/ATOM/pull/4055) | fix(attention): add Wave32 Triton 5D-SHUFFLE run_pa_decode f... | @Zhu-Jingwen | merged | 2026-12-01 | 2026-12-10 |
| [#4031](https://github.com/ROCm/ATOM/pull/4031) | [atomrl] Qwen3-8B and Qwen3-30B-A3B train-inference logprob ... | @WuLei-AMD | merged | 2026-12-01 | 2026-12-10 |
| [#3881](https://github.com/ROCm/ATOM/pull/3881) | Budget and retain eager mixed caches before graph capture | @jiayyu | merged | 2026-11-26 | 2026-12-10 |
| [#3593](https://github.com/ROCm/ATOM/pull/3593) | feat(mesh): add native vLLM MoRI READ and WRITE routing | @whx-sjtu | merged | 2026-11-19 | 2026-12-10 |
| [#4300](https://github.com/ROCm/ATOM/pull/4300) | perf(minimax-m3): DSpark draft context write: split fc acros... | @ganyi1996ppo | merged | 2026-12-08 | 2026-12-10 |
| [#4061](https://github.com/ROCm/ATOM/pull/4061) | [Kimi-K3.1] DCP sparse prefill: owned-slot filter reads each... | @whx-sjtu | merged | 2026-12-01 | 2026-12-10 |
| [#4102](https://github.com/ROCm/ATOM/pull/4102) | [Kimi-K3.1] Run the released DSpark drafter: sliding-window ... | @whx-sjtu | merged | 2026-12-02 | 2026-12-10 |
| [#3946](https://github.com/ROCm/ATOM/pull/3946) | feat(mesh): UMBP share groups 1/2 — ATOM reports each rank's... | @wanzhenchn | merged | 2026-11-27 | 2026-12-10 |
| [#4277](https://github.com/ROCm/ATOM/pull/4277) | Fix dropped DPA prefill batches with mixed scheduling | @jiayyu | merged | 2026-12-07 | 2026-12-10 |
| [#3006](https://github.com/ROCm/ATOM/pull/3006) | perf(kimi-k3): mono MLA post / prep folds into K2 (ATOM_MONO... | @chelnnexy | merged | 2026-11-04 | 2026-12-10 |
| [#4270](https://github.com/ROCm/ATOM/pull/4270) | [ATOM gRPC] P/D early handoff over gRPC: the prefill answers... | @wanzhenchn | merged | 2026-12-07 | 2026-12-10 |
| [#3988](https://github.com/ROCm/ATOM/pull/3988) | docs(eplb): an EPLB guide: policies, schedule, which policy ... | @JiaoliangYu | merged | 2026-11-30 | 2026-12-10 |
| [#3961](https://github.com/ROCm/ATOM/pull/3961) | [feat] pause_generation(mode="drain") and CoreManager.draine... | @demonsan | merged | 2026-11-29 | 2026-12-10 |
| [#4296](https://github.com/ROCm/ATOM/pull/4296) | [MiniMax-M3] TP MegaMoE: pick the decode-size chain by row c... | @ganyi1996ppo | merged | 2026-12-08 | 2026-12-10 |
| [#4274](https://github.com/ROCm/ATOM/pull/4274) | ci(accuracy): diagnose Kimi zero scores (output length, samp... | @MeiFei-May | merged | 2026-12-07 | 2026-12-09 |
| [#4150](https://github.com/ROCm/ATOM/pull/4150) | fix(mla): a captured verify gives each request q keys, not o... | @rbrugaro-amd | merged | 2026-12-03 | 2026-12-09 |
| [#4352](https://github.com/ROCm/ATOM/pull/4352) | fix(pd): restore the pre-#4289 producer defer default (DSv4.... | @ZhangLirong-amd | merged | 2026-12-09 | 2026-12-09 |
| [#4361](https://github.com/ROCm/ATOM/pull/4361) | [455-CI] 2026-12-09 GSM8K session: all 8 models pass on the ... | @qichu-yun | merged | 2026-12-09 | 2026-12-09 |
| [#4336](https://github.com/ROCm/ATOM/pull/4336) | Model runners off userptr host memory: GPU-mapped host memor... | @yifehuan | merged | 2026-12-08 | 2026-12-09 |
| [#4235](https://github.com/ROCm/ATOM/pull/4235) | recipes: DeepSeek-V4.1-Flash P/D deployment recipe for MI355... | @ZhangLirong-amd | merged | 2026-12-05 | 2026-12-09 |
| [#3628](https://github.com/ROCm/ATOM/pull/3628) | Fuse Kimi ReplaySSM decode and verify with convolution and g... | @whx-sjtu | merged | 2026-11-20 | 2026-12-09 |
| [#4289](https://github.com/ROCm/ATOM/pull/4289) | feat(pd): a P/D producer keeps deferred output, also with re... | @ZhangLirong-amd | merged | 2026-12-08 | 2026-12-09 |
| [#3828](https://github.com/ROCm/ATOM/pull/3828) | feat(kv): opt into native L1 FABRIC sharing across trays | @wuyl1 | merged | 2026-11-25 | 2026-12-09 |
| [#4212](https://github.com/ROCm/ATOM/pull/4212) | [455-CI] bootbatch.sh: native voltage reads alike, a voltage... | @qichu-yun | merged | 2026-12-04 | 2026-12-09 |
| [#4339](https://github.com/ROCm/ATOM/pull/4339) | review-pr: update Atom Bot allowlist | @zufayu | merged | 2026-12-09 | 2026-12-09 |
| [#3929](https://github.com/ROCm/ATOM/pull/3929) | [rollout] Requantize FP8 experts in an RL weight sync | @xysheng-AMD | merged | 2026-11-27 | 2026-12-08 |
| [#4326](https://github.com/ROCm/ATOM/pull/4326) | refactor(mono): stage-scoped kernel arguments, build-time co... | @valarLip | merged | 2026-12-08 | 2026-12-08 |

## mori (Active Development)
Repo: `ROCm/mori` | Last collected: 2026-12-13T23:18:18Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#1206](https://github.com/ROCm/mori/pull/1206) | Umbp/integrity checksum | @amirakb89 | open | 2026-12-13 | 2026-12-13 |
| [#1204](https://github.com/ROCm/mori/pull/1204) | feat(governance): add governance model, maintainers list and... | @kawhil-amd | draft | 2026-12-11 | 2026-12-13 |
| [#1189](https://github.com/ROCm/mori/pull/1189) | build(flydsl): upgrade FlyDSL to 0.5.5 | @jhchouuu | open | 2026-12-09 | 2026-12-12 |
| [#1131](https://github.com/ROCm/mori/pull/1131) | perf(cco): back-to-back SDMA packets, with a two-packet door... | @jhchouuu | open | 2026-12-01 | 2026-12-12 |
| [#1154](https://github.com/ROCm/mori/pull/1154) | feat(cco): add ccoMemAllocEx, ccoMemIsUncached, and per-allo... | @matthewygf | open | 2026-12-02 | 2026-12-11 |
| [#1157](https://github.com/ROCm/mori/pull/1157) | Fix/io deregister resets peer | @amirakb89 | open | 2026-12-02 | 2026-12-11 |
| [#1201](https://github.com/ROCm/mori/pull/1201) | ci(nightly): skip workspace chown under rootless podman | @QizhouZhang97 | open | 2026-12-11 | 2026-12-11 |
| [#1092](https://github.com/ROCm/mori/pull/1092) | perf(umbp): fuse page-fragment expansion into the GPU gather... | @BadrBasowid | open | 2026-11-25 | 2026-12-11 |
| [#1205](https://github.com/ROCm/mori/pull/1205) | ci: run the single-node CCO and FlyDSL-compat jobs on either... | @jhchouuu | open | 2026-12-11 | 2026-12-11 |
| [#1170](https://github.com/ROCm/mori/pull/1170) | cco: fail fast when a UALink vPOD that spans hosts is missin... | @jhchouuu | open | 2026-12-04 | 2026-12-11 |
| [#1175](https://github.com/ROCm/mori/pull/1175) | fix(umbp): measure transfer time from Submit, not Wait | @Flink-ddd | open | 2026-12-07 | 2026-12-11 |
| [#1188](https://github.com/ROCm/mori/pull/1188) | fix(application): link hsakmt against ROCm's rocm_sysdeps li... | @mjkvaak-amd | open | 2026-12-09 | 2026-12-11 |
| [#1184](https://github.com/ROCm/mori/pull/1184) | fix(ep/v2): trace each FlyDSL intranode kernel once on FlyDS... | @Rohan138 | open | 2026-12-08 | 2026-12-11 |
| [#1109](https://github.com/ROCm/mori/pull/1109) |  feat(metrics): IO / EP traffic metrics with Prometheus expo... | @QizhouZhang97 | open | 2026-11-27 | 2026-12-11 |
| [#1200](https://github.com/ROCm/mori/pull/1200) | perf(umbp-l1): DRAM-tier loads copy to all of a pool's GPUs ... | @kawhil-amd | draft | 2026-12-10 | 2026-12-10 |
| [#997](https://github.com/ROCm/mori/pull/997) | feat(sdma): plan gfx942/gfx950 SDMA engines per link and ski... | @jhchouuu | open | 2026-11-13 | 2026-12-10 |
| [#1120](https://github.com/ROCm/mori/pull/1120) | # JAX inter-node EP support + differentiable (training) disp... | @pemeliya | open | 2026-11-30 | 2026-12-10 |
| [#1187](https://github.com/ROCm/mori/pull/1187) | UMBP: add eager sparse KV refill for engine-owned slots | @ChongHu1123 | draft | 2026-12-09 | 2026-12-10 |
| [#1173](https://github.com/ROCm/mori/pull/1173) | perf(umbp): relay the SDMA batch copy over other GPUs' copy ... | @kawhil-amd | draft | 2026-12-06 | 2026-12-10 |
| [#1191](https://github.com/ROCm/mori/pull/1191) | feat(io/xgmi): strided batch reads as 2D copy batches | @sudhu2k | open | 2026-12-09 | 2026-12-10 |
| [#1194](https://github.com/ROCm/mori/pull/1194) | feat(umbp-l1): refresh a deduplicated write and recheck a st... | @TianDi101 | draft | 2026-12-09 | 2026-12-09 |
| [#1192](https://github.com/ROCm/mori/pull/1192) | feat(umbp): load-and-remove for the L1 pools' backing store | @TianDi101 | draft | 2026-12-09 | 2026-12-09 |
| [#1196](https://github.com/ROCm/mori/pull/1196) | perf(umbp): several GPUs can serve host endpoints of fabric ... | @TianDi101 | draft | 2026-12-09 | 2026-12-09 |
| [#1195](https://github.com/ROCm/mori/pull/1195) | perf(umbp): owner pushes over the fabric run side by side | @TianDi101 | draft | 2026-12-09 | 2026-12-09 |
| [#1193](https://github.com/ROCm/mori/pull/1193) | feat(umbp-l1): UMBP_L1_DRAM_WRITE=off for pools that never w... | @TianDi101 | draft | 2026-12-09 | 2026-12-09 |
| [#1190](https://github.com/ROCm/mori/pull/1190) | feat(ep/v2): KIWI as an EPv2 internode kernel family (#935 s... | @charlifu | draft | 2026-12-09 | 2026-12-09 |
| [#911](https://github.com/ROCm/mori/pull/911) | feat(ras): host NIC inventory, topology, and labels in the i... | @i-chaochen | open | 2026-11-04 | 2026-12-09 |
| [#1164](https://github.com/ROCm/mori/pull/1164) | feat(umbp): add single-owner branch soft retention | @ChongHu1123 | open | 2026-12-04 | 2026-12-09 |
| [#1186](https://github.com/ROCm/mori/pull/1186) | fix(umbp): map a standalone client's GPU to the server's ord... | @ChengYM5685 | draft | 2026-12-09 | 2026-12-09 |
| [#1185](https://github.com/ROCm/mori/pull/1185) | Add fixed per-deployment DRAM budgets to standalone UMBP | @maralbahari | draft | 2026-12-09 | 2026-12-09 |
| [#1116](https://github.com/ROCm/mori/pull/1116) | fix(umbp): say why an SSD write failed, and keep the SSD tie... | @ChengYM5685 | draft | 2026-11-30 | 2026-12-09 |
| [#1161](https://github.com/ROCm/mori/pull/1161) | feat(m2n): executor within and across nodes, and the torch f... | @yangyuhuiling | draft | 2026-12-03 | 2026-12-09 |
| [#1134](https://github.com/ROCm/mori/pull/1134) | feat(ep): peer-wait timeout, fault mask and recovery for the... | @Rohan138 | open | 2026-12-01 | 2026-12-08 |
| [#1166](https://github.com/ROCm/mori/pull/1166) | perf(umbp): route HbmCopyEngine copies by a table measured w... | @isytwu | open | 2026-12-04 | 2026-12-08 |
| [#1181](https://github.com/ROCm/mori/pull/1181) | feat(opt): one process topology, group views agreed at M2N a... | @i-chaochen | draft | 2026-12-08 | 2026-12-08 |
| [#1180](https://github.com/ROCm/mori/pull/1180) | feat(opt): libmori_opt boundaries, M2N region maps and the s... | @i-chaochen | draft | 2026-12-08 | 2026-12-08 |
| [#1163](https://github.com/ROCm/mori/pull/1163) | fix(io): wait for CQ events instead of spinning in EVENT pol... | @Arist12 | open | 2026-12-03 | 2026-12-08 |
| [#1171](https://github.com/ROCm/mori/pull/1171) | feat(ops): add CcoSdmaAllGather | @matthewygf | draft | 2026-12-04 | 2026-12-07 |
| [#1155](https://github.com/ROCm/mori/pull/1155) | feat(ops): add CcoSdmaReduceScatter | @matthewygf | draft | 2026-12-02 | 2026-12-07 |
| [#1177](https://github.com/ROCm/mori/pull/1177) | feat(ops): add CcoSdmaInbox for HIP-graph-capturable SDMA co... | @matthewygf | draft | 2026-12-07 | 2026-12-07 |
| [#1119](https://github.com/ROCm/mori/pull/1119) | feat(umbp): support multipart FABRIC HBM and canonical DRAM ... | @wuyl1 | draft | 2026-11-30 | 2026-12-07 |
| [#816](https://github.com/ROCm/mori/pull/816) | Draft collectives develop | @pemeliya | draft | 2026-10-20 | 2026-12-07 |
| [#1156](https://github.com/ROCm/mori/pull/1156) | feat(ops): add CcoSdmaOneHopAllGather and create_collectives | @matthewygf | draft | 2026-12-02 | 2026-12-07 |
| [#1176](https://github.com/ROCm/mori/pull/1176) | feat(umbp): eager DRAM->SSD write-through, instant clean rec... | @benenzhu | open | 2026-12-07 | 2026-12-07 |
| [#1144](https://github.com/ROCm/mori/pull/1144) | docs(umbp): RFC for SSD tier recovery across a process resta... | @Hoipang | open | 2026-12-02 | 2026-12-07 |
| [#1130](https://github.com/ROCm/mori/pull/1130) | feat(umbp): opt-in offset_allocator layout for the file SSD ... | @Hoipang | open | 2026-12-01 | 2026-12-07 |
| [#1174](https://github.com/ROCm/mori/pull/1174) | feat(umbp): pool rules take a key's class from the put that ... | @TianDi101 | draft | 2026-12-07 | 2026-12-07 |
| [#850](https://github.com/ROCm/mori/pull/850) | [UMBP] Add async prefetch requests for Router integration | @wuyl1 | open | 2026-10-27 | 2026-12-07 |
| [#1044](https://github.com/ROCm/mori/pull/1044) | feat(umbp): pool rules, a per-pool table for the put, evict,... | @TianDi101 | open | 2026-11-19 | 2026-12-07 |
| [#1136](https://github.com/ROCm/mori/pull/1136) | feat(umbp): opt-in madvise THP for prefaulted anonymous host... | @seungrokj | open | 2026-12-02 | 2026-12-04 |
| [#1172](https://github.com/ROCm/mori/pull/1172) | feat(ep/v1): zero-copy combine for InterNodeV1 and InterNode... | @amirakb89 | open | 2026-12-04 | 2026-12-04 |
| [#1115](https://github.com/ROCm/mori/pull/1115) | mori-ras CI : Add ASan/UBSan, TSan, MSan checks and nightly ... | @linchen1-robot | open | 2026-11-30 | 2026-12-04 |
| [#1138](https://github.com/ROCm/mori/pull/1138) | feat(EPv2): intranode_kernel="v2_sdma", pure-SDMA dispatch a... | @jhchouuu | open | 2026-12-02 | 2026-12-04 |
| [#1033](https://github.com/ROCm/mori/pull/1033) | feat(cco): per-comm config with cpuAffinity and an lsaOnly g... | @jhchouuu | draft | 2026-11-17 | 2026-12-04 |
| [#1035](https://github.com/ROCm/mori/pull/1035) | feat(allocator): contract-complete torch.symm_mem backend, d... | @jhchouuu | draft | 2026-11-17 | 2026-12-04 |
| [#1034](https://github.com/ROCm/mori/pull/1034) | feat(cco): versioned host C ABI (cco_c.h 1.1) and libmori_cc... | @jhchouuu | draft | 2026-11-17 | 2026-12-04 |
| [#1165](https://github.com/ROCm/mori/pull/1165) | feat(umbp): batch fragmented L1 peer copies with SDMA | @wuyl1 | draft | 2026-12-04 | 2026-12-04 |
| [#1159](https://github.com/ROCm/mori/pull/1159) | Isolation test for mori ras ci, test only and no need to mer... | @linchen1-robot | draft | 2026-12-03 | 2026-12-04 |
| [#1056](https://github.com/ROCm/mori/pull/1056) | docs(umbp): RFC for agent context retention | @GL-AMD | draft | 2026-11-20 | 2026-12-04 |
| [#1129](https://github.com/ROCm/mori/pull/1129) | docs(umbp): RFC for KV cache retention (P1-1) | @ChongHu1123 | open | 2026-12-01 | 2026-12-04 |
| [#797](https://github.com/ROCm/mori/pull/797) | Fall back to scoped 64-bit atomics when b128 global builtins... | @aokblast | open | 2026-10-18 | 2026-12-03 |
| [#1132](https://github.com/ROCm/mori/pull/1132) | feat(umbp): a lookup leases keys held by other nodes, and in... | @isytwu | open | 2026-12-01 | 2026-12-03 |
| [#1152](https://github.com/ROCm/mori/pull/1152) | feat(m2n): add the M2N resharding planner (RFC #952, P1) | @i-chaochen | open | 2026-12-02 | 2026-12-03 |
| [#1162](https://github.com/ROCm/mori/pull/1162) | ci: /ci-rerun falls back to a re-run when the merge would re... | @jhchouuu | open | 2026-12-03 | 2026-12-03 |
| [#1142](https://github.com/ROCm/mori/pull/1142) | perf(umbp): batch promotions with deep-queue reads, parallel... | @Duyi-Wang | open | 2026-12-02 | 2026-12-03 |
| [#1143](https://github.com/ROCm/mori/pull/1143) | perf(umbp): asynchronous BatchPrefetch with a read-aware bud... | @Duyi-Wang | open | 2026-12-02 | 2026-12-03 |
| [#1153](https://github.com/ROCm/mori/pull/1153) | test(cco): add the M2N P0 substrate test over LSA, SDMA and ... | @i-chaochen | draft | 2026-12-02 | 2026-12-02 |
| [#1150](https://github.com/ROCm/mori/pull/1150) | test(umbp): remove the benches that nothing runs | @TianDi101 | open | 2026-12-02 | 2026-12-02 |
| [#1149](https://github.com/ROCm/mori/pull/1149) | refactor(umbp): remove the Redis master metadata backend | @TianDi101 | open | 2026-12-02 | 2026-12-02 |
| [#1140](https://github.com/ROCm/mori/pull/1140) | feat(umbp): restore ranges to multiple GPU destinations [3/N... | @BadrBasowid | draft | 2026-12-02 | 2026-12-02 |
| [#1093](https://github.com/ROCm/mori/pull/1093) | perf(umbp): enable fused paged gather for striped restores [... | @BadrBasowid | draft | 2026-11-25 | 2026-12-02 |
| [#1127](https://github.com/ROCm/mori/pull/1127) | feat(umbp): BatchRemove drops copies under a master too | @isytwu | open | 2026-12-01 | 2026-12-01 |
| [#1083](https://github.com/ROCm/mori/pull/1083) | perf(cco): write SDMA packets back to back, without NOP padd... | @dsidler | open | 2026-11-24 | 2026-12-01 |
| [#1110](https://github.com/ROCm/mori/pull/1110) | fix(umbp): a lookup changes nothing; a client touches what i... | @isytwu | draft | 2026-11-27 | 2026-12-01 |
| [#1112](https://github.com/ROCm/mori/pull/1112) | feat(umbp/l1): one copy - a load takes the store's copy with... | @TianDi101 | draft | 2026-11-29 | 2026-12-01 |
| [#1004](https://github.com/ROCm/mori/pull/1004) | feat(ep/v2): internode dispatch can write aiter's moe_sortin... | @jhchouuu | open | 2026-11-13 | 2026-11-30 |
| [#1105](https://github.com/ROCm/mori/pull/1105) | perf(EPv2/AsyncLL): send phases on 8 blocks, dispatch receiv... | @jhchouuu | open | 2026-11-26 | 2026-11-27 |
| [#1069](https://github.com/ROCm/mori/pull/1069) | perf(fused): SDMA MoE stage1 gemm tile-loop changes behind -... | @kawhil-amd | draft | 2026-11-22 | 2026-11-27 |
| [#1102](https://github.com/ROCm/mori/pull/1102) | feat(umbp/l1): multi-part pools (TP ranks), and evicted last... | @TianDi101 | draft | 2026-11-26 | 2026-11-26 |
| [#1096](https://github.com/ROCm/mori/pull/1096) | perf(umbp): borrow NumPy descriptors for ranged restores | @BadrBasowid | draft | 2026-11-25 | 2026-11-25 |
| [#1088](https://github.com/ROCm/mori/pull/1088) | feat(umbp/l1): carry the per-step pool calls in shared memor... | @TianDi101 | open | 2026-11-24 | 2026-11-25 |
| [#1091](https://github.com/ROCm/mori/pull/1091) | perf(umbp): a remote reader's report makes its DRAM/HBM key ... | @TianDi101 | open | 2026-11-25 | 2026-11-25 |
| [#1054](https://github.com/ROCm/mori/pull/1054) | perf(gemm-ar): stage the fp8-scatter epilogue in LDS and wid... | @kawhil-amd | open | 2026-11-19 | 2026-11-25 |
| [#1084](https://github.com/ROCm/mori/pull/1084) | perf(fused): SDMA MoE stage2 drops the plan kernel and slims... | @kawhil-amd | draft | 2026-11-24 | 2026-11-24 |
| [#1038](https://github.com/ROCm/mori/pull/1038) | fix(jit): add rocm_sysdeps include dir so hipcc finds libdrm... | @IzacharyI | open | 2026-11-18 | 2026-11-24 |
| [#1081](https://github.com/ROCm/mori/pull/1081) | Ci/radeon r9700 io dispatch | @amirakb89 | open | 2026-11-23 | 2026-11-23 |
| [#1080](https://github.com/ROCm/mori/pull/1080) | Fix/io xgmi python test stream race | @amirakb89 | open | 2026-11-23 | 2026-11-23 |
| [#1079](https://github.com/ROCm/mori/pull/1079) | [Bugfix][UMBP] Reclaim registrations of exited standalone wo... | @YukioZzz | draft | 2026-11-23 | 2026-11-23 |
| [#1077](https://github.com/ROCm/mori/pull/1077) | [Bugfix][UMBP] Keep standalone client IDs unique across PID ... | @YukioZzz | draft | 2026-11-23 | 2026-11-23 |
| [#1053](https://github.com/ROCm/mori/pull/1053) | fix(umbp/l1): fence external fetch destinations before copyi... | @wuyl1 | open | 2026-11-19 | 2026-11-23 |
| [#1072](https://github.com/ROCm/mori/pull/1072) | ci: i132ghgate-mori bounded runner gate (auto-close) | @lijinhan21 | open | 2026-11-22 | 2026-11-22 |
| [#1071](https://github.com/ROCm/mori/pull/1071) | fix(umbp): ack resent delta bundles without requesting a ful... | @ZeXi0308 | open | 2026-11-22 | 2026-11-22 |
| [#1058](https://github.com/ROCm/mori/pull/1058) | docs(umbp): RFC for role-independent KV lifetime and handoff | @GL-AMD | draft | 2026-11-20 | 2026-11-20 |
| [#1057](https://github.com/ROCm/mori/pull/1057) | docs(umbp): RFC for KV readiness estimates and routing | @GL-AMD | draft | 2026-11-20 | 2026-11-20 |
| [#1023](https://github.com/ROCm/mori/pull/1023) | feat(umbp): server-side group eviction for umbp_store (LinkG... | @TianDi101 | open | 2026-11-17 | 2026-11-19 |
| [#846](https://github.com/ROCm/mori/pull/846) | feat(io): add version/mode/layout compatibility check to han... | @kudomcho | open | 2026-10-26 | 2026-11-18 |
| [#1037](https://github.com/ROCm/mori/pull/1037) | Fix/io deregister tears down peer | @amirakb89 | open | 2026-11-18 | 2026-11-18 |
| [#1031](https://github.com/ROCm/mori/pull/1031) | docs(skills): add umbp-tuning, a framework for analyzing and... | @TianDi101 | open | 2026-11-17 | 2026-11-17 |
| [#842](https://github.com/ROCm/mori/pull/842) | fix(umbp): master routes a repeat put of an in-flight key to... | @TianDi101 | open | 2026-10-26 | 2026-11-17 |
| [#1026](https://github.com/ROCm/mori/pull/1026) | fix(umbp): a remote read that outlives the peer's read lease... | @TianDi101 | draft | 2026-11-17 | 2026-11-17 |
| [#891](https://github.com/ROCm/mori/pull/891) | [DSV4.1] Vectorize the top-6 fp4_blockwise intranode combine... | @heachary | open | 2026-11-02 | 2026-11-16 |
| [#1005](https://github.com/ROCm/mori/pull/1005) | feat(io,umbp): serve RDMA reads as owner-side writes on NICs... | @TianDi101 | open | 2026-11-14 | 2026-11-14 |
| [#941](https://github.com/ROCm/mori/pull/941) | fix(umbp): re-register standalone memory after the server re... | @charxwu | open | 2026-11-09 | 2026-11-12 |
| [#986](https://github.com/ROCm/mori/pull/986) | feat(umbp): add low-priority gather copies | @BadrBasowid | draft | 2026-11-11 | 2026-11-11 |
| [#966](https://github.com/ROCm/mori/pull/966) | feat(ep): GPU-free dispatch/combine simulation with config-d... | @TianDi101 | open | 2026-11-10 | 2026-11-11 |
| [#980](https://github.com/ROCm/mori/pull/980) | [Fix][IO] Bound TCP control frames by a shared receive deadl... | @Lzy17 | open | 2026-11-10 | 2026-11-10 |
| [#699](https://github.com/ROCm/mori/pull/699) | chore: add security scanning workflows | @haribabug | open | 2026-09-22 | 2026-11-10 |
| [#962](https://github.com/ROCm/mori/pull/962) | gemm_ar: run the triggered all-reduce's reducer beside the G... | @BKP | open | 2026-11-09 | 2026-11-10 |
| [#888](https://github.com/ROCm/mori/pull/888) | feat(umbp): direct pool ranged GET with missing-range dedupl... | @wuyl1 | open | 2026-11-02 | 2026-11-10 |
| [#885](https://github.com/ROCm/mori/pull/885) | ci: request a Claude PR review with /claude-review or the cl... | @i-chaochen | open | 2026-11-01 | 2026-11-10 |
| [#959](https://github.com/ROCm/mori/pull/959) | feat(cco): Python bindings for trigger queues | @BKP | open | 2026-11-09 | 2026-11-10 |
| [#957](https://github.com/ROCm/mori/pull/957) | feat(cco): host-armed SDMA trigger queues | @BKP | open | 2026-11-09 | 2026-11-10 |
| [#956](https://github.com/ROCm/mori/pull/956) | feat(anvil): private SDMA queues with host access to the rin... | @BKP | open | 2026-11-09 | 2026-11-10 |
| [#887](https://github.com/ROCm/mori/pull/887) | [UMBP] Add local-only PUT placement with cross-node sharing | @wuyl1 | open | 2026-11-02 | 2026-11-10 |
| [#961](https://github.com/ROCm/mori/pull/961) | gemm_ar: triggered GEMM + two-shot all-reduce op | @BKP | open | 2026-11-09 | 2026-11-09 |
| [#960](https://github.com/ROCm/mori/pull/960) | gemm_ar: gate table and gate-epilogue view | @BKP | open | 2026-11-09 | 2026-11-09 |
| [#946](https://github.com/ROCm/mori/pull/946) | fix(cco): import a torch.symm_mem buffer whose data starts i... | @jhchouuu | open | 2026-11-09 | 2026-11-09 |
| [#933](https://github.com/ROCm/mori/pull/933) | feat(io/sim): post_on_host -- per-op / per-segment cost on t... | @ZhaiFeiyue | open | 2026-11-07 | 2026-11-08 |
| [#934](https://github.com/ROCm/mori/pull/934) | fix(io/sim): skip unknown catalog fields with a warning; MOR... | @ZhaiFeiyue | open | 2026-11-07 | 2026-11-07 |
| [#632](https://github.com/ROCm/mori/pull/632) | fix(cco): take allocMutex on the window paths | @jhchouuu | open | 2026-09-02 | 2026-11-06 |
| [#904](https://github.com/ROCm/mori/pull/904) | feat(cco): example 13 -- MegaMoE Stage1 with the dispatch on... | @yangyuhuiling | draft | 2026-11-03 | 2026-11-06 |
| [#922](https://github.com/ROCm/mori/pull/922) | fix(io): name a QP that enters the error state with no faile... | @isytwu | open | 2026-11-05 | 2026-11-05 |
| [#919](https://github.com/ROCm/mori/pull/919) | feat(cco): example 14 -- the whole EP MoE layer in one persi... | @yangyuhuiling | draft | 2026-11-05 | 2026-11-05 |
| [#916](https://github.com/ROCm/mori/pull/916) | poc(cco): MoE quantise-and-dispatch with SDMA | @kawhil-amd | draft | 2026-11-04 | 2026-11-05 |
| [#884](https://github.com/ROCm/mori/pull/884) | feat(umbp): move remote ranged I/O straight between register... | @isytwu | draft | 2026-11-01 | 2026-11-04 |
| [#865](https://github.com/ROCm/mori/pull/865) | feat(umbp): the UMBP_DISTRIBUTED_* variables configure an in... | @isytwu | open | 2026-10-28 | 2026-11-04 |
| [#883](https://github.com/ROCm/mori/pull/883) | feat(umbp): lease ranged scratch slices by size instead of f... | @isytwu | draft | 2026-10-31 | 2026-11-04 |
| [#912](https://github.com/ROCm/mori/pull/912) | feat(ras): record which GPU and NICs each local engine uses ... | @i-chaochen | open | 2026-11-04 | 2026-11-04 |
| [#869](https://github.com/ROCm/mori/pull/869) | fix(rdma): opt-in workaround for KFD free-VRAM miscount of R... | @isytwu | open | 2026-10-29 | 2026-10-29 |
| [#864](https://github.com/ROCm/mori/pull/864) | fix(io): a post that runs out of SQ depth no longer leaks th... | @isytwu | open | 2026-10-28 | 2026-10-28 |
| [#863](https://github.com/ROCm/mori/pull/863) | fix(bootstrap): close sockets and peer fds on failure paths | @jhchouuu | open | 2026-10-28 | 2026-10-28 |
| [#833](https://github.com/ROCm/mori/pull/833) | fix(topology): give each NIC its closest GPUs before farther... | @MohitAMD | open | 2026-10-22 | 2026-10-22 |
| [#730](https://github.com/ROCm/mori/pull/730) | draft: perf(ep/asyncll): fuse recv-count signal onto send QP... | @yoqiu-amd | open | 2026-10-09 | 2026-10-16 |
| [#780](https://github.com/ROCm/mori/pull/780) | Dont merge, dummy perf collection Feat/ep v1 atomic free ion... | @amirakb89 | draft | 2026-10-15 | 2026-10-15 |
| [#747](https://github.com/ROCm/mori/pull/747) | perf(umbp): let a ranged-get group resolve its keys once, no... | @isytwu | draft | 2026-10-12 | 2026-10-12 |
| [#712](https://github.com/ROCm/mori/pull/712) | feat(ep): add opt-in gfx1201 EP2/EP4 support | @dongdongzhao1121 | open | 2026-09-28 | 2026-09-30 |
| [#692](https://github.com/ROCm/mori/pull/692) | feat(umbp): make the heartbeat interval changeable at runtim... | @isytwu | draft | 2026-09-21 | 2026-09-21 |
| [#682](https://github.com/ROCm/mori/pull/682) | [RDMA][ionic] Strip REMOTE_ATOMIC MR flag + restore HIP devi... | @raviguptaamd | open | 2026-09-17 | 2026-09-17 |
| [#681](https://github.com/ROCm/mori/pull/681) | Proof-of-idea adaptive MORI and Kiwi EP backend selection | @JiakunYan | draft | 2026-09-16 | 2026-09-17 |
| [#671](https://github.com/ROCm/mori/pull/671) | Include github_agpl_crawler.py in __init__.py | @WLloverSZ | draft | 2026-09-15 | 2026-09-15 |
| [#664](https://github.com/ROCm/mori/pull/664) | perf(EPv2): add validated MI308X/Thor2 MoE tuning profiles | @jhchouuu | open | 2026-09-12 | 2026-09-12 |
| [#657](https://github.com/ROCm/mori/pull/657) | new collective development for JAX/XLA | @i-chaochen | open | 2026-09-10 | 2026-09-12 |
| [#659](https://github.com/ROCm/mori/pull/659) | test(EPv2): make the routing independent of the sweep list, ... | @jhchouuu | open | 2026-09-11 | 2026-09-11 |
| [#585](https://github.com/ROCm/mori/pull/585) | Don't merge: AI NIC perf collection | @amirakb89 | draft | 2026-08-19 | 2026-08-31 |
| [#578](https://github.com/ROCm/mori/pull/578) | feat(ep/v2): TDM dispatch transport for the flydsl backend | @XingerZhu | open | 2026-08-18 | 2026-08-31 |
| [#574](https://github.com/ROCm/mori/pull/574) | Io prepared transfers v3 | @amirakb89 | open | 2026-08-17 | 2026-08-31 |
| [#539](https://github.com/ROCm/mori/pull/539) | perf(EP): tune EPv1 MI300X EP8 for DeepSeek-V4-Pro / Kimi-K3... | @kudomcho | open | 2026-08-11 | 2026-08-31 |
| [#525](https://github.com/ROCm/mori/pull/525) | bench: tuning config lookup overhead reproducer | @kudomcho | open | 2026-08-04 | 2026-08-31 |
| [#521](https://github.com/ROCm/mori/pull/521) | ep: allow EpDispatchCombineOp to be resized at runtime | @inkcherry | open | 2026-08-04 | 2026-08-31 |
| [#518](https://github.com/ROCm/mori/pull/518) | MORI-IO: CPU hot-path improvements (profile-guided) | @pemeliya | draft | 2026-08-03 | 2026-08-31 |
| [#491](https://github.com/ROCm/mori/pull/491) | fix(io): bound EventPool free-list to avoid HSA signal exhau... | @AMD-yanfeiwang | draft | 2026-07-20 | 2026-08-31 |
| [#450](https://github.com/ROCm/mori/pull/450) | a2a_gemm examples with flydsl + mori | @zjing14 | draft | 2026-07-06 | 2026-08-31 |
| [#445](https://github.com/ROCm/mori/pull/445) | feat(shmem/sdma): implement address-based device putmem_nbi_... | @zjing14 | open | 2026-07-02 | 2026-08-31 |
| [#434](https://github.com/ROCm/mori/pull/434) | Fix(io): track RDMA notification completions in transfer sta... | @amd-dlimpus | open | 2026-06-26 | 2026-08-31 |
| [#345](https://github.com/ROCm/mori/pull/345) | feat(io): add RDMA telemetry snapshot APIs | @maning00 | open | 2026-06-01 | 2026-08-31 |
| [#246](https://github.com/ROCm/mori/pull/246) | chore: vendor msgpack-c and spdlog headers, remove submodule... | @jhchouuu | open | 2026-04-01 | 2026-08-31 |
| [#177](https://github.com/ROCm/mori/pull/177) | [IO] Add TCP backend and benchmark/test coverage | @maning00 | open | 2026-03-02 | 2026-08-31 |
| [#92](https://github.com/ROCm/mori/pull/92) | Enhancement of mori ep unit test | @dongmin-ra | open | 2025-10-23 | 2026-08-31 |
| [#598](https://github.com/ROCm/mori/pull/598) | tune(ep/v2): give fp8 dispatch its own gfx1250 EP4 row | @jhchouuu | open | 2026-08-24 | 2026-08-31 |
| [#1202](https://github.com/ROCm/mori/pull/1202) | feat(cco): put2dPtr / get2dPtr, 2D SDMA on resolved addresse... | @TennyWang1223 | merged | 2026-12-11 | 2026-12-11 |
| [#1178](https://github.com/ROCm/mori/pull/1178) | fix(cco): the drain re-rings an SDMA queue whose last doorbe... | @yangyuhuiling | merged | 2026-12-07 | 2026-12-11 |
| [#818](https://github.com/ROCm/mori/pull/818) | refactor(core): one vector load/store and WarpAccum implemen... | @pemeliya | merged | 2026-10-20 | 2026-12-11 |
| [#1203](https://github.com/ROCm/mori/pull/1203) | ccl: FSDP2 SDMA all-gather on the parameter-major AllGather ... | @inkcherry | merged | 2026-12-11 | 2026-12-11 |
| [#1199](https://github.com/ROCm/mori/pull/1199) | feat(cco/flydsl): bind the GDA window signal, counters, narr... | @jhchouuu | merged | 2026-12-10 | 2026-12-11 |
| [#1198](https://github.com/ROCm/mori/pull/1198) | fix(topology): stop the NIC sysfs BDF walk at the root | @jhchouuu | merged | 2026-12-10 | 2026-12-11 |
| [#1197](https://github.com/ROCm/mori/pull/1197) | ci: restore MI355X-AINIC internode jobs on mi355-gpu-49/50 | @QizhouZhang97 | merged | 2026-12-10 | 2026-12-10 |
| [#1183](https://github.com/ROCm/mori/pull/1183) | perf(umbp): cheaper SDMA batch copy: reuse the op arrays, 40... | @kawhil-amd | merged | 2026-12-08 | 2026-12-10 |
| [#1158](https://github.com/ROCm/mori/pull/1158) | feat(umbp): one cache_remote_range_fetches setting for copie... | @isytwu | merged | 2026-12-03 | 2026-12-10 |
| [#1167](https://github.com/ROCm/mori/pull/1167) | fix(cco): SDMA reaches every LSA peer, including across a vP... | @jhchouuu | merged | 2026-12-04 | 2026-12-08 |
| [#1145](https://github.com/ROCm/mori/pull/1145) | refactor(umbp): remove config fields and environment variabl... | @TianDi101 | merged | 2026-12-02 | 2026-12-07 |
| [#1128](https://github.com/ROCm/mori/pull/1128) | feat(umbp): SDMA batch copy through ROCr for HbmCopyEngine (... | @kawhil-amd | merged | 2026-12-01 | 2026-12-07 |
| [#1122](https://github.com/ROCm/mori/pull/1122) | fix(ep/v2): drop out-of-range expert ids internode and zero ... | @jhchouuu | merged | 2026-11-30 | 2026-12-03 |
| [#1103](https://github.com/ROCm/mori/pull/1103) | ci: /ci-rerun merges the current main into the PR branch and... | @jhchouuu | merged | 2026-11-26 | 2026-12-03 |
| [#1123](https://github.com/ROCm/mori/pull/1123) | fix(topology): match NICs over every GPU of the host, not on... | @sudhu2k | merged | 2026-11-30 | 2026-12-03 |
| [#1147](https://github.com/ROCm/mori/pull/1147) | refactor(umbp): remove the SSD follower (read-only shared) m... | @TianDi101 | merged | 2026-12-02 | 2026-12-02 |
| [#1146](https://github.com/ROCm/mori/pull/1146) | refactor(umbp): remove the flat weighted placement mode | @TianDi101 | merged | 2026-12-02 | 2026-12-02 |
| [#1148](https://github.com/ROCm/mori/pull/1148) | refactor(umbp): remove DummySsdTier | @TianDi101 | merged | 2026-12-02 | 2026-12-02 |
| [#1141](https://github.com/ROCm/mori/pull/1141) | docs(sdma): document the odd SDMA engines and add known issu... | @kawhil-amd | merged | 2026-12-02 | 2026-12-02 |
| [#1133](https://github.com/ROCm/mori/pull/1133) | feat(application): optionally write back the L2 before uncac... | @jhchouuu | merged | 2026-12-01 | 2026-12-02 |
| [#1108](https://github.com/ROCm/mori/pull/1108) | feat(sdma): use odd SDMA engines where a kernel can ring the... | @kawhil-amd | merged | 2026-11-27 | 2026-12-02 |
| [#1137](https://github.com/ROCm/mori/pull/1137) | test(umbp): build restore scheduler test plans within host r... | @TianDi101 | merged | 2026-12-02 | 2026-12-02 |
| [#1114](https://github.com/ROCm/mori/pull/1114) | feat(umbp): register HIP GEM buffers with the standalone ser... | @isytwu | merged | 2026-11-30 | 2026-12-02 |
| [#1135](https://github.com/ROCm/mori/pull/1135) | feat(umbp): opt-in madvise THP for prefaulted anonymous host... | @seungrokj | merged | 2026-12-01 | 2026-12-02 |
| [#1024](https://github.com/ROCm/mori/pull/1024) | feat(umbp): one-hop UALink fabric paths between DRAM and HBM... | @TianDi101 | merged | 2026-11-17 | 2026-12-01 |
| [#1074](https://github.com/ROCm/mori/pull/1074) | feat(umbp): add direct native L1 sharing across trays | @wuyl1 | merged | 2026-11-23 | 2026-12-01 |
| [#1051](https://github.com/ROCm/mori/pull/1051) | feat(rdma): HIP GEM allocator so RDMA-registered KV caches a... | @isytwu | merged | 2026-11-19 | 2026-12-01 |
| [#1050](https://github.com/ROCm/mori/pull/1050) | fix(umbp): a lookup leases the keys it finds instead of rene... | @isytwu | merged | 2026-11-19 | 2026-12-01 |
| [#1125](https://github.com/ROCm/mori/pull/1125) | docs(io): sharing NICs with MoRI EP - when KV transfers slow... | @isytwu | merged | 2026-12-01 | 2026-12-01 |
| [#1117](https://github.com/ROCm/mori/pull/1117) | feat(cco): one device bitcode per GPU arch, built ahead of t... | @jhchouuu | merged | 2026-11-30 | 2026-12-01 |
| [#1039](https://github.com/ROCm/mori/pull/1039) | feat(umbp): BatchRemove, so a client can drop objects it wil... | @isytwu | merged | 2026-11-18 | 2026-12-01 |
| [#1111](https://github.com/ROCm/mori/pull/1111) | feat(umbp/l1): the store's own eviction is told to the L1 po... | @TianDi101 | merged | 2026-11-29 | 2026-12-01 |
| [#1107](https://github.com/ROCm/mori/pull/1107) | feat(umbp/l1): multi-part pools, and evicted last copies go ... | @TianDi101 | merged | 2026-11-27 | 2026-12-01 |
| [#1042](https://github.com/ROCm/mori/pull/1042) | feat(cco): ccoProxy, a host-proxy RDMA transport (KIWI step ... | @jhchouuu | merged | 2026-11-19 | 2026-11-30 |
| [#1049](https://github.com/ROCm/mori/pull/1049) | perf(umbp): search the page bitmap a word at a time | @isytwu | merged | 2026-11-19 | 2026-11-30 |
| [#1067](https://github.com/ROCm/mori/pull/1067) | fix(io): preserve GEM pointer device with HIP VMM mapping | @YukioZzz | merged | 2026-11-21 | 2026-11-30 |
| [#996](https://github.com/ROCm/mori/pull/996) | perf(ep/v2): atomic-free inter-node signalling, lower v2_ll ... | @jhchouuu | merged | 2026-11-13 | 2026-11-30 |
| [#1106](https://github.com/ROCm/mori/pull/1106) | perf(EPv2): HIP dispatch rows for EP8 model shapes on MI300X... | @jhchouuu | merged | 2026-11-26 | 2026-11-27 |
| [#1094](https://github.com/ROCm/mori/pull/1094) | examples(ep): JAX MoE block on dispatch/combine  | @pemeliya | merged | 2026-11-25 | 2026-11-27 |
| [#1098](https://github.com/ROCm/mori/pull/1098) | fix(gfx1250): pass the TDM descriptor groups as unsigned vec... | @mhalk | merged | 2026-11-25 | 2026-11-27 |
| [#1101](https://github.com/ROCm/mori/pull/1101) | cco: open the NICs only when a peer needs RDMA | @jhchouuu | merged | 2026-11-26 | 2026-11-26 |
| [#1104](https://github.com/ROCm/mori/pull/1104) | ci(umbp): run the io_uring storage tests on io_uring | @TianDi101 | merged | 2026-11-26 | 2026-11-26 |
| [#1086](https://github.com/ROCm/mori/pull/1086) | fix(umbp): submit an io_uring request again when it complete... | @Hoipang | merged | 2026-11-24 | 2026-11-26 |
| [#1100](https://github.com/ROCm/mori/pull/1100) | fix(shmem): broadcast UniqueId from the subgroup leader's gl... | @zhenhantech | merged | 2026-11-26 | 2026-11-26 |
| [#1059](https://github.com/ROCm/mori/pull/1059) | perf(EPv2): replace the intranode dispatch with a block-per-... | @kawhil-amd | merged | 2026-11-20 | 2026-11-26 |
| [#1099](https://github.com/ROCm/mori/pull/1099) | ci: switch off the AsyncLL quantized combine step, which red... | @kawhil-amd | merged | 2026-11-26 | 2026-11-26 |
| [#1089](https://github.com/ROCm/mori/pull/1089) | perf(umbp/l1): cheaper pool manager bookkeeping, and grants ... | @TianDi101 | merged | 2026-11-24 | 2026-11-25 |
| [#1078](https://github.com/ROCm/mori/pull/1078) | [Bugfix][UMBP] Confirm lookup hits while acquiring their lea... | @YukioZzz | merged | 2026-11-23 | 2026-11-25 |
| [#1066](https://github.com/ROCm/mori/pull/1066) | fix(cco): create SDMA queues only for an explicit sdma_queue... | @jhchouuu | merged | 2026-11-20 | 2026-11-25 |
| [#1082](https://github.com/ROCm/mori/pull/1082) | fix(umbp/l1): nine pool and copy defects from the #1045 revi... | @TianDi101 | merged | 2026-11-24 | 2026-11-25 |
| [#910](https://github.com/ROCm/mori/pull/910) | feat(ras): link round-trip time and clock offset (RAS 3/5) | @i-chaochen | merged | 2026-11-04 | 2026-11-25 |
| [#1087](https://github.com/ROCm/mori/pull/1087) | perf(EPv2): fp8 quantized combine for single-node SDMA Async... | @kawhil-amd | merged | 2026-11-24 | 2026-11-25 |
| [#1090](https://github.com/ROCm/mori/pull/1090) | ci(umbp): run every UMBP C++ unit test, not only the umbp_-n... | @TianDi101 | merged | 2026-11-25 | 2026-11-25 |
| [#985](https://github.com/ROCm/mori/pull/985) | feat(umbp): opt-in NIC loopback for local host<->GPU copies | @kawhil-amd | merged | 2026-11-11 | 2026-11-25 |
| [#1075](https://github.com/ROCm/mori/pull/1075) | fix(ep): AsyncLL and InterNodeV1LL dispatch send -1 expert s... | @PerryZhang01 | merged | 2026-11-23 | 2026-11-25 |
| [#795](https://github.com/ROCm/mori/pull/795) | fix(EPv2): map the gfx942 HF and VF device IDs to their mode... | @jeffdaily | merged | 2026-10-17 | 2026-11-25 |
| [#1085](https://github.com/ROCm/mori/pull/1085) | fix(ep/v2): FlyDSL intranode dispatch drops slots with a neg... | @Duyi-Wang | merged | 2026-11-24 | 2026-11-25 |
| [#1062](https://github.com/ROCm/mori/pull/1062) | fix(umbp): answer UNKNOWN to keepalives and deltas from expi... | @ZeXi0308 | merged | 2026-11-20 | 2026-11-24 |
| [#1076](https://github.com/ROCm/mori/pull/1076) | ci: run the EPv2 internode test on the MI300X pair, in PR CI... | @jhchouuu | merged | 2026-11-23 | 2026-11-24 |
| [#998](https://github.com/ROCm/mori/pull/998) | fix(jit): release the JIT build lock when its holder dies | @jhchouuu | merged | 2026-11-13 | 2026-11-24 |
| [#1065](https://github.com/ROCm/mori/pull/1065) | feat(ep/v2): HIP intranode on gfx942/gfx950: token dropping,... | @jhchouuu | merged | 2026-11-20 | 2026-11-24 |
| [#1045](https://github.com/ROCm/mori/pull/1045) | feat(umbp/l1): adopt the engine's KV memory, and fetch into ... | @yhl-amd | merged | 2026-11-19 | 2026-11-24 |
| [#825](https://github.com/ROCm/mori/pull/825) | feat(umbp): add multi-GPU KV cache restores | @BadrBasowid | merged | 2026-10-21 | 2026-11-24 |
| [#1073](https://github.com/ROCm/mori/pull/1073) | fix(umbp): a coalesced HBM copy never crosses a host registr... | @TianDi101 | merged | 2026-11-23 | 2026-11-23 |
| [#848](https://github.com/ROCm/mori/pull/848) | Feat/io receiver fence | @amirakb89 | merged | 2026-10-27 | 2026-11-23 |
| [#1064](https://github.com/ROCm/mori/pull/1064) | fix(EPv2/gfx1250): derive the dispatch warp default from the... | @kawhil-amd | merged | 2026-11-20 | 2026-11-23 |
| [#937](https://github.com/ROCm/mori/pull/937) | perf(ep/v1ll): lower MI355X EP32 small-batch latency for hid... | @jhchouuu | merged | 2026-11-09 | 2026-11-23 |
| [#1043](https://github.com/ROCm/mori/pull/1043) | perf(EPv2/gfx1250): EP4 fp8 / fp4 push combine fills its rin... | @zhangfei829 | merged | 2026-11-19 | 2026-11-23 |
| [#1025](https://github.com/ROCm/mori/pull/1025) | perf(EPv2/gfx1250): EP4 fp8 / fp4 dispatch cuts its metadata... | @zhangfei829 | merged | 2026-11-17 | 2026-11-23 |
| [#1012](https://github.com/ROCm/mori/pull/1012) | feat(ep/v2): explicit 1x32/1x128 combine quant formats, serv... | @jhchouuu | merged | 2026-11-16 | 2026-11-20 |
| [#950](https://github.com/ROCm/mori/pull/950) | feat(ep): sync KIWI EP with upstream tuning, proxy affinity ... | @charlifu | merged | 2026-11-09 | 2026-11-19 |
| [#1052](https://github.com/ROCm/mori/pull/1052) | docs(netmon): dashboard screenshots in the netmon and xgmi-n... | @TianDi101 | merged | 2026-11-19 | 2026-11-19 |
| [#1046](https://github.com/ROCm/mori/pull/1046) | ci: switch off the MI355X-AINIC jobs while the runner is dow... | @QizhouZhang97 | merged | 2026-11-19 | 2026-11-19 |
| [#1002](https://github.com/ROCm/mori/pull/1002) | feat(netmon): multi-gpus XGMI bandwidth recorder with a Graf... | @kawhil-amd | merged | 2026-11-13 | 2026-11-19 |
| [#1028](https://github.com/ROCm/mori/pull/1028) | fix(jit/v2): a plan call's arch= applies to that call only | @jhchouuu | merged | 2026-11-17 | 2026-11-19 |
| [#1000](https://github.com/ROCm/mori/pull/1000) | feat(netmon): ainic-netmon, a millisecond-level AINIC counte... | @maning00 | merged | 2026-11-13 | 2026-11-19 |
| [#1029](https://github.com/ROCm/mori/pull/1029) | feat(io): report once when READs go over AINIC firmware that... | @isytwu | merged | 2026-11-17 | 2026-11-19 |
| [#1040](https://github.com/ROCm/mori/pull/1040) | fix(topology): a bridge without bus numbers no longer aborts... | @TianDi101 | merged | 2026-11-18 | 2026-11-19 |
| [#1036](https://github.com/ROCm/mori/pull/1036) | perf(umbp): keep HBM writes on the source GPU and gather acr... | @TianDi101 | merged | 2026-11-18 | 2026-11-19 |
| [#1041](https://github.com/ROCm/mori/pull/1041) | perf(umbp): a remote reader's report releases its SSD stagin... | @TianDi101 | merged | 2026-11-18 | 2026-11-19 |
| [#1027](https://github.com/ROCm/mori/pull/1027) | docs(known-issues): amdgpu miscounts RDMA-registered VRAM (I... | @isytwu | merged | 2026-11-17 | 2026-11-18 |
| [#787](https://github.com/ROCm/mori/pull/787) | fix(umbp): a remote read checks after the copy that it read ... | @TianDi101 | merged | 2026-10-16 | 2026-11-18 |

## flydsl (Active Development)
Repo: `ROCm/FlyDSL` | Last collected: 2026-12-13T23:18:22Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#1614](https://github.com/ROCm/FlyDSL/pull/1614) | [Bugfix] Check the value type in tensor[i] = value and conve... | @menglcai-amd | draft | 2026-12-13 | 2026-12-13 |
| [#1615](https://github.com/ROCm/FlyDSL/pull/1615) | [Bugfix] Preserve full benchmark keys in the table parsed by... | @Zhuoxi2000 | open | 2026-12-13 | 2026-12-13 |
| [#1384](https://github.com/ROCm/FlyDSL/pull/1384) | [Feature][DSL] Add warp vote collectives and warp argmax/arg... | @dimitri91209 | open | 2026-11-07 | 2026-12-13 |
| [#1385](https://github.com/ROCm/FlyDSL/pull/1385) | [Feature][DSL] Add Fast Walsh-Hadamard Transform (fx.hadamar... | @dimitri91209 | open | 2026-11-07 | 2026-12-13 |
| [#1377](https://github.com/ROCm/FlyDSL/pull/1377) | [Dialect][DSL] Add GFX120X SWMMAC 2:4 sparse MMA dialect ato... | @dimitri91209 | open | 2026-11-05 | 2026-12-13 |
| [#1375](https://github.com/ROCm/FlyDSL/pull/1375) | [DSL] Add ROCDL wrappers for FP8/BF8/F16 conversion, dot, ma... | @dimitri91209 | open | 2026-11-05 | 2026-12-13 |
| [#1611](https://github.com/ROCm/FlyDSL/pull/1611) | [DSL] Add fx.fake_use to keep values live through llvm.fake.... | @ruanjm | open | 2026-12-11 | 2026-12-12 |
| [#1572](https://github.com/ROCm/FlyDSL/pull/1572) | [Bugfix] Reject fx.rocdl.wave_id() before gfx12 instead of a... | @jhinpan | open | 2026-12-04 | 2026-12-11 |
| [#1596](https://github.com/ROCm/FlyDSL/pull/1596) | Bump ROCm/rocm-security-gh/.github/workflows/security-baseli... | @dependabot[bot] | open | 2026-12-07 | 2026-12-11 |
| [#1609](https://github.com/ROCm/FlyDSL/pull/1609) | Bump the github-actions group across 1 directory with 11 upd... | @dependabot[bot] | open | 2026-12-10 | 2026-12-11 |
| [#1588](https://github.com/ROCm/FlyDSL/pull/1588) | [Docs] Slim CLAUDE.md and move task-specific guidance into s... | @sjfeng1999 | open | 2026-12-07 | 2026-12-10 |
| [#1600](https://github.com/ROCm/FlyDSL/pull/1600) | [DSL][Regions] Introduce a framework for low-level tuning in... | @Phil-amd | open | 2026-12-08 | 2026-12-10 |
| [#1608](https://github.com/ROCm/FlyDSL/pull/1608) | [DSL][Regions] Add machine-instruction calls for manual code | @Phil-amd | draft | 2026-12-09 | 2026-12-10 |
| [#1610](https://github.com/ROCm/FlyDSL/pull/1610) | [ROCDL] Introduce experimental inst module | @sjfeng1999 | draft | 2026-12-10 | 2026-12-10 |
| [#1605](https://github.com/ROCm/FlyDSL/pull/1605) | [DSL][Regions] Support region modes on gfx1250 | @Phil-amd | open | 2026-12-09 | 2026-12-09 |
| [#1603](https://github.com/ROCm/FlyDSL/pull/1603) | [Kernel][Perf] Launch rmsnorm_autotuned through a cached com... | @menglcai-amd | open | 2026-12-08 | 2026-12-08 |
| [#901](https://github.com/ROCm/FlyDSL/pull/901) | Add Optimized MoE Routing Path | @amd-wsung102 | open | 2026-07-24 | 2026-12-08 |
| [#1601](https://github.com/ROCm/FlyDSL/pull/1601) | [Kernel][Bugfix] Fix the RDNA4 GEMM swizzle for a partial la... | @menglcai-amd | open | 2026-12-08 | 2026-12-08 |
| [#1540](https://github.com/ROCm/FlyDSL/pull/1540) | [Kernel][Perf] Pick the gfx950 A16W16 GEMM launch from the t... | @Arist12 | open | 2026-11-28 | 2026-12-08 |
| [#1396](https://github.com/ROCm/FlyDSL/pull/1396) | [Kernel][Perf] Add a small-M kernel to the FP8 8-wave GEMM | @Arist12 | open | 2026-11-11 | 2026-12-08 |
| [#1430](https://github.com/ROCm/FlyDSL/pull/1430) | [Bugfix] Wait for the last B0 and A0 tiles in the FP8 8-wave... | @Arist12 | open | 2026-11-18 | 2026-12-07 |
| [#1581](https://github.com/ROCm/FlyDSL/pull/1581) | [Kernel][Perf] Launch the bf16/f16 flash-attention kernels t... | @Arist12 | open | 2026-12-06 | 2026-12-07 |
| [#1574](https://github.com/ROCm/FlyDSL/pull/1574) | [Doc] Say that every range() loop is a runtime scf.for; docu... | @jhinpan | open | 2026-12-04 | 2026-12-07 |
| [#1227](https://github.com/ROCm/FlyDSL/pull/1227) | [Kernel][Perf] Tune RMSNorm for gfx1250: BF16 hardware conve... | @jhinpan | open | 2026-10-06 | 2026-12-07 |
| [#1593](https://github.com/ROCm/FlyDSL/pull/1593) | [Kernel][Perf] Launch the RDNA3 GEMMs through a cached compi... | @menglcai-amd | open | 2026-12-07 | 2026-12-07 |
| [#1585](https://github.com/ROCm/FlyDSL/pull/1585) | [CI] Downstream jobs: count only the failures the CI wheel c... | @coderfeli | open | 2026-12-07 | 2026-12-07 |
| [#1554](https://github.com/ROCm/FlyDSL/pull/1554) | [DSL] Document control flow and fix error-prone rewriter pat... | @sjfeng1999 | open | 2026-12-01 | 2026-12-07 |
| [#1577](https://github.com/ROCm/FlyDSL/pull/1577) | [Bugfix] Compile without the disk cache when its directory c... | @Arist12 | open | 2026-12-05 | 2026-12-07 |
| [#1583](https://github.com/ROCm/FlyDSL/pull/1583) | [LLVM] Access CodeGenOptions::Global directly for scoped llv... | @jli-melchior | draft | 2026-12-07 | 2026-12-07 |
| [#1528](https://github.com/ROCm/FlyDSL/pull/1528) | [Bugfix] Stop products of dynamic shape extents from wrappin... | @Phil-amd | open | 2026-11-26 | 2026-12-04 |
| [#1453](https://github.com/ROCm/FlyDSL/pull/1453) | [Kernel][Perf] Pick the MXFP4 GEMM geometry from M and pipel... | @Monstertail | open | 2026-11-19 | 2026-12-03 |
| [#1350](https://github.com/ROCm/FlyDSL/pull/1350) | [CDNA5] Add indexed-addressing plumbing to the TDM atom | @xudoyuan | draft | 2026-10-30 | 2026-12-03 |
| [#1490](https://github.com/ROCm/FlyDSL/pull/1490) | [Bugfix] Require flat_out_scale for the quantizing mxfp_moe ... | @Nikunj-Mehndiratta | open | 2026-11-23 | 2026-12-03 |
| [#1489](https://github.com/ROCm/FlyDSL/pull/1489) | [Bugfix] Reject a non-contiguous out in flydsl_flash_attn_fu... | @Nikunj-Mehndiratta | open | 2026-11-23 | 2026-12-03 |
| [#1515](https://github.com/ROCm/FlyDSL/pull/1515) | [ROCDL] Hoist loop-invariant lane intrinsics and LDS DMA M0 ... | @sjfeng1999 | draft | 2026-11-25 | 2026-12-03 |
| [#1535](https://github.com/ROCm/FlyDSL/pull/1535) | [Refactor] Align registration with upstream MLIR and make ba... | @sjfeng1999 | open | 2026-11-26 | 2026-12-03 |
| [#1557](https://github.com/ROCm/FlyDSL/pull/1557) | [Runtime] Reuse a live ROCm torch context for arch detection | @Shan2L | open | 2026-12-02 | 2026-12-02 |
| [#1550](https://github.com/ROCm/FlyDSL/pull/1550) | [Test] Add a regression test for the fp8 flash-attn stagger ... | @thechenli | open | 2026-12-01 | 2026-12-01 |
| [#1495](https://github.com/ROCm/FlyDSL/pull/1495) | [Bugfix] Fix the NeoX pair lane in fused_rope_cache for head... | @merrittttt | open | 2026-11-24 | 2026-11-30 |
| [#1506](https://github.com/ROCm/FlyDSL/pull/1506) | [Bugfix] Fix the V page-id LDS race in pa_decode_tile_kernel | @thechenli | open | 2026-11-25 | 2026-11-30 |
| [#1531](https://github.com/ROCm/FlyDSL/pull/1531) | [Feat] Add a max_flat_work_group_size compile hint | @Phil-amd | open | 2026-11-26 | 2026-11-29 |
| [#1527](https://github.com/ROCm/FlyDSL/pull/1527) | [Bugfix] Reject a gfx1250 WMMA C modifier in a multi-K fx.ge... | @Phil-amd | open | 2026-11-25 | 2026-11-29 |
| [#1487](https://github.com/ROCm/FlyDSL/pull/1487) | [Bugfix] Add FLYDSL_RUNTIME_LINE_BUFFERED_STDOUT so device p... | @Nikunj-Mehndiratta | open | 2026-11-23 | 2026-11-28 |
| [#976](https://github.com/ROCm/FlyDSL/pull/976) | [Feat] Add an experimental cuda nvvm backend | @sjfeng1999 | open | 2026-08-06 | 2026-11-28 |
| [#1537](https://github.com/ROCm/FlyDSL/pull/1537) | [Coop] Add warp_sort: the call picks the bitonic network or ... | @jhinpan | open | 2026-11-27 | 2026-11-27 |
| [#1514](https://github.com/ROCm/FlyDSL/pull/1514) | [Bugfix] Fix the A-buffer refill LDS race in fp8_gemm_4wave | @thechenli | open | 2026-11-25 | 2026-11-25 |
| [#1507](https://github.com/ROCm/FlyDSL/pull/1507) | [Bugfix] Fix the query-scale LDS race in pa_decode_sw_kernel | @thechenli | open | 2026-11-25 | 2026-11-25 |
| [#1505](https://github.com/ROCm/FlyDSL/pull/1505) | [Bugfix] Fix the P/query LDS race in pa_decode_metadata_kern... | @thechenli | open | 2026-11-25 | 2026-11-25 |
| [#1504](https://github.com/ROCm/FlyDSL/pull/1504) | [Bugfix] Fix the KV buffer reuse race in mla_fwd_decode_m16x... | @thechenli | open | 2026-11-25 | 2026-11-25 |
| [#1510](https://github.com/ROCm/FlyDSL/pull/1510) | [Bugfix] Fix early flag stores in the write-mode custom all-... | @thechenli | draft | 2026-11-25 | 2026-11-25 |
| [#1508](https://github.com/ROCm/FlyDSL/pull/1508) | [Bugfix] Add an end handshake to the 1-stage custom all-redu... | @thechenli | draft | 2026-11-25 | 2026-11-25 |
| [#1343](https://github.com/ROCm/FlyDSL/pull/1343) | [Bugfix] Keep every frame of an op's call chain in debug inf... | @hanli0612 | open | 2026-10-28 | 2026-11-24 |
| [#1499](https://github.com/ROCm/FlyDSL/pull/1499) | llvm update to coexec scheduler  branch | @jli-melchior | draft | 2026-11-24 | 2026-11-24 |
| [#1498](https://github.com/ROCm/FlyDSL/pull/1498) | [Bugfix] Fix cross-wave-group LDS races in the gemm_a16w16 g... | @merrittttt | open | 2026-11-24 | 2026-11-24 |
| [#1485](https://github.com/ROCm/FlyDSL/pull/1485) | [Bugfix] Step 4 and 6-bit view offsets in bytes | @Phil-amd | open | 2026-11-23 | 2026-11-23 |
| [#1484](https://github.com/ROCm/FlyDSL/pull/1484) | [Feat] Add CompiledFunction.kernel_names() | @coderfeli | open | 2026-11-23 | 2026-11-23 |
| [#1486](https://github.com/ROCm/FlyDSL/pull/1486) | [Skills] Batch: debug-flydsl-kernel, prefetch-data-load, fly... | @fsx950223 | open | 2026-11-23 | 2026-11-23 |
| [#1326](https://github.com/ROCm/FlyDSL/pull/1326) | [JIT] flyc.compile[hints] no longer leaves its hints on the ... | @Phil-amd | open | 2026-10-26 | 2026-11-23 |
| [#1479](https://github.com/ROCm/FlyDSL/pull/1479) | [Bugfix] Fix wrong flash_attn_generic cross-attention result... | @merrittttt | open | 2026-11-22 | 2026-11-22 |
| [#1478](https://github.com/ROCm/FlyDSL/pull/1478) | [Bugfix] Add the missing barrier before p23_kernel overwrite... | @merrittttt | open | 2026-11-22 | 2026-11-22 |
| [#1380](https://github.com/ROCm/FlyDSL/pull/1380) | [Windows][CI] Add a Windows gfx1201 GPU workflow | @Phil-amd | draft | 2026-11-06 | 2026-11-22 |
| [#1476](https://github.com/ROCm/FlyDSL/pull/1476) | [Bugfix] Fix dropped rmsnorm tail elements when BLOCK_THREAD... | @merrittttt | open | 2026-11-22 | 2026-11-22 |
| [#1452](https://github.com/ROCm/FlyDSL/pull/1452) | [Kernel][Perf] Split the KV range of under-filled paged FP8 ... | @Monstertail | open | 2026-11-19 | 2026-11-19 |
| [#1422](https://github.com/ROCm/FlyDSL/pull/1422) | [Kernel][Perf] Add 128x128 and 64x64 tiles to the MXFP8 8-wa... | @Monstertail | open | 2026-11-16 | 2026-11-19 |
| [#1448](https://github.com/ROCm/FlyDSL/pull/1448) | [Kernel][Perf] Pick the paged flash-attention CTA height fro... | @Monstertail | draft | 2026-11-19 | 2026-11-19 |
| [#1443](https://github.com/ROCm/FlyDSL/pull/1443) | [Kernel][Perf] Register-cached vectorised LayerNorm smooth q... | @Monstertail | draft | 2026-11-18 | 2026-11-18 |
| [#1442](https://github.com/ROCm/FlyDSL/pull/1442) | [Kernel][Perf] Multi-row blocks and f32 vectorisation for La... | @Monstertail | draft | 2026-11-18 | 2026-11-18 |
| [#1441](https://github.com/ROCm/FlyDSL/pull/1441) | [Kernel][Perf] Single-pass fused add + RMSNorm + smooth quan... | @Monstertail | draft | 2026-11-18 | 2026-11-18 |
| [#1440](https://github.com/ROCm/FlyDSL/pull/1440) | [Kernel][Perf] Vectorise fused add + RMSNorm forward for eve... | @Monstertail | draft | 2026-11-18 | 2026-11-18 |
| [#1439](https://github.com/ROCm/FlyDSL/pull/1439) | [Kernel][Perf] Single-sweep vectorised RMSNorm dynamic quant | @Monstertail | draft | 2026-11-18 | 2026-11-18 |
| [#1421](https://github.com/ROCm/FlyDSL/pull/1421) | [Kernel][Perf] Split wide softmax rows across blocks | @Monstertail | draft | 2026-11-16 | 2026-11-18 |
| [#1404](https://github.com/ROCm/FlyDSL/pull/1404) | [Kernel] Add gfx1100 bf16 MoE (grouped WMMA GEMM + wave32 ro... | @vlluvia | open | 2026-11-12 | 2026-11-18 |
| [#1432](https://github.com/ROCm/FlyDSL/pull/1432) | [AST] Apply the structural rewrites in one walk | @xudoyuan | draft | 2026-11-18 | 2026-11-18 |
| [#1267](https://github.com/ROCm/FlyDSL/pull/1267) | [Runtime] Report GPU last-level cache size from KFD | @qiangpan2 | open | 2026-10-11 | 2026-11-17 |
| [#1417](https://github.com/ROCm/FlyDSL/pull/1417) | [test] Locate libamdhip64 for AOT export links on TheRock pi... | @jli-melchior | draft | 2026-11-16 | 2026-11-17 |
| [#1400](https://github.com/ROCm/FlyDSL/pull/1400) | [Feat] Honor divisibility info in the Int32/64 type | @sjfeng1999 | draft | 2026-11-12 | 2026-11-16 |
| [#1216](https://github.com/ROCm/FlyDSL/pull/1216) | [Kernel] Add dense Flash Attention for gfx1100 | @vlluvia | open | 2026-09-30 | 2026-11-12 |
| [#869](https://github.com/ROCm/FlyDSL/pull/869) | [Kernel] Add CDNA SageAttention kernel | @LiuYinfeng01 | open | 2026-07-16 | 2026-11-12 |
| [#1383](https://github.com/ROCm/FlyDSL/pull/1383) | [Feature][DSL] Add quantization codecs extension (fx.quant) | @dimitri91209 | draft | 2026-11-07 | 2026-11-10 |
| [#1316](https://github.com/ROCm/FlyDSL/pull/1316) | [Kernel][Refactor] Extract shared softmax row-copy helpers | @ppppqp | draft | 2026-10-21 | 2026-11-06 |
| [#1303](https://github.com/ROCm/FlyDSL/pull/1303) | [Kernel] rdna3 GEMM: serve any M and any N, down to a 16x16 ... | @vlluvia | draft | 2026-10-16 | 2026-11-06 |
| [#1244](https://github.com/ROCm/FlyDSL/pull/1244) | [Doc] Add GLM and Kimi-K3 mono-kernel performance reports | @james-huang09 | draft | 2026-10-09 | 2026-11-06 |
| [#1234](https://github.com/ROCm/FlyDSL/pull/1234) | [Kernel]feat(dsv4): add the DeepSeek-V4 decode MonoKernel | @amd-weisun | open | 2026-10-07 | 2026-11-06 |
| [#1155](https://github.com/ROCm/FlyDSL/pull/1155) | gfx950 flex attention with user score/mask mods | @RichardChamberlain1 | open | 2026-09-17 | 2026-11-06 |
| [#1139](https://github.com/ROCm/FlyDSL/pull/1139) | [Kernel][Perf] Align gfx950 BF16 D128 attention with OPUS | @coderfeli | open | 2026-09-15 | 2026-11-06 |
| [#1137](https://github.com/ROCm/FlyDSL/pull/1137) | [Kernel][Perf] Fix and tune gfx950 dense FP8 attention | @coderfeli | open | 2026-09-15 | 2026-11-06 |
| [#1126](https://github.com/ROCm/FlyDSL/pull/1126) | [Kernel][Perf] Optimize gfx950 head64 prefill attention | @michael604work | open | 2026-09-11 | 2026-11-06 |
| [#1125](https://github.com/ROCm/FlyDSL/pull/1125) | [Perf] gemm_bf16 gfx1250: cross-tile carry to hide K-tile pr... | @amd-hhashemi | open | 2026-09-11 | 2026-11-06 |
| [#1113](https://github.com/ROCm/FlyDSL/pull/1113) | [Bugfix][Kernel] Fix fused RoPE for head dimension 96 | @tangzzycc | open | 2026-09-09 | 2026-11-06 |
| [#1108](https://github.com/ROCm/FlyDSL/pull/1108) | [Bugfix][Benchmark] Fix compiler API usage in Softmax and RM... | @tangzzycc | open | 2026-09-09 | 2026-11-06 |
| [#1104](https://github.com/ROCm/FlyDSL/pull/1104) |  deepseekv3 r1 tune config | @Yaowu-Xiong | open | 2026-09-08 | 2026-11-06 |
| [#1056](https://github.com/ROCm/FlyDSL/pull/1056) | Support vLLM paged KV cache layouts on the gfx950 attention ... | @akii96 | open | 2026-08-21 | 2026-11-06 |
| [#1045](https://github.com/ROCm/FlyDSL/pull/1045) | [Bugfix] Refuse a batch entry the buffer descriptor cannot a... | @JohnQin-llm | open | 2026-08-20 | 2026-11-06 |
| [#986](https://github.com/ROCm/FlyDSL/pull/986) | [Kernel] Fix single-accumulator RDNA3 GEMM tiles | @skyguan92 | open | 2026-08-08 | 2026-11-06 |
| [#1111](https://github.com/ROCm/FlyDSL/pull/1111) | [DO NOT MERGE] Add MegaMoE engineering skill | @GwilliamHu | draft | 2026-09-09 | 2026-11-06 |
| [#1340](https://github.com/ROCm/FlyDSL/pull/1340) | [WIP][feat] support gpu asan feature  | @jli-melchior | draft | 2026-10-28 | 2026-11-05 |
| [#1109](https://github.com/ROCm/FlyDSL/pull/1109) | [DSL] Expose F32_FP8 conversion from packed_i32 | @big-yellow-duck | open | 2026-09-09 | 2026-11-05 |
| [#1288](https://github.com/ROCm/FlyDSL/pull/1288) | [Feat] Support warp exchange with layout | @ppppqp | open | 2026-10-14 | 2026-11-05 |
| [#1295](https://github.com/ROCm/FlyDSL/pull/1295) | [Debug] Support device assert | @ppppqp | open | 2026-10-14 | 2026-11-05 |
| [#887](https://github.com/ROCm/FlyDSL/pull/887) | gemm: add fp8 per-tensor grouped GEMM forward (M-grouped/MoE... | @kyle-256 | open | 2026-07-23 | 2026-11-04 |
| [#886](https://github.com/ROCm/FlyDSL/pull/886) | Add optional forward LSE output | @AakarshAMD | open | 2026-07-23 | 2026-11-04 |
| [#875](https://github.com/ROCm/FlyDSL/pull/875) | a16w16 for gfx1250 on flydsl | @omuhamma | open | 2026-07-20 | 2026-11-04 |
| [#872](https://github.com/ROCm/FlyDSL/pull/872) | [Kernel] Add optimized 4-wave MXFP8 GEMM kernel for gfx950 | @aris134 | open | 2026-07-18 | 2026-11-04 |
| [#1222](https://github.com/ROCm/FlyDSL/pull/1222) | [Build][JIT] Support core-only ROCm SDK environments | @apinge | open | 2026-10-01 | 2026-11-02 |
| [#1272](https://github.com/ROCm/FlyDSL/pull/1272) | [Benchmark] fix rdna gemm benchmark option | @ppppqp | open | 2026-10-11 | 2026-10-28 |
| [#1277](https://github.com/ROCm/FlyDSL/pull/1277) | [Test] Cover the FlyDSL kernels vLLM depends on | @zhiding512 | open | 2026-10-12 | 2026-10-21 |
| [#1194](https://github.com/ROCm/FlyDSL/pull/1194) | [JIT] Actionable diagnostic for dynamic layout field overflo... | @mustafayildirim | open | 2026-09-25 | 2026-10-14 |
| [#1282](https://github.com/ROCm/FlyDSL/pull/1282) | [Kernel][Attention] Add SageAttention2 gfx120 dense prefill | @qiangpan2 | draft | 2026-10-13 | 2026-10-13 |
| [#1239](https://github.com/ROCm/FlyDSL/pull/1239) | [Windows] Add native ROCm JIT support | @Yasei-no-otoko | open | 2026-10-08 | 2026-10-08 |
| [#1179](https://github.com/ROCm/FlyDSL/pull/1179) | [Enh] Accept LLVM pointer types in ffi declarations | @LWenH | open | 2026-09-22 | 2026-10-10 |
| [#1191](https://github.com/ROCm/FlyDSL/pull/1191) | [Fix][Expr] Honor allocate(..., alignment=) for static share... | @xudoyuan | draft | 2026-09-24 | 2026-09-24 |
| [#1110](https://github.com/ROCm/FlyDSL/pull/1110) | [LLVM] Fix true16 lowering for packed FP8 conversions | @big-yellow-duck | open | 2026-09-09 | 2026-09-17 |
| [#1057](https://github.com/ROCm/FlyDSL/pull/1057) | [Kernel][Perf] Add gfx1151 tile selection for RDNA3 GEMM | @tangzzycc | open | 2026-08-22 | 2026-09-11 |
| [#918](https://github.com/ROCm/FlyDSL/pull/918) | [Bugfix][Dialect] Reject vector operands in atomic copy atom... | @AiyyappanMR | open | 2026-07-28 | 2026-08-28 |
| [#1012](https://github.com/ROCm/FlyDSL/pull/1012) | [MFMA] Add 16x16x16 bf16/f16 support with fly-fix-bitcast-wi... | @RichardChamberlain1 | open | 2026-08-14 | 2026-08-20 |
| [#1589](https://github.com/ROCm/FlyDSL/pull/1589) | [Dialect][Ktrace] Rename the fly_ktrace dialect to ktrace | @sjfeng1999 | merged | 2026-12-07 | 2026-12-12 |
| [#1612](https://github.com/ROCm/FlyDSL/pull/1612) | [ROCDL] Add fx.rocdl.s_setprio_inc_wg | @ruanjm | merged | 2026-12-11 | 2026-12-12 |
| [#1604](https://github.com/ROCm/FlyDSL/pull/1604) | [ROCDL] Move cvt_pk_bf16_f32 from inline_asm.py to universal... | @jhinpan | merged | 2026-12-08 | 2026-12-12 |
| [#1613](https://github.com/ROCm/FlyDSL/pull/1613) | [Doc] Add community governance, maintainers, and CODEOWNERS | @coderfeli | merged | 2026-12-11 | 2026-12-11 |
| [#1607](https://github.com/ROCm/FlyDSL/pull/1607) | [CI] Fix skill evals (amd/skillgauge) and the zizmor HIGH fi... | @coderfeli | merged | 2026-12-09 | 2026-12-10 |
| [#1573](https://github.com/ROCm/FlyDSL/pull/1573) | [Bugfix] Lower fx.rocdl.cvt_pk_bf16_f32 as a truncation so t... | @jhinpan | merged | 2026-12-04 | 2026-12-09 |
| [#1264](https://github.com/ROCm/FlyDSL/pull/1264) | [Bugfix][gfx1250] Reject FP8 and A8W4 GEMM tiles that issue ... | @jhinpan | merged | 2026-10-11 | 2026-12-08 |
| [#1192](https://github.com/ROCm/FlyDSL/pull/1192) | chore: add security scanning workflows | @haribabug | merged | 2026-09-24 | 2026-12-07 |
| [#1590](https://github.com/ROCm/FlyDSL/pull/1590) | [CI] Publish to PyPI once the wheels are built | @coderfeli | merged | 2026-12-07 | 2026-12-07 |
| [#1558](https://github.com/ROCm/FlyDSL/pull/1558) | [Fix] Use GPU subarch in the AMDGPU target triple and count ... | @jli-melchior | merged | 2026-12-02 | 2026-12-07 |
| [#1587](https://github.com/ROCm/FlyDSL/pull/1587) | [DSL] Remove the legacy SmemAllocator / SmemPtr module | @sjfeng1999 | merged | 2026-12-07 | 2026-12-07 |
| [#1571](https://github.com/ROCm/FlyDSL/pull/1571) | [Kernel][Bugfix] Bound the MXFP8 8-wave scale readers to who... | @Arist12 | merged | 2026-12-04 | 2026-12-07 |
| [#1565](https://github.com/ROCm/FlyDSL/pull/1565) | [DSL] Document the flydsl.expr API with summaries and type a... | @sjfeng1999 | merged | 2026-12-03 | 2026-12-07 |
| [#1579](https://github.com/ROCm/FlyDSL/pull/1579) | [Bugfix] Set LLVM CodeGenOptions (disable-machine-licm, ...)... | @zhiding512 | merged | 2026-12-05 | 2026-12-07 |
| [#1580](https://github.com/ROCm/FlyDSL/pull/1580) | [AOT] Use backend name instead of hardcoded HIP in load_modu... | @Peter9606 | merged | 2026-12-05 | 2026-12-07 |
| [#1582](https://github.com/ROCm/FlyDSL/pull/1582) | [Misc] Bump version to 0.6.0 | @coderfeli | merged | 2026-12-06 | 2026-12-06 |
| [#1567](https://github.com/ROCm/FlyDSL/pull/1567) | [LLVM] Backport the gfx950 v_pk_{add,mul,fma}_f32 op_sel fix | @Phil-amd | merged | 2026-12-04 | 2026-12-06 |
| [#1578](https://github.com/ROCm/FlyDSL/pull/1578) | [Kernel][Bugfix] Round bf16 P to nearest on gfx950 in the ge... | @Arist12 | merged | 2026-12-05 | 2026-12-06 |
| [#1546](https://github.com/ROCm/FlyDSL/pull/1546) | 950/mxfp8 port from aiter | @solinzby1 | merged | 2026-11-30 | 2026-12-06 |
| [#1566](https://github.com/ROCm/FlyDSL/pull/1566) | [Bugfix] Raise the errors a pass reports without failing | @sjfeng1999 | merged | 2026-12-03 | 2026-12-04 |
| [#1564](https://github.com/ROCm/FlyDSL/pull/1564) | [Doc] Say which instructions take AGPRs, and how to choose b... | @jhinpan | merged | 2026-12-03 | 2026-12-04 |
| [#1556](https://github.com/ROCm/FlyDSL/pull/1556) | [DSL] Lower s_buffer_load to ptr.s.buffer.load and accept ra... | @LuweiZhou2025 | merged | 2026-12-01 | 2026-12-03 |
| [#1539](https://github.com/ROCm/FlyDSL/pull/1539) | [Core] Add a cast leaf operation | @Phil-amd | merged | 2026-11-28 | 2026-12-03 |
| [#1552](https://github.com/ROCm/FlyDSL/pull/1552) | [CI] Run vLLM's FlyDSL unit tests against the CI wheel; one ... | @coderfeli | merged | 2026-12-01 | 2026-12-02 |
| [#1482](https://github.com/ROCm/FlyDSL/pull/1482) | CI: run ATOM and sgl-amd-mono unit tests against the PR whee... | @coderfeli | merged | 2026-11-23 | 2026-12-01 |
| [#1503](https://github.com/ROCm/FlyDSL/pull/1503) | [Bugfix] Fix the stagger K/V LDS race in flash_attn_fp8_gfx9... | @thechenli | merged | 2026-11-25 | 2026-11-30 |
| [#1547](https://github.com/ROCm/FlyDSL/pull/1547) | [Doc] Add FlyDSL logo to README | @jamestangg | merged | 2026-11-30 | 2026-11-30 |
| [#1210](https://github.com/ROCm/FlyDSL/pull/1210) | [CI] Run full cooperative matrix before PyPI releases | @coderfeli | merged | 2026-09-28 | 2026-11-30 |
| [#1492](https://github.com/ROCm/FlyDSL/pull/1492) | [Bugfix] Export custom all-reduce IPC buffers at their alloc... | @Arist12 | merged | 2026-11-23 | 2026-11-30 |
| [#1502](https://github.com/ROCm/FlyDSL/pull/1502) | [Bugfix] Fix a main-loop LDS race in the gemm_a16w16 gfx950 ... | @thechenli | merged | 2026-11-25 | 2026-11-30 |
| [#1496](https://github.com/ROCm/FlyDSL/pull/1496) | [Bugfix] Size the gemm_a16w16 gfx950 LDS swizzle to block_k | @merrittttt | merged | 2026-11-24 | 2026-11-30 |
| [#1497](https://github.com/ROCm/FlyDSL/pull/1497) | [Bugfix] Require N % 4 == 0 in the vectorAdd example | @merrittttt | merged | 2026-11-24 | 2026-11-29 |
| [#1541](https://github.com/ROCm/FlyDSL/pull/1541) | [Version] Bump version to 0.5.5 | @jli-melchior | merged | 2026-11-28 | 2026-11-28 |
| [#1538](https://github.com/ROCm/FlyDSL/pull/1538) | [Bugfix] Link MLIR's nanobind libraries when build_llvm.sh h... | @sjfeng1999 | merged | 2026-11-27 | 2026-11-28 |
| [#1533](https://github.com/ROCm/FlyDSL/pull/1533) | [ROCDL] Lower float conversions for the chip in convert-rocd... | @sjfeng1999 | merged | 2026-11-26 | 2026-11-27 |
| [#1431](https://github.com/ROCm/FlyDSL/pull/1431) | [LLVM] Bump LLVM pin to e2ce52c885 and rebase llvm-extension... | @jli-melchior | merged | 2026-11-18 | 2026-11-27 |
| [#1534](https://github.com/ROCm/FlyDSL/pull/1534) | [Bugfix] Register ArithValue casters for the FNUZ fp8 types | @sjfeng1999 | merged | 2026-11-26 | 2026-11-27 |
| [#1511](https://github.com/ROCm/FlyDSL/pull/1511) | [Bugfix] Fix the pipeline-drain LDS race in conv3d_implicit_... | @thechenli | merged | 2026-11-25 | 2026-11-26 |
| [#1494](https://github.com/ROCm/FlyDSL/pull/1494) | [Bugfix] Fix custom all-reduce outputs that differ between r... | @Arist12 | merged | 2026-11-23 | 2026-11-26 |
| [#1513](https://github.com/ROCm/FlyDSL/pull/1513) | [Bugfix] Fix the A-tile LDS race in mxfp_moe stage-1 GEMM at... | @thechenli | merged | 2026-11-25 | 2026-11-26 |
| [#1512](https://github.com/ROCm/FlyDSL/pull/1512) | [Bugfix] Fix A-tile LDS overlap in MoE stage-1 GEMM at tile_... | @thechenli | merged | 2026-11-25 | 2026-11-26 |
| [#1509](https://github.com/ROCm/FlyDSL/pull/1509) | [Bugfix] Fix the 2-stage custom all-reduce all-gather for un... | @thechenli | merged | 2026-11-25 | 2026-11-26 |
| [#1526](https://github.com/ROCm/FlyDSL/pull/1526) | [DSL][Perf] Lower signed // by a constant power of two to an... | @apakbin | merged | 2026-11-25 | 2026-11-26 |
| [#1428](https://github.com/ROCm/FlyDSL/pull/1428) | [Bugfix] Wait for b_cur1 before the FP4 4-wave prologue read... | @Arist12 | merged | 2026-11-18 | 2026-11-26 |
| [#1401](https://github.com/ROCm/FlyDSL/pull/1401) | [Feat] Introduce experimental register_allocation on ROCDL | @sjfeng1999 | merged | 2026-11-12 | 2026-11-26 |
| [#1530](https://github.com/ROCm/FlyDSL/pull/1530) | [AOT] Return the export metadata from export_to_c and name r... | @Phil-amd | merged | 2026-11-26 | 2026-11-26 |
| [#1524](https://github.com/ROCm/FlyDSL/pull/1524) | [Skills] Trim redundant content and fix stale guidance in th... | @fsx950223 | merged | 2026-11-25 | 2026-11-26 |
| [#1529](https://github.com/ROCm/FlyDSL/pull/1529) | [Tests] Give run_tests.sh a private scratch directory | @Phil-amd | merged | 2026-11-26 | 2026-11-26 |
| [#1523](https://github.com/ROCm/FlyDSL/pull/1523) | [Docs] Acknowledge MORI in the README | @coderfeli | merged | 2026-11-25 | 2026-11-25 |
| [#1501](https://github.com/ROCm/FlyDSL/pull/1501) | [Kernel][Perf] PA decode: interleave independent MFMA chains | @reble | merged | 2026-11-24 | 2026-11-25 |
| [#1521](https://github.com/ROCm/FlyDSL/pull/1521) | [Skills] Batch: capture-kernel-trace, flydsl-kernel-authorin... | @fsx950223 | merged | 2026-11-25 | 2026-11-25 |
| [#1412](https://github.com/ROCm/FlyDSL/pull/1412) | [JIT] Speed up tracing and fix exponential and/or rewriting | @coderfeli | merged | 2026-11-14 | 2026-11-25 |
| [#1488](https://github.com/ROCm/FlyDSL/pull/1488) | [Test] Bench gfx1250 FP8/FP4 GEMM per launch batch; add trig... | @aoli26 | merged | 2026-11-23 | 2026-11-24 |
| [#1483](https://github.com/ROCm/FlyDSL/pull/1483) | [Bugfix] Link external-codegen Assembly after run_external_b... | @coderfeli | merged | 2026-11-23 | 2026-11-23 |
| [#1444](https://github.com/ROCm/FlyDSL/pull/1444) | [compiler][opt] tie the same vgpr when strict pin a register... | @jli-melchior | merged | 2026-11-19 | 2026-11-23 |
| [#1456](https://github.com/ROCm/FlyDSL/pull/1456) | [Fly] Resolve register addresses by dataflow in rmem SSA pro... | @sjfeng1999 | merged | 2026-11-20 | 2026-11-23 |
| [#1455](https://github.com/ROCm/FlyDSL/pull/1455) | [ROCDL] Lower math ops that MathToLLVM gets wrong to OCML | @sjfeng1999 | merged | 2026-11-20 | 2026-11-23 |
| [#1481](https://github.com/ROCm/FlyDSL/pull/1481) | [Misc] Bump version to 0.5.3 | @coderfeli | merged | 2026-11-23 | 2026-11-23 |
| [#1480](https://github.com/ROCm/FlyDSL/pull/1480) | [Bugfix] Tag fly-emit-gpu-binary output as binary, not fatbi... | @coderfeli | merged | 2026-11-23 | 2026-11-23 |
| [#1465](https://github.com/ROCm/FlyDSL/pull/1465) | [AOT] Build the embedded AOT runtime without debug info | @coderfeli | merged | 2026-11-21 | 2026-11-23 |
| [#1477](https://github.com/ROCm/FlyDSL/pull/1477) | Revert "[compiler][kernel] strict pin agpr feature and kerne... | @coderfeli | merged | 2026-11-22 | 2026-11-22 |
| [#1474](https://github.com/ROCm/FlyDSL/pull/1474) | [Bugfix] Re-apply llvm_options for the final ISA dump | @coderfeli | merged | 2026-11-22 | 2026-11-22 |

## transformer_engine (Active Development)
Repo: `ROCm/TransformerEngine` | Last collected: 2026-12-13T23:18:26Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#829](https://github.com/ROCm/TransformerEngine/pull/829) | [TE] Mark Unfused attention BMM views for CPU offload | @AllenFarcas | open | 2026-12-07 | 2026-12-12 |
| [#834](https://github.com/ROCm/TransformerEngine/pull/834) | [FlyDSL][gfx950] Reduce gfx950 dense GEMM compile time with ... | @aris134 | open | 2026-12-09 | 2026-12-12 |
| [#547](https://github.com/ROCm/TransformerEngine/pull/547) | Enable CI lint gh action on ROCm | @VeeraRajasekhar | open | 2026-04-17 | 2026-12-11 |
| [#836](https://github.com/ROCm/TransformerEngine/pull/836) | Bump ROCm/rocm-security-gh/.github/workflows/security-baseli... | @dependabot[bot] | open | 2026-12-11 | 2026-12-11 |
| [#837](https://github.com/ROCm/TransformerEngine/pull/837) | Bump the github-actions group with 10 updates | @dependabot[bot] | open | 2026-12-11 | 2026-12-11 |
| [#835](https://github.com/ROCm/TransformerEngine/pull/835) | [FlyDSL][gfx1250] Add FP8 block-scaling GEMM to FlyDSL backe... | @aris134 | open | 2026-12-10 | 2026-12-10 |
| [#831](https://github.com/ROCm/TransformerEngine/pull/831) | [gfx1250] optimize NT hipblaslt GEMM, enable mxfp8 recipe | @matthiasdiener | draft | 2026-12-08 | 2026-12-10 |
| [#825](https://github.com/ROCm/TransformerEngine/pull/825) | [gfx1250] Score NVFP4 4over6 candidates 8 values per convers... | @matthiasdiener | open | 2026-12-04 | 2026-12-10 |
| [#833](https://github.com/ROCm/TransformerEngine/pull/833) | IFU dev 20261117 v2.22 | @wangye805 | open | 2026-12-09 | 2026-12-10 |
| [#762](https://github.com/ROCm/TransformerEngine/pull/762) | Ipanfilo/security scaning | @ipanfilo | open | 2026-10-16 | 2026-12-09 |
| [#724](https://github.com/ROCm/TransformerEngine/pull/724) | Comm overlap microbenchmarks | @matthiasdiener | draft | 2026-08-31 | 2026-12-08 |
| [#827](https://github.com/ROCm/TransformerEngine/pull/827) | [TE] Fix JAX Triton block size on wave32 GPUs | @AllenFarcas | open | 2026-12-07 | 2026-12-08 |
| [#770](https://github.com/ROCm/TransformerEngine/pull/770) | Dynamic WS sizing | @matthiasdiener | draft | 2026-10-20 | 2026-12-07 |
| [#811](https://github.com/ROCm/TransformerEngine/pull/811) | fix hipBLASLt autotuning issues | @matthiasdiener | open | 2026-11-20 | 2026-12-04 |
| [#819](https://github.com/ROCm/TransformerEngine/pull/819) | [ROCm] Pass short vectors to the bf16 MFMAs of the small-seq... | @mhalk | open | 2026-11-27 | 2026-12-04 |
| [#792](https://github.com/ROCm/TransformerEngine/pull/792) | pin Triton RMSNorm/LayerNorm launch configs instead of autot... | @matthiasdiener | open | 2026-11-02 | 2026-12-04 |
| [#814](https://github.com/ROCm/TransformerEngine/pull/814) | Install the CI test environment at runtime instead of a CI i... | @VeeraRajasekhar | open | 2026-11-23 | 2026-12-03 |
| [#817](https://github.com/ROCm/TransformerEngine/pull/817) | Integrate KOSMOS fused MoE into TE for bf16 | @wangye805 | open | 2026-11-25 | 2026-12-02 |
| [#815](https://github.com/ROCm/TransformerEngine/pull/815) | 16-bit grouped GEMMs with HK | @alextmagro | open | 2026-11-23 | 2026-12-02 |
| [#810](https://github.com/ROCm/TransformerEngine/pull/810) | [HK] Relaxes alignment requirements for gfx950 mxfp8 GEMMs | @alextmagro | open | 2026-11-19 | 2026-12-02 |
| [#820](https://github.com/ROCm/TransformerEngine/pull/820) | AITER/CK per-arch build | @ipanfilo | open | 2026-11-30 | 2026-12-01 |
| [#800](https://github.com/ROCm/TransformerEngine/pull/800) | Shrink the CI deps image from 9.8 to 5.9 GB and switch CI to... | @VeeraRajasekhar | draft | 2026-11-10 | 2026-11-23 |
| [#759](https://github.com/ROCm/TransformerEngine/pull/759) | speed up multi-stream execution | @matthiasdiener | draft | 2026-10-13 | 2026-11-19 |
| [#694](https://github.com/ROCm/TransformerEngine/pull/694) | Permute-Free Grouped GEMM for MoE (bf16, gfx950) | @sudhu2k | open | 2026-08-06 | 2026-11-19 |
| [#807](https://github.com/ROCm/TransformerEngine/pull/807) | CI: pilot DPX runner for mi35x mGPU (8-GPU) tests | @pelumi1163 | open | 2026-11-17 | 2026-11-19 |
| [#809](https://github.com/ROCm/TransformerEngine/pull/809) | [Draft][test] Solve OOM issue on new runners | @VeeraRajasekhar | draft | 2026-11-19 | 2026-11-19 |
| [#663](https://github.com/ROCm/TransformerEngine/pull/663) | Integration of AITER a4w4 GEMM | @Micky774 | open | 2026-07-07 | 2026-11-18 |
| [#796](https://github.com/ROCm/TransformerEngine/pull/796) | add warmup to hipblaslt tuning | @matthiasdiener | open | 2026-11-06 | 2026-11-16 |
| [#805](https://github.com/ROCm/TransformerEngine/pull/805) | [gfx1250] Add accumulate, alpha and bias epilogues to FlyDSL... | @aris134 | open | 2026-11-13 | 2026-11-14 |
| [#717](https://github.com/ROCm/TransformerEngine/pull/717) | Integrate Grouped Gemm v2 on ROCm | @VeeraRajasekhar | draft | 2026-08-26 | 2026-11-08 |
| [#746](https://github.com/ROCm/TransformerEngine/pull/746) | FlyDSL persistent work-stealing grouped GEMM enablement (gfx... | @aris134 | open | 2026-09-29 | 2026-10-28 |
| [#336](https://github.com/ROCm/TransformerEngine/pull/336) | Fused Cross Entropy Triton - Loss Scaling and Vanishing Grad... | @sarthak-amd | open | 2025-10-16 | 2026-10-20 |
| [#225](https://github.com/ROCm/TransformerEngine/pull/225) | heyi's layernorm optimization | @eliotwang | open | 2025-07-03 | 2026-10-20 |
| [#177](https://github.com/ROCm/TransformerEngine/pull/177) | [ROCm] support triton-based flash-attn in TE | @wangye805 | open | 2025-05-01 | 2026-10-20 |
| [#152](https://github.com/ROCm/TransformerEngine/pull/152) | Update attention example attention.ipynb | @anhminhnguyenhoang | open | 2025-03-19 | 2026-10-20 |
| [#123](https://github.com/ROCm/TransformerEngine/pull/123) | Honor the NVTE_FUSED_ATTN_<backend> in test_fused_attn.py | @wangye805 | open | 2025-02-11 | 2026-10-20 |
| [#666](https://github.com/ROCm/TransformerEngine/pull/666) | Updated CK/AITER Cmake Build | @Micky774 | open | 2026-07-09 | 2026-10-20 |
| [#659](https://github.com/ROCm/TransformerEngine/pull/659) | CI: Fix runners GPU isolation | @leo-automation | open | 2026-07-07 | 2026-10-20 |
| [#642](https://github.com/ROCm/TransformerEngine/pull/642) | Relax MXFP8 GEMM K constraint from multiple-of-128 to multip... | @JohnQin-llm | open | 2026-06-19 | 2026-10-20 |
| [#637](https://github.com/ROCm/TransformerEngine/pull/637) | Interleaved Driver Benchmarking | @Micky774 | draft | 2026-06-18 | 2026-10-20 |
| [#634](https://github.com/ROCm/TransformerEngine/pull/634) | [ROCm] Fix biased wgrad with fp32 gradient accumulation | @XinyuJiangCMU | open | 2026-06-18 | 2026-10-20 |
| [#628](https://github.com/ROCm/TransformerEngine/pull/628) | Enable MultiCastTranspose for expert weights | @sudhu2k | open | 2026-06-16 | 2026-10-20 |
| [#622](https://github.com/ROCm/TransformerEngine/pull/622) | [CI] Add resilience to artifacts fetch | @leo-automation | open | 2026-06-09 | 2026-10-20 |
| [#620](https://github.com/ROCm/TransformerEngine/pull/620) | [FEAT] Microbenchmark add visualization | @Micky774 | open | 2026-06-08 | 2026-10-20 |
| [#614](https://github.com/ROCm/TransformerEngine/pull/614) | Incorporate statistical significance testing to benchmarks | @Micky774 | open | 2026-06-08 | 2026-10-20 |
| [#606](https://github.com/ROCm/TransformerEngine/pull/606) | [FEAT] Lightning Indexer | @Micky774 | open | 2026-06-01 | 2026-10-20 |
| [#590](https://github.com/ROCm/TransformerEngine/pull/590) | add production GEMM tests | @matthiasdiener | open | 2026-05-19 | 2026-10-20 |
| [#581](https://github.com/ROCm/TransformerEngine/pull/581) | Add Tealite: pure-Python TransformerEngine for ROCm/AMD GPUs | @jayfurmanek | open | 2026-05-07 | 2026-10-20 |
| [#573](https://github.com/ROCm/TransformerEngine/pull/573) | [ROCm] Allow bf16/bf16/fp32 in nvte_multi_tensor_gemm dispat... | @lizamd | open | 2026-05-04 | 2026-10-20 |
| [#558](https://github.com/ROCm/TransformerEngine/pull/558) | [WIP] TDM porting | @wangye805 | draft | 2026-04-22 | 2026-10-20 |
| [#541](https://github.com/ROCm/TransformerEngine/pull/541) | Integrate AITER fused RoPE kernels with fallback to TE nativ... | @suachong | open | 2026-04-15 | 2026-10-20 |
| [#492](https://github.com/ROCm/TransformerEngine/pull/492) | Add fsdp2 fp8 unit tests TE 2.10 | @sudhu2k | open | 2026-03-17 | 2026-10-20 |
| [#489](https://github.com/ROCm/TransformerEngine/pull/489) | Add AITER fused RoPE dispatch to FusedRoPEFunc | @sarthak-amd | open | 2026-03-17 | 2026-10-20 |
| [#480](https://github.com/ROCm/TransformerEngine/pull/480) | Add Claude to review PRs | @wenchenvincent | open | 2026-03-13 | 2026-10-20 |
| [#400](https://github.com/ROCm/TransformerEngine/pull/400) | CI: Switch GHA pipeline to build and test wheels | @leo-automation | draft | 2025-12-09 | 2026-10-20 |
| [#377](https://github.com/ROCm/TransformerEngine/pull/377) | Layernorm forward optimization | @eliotwang | open | 2025-11-24 | 2026-10-20 |
| [#705](https://github.com/ROCm/TransformerEngine/pull/705) | [proof-of-concept] Kernel autotuning in TE | @matthiasdiener | draft | 2026-08-18 | 2026-10-20 |
| [#718](https://github.com/ROCm/TransformerEngine/pull/718) | Add gfx950 MXFP8 CK grouped GEMM | @aris134 | draft | 2026-08-26 | 2026-10-16 |
| [#712](https://github.com/ROCm/TransformerEngine/pull/712) | CI: upload Python coverage.json from pytest (non-blocking) | @jiagaoxiang | open | 2026-08-21 | 2026-10-16 |
| [#708](https://github.com/ROCm/TransformerEngine/pull/708) | [ROCm] Route dense CP softmax-LSE correction through a nativ... | @zjin-lcf | open | 2026-08-19 | 2026-10-16 |
| [#700](https://github.com/ROCm/TransformerEngine/pull/700) | [gfx1250] detect when building on gfx1250, add to build arch... | @matthiasdiener | open | 2026-08-11 | 2026-10-16 |
| [#695](https://github.com/ROCm/TransformerEngine/pull/695) | Compile CP softmax LSE corrections with dynamic shapes | @JessicaJiang-123 | open | 2026-08-06 | 2026-10-16 |
| [#823](https://github.com/ROCm/TransformerEngine/pull/823) |  [TE] gfx1250-strict: symlink the Triton GMM config to gfx12... | @AllenFarcas | merged | 2026-11-30 | 2026-12-12 |
| [#794](https://github.com/ROCm/TransformerEngine/pull/794) | [HK] [gfx1250] BF16 and MXFP8 GEMM kernels for gfx1250 and g... | @alextmagro | merged | 2026-11-06 | 2026-12-12 |
| [#755](https://github.com/ROCm/TransformerEngine/pull/755) | [TE] CK fused attention: return max_logit | @AllenFarcas | merged | 2026-10-07 | 2026-12-11 |
| [#743](https://github.com/ROCm/TransformerEngine/pull/743) | chore: add security scanning workflows | @haribabug | merged | 2026-09-24 | 2026-12-11 |
| [#789](https://github.com/ROCm/TransformerEngine/pull/789) | [gfx1250] TDM normalization/swizzle/transpose, B0 optimizati... | @matthiasdiener | merged | 2026-10-30 | 2026-12-10 |
| [#824](https://github.com/ROCm/TransformerEngine/pull/824) | Bump CK Tile for gfx1250 and gfx1250-strict support | @aris134 | merged | 2026-12-03 | 2026-12-09 |
| [#832](https://github.com/ROCm/TransformerEngine/pull/832) | [ROCm] Respect the noop flag in the two-stage amax final red... | @wangye805 | merged | 2026-12-08 | 2026-12-09 |
| [#788](https://github.com/ROCm/TransformerEngine/pull/788) | [TE][HipKittens] Require K % 128 for blockwise FP8 GEMMs | @AllenFarcas | merged | 2026-10-30 | 2026-12-09 |
| [#830](https://github.com/ROCm/TransformerEngine/pull/830) | [TE] Cherry-pick upstream #3739: None sentinels on the custo... | @AllenFarcas | merged | 2026-12-07 | 2026-12-08 |
| [#826](https://github.com/ROCm/TransformerEngine/pull/826) | [TE] Gate tests on missing backends and gfx1250 limits | @AllenFarcas | merged | 2026-12-07 | 2026-12-08 |
| [#828](https://github.com/ROCm/TransformerEngine/pull/828) | [TE] Cherry-pick upstream #3862: CUDA graph cleanup on failu... | @AllenFarcas | merged | 2026-12-07 | 2026-12-08 |
| [#816](https://github.com/ROCm/TransformerEngine/pull/816) | [ROCm] Fix JAX CI OOM flake: drain stale HIP last-error stat... | @VeeraRajasekhar | merged | 2026-11-25 | 2026-12-07 |
| [#801](https://github.com/ROCm/TransformerEngine/pull/801) | [gfx1250] MXFP8 quantize: 2D block scaling and GEMM-swizzled... | @AllenFarcas | merged | 2026-11-12 | 2026-12-07 |
| [#803](https://github.com/ROCm/TransformerEngine/pull/803) | NVFP4 UE5M3 support for gfx1250/gfx950 | @matthiasdiener | merged | 2026-11-12 | 2026-12-04 |
| [#766](https://github.com/ROCm/TransformerEngine/pull/766) | gfx1250: use hipblaslt device alpha for NVFP4 GEMM | @matthiasdiener | merged | 2026-10-16 | 2026-12-04 |
| [#812](https://github.com/ROCm/TransformerEngine/pull/812) | [gfx1250] use the padded MXFP8 scale stride in dequantize an... | @matthiasdiener | merged | 2026-11-20 | 2026-12-02 |
| [#822](https://github.com/ROCm/TransformerEngine/pull/822) | [gfx1250] Link hip::hipcub so hipCUB finds libhipcxx | @AllenFarcas | merged | 2026-11-30 | 2026-12-01 |
| [#808](https://github.com/ROCm/TransformerEngine/pull/808) | build HK gfx1250 MXFP8 GEMMs with the min-register scheduler... | @matthiasdiener | merged | 2026-11-17 | 2026-11-26 |
| [#778](https://github.com/ROCm/TransformerEngine/pull/778) | [gfx1250] TDM for MXFP8/FP8/MXFP4/NVFP4 quantization | @matthiasdiener | merged | 2026-10-22 | 2026-11-25 |
| [#813](https://github.com/ROCm/TransformerEngine/pull/813) | Zero the padding of MXFP4 scale tensors allocated in C++ | @VeeraRajasekhar | merged | 2026-11-23 | 2026-11-25 |
| [#793](https://github.com/ROCm/TransformerEngine/pull/793) | CI: speed up wheel build with ccache | @leo-automation | merged | 2026-11-05 | 2026-11-24 |
| [#804](https://github.com/ROCm/TransformerEngine/pull/804) | Persistent GEMM + RS MXFP8 Enablement | @aris134 | merged | 2026-11-13 | 2026-11-23 |
| [#726](https://github.com/ROCm/TransformerEngine/pull/726) | microbenchmarks: use pytest as execution backend | @matthiasdiener | merged | 2026-08-31 | 2026-11-20 |
| [#797](https://github.com/ROCm/TransformerEngine/pull/797) | Veergopu/release v2.21 rocm | @VeeraRajasekhar | merged | 2026-11-07 | 2026-11-18 |
| [#799](https://github.com/ROCm/TransformerEngine/pull/799) | Run gfx1250 CI tests via rocjitsu | @matthiasdiener | merged | 2026-11-09 | 2026-11-18 |
| [#806](https://github.com/ROCm/TransformerEngine/pull/806) | Fix order-dependent fp32 layout-invariance failure on gfx942 | @VeeraRajasekhar | merged | 2026-11-17 | 2026-11-18 |
| [#791](https://github.com/ROCm/TransformerEngine/pull/791) | Fix MoE permutation on gfx1250 w/ Triton 3.8, faster row_id_... | @matthiasdiener | merged | 2026-11-02 | 2026-11-16 |
| [#777](https://github.com/ROCm/TransformerEngine/pull/777) | XCD work stealing improvements for HK Grouped GEMMs | @alextmagro | merged | 2026-10-22 | 2026-11-12 |
| [#798](https://github.com/ROCm/TransformerEngine/pull/798) | [ROCm] Fix int32 overflow in the custom multi-tensor L2 norm | @Z-Y00 | merged | 2026-11-09 | 2026-11-11 |
| [#786](https://github.com/ROCm/TransformerEngine/pull/786) | [gfx1250] Add MXFP4 GEMM support to FlyDSL backend | @aris134 | merged | 2026-10-30 | 2026-11-11 |
| [#772](https://github.com/ROCm/TransformerEngine/pull/772) | split-K and LDS offset buffer for HipKittens GEMMs | @alextmagro | merged | 2026-10-20 | 2026-11-10 |
| [#795](https://github.com/ROCm/TransformerEngine/pull/795) | Backport ROCm 10.1 CI fixes | @ipanfilo | merged | 2026-11-06 | 2026-11-10 |
| [#696](https://github.com/ROCm/TransformerEngine/pull/696) | sGPU Test Scheduling: Global Work Queue | @VeeraRajasekhar | merged | 2026-08-07 | 2026-11-09 |
| [#776](https://github.com/ROCm/TransformerEngine/pull/776) | Fix examples | @matthiasdiener | merged | 2026-10-21 | 2026-11-07 |
| [#771](https://github.com/ROCm/TransformerEngine/pull/771) | Ifu dev 20261019 v2.21 | @VeeraRajasekhar | merged | 2026-10-20 | 2026-11-06 |
| [#783](https://github.com/ROCm/TransformerEngine/pull/783) | fix ck_tile/triton bf16 grouped GEMM performance | @matthiasdiener | merged | 2026-10-29 | 2026-11-05 |
| [#745](https://github.com/ROCm/TransformerEngine/pull/745) | extend MXFP4 recipe to GroupedLinear and a8w4 (Triton groupe... | @matthiasdiener | merged | 2026-09-28 | 2026-11-05 |
| [#784](https://github.com/ROCm/TransformerEngine/pull/784) | [TE] CK small-seq: fix the saved LSE layout and skip unsuppo... | @AllenFarcas | merged | 2026-10-29 | 2026-11-04 |
| [#785](https://github.com/ROCm/TransformerEngine/pull/785) | [TE] CK small-seq: fix index overflow, empty-KV sequences an... | @AllenFarcas | merged | 2026-10-30 | 2026-11-04 |
| [#760](https://github.com/ROCm/TransformerEngine/pull/760) | Release 2.20.2 | @Micky774 | merged | 2026-10-15 | 2026-11-04 |
| [#787](https://github.com/ROCm/TransformerEngine/pull/787) | [TE][CI] Use Dockerfile ROCm defaults in rocm-wheels-build | @AllenFarcas | merged | 2026-10-30 | 2026-11-02 |
| [#782](https://github.com/ROCm/TransformerEngine/pull/782) | Initial removal of AITER prebuilt mechanism | @Micky774 | merged | 2026-10-28 | 2026-11-02 |
| [#781](https://github.com/ROCm/TransformerEngine/pull/781) | Support gfx1250-strict | @ipanfilo | merged | 2026-10-27 | 2026-10-29 |
| [#741](https://github.com/ROCm/TransformerEngine/pull/741) | Enable gfx950 FP8 HD128/256 fused-attn ASM forward from aite... | @yaomingamd | merged | 2026-09-23 | 2026-10-28 |
| [#773](https://github.com/ROCm/TransformerEngine/pull/773) | Upgrade CI to TheRock ROCm 10.1 | @AllenFarcas | merged | 2026-10-21 | 2026-10-23 |
| [#774](https://github.com/ROCm/TransformerEngine/pull/774) | Update to AITER Oct 17 | @ipanfilo | merged | 2026-10-21 | 2026-10-23 |
| [#754](https://github.com/ROCm/TransformerEngine/pull/754) | fix HipKittens grouped MXFP8 GEMM under CUDA graphs and enab... | @matthiasdiener | merged | 2026-10-06 | 2026-10-22 |
| [#734](https://github.com/ROCm/TransformerEngine/pull/734) | Persistent AG + GEMM MXFP8 Enablement | @aris134 | merged | 2026-09-09 | 2026-10-21 |
| [#757](https://github.com/ROCm/TransformerEngine/pull/757) | Revert "Disable async on distributed softmax test on 8x GPU ... | @matthiasdiener | merged | 2026-10-08 | 2026-10-20 |
| [#765](https://github.com/ROCm/TransformerEngine/pull/765) | [ROCm] CK-JIT: reinstall the CK and AITER headers on every b... | @AllenFarcas | merged | 2026-10-16 | 2026-10-20 |
| [#769](https://github.com/ROCm/TransformerEngine/pull/769) | Increase gfx950/gfx1250 workspace from 64 MiB to 128 MiB | @alextmagro | merged | 2026-10-20 | 2026-10-20 |
| [#768](https://github.com/ROCm/TransformerEngine/pull/768) | Fix hard coded e4m3 x e4m3 in HK grouped GEMM | @alextmagro | merged | 2026-10-19 | 2026-10-20 |
| [#767](https://github.com/ROCm/TransformerEngine/pull/767) | Fix gfx1250 build. Enable gfx1250 build as part of CI | @ipanfilo | merged | 2026-10-17 | 2026-10-19 |
| [#761](https://github.com/ROCm/TransformerEngine/pull/761) | Fix AMD copyright headers | @AllenFarcas | merged | 2026-10-15 | 2026-10-19 |
| [#744](https://github.com/ROCm/TransformerEngine/pull/744) | Replace the gfx950 blockwise FP8 running-scale accumulator | @wangye805 | merged | 2026-09-26 | 2026-10-19 |
| [#736](https://github.com/ROCm/TransformerEngine/pull/736) | Upgrade ci to therock 10.0 | @VeeraRajasekhar | merged | 2026-09-10 | 2026-10-16 |
| [#758](https://github.com/ROCm/TransformerEngine/pull/758) | Ifu release v2.19 linear | @matthiasdiener | merged | 2026-10-09 | 2026-10-15 |
| [#756](https://github.com/ROCm/TransformerEngine/pull/756) | IFU 2.20 | @Micky774 | merged | 2026-10-07 | 2026-10-15 |
| [#747](https://github.com/ROCm/TransformerEngine/pull/747) | Fix Triton norm MXFP4 | @matthiasdiener | merged | 2026-09-30 | 2026-10-08 |
| [#742](https://github.com/ROCm/TransformerEngine/pull/742) | [JAX] grouped GEMM interface fix | @shurale-nkn | merged | 2026-09-24 | 2026-10-08 |
| [#678](https://github.com/ROCm/TransformerEngine/pull/678) | [ROCm] Jax Add softmax sink (learnable off-by-one) support f... | @shurale-nkn | merged | 2026-07-24 | 2026-10-06 |
| [#753](https://github.com/ROCm/TransformerEngine/pull/753) | Remove dead upstream FA backend code left after merging | @ipanfilo | merged | 2026-10-02 | 2026-10-06 |
| [#752](https://github.com/ROCm/TransformerEngine/pull/752) | Update CODEOWNERS | @ipanfilo | merged | 2026-10-02 | 2026-10-02 |
| [#749](https://github.com/ROCm/TransformerEngine/pull/749) | [TE] Updated hipBLASLt cache keys for strict and non-strict ... | @AllenFarcas | merged | 2026-10-01 | 2026-10-02 |
| [#748](https://github.com/ROCm/TransformerEngine/pull/748) | Backport ROCm 10.1 fixes from dev | @ipanfilo | merged | 2026-10-01 | 2026-10-02 |
| [#750](https://github.com/ROCm/TransformerEngine/pull/750) | Ifu dev 20260828 v2.19 merge | @matthiasdiener | merged | 2026-10-01 | 2026-10-02 |
| [#723](https://github.com/ROCm/TransformerEngine/pull/723) |  Triton mxfp4 (and a8w4) grouped GEMM kernel | @matthiasdiener | merged | 2026-08-31 | 2026-09-28 |
| [#722](https://github.com/ROCm/TransformerEngine/pull/722) | [TE] IFU release v2.18 | @aris134 | merged | 2026-08-31 | 2026-09-27 |
| [#737](https://github.com/ROCm/TransformerEngine/pull/737) | Fix blockwise numerical issues and add ROCm testing | @alextmagro | merged | 2026-09-18 | 2026-09-23 |
| [#710](https://github.com/ROCm/TransformerEngine/pull/710) | [TE] Added tests to CI | @AllenFarcas | merged | 2026-08-20 | 2026-09-22 |
| [#740](https://github.com/ROCm/TransformerEngine/pull/740) | relax gfx950 fp8 GEMM atol for forced-hipblaslt | @matthiasdiener | merged | 2026-09-21 | 2026-09-22 |
| [#738](https://github.com/ROCm/TransformerEngine/pull/738) | Update HipKittens Module with clang 24+ fixes | @alextmagro | merged | 2026-09-18 | 2026-09-22 |
| [#649](https://github.com/ROCm/TransformerEngine/pull/649) | [Feat] Added JAX-Triton bridge for ROCm | @AllenFarcas | merged | 2026-06-24 | 2026-09-21 |
| [#625](https://github.com/ROCm/TransformerEngine/pull/625) | Add ROCm HIP small-seq fused attention via crossattn_hip_ker... | @VeeraRajasekhar | merged | 2026-06-15 | 2026-09-17 |
| [#732](https://github.com/ROCm/TransformerEngine/pull/732) | GFX1250 changes with updated AITER | @ipanfilo | merged | 2026-09-03 | 2026-09-16 |
| [#733](https://github.com/ROCm/TransformerEngine/pull/733) | gfx1250 mxfp8: fix dequant, reference test swizzle | @matthiasdiener | merged | 2026-09-03 | 2026-09-16 |
| [#725](https://github.com/ROCm/TransformerEngine/pull/725) | RS + GEMM overlap for BF16, gfx950, w/ HipKittens + UserBuff... | @alextmagro | merged | 2026-08-31 | 2026-09-15 |
| [#676](https://github.com/ROCm/TransformerEngine/pull/676) | Experimental FlyDSL GEMM backend for TE PyTorch (BF16/FP16/F... | @aris134 | merged | 2026-07-22 | 2026-09-11 |
| [#673](https://github.com/ROCm/TransformerEngine/pull/673) | ci: bump te-rocm-wheels artifact retention 1d -> 3d | @wenchenvincent | merged | 2026-07-17 | 2026-09-11 |
| [#715](https://github.com/ROCm/TransformerEngine/pull/715) | Do not mark replicated weights as tensor-model-parallel | @wenchenvincent | merged | 2026-08-25 | 2026-09-11 |
| [#716](https://github.com/ROCm/TransformerEngine/pull/716) | Add ROCm Triton blockwise FP8 grouped GEMM | @sudhu2k | merged | 2026-08-25 | 2026-09-10 |
| [#735](https://github.com/ROCm/TransformerEngine/pull/735) | Correctness fixes to claude.md and style specifications | @alextmagro | merged | 2026-09-09 | 2026-09-10 |
| [#697](https://github.com/ROCm/TransformerEngine/pull/697) | Integrate MXFP4 hipblaslt GEMM support | @VeeraRajasekhar | merged | 2026-08-07 | 2026-09-09 |
