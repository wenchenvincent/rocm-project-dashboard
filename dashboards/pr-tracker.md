# PR Tracker

All tracked PRs across projects, grouped by project.

## pytorch (Upstream Watch)
Repo: `pytorch/pytorch` | Last collected: 2026-12-28T18:15:33Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#208404](https://github.com/pytorch/pytorch/pull/208404) | [inductor] Declare online-softmax support per backend and ma... | @will-fix-later | open | 2026-12-07 | 2026-12-28 |
| [#209833](https://github.com/pytorch/pytorch/pull/209833) | [inductor] Loop over column chunks in mix-order kernels whos... | @romanmeta | open | 2026-12-15 | 2026-12-28 |
| [#208917](https://github.com/pytorch/pytorch/pull/208917) | [inductor] batch_invariant: auto-mark user-input batch dim a... | @devanshi-code18 | open | 2026-12-09 | 2026-12-28 |
| [#198381](https://github.com/pytorch/pytorch/pull/198381) | [CUDA] Add deterministic trilinear3d backward | @shuo-ouyang | open | 2026-09-23 | 2026-12-28 |
| [#206855](https://github.com/pytorch/pytorch/pull/206855) | [Test][XPU] Enable missing core tests on XPU | @daisyden | open | 2026-11-27 | 2026-12-28 |
| [#211335](https://github.com/pytorch/pytorch/pull/211335) | [XPU][Test] Restrict failing XPU cases in test/test_nn.py wi... | @Stonepia | open | 2026-12-28 | 2026-12-28 |
| [#210792](https://github.com/pytorch/pytorch/pull/210792) | [autograd] Raise in double backward through intermediates sa... | @pedrocormann | open | 2026-12-22 | 2026-12-28 |
| [#211572](https://github.com/pytorch/pytorch/pull/211572) | [ROCm] Allocate NCCLSymmetricMemory peer tables from the set... | @pablo-garay | draft | 2026-12-28 | 2026-12-28 |
| [#203373](https://github.com/pytorch/pytorch/pull/203373) | Enable more binary ufuncs tests on XPU | @AKloniecki | open | 2026-11-04 | 2026-12-28 |
| [#201138](https://github.com/pytorch/pytorch/pull/201138) | [ROCm][CI] Remove unused amd-dpx runner-determinator experim... | @amdfaa | draft | 2026-10-16 | 2026-12-28 |
| [#211577](https://github.com/pytorch/pytorch/pull/211577) | [test_nn] Use @onlyCUDA on ROCm-only grid_sample_2d_backward... | @frangelb | open | 2026-12-28 | 2026-12-28 |
| [#210240](https://github.com/pytorch/pytorch/pull/210240) | [c10d][UCC] Fix input shape in test_reduce_scatter_base_basi... | @michael132 | open | 2026-12-18 | 2026-12-28 |
| [#211275](https://github.com/pytorch/pytorch/pull/211275) | [Inductor] Guard FlexAttention's TMA alignment checks and co... | @jananisriram | open | 2026-12-27 | 2026-12-28 |
| [#207763](https://github.com/pytorch/pytorch/pull/207763) | [CUDA graphs] Preserve original exception when capture clean... | @SynthReaper | open | 2026-12-03 | 2026-12-28 |
| [#198790](https://github.com/pytorch/pytorch/pull/198790) | [lintrunner] Add PUBLIC_API_CHECKS for scoped public API che... | @KaiOnCode | open | 2026-09-27 | 2026-12-28 |
| [#203229](https://github.com/pytorch/pytorch/pull/203229) | [CPU] Add USE_MKLDNN_ZENDNN to build oneDNN with ZenDNN | @naveenthangudu | open | 2026-11-03 | 2026-12-28 |
| [#202314](https://github.com/pytorch/pytorch/pull/202314) | [PyTorch][ROCm] Remove unreachable breaks after cuSPARSELt d... | @SeaTuKeMa | open | 2026-10-27 | 2026-12-28 |
| [#193636](https://github.com/pytorch/pytorch/pull/193636) | Migrate the CUDA 13 py3.10 CI image to gcc13 | @tinglvv | open | 2026-08-14 | 2026-12-28 |
| [#202321](https://github.com/pytorch/pytorch/pull/202321) | [optim] Capture foreach Adam with device Tensor betas | @Lev7us | open | 2026-10-28 | 2026-12-28 |
| [#189247](https://github.com/pytorch/pytorch/pull/189247) | Register _foreach_clone XPU dispatch | @msnliu | open | 2026-07-08 | 2026-12-28 |
| [#208192](https://github.com/pytorch/pytorch/pull/208192) | [ROCm] Speed up cumsum/cumprod/logcumsumexp on a few long ro... | @anatoliylitv | open | 2026-12-04 | 2026-12-28 |
| [#198188](https://github.com/pytorch/pytorch/pull/198188) | [scaled_mm] Report the TN-only block-scaled layout restricti... | @krllx | open | 2026-09-22 | 2026-12-28 |
| [#187778](https://github.com/pytorch/pytorch/pull/187778) | Flatten all_to_all_nd copy to fix narrow-row throughput | @kwen2501 | open | 2026-06-20 | 2026-12-28 |
| [#203455](https://github.com/pytorch/pytorch/pull/203455) | [Inductor] Lower segment_reduce forward to a jagged reductio... | @nullplay | open | 2026-11-04 | 2026-12-28 |
| [#205732](https://github.com/pytorch/pytorch/pull/205732) | Introduce stateless shard-invariant init kernels | @jbschlosser | open | 2026-11-19 | 2026-12-28 |
| [#204647](https://github.com/pytorch/pytorch/pull/204647) | [ROCm] Fall back to rocBLAS for _int_mm on archs without hip... | @anaathan | open | 2026-11-12 | 2026-12-28 |
| [#209355](https://github.com/pytorch/pytorch/pull/209355) | Use warp-shuffle scan in CUDA cummax/cummin innermost-dim ke... | @djsaunde | open | 2026-12-12 | 2026-12-28 |
| [#211222](https://github.com/pytorch/pytorch/pull/211222) | [CPU] Add AVX-512 NVFP4 support to scaled_mm and _scaled_mm | @dimitri91209 | open | 2026-12-26 | 2026-12-28 |
| [#209932](https://github.com/pytorch/pytorch/pull/209932) | [Profiler][XPU] Link XPU kernels to CPU ops in on-demand tra... | @pponikox | open | 2026-12-16 | 2026-12-28 |
| [#207809](https://github.com/pytorch/pytorch/pull/207809) | [CUDA] Build MSLK kernels with PyTorch's CUTLASS so they wor... | @cjolivier01 | open | 2026-12-03 | 2026-12-28 |
| [#208613](https://github.com/pytorch/pytorch/pull/208613) | [ROCm][CI] Run the ROCm manywheel test in the public builder... | @amdfaa | open | 2026-12-08 | 2026-12-28 |
| [#208612](https://github.com/pytorch/pytorch/pull/208612) | [ROCm][CI] Remove DIND from the MI350 1-GPU benchmark and pe... | @amdfaa | draft | 2026-12-08 | 2026-12-28 |
| [#199916](https://github.com/pytorch/pytorch/pull/199916) | [ROCm] Rerun known-failure code skips in disabled-test mode | @amdfaa | draft | 2026-10-06 | 2026-12-28 |
| [#203782](https://github.com/pytorch/pytorch/pull/203782) | [inductor] Add Turin runner labels for nightly and periodic ... | @charan-ponnada | open | 2026-11-06 | 2026-12-28 |
| [#207110](https://github.com/pytorch/pytorch/pull/207110) | [CPU] Add torch.backends.mkldnn.matmul.allow_fp16_accumulati... | @mriganks-amd | open | 2026-11-30 | 2026-12-28 |
| [#210851](https://github.com/pytorch/pytorch/pull/210851) | [ROCm] Generate Ninja depfiles for HIP extensions | @CJstate | open | 2026-12-23 | 2026-12-28 |
| [#209080](https://github.com/pytorch/pytorch/pull/209080) | [ROCm] Fix float64 softmax precision for long last dimension... | @LiRunGuo | open | 2026-12-10 | 2026-12-28 |
| [#209302](https://github.com/pytorch/pytorch/pull/209302) | [ROCm] Raise the single-precision SVD recompute threshold | @demandal25 | open | 2026-12-12 | 2026-12-28 |
| [#210821](https://github.com/pytorch/pytorch/pull/210821) | [ROCm][TunableOp] Dispatch ScaledGemmTunableOp on params.a_d... | @Krilliac | open | 2026-12-22 | 2026-12-28 |
| [#211317](https://github.com/pytorch/pytorch/pull/211317) | [ROCm] Fall back to the default grouped GEMM when legacy CK ... | @jaewonchoiphd | draft | 2026-12-28 | 2026-12-28 |
| [#211286](https://github.com/pytorch/pytorch/pull/211286) | [cuda] Re-search the allocator pool after release_cached_blo... | @jaewonchoiphd | draft | 2026-12-27 | 2026-12-27 |
| [#200774](https://github.com/pytorch/pytorch/pull/200774) | [ROCm] Make expandable segment mapping failures retryable | @zihaomu | open | 2026-10-13 | 2026-12-27 |
| [#210673](https://github.com/pytorch/pytorch/pull/210673) | [ROCM] Digamma speed up by using working type for negative-i... | @anatoliylitv | open | 2026-12-22 | 2026-12-27 |
| [#206880](https://github.com/pytorch/pytorch/pull/206880) | Keep the DataLoader pin-memory thread's thread count local t... | @eilamc14 | open | 2026-11-27 | 2026-12-27 |
| [#202304](https://github.com/pytorch/pytorch/pull/202304) | [prototype] torch.library.register_aot_impl: compile DSL ker... | @drisspg | draft | 2026-10-27 | 2026-12-27 |
| [#211094](https://github.com/pytorch/pytorch/pull/211094) | [ROCm] Use rocBLAS for fp32 GEMM on gfx1100 when hipBLASLt i... | @sbmthakur | open | 2026-12-25 | 2026-12-26 |
| [#195511](https://github.com/pytorch/pytorch/pull/195511) | [CUDA] Extract capture DAG reachability from caching allocat... | @eee4017 | draft | 2026-08-31 | 2026-12-26 |
| [#209774](https://github.com/pytorch/pytorch/pull/209774) | [quantization] Match kernel rounding in fused observer fake-... | @fjankovi | open | 2026-12-15 | 2026-12-25 |
| [#201197](https://github.com/pytorch/pytorch/pull/201197) | [Pipeline] Use microbatched reference in test_schedule_relea... | @pytorchbot | merged | 2026-10-16 | 2026-12-17 |
| [#200896](https://github.com/pytorch/pytorch/pull/200896) | [c10d][nccl2] Fix nccl symmetric mempool registration for nc... | @pytorchbot | merged | 2026-10-14 | 2026-12-15 |
| [#208483](https://github.com/pytorch/pytorch/pull/208483) | [ROCm] Loosen bf16 tolerance in CK SDPA head-dim gradient te... | @pytorchbot | merged | 2026-12-07 | 2026-12-14 |
| [#200777](https://github.com/pytorch/pytorch/pull/200777) | [pytorch][aten] isfinite: stop reporting NaN as finite for F... | @pytorchbot | merged | 2026-10-13 | 2026-12-14 |
| [#200681](https://github.com/pytorch/pytorch/pull/200681) | [CD] Remove redundant CPython 3.15 builds from all affected ... | @pytorchbot | merged | 2026-10-12 | 2026-12-14 |
| [#200320](https://github.com/pytorch/pytorch/pull/200320) | [CD] Depend on triton for Python 3.15 wheels and smoke-test ... | @pytorchbot | merged | 2026-10-08 | 2026-12-10 |
| [#200157](https://github.com/pytorch/pytorch/pull/200157) | [ROCm] Remove stale exp/silu inductor_default xfails after T... | @pytorchbot | merged | 2026-10-07 | 2026-12-09 |
| [#208522](https://github.com/pytorch/pytorch/pull/208522) | [CachingHostAllocator] Register thread route cleanup with a ... | @pytorchbot | merged | 2026-12-08 | 2026-12-08 |
| [#208484](https://github.com/pytorch/pytorch/pull/208484) | [ROCm] Use the MI200 fp16 grad tolerance in test_sdpa_rewrit... | @pytorchbot | merged | 2026-12-07 | 2026-12-07 |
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
| [#201037](https://github.com/pytorch/pytorch/pull/201037) | [MPS] Prescale Jacobi SVD by the largest entry (#200776) | @Isalia20 | merged | 2026-10-15 | 2026-10-19 |
| [#198666](https://github.com/pytorch/pytorch/pull/198666) | [release/2.14] Run the release runner-group reconcile in pyt... | @atalman | merged | 2026-09-25 | 2026-09-29 |
| [#198644](https://github.com/pytorch/pytorch/pull/198644) | [release/2.14] [CD] Update to CUDA 13.2.2 for Linux binaries | @atalman | merged | 2026-09-25 | 2026-09-25 |
| [#194235](https://github.com/pytorch/pytorch/pull/194235) | [release/2.14] Update torch-xpu-ops commit pin | @chuanqi129 | merged | 2026-08-20 | 2026-08-24 |
| [#194374](https://github.com/pytorch/pytorch/pull/194374) | [release/2.14] Remove CUDA 13.4 from the binary build matrix | @atalman | merged | 2026-08-21 | 2026-08-21 |
| [#192019](https://github.com/pytorch/pytorch/pull/192019) | Bump aiohttp from 3.14.1 to 3.14.3 in /.ci/docker | @dependabot[bot] | merged | 2026-08-04 | 2026-08-14 |
| [#193148](https://github.com/pytorch/pytorch/pull/193148) | [release/2.14] Revert "Migrate fastAtomicAdd to headeronly (... | @atalman | merged | 2026-08-12 | 2026-08-12 |
| [#189318](https://github.com/pytorch/pytorch/pull/189318) | Bump pip from 26.0.1 to 26.1.2 in /.ci/docker | @dependabot[bot] | merged | 2026-07-08 | 2026-07-29 |
| [#188160](https://github.com/pytorch/pytorch/pull/188160) | [MPS] Migrate argmin/argmax from MPSGraph to Metal | @malfet | merged | 2026-06-25 | 2026-07-26 |
| [#187983](https://github.com/pytorch/pytorch/pull/187983) | Fix bmm outer product Triton launch on non-current CUDA devi... | @pytorchbot | merged | 2026-06-23 | 2026-07-24 |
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
Repo: `jax-ml/jax` | Last collected: 2026-12-28T18:15:41Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#43781](https://github.com/jax-ml/jax/pull/43781) | [ROCm] Use non hermetic llvm from rules_ml_toolchain for roc... | @alekstheod | open | 2026-12-28 | 2026-12-28 |
| [#43159](https://github.com/jax-ml/jax/pull/43159) | [ROCm] Add amd internal rbe config that can be used within a... | @alekstheod | open | 2026-12-03 | 2026-12-28 |
| [#43719](https://github.com/jax-ml/jax/pull/43719) | [ROCm] Use rocm distro downloader from within rules_ml_toolc... | @alekstheod | open | 2026-12-22 | 2026-12-22 |
| [#42612](https://github.com/jax-ml/jax/pull/42612) | [ROCm] Build debug-symbol and ASAN ROCm wheels in nightly an... | @gulsumgudukbay | open | 2026-11-14 | 2026-12-22 |
| [#43161](https://github.com/jax-ml/jax/pull/43161) | [ROCm] Cap pytest workers by host memory | @mminutoli | merged | 2026-12-03 | 2026-12-15 |
| [#42746](https://github.com/jax-ml/jax/pull/42746) | [ROCm] Edit testScaledMatmul against an fp32 accumulation bo... | @shurale-nkn | open | 2026-11-18 | 2026-12-15 |
| [#43453](https://github.com/jax-ml/jax/pull/43453) | [jax-buildcop] Raise XLA GPU rendezvous timeout in ROCm pyte... | @copybara-service[bot] | merged | 2026-12-14 | 2026-12-14 |
| [#43305](https://github.com/jax-ml/jax/pull/43305) | [jax-buildcop] Accept OCI manifests and retry GHCR lookup in... | @copybara-service[bot] | merged | 2026-12-08 | 2026-12-08 |
| [#43252](https://github.com/jax-ml/jax/pull/43252) | [ROCm] Accept OCI manifests when resolving the RBE image dig... | @AratiGanesh | open | 2026-12-07 | 2026-12-08 |
| [#41702](https://github.com/jax-ml/jax/pull/41702) | [ROCm] Trim wheel RUNPATH: drop per-family, tarball, cross-P... | @gulsumgudukbay | merged | 2026-10-16 | 2026-12-07 |
| [#43247](https://github.com/jax-ml/jax/pull/43247) | [jax-buildcop] Retry Bazelisk download in `build_rocm_artifa... | @copybara-service[bot] | merged | 2026-12-07 | 2026-12-07 |
| [#43164](https://github.com/jax-ml/jax/pull/43164) | [ROCm] Compare testPoly's eigenvalue case relative to the la... | @AratiGanesh | open | 2026-12-03 | 2026-12-03 |
| [#42753](https://github.com/jax-ml/jax/pull/42753) |  ROCm-from-pip install in the top-level install docs | @AratiGanesh | merged | 2026-11-19 | 2026-12-03 |
| [#43007](https://github.com/jax-ml/jax/pull/43007) | [ROCm] Skip the GPU topology fingerprint check in ROCm CI te... | @AratiGanesh | merged | 2026-11-30 | 2026-11-30 |
| [#42992](https://github.com/jax-ml/jax/pull/42992) | Don't hard-code Ubuntu's clang in rocm_clang_local | @haampie | draft | 2026-11-30 | 2026-11-30 |
| [#42843](https://github.com/jax-ml/jax/pull/42843) | [ROCm] Allow post-release versions in the JAX version test r... | @zahiqbal | merged | 2026-11-23 | 2026-11-25 |
| [#42735](https://github.com/jax-ml/jax/pull/42735) | [ROCm] Switch the pinned ROCm CI legs from 10.1 to 10.2 | @magaonka-amd | merged | 2026-11-18 | 2026-11-23 |
| [#42709](https://github.com/jax-ml/jax/pull/42709) | [ROCm] Move remaining Bazel ROCm test jobs to the dedicated ... | @psanal35 | merged | 2026-11-17 | 2026-11-17 |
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
| [#41231](https://github.com/jax-ml/jax/pull/41231) | [ROCm] Fix copy file build to fix rbe build failures with no... | @alekstheod | open | 2026-10-02 | 2026-10-06 |
| [#40972](https://github.com/jax-ml/jax/pull/40972) | [ROCm] Enable build on rocm rbe and switch to dpx runners | @alekstheod | draft | 2026-09-25 | 2026-09-25 |
| [#36572](https://github.com/jax-ml/jax/pull/36572) | [ROCm] LSTM fix MIOpen wights layout | @shurale-nkn | open | 2026-04-07 | 2026-09-18 |
| [#40706](https://github.com/jax-ml/jax/pull/40706) | [ROCm] Skip torch dependency for Python 3.15 until wheels ar... | @pelumi1163 | open | 2026-09-15 | 2026-09-17 |
| [#38296](https://github.com/jax-ml/jax/pull/38296) | [ROCm] Bypass hipSOLVER for Cholesky: route `jnp.linalg.chol... | @cj401-amd | open | 2026-06-09 | 2026-06-15 |
| [#37186](https://github.com/jax-ml/jax/pull/37186) | [ROCm] aiter mha kernels (ASM+CK) integration (#747) | @zahiqbal | open | 2026-04-27 | 2026-04-30 |
| [#37085](https://github.com/jax-ml/jax/pull/37085) | Upgrade upstream ROCm CI from 7.2.0 to 7.2.2 | @Ruturaj4 | draft | 2026-04-22 | 2026-04-29 |

## vllm (Upstream Watch)
Repo: `vllm-project/vllm` | Last collected: 2026-12-28T18:15:54Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#70739](https://github.com/vllm-project/vllm/pull/70739) | [Bugfix][Benchmark] Count generated tokens in Hugging Face t... | @anuj0206 | open | 2026-11-30 | 2026-12-28 |
| [#73887](https://github.com/vllm-project/vllm/pull/73887) | [Kernel][Perf] Avoid per-tile FP32 conversion and fold per-t... | @12243906 | open | 2026-12-12 | 2026-12-28 |
| [#78319](https://github.com/vllm-project/vllm/pull/78319) | [V1][Sampler] Add DRY sampling as a built-in MRV2 logits pro... | @Ajay702 | open | 2026-12-27 | 2026-12-28 |
| [#59102](https://github.com/vllm-project/vllm/pull/59102) | [Bugfix][NIXL] Re-save the block that straddles a chunked-pr... | @sohom-cs | open | 2026-09-28 | 2026-12-28 |
| [#78165](https://github.com/vllm-project/vllm/pull/78165) | [Bugfix][Build] Honor explicit non-ROCm wheel variants on RO... | @conboy | open | 2026-12-27 | 2026-12-28 |
| [#77934](https://github.com/vllm-project/vllm/pull/77934) | [Bugfix][DSv4.1] Read mHC mixes after griddepcontrol.wait in... | @ShiboXing | open | 2026-12-25 | 2026-12-28 |
| [#62418](https://github.com/vllm-project/vllm/pull/62418) | [Bugfix][Multimodal] Match mistral_common's EXIF handling fo... | @reda-maizate | open | 2026-10-19 | 2026-12-28 |
| [#77456](https://github.com/vllm-project/vllm/pull/77456) | [KV Connector] Support range loads in the native CPU Offload... | @AmitEtelis | open | 2026-12-24 | 2026-12-28 |
| [#61760](https://github.com/vllm-project/vllm/pull/61760) | [Kernel][Attention] Split-K for non-causal speculative rows;... | @zhentaocc | open | 2026-10-15 | 2026-12-28 |
| [#78331](https://github.com/vllm-project/vllm/pull/78331) | [Spec Decode] Add calibrated DFlash-2 Tree-16 speculation wi... | @stuchapin909 | open | 2026-12-27 | 2026-12-28 |
| [#69959](https://github.com/vllm-project/vllm/pull/69959) | [Core] kv-cache-host-pinned: allow bidirectional KV transfer... | @aijanai | open | 2026-11-25 | 2026-12-28 |
| [#73874](https://github.com/vllm-project/vllm/pull/73874) | [Bugfix][Attention] Cast max_query_len to Python int and win... | @Banana889 | merged | 2026-12-12 | 2026-12-28 |
| [#77211](https://github.com/vllm-project/vllm/pull/77211) | [Bugfix][KV Offload] Populate extra_keys on self-describing ... | @MRX1Asuka | open | 2026-12-23 | 2026-12-28 |
| [#77709](https://github.com/vllm-project/vllm/pull/77709) | [Bugfix][ROCm] Count the DSA MoE output once under TP with D... | @chao-xu-spec | open | 2026-12-25 | 2026-12-28 |
| [#68491](https://github.com/vllm-project/vllm/pull/68491) | [Model Loader] Enable the EP weight filter by default and sk... | @anish-shanbhag | open | 2026-11-18 | 2026-12-28 |
| [#75789](https://github.com/vllm-project/vllm/pull/75789) | [Bugfix][KV Offload] Keep shared submitted promotions when a... | @yigitkucuk | open | 2026-12-19 | 2026-12-28 |
| [#75980](https://github.com/vllm-project/vllm/pull/75980) | [ROCm][Perf][DSv4.1] Mono: faster decode steps of one to thr... | @amd-Wang-TianLe | open | 2026-12-20 | 2026-12-28 |
| [#71834](https://github.com/vllm-project/vllm/pull/71834) | [ROCm][RDNA] Decide TRITON_ATTN split-KV decode in the metad... | @nemanjaudovic | draft | 2026-12-04 | 2026-12-28 |
| [#74649](https://github.com/vllm-project/vllm/pull/74649) | [KV Connector] Declare per-layer KV hook use; refuse hook-de... | @mpashkovskii | open | 2026-12-15 | 2026-12-28 |
| [#70612](https://github.com/vllm-project/vllm/pull/70612) | [CPU] Support custom logits processors in the non-Triton CPU... | @BachNg311 | open | 2026-11-29 | 2026-12-28 |
| [#73228](https://github.com/vllm-project/vllm/pull/73228) | [CPU][Perf] Optimize AVX-512 fast_exp/softmax and fuse AMX/A... | @tianmu-li | open | 2026-12-10 | 2026-12-28 |
| [#76800](https://github.com/vllm-project/vllm/pull/76800) | [ROCm][Perf][MiniMax-M3] --monokernel: FFN launch on MI300X ... | @Puyuan-Yang | open | 2026-12-22 | 2026-12-28 |
| [#78537](https://github.com/vllm-project/vllm/pull/78537) | [Bugfix][Model] Lazily import vllm.platforms.rocm in Kimi-K3... | @its-amann | open | 2026-12-28 | 2026-12-28 |
| [#73557](https://github.com/vllm-project/vllm/pull/73557) | [Compile] Allow @support_torch_compile to opt into per-insta... | @CarrotSwordsman | open | 2026-12-11 | 2026-12-28 |
| [#77847](https://github.com/vllm-project/vllm/pull/77847) | [Bugfix][Tool Parser] ernie45: keep streaming tool calls who... | @njh1205 | draft | 2026-12-25 | 2026-12-28 |
| [#74855](https://github.com/vllm-project/vllm/pull/74855) | [Bugfix][Parser] Flush deferred post-tool content in _single... | @njh1205 | open | 2026-12-16 | 2026-12-28 |
| [#73301](https://github.com/vllm-project/vllm/pull/73301) | [MM] Support device-side image normalization for Kimi-VL | @MilkFeng | open | 2026-12-10 | 2026-12-28 |
| [#75396](https://github.com/vllm-project/vllm/pull/75396) | [Bugfix][Core] Emit BlockRemoved only when a cache hash is f... | @Sifr-Dev | open | 2026-12-18 | 2026-12-28 |
| [#76529](https://github.com/vllm-project/vllm/pull/76529) | [T2][DSv4.1] A `DecodeNumerics` adapter for the AMD mono FFN | @divakar-amd | open | 2026-12-21 | 2026-12-28 |
| [#69957](https://github.com/vllm-project/vllm/pull/69957) | [Bugfix] Replace a FlashInfer autotune file saved under othe... | @dinhxuanvu | open | 2026-11-25 | 2026-12-28 |
| [#77388](https://github.com/vllm-project/vllm/pull/77388) | [Perf][Warmup] Shard legacy FlashInfer autotune buckets acro... | @DillonnCN | open | 2026-12-24 | 2026-12-28 |
| [#63083](https://github.com/vllm-project/vllm/pull/63083) | [Bugfix][Core] Set TRITON_CACHE_DIR at worker startup to sto... | @menglcai-amd | open | 2026-10-22 | 2026-12-28 |
| [#76085](https://github.com/vllm-project/vllm/pull/76085) | [ROCm][Perf][Qwen4Exp] --monokernel: serve the split plan on... | @Puyuan-Yang | open | 2026-12-21 | 2026-12-28 |
| [#72590](https://github.com/vllm-project/vllm/pull/72590) | [Metrics][SimpleCPU] Add warm occupancy and block lifetime m... | @esong-do | open | 2026-12-08 | 2026-12-28 |
| [#77695](https://github.com/vllm-project/vllm/pull/77695) | [ROCm][Perf] HY4.1 Flash: run the IndexPool pool and query k... | @ZhengGong-amd | open | 2026-12-25 | 2026-12-28 |
| [#76624](https://github.com/vllm-project/vllm/pull/76624) | [RL][MoE] Select a MoE backend that `sparse_nccl` can update... | @TDHSC | open | 2026-12-22 | 2026-12-28 |
| [#75559](https://github.com/vllm-project/vllm/pull/75559) | [Bugfix][Benchmark] Fix padding for mixed-length Hugging Fac... | @bysdyc | merged | 2026-12-18 | 2026-12-28 |
| [#70255](https://github.com/vllm-project/vllm/pull/70255) | [Spec Decode] Tensor parallelism for the context-aware spars... | @tanish-malekar | open | 2026-11-27 | 2026-12-28 |
| [#70254](https://github.com/vllm-project/vllm/pull/70254) | [Core] Reject prefix match units off the Mamba checkpoint al... | @tanish-malekar | open | 2026-11-27 | 2026-12-28 |
| [#78096](https://github.com/vllm-project/vllm/pull/78096) | [CI] Warn when an AMD specialized decode has no numerics tes... | @divakar-amd | draft | 2026-12-26 | 2026-12-28 |
| [#76946](https://github.com/vllm-project/vllm/pull/76946) | [Kernel] Add LinearKernelOracle and init_linear_kernel for t... | @mgoin | open | 2026-12-22 | 2026-12-28 |
| [#78359](https://github.com/vllm-project/vllm/pull/78359) | [Perf][Kernel] Adaptive M-bucket dispatch for SM120 CUTLASS ... | @Thedaiyyds | open | 2026-12-28 | 2026-12-28 |
| [#78318](https://github.com/vllm-project/vllm/pull/78318) | [Perf][Mistral5] Reduce FP8 indexer padding for long prefill... | @alexbi29 | open | 2026-12-27 | 2026-12-28 |
| [#75029](https://github.com/vllm-project/vllm/pull/75029) | [ROCm] Enable AITER packed FP8 sparse MLA on gfx1250-strict | @jamesETsmith | open | 2026-12-16 | 2026-12-28 |
| [#73632](https://github.com/vllm-project/vllm/pull/73632) | [Kernel][Batch Invariance] Add FlashInfer batch-invariant bf... | @feih-nv | open | 2026-12-11 | 2026-12-28 |
| [#78135](https://github.com/vllm-project/vllm/pull/78135) | [Mamba][ReplaySSM] Persistent grid for prefix materializatio... | @arpera | open | 2026-12-26 | 2026-12-28 |
| [#70447](https://github.com/vllm-project/vllm/pull/70447) | [Bugfix][ROCm][DSv4.1] Guard AMD decoder replay on swa_cache... | @charlie12345 | open | 2026-11-27 | 2026-12-28 |
| [#75400](https://github.com/vllm-project/vllm/pull/75400) | [Model][ROCm] Mistral5 nemochonk gfx950 | @jamesETsmith | open | 2026-12-18 | 2026-12-28 |
| [#69962](https://github.com/vllm-project/vllm/pull/69962) | [ROCm][Perf][MLA] AITER Gluon MLA decode: split rebalance an... | @lucas-santos-amd | draft | 2026-11-25 | 2026-12-28 |
| [#78197](https://github.com/vllm-project/vllm/pull/78197) | [DSv4.1][Spec Decode] Skip the SWA-replay-trimmed rows in th... | @whx-sjtu | open | 2026-12-27 | 2026-12-28 |
| [#64520](https://github.com/vllm-project/vllm/pull/64520) | [Bugfix] Fix MLA accuracy drop under DCP with RoPE + KV-cach... | @samuelkim7 | merged | 2026-10-29 | 2026-12-28 |
| [#77792](https://github.com/vllm-project/vllm/pull/77792) | [KV Offload] Share direct-FS files with the FS tier for seve... | @lucamotz | draft | 2026-12-25 | 2026-12-28 |
| [#74123](https://github.com/vllm-project/vllm/pull/74123) | [ROCm][DSv4.1] Run the gfx942 decode top-512 and indexer hoo... | @LiuYinfeng01 | open | 2026-12-14 | 2026-12-28 |
| [#75800](https://github.com/vllm-project/vllm/pull/75800) | [ROCm][Perf][DSv4.1] Mono: faster first token on gfx942 (MI3... | @amd-Wang-TianLe | merged | 2026-12-19 | 2026-12-28 |
| [#77921](https://github.com/vllm-project/vllm/pull/77921) | [ROCm][Perf][Qwen4Exp] Specialized decode (--monokernel) for... | @ndegirme | open | 2026-12-25 | 2026-12-28 |
| [#73006](https://github.com/vllm-project/vllm/pull/73006) | [Kernel][ROCm] MXFP6 W6A16 linear kernel for gfx950 | @Koyingtw | merged | 2026-12-09 | 2026-12-28 |
| [#78477](https://github.com/vllm-project/vllm/pull/78477) | [Docs][Agents] Prefer Platform capability hooks over hardcod... | @freyfwt | merged | 2026-12-28 | 2026-12-28 |
| [#77286](https://github.com/vllm-project/vllm/pull/77286) | [Refactor][Multimodal] Reuse the renderer's multi-modal proc... | @Godmook | merged | 2026-12-23 | 2026-12-28 |
| [#75470](https://github.com/vllm-project/vllm/pull/75470) | [Bugfix][Multimodal] Match `--allowed-media-domains` case-in... | @Anurag-5ingh | merged | 2026-12-18 | 2026-12-28 |
| [#77280](https://github.com/vllm-project/vllm/pull/77280) | [Bugfix][Model] Build Gemma 4 and EmbeddingGemma 2 audio tow... | @ys-wu | merged | 2026-12-23 | 2026-12-28 |
| [#77886](https://github.com/vllm-project/vllm/pull/77886) | [Bugfix][EC] Apply back-pressure when filesystem stores keep... | @yctimlin | merged | 2026-12-25 | 2026-12-28 |
| [#46676](https://github.com/vllm-project/vllm/pull/46676) | [KERNEL][ROCm]Native HIP MXFP4(Compressed+Quark) (dense + Mo... | @JartX | open | 2026-06-25 | 2026-12-28 |
| [#77178](https://github.com/vllm-project/vllm/pull/77178) | [Recipe] Mark Rust frontend unsupported for Mistral 5 Flash | @Davide95 | merged | 2026-12-23 | 2026-12-28 |
| [#75429](https://github.com/vllm-project/vllm/pull/75429) | [ROCm][Structured Output][BugFix] ROCm 10.2: fix the MI355 D... | @rasmith | open | 2026-12-18 | 2026-12-28 |
| [#78475](https://github.com/vllm-project/vllm/pull/78475) | [Bugfix][Model] Keep newlines inside the MiniCPM-V 4.7 canva... | @stefankoncarevic | merged | 2026-12-28 | 2026-12-28 |
| [#77134](https://github.com/vllm-project/vllm/pull/77134) | [ROCm][Perf][Qwen4-35B-A3B] Capture prefill HIP graphs up to... | @jin-amd | open | 2026-12-23 | 2026-12-28 |
| [#77712](https://github.com/vllm-project/vllm/pull/77712) | [Perf][KV Offload] Batch independent CPU store submissions | @kurunomochi | draft | 2026-12-25 | 2026-12-28 |
| [#74688](https://github.com/vllm-project/vllm/pull/74688) | [Spec Decode] Rejection sampler: draw from p when the residu... | @mawong-amd | merged | 2026-12-15 | 2026-12-28 |
| [#77515](https://github.com/vllm-project/vllm/pull/77515) | [ROCm] Bump AITER to v0.1.33, installed from AMD's release w... | @bogdan-petkovic | open | 2026-12-24 | 2026-12-28 |
| [#78458](https://github.com/vllm-project/vllm/pull/78458) | [ROCm] Lower the extensible KV cache margin floor to 1 GiB r... | @bogdan-petkovic | merged | 2026-12-28 | 2026-12-28 |
| [#78443](https://github.com/vllm-project/vllm/pull/78443) | [CI][ROCm] Skip test_unused_parallel_group_fails on ROCm, no... | @stefankoncarevic | merged | 2026-12-28 | 2026-12-28 |
| [#68903](https://github.com/vllm-project/vllm/pull/68903) | [Feature][EC] Support Mooncake Store SSD offloading | @Akine-Ko | merged | 2026-11-20 | 2026-12-28 |
| [#78201](https://github.com/vllm-project/vllm/pull/78201) | [ROCm][DSv4.1] Engram HIP VMM host table: find the GPU's NUM... | @whx-sjtu | open | 2026-12-27 | 2026-12-28 |
| [#78397](https://github.com/vllm-project/vllm/pull/78397) | [Bugfix][XPU] Update DeepSeek-V4 SP ShardQ for ShardQMetadat... | @xinyu-intel | merged | 2026-12-28 | 2026-12-28 |
| [#63568](https://github.com/vllm-project/vllm/pull/63568) | [ROCm][Perf] Add AITER FlashKDA prefill backend for GLM KDA | @eppaneamd | open | 2026-10-25 | 2026-12-28 |
| [#77939](https://github.com/vllm-project/vllm/pull/77939) | [ROCm][Bugfix][Kernel] Saturate FP8 KV cache writes instead ... | @mawong-amd | open | 2026-12-25 | 2026-12-28 |
| [#78353](https://github.com/vllm-project/vllm/pull/78353) | [Bugfix][Core] Restore termination stack dumps when watchdog... | @fingermelody | merged | 2026-12-28 | 2026-12-28 |
| [#73905](https://github.com/vllm-project/vllm/pull/73905) | [Bugfix][Model] Guard head and return IntermediateTensors on... | @Banana889 | merged | 2026-12-12 | 2026-12-28 |
| [#78203](https://github.com/vllm-project/vllm/pull/78203) | [Recipe] Fix minimum vLLM version for PaddleOCR-VL recipes | @DuYves886 | merged | 2026-12-27 | 2026-12-28 |
| [#68603](https://github.com/vllm-project/vllm/pull/68603) | [Bugfix] Exclude dropped streaming inputs from the returned ... | @bzsuni | merged | 2026-11-19 | 2026-12-28 |
| [#78471](https://github.com/vllm-project/vllm/pull/78471) | [MoE] Allow platform plugins to opt in to non-gated MoE | @freyfwt | merged | 2026-12-28 | 2026-12-28 |
| [#78384](https://github.com/vllm-project/vllm/pull/78384) | [WIP][ROCm][Kernel] Add FlyDSL FP8 W8A16 linear layers for g... | @big-yellow-duck | draft | 2026-12-28 | 2026-12-28 |
| [#76912](https://github.com/vllm-project/vllm/pull/76912) | [ROCm] Add AITER FlyDSL MXFP4 W4A16 linear backend for gfx11... | @big-yellow-duck | draft | 2026-12-22 | 2026-12-28 |
| [#75182](https://github.com/vllm-project/vllm/pull/75182) | [Bugfix][Model] Load Qwen3.5 pooling checkpoints saved by Tr... | @nimdrak | merged | 2026-12-17 | 2026-12-28 |
| [#69250](https://github.com/vllm-project/vllm/pull/69250) | [XPU] Fix GDN fp16 long-context readout overflow | @jinyouzhi | open | 2026-11-22 | 2026-12-28 |
| [#78441](https://github.com/vllm-project/vllm/pull/78441) | [ROCm][Bugfix][KV Connector] Send cancel to the prefill when... | @kliuae | open | 2026-12-28 | 2026-12-28 |
| [#67507](https://github.com/vllm-project/vllm/pull/67507) | [ROCm][Bugfix][Kimi-K3.1] Let the DSpark draft start on gfx9... | @xaguilar-amd | open | 2026-11-13 | 2026-12-28 |
| [#77694](https://github.com/vllm-project/vllm/pull/77694) | [ROCm][Perf] HY4.1 Flash: select the IndexPool groups in one... | @ZhengGong-amd | merged | 2026-12-25 | 2026-12-28 |
| [#77432](https://github.com/vllm-project/vllm/pull/77432) | [ROCm][Perf] HY4.1 Flash: fuse M-RoPE and the Q/KV RMSNorms ... | @ZhengGong-amd | merged | 2026-12-24 | 2026-12-28 |
| [#61848](https://github.com/vllm-project/vllm/pull/61848) | [ROCm][Distributed] Enable custom all-reduce on RDNA4 over P... | @umarkovi-amd | open | 2026-10-15 | 2026-12-28 |
| [#76965](https://github.com/vllm-project/vllm/pull/76965) | [ROCm][Model][Perf] Use AITER's custom all-reduce for Ergo o... | @jhu960213 | merged | 2026-12-22 | 2026-12-28 |
| [#69501](https://github.com/vllm-project/vllm/pull/69501) | [Bugfix][ROCm] Pad K to 64 in the hipBLASLt per-token FP8 li... | @frida-andersson | open | 2026-11-23 | 2026-12-28 |
| [#75757](https://github.com/vllm-project/vllm/pull/75757) | [Bugfix] Stop KV cache, Mamba checkpoint and DSA norm/RoPE k... | @AndreasKaratzas | open | 2026-12-19 | 2026-12-28 |
| [#61985](https://github.com/vllm-project/vllm/pull/61985) | [ROCm][Perf] MXFP4 indexer K cache for GLM-5 / DeepSeek-V3.2... | @whx-sjtu | merged | 2026-10-16 | 2026-12-28 |
| [#77829](https://github.com/vllm-project/vllm/pull/77829) | [Metrics][EC] Add native Prometheus and logging metrics for ... | @grYe99 | merged | 2026-12-25 | 2026-12-28 |
| [#70999](https://github.com/vllm-project/vllm/pull/70999) | [ROCm][Perf][Kimi-K3] Tune the AttnRes Triton kernel on gfx9... | @chushic | merged | 2026-12-01 | 2026-12-28 |
| [#72566](https://github.com/vllm-project/vllm/pull/72566) | [Bugfix] Limit the KV-sizing spread step to max_num_active_s... | @indivats | open | 2026-12-07 | 2026-12-28 |
| [#77710](https://github.com/vllm-project/vllm/pull/77710) | [Bugfix][MM][CUDAGraph] Clean up EncoderCudaGraphManager on ... | @jiangkuaixue123 | merged | 2026-12-25 | 2026-12-28 |
| [#62190](https://github.com/vllm-project/vllm/pull/62190) | [Bugfix][KV Connector][ROCm] MoRIIO hybrid READ: skip locall... | @whx-sjtu | merged | 2026-10-17 | 2026-12-28 |
| [#72700](https://github.com/vllm-project/vllm/pull/72700) | [XPU] Support the vmm_ipc weight cache backend | @yisustc | open | 2026-12-08 | 2026-12-28 |
| [#75247](https://github.com/vllm-project/vllm/pull/75247) | [ROCm][Perf][KV Connector] Keep each MiniMax-M3 NVFP4 index ... | @kliuae | open | 2026-12-17 | 2026-12-28 |
| [#67049](https://github.com/vllm-project/vllm/pull/67049) | [Bugfix][Core] Publish connector KV events while idle | @sohom-cs | draft | 2026-11-11 | 2026-12-28 |
| [#61941](https://github.com/vllm-project/vllm/pull/61941) | [ROCm][Perf] Default AITER fused shared experts on for GLM-5... | @whx-sjtu | merged | 2026-10-16 | 2026-12-28 |
| [#73653](https://github.com/vllm-project/vllm/pull/73653) | [MoE][Perf] Fill the route-major permuted index in place | @amd-mghanimi | open | 2026-12-11 | 2026-12-28 |
| [#72492](https://github.com/vllm-project/vllm/pull/72492) | [Bugfix][Determinism] Tile mean_kernel's launch grid over (M... | @vllmellm | open | 2026-12-07 | 2026-12-28 |
| [#75548](https://github.com/vllm-project/vllm/pull/75548) | [Bugfix][ROCm] Free indexer prefill logits between chunks | @AMD-yanfeiwang | merged | 2026-12-18 | 2026-12-28 |
| [#76789](https://github.com/vllm-project/vllm/pull/76789) | [ROCm][Attention] Support D128 Octave KV for full, sliding-w... | @big-yellow-duck | open | 2026-12-22 | 2026-12-28 |
| [#75509](https://github.com/vllm-project/vllm/pull/75509) | [ROCm][Perf][MoE] Fuse MXFP4 decode and tile prefill for GPT... | @victrgao | open | 2026-12-18 | 2026-12-28 |
| [#71789](https://github.com/vllm-project/vllm/pull/71789) | [ROCm][Muse Spark] Fused all-reduces, a fused qkv GEMM epilo... | @mawong-amd | open | 2026-12-04 | 2026-12-28 |
| [#71466](https://github.com/vllm-project/vllm/pull/71466) | [Core] Add parallelism groups for per-layer TP, PCP and DCP ... | @LucasWilkinson | merged | 2026-12-03 | 2026-12-27 |
| [#76094](https://github.com/vllm-project/vllm/pull/76094) | [Bugfix][Frontend] Keep resumed streaming prompts aligned wi... | @raghav103 | merged | 2026-12-21 | 2026-12-27 |
| [#78146](https://github.com/vllm-project/vllm/pull/78146) | [Bugfix][Test] Isolate batch-invariant aux hidden export tes... | @njhill | merged | 2026-12-26 | 2026-12-27 |
| [#75239](https://github.com/vllm-project/vllm/pull/75239) | [MoRIIO] WRITE from a pipeline-parallel TP1 prefill into a T... | @tjtanaa | merged | 2026-12-17 | 2026-12-27 |
| [#76867](https://github.com/vllm-project/vllm/pull/76867) | [Bugfix][ROCm][MoE] Keep expert 0's output when a token also... | @kevinwang-gfx9 | merged | 2026-12-22 | 2026-12-26 |
| [#72178](https://github.com/vllm-project/vllm/pull/72178) | [Bugfix][ROCm] Keep HIPBMM FP8 eligible with --linear-backen... | @gwokhou | merged | 2026-12-06 | 2026-12-26 |
| [#77771](https://github.com/vllm-project/vllm/pull/77771) | [Feature] Export intermediate hidden states through auxiliar... | @vx120 | merged | 2026-12-25 | 2026-12-26 |
| [#78001](https://github.com/vllm-project/vllm/pull/78001) | [Bugfix][RL][DSv4] Only record loaded_params when EP rank wr... | @aoshen02 | merged | 2026-12-26 | 2026-12-26 |
| [#77968](https://github.com/vllm-project/vllm/pull/77968) | [Bugfix][RL][ROCm] Refill amd_kernels handles and derived te... | @aoshen02 | merged | 2026-12-26 | 2026-12-26 |
| [#75261](https://github.com/vllm-project/vllm/pull/75261) | [ROCm][Ergo] moe_router without the expert sort; router and ... | @mawong-amd | merged | 2026-12-17 | 2026-12-26 |
| [#75274](https://github.com/vllm-project/vllm/pull/75274) | [ROCm][Ergo] Pass the strided q to amd_kernels verify_fp8kv;... | @mawong-amd | merged | 2026-12-17 | 2026-12-26 |
| [#64465](https://github.com/vllm-project/vllm/pull/64465) | [Bugfix][CuMem] Retry the host backup copy in wake_up | @fuhefei | merged | 2026-10-29 | 2026-12-26 |
| [#77839](https://github.com/vllm-project/vllm/pull/77839) | [CI][ROCm] Run the ShardQ builder route test on ROCM_AITER_M... | @stefankoncarevic | merged | 2026-12-25 | 2026-12-25 |
| [#76801](https://github.com/vllm-project/vllm/pull/76801) | [HYV4][Cleanup] Remove unreachable HPC iHC ops | @jeejeelee | merged | 2026-12-22 | 2026-12-25 |
| [#77820](https://github.com/vllm-project/vllm/pull/77820) | [Bugfix][KV Offload] Drain remaining FS completions on faile... | @theBestCastle97 | merged | 2026-12-25 | 2026-12-25 |
| [#71609](https://github.com/vllm-project/vllm/pull/71609) | [Bugfix] Fix get_device_attribute returning stale cached val... | @MRmast | merged | 2026-12-03 | 2026-12-25 |
| [#62590](https://github.com/vllm-project/vllm/pull/62590) | [ROCm][Perf][Qwen4Exp] Tune sparse GQA prefill profile on gf... | @tc3oliver | merged | 2026-10-20 | 2026-12-25 |
| [#64662](https://github.com/vllm-project/vllm/pull/64662) | [ROCm][Perf] Add MI325X TP4 FP8 fused MoE config for Qwen3.8... | @tc3oliver | merged | 2026-10-30 | 2026-12-25 |
| [#66484](https://github.com/vllm-project/vllm/pull/66484) | [ROCm][Perf] Tune MXFP4 MoE tiles on gfx942 | @tc3oliver | merged | 2026-11-09 | 2026-12-25 |
| [#66485](https://github.com/vllm-project/vllm/pull/66485) | [ROCm][Perf] Use 64 split-KV segments for small decode batch... | @tc3oliver | merged | 2026-11-09 | 2026-12-25 |
| [#73389](https://github.com/vllm-project/vllm/pull/73389) | [Doc] Document peer-to-peer weight loading and RL rollout fa... | @aoshen02 | merged | 2026-12-10 | 2026-12-24 |
| [#76539](https://github.com/vllm-project/vllm/pull/76539) | [Feat][ROCm] Implement get_all_gpu_pci_bus_ids for ROCm plat... | @rajkiranjoshi | merged | 2026-12-21 | 2026-12-23 |
| [#77128](https://github.com/vllm-project/vllm/pull/77128) | [Build] Consolidate CUDA and ROCm MoE operators into vllm._C | @Harry-Chen | merged | 2026-12-23 | 2026-12-23 |
| [#68582](https://github.com/vllm-project/vllm/pull/68582) | [ROCm][PP] MoRI-IO pipeline-parallel transport backend | @ChengYM5685 | merged | 2026-11-19 | 2026-12-23 |
| [#65820](https://github.com/vllm-project/vllm/pull/65820) | [Bugfix] Skip padding rows in dynamic per-tensor FP8 scale (... | @bandham-manikanta | merged | 2026-11-05 | 2026-12-23 |
| [#77099](https://github.com/vllm-project/vllm/pull/77099) | [Build] Remove unnecessary Torch linkage and consolidate Fla... | @Harry-Chen | merged | 2026-12-23 | 2026-12-23 |
| [#69987](https://github.com/vllm-project/vllm/pull/69987) | [6/6][CI/Build][Docker] Organize the CUDA Dockerfile into fi... | @Thangnguyenvn98 | merged | 2026-11-25 | 2026-12-22 |
| [#69986](https://github.com/vllm-project/vllm/pull/69986) | [5/6][-181M/717M per-commit pull][CI/Build][Docker] Split th... | @Thangnguyenvn98 | merged | 2026-11-25 | 2026-12-22 |
| [#67368](https://github.com/vllm-project/vllm/pull/67368) | [ROCm][Perf][DSv4.1] Compute the indexer head weights inside... | @okorzh-amd | merged | 2026-11-13 | 2026-12-21 |
| [#73759](https://github.com/vllm-project/vllm/pull/73759) | [ROCm][Perf][DSv4.1] Mono: index projections in K1, TP-shard... | @menghongtao | merged | 2026-12-12 | 2026-12-21 |
| [#73645](https://github.com/vllm-project/vllm/pull/73645) | [ROCm][Perf] Use larger MXFP4 MoE tiles for prefill-sized ba... | @vllmellm | merged | 2026-12-11 | 2026-12-21 |
| [#75325](https://github.com/vllm-project/vllm/pull/75325) | [ROCm] Refactor and cleanup of torch stable abi migration | @giuseppegrossi | merged | 2026-12-17 | 2026-12-20 |
| [#64634](https://github.com/vllm-project/vllm/pull/64634) | [MM][CG] Support ViT full CUDA graph for Intern-S1 | @Baiiiiiiiiii | merged | 2026-10-30 | 2026-12-20 |
| [#75768](https://github.com/vllm-project/vllm/pull/75768) | [Refactor][Attention] Remove dead code in attention and comp... | @ZJY0516 | merged | 2026-12-19 | 2026-12-19 |
| [#75285](https://github.com/vllm-project/vllm/pull/75285) | [Build] Refactor CUDA architecture selection and require CUD... | @Harry-Chen | merged | 2026-12-17 | 2026-12-18 |
| [#65923](https://github.com/vllm-project/vllm/pull/65923) | [ROCm][MORI IO] Moriio hybrid load failure | @amd-weisun | merged | 2026-11-05 | 2026-12-18 |
| [#69985](https://github.com/vllm-project/vllm/pull/69985) | [4/6][-1.7G/10.9G CI test image][CI/Build][Docker] Layer PyT... | @Thangnguyenvn98 | merged | 2026-11-25 | 2026-12-18 |
| [#68509](https://github.com/vllm-project/vllm/pull/68509) | [ROCm][gfx1250] Mistral-Large-4-1T-A52B-Quark-MXFP4 enableme... | @danichan-mkm | merged | 2026-11-18 | 2026-12-17 |
| [#69984](https://github.com/vllm-project/vllm/pull/69984) | [3/6][CI/Build][Docker] Restructure CUDA build stages around... | @Thangnguyenvn98 | merged | 2026-11-25 | 2026-12-17 |
| [#74677](https://github.com/vllm-project/vllm/pull/74677) | [ROCm][Spec Decode] DFlash/DSpark draft fc column-parallel a... | @mawong-amd | merged | 2026-12-15 | 2026-12-17 |
| [#59492](https://github.com/vllm-project/vllm/pull/59492) | [Feature][Kernel] Enable triton autotuning for config relian... | @giuseppegrossi | merged | 2026-09-30 | 2026-12-17 |

## sglang (Upstream Watch)
Repo: `sgl-project/sglang` | Last collected: 2026-12-28T18:16:11Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#62588](https://github.com/sgl-project/sglang/pull/62588) | [Feat] metrics: Let a pipeline stage report the PD prefill e... | @metamergebot | open | 2026-12-28 | 2026-12-28 |
| [#56762](https://github.com/sgl-project/sglang/pull/56762) | [Feat] rust-server: Accept multimodal routing labels over gR... | @krishung5 | open | 2026-12-09 | 2026-12-28 |
| [#55896](https://github.com/sgl-project/sglang/pull/55896) | [Feat] hicache: Add int8 temporal state storage for MambaPoo... | @Kh4L | open | 2026-12-07 | 2026-12-28 |
| [#50168](https://github.com/sgl-project/sglang/pull/50168) | [Fix] deps: Fix /v1/responses 500 on CPU/NPU/XPU images | @henrichter | open | 2026-11-12 | 2026-12-28 |
| [#60997](https://github.com/sgl-project/sglang/pull/60997) | [Perf] [NVIDIA] kernels: Fuse Q/K RMSNorm + RoPE + BF16/FP8 ... | @lizhongliang1031 | open | 2026-12-23 | 2026-12-28 |
| [#59220](https://github.com/sgl-project/sglang/pull/59220) | [Fix] diffusion: Replace pickle with MessagePack in Diffusio... | @mickqian | open | 2026-12-18 | 2026-12-28 |
| [#62593](https://github.com/sgl-project/sglang/pull/62593) | [Fix] [AMD] rocm: Guard Blackwell compute capability checks ... | @e260174ntu | open | 2026-12-28 | 2026-12-28 |
| [#62127](https://github.com/sgl-project/sglang/pull/62127) | [Fix] [NPU] attention: Refresh KV block tables across page b... | @wes-lyu | open | 2026-12-27 | 2026-12-28 |
| [#61564](https://github.com/sgl-project/sglang/pull/61564) | [Refactor] dsa: Replace CuTe DSL fp8_paged_mqa_logits with F... | @b8zhong | open | 2026-12-25 | 2026-12-28 |
| [#62592](https://github.com/sgl-project/sglang/pull/62592) | [Refactor] magi2: Wire Qwen3.5 TP into --encoder-parallel | @rwang5203 | open | 2026-12-28 | 2026-12-28 |
| [#57810](https://github.com/sgl-project/sglang/pull/57810) | [Fix] spec: Fold pending GDN ReplaySSM history before mixed ... | @mani1106 | open | 2026-12-13 | 2026-12-28 |
| [#60360](https://github.com/sgl-project/sglang/pull/60360) | [Perf] attention: Skip unused FlashInfer decode host indptr ... | @cognaiger9 | open | 2026-12-22 | 2026-12-28 |
| [#59319](https://github.com/sgl-project/sglang/pull/59319) | [CI] diffusion: add a per-case disabled option to reduce CI ... | @ArturKasymov | open | 2026-12-18 | 2026-12-28 |
| [#60094](https://github.com/sgl-project/sglang/pull/60094) | [Feat] [NVIDIA] moe: Extend FlashInfer batch-invariant MoE t... | @feih-nv | open | 2026-12-21 | 2026-12-28 |
| [#62590](https://github.com/sgl-project/sglang/pull/62590) | [Perf] spec: Skip overwritten draft cache-loc gathers in cha... | @Ronnie-Rui | open | 2026-12-28 | 2026-12-28 |
| [#57500](https://github.com/sgl-project/sglang/pull/57500) | [Feat] pd: Support parallel sampling (n > 1) with per-sample... | @JustinTong0323 | open | 2026-12-12 | 2026-12-28 |
| [#59637](https://github.com/sgl-project/sglang/pull/59637) | [Fix] deepseek-v4.1: Apply grammars when the prompt already ... | @phphlio1 | open | 2026-12-19 | 2026-12-28 |
| [#57120](https://github.com/sgl-project/sglang/pull/57120) | [Perf] [AMD] GLM5.3: Speed up FP8 MoE GEMMs on gfx950 | @Raiden-Makoto | open | 2026-12-10 | 2026-12-28 |
| [#52998](https://github.com/sgl-project/sglang/pull/52998) | [Perf] model_loader: Stage checkpoint tensors on the GPU for... | @anish-shanbhag | draft | 2026-11-25 | 2026-12-28 |
| [#62589](https://github.com/sgl-project/sglang/pull/62589) | [Perf] diffusion: Avoid copying the stacked LoRA delta befor... | @KaibingHu992 | open | 2026-12-28 | 2026-12-28 |
| [#62587](https://github.com/sgl-project/sglang/pull/62587) | [Doc] quantization: Update the GPTQModel and LLM Compressor ... | @T-prog123 | open | 2026-12-28 | 2026-12-28 |
| [#62552](https://github.com/sgl-project/sglang/pull/62552) | [Perf] moe: Reuse one pre-allocated trtllm-gen workspace acr... | @b8zhong | open | 2026-12-28 | 2026-12-28 |
| [#58640](https://github.com/sgl-project/sglang/pull/58640) | [Feat] [AMD] pd: Support GLM-5.x DSA DCP decodes on ROCm Moo... | @EricKing626 | open | 2026-12-16 | 2026-12-28 |
| [#61002](https://github.com/sgl-project/sglang/pull/61002) | [Fix] dp-controller: Account for pinned requests between loa... | @Rockyeast | open | 2026-12-23 | 2026-12-28 |
| [#62586](https://github.com/sgl-project/sglang/pull/62586) | [Metrics] Split PD prefill engine wall time into forward, id... | @metamergebot | open | 2026-12-28 | 2026-12-28 |
| [#50785](https://github.com/sgl-project/sglang/pull/50785) | [Feat] api.v1: Add opt-in administrative Shutdown RPC | @andrewzyxing | open | 2026-11-16 | 2026-12-28 |
| [#51314](https://github.com/sgl-project/sglang/pull/51314) | [Perf] model_loader: Skip other ranks' expert tensors under ... | @anish-shanbhag | open | 2026-11-18 | 2026-12-28 |
| [#62585](https://github.com/sgl-project/sglang/pull/62585) | [Perf] pd: Stop finished pipeline-parallel prefill micro-bat... | @YAMY1234 | draft | 2026-12-28 | 2026-12-28 |
| [#62544](https://github.com/sgl-project/sglang/pull/62544) | [Fix] lora: Apply MoE LoRA router weight on gate_up when app... | @LinQi0777 | open | 2026-12-28 | 2026-12-28 |
| [#58690](https://github.com/sgl-project/sglang/pull/58690) | [Fix] deepseek-v4.1: Preserve split Unicode characters befor... | @phphlio1 | open | 2026-12-16 | 2026-12-28 |
| [#62565](https://github.com/sgl-project/sglang/pull/62565) | [Fix] pp: Fence the copy engine's flag writes | @YAMY1234 | merged | 2026-12-28 | 2026-12-28 |
| [#62288](https://github.com/sgl-project/sglang/pull/62288) | [Fix] [AMD] kernels: Build two bit-exact kernels without FMA... | @bingxche | open | 2026-12-28 | 2026-12-28 |
| [#62577](https://github.com/sgl-project/sglang/pull/62577) | [Fix] kv_canary: Repair the #25015 self-test broken by #4273... | @YAMY1234 | merged | 2026-12-28 | 2026-12-28 |
| [#52822](https://github.com/sgl-project/sglang/pull/52822) | [Perf] [NVIDIA] attention: Add opt-in FlashTopK prefill inde... | @Ma1oneZhang | open | 2026-11-24 | 2026-12-28 |
| [#58425](https://github.com/sgl-project/sglang/pull/58425) | [Feat] [AMD] minimax: PD with a pipeline-parallel prefill an... | @alexsun07 | open | 2026-12-15 | 2026-12-28 |
| [#58426](https://github.com/sgl-project/sglang/pull/58426) | [Feat] [AMD] minimax: DSpark on a pipeline-parallel PD prefi... | @alexsun07 | open | 2026-12-15 | 2026-12-28 |
| [#62575](https://github.com/sgl-project/sglang/pull/62575) | [Doc] cookbook: Add a single-GPU BF16 recipe for MAGI-2 | @niehen6174 | merged | 2026-12-28 | 2026-12-28 |
| [#58655](https://github.com/sgl-project/sglang/pull/58655) | [Perf] [AMD] dsa: Free decode memory for GLM-5.x DCP under P... | @EricKing626 | open | 2026-12-16 | 2026-12-28 |
| [#61563](https://github.com/sgl-project/sglang/pull/61563) | [Refactor] kernels: Remove native CUTLASS SM10x MoE, duplica... | @b8zhong | open | 2026-12-25 | 2026-12-28 |
| [#55533](https://github.com/sgl-project/sglang/pull/55533) | [Perf] qsa/mtp: Skip unused draft-extend rows and avoid PLE/... | @vincentzed | open | 2026-12-05 | 2026-12-28 |
| [#50350](https://github.com/sgl-project/sglang/pull/50350) | [Feat] scheduler: Allow priority preemption under unified me... | @tanish-malekar | open | 2026-11-13 | 2026-12-28 |
| [#62569](https://github.com/sgl-project/sglang/pull/62569) | [Doc] cookbook: Add MAGI-2 deployment recipes | @niehen6174 | merged | 2026-12-28 | 2026-12-28 |
| [#59430](https://github.com/sgl-project/sglang/pull/59430) | [CI] diffusion: Dump thread stacks when a unit-suite test ha... | @leejnau | merged | 2026-12-18 | 2026-12-28 |
| [#56649](https://github.com/sgl-project/sglang/pull/56649) | [Perf] pp: Send PP tensor messages over copy engines instead... | @nvjullin | merged | 2026-12-09 | 2026-12-28 |
| [#59425](https://github.com/sgl-project/sglang/pull/59425) | [Feat] [XPU] deepseek-v4.1: Enable DeepSeek-V4.1 XPU serving | @cyxlily | open | 2026-12-18 | 2026-12-28 |
| [#62422](https://github.com/sgl-project/sglang/pull/62422) | [Fix] [AMD] attention: Run non-MLA models on AITER unified a... | @bingxche | open | 2026-12-28 | 2026-12-28 |
| [#61111](https://github.com/sgl-project/sglang/pull/61111) | [Perf] [AMD] minimax: Reduce sparse page selection and singl... | @kevin-mii | open | 2026-12-24 | 2026-12-28 |
| [#62281](https://github.com/sgl-project/sglang/pull/62281) | [Fix] pp: Make NCCL the default PP transport again | @YAMY1234 | merged | 2026-12-28 | 2026-12-28 |
| [#62437](https://github.com/sgl-project/sglang/pull/62437) | [Fix] [Intel] deepseek_v4: Disable the FP8 wo_a GEMM on XPU | @arathi-hlab | merged | 2026-12-28 | 2026-12-28 |
| [#51658](https://github.com/sgl-project/sglang/pull/51658) | [Perf] [AMD] qwen: Fuse GDN prefill FP8 quants and gating | @eppaneamd | draft | 2026-11-19 | 2026-12-28 |
| [#58328](https://github.com/sgl-project/sglang/pull/58328) | [Feat] layers: Expose dispatch views and a BF16 GEMM provide... | @shyeh25 | open | 2026-12-15 | 2026-12-28 |
| [#57844](https://github.com/sgl-project/sglang/pull/57844) | [Perf] [SM90] ergo: optimize 1.1T MXFP4 inference (Humming W... | @simonucl | merged | 2026-12-14 | 2026-12-28 |
| [#62299](https://github.com/sgl-project/sglang/pull/62299) | [Fix] [AMD] attention: Decode DeepSeek-V4 with the Triton ke... | @bingxche | open | 2026-12-28 | 2026-12-28 |
| [#52869](https://github.com/sgl-project/sglang/pull/52869) | [Perf] tbo: Overlap TP all-reduces with the other micro-batc... | @triple-mu | open | 2026-11-24 | 2026-12-28 |
| [#62409](https://github.com/sgl-project/sglang/pull/62409) | [Refactor] cleanup: Fix ROCm arch-gate leaks, remove dead co... | @BBuf | open | 2026-12-28 | 2026-12-28 |
| [#51202](https://github.com/sgl-project/sglang/pull/51202) | [Feat] [Intel] pp: Support long-context pipeline parallelism... | @siju-samuel | open | 2026-11-18 | 2026-12-28 |
| [#61562](https://github.com/sgl-project/sglang/pull/61562) | [Fix] spec: Register CLOVER on CudaSRTPlatform and patch tes... | @b8zhong | merged | 2026-12-25 | 2026-12-28 |
| [#60007](https://github.com/sgl-project/sglang/pull/60007) | [Feat] WeightCache: Migrate local Qwen3 VMM loading to Snaps... | @Shunkangz | open | 2026-12-21 | 2026-12-28 |
| [#48340](https://github.com/sgl-project/sglang/pull/48340) | [Feat] hicache: Add a direct_kernel IO backend on page_row f... | @nvjullin | open | 2026-11-04 | 2026-12-28 |
| [#41615](https://github.com/sgl-project/sglang/pull/41615) | [Perf] [AMD] GLM5: Use Triton sparse attention for GLM-5.3 o... | @Raiden-Makoto | open | 2026-09-29 | 2026-12-28 |
| [#60068](https://github.com/sgl-project/sglang/pull/60068) | [Perf] [AMD] dsv4: Fused MegaMoE router front for DP-attenti... | @zhaoan12-prc | open | 2026-12-21 | 2026-12-28 |
| [#45249](https://github.com/sgl-project/sglang/pull/45249) | [Feat] rust-server: grpc.health.v1 inference and liveness se... | @jain-ria | merged | 2026-10-19 | 2026-12-28 |
| [#62230](https://github.com/sgl-project/sglang/pull/62230) | [Fix] [NVIDIA] dspark: Honor deterministic request seeds dur... | @dryu-nv | open | 2026-12-27 | 2026-12-28 |
| [#61415](https://github.com/sgl-project/sglang/pull/61415) | [Perf] [AMD] GLM-5.x: One-launch MoE front and striped share... | @zhaoan12-prc | open | 2026-12-25 | 2026-12-28 |
| [#54971](https://github.com/sgl-project/sglang/pull/54971) | [Feat] [Intel] attention: Long-context decode context parall... | @AnuSajikumar6264 | merged | 2026-12-03 | 2026-12-28 |
| [#54761](https://github.com/sgl-project/sglang/pull/54761) | [Perf] [AMD] qsa: Reuse dynamic FP8 input across attention a... | @giovanniguastiamd | open | 2026-12-02 | 2026-12-28 |
| [#60285](https://github.com/sgl-project/sglang/pull/60285) | [Feat] xpu: Consolidate simple XPU enablements | @airMeng | merged | 2026-12-21 | 2026-12-28 |
| [#60283](https://github.com/sgl-project/sglang/pull/60283) | [Perf] [AMD] glm5: Speed up MXFP4 decode and bring up GLM-5.... | @EricKing626 | open | 2026-12-21 | 2026-12-28 |
| [#62515](https://github.com/sgl-project/sglang/pull/62515) | [Doc] cookbook: Refresh SemiAnalysis AgentX launches (Infere... | @nvpohanh | merged | 2026-12-28 | 2026-12-28 |
| [#51706](https://github.com/sgl-project/sglang/pull/51706) | [Perf] [CPU] optimize: Performance Optimization of Phi-4-mul... | @nzr-niu | merged | 2026-11-20 | 2026-12-28 |
| [#62375](https://github.com/sgl-project/sglang/pull/62375) | [CI] [NPU] deepinfer: Install DeepInfer dependencies in Dock... | @huangxiaojun15 | merged | 2026-12-28 | 2026-12-28 |
| [#60813](https://github.com/sgl-project/sglang/pull/60813) | [Feat] int_exact: Integer-exact inference with quantization=... | @aarnetalman | draft | 2026-12-23 | 2026-12-28 |
| [#61823](https://github.com/sgl-project/sglang/pull/61823) | [Feat] WeightDaemon: final state validator | @Shunkangz | merged | 2026-12-26 | 2026-12-28 |
| [#46850](https://github.com/sgl-project/sglang/pull/46850) | [Perf] [AMD] distributed: Use AITER FlyDSL INT4 QuickReduce ... | @amd-pedghazi | open | 2026-10-27 | 2026-12-28 |
| [#60763](https://github.com/sgl-project/sglang/pull/60763) | [Perf] [NPU] dspark: Fold static verify acceptance and KV co... | @lihaoming45 | merged | 2026-12-23 | 2026-12-28 |
| [#57362](https://github.com/sgl-project/sglang/pull/57362) | [Perf] [NVIDIA] muse-spark: Hoist independent loads and tune... | @wookjeHan | merged | 2026-12-11 | 2026-12-28 |
| [#62486](https://github.com/sgl-project/sglang/pull/62486) | [Test] [NPU] glm5.3-flash: align the GPQA baseline and sampl... | @pllimax | merged | 2026-12-28 | 2026-12-28 |
| [#42739](https://github.com/sgl-project/sglang/pull/42739) | [Perf] speculative: Exchange only the greedy draft's top-1 o... | @YAMY1234 | merged | 2026-10-06 | 2026-12-28 |
| [#54363](https://github.com/sgl-project/sglang/pull/54363) | [Fix] distributed: Migrate remaining SRT reduce-scatter call... | @AndyLi429 | merged | 2026-12-01 | 2026-12-28 |
| [#61097](https://github.com/sgl-project/sglang/pull/61097) | [Perf] unlimited_ocr_v2: Pack attention projections, trim DA... | @yihao-liang | merged | 2026-12-24 | 2026-12-28 |
| [#61019](https://github.com/sgl-project/sglang/pull/61019) | [Perf] deepseek_ocr: Replay the OCR-2 vision encoder from CU... | @yihao-liang | merged | 2026-12-24 | 2026-12-28 |
| [#62021](https://github.com/sgl-project/sglang/pull/62021) | [Fix] multimodal: Reject unsupported videos in Step3VLImageP... | @dryu-nv | merged | 2026-12-27 | 2026-12-28 |
| [#62131](https://github.com/sgl-project/sglang/pull/62131) | [Perf] kernels: Raise _verify_combine_stage2 num_warps from ... | @akhilg-nv | merged | 2026-12-27 | 2026-12-28 |
| [#60618](https://github.com/sgl-project/sglang/pull/60618) | [Test] prefill: Raise URM reward score tolerance to 0.05 | @em-dreyer | merged | 2026-12-22 | 2026-12-28 |
| [#60235](https://github.com/sgl-project/sglang/pull/60235) | [Fix] model-loader: Guard remote_instance NCCL loading via /... | @JustinTong0323 | merged | 2026-12-21 | 2026-12-28 |
| [#53507](https://github.com/sgl-project/sglang/pull/53507) | [Fix] glm45: mask <|observation|> during strict thinking | @Cao-Xing-Yu | merged | 2026-11-27 | 2026-12-28 |
| [#57622](https://github.com/sgl-project/sglang/pull/57622) | [Perf] [NVIDIA] inkling2: Persist CuTeDSL kernels in SGLANG_... | @dini-decagon | merged | 2026-12-13 | 2026-12-28 |
| [#42502](https://github.com/sgl-project/sglang/pull/42502) | [Perf] [AMD] deepseek-v4.1: All-gather the owned Engram rows... | @amd-pedghazi | merged | 2026-10-04 | 2026-12-28 |
| [#45484](https://github.com/sgl-project/sglang/pull/45484) | [Fix] [AMD] offloader: keep is_shuffled on device copies of ... | @dorado269 | merged | 2026-10-21 | 2026-12-28 |
| [#61816](https://github.com/sgl-project/sglang/pull/61816) | [Chore] [AMD] monokernels: Pin sgl-amd-mono at 43151273 | @sglang-bot | merged | 2026-12-26 | 2026-12-28 |
| [#56712](https://github.com/sgl-project/sglang/pull/56712) | [Perf] hisparse: Copy speculative misses in host-address ord... | @huangtingwei9988 | merged | 2026-12-09 | 2026-12-28 |
| [#55187](https://github.com/sgl-project/sglang/pull/55187) | [Perf] dspark: Run 5-step Markov and verify accept on NVLink... | @weireweire | merged | 2026-12-04 | 2026-12-28 |
| [#60069](https://github.com/sgl-project/sglang/pull/60069) | [Perf] [AMD] dsv4: gfx950 attention-block fast paths and tun... | @zhaoan12-prc | merged | 2026-12-21 | 2026-12-28 |
| [#61873](https://github.com/sgl-project/sglang/pull/61873) | [Feat] spec: support DSpark MLA, KDA verify trimming, and dr... | @JustinTong0323 | merged | 2026-12-26 | 2026-12-28 |
| [#53283](https://github.com/sgl-project/sglang/pull/53283) | [Feat] [Intel] attention: Default XPU MHA attention to intel... | @AnuSajikumar6264 | merged | 2026-11-26 | 2026-12-28 |
| [#62147](https://github.com/sgl-project/sglang/pull/62147) | [Refactor] mem_cache: Unify `kv_cache_configurator` and `poo... | @hnyls2002 | merged | 2026-12-27 | 2026-12-28 |
| [#62116](https://github.com/sgl-project/sglang/pull/62116) | [Test] [AMD] fixtures: Keep ROCm 7.2 test setup compatible w... | @zx3xyy | merged | 2026-12-27 | 2026-12-28 |
| [#62119](https://github.com/sgl-project/sglang/pull/62119) | [Test] [AMD] dspark: Set the HIP fixture context length | @zx3xyy | merged | 2026-12-27 | 2026-12-28 |
| [#62120](https://github.com/sgl-project/sglang/pull/62120) | [Fix] [AMD] Gluon: Pass the gfx950 scheduling hint only when... | @zx3xyy | merged | 2026-12-27 | 2026-12-28 |
| [#62115](https://github.com/sgl-project/sglang/pull/62115) | [Fix] [AMD] quick-reduce: Check peer layouts before exportin... | @zx3xyy | merged | 2026-12-27 | 2026-12-27 |
| [#62112](https://github.com/sgl-project/sglang/pull/62112) | [Test] [AMD] diffusion: Limit ERNIE graph tests to NVIDIA Ho... | @zx3xyy | merged | 2026-12-27 | 2026-12-27 |
| [#53086](https://github.com/sgl-project/sglang/pull/53086) | [Fix] glm5_next: fix compressed-tensors ignore mapping and s... | @Ma1oneZhang | merged | 2026-11-25 | 2026-12-27 |
| [#58953](https://github.com/sgl-project/sglang/pull/58953) | [Perf] [AMD] inkling2: Balance long-KV verify attention on g... | @vorapolsiloai | merged | 2026-12-17 | 2026-12-27 |
| [#55901](https://github.com/sgl-project/sglang/pull/55901) | [Perf] [AMD] inkling2: Run NVFP4 and MXFP8 experts on AITER'... | @sahirema | merged | 2026-12-07 | 2026-12-27 |
| [#59786](https://github.com/sgl-project/sglang/pull/59786) | [Perf] [AMD] quantization/fp8: Fuse the fp8 quant into the b... | @amd-Wang-TianLe | merged | 2026-12-20 | 2026-12-27 |
| [#62121](https://github.com/sgl-project/sglang/pull/62121) | [Perf] [CPU] gemm_int4: Optimize INT4 W4A8 Dense GEMM (int4_... | @mingfeima | merged | 2026-12-27 | 2026-12-27 |
| [#62092](https://github.com/sgl-project/sglang/pull/62092) | [Perf] weight_cache: Honor the worker P2P check policy durin... | @zanes-ops | merged | 2026-12-27 | 2026-12-27 |
| [#62111](https://github.com/sgl-project/sglang/pull/62111) | [Fix] dsv4: Import late-layer tail helpers directly to fix l... | @zcnrex | merged | 2026-12-27 | 2026-12-27 |
| [#56346](https://github.com/sgl-project/sglang/pull/56346) | [Fix] qsa: Guard empty and all-masked tiles from NaN in Trit... | @taoyizhi68 | merged | 2026-12-08 | 2026-12-27 |
| [#61595](https://github.com/sgl-project/sglang/pull/61595) | [Fix] [AMD] diffusion: Guard NVIDIA CUDA-only diffusion unit... | @mickqian | merged | 2026-12-25 | 2026-12-27 |
| [#53729](https://github.com/sgl-project/sglang/pull/53729) | [Feat] weight_cache: Rebuild allowlisted NamedTuples and sha... | @zanes-ops | merged | 2026-11-28 | 2026-12-27 |
| [#59596](https://github.com/sgl-project/sglang/pull/59596) | [Perf] [AMD] minimax: Speed up index scoring and capture the... | @amd-Wang-TianLe | merged | 2026-12-19 | 2026-12-27 |
| [#38806](https://github.com/sgl-project/sglang/pull/38806) | [Perf] [AMD] gdn: Speed up Qwen3.8-Flash-Next GDN prefill ke... | @chuyeh | merged | 2026-09-10 | 2026-12-27 |
| [#56348](https://github.com/sgl-project/sglang/pull/56348) | [Perf] [AMD] quark: Build the W4A16 MoE expert routing in on... | @tnguyeng | merged | 2026-12-08 | 2026-12-27 |
| [#54126](https://github.com/sgl-project/sglang/pull/54126) | [Fix] [AMD] minimax: Enable plain TP8 for MiniMax-M3.1 Quark... | @amd-bishwoadhikari | merged | 2026-11-30 | 2026-12-27 |
| [#47872](https://github.com/sgl-project/sglang/pull/47872) | [Perf] [AMD] dsa: Opt-in single-pass Triton top-k for long-c... | @dorado269 | merged | 2026-11-02 | 2026-12-27 |

## triton (Upstream Watch)
Repo: `triton-lang/triton` | Last collected: 2026-12-28T18:16:19Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#13183](https://github.com/triton-lang/triton/pull/13183) | [AMD] Scale CDNA3 software MXFP4 upcast in f32 before the si... | @tnguyeng | open | 2026-12-09 | 2026-12-28 |
| [#13393](https://github.com/triton-lang/triton/pull/13393) | [AMD] Use transposing LDS loads for local_load -> trans with... | @mengfei-jiang | draft | 2026-12-22 | 2026-12-28 |
| [#12802](https://github.com/triton-lang/triton/pull/12802) |  [AMD] Add warp_k_bases to the WMMA layout for per-warp K or... | @Dewei-Wang-sh | open | 2026-11-17 | 2026-12-28 |
| [#12645](https://github.com/triton-lang/triton/pull/12645) | [AMD][TritonGPU] Keep the partition when reshaping a partiti... | @Dewei-Wang-sh | open | 2026-11-06 | 2026-12-27 |
| [#13434](https://github.com/triton-lang/triton/pull/13434) | [AMD][Gluon] Resolve automatic layouts for scaled FP4 and FP... | @Miiikuuu | open | 2026-12-27 | 2026-12-27 |
| [#13433](https://github.com/triton-lang/triton/pull/13433) | [AMD] Fix round-tripping of single-warp and batched WMMA lay... | @hxaxd | open | 2026-12-27 | 2026-12-27 |
| [#12604](https://github.com/triton-lang/triton/pull/12604) | [AMD][gfx1250] Keep whole-line epilogue stores for WMMA | @reger-men | open | 2026-11-03 | 2026-12-26 |
| [#13295](https://github.com/triton-lang/triton/pull/13295) | [AMD] Allow TDM copies with block dimensions above 65535 | @Liang-jianhao97 | merged | 2026-12-17 | 2026-12-26 |
| [#13409](https://github.com/triton-lang/triton/pull/13409) | [AMD] Use LLVM intrinsics in hip memrealtime and smid | @njriasan | open | 2026-12-23 | 2026-12-26 |
| [#13069](https://github.com/triton-lang/triton/pull/13069) | [AMD] Convert bool loads and stores to buffer ops | @reger-men | open | 2026-12-03 | 2026-12-25 |
| [#13310](https://github.com/triton-lang/triton/pull/13310) | [AMD] Fix scratch allocation and program counts for multi-CT... | @PMylon | merged | 2026-12-17 | 2026-12-25 |
| [#13371](https://github.com/triton-lang/triton/pull/13371) | [AMD] Add HIP support for libdevice.cbrt | @huadeng408 | open | 2026-12-21 | 2026-12-25 |
| [#13402](https://github.com/triton-lang/triton/pull/13402) | [AMD] Support TDM load padding intervals above 1024 bytes wi... | @yanxuer-999 | draft | 2026-12-23 | 2026-12-25 |
| [#13413](https://github.com/triton-lang/triton/pull/13413) | [AMD] Add sdot8 and udot8 to libdevice | @harrisonGPU | open | 2026-12-24 | 2026-12-24 |
| [#13416](https://github.com/triton-lang/triton/pull/13416) | [TritonGPU][AMD] Guard null and non-linear layouts in inferS... | @SakshamKapoor2911 | open | 2026-12-24 | 2026-12-24 |
| [#12115](https://github.com/triton-lang/triton/pull/12115) | [AMD] Use native F8F6F4 MFMAs when scales are absent | @dhernandez0 | draft | 2026-10-05 | 2026-12-24 |
| [#12133](https://github.com/triton-lang/triton/pull/12133) | [AMD] Allow chain-dot detection across one level of scf.if | @amd-sonsingh | open | 2026-10-05 | 2026-12-23 |
| [#13372](https://github.com/triton-lang/triton/pull/13372) | [AMD] Preserve loop attributes in OptimizeBufferOpPtr | @sriharinmn | merged | 2026-12-21 | 2026-12-23 |
| [#13380](https://github.com/triton-lang/triton/pull/13380) | [AMD] Hoist fences for multi-element non-relaxed global atom... | @haoyuz | merged | 2026-12-22 | 2026-12-23 |
| [#13286](https://github.com/triton-lang/triton/pull/13286) | [AMD][GFX1250] Enable 8bit wide `AsyncCopyGlobalToLocal` | @AlexAUT | merged | 2026-12-16 | 2026-12-23 |
| [#13403](https://github.com/triton-lang/triton/pull/13403) | [AMD][BACKEND] Fix AsyncCopyGlobalToLocal masking via LDS ad... | @AlexAUT | open | 2026-12-23 | 2026-12-23 |
| [#13203](https://github.com/triton-lang/triton/pull/13203) | [AMD] Verify row-major shared layout for TDM load/store into... | @tnguyeng | open | 2026-12-10 | 2026-12-23 |
| [#13234](https://github.com/triton-lang/triton/pull/13234) | [AMD] [gfx1251] gfx1251 target basic enablement | @erizheng-amd | open | 2026-12-11 | 2026-12-23 |
| [#13400](https://github.com/triton-lang/triton/pull/13400) | [AMD] Account for partition padding in UpdateAsyncWaitCount | @nzaghen | merged | 2026-12-23 | 2026-12-23 |
| [#13272](https://github.com/triton-lang/triton/pull/13272) | [AMD][CDNA4] Deduce the shared encoding for transposed dot o... | @yiqian1 | open | 2026-12-15 | 2026-12-23 |
| [#13233](https://github.com/triton-lang/triton/pull/13233) | [AMD] Propagate AxisInfo through amdg.buffer_load results | @haowu14 | open | 2026-12-11 | 2026-12-23 |
| [#13340](https://github.com/triton-lang/triton/pull/13340) | [AMD] [gfx1251] Enable FP64 WMMA for tl.dot and Gluon | @bdevorem | open | 2026-12-19 | 2026-12-22 |
| [#13132](https://github.com/triton-lang/triton/pull/13132) | [AMD][GLUON] Count ds_read_tr* bank conflicts on the address... | @njriasan | open | 2026-12-05 | 2026-12-22 |
| [#13330](https://github.com/triton-lang/triton/pull/13330) | [AMD][GSan] Support TDM copies, barriers, and clusters | @willghatch | open | 2026-12-18 | 2026-12-21 |
| [#13376](https://github.com/triton-lang/triton/pull/13376) | [AMD][BACKEND] Remove alias information from AsyncCopyGlobal... | @AlexAUT | draft | 2026-12-21 | 2026-12-21 |
| [#13246](https://github.com/triton-lang/triton/pull/13246) | [AMD] Drop the per-element NaN select after scaled upcasts o... | @njriasan | merged | 2026-12-12 | 2026-12-21 |
| [#13336](https://github.com/triton-lang/triton/pull/13336) | [AMD] Keep E4M3 NaN and round bf16 in the software scaled up... | @njriasan | merged | 2026-12-19 | 2026-12-21 |
| [#13268](https://github.com/triton-lang/triton/pull/13268) | [AMD] Use 32x16x128 scaled WMMA for FP4 x FP4 dots on gfx125... | @umangyadav | merged | 2026-12-14 | 2026-12-21 |
| [#13128](https://github.com/triton-lang/triton/pull/13128) | [AMD] Use shapePerCTA in AMDRotatingSharedEncodingAttr::toLi... | @djsaunde | merged | 2026-12-05 | 2026-12-21 |
| [#13332](https://github.com/triton-lang/triton/pull/13332) | [AMD] Use workgroup memory fence instead of wavefront fence ... | @erizheng-amd | draft | 2026-12-18 | 2026-12-18 |
| [#13307](https://github.com/triton-lang/triton/pull/13307) | [AMD][GSan] expand support to buffer ops and direct async co... | @willghatch | merged | 2026-12-17 | 2026-12-18 |
| [#13292](https://github.com/triton-lang/triton/pull/13292) | [AMD][CDNA4] Use 32 effective LDS banks for <=32-bit ops | @djsaunde | merged | 2026-12-16 | 2026-12-17 |
| [#13232](https://github.com/triton-lang/triton/pull/13232) | [AMD][GSan] Initial GSan support for gfx1250 | @willghatch | merged | 2026-12-11 | 2026-12-17 |
| [#12159](https://github.com/triton-lang/triton/pull/12159) | [AMD] Keep shared order in CoalesceAsyncCopy when the src or... | @he-yufeng | open | 2026-10-07 | 2026-12-17 |
| [#12203](https://github.com/triton-lang/triton/pull/12203) | [AMD] CanonicalizePointers: normalize mixed pointer represen... | @he-yufeng | open | 2026-10-09 | 2026-12-17 |
| [#13265](https://github.com/triton-lang/triton/pull/13265) | [AMD] Bump AMD codegen llvm to @1cc8189 | @AlexAUT | merged | 2026-12-14 | 2026-12-16 |
| [#13284](https://github.com/triton-lang/triton/pull/13284) | [AMD] Add AMDGCN_ANALYZE_SMALL_TENSOR_RANGE to cache-invalid... | @Starchaser1024 | open | 2026-12-16 | 2026-12-16 |
| [#12967](https://github.com/triton-lang/triton/pull/12967) | [AMD] Lower eviction_policy in tt.cache_policy to LLVM IR | @znwang-gpu | open | 2026-11-27 | 2026-12-16 |
| [#12593](https://github.com/triton-lang/triton/pull/12593) | [AMD][CDNA5] Emulate descriptor reductions with global atomi... | @nzaghen | merged | 2026-11-02 | 2026-12-15 |
| [#12759](https://github.com/triton-lang/triton/pull/12759) | [AMD][Gluon] Add CDNA5 cooperative atomic ops | @efric | open | 2026-11-14 | 2026-12-15 |
| [#13193](https://github.com/triton-lang/triton/pull/13193) | [AMD] Enable intra-wave atomic reduction on gfx1250 | @umangyadav | merged | 2026-12-10 | 2026-12-14 |
| [#13173](https://github.com/triton-lang/triton/pull/13173) | [AMD] Account for native MXFP4 accuracy in gfx1250 matmul te... | @erizheng-amd | merged | 2026-12-08 | 2026-12-11 |
| [#12948](https://github.com/triton-lang/triton/pull/12948) | [AMD] Fix signed tl.atomic_max / tl.atomic_min in intra-wave... | @shotsan | merged | 2026-11-25 | 2026-12-10 |
| [#13062](https://github.com/triton-lang/triton/pull/13062) | [AMD] Saturate nested loop trip count in range analysis | @Liang-jianhao97 | merged | 2026-12-03 | 2026-12-10 |
| [#12233](https://github.com/triton-lang/triton/pull/12233) | [AMD] Support scheduling and LDS prefetch for sliced GEMM ke... | @plognjen | merged | 2026-10-12 | 2026-12-09 |
| [#13174](https://github.com/triton-lang/triton/pull/13174) | [AMD] Prevent overflow when checking buffer offsets | @hgl71964 | merged | 2026-12-08 | 2026-12-09 |
| [#12938](https://github.com/triton-lang/triton/pull/12938) | [AMD] Fix multi-instruction partitioned TDM copies across CT... | @PMylon | merged | 2026-11-24 | 2026-12-09 |
| [#13072](https://github.com/triton-lang/triton/pull/13072) | [AMD][NFC] Clean up the FpToFpOp lowering | @umangyadav | merged | 2026-12-03 | 2026-12-09 |
| [#13021](https://github.com/triton-lang/triton/pull/13021) | [AMD][Backend] Improve GL2 Prefetch Lowering | @sriakrish | merged | 2026-12-01 | 2026-12-08 |
| [#12943](https://github.com/triton-lang/triton/pull/12943) | [AMD] Allow TDM loads into one piece of a partitioned buffer | @ppalaniappan-amd | merged | 2026-11-24 | 2026-12-07 |
| [#12814](https://github.com/triton-lang/triton/pull/12814) | [AMD][NFC] Table-driven FpToFpOp lowering | @umangyadav | merged | 2026-11-18 | 2026-12-07 |
| [#13066](https://github.com/triton-lang/triton/pull/13066) | [AMD][TRITON_KERNELS] Improve MXFP4 matmul_ogs config on CDN... | @tnguyeng | merged | 2026-12-03 | 2026-12-06 |
| [#12782](https://github.com/triton-lang/triton/pull/12782) | [AMD] Avoid hashing stale cluster iterators in initSchedule | @kazhang2 | merged | 2026-11-16 | 2026-12-06 |
| [#12992](https://github.com/triton-lang/triton/pull/12992) | [AMD] Make acquire atomics invalidate every wave's L0 in WGP... | @antiagainst | merged | 2026-11-28 | 2026-12-06 |
| [#13008](https://github.com/triton-lang/triton/pull/13008) | [AMD][Gluon] Add descriptor-based buffer atomic RMW/CAS Gluo... | @justinrosner | merged | 2026-11-30 | 2026-12-04 |

## migraphx (Active Development)
Repo: `ROCm/AMDMIGraphX` | Last collected: 2026-12-28T18:16:23Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#5753](https://github.com/ROCm/AMDMIGraphX/pull/5753) | Bump the github-actions group across 1 directory with 15 upd... | @dependabot[bot] | open | 2026-12-23 | 2026-12-28 |
| [#5758](https://github.com/ROCm/AMDMIGraphX/pull/5758) | [AIRADSW-1247] Limit FP32 Winograd on gfx1151 to convolution... | @ppetrovi-amd | open | 2026-12-25 | 2026-12-28 |
| [#5749](https://github.com/ROCm/AMDMIGraphX/pull/5749) | Quantize only convolution and dot in quantize_fp8  | @anupsing-amd | open | 2026-12-23 | 2026-12-28 |
| [#5762](https://github.com/ROCm/AMDMIGraphX/pull/5762) | Use cached loads for large packed FP32 layout copies on gfx1... | @klin-amd | draft | 2026-12-27 | 2026-12-28 |
| [#5761](https://github.com/ROCm/AMDMIGraphX/pull/5761) | Vectorize packed FP16 concatenation along the fastest axis | @klin-amd | draft | 2026-12-27 | 2026-12-28 |
| [#5760](https://github.com/ROCm/AMDMIGraphX/pull/5760) | Fix typo that prevented the channels_last safety check | @kart747 | open | 2026-12-26 | 2026-12-26 |
| [#5759](https://github.com/ROCm/AMDMIGraphX/pull/5759) | Onnxruntime Weekly Sync 2026-12-25 | @github-actions[bot] | open | 2026-12-25 | 2026-12-25 |
| [#5756](https://github.com/ROCm/AMDMIGraphX/pull/5756) | [AIRADSW-1247] Fold convolution input layout changes into co... | @ppetrovi-amd | open | 2026-12-25 | 2026-12-25 |
| [#5757](https://github.com/ROCm/AMDMIGraphX/pull/5757) | Standardize GPU outputs after eliminate_contiguous | @urpetkov-amd | open | 2026-12-25 | 2026-12-25 |
| [#5750](https://github.com/ROCm/AMDMIGraphX/pull/5750) | [AIRADSW-1247] Prefer contiguous groups when splitting multi... | @ppetrovi-amd | open | 2026-12-23 | 2026-12-25 |
| [#5755](https://github.com/ROCm/AMDMIGraphX/pull/5755) | [AIRADSW-1247] Avoid materializing shared widening conversio... | @ppetrovi-amd | open | 2026-12-24 | 2026-12-25 |
| [#5754](https://github.com/ROCm/AMDMIGraphX/pull/5754) | Apply MatMulInteger zero points in the quant_dot builder | @royzhang-amd | open | 2026-12-24 | 2026-12-25 |
| [#5733](https://github.com/ROCm/AMDMIGraphX/pull/5733) | Prevent FP16 scale overflow in quantized add and concat | @drakestapleton | open | 2026-12-17 | 2026-12-24 |
| [#5735](https://github.com/ROCm/AMDMIGraphX/pull/5735) | Require exact 1/-1 matching in unit op simplification | @drakestapleton | open | 2026-12-18 | 2026-12-24 |
| [#5713](https://github.com/ROCm/AMDMIGraphX/pull/5713) | Calculate auto_pad pooling padding when parsing if only the ... | @menglcai-amd | open | 2026-12-12 | 2026-12-24 |
| [#5751](https://github.com/ROCm/AMDMIGraphX/pull/5751) | Fix Concat parsing when an input is an empty ONNX constant | @urpetkov-amd | open | 2026-12-23 | 2026-12-24 |
| [#5669](https://github.com/ROCm/AMDMIGraphX/pull/5669) | Fix MaskRCNN int8 QDQ with dynamic shapes on GPU | @urpetkov-amd | open | 2026-12-07 | 2026-12-24 |
| [#5695](https://github.com/ROCm/AMDMIGraphX/pull/5695) | [AIRADSW-1247] Do not fuse concat inputs whose other users f... | @ppetrovi-amd | open | 2026-12-09 | 2026-12-24 |
| [#5556](https://github.com/ROCm/AMDMIGraphX/pull/5556) | split_sym_dim: specialize attention over a variable KV cache | @klin-amd | open | 2026-11-17 | 2026-12-24 |
| [#5562](https://github.com/ROCm/AMDMIGraphX/pull/5562) | split_sym_dim: specialize the branches of an If with a run-t... | @klin-amd | open | 2026-11-17 | 2026-12-24 |
| [#5664](https://github.com/ROCm/AMDMIGraphX/pull/5664) | Keep constant Resize scales and sizes when the input is dyna... | @menglcai-amd | open | 2026-12-06 | 2026-12-24 |
| [#5738](https://github.com/ROCm/AMDMIGraphX/pull/5738) | Remove additions of zero on symbolic shapes before split_sym... | @anilmartha | open | 2026-12-18 | 2026-12-24 |
| [#5740](https://github.com/ROCm/AMDMIGraphX/pull/5740) | Fix GPU If argument binding and branches that return an oute... | @klin-amd | open | 2026-12-20 | 2026-12-24 |
| [#5736](https://github.com/ROCm/AMDMIGraphX/pull/5736) | Fix split_sym_dim symbolic compile for values absorbed by mu... | @anilmartha | open | 2026-12-18 | 2026-12-24 |
| [#5752](https://github.com/ROCm/AMDMIGraphX/pull/5752) | Fix two fused_concat fp8 compile failures that abort the dri... | @VishalX | open | 2026-12-23 | 2026-12-24 |
| [#5744](https://github.com/ROCm/AMDMIGraphX/pull/5744) | Bound the channelwise_conv exhaustive tuning grid  | @SanjayAMD | open | 2026-12-21 | 2026-12-23 |
| [#5745](https://github.com/ROCm/AMDMIGraphX/pull/5745) | Add mlir_fuse_conv_chains backend option for clustered convo... | @anilmartha | open | 2026-12-21 | 2026-12-22 |
| [#5743](https://github.com/ROCm/AMDMIGraphX/pull/5743) | Make the Python shape constructor give a scalar shape for an... | @menglcai-amd | open | 2026-12-21 | 2026-12-22 |
| [#5741](https://github.com/ROCm/AMDMIGraphX/pull/5741) | Cherry-pick #5644 to rocm-rel-10.3: use the channelwise conv... | @anilmartha | open | 2026-12-21 | 2026-12-22 |
| [#5682](https://github.com/ROCm/AMDMIGraphX/pull/5682) | Fix test_verify aborting on Windows when the ref target is l... | @klin-amd | open | 2026-12-08 | 2026-12-22 |
| [#5522](https://github.com/ROCm/AMDMIGraphX/pull/5522) | Lower a bounded dynamic_range to the host on the GPU | @klin-amd | open | 2026-11-13 | 2026-12-21 |
| [#5661](https://github.com/ROCm/AMDMIGraphX/pull/5661) | Enable the FP16 Winograd F(2,3) kernel on gfx1100 | @klin-amd | open | 2026-12-06 | 2026-12-21 |
| [#5684](https://github.com/ROCm/AMDMIGraphX/pull/5684) | Compare boxes only with selected boxes in the GPU NonMaxSupp... | @klin-amd | open | 2026-12-08 | 2026-12-21 |
| [#5728](https://github.com/ROCm/AMDMIGraphX/pull/5728) | Remove conv3x3s2 and tune direct convolution on gfx1100, gfx... | @klin-amd | open | 2026-12-16 | 2026-12-21 |
| [#5520](https://github.com/ROCm/AMDMIGraphX/pull/5520) | Resolve Slice bounds computed from a comparison of the axis ... | @klin-amd | open | 2026-11-13 | 2026-12-20 |
| [#5680](https://github.com/ROCm/AMDMIGraphX/pull/5680) | Evaluate loops with constant inputs at compile time | @klin-amd | open | 2026-12-08 | 2026-12-20 |
| [#5686](https://github.com/ROCm/AMDMIGraphX/pull/5686) | Sort only the boxes that reach the score threshold in the GP... | @klin-amd | open | 2026-12-08 | 2026-12-20 |
| [#5560](https://github.com/ROCm/AMDMIGraphX/pull/5560) | Allow If branches with different symbolic output shapes | @klin-amd | open | 2026-11-17 | 2026-12-20 |
| [#5555](https://github.com/ROCm/AMDMIGraphX/pull/5555) | Keep the rank of a one-element tensor in rewrites that meet ... | @klin-amd | open | 2026-11-17 | 2026-12-19 |
| [#5538](https://github.com/ROCm/AMDMIGraphX/pull/5538) | Fix a GPU Loop body that returns a fixed_pad | @klin-amd | open | 2026-11-14 | 2026-12-19 |
| [#5521](https://github.com/ROCm/AMDMIGraphX/pull/5521) | Accept Loop body outputs with fixed symbolic shapes | @klin-amd | open | 2026-11-13 | 2026-12-19 |
| [#5514](https://github.com/ROCm/AMDMIGraphX/pull/5514) | Support symbolic pads in pad and parse Pad with pads that re... | @klin-amd | open | 2026-11-13 | 2026-12-19 |
| [#5683](https://github.com/ROCm/AMDMIGraphX/pull/5683) | Use hip::load_scalar for single-element slice bounds on the ... | @klin-amd | open | 2026-12-08 | 2026-12-19 |
| [#5554](https://github.com/ROCm/AMDMIGraphX/pull/5554) | Unify the symbolic dims an elementwise op requires to be equ... | @klin-amd | open | 2026-11-17 | 2026-12-19 |
| [#5739](https://github.com/ROCm/AMDMIGraphX/pull/5739) | Onnxruntime Weekly Sync 2026-12-18 | @github-actions[bot] | open | 2026-12-18 | 2026-12-18 |
| [#5523](https://github.com/ROCm/AMDMIGraphX/pull/5523) | Run a topk on the host when it exceeds the GPU kernel | @klin-amd | open | 2026-11-13 | 2026-12-17 |
| [#5639](https://github.com/ROCm/AMDMIGraphX/pull/5639) | Fix GPU pooling: GlobalLpPool, dilated pooling with padding,... | @GraceWangA | draft | 2026-12-02 | 2026-12-16 |
| [#5692](https://github.com/ROCm/AMDMIGraphX/pull/5692) | simplify_qdq: keep quantizelinear saturation when removing Q... | @GraceWangA | draft | 2026-12-09 | 2026-12-16 |
| [#5721](https://github.com/ROCm/AMDMIGraphX/pull/5721) | simplify_qdq: option to keep quantizelinear/dequantizelinear... | @GraceWangA | draft | 2026-12-14 | 2026-12-16 |
| [#5561](https://github.com/ROCm/AMDMIGraphX/pull/5561) | Read the values of an enclosing module as the canonical shap... | @klin-amd | open | 2026-11-17 | 2026-12-16 |
| [#5731](https://github.com/ROCm/AMDMIGraphX/pull/5731) | Bump onnx from 1.17.0 to 1.22.0 in /tools | @dependabot[bot] | open | 2026-12-16 | 2026-12-16 |
| [#5730](https://github.com/ROCm/AMDMIGraphX/pull/5730) | Bump torch from 2.10.0 to 2.13.0 in /tools/model_zoo/test_ge... | @dependabot[bot] | open | 2026-12-16 | 2026-12-16 |
| [#5697](https://github.com/ROCm/AMDMIGraphX/pull/5697) | [AIRADSW-1247] Compute GroupNorm x - mean in the input type | @ppetrovi-amd | draft | 2026-12-09 | 2026-12-15 |
| [#5694](https://github.com/ROCm/AMDMIGraphX/pull/5694) | [AIRADSW-1247] Score fp16 grouped convolutions channels-firs... | @ppetrovi-amd | draft | 2026-12-09 | 2026-12-15 |
| [#5696](https://github.com/ROCm/AMDMIGraphX/pull/5696) | [AIRADSW-1247] Keep the attention head-dim limit when attent... | @ppetrovi-amd | draft | 2026-12-09 | 2026-12-15 |
| [#5716](https://github.com/ROCm/AMDMIGraphX/pull/5716) | simplify_algebra: merge constant clip chains (replaces #5691... | @GraceWangA | draft | 2026-12-14 | 2026-12-14 |
| [#5691](https://github.com/ROCm/AMDMIGraphX/pull/5691) | prepare_mlir: merge adjacent constant clips before rocMLIR | @GraceWangA | draft | 2026-12-09 | 2026-12-14 |
| [#3222](https://github.com/ROCm/AMDMIGraphX/pull/3222) | Add weight streaming | @eddieliao | draft | 2024-06-26 | 2026-12-13 |
| [#4381](https://github.com/ROCm/AMDMIGraphX/pull/4381) | Enable pointwise fusion for dynamic IR | @shivadbhavsar | draft | 2025-10-13 | 2026-12-12 |
| [#3478](https://github.com/ROCm/AMDMIGraphX/pull/3478) | reorder_slice_add_mul matcher | @aarushjain29 | draft | 2024-09-25 | 2026-12-11 |
| [#5631](https://github.com/ROCm/AMDMIGraphX/pull/5631) | Added tests for testing migraphx-driver as a tool | @gkrivor | draft | 2026-12-02 | 2026-12-11 |
| [#5671](https://github.com/ROCm/AMDMIGraphX/pull/5671) | [AIRADSW-1072] Skip non-fp16 dots in fuse_int4_gemv (gpuep-r... | @aditya-dl | open | 2026-12-07 | 2026-12-11 |
| [#5685](https://github.com/ROCm/AMDMIGraphX/pull/5685) | [DRAFT] support gqa flash decoding and auto-flash decode bas... | @bdevorem | draft | 2026-12-08 | 2026-12-11 |
| [#3416](https://github.com/ROCm/AMDMIGraphX/pull/3416) | Weight stripping | @simberg-amd | draft | 2024-09-04 | 2026-12-11 |
| [#5566](https://github.com/ROCm/AMDMIGraphX/pull/5566) | Free shared weight literals with the last program that uses ... | @danieyan-amd | open | 2026-11-17 | 2026-12-11 |
| [#5498](https://github.com/ROCm/AMDMIGraphX/pull/5498) | Add rewrite_gather_dot pass to compute MoE expert dots as on... | @pfultz2 | open | 2026-11-11 | 2026-12-10 |
| [#5295](https://github.com/ROCm/AMDMIGraphX/pull/5295) | Suggest license changes as well | @pfultz2 | draft | 2026-09-21 | 2026-12-10 |
| [#5449](https://github.com/ROCm/AMDMIGraphX/pull/5449) | Fix lowering for eval_expr_from_shape | @shivadbhavsar | draft | 2026-10-27 | 2026-12-10 |
| [#5457](https://github.com/ROCm/AMDMIGraphX/pull/5457) | [AIMIGRAPHX-595] NVFP4 E4M3-scaled GEMM on gfx1250 | @anupsing-amd | draft | 2026-10-29 | 2026-12-10 |
| [#5670](https://github.com/ROCm/AMDMIGraphX/pull/5670) | [DO NOT MERGE] Dump subgraph tensor inputs and outputs with ... | @SushmitaThakallapalli1980 | open | 2026-12-07 | 2026-12-10 |
| [#5700](https://github.com/ROCm/AMDMIGraphX/pull/5700) | fix for all vision variant models with two sets of changes | @tamahedi | draft | 2026-12-09 | 2026-12-10 |
| [#5660](https://github.com/ROCm/AMDMIGraphX/pull/5660) | Tune the FP32 Winograd selection for gfx1151 | @klin-amd | open | 2026-12-05 | 2026-12-10 |
| [#5693](https://github.com/ROCm/AMDMIGraphX/pull/5693) | gpu: reuse pinned host buffers for offload copies | @GraceWangA | draft | 2026-12-09 | 2026-12-09 |
| [#5227](https://github.com/ROCm/AMDMIGraphX/pull/5227) | fix: enable Linux build hardening flags and CI checksec gate | @causten | open | 2026-08-31 | 2026-12-09 |
| [#5688](https://github.com/ROCm/AMDMIGraphX/pull/5688) | Sink data-dependent dyn_slice past row-independent ops in sp... | @kazhang2 | open | 2026-12-09 | 2026-12-09 |
| [#5677](https://github.com/ROCm/AMDMIGraphX/pull/5677) | CI: Save the cppcheck cache with the key that the restore st... | @menglcai-amd | draft | 2026-12-08 | 2026-12-08 |
| [#3938](https://github.com/ROCm/AMDMIGraphX/pull/3938) | Add GPU onnx support for com.microsoft.SparseAttention | @music-dino | draft | 2025-04-09 | 2026-12-08 |
| [#5676](https://github.com/ROCm/AMDMIGraphX/pull/5676) | Don't materialize broadcast block scales and zero points in ... | @aditya-dl | draft | 2026-12-07 | 2026-12-07 |
| [#5675](https://github.com/ROCm/AMDMIGraphX/pull/5675) | Skip rewrite_gelu when the module has no tanh or erf | @aditya-dl | draft | 2026-12-07 | 2026-12-07 |
| [#5652](https://github.com/ROCm/AMDMIGraphX/pull/5652) | Share gpu copies of literals between programs | @pfultz2 | open | 2026-12-04 | 2026-12-07 |
| [#5210](https://github.com/ROCm/AMDMIGraphX/pull/5210) | Fix credential issue for performance tests | @ahsan-ca | open | 2026-08-28 | 2026-12-06 |
| [#5646](https://github.com/ROCm/AMDMIGraphX/pull/5646) | Infer concrete outputs for symbolic fused reductions | @jtuyls | open | 2026-12-03 | 2026-12-04 |
| [#5333](https://github.com/ROCm/AMDMIGraphX/pull/5333) | Give the TensorFlow protobuf unique package and file names | @fwyzard | open | 2026-09-29 | 2026-12-04 |
| [#4573](https://github.com/ROCm/AMDMIGraphX/pull/4573) | Allow running in the driver a pass from a backend target usi... | @pfultz2 | open | 2026-01-26 | 2026-12-04 |
| [#3766](https://github.com/ROCm/AMDMIGraphX/pull/3766) | Remove rocmlir unsupported reduce types | @dhernandez0 | draft | 2025-01-17 | 2026-12-03 |
| [#5623](https://github.com/ROCm/AMDMIGraphX/pull/5623) | Add int16 support to quant ops and simplify_qdq | @hemelroy-amd | open | 2026-11-30 | 2026-12-03 |
| [#5621](https://github.com/ROCm/AMDMIGraphX/pull/5621) | Error about mismatched output shapes thrown by if operator r... | @tamahedi | open | 2026-11-30 | 2026-12-03 |
| [#5186](https://github.com/ROCm/AMDMIGraphX/pull/5186) | Jenkins: retry checkout scm with backoff and debug diagnosti... | @causten | open | 2026-08-24 | 2026-12-03 |
| [#5629](https://github.com/ROCm/AMDMIGraphX/pull/5629) | Reduce compile time of programs with symbolic shapes by cach... | @kazhang2 | open | 2026-12-02 | 2026-12-03 |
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
| [#5707](https://github.com/ROCm/AMDMIGraphX/pull/5707) | Run Jenkins CI for fork and Dependabot PRs only after a main... | @apinapak-amd | merged | 2026-12-10 | 2026-12-24 |
| [#5727](https://github.com/ROCm/AMDMIGraphX/pull/5727) | Gate CI for Dependabot and docs-only pull requests | @apinapak-amd | merged | 2026-12-15 | 2026-12-23 |
| [#5747](https://github.com/ROCm/AMDMIGraphX/pull/5747) | Parse quantized ONNX ops on inputs with a dynamic shape | @SanjayAMD | merged | 2026-12-23 | 2026-12-23 |
| [#5724](https://github.com/ROCm/AMDMIGraphX/pull/5724) | Mixed FP8/FP4, E4M3 block scales and block 16 for scaled GEM... | @SanjayAMD | merged | 2026-12-15 | 2026-12-22 |
| [#5725](https://github.com/ROCm/AMDMIGraphX/pull/5725) | Stop all workflow runs of a PR when it is closed or merged | @apinapak-amd | merged | 2026-12-15 | 2026-12-22 |
| [#5543](https://github.com/ROCm/AMDMIGraphX/pull/5543) | [ROCM-34004] Fix FP8 BERT regression: | @anupsing-amd | merged | 2026-11-16 | 2026-12-22 |
| [#5718](https://github.com/ROCm/AMDMIGraphX/pull/5718) | Add the E8M0 (MX block scale) data type (AIMIGRAPHX-1392) | @SanjayAMD | merged | 2026-12-14 | 2026-12-22 |
| [#5742](https://github.com/ROCm/AMDMIGraphX/pull/5742) | Update rocmlirTriton version to 348ec8f5 | @SanjayAMD | merged | 2026-12-21 | 2026-12-22 |
| [#5737](https://github.com/ROCm/AMDMIGraphX/pull/5737) | Share tuple elements between copies of an argument | @anilmartha | merged | 2026-12-18 | 2026-12-21 |
| [#5638](https://github.com/ROCm/AMDMIGraphX/pull/5638) | Fix ConvTranspose output_padding when pads are not zero | @menglcai-amd | merged | 2026-12-02 | 2026-12-21 |
| [#5539](https://github.com/ROCm/AMDMIGraphX/pull/5539) | Fix split_sym_dim blocks in loop bodies: outer-module inputs... | @klin-amd | merged | 2026-11-14 | 2026-12-21 |
| [#5714](https://github.com/ROCm/AMDMIGraphX/pull/5714) | Compute the mean/variance rewrite in float for low precision... | @menglcai-amd | merged | 2026-12-13 | 2026-12-21 |
| [#5720](https://github.com/ROCm/AMDMIGraphX/pull/5720) | Rebase an axis that is split into only unit dimensions in sh... | @pfultz2 | merged | 2026-12-14 | 2026-12-21 |
| [#5732](https://github.com/ROCm/AMDMIGraphX/pull/5732) | Speed up loading and saving compiled programs | @anilmartha | merged | 2026-12-16 | 2026-12-18 |
| [#5717](https://github.com/ROCm/AMDMIGraphX/pull/5717) | Enable MXFP4 scaled GEMMs on gfx1250 (AIMIGRAPHX-1392) | @SanjayAMD | merged | 2026-12-14 | 2026-12-17 |
| [#5715](https://github.com/ROCm/AMDMIGraphX/pull/5715) | Update rocmlirTriton version | @VishalX | merged | 2026-12-14 | 2026-12-17 |
| [#5723](https://github.com/ROCm/AMDMIGraphX/pull/5723) | Keep quantize/dequantize pairs that change values in simplif... | @VishalX | merged | 2026-12-15 | 2026-12-17 |
| [#5708](https://github.com/ROCm/AMDMIGraphX/pull/5708) | Remove unit ops after dequantizelinear in simplify_qdq  | @SanjayAMD | merged | 2026-12-11 | 2026-12-17 |
| [#5726](https://github.com/ROCm/AMDMIGraphX/pull/5726) | Fix the cppcheck cache so it is actually restored | @apinapak-amd | merged | 2026-12-15 | 2026-12-16 |
| [#5722](https://github.com/ROCm/AMDMIGraphX/pull/5722) | Preserve symbolic values through full slices and singleton-a... | @LZ-QWQ | merged | 2026-12-15 | 2026-12-16 |
| [#5533](https://github.com/ROCm/AMDMIGraphX/pull/5533) | Skip tuple parameters when the driver warns about unset inpu... | @klin-amd | merged | 2026-11-13 | 2026-12-15 |
| [#5583](https://github.com/ROCm/AMDMIGraphX/pull/5583) | Write fp32 scores for unfused fp16 attention blocks to preve... | @menglcai-amd | merged | 2026-11-20 | 2026-12-15 |
| [#5574](https://github.com/ROCm/AMDMIGraphX/pull/5574) | Parse ONNX Tile of a symbolic input | @klin-amd | merged | 2026-11-18 | 2026-12-15 |
| [#5719](https://github.com/ROCm/AMDMIGraphX/pull/5719) | Count layout copies for channels_auto outside gfx11/gfx12 | @VishalX | merged | 2026-12-14 | 2026-12-15 |
| [#5712](https://github.com/ROCm/AMDMIGraphX/pull/5712) | fix(gpu): emit each fused concat pointwise helper once | @mvanhorn | merged | 2026-12-12 | 2026-12-15 |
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

## aiter (Active Development)
Repo: `ROCm/aiter` | Last collected: 2026-12-28T18:16:42Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#10318](https://github.com/ROCm/aiter/pull/10318) | [Triton/Gluon] [Bugfix] quant: fix row strides and int32 row... | @johnodin99 | open | 2026-12-27 | 2026-12-28 |
| [#10220](https://github.com/ROCm/aiter/pull/10220) | [FlyDSL] [Bugfix] Keep one JIT kernel per GPU | @amd-yashagar | open | 2026-12-24 | 2026-12-28 |
| [#9846](https://github.com/ROCm/aiter/pull/9846) | [Triton/Gluon] [gfx1250] Gluon A8W8 blockscale GEMM: tuning ... | @Boss2002n | open | 2026-12-17 | 2026-12-28 |
| [#9380](https://github.com/ROCm/aiter/pull/9380) | [Triton/Gluon] [Perf] [gfx1250] Fuse decode histogram and st... | @akao-amd | open | 2026-12-07 | 2026-12-28 |
| [#8698](https://github.com/ROCm/aiter/pull/8698) | [Triton/Gluon] Dynamic per-token FP8 outputs for the DiT Ada... | @Shan2L | open | 2026-11-25 | 2026-12-28 |
| [#9643](https://github.com/ROCm/aiter/pull/9643) | [Triton/Gluon] [Bugfix] Keep the raw E8M0 254 scale from flu... | @DaiXindi-AMD | open | 2026-12-13 | 2026-12-28 |
| [#5897](https://github.com/ROCm/aiter/pull/5897) | [Triton/Gluon] gfx950 a16w16: compute-bound Gluon kernel sch... | @zhanglx13 | open | 2026-09-28 | 2026-12-28 |
| [#7345](https://github.com/ROCm/aiter/pull/7345) | [FlyDSL] perf(mega_moe): gfx1250 decode & prefill megakernel... | @GwilliamHu | open | 2026-11-02 | 2026-12-28 |
| [#10292](https://github.com/ROCm/aiter/pull/10292) | [Triton/Gluon] [FlyDSL] [Build] [gfx1250-strict] Route A0 ar... | @JiaoliangYu | open | 2026-12-25 | 2026-12-28 |
| [#8111](https://github.com/ROCm/aiter/pull/8111) | [Triton/Gluon] [gfx1250] Gluon a4w4 DP MoE: fused EP sort, o... | @Boss2002n | open | 2026-11-17 | 2026-12-28 |
| [#7088](https://github.com/ROCm/aiter/pull/7088) | [Triton/Gluon] [Perf] unified_attention: split KV by actual ... | @yuychang | open | 2026-10-28 | 2026-12-28 |
| [#7244](https://github.com/ROCm/aiter/pull/7244) | [Triton/Gluon] [Feature] unified_attention: support causal=F... | @yuychang | open | 2026-10-31 | 2026-12-28 |
| [#9879](https://github.com/ROCm/aiter/pull/9879) | [Triton/Gluon] [Perf] Tune gfx950 unified attention for head... | @samutamm | open | 2026-12-17 | 2026-12-28 |
| [#9848](https://github.com/ROCm/aiter/pull/9848) | [Triton/Gluon] [gfx1250] Gluon A8W8 blockscale GEMM: tuning ... | @Boss2002n | open | 2026-12-17 | 2026-12-28 |
| [#9847](https://github.com/ROCm/aiter/pull/9847) | [Triton/Gluon] [gfx1250] Gluon A8W8 blockscale GEMM: tuning ... | @Boss2002n | open | 2026-12-17 | 2026-12-28 |
| [#10194](https://github.com/ROCm/aiter/pull/10194) | [Triton/Gluon] QSA sparse paged GQA: gfx950 Gluon kernel | @mengfei-jiang | open | 2026-12-24 | 2026-12-28 |
| [#10336](https://github.com/ROCm/aiter/pull/10336) | [Triton/Gluon] [Bugfix] fused_qk_norm_rope_cached: read all ... | @johnodin99 | open | 2026-12-27 | 2026-12-28 |
| [#10324](https://github.com/ROCm/aiter/pull/10324) | [Triton/Gluon] [Perf] moe_gemm_a16w4: disable XCD swizzle wi... | @Nickeymaths | open | 2026-12-27 | 2026-12-28 |
| [#9977](https://github.com/ROCm/aiter/pull/9977) | [Triton/Gluon] FlashKDA: no NaN from fp16 overflow at a larg... | @whx-sjtu | open | 2026-12-19 | 2026-12-28 |
| [#9972](https://github.com/ROCm/aiter/pull/9972) | [Triton/Gluon] [Perf] Stop GDN and KDA l2norm row-count reco... | @eppaneamd | open | 2026-12-19 | 2026-12-28 |
| [#9975](https://github.com/ROCm/aiter/pull/9975) | [Triton/Gluon] [Feature] GDN decode: sigmoid gate, zeroed pa... | @eppaneamd | open | 2026-12-19 | 2026-12-28 |
| [#10294](https://github.com/ROCm/aiter/pull/10294) | [Triton/Gluon] [Perf] Avoid clearing the dense Dao-AI FA2 ou... | @klin-amd | open | 2026-12-25 | 2026-12-28 |
| [#10229](https://github.com/ROCm/aiter/pull/10229) | [Triton/Gluon] FA dao_ai: gfx1150 head-dim-aware backward ti... | @davidglogan | open | 2026-12-24 | 2026-12-28 |
| [#9706](https://github.com/ROCm/aiter/pull/9706) | [Triton/Gluon] [gfx1250] Gluon MXFP4 preshuffle GEMM: tuning... | @Boss2002n | open | 2026-12-14 | 2026-12-28 |
| [#9044](https://github.com/ROCm/aiter/pull/9044) | [Triton/Gluon] Reduce the tuning search space | @Boss2002n | open | 2026-12-02 | 2026-12-28 |
| [#7118](https://github.com/ROCm/aiter/pull/7118) | [Triton/Gluon] gfx1250 fused Q/K Gemma RMSNorm + MRoPE for Q... | @Boss2002n | open | 2026-10-28 | 2026-12-28 |
| [#7256](https://github.com/ROCm/aiter/pull/7256) | [Triton/Gluon] [CI] [gfx1250] fused_rmsnorm_add: row kernel,... | @Boss2002n | open | 2026-10-31 | 2026-12-28 |
| [#10069](https://github.com/ROCm/aiter/pull/10069) | [Triton/Gluon] Fuse QKV GEMM, RoPE and FP8 KV-cache write | @samutamm | open | 2026-12-21 | 2026-12-28 |
| [#10183](https://github.com/ROCm/aiter/pull/10183) | [Triton/Gluon] [Bugfix] Mask out-of-bounds weight scales in ... | @klin-amd | open | 2026-12-24 | 2026-12-28 |
| [#10202](https://github.com/ROCm/aiter/pull/10202) | [FlyDSL] fix(moe): refuse block_size_M in deterministic mode... | @amd-yashagar | open | 2026-12-24 | 2026-12-28 |
| [#7041](https://github.com/ROCm/aiter/pull/7041) | [Triton/Gluon] tuning_on_benchmarks | @Boss2002n | open | 2026-10-27 | 2026-12-28 |
| [#9789](https://github.com/ROCm/aiter/pull/9789) | [Triton/Gluon] Extend gemm_a16w8_blockscale with bias, per-c... | @kxyk99 | open | 2026-12-16 | 2026-12-28 |
| [#8124](https://github.com/ROCm/aiter/pull/8124) | [Triton/Gluon] [gfx1250] Gluon a8w4 MoE: warp layouts, TDM s... | @Boss2002n | open | 2026-11-17 | 2026-12-28 |
| [#10390](https://github.com/ROCm/aiter/pull/10390) | [Feature] Add direct FP32 FlyDSL Conv3d for gfx1151 | @klin-amd | draft | 2026-12-28 | 2026-12-28 |
| [#9781](https://github.com/ROCm/aiter/pull/9781) | [Triton/Gluon] [Config] [gfx1250] Gluon MXFP8 preshuffle GEM... | @Boss2002n | open | 2026-12-15 | 2026-12-28 |
| [#9876](https://github.com/ROCm/aiter/pull/9876) | [Triton/Gluon] [gfx1250] Gluon BF16 GEMM: tuning keys (tuner... | @Boss2002n | open | 2026-12-17 | 2026-12-28 |
| [#9708](https://github.com/ROCm/aiter/pull/9708) | [Triton/Gluon] [gfx1250] Gluon MXFP4 preshuffle GEMM: tuning... | @Boss2002n | open | 2026-12-14 | 2026-12-28 |
| [#9782](https://github.com/ROCm/aiter/pull/9782) | [Triton/Gluon] [gfx1250] Gluon MXFP8 preshuffle GEMM: tuning... | @Boss2002n | open | 2026-12-15 | 2026-12-28 |
| [#6810](https://github.com/ROCm/aiter/pull/6810) | [FlyDSL] FlyDSL FCA | @Boss2002n | open | 2026-10-21 | 2026-12-28 |
| [#9874](https://github.com/ROCm/aiter/pull/9874) | [Triton/Gluon] [gfx1250] Gluon BF16 GEMM: tuning keys (kerne... | @Boss2002n | open | 2026-12-17 | 2026-12-28 |
| [#9783](https://github.com/ROCm/aiter/pull/9783) | [Triton/Gluon] [gfx1250] Gluon MXFP8 preshuffle GEMM: tuning... | @Boss2002n | open | 2026-12-15 | 2026-12-28 |
| [#9997](https://github.com/ROCm/aiter/pull/9997) | [ASM] MHA v4: hd128 objects with 64-bit batch and head offse... | @jcaraban | open | 2026-12-20 | 2026-12-28 |
| [#9875](https://github.com/ROCm/aiter/pull/9875) | [Triton/Gluon] [Config] [gfx1250] Gluon BF16 GEMM: tuning ke... | @Boss2002n | open | 2026-12-17 | 2026-12-28 |
| [#9707](https://github.com/ROCm/aiter/pull/9707) | [Triton/Gluon] [Config] [gfx1250] Gluon MXFP4 preshuffle GEM... | @Boss2002n | open | 2026-12-14 | 2026-12-28 |
| [#9714](https://github.com/ROCm/aiter/pull/9714) | MHA v4: gfx942 constants for the causal kv_splits="auto" mod... | @jcaraban | open | 2026-12-14 | 2026-12-28 |
| [#10339](https://github.com/ROCm/aiter/pull/10339) | [FlyDSL] [CI] [JIT] [Feature] Fuse local MXFP8 shared expert... | @yadaish | open | 2026-12-27 | 2026-12-28 |
| [#7355](https://github.com/ROCm/aiter/pull/7355) | [FlyDSL] [CI] [Bugfix] MoE sorting: allocate the multiphase ... | @yelkhamra | open | 2026-11-02 | 2026-12-28 |
| [#10109](https://github.com/ROCm/aiter/pull/10109) | [Config] [Perf] Add gfx942 a8w8_bpreshuffle CK/CKTile tuning... | @akii96 | draft | 2026-12-22 | 2026-12-28 |
| [#7681](https://github.com/ROCm/aiter/pull/7681) | [Triton/Gluon] mla_sparse_prefill: triton backend on gfx950,... | @eppaneamd | open | 2026-11-09 | 2026-12-28 |
| [#10055](https://github.com/ROCm/aiter/pull/10055) | [FlyDSL] [CI] MegaMoE Gfx942 Fp8: EP 2 / 4 / 8 Qwen3 / Qwen3... | @IzacharyI | open | 2026-12-21 | 2026-12-28 |
| [#9445](https://github.com/ROCm/aiter/pull/9445) | [Config] Tune Qwen3.5 & Qwen3.8 FP8 PTPC GEMMs on MI308X | @sammysun0711 | open | 2026-12-08 | 2026-12-28 |
| [#10276](https://github.com/ROCm/aiter/pull/10276) | [CI] [JIT] ci: use sccache for HIP prebuild compiles | @gyohuangxin | open | 2026-12-25 | 2026-12-28 |
| [#10385](https://github.com/ROCm/aiter/pull/10385) | [FlyDSL] [Feature] Prepare MXFP4 experts for FlyDSL W4A8 MoE... | @guoeho | open | 2026-12-28 | 2026-12-28 |
| [#10389](https://github.com/ROCm/aiter/pull/10389) | [FlyDSL] [gfx1250] [MoE] [Feature] Read and write IOD-placed... | @JiaoliangYu | open | 2026-12-28 | 2026-12-28 |
| [#10383](https://github.com/ROCm/aiter/pull/10383) | [HIP] [ASM] [Perf] Add opt-in KV locality for gfx1250 FP8 pa... | @fangche123 | open | 2026-12-28 | 2026-12-28 |
| [#9470](https://github.com/ROCm/aiter/pull/9470) | [CI] Run MI300 GPU jobs as container jobs | @amdfaa | open | 2026-12-08 | 2026-12-28 |
| [#10387](https://github.com/ROCm/aiter/pull/10387) | [MoE] [Bugfix] Keep calls with another block_size_M off FlyD... | @amd-bishwoadhikari | open | 2026-12-28 | 2026-12-28 |
| [#10388](https://github.com/ROCm/aiter/pull/10388) | [Config] [Perf] Qwen3.8-27B FP8 block-scale GEMMs on MI308X ... | @itikhono | open | 2026-12-28 | 2026-12-28 |
| [#9930](https://github.com/ROCm/aiter/pull/9930) | [Config] [Perf] Add gfx950 MXFP4 prefill fMoE rows for Qwen4... | @amd-bishwoadhikari | open | 2026-12-18 | 2026-12-28 |
| [#10176](https://github.com/ROCm/aiter/pull/10176) | [ASM] [Bugfix] Honor the strides of topk_ids, topk_weight an... | @amd-yashagar | open | 2026-12-23 | 2026-12-28 |
| [#10386](https://github.com/ROCm/aiter/pull/10386) | [HIP] [gfx950] [Bugfix] MLA prefill RoPE: keep the sin produ... | @yzhou103 | open | 2026-12-28 | 2026-12-28 |
| [#10199](https://github.com/ROCm/aiter/pull/10199) | [FlyDSL] [HIP] [ASM] [gfx1250] DeepSeek-V4.1 TP4/DEP4 persis... | @Wanzizhu | open | 2026-12-24 | 2026-12-28 |
| [#8411](https://github.com/ROCm/aiter/pull/8411) | [FlyDSL] [JIT] [MoE] [Perf] gfx942: skip a padded BF16 inter... | @frida-andersson | open | 2026-11-20 | 2026-12-28 |
| [#10384](https://github.com/ROCm/aiter/pull/10384) | [FlyDSL] [HIP] [gfx1250] MiniMax-M3.1 decode launch kernels ... | @nsusanto | draft | 2026-12-28 | 2026-12-28 |
| [#9712](https://github.com/ROCm/aiter/pull/9712) | FlyDSL unified attention: FP8 extend kernel for Muse prefill... | @johannes-graner | draft | 2026-12-14 | 2026-12-28 |
| [#9717](https://github.com/ROCm/aiter/pull/9717) | [Config] [Perf] Add gfx950 128-CU MXFP4 fused-MoE rows for G... | @frida-andersson | open | 2026-12-14 | 2026-12-28 |
| [#9711](https://github.com/ROCm/aiter/pull/9711) | [Perf] Add swiglu_limit=10 fused-MoE rows for DeepSeek-V4.1-... | @frida-andersson | open | 2026-12-14 | 2026-12-28 |
| [#10313](https://github.com/ROCm/aiter/pull/10313) | [HIP] [Bugfix] Fix RMSNorm for strided and size-1-axis views | @johnodin99 | open | 2026-12-26 | 2026-12-28 |
| [#9654](https://github.com/ROCm/aiter/pull/9654) | [ASM] MHA v4: causal and block-causal BF16 hd256 on BSHD (gf... | @jcaraban | open | 2026-12-13 | 2026-12-28 |
| [#9532](https://github.com/ROCm/aiter/pull/9532) | [Triton/Gluon] [Config] [Perf] gfx1250 Gluon a4w4 MoE: tuned... | @nsusanto | open | 2026-12-09 | 2026-12-28 |
| [#10166](https://github.com/ROCm/aiter/pull/10166) | [ASM] MHA v4: hd128 FP8, INT8/FP8 and MXFP8 objects scale P ... | @jcaraban | open | 2026-12-23 | 2026-12-28 |
| [#7658](https://github.com/ROCm/aiter/pull/7658) | [FlyDSL] [Bugfix] Reject gate/up-interleaved w1 on the a16w4... | @amd-mvarjoka | open | 2026-11-09 | 2026-12-28 |
| [#9735](https://github.com/ROCm/aiter/pull/9735) | [Triton/Gluon] [Feature] Add FP8-compressed all-reduce + res... | @amgddm | open | 2026-12-15 | 2026-12-28 |
| [#10381](https://github.com/ROCm/aiter/pull/10381) | [FlyDSL] Opt-in A4W4 decode GEMM for M 1-64 on gfx950 | @eppaneamd | draft | 2026-12-28 | 2026-12-28 |
| [#10363](https://github.com/ROCm/aiter/pull/10363) | [FlyDSL] [gfx942] GDN prefill front: contiguous 8-head workg... | @yicyang | open | 2026-12-28 | 2026-12-28 |
| [#6912](https://github.com/ROCm/aiter/pull/6912) | [Triton/Gluon] [Bugfix] KDA: keep empty sequences in the chu... | @eppaneamd | open | 2026-10-25 | 2026-12-28 |
| [#10004](https://github.com/ROCm/aiter/pull/10004) | [ASM] [Bugfix] Order LDS reuse and pending loads in the gfx9... | @jgong5 | open | 2026-12-20 | 2026-12-28 |
| [#10323](https://github.com/ROCm/aiter/pull/10323) | [Build] [CI] Pin FlyDSL to 0.6.1 | @coderfeli | open | 2026-12-27 | 2026-12-28 |
| [#10377](https://github.com/ROCm/aiter/pull/10377) | [ASM] [Bugfix] gfx950 MLA a16w16 qh64 qseqlen1: barrier befo... | @jgong5 | open | 2026-12-28 | 2026-12-28 |
| [#7556](https://github.com/ROCm/aiter/pull/7556) | [FlyDSL] [CI] [QSA] Sparse prefill attention on gfx950: unio... | @eppaneamd | open | 2026-11-06 | 2026-12-28 |
| [#9284](https://github.com/ROCm/aiter/pull/9284) | [ASM] [Bugfix] Wait for the LDS reads before the dq stores i... | @jgong5 | open | 2026-12-05 | 2026-12-28 |
| [#10380](https://github.com/ROCm/aiter/pull/10380) | [JIT] [Build] Build each module for the GPU_ARCHS it support... | @zhaoyuWORK-777 | draft | 2026-12-28 | 2026-12-28 |
| [#10379](https://github.com/ROCm/aiter/pull/10379) | [Feature] Support FP16 and BF16 normalized outputs with an F... | @klin-amd | draft | 2026-12-28 | 2026-12-28 |
| [#10356](https://github.com/ROCm/aiter/pull/10356) | [Perf] Tune fused indexed gated residual normalization by M ... | @klin-amd | draft | 2026-12-28 | 2026-12-28 |
| [#7680](https://github.com/ROCm/aiter/pull/7680) | [Triton/Gluon] [Perf] mla_gluon: single-pass prefill regime ... | @eppaneamd | open | 2026-11-09 | 2026-12-28 |
| [#7721](https://github.com/ROCm/aiter/pull/7721) | [CK] [Bugfix] MoE tuner: skip v2 stage-1 k_wave splits that ... | @eppaneamd | open | 2026-11-10 | 2026-12-28 |
| [#10334](https://github.com/ROCm/aiter/pull/10334) | [CI] [JIT] [Bugfix] MLA sparse prefill: attn_sink=None gave ... | @eppaneamd | open | 2026-12-27 | 2026-12-28 |
| [#10368](https://github.com/ROCm/aiter/pull/10368) | [JIT] [Bugfix] Pass all GPU_ARCHS to the CK FMHA generator | @zhaoyuWORK-777 | draft | 2026-12-28 | 2026-12-28 |
| [#10264](https://github.com/ROCm/aiter/pull/10264) | MLA stage2: guard -inf LSE splits against NaN in stage2_asm ... | @zabr1314 | open | 2026-12-25 | 2026-12-28 |
| [#10299](https://github.com/ROCm/aiter/pull/10299) | [HIP] [Bugfix] Wait for emulated LDS stores in s_wait_all_lo... | @johnodin99 | open | 2026-12-26 | 2026-12-28 |
| [#10114](https://github.com/ROCm/aiter/pull/10114) | [CK] Enable deterministic FP8 blockscale split-K reduction o... | @Chi-Chu319 | draft | 2026-12-22 | 2026-12-28 |
| [#10104](https://github.com/ROCm/aiter/pull/10104) | [ASM] [Bugfix] gfx950 MLA a8w8 qh16 qseqlen4 ps: wait for th... | @jgong5 | open | 2026-12-22 | 2026-12-28 |
| [#10308](https://github.com/ROCm/aiter/pull/10308) | [ASM] [CI] [Bugfix] MLA decode: fix the gfx950 fp8 gqa16 qle... | @jgong5 | open | 2026-12-26 | 2026-12-28 |
| [#10378](https://github.com/ROCm/aiter/pull/10378) | [FlyDSL] gfx1250 MegaMoE stage 1: decode knobs and early row... | @qichu-yun | draft | 2026-12-28 | 2026-12-28 |
| [#10328](https://github.com/ROCm/aiter/pull/10328) | [Bugfix] Reject FP8 output on GPUs without hardware FP8 conv... | @johnodin99 | open | 2026-12-27 | 2026-12-28 |
| [#9477](https://github.com/ROCm/aiter/pull/9477) | [ASM] [Bugfix] gfx950 MLA a8w8 qh16 qseqlen1 msk0, msk0_ps a... | @jgong5 | open | 2026-12-08 | 2026-12-28 |
| [#10374](https://github.com/ROCm/aiter/pull/10374) | [CI] Limit standard test iterations outside nightly | @gyohuangxin | open | 2026-12-28 | 2026-12-28 |
| [#10376](https://github.com/ROCm/aiter/pull/10376) | [Config] [Perf] Add gfx942 BF16 GEMM rows for Qwen4-35B-A3B ... | @jin-amd | open | 2026-12-28 | 2026-12-28 |
| [#7471](https://github.com/ROCm/aiter/pull/7471) | [Triton/Gluon] fp8_mqa_logits: add a deterministic option | @aarnetalman | open | 2026-11-04 | 2026-12-28 |
| [#8501](https://github.com/ROCm/aiter/pull/8501) | [OPUS] [HIP] Add gfx950 bf16 grouped gemm (m_grouped / k_gro... | @Fyzyukk | open | 2026-11-23 | 2026-12-28 |
| [#9730](https://github.com/ROCm/aiter/pull/9730) | [FlyDSL] [CI] [QSA] Gate the FlyDSL scorer on the kernel's o... | @zovonoir | open | 2026-12-15 | 2026-12-28 |
| [#10078](https://github.com/ROCm/aiter/pull/10078) | [HIP] [Bugfix] Clamp the GroupNorm one-pass variance so cons... | @zufayu | open | 2026-12-22 | 2026-12-28 |
| [#10298](https://github.com/ROCm/aiter/pull/10298) | [OPUS] [Bugfix] Fix gfx11/gfx120x s_waitcnt bit layout in op... | @johnodin99 | open | 2026-12-26 | 2026-12-28 |
| [#10231](https://github.com/ROCm/aiter/pull/10231) | [OPUS] [Bugfix] Detect gfx11 without the CK headers in buffe... | @johnodin99 | open | 2026-12-24 | 2026-12-28 |
| [#9390](https://github.com/ROCm/aiter/pull/9390) | [FlyDSL] [CI] [Perf] Kimi MXMOE stage 1: 1-rcp SiTUv2 and op... | @yuychang | open | 2026-12-07 | 2026-12-28 |
| [#9939](https://github.com/ROCm/aiter/pull/9939) | [FlyDSL] [gfx1250] Introduce single-copy IOD-aware weight pl... | @Zzz9990 | open | 2026-12-18 | 2026-12-28 |
| [#9339](https://github.com/ROCm/aiter/pull/9339) | [FlyDSL] [CI] [Perf] gfx1250 grouped MoE with FP8 activation... | @xiaohuguo2023 | open | 2026-12-06 | 2026-12-28 |
| [#10016](https://github.com/ROCm/aiter/pull/10016) | [FlyDSL] [CI] [Test] Run standard operator correctness once ... | @fsx950223 | open | 2026-12-21 | 2026-12-28 |
| [#10063](https://github.com/ROCm/aiter/pull/10063) | [FlyDSL] [Feature] Enable band-stream HGEMM for merged Kimi-... | @yuychang | open | 2026-12-21 | 2026-12-28 |
| [#9597](https://github.com/ROCm/aiter/pull/9597) | [HIP] [JIT] [Perf] Two-rank quantized reduce-scatter with an... | @radwivedula | open | 2026-12-11 | 2026-12-28 |
| [#10366](https://github.com/ROCm/aiter/pull/10366) | [FlyDSL] [Perf] MegaMoEV2: tune EP8 Kimi-K3.1 on gfx950 | @Yaowu-Xiong | open | 2026-12-28 | 2026-12-28 |
| [#10373](https://github.com/ROCm/aiter/pull/10373) | [Config] [Perf] Add gfx942 decode rows for the Qwen3.5/3.6/4... | @jin-amd | open | 2026-12-28 | 2026-12-28 |
| [#10372](https://github.com/ROCm/aiter/pull/10372) | [CI] pr-self-review: read every page of check runs; a skippe... | @zufayu | open | 2026-12-28 | 2026-12-28 |
| [#8424](https://github.com/ROCm/aiter/pull/8424) | [Triton] [Bugfix] unified_attention: avoid dividing by zero ... | @yuychang | draft | 2026-11-21 | 2026-12-28 |
| [#8058](https://github.com/ROCm/aiter/pull/8058) | [FlyDSL] [gfx1250] mx32 GEMM: the _pl K loop also runs at ti... | @yhl-amd | open | 2026-11-16 | 2026-12-28 |
| [#8950](https://github.com/ROCm/aiter/pull/8950) | [HIP] [OPUS] [Kernels] Fix clang<20 BF16 value conversions a... | @vpremseth23 | open | 2026-11-30 | 2026-12-28 |
| [#10367](https://github.com/ROCm/aiter/pull/10367) | [Triton/Gluon] [Perf] Speed up gfx1151 gemm_a16w16_gated wit... | @klin-amd | draft | 2026-12-28 | 2026-12-28 |
| [#9397](https://github.com/ROCm/aiter/pull/9397) | [Triton/Gluon] MHA v4 Sol-Attn: route and pool pre-quantized... | @ksikiric | open | 2026-12-07 | 2026-12-28 |
| [#8732](https://github.com/ROCm/aiter/pull/8732) | [FlyDSL] [Feature] Add gfx11 varlen attention and fused QKV ... | @klin-amd | open | 2026-11-26 | 2026-12-28 |
| [#10337](https://github.com/ROCm/aiter/pull/10337) | [ASM] [HIP] [Bugfix] Launch the gfx942 emsort fmoe kernel on... | @eppaneamd | open | 2026-12-27 | 2026-12-28 |
| [#9823](https://github.com/ROCm/aiter/pull/9823) | [Triton/Gluon] Add gfx1250-strict packed FP8 sparse MLA fall... | @jamesETsmith | open | 2026-12-16 | 2026-12-28 |
| [#9929](https://github.com/ROCm/aiter/pull/9929) | [FlyDSL] [Perf] gfx1250: fuse a gelu_tanh epilogue into the ... | @yichiche | open | 2026-12-18 | 2026-12-28 |
| [#10192](https://github.com/ROCm/aiter/pull/10192) | [FlyDSL] Fused GDN verify on ReplaySSM records | @yicyang | open | 2026-12-24 | 2026-12-28 |
| [#10365](https://github.com/ROCm/aiter/pull/10365) | [HIP] Fix H64 single-tile decode correctness and optimize MF... | @yzhou103 | open | 2026-12-28 | 2026-12-28 |
| [#10370](https://github.com/ROCm/aiter/pull/10370) | [OPUS] [Bugfix] Fix wrong GEMM output from a store data haza... | @WhatGhost | open | 2026-12-28 | 2026-12-28 |
| [#9773](https://github.com/ROCm/aiter/pull/9773) | [HIP] [Feature] Lamport one-shot all-reduce of fp16/bf16 inp... | @eppaneamd | open | 2026-12-15 | 2026-12-28 |
| [#9383](https://github.com/ROCm/aiter/pull/9383) | perf(moe): skip gfx942 block-scale stage-1 split-K above one... | @tc3oliver | open | 2026-12-07 | 2026-12-28 |
| [#9447](https://github.com/ROCm/aiter/pull/9447) | [FlyDSL] [Feature] Add a standalone gfx1201 Sage attention f... | @klin-amd | open | 2026-12-08 | 2026-12-28 |
| [#10179](https://github.com/ROCm/aiter/pull/10179) | [Bugfix] [MoE] fused_moe: refuse a block_size_M the a8w4 Fly... | @Arist12 | open | 2026-12-23 | 2026-12-28 |
| [#8953](https://github.com/ROCm/aiter/pull/8953) | [Config] [Perf] [AMD] Add Gemma 4 26B padded BF16 CK MoE tun... | @vpremseth23 | open | 2026-11-30 | 2026-12-28 |
| [#6016](https://github.com/ROCm/aiter/pull/6016) | [CK] [CI] [Bugfix] Align FMoE tuning token buckets with runt... | @yuzhouo7 | open | 2026-09-30 | 2026-12-28 |
| [#7821](https://github.com/ROCm/aiter/pull/7821) | [Triton/Gluon] [HIP] [OPUS] FP8 DMA deepseek prefill | @Chi-Chu319 | open | 2026-11-11 | 2026-12-28 |
| [#10360](https://github.com/ROCm/aiter/pull/10360) | Complete the gfx950 tuned GEMM device fixture | @zufayu | open | 2026-12-28 | 2026-12-28 |
| [#10304](https://github.com/ROCm/aiter/pull/10304) | [Triton/Gluon] Add fused_gemm_lowrank_add for LoRA deltas | @xysheng-AMD | open | 2026-12-26 | 2026-12-28 |
| [#9947](https://github.com/ROCm/aiter/pull/9947) | [FlyDSL] [Perf] [gfx1250] Add 192x256 compute profiles, GL2 ... | @aoli26 | open | 2026-12-18 | 2026-12-28 |
| [#10361](https://github.com/ROCm/aiter/pull/10361) | [FlyDSL] [Perf] gfx942 a8w4 gemm1: decode MXFP4 through a ne... | @MHYangAMD | open | 2026-12-28 | 2026-12-28 |
| [#7743](https://github.com/ROCm/aiter/pull/7743) | [Triton/Gluon] [Config] [Perf] [gfx1250] unified attention 3... | @akao-amd | open | 2026-11-10 | 2026-12-28 |
| [#8883](https://github.com/ROCm/aiter/pull/8883) | [Triton/Gluon] [Perf] [gfx1250] unified attention: two-KV-he... | @akao-amd | open | 2026-11-28 | 2026-12-28 |
| [#7024](https://github.com/ROCm/aiter/pull/7024) | [FlyDSL] [Feature] mega_moe_tp: Make the cross-rank wait tim... | @eppaneamd | open | 2026-10-27 | 2026-12-28 |
| [#9776](https://github.com/ROCm/aiter/pull/9776) | [CK] [MoE] [Bugfix] FP8 block-scale split-K stage 1: sum the... | @eppaneamd | open | 2026-12-15 | 2026-12-28 |
| [#7720](https://github.com/ROCm/aiter/pull/7720) | [JIT] [Bugfix] Config merge: catch live duplicates that diff... | @eppaneamd | open | 2026-11-10 | 2026-12-28 |
| [#6920](https://github.com/ROCm/aiter/pull/6920) | [HIP] [Bugfix] Fix LDS races in HIP chunk_gated_delta_rule_f... | @eppaneamd | open | 2026-10-25 | 2026-12-28 |
| [#10271](https://github.com/ROCm/aiter/pull/10271) | [Perf] gfx1250 MegaMoE EP4: batch hot-expert slots, share sc... | @XingerZhu | draft | 2026-12-25 | 2026-12-28 |
| [#10358](https://github.com/ROCm/aiter/pull/10358) | [HIP] chunk_gated_delta_rule_fwd_h: Repeatability test at 48... | @yueliu14 | open | 2026-12-28 | 2026-12-28 |
| [#7148](https://github.com/ROCm/aiter/pull/7148) | [JIT] fix(jit): treat a zombie lock holder as dead in FileBa... | @Woody-Hu | open | 2026-10-29 | 2026-12-28 |
| [#8835](https://github.com/ROCm/aiter/pull/8835) | [FlyDSL] [Kernel] Add gfx1151 FlyDSL dense MXFP4 W4A16 GEMM | @big-yellow-duck | open | 2026-11-27 | 2026-12-28 |
| [#10326](https://github.com/ROCm/aiter/pull/10326) | [Triton/Gluon] dd rel_bias calculation to unified attention ... | @rahulbatra85 | draft | 2026-12-27 | 2026-12-28 |
| [#8120](https://github.com/ROCm/aiter/pull/8120) | [Triton/Gluon] [Perf] GDN prefill: Do not specialize kernels... | @eppaneamd | draft | 2026-11-17 | 2026-12-28 |
| [#8959](https://github.com/ROCm/aiter/pull/8959) | [ASM] [Feature] MHA v4: low-rank pooled value tilt on the gf... | @nsakkine | open | 2026-11-30 | 2026-12-28 |
| [#5268](https://github.com/ROCm/aiter/pull/5268) | feat(tune): record untuned shapes for every GEMM family, not... | @ThomasNing | open | 2026-09-03 | 2026-12-28 |
| [#7668](https://github.com/ROCm/aiter/pull/7668) | [FlyDSL] [gfx1250] mx32 GEMM: software-pipelined K loop, sel... | @yhl-amd | open | 2026-11-09 | 2026-12-28 |
| [#10160](https://github.com/ROCm/aiter/pull/10160) | [ASM] [HIP] Optimize gfx1250 MLA v4.1 A8W4 with split-specif... | @tingchen988 | open | 2026-12-23 | 2026-12-28 |
| [#9844](https://github.com/ROCm/aiter/pull/9844) | [Triton/Gluon] : Add rel_bias calculation to unified attenti... | @rahulbatra85 | open | 2026-12-17 | 2026-12-28 |
| [#9509](https://github.com/ROCm/aiter/pull/9509) | [HIP] [gfx1250] comms: CU and SDMA all-to-all for the DP lm_... | @TennyWang1223 | open | 2026-12-09 | 2026-12-28 |
| [#10348](https://github.com/ROCm/aiter/pull/10348) | [Triton/Gluon] [Config] Add gfx1201 gemm_a8w8_per_token_scal... | @haojin2 | open | 2026-12-27 | 2026-12-28 |
| [#10341](https://github.com/ROCm/aiter/pull/10341) | Add gfx1201 defaults for fused indexed gated residual AdaLN | @klin-amd | open | 2026-12-27 | 2026-12-28 |
| [#10349](https://github.com/ROCm/aiter/pull/10349) | [Triton/Gluon] [Config] Add gfx1201 batched_gemm_a8w8 config | @haojin2 | open | 2026-12-28 | 2026-12-28 |
| [#10279](https://github.com/ROCm/aiter/pull/10279) | [Triton/Gluon] [gfx950] FlashKDA copier-wave walk: pair ever... | @whx-sjtu | open | 2026-12-25 | 2026-12-28 |
| [#10303](https://github.com/ROCm/aiter/pull/10303) | [Triton/Gluon] mhc_pre_dsv4, mhc_post_dsv4: add backward ker... | @xysheng-AMD | open | 2026-12-26 | 2026-12-28 |
| [#10193](https://github.com/ROCm/aiter/pull/10193) | [FlyDSL] gfx942 a16w4: decode MXFP4 weights through bf16 byt... | @MHYangAMD | open | 2026-12-24 | 2026-12-28 |
| [#9213](https://github.com/ROCm/aiter/pull/9213) | [HIP] [Perf] Tune the HIP BF16 prefill RMSNorm on gfx1250 | @junhaha666 | open | 2026-12-04 | 2026-12-28 |
| [#10325](https://github.com/ROCm/aiter/pull/10325) | [Triton/Gluon] [Test] unified_attention: pass num_queries_pe... | @akao-amd | open | 2026-12-27 | 2026-12-28 |
| [#10309](https://github.com/ROCm/aiter/pull/10309) | [ASM] [Perf] Add paged_attn_decode and paged_attn_decode_lon... | @kevinwang-gfx9 | open | 2026-12-26 | 2026-12-28 |
| [#10351](https://github.com/ROCm/aiter/pull/10351) | [FlyDSL] [QSA] Expose sparse-prefill head-shape capability q... | @zovonoir | open | 2026-12-28 | 2026-12-28 |
| [#7736](https://github.com/ROCm/aiter/pull/7736) | [JIT] [Bugfix] Exclude FP8 kernels from BF16 varlen attentio... | @lauri9 | open | 2026-11-10 | 2026-12-28 |
| [#7876](https://github.com/ROCm/aiter/pull/7876) | [HIP] [Perf] Wave-per-head MLA reduce for wave32 (gfx1250) d... | @gbyu-amd | open | 2026-11-12 | 2026-12-28 |
| [#8756](https://github.com/ROCm/aiter/pull/8756) | [FlyDSL] Block-FP8 MoE ping-pong kernels as a fused_moe back... | @hellozhuo-amd | open | 2026-11-26 | 2026-12-28 |
| [#9141](https://github.com/ROCm/aiter/pull/9141) | [FlyDSL] [CI] [Bugfix] MoE stage 1: fix wrong output for hid... | @msaffari-amd | open | 2026-12-03 | 2026-12-28 |
| [#9562](https://github.com/ROCm/aiter/pull/9562) | [Config] Kimi-K3.1 gfx950: FlyDSL BF16 GEMM rows for decode ... | @whx-sjtu | open | 2026-12-10 | 2026-12-28 |
| [#9570](https://github.com/ROCm/aiter/pull/9570) | [Triton/Gluon] unified_attention: use the 3D split-KV kernel... | @azaidy | open | 2026-12-10 | 2026-12-28 |
| [#7996](https://github.com/ROCm/aiter/pull/7996) | [FlyDSL] Causal conv1d prefill: accept strided one-element i... | @eppaneamd | open | 2026-11-15 | 2026-12-28 |
| [#10111](https://github.com/ROCm/aiter/pull/10111) | [FlyDSL] [CI] [Bugfix] Collectives: fix hangs when ranks' op... | @eppaneamd | open | 2026-12-22 | 2026-12-28 |
| [#10115](https://github.com/ROCm/aiter/pull/10115) | [FlyDSL] [Bugfix] KFD readers: skip the files a container ca... | @eppaneamd | open | 2026-12-22 | 2026-12-28 |
| [#10321](https://github.com/ROCm/aiter/pull/10321) | [ASM] [Perf] Add gemm_a16w16_large_nk: BF16 linear layers wi... | @kevinwang-gfx9 | open | 2026-12-27 | 2026-12-28 |
| [#10322](https://github.com/ROCm/aiter/pull/10322) | [ASM] [Perf] Add mla_decode_96h: decode of Kimi-K3's 96-head... | @kevinwang-gfx9 | open | 2026-12-27 | 2026-12-28 |
| [#10329](https://github.com/ROCm/aiter/pull/10329) | [CI] [MoE] moev2 checks: compute the legacy reference live, ... | @coderfeli | open | 2026-12-27 | 2026-12-28 |
| [#10330](https://github.com/ROCm/aiter/pull/10330) | [ASM] [Perf] Add gfx942 MoE kernels for DeepSeek-V4.1-Flash:... | @kevinwang-gfx9 | open | 2026-12-27 | 2026-12-28 |
| [#10332](https://github.com/ROCm/aiter/pull/10332) | [ASM] [Perf] Add gemm_mid_m: linear layers with 5 to 64 rows... | @kevinwang-gfx9 | open | 2026-12-27 | 2026-12-28 |
| [#10338](https://github.com/ROCm/aiter/pull/10338) | [FlyDSL] [CK] [Perf] Move gfx950 per-token FP8 MoE off CK fo... | @Bernard-Liu | open | 2026-12-27 | 2026-12-28 |
| [#10173](https://github.com/ROCm/aiter/pull/10173) | [Triton/Gluon] chunk_kda: prefill checkpoint in the gfx1250 ... | @lucas-santos-amd | open | 2026-12-23 | 2026-12-28 |
| [#10291](https://github.com/ROCm/aiter/pull/10291) | [FlyDSL] [Feature] Add pre_act_hook to flydsl_moe_stage1 and... | @xysheng-AMD | open | 2026-12-25 | 2026-12-28 |
| [#10300](https://github.com/ROCm/aiter/pull/10300) | [CI] [Bugfix] MLA decode: merge only the splits gfx950 fp8 g... | @jgong5 | open | 2026-12-26 | 2026-12-28 |
| [#10302](https://github.com/ROCm/aiter/pull/10302) | [Triton/Gluon] sparse_mla_dsv4_train: run the backward in qu... | @xysheng-AMD | open | 2026-12-26 | 2026-12-28 |
| [#10305](https://github.com/ROCm/aiter/pull/10305) | [Triton/Gluon] Add moe_lora_expand and moe_lora_shrink for r... | @xysheng-AMD | open | 2026-12-26 | 2026-12-28 |
| [#10307](https://github.com/ROCm/aiter/pull/10307) | [ASM] [Perf] gemm_a16w16_decode: packed-weight kernels for 1... | @kevinwang-gfx9 | open | 2026-12-26 | 2026-12-28 |
| [#10314](https://github.com/ROCm/aiter/pull/10314) | [ASM] [Perf] Add paged_mqa_topk: the decode index of sparse ... | @kevinwang-gfx9 | open | 2026-12-26 | 2026-12-28 |
| [#10316](https://github.com/ROCm/aiter/pull/10316) | [FlyDSL] [HIP] Split K in the A6W6 GEMM where the output is ... | @jcaraban | open | 2026-12-26 | 2026-12-28 |
| [#10222](https://github.com/ROCm/aiter/pull/10222) | [ASM] Add fused_gdn_decode: one-launch Gated DeltaNet decode... | @kevinwang-gfx9 | open | 2026-12-24 | 2026-12-28 |
| [#10224](https://github.com/ROCm/aiter/pull/10224) | [ASM] Add gemm_a8w8_small_m: FP8 linear layers with 1 to 16 ... | @kevinwang-gfx9 | open | 2026-12-24 | 2026-12-28 |
| [#10340](https://github.com/ROCm/aiter/pull/10340) | [Triton/Gluon] [Feature] Support RMSNorm in fused indexed ga... | @klin-amd | draft | 2026-12-27 | 2026-12-28 |
| [#10347](https://github.com/ROCm/aiter/pull/10347) | [ASM] [Bugfix] Add the missing amax barrier in ten gfx950 bf... | @jgong5 | open | 2026-12-27 | 2026-12-27 |
| [#10346](https://github.com/ROCm/aiter/pull/10346) | [ASM] [Bugfix] Wait for all LDS reads before the barrier in ... | @jgong5 | open | 2026-12-27 | 2026-12-27 |
| [#10345](https://github.com/ROCm/aiter/pull/10345) | [ASM] [Bugfix] gfx950 MLA a8w8 qh16 qseqlen1 ps: barriers be... | @jgong5 | open | 2026-12-27 | 2026-12-27 |
| [#10074](https://github.com/ROCm/aiter/pull/10074) | [HIP] MHA v4 FP8: choose Q's scale so the folded QK factor i... | @jcaraban | open | 2026-12-21 | 2026-12-27 |
| [#5868](https://github.com/ROCm/aiter/pull/5868) | [Triton/Gluon] unified_attention 2D: optional block skipping... | @amd-sonsingh | open | 2026-09-26 | 2026-12-27 |
| [#10344](https://github.com/ROCm/aiter/pull/10344) | [Feature] Support LayerScale with FP32 residuals in fused ga... | @klin-amd | draft | 2026-12-27 | 2026-12-27 |
| [#10343](https://github.com/ROCm/aiter/pull/10343) | [Perf] gfx942 a16w4 MoE: MI325X table rows for N=4096,K=8192... | @phambinhfin | draft | 2026-12-27 | 2026-12-27 |
| [#10266](https://github.com/ROCm/aiter/pull/10266) | [Triton/Gluon] FlashKDA: factor identity out of A_seg in Tri... | @zabr1314 | open | 2026-12-25 | 2026-12-27 |
| [#9994](https://github.com/ROCm/aiter/pull/9994) | [HIP] gemm_a16w16: write out at its row stride (out may be a... | @whx-sjtu | open | 2026-12-20 | 2026-12-27 |
| [#8763](https://github.com/ROCm/aiter/pull/8763) | [CI] Kimi-K3.1: MoE prefill tuned-row tier per shape, row-st... | @whx-sjtu | open | 2026-11-26 | 2026-12-27 |
| [#8408](https://github.com/ROCm/aiter/pull/8408) | [CK] [Bugfix] gemm_moe_tune: give FLAT asm candidates fused_... | @eppaneamd | draft | 2026-11-20 | 2026-12-27 |
| [#9979](https://github.com/ROCm/aiter/pull/9979) | [Config] [Perf] Qwen3.8-Flash-Next gfx950: 7 FlyDSL BF16 GEM... | @eppaneamd | draft | 2026-12-19 | 2026-12-27 |
| [#10237](https://github.com/ROCm/aiter/pull/10237) | [HIP] [Bugfix] moe_fused_gate: wrap the shared expert round-... | @francois141 | open | 2026-12-24 | 2026-12-27 |
| [#10216](https://github.com/ROCm/aiter/pull/10216) | [ASM] Add gemm_a16w16_large_m: BF16 linear for 1024 to 65536... | @kevinwang-gfx9 | open | 2026-12-24 | 2026-12-27 |
| [#9810](https://github.com/ROCm/aiter/pull/9810) | [FlyDSL] [MoE] [Perf] Interleaved split-K activations read t... | @eppaneamd | open | 2026-12-16 | 2026-12-27 |
| [#9806](https://github.com/ROCm/aiter/pull/9806) | [CK] [MoE] [Bugfix] CK-Tile MXFP4 MoE stage 1: sum split-K p... | @eppaneamd | open | 2026-12-16 | 2026-12-27 |
| [#9381](https://github.com/ROCm/aiter/pull/9381) | [Triton/Gluon] [gfx1250] gemm_a16w16: gpt-oss MoE router (N=... | @akao-amd | open | 2026-12-07 | 2026-12-27 |
| [#10240](https://github.com/ROCm/aiter/pull/10240) | [HIP] [Bugfix] mhc_pre_big_fuse_rmsnorm: keep the row sums o... | @francois141 | open | 2026-12-25 | 2026-12-27 |
| [#10151](https://github.com/ROCm/aiter/pull/10151) | [ASM] [Perf] mla_sparse_decode: gfx942 prebuilt kernels for ... | @kevinwang-gfx9 | open | 2026-12-23 | 2026-12-27 |
| [#10293](https://github.com/ROCm/aiter/pull/10293) | [Triton/Gluon] [Perf] Tune dense Dao-AI FA3 FP8 forward on g... | @klin-amd | draft | 2026-12-25 | 2026-12-27 |
| [#9864](https://github.com/ROCm/aiter/pull/9864) | [HIP] [Perf] skinny_gemm: GLM-5.3-Flash in_proj, lm_head and... | @kevinwang-gfx9 | open | 2026-12-17 | 2026-12-27 |
| [#9932](https://github.com/ROCm/aiter/pull/9932) | [HIP] [JIT] [Perf] mla: gfx942 HIP stage 1 at every batch si... | @kevinwang-gfx9 | open | 2026-12-18 | 2026-12-27 |
| [#9889](https://github.com/ROCm/aiter/pull/9889) | [HIP] [JIT] [Perf] mla: gfx942 bf16/fp8 16-head decode stage... | @kevinwang-gfx9 | open | 2026-12-18 | 2026-12-27 |
| [#10006](https://github.com/ROCm/aiter/pull/10006) | [ASM] [Perf] mla: gfx942 bf16-KV 16-head decode, prebuilt ke... | @kevinwang-gfx9 | open | 2026-12-20 | 2026-12-27 |
| [#10215](https://github.com/ROCm/aiter/pull/10215) | [ASM] [Perf] Add gemm_a16w16_decode: BF16 linear for 8 to 48... | @kevinwang-gfx9 | open | 2026-12-24 | 2026-12-27 |
| [#10218](https://github.com/ROCm/aiter/pull/10218) | [ASM] [Perf] Add mla_query_bf16_small_m: gfx942 query side o... | @kevinwang-gfx9 | open | 2026-12-24 | 2026-12-27 |
| [#10208](https://github.com/ROCm/aiter/pull/10208) | [ASM] [Perf] Add paged_mqa_scores: gfx942 paged FP8 MQA scor... | @kevinwang-gfx9 | open | 2026-12-24 | 2026-12-27 |
| [#10207](https://github.com/ROCm/aiter/pull/10207) | [ASM] [Perf] Add gemm_bf16_small_m: gfx942 BF16 GEMM for up ... | @kevinwang-gfx9 | open | 2026-12-24 | 2026-12-27 |
| [#10206](https://github.com/ROCm/aiter/pull/10206) | [ASM] [Perf] Add batched_gemm_bf16_small_m: gfx942 grouped B... | @kevinwang-gfx9 | open | 2026-12-24 | 2026-12-27 |
| [#10230](https://github.com/ROCm/aiter/pull/10230) | [ASM] [Perf] mla_decode_fwd: opt-in fast gfx942 decode for b... | @kevinwang-gfx9 | open | 2026-12-24 | 2026-12-27 |
| [#10157](https://github.com/ROCm/aiter/pull/10157) | [Triton/Gluon] MoE a16w4 configs for Qwen3.5-397B on gfx942 | @kevinwang-gfx9 | open | 2026-12-23 | 2026-12-27 |
| [#10268](https://github.com/ROCm/aiter/pull/10268) | [ASM] [Perf] mla_decode_fwd: opt-in fast gfx942 decode for b... | @kevinwang-gfx9 | open | 2026-12-25 | 2026-12-27 |
| [#10119](https://github.com/ROCm/aiter/pull/10119) | [ASM] [Perf] moe_w4a16: gfx942 prebuilt kernels for DeepSeek... | @kevinwang-gfx9 | open | 2026-12-22 | 2026-12-27 |
| [#9991](https://github.com/ROCm/aiter/pull/9991) | [Feature] Add gfx1201 MHA v4 forward with FlyDSL | @klin-amd | draft | 2026-12-20 | 2026-12-27 |
| [#9990](https://github.com/ROCm/aiter/pull/9990) | [Triton/Gluon] [Feature] Add gfx1201 MHA v4 forward with Tri... | @klin-amd | draft | 2026-12-20 | 2026-12-27 |
| [#10315](https://github.com/ROCm/aiter/pull/10315) | [Triton/Gluon] [Config] Tune gfx1201 fused_gemm_a16w16_mul_a... | @klin-amd | draft | 2026-12-26 | 2026-12-27 |
| [#10311](https://github.com/ROCm/aiter/pull/10311) | [gfx1201] Tune Triton gemm_a16w16 for vision and video proje... | @klin-amd | draft | 2026-12-26 | 2026-12-27 |
| [#9898](https://github.com/ROCm/aiter/pull/9898) | [Triton/Gluon] [Perf] unified_attention: 3D split-KV launch ... | @mpashkovskii | open | 2026-12-18 | 2026-12-27 |
| [#10272](https://github.com/ROCm/aiter/pull/10272) | [FlyDSL] [CK] [MoE] Tune gfx950 FP8 block scale, GPT-OSS A16... | @coderfeli | open | 2026-12-25 | 2026-12-27 |
| [#10269](https://github.com/ROCm/aiter/pull/10269) | [Triton/Gluon] [Hardware] Enable unshuffled gemm_a16wfp4 on ... | @klin-amd | open | 2026-12-25 | 2026-12-27 |
| [#9263](https://github.com/ROCm/aiter/pull/9263) | [Triton/Gluon] [Config] [gfx908] Add gemm_a16w16 DEFAULT.jso... | @curvedinf | open | 2026-12-04 | 2026-12-27 |
| [#7122](https://github.com/ROCm/aiter/pull/7122) | [Triton/Gluon] Add a gfx1250 Gluon gemm_a16w16 + all-reduce ... | @Boss2002n | open | 2026-10-29 | 2026-12-27 |
| [#10170](https://github.com/ROCm/aiter/pull/10170) | [HIP] MHA v4: quantize per-tensor FP8/INT8 and per-channel F... | @jcaraban | open | 2026-12-23 | 2026-12-27 |
| [#10285](https://github.com/ROCm/aiter/pull/10285) | [Perf] mha_v4_packed: split per-tensor keys with kv_splits | @jcaraban | open | 2026-12-25 | 2026-12-27 |
| [#10301](https://github.com/ROCm/aiter/pull/10301) | [Bugfix] Do not specialize the QSA scorers on batch shape | @vorapolsiloai | draft | 2026-12-26 | 2026-12-27 |
| [#10319](https://github.com/ROCm/aiter/pull/10319) | [HIP] [CI] [Perf] cpp_itfs compile_lib: include the headers ... | @AndreasKaratzas | draft | 2026-12-27 | 2026-12-27 |
| [#8483](https://github.com/ROCm/aiter/pull/8483) | [FlyDSL] MegaMoE gfx1250 S1F: fix the stage-1 plan's LDS ove... | @zejunchen-zejun | open | 2026-11-23 | 2026-12-27 |
| [#8726](https://github.com/ROCm/aiter/pull/8726) | [FlyDSL] [MI350X] causal conv1d backward support for Kimi-K3 | @huizzhan | open | 2026-11-26 | 2026-12-27 |
| [#9187](https://github.com/ROCm/aiter/pull/9187) | [FlyDSL] One-stage fused MoE for many small experts: bf16, M... | @nholmber | open | 2026-12-03 | 2026-12-27 |
| [#9475](https://github.com/ROCm/aiter/pull/9475) | [Config] [Perf] MiniMax-M3.1 TP4 lm_head BF16 (N50016 K6144)... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-27 |
| [#9863](https://github.com/ROCm/aiter/pull/9863) | [HIP] [Perf] skinny_gemm: bf16 small-M GEMM for GLM-5.3-Flas... | @kevinwang-gfx9 | draft | 2026-12-17 | 2026-12-26 |
| [#9871](https://github.com/ROCm/aiter/pull/9871) | [ASM] [Perf] gemm_a8w8_blockscale: FP8 small-M GEMM for GLM-... | @kevinwang-gfx9 | draft | 2026-12-17 | 2026-12-26 |
| [#9873](https://github.com/ROCm/aiter/pull/9873) | [HIP] [Perf] gemm_a8w8_blockscale: FP8 skinny GEMM for DeepS... | @kevinwang-gfx9 | draft | 2026-12-17 | 2026-12-26 |
| [#9877](https://github.com/ROCm/aiter/pull/9877) | [HIP] [Perf] gemm_a8w8_blockscale: FP8 small-M GEMM for five... | @kevinwang-gfx9 | draft | 2026-12-17 | 2026-12-26 |
| [#9878](https://github.com/ROCm/aiter/pull/9878) | [HIP] [Perf] gemm_a8w8_blockscale: FP8 small-M GEMM for Deep... | @kevinwang-gfx9 | draft | 2026-12-17 | 2026-12-26 |
| [#9957](https://github.com/ROCm/aiter/pull/9957) | [ASM] [Perf] mla_reduce_v1: gfx942 prebuilt reduce for 16-he... | @kevinwang-gfx9 | draft | 2026-12-18 | 2026-12-26 |
| [#9958](https://github.com/ROCm/aiter/pull/9958) | [ASM] [Perf] fused_moe: gfx942 one-token fp8 block-scale MoE... | @kevinwang-gfx9 | draft | 2026-12-18 | 2026-12-26 |
| [#9963](https://github.com/ROCm/aiter/pull/9963) | [ASM] [Perf] mla_decode_fwd: gfx942 prebuilt bf16 decode sta... | @kevinwang-gfx9 | draft | 2026-12-18 | 2026-12-26 |
| [#10103](https://github.com/ROCm/aiter/pull/10103) | [ASM] [Perf] gemm_a16w16: gfx942 prebuilt kernels for bf16 s... | @kevinwang-gfx9 | draft | 2026-12-22 | 2026-12-26 |
| [#10117](https://github.com/ROCm/aiter/pull/10117) | [ASM] Add gfx942 prebuilt mla_reduce_v1 kernel for single-ro... | @kevinwang-gfx9 | draft | 2026-12-22 | 2026-12-26 |
| [#10118](https://github.com/ROCm/aiter/pull/10118) | [Bugfix] Launch code objects through the HIP runtime torch u... | @kevinwang-gfx9 | draft | 2026-12-22 | 2026-12-26 |
| [#10120](https://github.com/ROCm/aiter/pull/10120) | [ASM] [Perf] MI300X: kernels for 128x128 block-scaled FP8 GE... | @kevinwang-gfx9 | draft | 2026-12-22 | 2026-12-26 |
| [#10125](https://github.com/ROCm/aiter/pull/10125) | [ASM] Add gemm_a16w4_mxfp4: MXFP4 (W4A4) linear for gfx942 | @kevinwang-gfx9 | draft | 2026-12-23 | 2026-12-26 |
| [#10133](https://github.com/ROCm/aiter/pull/10133) | [FlyDSL] [Perf] gemm_a8w8_blockscale: read padded FP8 weight... | @kevinwang-gfx9 | draft | 2026-12-23 | 2026-12-26 |
| [#10153](https://github.com/ROCm/aiter/pull/10153) | [ASM] [Perf] gemm_a16w16: gfx942 kernels for the Kimi-K3 KDA... | @kevinwang-gfx9 | draft | 2026-12-23 | 2026-12-26 |
| [#10156](https://github.com/ROCm/aiter/pull/10156) | [ASM] Add gemm_a16w8_blockscale: FP8 block-scale linear for ... | @kevinwang-gfx9 | draft | 2026-12-23 | 2026-12-26 |
| [#10223](https://github.com/ROCm/aiter/pull/10223) | [ASM] Add gemm_a16w8_blockscale_large_m: MI300X FP8 block-sc... | @kevinwang-gfx9 | draft | 2026-12-24 | 2026-12-26 |
| [#10225](https://github.com/ROCm/aiter/pull/10225) | [Config] [Bugfix] Use deterministic kernels for 25 gfx942 bl... | @kevinwang-gfx9 | draft | 2026-12-24 | 2026-12-26 |
| [#9834](https://github.com/ROCm/aiter/pull/9834) | [Config] MiniMax-M3.1 TP4 gfx1250: 34 retuned mxscale bpresh... | @nsusanto | draft | 2026-12-16 | 2026-12-26 |
| [#10007](https://github.com/ROCm/aiter/pull/10007) | [ASM] MHA v4: hd256 MX causal objects skip fully masked diag... | @jcaraban | open | 2026-12-20 | 2026-12-26 |
| [#10005](https://github.com/ROCm/aiter/pull/10005) | [ASM] MHA v4: newer hd256 BF16 dense and causal objects (gfx... | @jcaraban | open | 2026-12-20 | 2026-12-26 |
| [#9334](https://github.com/ROCm/aiter/pull/9334) | [Triton/Gluon] [Bugfix] dynamic_mxfp4_quant: honour scaling_... | @xiaohong42 | open | 2026-12-06 | 2026-12-26 |
| [#10252](https://github.com/ROCm/aiter/pull/10252) | [HIP] [Bugfix] MLA prefill cache: size the kv_c buffer from ... | @francois141 | open | 2026-12-25 | 2026-12-26 |
| [#8924](https://github.com/ROCm/aiter/pull/8924) | [Triton/Gluon] fused_indexed_gated_residual: make column blo... | @Shan2L | open | 2026-11-30 | 2026-12-26 |
| [#9297](https://github.com/ROCm/aiter/pull/9297) | [Triton/Gluon] [QSA] Fit the >256-row scorer's FP32 key tile... | @Shan2L | open | 2026-12-05 | 2026-12-26 |
| [#9299](https://github.com/ROCm/aiter/pull/9299) | [Triton/Gluon] [QSA] Select tokens without the HIP/FlyDSL to... | @Shan2L | open | 2026-12-05 | 2026-12-26 |
| [#6855](https://github.com/ROCm/aiter/pull/6855) | [HIP] fused_qk_norm_rope_group_quant: multi-row TDM kernel f... | @Boss2002n | open | 2026-10-23 | 2026-12-26 |
| [#10181](https://github.com/ROCm/aiter/pull/10181) | [HIP] Leave execution headroom for gfx1250 Lamport all-reduc... | @akao-amd | open | 2026-12-24 | 2026-12-26 |
| [#6755](https://github.com/ROCm/aiter/pull/6755) | [Triton/Gluon] gfx950 Gluon unified attention: skip stale V ... | @WhatGhost | open | 2026-10-21 | 2026-12-26 |
| [#9273](https://github.com/ROCm/aiter/pull/9273) | [Triton/Gluon] [Bugfix] Zero-initialize dk/dv for causal fus... | @curvedinf | open | 2026-12-04 | 2026-12-26 |
| [#10267](https://github.com/ROCm/aiter/pull/10267) | [Triton/Gluon] [CI] gfx942 a16w4 MoE: dequantize MXFP4 in re... | @ZhengGong-amd | open | 2026-12-25 | 2026-12-26 |
| [#10253](https://github.com/ROCm/aiter/pull/10253) | [Triton/Gluon] [Bugfix] 64-bit KV page offsets in four more ... | @francois141 | open | 2026-12-25 | 2026-12-26 |
| [#9271](https://github.com/ROCm/aiter/pull/9271) | [Triton/Gluon] [Config] [gfx908] Add INT8 and batched GEMM D... | @curvedinf | open | 2026-12-04 | 2026-12-26 |
| [#9266](https://github.com/ROCm/aiter/pull/9266) | [Triton/Gluon] [gfx908] Add gemm_a8w8_blockscale DEFAULT.jso... | @curvedinf | open | 2026-12-04 | 2026-12-26 |
| [#9265](https://github.com/ROCm/aiter/pull/9265) | [Triton/Gluon] [Config] [gfx908] Add unified_attention DEFAU... | @curvedinf | open | 2026-12-04 | 2026-12-26 |
| [#9624](https://github.com/ROCm/aiter/pull/9624) | [Triton/Gluon] [Config] [Perf] gfx950 GEMM rows: Ergo prefil... | @mawong-amd | open | 2026-12-11 | 2026-12-26 |
| [#9642](https://github.com/ROCm/aiter/pull/9642) | [Triton/Gluon] Tune gfx1100 fused feed-forward configs separ... | @klin-amd | open | 2026-12-13 | 2026-12-26 |
| [#8122](https://github.com/ROCm/aiter/pull/8122) | [Triton/Gluon] Mask OOB e8m0 scales on the ragged-K path of ... | @Ragua1 | open | 2026-11-17 | 2026-12-26 |
| [#8502](https://github.com/ROCm/aiter/pull/8502) | [OPUS] [HIP] Add gfx950 blockscale grouped gemm (m_grouped /... | @Fyzyukk | open | 2026-11-23 | 2026-12-26 |
| [#10236](https://github.com/ROCm/aiter/pull/10236) | [HIP] [Bugfix] block_quant_shuffle: process a last token tha... | @francois141 | open | 2026-12-24 | 2026-12-26 |
| [#10251](https://github.com/ROCm/aiter/pull/10251) | [HIP] [Bugfix] cache_pts_quant_shuffle: read the right strid... | @francois141 | open | 2026-12-25 | 2026-12-26 |
| [#10254](https://github.com/ROCm/aiter/pull/10254) | [HIP] [Bugfix] MLA per-head decode: write every RoPE channel... | @francois141 | open | 2026-12-25 | 2026-12-26 |
| [#10255](https://github.com/ROCm/aiter/pull/10255) | [HIP] [Bugfix] concat_and_cache_mla: copy all of k_pe for sm... | @francois141 | open | 2026-12-25 | 2026-12-26 |
| [#10256](https://github.com/ROCm/aiter/pull/10256) | [HIP] [Bugfix] fused_split_gdr_update: skip value columns pa... | @francois141 | open | 2026-12-25 | 2026-12-26 |
| [#10277](https://github.com/ROCm/aiter/pull/10277) | [HIP] [Bugfix] paged_attention: reject head sizes the kernel... | @blackdragoon26 | open | 2026-12-25 | 2026-12-26 |
| [#10235](https://github.com/ROCm/aiter/pull/10235) | [HIP] [Bugfix] silu_and_mul_quant: fix the group scales for ... | @francois141 | open | 2026-12-24 | 2026-12-26 |
| [#10238](https://github.com/ROCm/aiter/pull/10238) | [HIP] [Bugfix] moe_fused_gate: reject group counts that are ... | @francois141 | open | 2026-12-25 | 2026-12-26 |
| [#10239](https://github.com/ROCm/aiter/pull/10239) | [HIP] [Bugfix] causal_conv1d_fwd_split_qkv: handle tiles acr... | @francois141 | open | 2026-12-25 | 2026-12-26 |
| [#10241](https://github.com/ROCm/aiter/pull/10241) | [HIP] [Bugfix] moe_smooth_per_token_scaled_quant_v2: add the... | @francois141 | open | 2026-12-25 | 2026-12-26 |
| [#10242](https://github.com/ROCm/aiter/pull/10242) | [ASM] [Bugfix] Bound the D and DQ reads in gfx942 fmoe a16 v... | @jgong5 | open | 2026-12-25 | 2026-12-26 |
| [#10243](https://github.com/ROCm/aiter/pull/10243) | [ASM] [Bugfix] gfx942 fmoe flat_pf3: wait for the output's z... | @jgong5 | open | 2026-12-25 | 2026-12-26 |
| [#10257](https://github.com/ROCm/aiter/pull/10257) | [HIP] [Bugfix] LLMM1: use a power-of-two number of waves and... | @francois141 | open | 2026-12-25 | 2026-12-26 |
| [#10258](https://github.com/ROCm/aiter/pull/10258) | [HIP] [Bugfix] sytrd: add the missing LDS barrier between bl... | @francois141 | open | 2026-12-25 | 2026-12-26 |
| [#10261](https://github.com/ROCm/aiter/pull/10261) | [ASM] [CI] [Bugfix] Scale softmax P before the FP8 cast in t... | @yuzhouo7 | open | 2026-12-25 | 2026-12-26 |
| [#10265](https://github.com/ROCm/aiter/pull/10265) | [CK] [HIP] [JIT] Trim GEMM prebuilds for single-target gfx95... | @coderfeli | open | 2026-12-25 | 2026-12-26 |
| [#9998](https://github.com/ROCm/aiter/pull/9998) | [ASM] [HIP] MHA v4: any GQA ratio on gfx950; hd128 BF16 and ... | @jcaraban | open | 2026-12-20 | 2026-12-26 |
| [#8886](https://github.com/ROCm/aiter/pull/8886) | [OPUS] [JIT] [Feature] Add fp8-folded A8W8 GEMM for gfx1201 | @shaoycuhao | draft | 2026-11-28 | 2026-12-26 |
| [#10031](https://github.com/ROCm/aiter/pull/10031) | [Config] [MoE] Add Kimi-K2 MXFP4 grouped MoE tuning configs ... | @mqhc2020 | draft | 2026-12-21 | 2026-12-26 |
| [#10113](https://github.com/ROCm/aiter/pull/10113) | [Triton/Gluon] [Perf] Faster LM head GEMM for Qwen3.8-Flash-... | @ZLkanyo009 | open | 2026-12-22 | 2026-12-26 |
| [#9922](https://github.com/ROCm/aiter/pull/9922) | [Config] [Perf] Add DS-V4.1 gfx1250 tuned BF16 GEMM configs | @JiaoliangYu | open | 2026-12-18 | 2026-12-26 |
| [#10162](https://github.com/ROCm/aiter/pull/10162) | [HIP] [MLA] mla_sparse_prefill_v41: faster mxfp8 kernel for ... | @yzhou103 | open | 2026-12-23 | 2026-12-26 |
| [#7589](https://github.com/ROCm/aiter/pull/7589) | [CK] [JIT] [CI] [Bugfix] Give every GPU_ARCHS arch its own c... | @aarushjain29 | open | 2026-11-06 | 2026-12-26 |
| [#10085](https://github.com/ROCm/aiter/pull/10085) | [FlyDSL] [Perf] Fold M128 expert blocks and honor compact Mo... | @lalala-sh | open | 2026-12-22 | 2026-12-26 |
| [#9982](https://github.com/ROCm/aiter/pull/9982) | [ASM] [Perf] fused_moe: gfx942 decode MoE sorting with exper... | @kevinwang-gfx9 | open | 2026-12-19 | 2026-12-26 |
| [#9956](https://github.com/ROCm/aiter/pull/9956) | [ASM] [Perf] fused_moe: gfx942 MoE sorting + fp8 quant in on... | @kevinwang-gfx9 | open | 2026-12-18 | 2026-12-26 |
| [#8225](https://github.com/ROCm/aiter/pull/8225) | [FlyDSL] [HIP] [JIT] Add the partition rule for tuned CU cou... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-26 |
| [#6932](https://github.com/ROCm/aiter/pull/6932) | [Config] [Perf] Add DSV4 EP8 MXFP4 (a4w4) fused-MoE rows for... | @jbelofamd | open | 2026-10-26 | 2026-12-26 |
| [#8037](https://github.com/ROCm/aiter/pull/8037) | [FlyDSL] Add finite_only and compact modes to one-workgroup ... | @SamiAario-AMD | open | 2026-11-16 | 2026-12-26 |
| [#8268](https://github.com/ROCm/aiter/pull/8268) | [Bugfix] top-k-first sampling: pass deterministic to the top... | @PerryZhang01 | open | 2026-11-19 | 2026-12-26 |
| [#9367](https://github.com/ROCm/aiter/pull/9367) | [Config] [MoE] Add gfx1250 Muse Spark tuning for non-EP and ... | @yadaish | open | 2026-12-07 | 2026-12-26 |
| [#9571](https://github.com/ROCm/aiter/pull/9571) | [FlyDSL] [MoE] Top-1 reduce stage 2: write out directly, ski... | @azaidy | open | 2026-12-10 | 2026-12-26 |
| [#10002](https://github.com/ROCm/aiter/pull/10002) | [ASM] [Perf] fused_moe: gfx942 MoE sorting + fp8 quant in on... | @kevinwang-gfx9 | open | 2026-12-20 | 2026-12-26 |
| [#10001](https://github.com/ROCm/aiter/pull/10001) | [ASM] [Perf] fused_moe: gfx942 MoE sorting + fp8 quant in on... | @kevinwang-gfx9 | open | 2026-12-20 | 2026-12-26 |
| [#9999](https://github.com/ROCm/aiter/pull/9999) | [ASM] [Perf] fused_moe: gfx942 MoE sorting + fp8 quant in on... | @kevinwang-gfx9 | open | 2026-12-20 | 2026-12-26 |
| [#9894](https://github.com/ROCm/aiter/pull/9894) | [FlyDSL] [Perf] QSA sparse decode: fp8 K/V attention kernel | @Arist12 | open | 2026-12-18 | 2026-12-26 |
| [#7053](https://github.com/ROCm/aiter/pull/7053) | [FlyDSL] [Bugfix] gfx950 A16W16: reduce split-K and slice-K ... | @AndreasKaratzas | open | 2026-10-28 | 2026-12-25 |
| [#8948](https://github.com/ROCm/aiter/pull/8948) | [CI] PR self-review: read check runs past the first page | @AndreasKaratzas | open | 2026-11-30 | 2026-12-25 |
| [#8152](https://github.com/ROCm/aiter/pull/8152) | [OPUS] [Bugfix] Run OPUS GEMM on compute partitions and othe... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-25 |
| [#7959](https://github.com/ROCm/aiter/pull/7959) | [MLA] mla_decode_fwd: size persistent split buffers by the p... | @AndreasKaratzas | open | 2026-11-14 | 2026-12-25 |
| [#7621](https://github.com/ROCm/aiter/pull/7621) | [MLA] [Test] Check the gfx950 FP8 QH16 qseqlen2 MLA decode f... | @AndreasKaratzas | open | 2026-11-08 | 2026-12-25 |
| [#8224](https://github.com/ROCm/aiter/pull/8224) | [HIP] [JIT] [CI] Read the compute partition count of the nod... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-25 |
| [#8100](https://github.com/ROCm/aiter/pull/8100) | [Triton/Gluon] Probe the arch from KFD sysfs so import aiter... | @AndreasKaratzas | open | 2026-11-17 | 2026-12-25 |
| [#9261](https://github.com/ROCm/aiter/pull/9261) | [HIP] [Bugfix] Restrict v_pk_mul_f32 inline asm guards to CD... | @curvedinf | open | 2026-12-04 | 2026-12-25 |
| [#9264](https://github.com/ROCm/aiter/pull/9264) | [HIP] [Hardware] Allow gfx908 in cpp_itfs JIT arch validatio... | @curvedinf | open | 2026-12-04 | 2026-12-25 |
| [#10289](https://github.com/ROCm/aiter/pull/10289) | [Triton/Gluon] [Perf] Tune dense Dao-AI FA2 and FA3 forward ... | @klin-amd | draft | 2026-12-25 | 2026-12-25 |
| [#10288](https://github.com/ROCm/aiter/pull/10288) | [Triton/Gluon] [Perf] Tune dense Dao-AI FA2 and FA3 forward ... | @klin-amd | draft | 2026-12-25 | 2026-12-25 |
| [#10284](https://github.com/ROCm/aiter/pull/10284) | [Triton/Gluon] [Perf] Tune dense Dao-AI FA2 and FA3 forward ... | @klin-amd | draft | 2026-12-25 | 2026-12-25 |
| [#10290](https://github.com/ROCm/aiter/pull/10290) | [Triton/Gluon] [Perf] Tune dense Dao-AI FA2 and FA3 forward ... | @klin-amd | draft | 2026-12-25 | 2026-12-25 |
| [#10226](https://github.com/ROCm/aiter/pull/10226) | [HIP] mxfp8_group32_store, silu_and_mul_mxfp8: opt-in 1e-30 ... | @matthewygf | open | 2026-12-24 | 2026-12-25 |
| [#10287](https://github.com/ROCm/aiter/pull/10287) | [ROCm] Tune FP8 block-scaled GEMM for gfx1151 projection sha... | @keneoneth | draft | 2026-12-25 | 2026-12-25 |
| [#10227](https://github.com/ROCm/aiter/pull/10227) | [HIP] add_rmsnorm_quant: opt-in dual BF16 output and BF16-ro... | @matthewygf | draft | 2026-12-24 | 2026-12-25 |
| [#8727](https://github.com/ROCm/aiter/pull/8727) | [Triton/Gluon] [Bugfix] Fix zero outputs of RMSNorm forward ... | @menglcai-amd | open | 2026-11-26 | 2026-12-25 |
| [#10275](https://github.com/ROCm/aiter/pull/10275) | [Triton/Gluon] [Hardware] Add gfx1100 defaults for batched a... | @klin-amd | draft | 2026-12-25 | 2026-12-25 |
| [#9046](https://github.com/ROCm/aiter/pull/9046) | topk_select: enable gfx1100 | @Shan2L | open | 2026-12-02 | 2026-12-25 |
| [#9619](https://github.com/ROCm/aiter/pull/9619) | [FlyDSL] [Fix] gfx1250 NVFP4 index kernels: ROCDL attributes... | @nsusanto | open | 2026-12-11 | 2026-12-25 |
| [#9433](https://github.com/ROCm/aiter/pull/9433) | Fix padded queries and output contracts in gfx1250 FP8 split... | @ZLkanyo009 | open | 2026-12-08 | 2026-12-25 |
| [#7735](https://github.com/ROCm/aiter/pull/7735) | [CI] [Build] Prebuild opus fwd and four more mha_varlen_fwd ... | @stefankoncarevic | open | 2026-11-10 | 2026-12-25 |
| [#10050](https://github.com/ROCm/aiter/pull/10050) | [FlyDSL] [gfx1250] Keep IOD persistent GEMM2 resident when c... | @yhl-amd | open | 2026-12-21 | 2026-12-25 |
| [#10048](https://github.com/ROCm/aiter/pull/10048) | [FlyDSL] [gfx1250] Support 32-row gate/up interleave in fuse... | @yhl-amd | open | 2026-12-21 | 2026-12-25 |
| [#9047](https://github.com/ROCm/aiter/pull/9047) | [FlyDSL] [CI] [JIT] Add FP8 shared experts to gfx1250 MegaMo... | @yadaish | open | 2026-12-02 | 2026-12-25 |
| [#8634](https://github.com/ROCm/aiter/pull/8634) | [Config] [gfx1250] Kimi-K3 TP1 decode: BF16 router, latent a... | @zejunchen-zejun | open | 2026-11-25 | 2026-12-25 |
| [#9212](https://github.com/ROCm/aiter/pull/9212) | [FlyDSL] [Perf] Fuse Muse residual gating and expert combine... | @junhaha666 | open | 2026-12-04 | 2026-12-25 |
| [#9950](https://github.com/ROCm/aiter/pull/9950) | [HIP] [Feature] Fused custom all-reduce + short convolution ... | @eppaneamd | draft | 2026-12-18 | 2026-12-25 |
| [#10270](https://github.com/ROCm/aiter/pull/10270) | [Triton/Gluon] [Hardware] Add gfx1100 defaults for Triton ge... | @klin-amd | draft | 2026-12-25 | 2026-12-25 |
| [#8882](https://github.com/ROCm/aiter/pull/8882) | [Triton/Gluon] Enable unshuffled MXFP4 GEMM on gfx1100 | @klin-amd | open | 2026-11-28 | 2026-12-25 |
| [#10190](https://github.com/ROCm/aiter/pull/10190) | [FlyDSL] [MI300X] MegaMoeTPGfx942: TP A8W4 MoE for Deepseek ... | @luocheng25 | draft | 2026-12-24 | 2026-12-25 |
| [#9852](https://github.com/ROCm/aiter/pull/9852) | [FlyDSL] [Perf] radix top-k: larger candidate buffer on gfx9... | @yuzhouo7 | open | 2026-12-17 | 2026-12-25 |
| [#7830](https://github.com/ROCm/aiter/pull/7830) | [Triton/Gluon] Enable unshuffled MXFP4 GEMM on gfx1201 | @klin-amd | open | 2026-11-11 | 2026-12-25 |
| [#9233](https://github.com/ROCm/aiter/pull/9233) | [FlyDSL] [gfx1250] DSv4.1 bmm mx32 rows: pick the pipelined ... | @yhl-amd | open | 2026-12-04 | 2026-12-25 |
| [#8861](https://github.com/ROCm/aiter/pull/8861) | [Triton/Gluon] [Config] Add gfx1100 SonicMoE (sonicmoe_bf16)... | @klin-amd | open | 2026-11-27 | 2026-12-25 |
| [#10152](https://github.com/ROCm/aiter/pull/10152) | [ASM] [Perf] kda_packed_decode: gfx942 kernel for the Kimi-K... | @kevinwang-gfx9 | open | 2026-12-23 | 2026-12-25 |
| [#10213](https://github.com/ROCm/aiter/pull/10213) | [Hardware] Enable gfx1151 Triton A16W16 MoE GEMMs and top-k ... | @klin-amd | draft | 2026-12-24 | 2026-12-25 |
| [#4689](https://github.com/ROCm/aiter/pull/4689) | [Triton/Gluon] [gemm] gemm_a16wfp4: mask the b_scales load w... | @lijinpei-amd | open | 2026-08-11 | 2026-12-25 |
| [#9755](https://github.com/ROCm/aiter/pull/9755) | [HIP] [FlyDSL] [JIT] [Perf] gfx942: 2-16 token MoE for DeepS... | @LiuYinfeng01 | open | 2026-12-15 | 2026-12-25 |
| [#10024](https://github.com/ROCm/aiter/pull/10024) | [ASM] [Bugfix] gfx950 MLA a8w8 qh16 qseqlen4 msk0_ps: wait f... | @jgong5 | open | 2026-12-21 | 2026-12-25 |
| [#8608](https://github.com/ROCm/aiter/pull/8608) | [FlyDSL] [JIT] fused_moe: gfx1151 backend for W4A16 (int4 we... | @mgehre-amd | open | 2026-11-24 | 2026-12-25 |
| [#10185](https://github.com/ROCm/aiter/pull/10185) | [ASM] [HIP] [JIT] [Feature] Add gfx1250 paged_block_attentio... | @fangche123 | open | 2026-12-24 | 2026-12-25 |
| [#10219](https://github.com/ROCm/aiter/pull/10219) | [FlyDSL] [Kernel] Add persistent gfx1250 TP4 MoE decode with... | @binding7012 | draft | 2026-12-24 | 2026-12-25 |
| [#7596](https://github.com/ROCm/aiter/pull/7596) | [HIP] [FlyDSL] [Perf] gfx950 A16W16: non-power-of-two tile s... | @xiaohuguo2023 | open | 2026-11-06 | 2026-12-25 |
| [#7657](https://github.com/ROCm/aiter/pull/7657) | [CK] [Tuner] fmoe FlyDSL: random routing for v2 tuning data,... | @cpersson-amd | open | 2026-11-09 | 2026-12-25 |
| [#7817](https://github.com/ROCm/aiter/pull/7817) | [Triton/Gluon] unified_attention: run causal=False on the gf... | @WhatGhost | open | 2026-11-11 | 2026-12-25 |
| [#8514](https://github.com/ROCm/aiter/pull/8514) | [HIP] [CI] [IQ2R] IQ2R-v2 for GLM-5.3: 512/1,024-entry codeb... | @ssharma4-amd | open | 2026-11-23 | 2026-12-25 |
| [#9428](https://github.com/ROCm/aiter/pull/9428) | [FlyDSL] [Perf] MiniMax-M3 split4 scorer: half-run work spli... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-25 |
| [#9432](https://github.com/ROCm/aiter/pull/9432) | [FlyDSL] [Perf] QKV front chain: read the preshuffled MXFP8 ... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-25 |
| [#9444](https://github.com/ROCm/aiter/pull/9444) | [FlyDSL] [Perf] QKV split chain: 129-512 decode rows on the ... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-25 |
| [#9458](https://github.com/ROCm/aiter/pull/9458) | [FlyDSL] [CI] [Perf] MegaMoE EP2 small-input: balance the GE... | @radwivedula | open | 2026-12-08 | 2026-12-25 |
| [#9476](https://github.com/ROCm/aiter/pull/9476) | [FlyDSL] MiniMax-M3 NVFP4 decode index score: scan scorer at... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-25 |
| [#9479](https://github.com/ROCm/aiter/pull/9479) | [FlyDSL] MegaMoeTP small chain: slot + shared reduce inside ... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-25 |
| [#10191](https://github.com/ROCm/aiter/pull/10191) | [FlyDSL] [Perf] pa_decode: multi-page K/V staging for FP8 pa... | @fsx950223 | open | 2026-12-24 | 2026-12-25 |
| [#10195](https://github.com/ROCm/aiter/pull/10195) | [Config] [Perf] Qwen4-35B-A3B BF16 GEMM rows for 80-CU gfx94... | @LiuYinfeng01 | open | 2026-12-24 | 2026-12-25 |
| [#10196](https://github.com/ROCm/aiter/pull/10196) | [Config] [Perf] Add gfx950 MXFP8 (1x32 e8m0) GEMM rows for G... | @chao-xu-spec | open | 2026-12-24 | 2026-12-25 |
| [#10211](https://github.com/ROCm/aiter/pull/10211) | [ASM] [Bugfix] gfx950 fmoe flat: finish zeroing the output b... | @jgong5 | open | 2026-12-24 | 2026-12-25 |
| [#9969](https://github.com/ROCm/aiter/pull/9969) | [op_tests] Share MiniMax M3 prefill test helpers | @fsx950223 | draft | 2026-12-19 | 2026-12-25 |
| [#10228](https://github.com/ROCm/aiter/pull/10228) | [HIP] fused_qk_rmsnorm_group_quant: opt-in 1e-30 floor for M... | @matthewygf | draft | 2026-12-24 | 2026-12-24 |
| [#9473](https://github.com/ROCm/aiter/pull/9473) | [FlyDSL] FusedGatherAttention 3/3: Attention2D with the K/V ... | @nsakkine | draft | 2026-12-08 | 2026-12-24 |
| [#9463](https://github.com/ROCm/aiter/pull/9463) | [Triton/Gluon] FusedGatherAttention 1/3: copy_heads, K smoot... | @nsakkine | draft | 2026-12-08 | 2026-12-24 |
| [#9700](https://github.com/ROCm/aiter/pull/9700) | [Triton/Gluon] Sol^3 3/3: op_benchmarks: time the mha_v4 Sol... | @nsakkine | draft | 2026-12-14 | 2026-12-24 |
| [#9699](https://github.com/ROCm/aiter/pull/9699) | [ASM] [HIP] Sol^3 2/3: MHA v4 mode-4 kernels (gfx942, gfx950... | @nsakkine | draft | 2026-12-14 | 2026-12-24 |
| [#9698](https://github.com/ROCm/aiter/pull/9698) | [Triton/Gluon] Sol^3 1/3: routing (sol3_prepare) for MHA v4 ... | @nsakkine | draft | 2026-12-14 | 2026-12-24 |
| [#9239](https://github.com/ROCm/aiter/pull/9239) | [Triton/Gluon] [MLA] Add masked keys to the gfx950 FP8 spars... | @juuso-oskari | open | 2026-12-04 | 2026-12-24 |
| [#10159](https://github.com/ROCm/aiter/pull/10159) | [Triton/Gluon] [Perf] Reuse row-strided gradients in tiled R... | @Lzeray | open | 2026-12-23 | 2026-12-24 |
| [#9374](https://github.com/ROCm/aiter/pull/9374) | [Triton/Gluon] [Bugfix] SmoothQuant/DynamicQuant RMSNorm and... | @yhna940 | open | 2026-12-07 | 2026-12-24 |
| [#9337](https://github.com/ROCm/aiter/pull/9337) | [Triton/Gluon] : Add rep field for RotatingBuffer bench func... | @rahulbatra85 | open | 2026-12-06 | 2026-12-24 |
| [#7470](https://github.com/ROCm/aiter/pull/7470) | [Triton/Gluon] [Perf] Add optional gfx942 small-M MoE sorter | @LiuYinfeng01 | open | 2026-11-04 | 2026-12-24 |
| [#10147](https://github.com/ROCm/aiter/pull/10147) | [Triton/Gluon] [Perf] Optimize BF16 QSA sparse GQA and index... | @tangzzycc | open | 2026-12-23 | 2026-12-24 |
| [#10161](https://github.com/ROCm/aiter/pull/10161) | [Triton/Gluon] [Perf] Add opt-in single-block mode to the cr... | @Lzeray | open | 2026-12-23 | 2026-12-24 |
| [#10168](https://github.com/ROCm/aiter/pull/10168) | [ASM] gfx942 MHA v4 hd128 INT8/FP8 and FP8/FP8: cheaper over... | @jcaraban | open | 2026-12-23 | 2026-12-24 |
| [#10165](https://github.com/ROCm/aiter/pull/10165) | [ASM] gfx942 MHA v4 hd128 BF16/FP8: faster dense and causal ... | @jcaraban | open | 2026-12-23 | 2026-12-24 |
| [#10072](https://github.com/ROCm/aiter/pull/10072) | [ASM] gfx942 MHA v4 hd128: BF16/FP8 row-local rollback; FP8 ... | @jcaraban | open | 2026-12-21 | 2026-12-24 |
| [#9692](https://github.com/ROCm/aiter/pull/9692) | [ASM] gfx942 MHA v4: hd128 causal and block-causal rows | @jcaraban | open | 2026-12-14 | 2026-12-24 |
| [#9538](https://github.com/ROCm/aiter/pull/9538) | [ASM] [Bugfix] gfx942 mla_a8w8 qh16 qseqlen4 ps: wait for th... | @jgong5 | open | 2026-12-10 | 2026-12-24 |
| [#9992](https://github.com/ROCm/aiter/pull/9992) | [ASM] [Bugfix] gfx942 fmoe: end the scalar load clause befor... | @jgong5 | open | 2026-12-20 | 2026-12-24 |
| [#9288](https://github.com/ROCm/aiter/pull/9288) | [ASM] [Bugfix] Add s_nop before gfx942 flatmm f16f8 MFMA res... | @jgong5 | open | 2026-12-05 | 2026-12-24 |
| [#9298](https://github.com/ROCm/aiter/pull/9298) | [Triton/Gluon] [QSA] gfx1201 tiles; let an arch config omit ... | @Shan2L | open | 2026-12-05 | 2026-12-24 |
| [#7069](https://github.com/ROCm/aiter/pull/7069) | [Triton/Gluon] GDR decode: optional deferred spec-decode sta... | @zhentaocc | open | 2026-10-28 | 2026-12-24 |
| [#9988](https://github.com/ROCm/aiter/pull/9988) | [HIP] fix(fp8): fix OCP E4M3FN on gfx950/gfx12xx and 32-bit ... | @djsaunde | open | 2026-12-19 | 2026-12-24 |
| [#9448](https://github.com/ROCm/aiter/pull/9448) | [gfx942] Emit per-token FP8 from the Mega-MHC ASM seam | @ZhiweiYan-96 | open | 2026-12-08 | 2026-12-24 |
| [#8744](https://github.com/ROCm/aiter/pull/8744) | [FlyDSL] [HIP] [gfx950] KDA chunk forward for Kimi-K3 | @huizzhan | draft | 2026-11-26 | 2026-12-24 |
| [#8740](https://github.com/ROCm/aiter/pull/8740) | [FlyDSL] [HIP] [gfx950] Kimi-K3 KDA chunk backward (96 heads... | @huizzhan | draft | 2026-11-26 | 2026-12-24 |
| [#8335](https://github.com/ROCm/aiter/pull/8335) | [Config] Add tuned gfx950 BF16 GEMM configs for Qwen3-14B de... | @WhatGhost | open | 2026-11-20 | 2026-12-24 |
| [#7091](https://github.com/ROCm/aiter/pull/7091) | [CK] Check fmoe tuning candidates and run_config results aga... | @RElbers | open | 2026-10-28 | 2026-12-24 |
| [#9811](https://github.com/ROCm/aiter/pull/9811) | [HIP] [JIT] [Perf] gfx942: DeepSeek-V4.1 decode inverse RoPE... | @LiuYinfeng01 | open | 2026-12-16 | 2026-12-24 |
| [#7179](https://github.com/ROCm/aiter/pull/7179) | [HIP] [Bugfix] Raise a clear error when hipconfig is missing... | @zoroyihan7 | open | 2026-10-29 | 2026-12-24 |
| [#8322](https://github.com/ROCm/aiter/pull/8322) | [Config] [Tuning] Qwen3-VL MXFP4: scatter stage-2 at block_m... | @sahirema | open | 2026-11-19 | 2026-12-24 |
| [#9688](https://github.com/ROCm/aiter/pull/9688) | [HIP] [FlyDSL] [JIT] [Perf] gfx942: deterministic one-token ... | @LiuYinfeng01 | open | 2026-12-14 | 2026-12-24 |
| [#8338](https://github.com/ROCm/aiter/pull/8338) | [HIP] Let several ctypes modules be linked into one library ... | @echen4096 | open | 2026-11-20 | 2026-12-24 |
| [#5571](https://github.com/ROCm/aiter/pull/5571) | [CK] Yzhou/fmoe runcfg gatemode verify | @yzhou103 | open | 2026-09-16 | 2026-12-24 |
| [#10175](https://github.com/ROCm/aiter/pull/10175) | [FlyDSL] [Perf] Split small 4-wave MXFP8 grids into 128x256 ... | @Arist12 | open | 2026-12-23 | 2026-12-24 |
| [#7608](https://github.com/ROCm/aiter/pull/7608) | [FlyDSL] gfx1201 flash attention: head_dim % 8, GQA, packed ... | @klin-amd | open | 2026-11-07 | 2026-12-24 |
| [#8166](https://github.com/ROCm/aiter/pull/8166) | [hipBLASLt] [Bugfix] Skip tuned BF16 rows whose solution ind... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-24 |
| [#7222](https://github.com/ROCm/aiter/pull/7222) | [FlyDSL] [Fix] Guard dropped expert IDs in fused MoE route a... | @xytpai | open | 2026-10-30 | 2026-12-24 |
| [#7262](https://github.com/ROCm/aiter/pull/7262) | [FlyDSL] [Perf] Avoid allocating an unread MoE quantizer pla... | @xytpai | open | 2026-11-01 | 2026-12-24 |
| [#7263](https://github.com/ROCm/aiter/pull/7263) | [FlyDSL] [Fix] Use legal buffer access widths for vec8 MoE g... | @xytpai | open | 2026-11-01 | 2026-12-24 |
| [#7274](https://github.com/ROCm/aiter/pull/7274) | [FlyDSL] [Test] Honor the requested grouped MoE activation f... | @xytpai | open | 2026-11-01 | 2026-12-24 |
| [#7372](https://github.com/ROCm/aiter/pull/7372) | [HIP] [FlyDSL] conv3d gfx950: kernel-only timing in tuner an... | @huizzhan | open | 2026-11-03 | 2026-12-24 |
| [#7409](https://github.com/ROCm/aiter/pull/7409) | [FlyDSL] gfx942 a16wi4: faster int4 MoE dequant via v_perm_b... | @xaguilar-amd | open | 2026-11-03 | 2026-12-24 |
| [#7526](https://github.com/ROCm/aiter/pull/7526) | [OPUS] [Build] Extract C++ code in generators to jinja templ... | @jbelloncastro | open | 2026-11-05 | 2026-12-24 |
| [#7558](https://github.com/ROCm/aiter/pull/7558) | [fused_moe] Keep Swiglu MXFP4 A4W4 off a numerically-broken ... | @sahirema | open | 2026-11-06 | 2026-12-24 |
| [#7580](https://github.com/ROCm/aiter/pull/7580) | [HIP] [Tune] GLM-5 MQA logits: retune with clean_logits=Fals... | @amd-sriram | open | 2026-11-06 | 2026-12-24 |
| [#7890](https://github.com/ROCm/aiter/pull/7890) | [FlyDSL] Remove padding copies from gfx1201 attention | @pds-amd | open | 2026-11-12 | 2026-12-24 |
| [#8544](https://github.com/ROCm/aiter/pull/8544) | mega_moe bench: fix mixed DPX/SPX weights, bf16 ref cache | @yanboshao | open | 2026-11-24 | 2026-12-24 |
| [#8646](https://github.com/ROCm/aiter/pull/8646) | [HIP] [OPUS] [JIT] [Feature] MoE token permute/unpermute, fo... | @Fyzyukk | open | 2026-11-25 | 2026-12-24 |
| [#8659](https://github.com/ROCm/aiter/pull/8659) | [Triton/Gluon] [Bugfix] MHA: treat window_size=(0, -1) as a ... | @merrittttt | open | 2026-11-25 | 2026-12-24 |
| [#8707](https://github.com/ROCm/aiter/pull/8707) | [HIP] [JIT] [Perf] Fuse MoE route sort and MXFP8 activation ... | @cpersson-amd | open | 2026-11-25 | 2026-12-24 |
| [#8823](https://github.com/ROCm/aiter/pull/8823) | [HIP] [CI] [JIT] [Bugfix] gemm_a16w16: select the ASM kernel... | @demonsan | open | 2026-11-27 | 2026-12-24 |
| [#8880](https://github.com/ROCm/aiter/pull/8880) | [FlyDSL] [gfx1250] MegaMoE compact plan: flush LDS stores be... | @yhl-amd | open | 2026-11-28 | 2026-12-24 |
| [#8968](https://github.com/ROCm/aiter/pull/8968) | [HIP] QuickReduce reduce-scatter: support 8 ranks and ragged... | @peizhang56 | open | 2026-11-30 | 2026-12-24 |
| [#9121](https://github.com/ROCm/aiter/pull/9121) | [ASM] [Bugfix] Add the missing barrier before the P write in... | @maeehart | open | 2026-12-03 | 2026-12-24 |
| [#9315](https://github.com/ROCm/aiter/pull/9315) | [Triton/Gluon] [Feature] Add Mamba2 selective_state_update k... | @arcusbuilds | open | 2026-12-05 | 2026-12-24 |
| [#9319](https://github.com/ROCm/aiter/pull/9319) | [Config] [MoE] Tuned FlyDSL MXFP4 fused-MoE rows for Muse Sp... | @yhl-amd | open | 2026-12-06 | 2026-12-24 |
| [#9358](https://github.com/ROCm/aiter/pull/9358) | [FlyDSL] MegaMoE: large-input schedule for V4.1-Flash with r... | @GwilliamHu | open | 2026-12-07 | 2026-12-24 |
| [#9362](https://github.com/ROCm/aiter/pull/9362) | [FlyDSL] Unroll the nt0 accumulator split with range_constex... | @sjfeng1999 | open | 2026-12-07 | 2026-12-24 |
| [#7746](https://github.com/ROCm/aiter/pull/7746) | [Triton/Gluon] [Perf] [gfx1250] RMSNorm forward: 4 programs ... | @akao-amd | open | 2026-11-10 | 2026-12-24 |
| [#7269](https://github.com/ROCm/aiter/pull/7269) | [FlyDSL] Generalize gfx1250 BF16 wave query tiles | @zhiding512 | open | 2026-11-01 | 2026-12-24 |
| [#9577](https://github.com/ROCm/aiter/pull/9577) | [MoE] Kimi K3 A4W4: FP8 route output per row | @nehmathe2 | open | 2026-12-10 | 2026-12-24 |
| [#9855](https://github.com/ROCm/aiter/pull/9855) | [FlyDSL] MegaMoEInternode: SwiGLU-OAI GEMM1 activation | @MengqingCao | open | 2026-12-17 | 2026-12-24 |
| [#10139](https://github.com/ROCm/aiter/pull/10139) | [FlyDSL] [Bugfix] Use CU counts for FlyDSL call warm-up on R... | @klin-amd | open | 2026-12-23 | 2026-12-24 |
| [#10145](https://github.com/ROCm/aiter/pull/10145) | [Config] [Perf] dsv41 fmoe: Use the tile-64 kernels for the ... | @lixiufei-leo | open | 2026-12-23 | 2026-12-24 |
| [#10146](https://github.com/ROCm/aiter/pull/10146) | [Triton/Gluon] Add split-KV paged_block_attention for DFlash... | @fangche123 | open | 2026-12-23 | 2026-12-24 |
| [#10149](https://github.com/ROCm/aiter/pull/10149) | [FlyDSL] pa_decode: page size 1 on gfx950 (FP8 KV, head dim ... | @fsx950223 | open | 2026-12-23 | 2026-12-24 |
| [#10158](https://github.com/ROCm/aiter/pull/10158) | [Triton/Gluon] [Perf] Broadcast E8M0 scales in Sol-Attention... | @Lzeray | open | 2026-12-23 | 2026-12-24 |
| [#10163](https://github.com/ROCm/aiter/pull/10163) | [Triton/Gluon] [Config] [MoE] Add gfx942 a16w4 MoE GEMM conf... | @simondanielsson | open | 2026-12-23 | 2026-12-24 |
| [#7157](https://github.com/ROCm/aiter/pull/7157) | [FlyDSL] [CI] Fuse the TP all-reduce with the Kimi-K3 AttnRe... | @vedenev-amd | open | 2026-10-29 | 2026-12-24 |
| [#10180](https://github.com/ROCm/aiter/pull/10180) | Add Fused A4W4 MoE GEMM | @farlukas | draft | 2026-12-23 | 2026-12-23 |
| [#10178](https://github.com/ROCm/aiter/pull/10178) | Optimize A4W4 MoE GEMM | @farlukas | draft | 2026-12-23 | 2026-12-23 |
| [#9843](https://github.com/ROCm/aiter/pull/9843) | [Config] [Perf] Kimi-K3.1-Pro gfx950 bf16 a16w16 rows for 15... | @Arist12 | open | 2026-12-17 | 2026-12-23 |
| [#9620](https://github.com/ROCm/aiter/pull/9620) | [FlyDSL] gfx1250 pa_decode: NVFP4 K/V payloads as strided vi... | @nsusanto | open | 2026-12-11 | 2026-12-23 |
| [#6891](https://github.com/ROCm/aiter/pull/6891) | [HIP] [FlyDSL] [MLA] Fix dropped and misplaced KV ranges in ... | @m8than | open | 2026-10-23 | 2026-12-23 |
| [#10167](https://github.com/ROCm/aiter/pull/10167) | [FlyDSL] MegaMoEV2: Muse Spark tune and AOT profiles with ex... | @amd-mghanimi | draft | 2026-12-23 | 2026-12-23 |
| [#6712](https://github.com/ROCm/aiter/pull/6712) | [Test] Check that an A16W16 AOT replay cache serves a RUN_ON... | @yuychang | open | 2026-10-20 | 2026-12-23 |
| [#9636](https://github.com/ROCm/aiter/pull/9636) | [ASM] gfx942 MHA v4 BF16 sparse: the dense BF16 softmax sche... | @jcaraban | open | 2026-12-12 | 2026-12-23 |
| [#8810](https://github.com/ROCm/aiter/pull/8810) | [HIP] [Bugfix] mrope cache-quant: stop GPT-J cos/sin loads r... | @menglcai-amd | open | 2026-11-27 | 2026-12-23 |
| [#8833](https://github.com/ROCm/aiter/pull/8833) | [HIP] [Bugfix] gated RMSNorm FP8 per-token quant: reduce the... | @menglcai-amd | open | 2026-11-27 | 2026-12-23 |
| [#7587](https://github.com/ROCm/aiter/pull/7587) | [Triton/Gluon] [GFX12] Optimize mxfp8 gfx1250 gluon | @k50112113 | open | 2026-11-06 | 2026-12-23 |
| [#4993](https://github.com/ROCm/aiter/pull/4993) | [Triton/Gluon] Fix PR#4562 and PR#4470 for GPT-OSS-120b on g... | @sogalin | open | 2026-08-25 | 2026-12-23 |
| [#4884](https://github.com/ROCm/aiter/pull/4884) | [Triton/Gluon] [FlyDSL] Fused K5 + K6 gfx942 kernel for line... | @vpietila-amd | open | 2026-08-20 | 2026-12-23 |
| [#4802](https://github.com/ROCm/aiter/pull/4802) | Refactor bench_mha to use -o as boolean flag | @AlexeySachkov | open | 2026-08-17 | 2026-12-23 |
| [#4778](https://github.com/ROCm/aiter/pull/4778) | [gfx1100] Enable RDNA3 in arch allow-list + Triton GEMM A8W8... | @okone1995 | open | 2026-08-15 | 2026-12-23 |
| [#4771](https://github.com/ROCm/aiter/pull/4771) | [Triton][FMHA] Fused paged-prefill kernel for page_size=1, h... | @amd-ethany | open | 2026-08-15 | 2026-12-23 |
| [#4758](https://github.com/ROCm/aiter/pull/4758) | [Gluon][MLA] Deeper async-copy pipeline in the bh16 stage-1 ... | @amd-ethany | open | 2026-08-14 | 2026-12-23 |
| [#4648](https://github.com/ROCm/aiter/pull/4648) | [Triton][Hardware] Add gfx1100 A8W8 tuning config | @01xjw | open | 2026-08-10 | 2026-12-23 |
| [#3766](https://github.com/ROCm/aiter/pull/3766) | Fix batched_gemm_a16wfp4 split-K garbage output / OOB for sm... | @srinivamd | open | 2026-06-17 | 2026-12-23 |
| [#4640](https://github.com/ROCm/aiter/pull/4640) | feat(triton): enable gfx1100 MXFP4 MoE | @skyguan92 | open | 2026-08-08 | 2026-12-23 |
| [#3079](https://github.com/ROCm/aiter/pull/3079) | Add fused inv_rope + FP8 block-scaled quantization kernel fo... | @bobofang11235 | open | 2026-05-08 | 2026-12-23 |
| [#4637](https://github.com/ROCm/aiter/pull/4637) | fix(quant): use saturating RNE for scaled int8 casts | @skyguan92 | open | 2026-08-07 | 2026-12-23 |
| [#4582](https://github.com/ROCm/aiter/pull/4582) | [Triton/Gluon] [MLA][gfx942] Add CDNA3 decode kernel | @maeehart | open | 2026-08-05 | 2026-12-23 |
| [#4292](https://github.com/ROCm/aiter/pull/4292) | [Bugfix][Triton] Quantize zero SageAttention V channels with... | @morluto | open | 2026-07-19 | 2026-12-23 |
| [#4180](https://github.com/ROCm/aiter/pull/4180) | feat(gfx950): config-gated BLOCK_Q fp8_mqa_logits for DSA in... | @YukioZzz | open | 2026-07-10 | 2026-12-23 |
| [#3962](https://github.com/ROCm/aiter/pull/3962) | [Triton/Gluon] [Kernel][Perf] split-K long-context decode fo... | @reger-men | open | 2026-06-26 | 2026-12-23 |
| [#3959](https://github.com/ROCm/aiter/pull/3959) | [Triton/Gluon] [Kernel] sliding-window decode over shuffled ... | @reger-men | open | 2026-06-26 | 2026-12-23 |
| [#2790](https://github.com/ROCm/aiter/pull/2790) | fix(pa_mqa_logits): handle ChunkQ > heads-per-GPU for high t... | @jatseng-ai | open | 2026-04-19 | 2026-12-23 |
| [#2610](https://github.com/ROCm/aiter/pull/2610) | [TRITON] Fix pa_decode_gluon temporary_output dtype contract... | @zhenhantech | open | 2026-04-03 | 2026-12-23 |
| [#2483](https://github.com/ROCm/aiter/pull/2483) | [ROCM] Add support with Infinity Cache (LLC) awareness for p... | @tianwyan | open | 2026-03-26 | 2026-12-23 |
| [#9710](https://github.com/ROCm/aiter/pull/9710) | [Triton/Gluon] [Config] Tune A16W16 GEMM for Muse Spark | @farlukas | open | 2026-12-14 | 2026-12-23 |
| [#10090](https://github.com/ROCm/aiter/pull/10090) | [Triton/Gluon] [Bugfix] Use a positive sequence length for M... | @zihao-kernels | open | 2026-12-22 | 2026-12-23 |
| [#10084](https://github.com/ROCm/aiter/pull/10084) | [Triton/Gluon] [Perf] FlashKDA: do not recompile the prefill... | @phambinhfin | open | 2026-12-22 | 2026-12-23 |
| [#10071](https://github.com/ROCm/aiter/pull/10071) | [Triton/Gluon] [Config] [Bugfix] normalization: Add the rmsn... | @Bye-legumes | open | 2026-12-21 | 2026-12-23 |
| [#9971](https://github.com/ROCm/aiter/pull/9971) | [FlyDSL] [CK] [Triton/Gluon] [MoE] Group the MoE kernels und... | @coderfeli | open | 2026-12-19 | 2026-12-23 |
| [#7312](https://github.com/ROCm/aiter/pull/7312) | [Triton/Gluon] Add fused_qk_norm_rope_across_heads: cross-he... | @klin-amd | open | 2026-11-02 | 2026-12-23 |
| [#6955](https://github.com/ROCm/aiter/pull/6955) | [Triton/Gluon] Take sparse MLA's native fp8 dtype from get_f... | @jin-amd | open | 2026-10-26 | 2026-12-23 |
| [#4698](https://github.com/ROCm/aiter/pull/4698) | [Triton/Gluon] [GDN] Accept token-major w/u/g in opt-VK pref... | @JohnQin-llm | open | 2026-08-12 | 2026-12-23 |
| [#3355](https://github.com/ROCm/aiter/pull/3355) | [gluon gemm_afp4wfp4] Fix data access pattern to remove redu... | @Arech8 | open | 2026-05-26 | 2026-12-23 |
| [#9995](https://github.com/ROCm/aiter/pull/9995) | [Triton/Gluon] Fuse grouped BF16 GEMV and row-wise FP8 quant... | @TianHao65 | open | 2026-12-20 | 2026-12-23 |
| [#9486](https://github.com/ROCm/aiter/pull/9486) | [Triton/Gluon] [Bugfix] Pack strided GDN/KDA l2norm inputs a... | @yhna940 | open | 2026-12-08 | 2026-12-23 |
| [#9111](https://github.com/ROCm/aiter/pull/9111) | [Triton/Gluon] [Bugfix] ep_sort_routing: keep padding and ou... | @ajassani | open | 2026-12-03 | 2026-12-23 |
| [#9048](https://github.com/ROCm/aiter/pull/9048) | [Triton/Gluon] MoE: Gluon kernels for 1- and 2-token DeepSee... | @rbrugaro-amd | open | 2026-12-02 | 2026-12-23 |
| [#8239](https://github.com/ROCm/aiter/pull/8239) | [Triton/Gluon] Tune gfx1151 MHA forward configs and add opti... | @klin-amd | open | 2026-11-18 | 2026-12-23 |
| [#8001](https://github.com/ROCm/aiter/pull/8001) | [Triton/Gluon] [Feature] fused_qk_rope_reshape_and_cache: op... | @chelnnexy | open | 2026-11-16 | 2026-12-23 |
| [#10164](https://github.com/ROCm/aiter/pull/10164) | [HIP] [JIT] [WIP] gfx1201 packed varlen flash-attention forw... | @stevenshenyj | draft | 2026-12-23 | 2026-12-23 |
| [#10019](https://github.com/ROCm/aiter/pull/10019) | [HIP] fix(quant,mla): apply scale in float->fp8 conversion a... | @djsaunde | open | 2026-12-21 | 2026-12-23 |
| [#8781](https://github.com/ROCm/aiter/pull/8781) | [Triton/Gluon] [Feature] RMSNorm: optional input bias and ac... | @hiteshK03 | open | 2026-11-26 | 2026-12-23 |
| [#9257](https://github.com/ROCm/aiter/pull/9257) | [Triton/Gluon] Sparse mla dsv4 prefill | @jamesETsmith | open | 2026-12-04 | 2026-12-23 |
| [#9272](https://github.com/ROCm/aiter/pull/9272) | [Triton/Gluon] [Config] [gfx908] Add pa_decode, mla_decode_r... | @curvedinf | open | 2026-12-04 | 2026-12-23 |
| [#9267](https://github.com/ROCm/aiter/pull/9267) | [Triton/Gluon] [Config] [gfx908] Add mha DEFAULT.json config | @curvedinf | open | 2026-12-04 | 2026-12-23 |
| [#9259](https://github.com/ROCm/aiter/pull/9259) | [Triton/Gluon] [JIT] [Hardware] Add gfx908 arch support | @curvedinf | open | 2026-12-04 | 2026-12-23 |
| [#10086](https://github.com/ROCm/aiter/pull/10086) | [HIP] [JIT] [MLA] Add gfx942 FP8-KV split partials for DSv4.... | @bobofang11235 | open | 2026-12-22 | 2026-12-23 |
| [#9867](https://github.com/ROCm/aiter/pull/9867) | [Test] [Perf] [MLA] Speed up test_mla_persistent CI 3.7x (~1... | @samremes | open | 2026-12-17 | 2026-12-23 |
| [#8290](https://github.com/ROCm/aiter/pull/8290) | [HIP] fused_qknorm_idxrqknorm: write NVFP4 K/V and the index... | @lirui927 | open | 2026-11-19 | 2026-12-23 |
| [#7444](https://github.com/ROCm/aiter/pull/7444) | [FlyDSL] FlyQuickAllReduce: reduce-scatter and all-gather mo... | @eppaneamd | open | 2026-11-04 | 2026-12-23 |
| [#10080](https://github.com/ROCm/aiter/pull/10080) | [FlyDSL] [Perf] pa_decode: gfx950 K/V streaming, MTP query s... | @fsx950223 | open | 2026-12-22 | 2026-12-23 |
| [#8811](https://github.com/ROCm/aiter/pull/8811) | [Triton/Gluon] MHA v4: quantize strided BSHD views in the Tr... | @nsakkine | open | 2026-11-27 | 2026-12-23 |
| [#8683](https://github.com/ROCm/aiter/pull/8683) | [Triton/Gluon] Sol-Attn: hd256 pooled K/V packing, value til... | @nsakkine | open | 2026-11-25 | 2026-12-23 |
| [#6877](https://github.com/ROCm/aiter/pull/6877) | [HIP] Fix the hardcoded die count in the HIP kernels | @RElbers | open | 2026-10-23 | 2026-12-23 |
| [#9880](https://github.com/ROCm/aiter/pull/9880) | [FlyDSL] [MoE] Add W4A6 (MXFP4 weights x MXFP6 E2M3 activati... | @amd-satre | draft | 2026-12-17 | 2026-12-23 |
| [#7184](https://github.com/ROCm/aiter/pull/7184) | [HIP] [JIT] Add gfx950 paged FP8 MQA logits | @sumin-hong | open | 2026-10-30 | 2026-12-23 |
| [#10143](https://github.com/ROCm/aiter/pull/10143) | [FlyDSL] Widen the DCP top-k merge select kernel to 1024 thr... | @ZhiweiYan-96 | draft | 2026-12-23 | 2026-12-23 |
| [#10141](https://github.com/ROCm/aiter/pull/10141) | [Config] [Tune] GLM-5.3 decode GEMM rows for gfx950 (TP8 x D... | @ZhiweiYan-96 | draft | 2026-12-23 | 2026-12-23 |
| [#10142](https://github.com/ROCm/aiter/pull/10142) | [Triton/Gluon] [Config] Smaller gfx950 tiles for the MLA abs... | @ZhiweiYan-96 | draft | 2026-12-23 | 2026-12-23 |
| [#10106](https://github.com/ROCm/aiter/pull/10106) | [HIP] [MLA] mla_sparse_prefill_v41: faster split-K reduce | @yzhou103 | open | 2026-12-22 | 2026-12-23 |
| [#10092](https://github.com/ROCm/aiter/pull/10092) | [Perf] MI350P custom all-reduce: cap the Lamport and LL rang... | @cpersson-amd | draft | 2026-12-22 | 2026-12-23 |
| [#10093](https://github.com/ROCm/aiter/pull/10093) | [HIP] [OPUS] [JIT] Mla decode fwd gfx950 opt | @fangche123 | open | 2026-12-22 | 2026-12-23 |
| [#8549](https://github.com/ROCm/aiter/pull/8549) | [Triton/Gluon] ​ Add gfx1151 GDN decode tuning configs | @tangzzycc | open | 2026-11-24 | 2026-12-23 |
| [#8246](https://github.com/ROCm/aiter/pull/8246) | [FlyDSL] [HIP] [CK] [gfx1250] Fused split-K for the generic ... | @aoli26 | open | 2026-11-19 | 2026-12-23 |
| [#10087](https://github.com/ROCm/aiter/pull/10087) | [HIP] [Bugfix] topk sampled: drop __restrict__ from the shar... | @AMD-yanfeiwang | open | 2026-12-22 | 2026-12-23 |
| [#10095](https://github.com/ROCm/aiter/pull/10095) | [FlyDSL] [Perf] MegaMoEInternode: fuse the DeepSeek-V4.1-Fla... | @ningding01 | open | 2026-12-22 | 2026-12-23 |
| [#10099](https://github.com/ROCm/aiter/pull/10099) | [FlyDSL] unified attention: 2-way KV split for long-KV prefi... | @johannes-graner | open | 2026-12-22 | 2026-12-23 |
| [#8454](https://github.com/ROCm/aiter/pull/8454) | [Triton/Gluon] [Amnaro][AMD][MI300X][DS V4.1 Flash] moe_gemm... | @Qam2ng | open | 2026-11-22 | 2026-12-23 |
| [#9394](https://github.com/ROCm/aiter/pull/9394) | [FlyDSL] [CI] [Perf] MegaMoEV2 staged route: faster DeepSeek... | @chao-xu-spec | draft | 2026-12-07 | 2026-12-22 |
| [#8222](https://github.com/ROCm/aiter/pull/8222) | [Triton/Gluon] [Feature] Fused DSA indexer prepare for block... | @rbrugaro-amd | open | 2026-11-18 | 2026-12-22 |
| [#8815](https://github.com/ROCm/aiter/pull/8815) | [HIP] MHA v4: read strided BSHD rows in the HIP quantizers a... | @nsakkine | open | 2026-11-27 | 2026-12-22 |
| [#8863](https://github.com/ROCm/aiter/pull/8863) | [Triton/Gluon] [GFX12] Add a gfx1250 Gluon AttnRes path | @omuhamma | open | 2026-11-27 | 2026-12-22 |
| [#8684](https://github.com/ROCm/aiter/pull/8684) | [HIP] [ASM] MHA v4: hd256 block-sparse and Sol-Attn on gfx95... | @nsakkine | open | 2026-11-25 | 2026-12-22 |
| [#9763](https://github.com/ROCm/aiter/pull/9763) | [FlyDSL] conv: repack inference-tensor weights instead of ca... | @jcaraban | open | 2026-12-15 | 2026-12-22 |
| [#9726](https://github.com/ROCm/aiter/pull/9726) | [HIP] [Perf] skinny_gemm: bf16 small-M GEMM for GLM-5.3-Flas... | @kevinwang-gfx9 | open | 2026-12-14 | 2026-12-22 |
| [#7420](https://github.com/ROCm/aiter/pull/7420) | [Triton/Gluon] [Config] [gfx1250] Qwen3.5-35B-A3B DP: retune... | @Boss2002n | open | 2026-11-03 | 2026-12-22 |
| [#10068](https://github.com/ROCm/aiter/pull/10068) | [HIP] [Bugfix] top_k_per_row: charge only the stable instant... | @Bye-legumes | open | 2026-12-21 | 2026-12-22 |
| [#9594](https://github.com/ROCm/aiter/pull/9594) | [FlyDSL] [CK] [MoE] Gate-only ReLU² experts (a16w4, a8w4) wi... | @cpersson-amd | open | 2026-12-11 | 2026-12-22 |
| [#10073](https://github.com/ROCm/aiter/pull/10073) | [JIT] Don't pass compiler default include dirs with -isystem | @Bye-legumes | draft | 2026-12-21 | 2026-12-22 |
| [#9186](https://github.com/ROCm/aiter/pull/9186) | [Triton/Gluon] [Bugfix] normalization: Cap the rmsnorm block... | @Bye-legumes | open | 2026-12-03 | 2026-12-22 |
| [#9105](https://github.com/ROCm/aiter/pull/9105) | [JIT] [Bugfix] Keep symlinks in executable_path so a symlink... | @Bye-legumes | open | 2026-12-03 | 2026-12-22 |
| [#9883](https://github.com/ROCm/aiter/pull/9883) | [Triton/Gluon] sparse_mla_fwd: gfx1250 Gluon kernel for the ... | @eky-amd | draft | 2026-12-17 | 2026-12-22 |
| [#9522](https://github.com/ROCm/aiter/pull/9522) | [FlyDSL] [CI] Lamport quick reduce-scatter and all-gather | @vpietila-amd | open | 2026-12-09 | 2026-12-22 |
| [#9955](https://github.com/ROCm/aiter/pull/9955) | [FlyDSL] [CI] MegaMoeTP BigM: occupancy-2 asymmetric D-band ... | @samremes | open | 2026-12-18 | 2026-12-22 |
| [#6164](https://github.com/ROCm/aiter/pull/6164) | [FlyDSL] fp8_mqa_logits gfx942: add LDS-staged variant, use ... | @akii96 | open | 2026-10-06 | 2026-12-22 |
| [#7436](https://github.com/ROCm/aiter/pull/7436) | [FlyDSL] [CK] [HIP] SwiGLU-step activation and exact FP8 blo... | @akii96 | open | 2026-11-04 | 2026-12-22 |
| [#8471](https://github.com/ROCm/aiter/pull/8471) | [Triton/Gluon] [Bugfix] gfx1250 moe_gemm_a8w4: size GFX1250_... | @YingZhang-ML | open | 2026-11-23 | 2026-12-22 |
| [#10108](https://github.com/ROCm/aiter/pull/10108) | [FlyDSL] Post-attention monokernel on the A4W4 host (MXFP4) | @ksikiric | draft | 2026-12-22 | 2026-12-22 |
| [#10066](https://github.com/ROCm/aiter/pull/10066) | [FlyDSL] A4W4 GEMM host for the pre-attention monokernel, bi... | @ksikiric | draft | 2026-12-21 | 2026-12-22 |
| [#9949](https://github.com/ROCm/aiter/pull/9949) | [Triton/Gluon] [Bugfix] Scale b_A and b_ds in FP32 before FP... | @TsingZYY | open | 2026-12-18 | 2026-12-22 |
| [#9799](https://github.com/ROCm/aiter/pull/9799) | [Triton/Gluon] Extend cached QK norm RoPE fusion | @leiwan-amdeng | open | 2026-12-16 | 2026-12-22 |
| [#9793](https://github.com/ROCm/aiter/pull/9793) | [Triton/Gluon] Add fused RMSNorm indexed gated residual | @leiwan-amdeng | open | 2026-12-16 | 2026-12-22 |
| [#9791](https://github.com/ROCm/aiter/pull/9791) | [Triton/Gluon] Add multimodal prefix mask support to unified... | @hyjuunn | open | 2026-12-16 | 2026-12-22 |
| [#9744](https://github.com/ROCm/aiter/pull/9744) | [Triton/Gluon] [Bugfix] [MoE] clip(): stop inline-asm v_min_... | @yuzhouo7 | open | 2026-12-15 | 2026-12-22 |
| [#9670](https://github.com/ROCm/aiter/pull/9670) | [Triton/Gluon] [Feature] fused_nhwc_to_nchw_add on a transpo... | @klin-amd | open | 2026-12-14 | 2026-12-22 |
| [#9663](https://github.com/ROCm/aiter/pull/9663) | [Triton/Gluon] [Bugfix] Stop the pre-routed MoE token-count ... | @DaiXindi-AMD | open | 2026-12-13 | 2026-12-22 |
| [#9606](https://github.com/ROCm/aiter/pull/9606) | [Triton/Gluon] [Perf] Optimize Qwen4 BF16 sparse paged GQA o... | @apinge | open | 2026-12-11 | 2026-12-22 |
| [#9481](https://github.com/ROCm/aiter/pull/9481) | [Triton/Gluon] Add non-causal support to unified attention | @hyjuunn | open | 2026-12-08 | 2026-12-22 |
| [#9127](https://github.com/ROCm/aiter/pull/9127) | [Triton/Gluon] Optimize gfx1250 MXFP8 MHA | @leonling-ll | open | 2026-12-03 | 2026-12-22 |
| [#9007](https://github.com/ROCm/aiter/pull/9007) | [Triton/Gluon] [Bugfix] Mask padded heads in the RoPE 2c equ... | @thanhnx12 | open | 2026-12-01 | 2026-12-22 |
| [#8654](https://github.com/ROCm/aiter/pull/8654) | [Triton/Gluon] Enable moe_gemm_a16w4 on software-emulated FP... | @tangzzycc | open | 2026-11-25 | 2026-12-22 |
| [#8570](https://github.com/ROCm/aiter/pull/8570) | [FlyDSL] [Triton/Gluon] [CI] Add gfx942 QSA prefill and deco... | @apinge | open | 2026-11-24 | 2026-12-22 |
| [#8226](https://github.com/ROCm/aiter/pull/8226) | [HIP] [CK] [FlyDSL] Use the full-chip tuned rows for CK GEMM... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-22 |
| [#8220](https://github.com/ROCm/aiter/pull/8220) | [Triton/Gluon] sparse_mla_fwd: 64-head fp8 decode kernels fo... | @rbrugaro-amd | open | 2026-11-18 | 2026-12-22 |
| [#8218](https://github.com/ROCm/aiter/pull/8218) | [Triton/Gluon] Add fused MLA qkv_a projection + q/kv RMSNorm... | @rbrugaro-amd | open | 2026-11-18 | 2026-12-22 |
| [#8107](https://github.com/ROCm/aiter/pull/8107) | [Triton/Gluon] [Bugfix] Derive split-K params for explicit g... | @Woody-Hu | open | 2026-11-17 | 2026-12-22 |
| [#7339](https://github.com/ROCm/aiter/pull/7339) | [Triton/Gluon] Add conv2d_nearest_up2x_3x3: nearest x2 upsam... | @klin-amd | open | 2026-11-02 | 2026-12-22 |
| [#10102](https://github.com/ROCm/aiter/pull/10102) | [FlyDSL] [Perf] Add gfx950 paged MXFP4 MQA logits kernel (pa... | @amd-bartgips | draft | 2026-12-22 | 2026-12-22 |
| [#10098](https://github.com/ROCm/aiter/pull/10098) | [FlyDSL] [Perf] Add gfx950 sparse MLA fp8_ds_mla kernel (pa_... | @amd-bartgips | draft | 2026-12-22 | 2026-12-22 |
| [#10100](https://github.com/ROCm/aiter/pull/10100) | [FlyDSL] Mesh quick-allreduce: low-latency knobs for small L... | @cpersson-amd | draft | 2026-12-22 | 2026-12-22 |
| [#8301](https://github.com/ROCm/aiter/pull/8301) | [CK] [CI] [Tune] Split the FMoE tuner into aiter.tuning.moe | @a-canadasruiz | open | 2026-11-19 | 2026-12-22 |
| [#8104](https://github.com/ROCm/aiter/pull/8104) | [Config] [MoE] [gfx950] MiMo-V2.6-Pro MXFP4: FlyDSL fused-Mo... | @tkarttunen | open | 2026-11-17 | 2026-12-22 |
| [#9756](https://github.com/ROCm/aiter/pull/9756) | [HIP] [Feature] Add the model-sensitive (T5) RMSNorm roundin... | @stefankoncarevic | open | 2026-12-15 | 2026-12-22 |
| [#9771](https://github.com/ROCm/aiter/pull/9771) | [FlyDSL] MegaMoEV2: Ergo gate-only ReLU², BF16 combine rows ... | @mjkvaak-amd | open | 2026-12-15 | 2026-12-22 |
| [#7703](https://github.com/ROCm/aiter/pull/7703) | [Triton/Gluon] [Config] Add gfx1151 gemm_a16w16_persistent c... | @klin-amd | open | 2026-11-10 | 2026-12-22 |
| [#7763](https://github.com/ROCm/aiter/pull/7763) | [Triton/Gluon] [Config] Add gfx1151 mla_decode_rope config | @klin-amd | open | 2026-11-10 | 2026-12-22 |
| [#7738](https://github.com/ROCm/aiter/pull/7738) | [Triton/Gluon] [Config] Add gfx1151 extend_attention config | @klin-amd | open | 2026-11-10 | 2026-12-22 |
| [#7978](https://github.com/ROCm/aiter/pull/7978) | [Triton/Gluon] [Config] Add gfx1150 gemm_a16w16_persistent c... | @klin-amd | open | 2026-11-15 | 2026-12-22 |
| [#8198](https://github.com/ROCm/aiter/pull/8198) | [Triton/Gluon] [Config] gfx1150 SonicMoE: measured forward g... | @klin-amd | open | 2026-11-18 | 2026-12-22 |
| [#8872](https://github.com/ROCm/aiter/pull/8872) | [Triton/Gluon] [Config] Add gfx1100 mla_decode_rope DEFAULT.... | @klin-amd | open | 2026-11-27 | 2026-12-22 |
| [#9336](https://github.com/ROCm/aiter/pull/9336) | [FlyDSL] [MoE] [Bugfix] Run SiLU a16w4 fused_moe on the FlyD... | @xiaohong42 | open | 2026-12-06 | 2026-12-22 |
| [#8977](https://github.com/ROCm/aiter/pull/8977) | [Triton/Gluon] [Config] Re-select the gfx1100 fav3_sage tabl... | @klin-amd | open | 2026-12-01 | 2026-12-22 |
| [#9842](https://github.com/ROCm/aiter/pull/9842) | [HIP] mxfp4_moe_sort: gfx950 112-byte scale rows always take... | @whx-sjtu | open | 2026-12-17 | 2026-12-22 |
| [#8845](https://github.com/ROCm/aiter/pull/8845) | [Triton/Gluon] [Config] Add gfx1100 batched_gemm_a8w8 prequa... | @klin-amd | open | 2026-11-27 | 2026-12-22 |
| [#8788](https://github.com/ROCm/aiter/pull/8788) | [Triton/Gluon] [Config] Add gfx1100 gemm_a16w16_gated DEFAUL... | @klin-amd | open | 2026-11-27 | 2026-12-22 |
| [#9601](https://github.com/ROCm/aiter/pull/9601) | [ASM] [Kernel] Add gfx950 sparse MLA ping-pong for prefill a... | @juuso-oskari | open | 2026-12-11 | 2026-12-22 |
| [#10023](https://github.com/ROCm/aiter/pull/10023) | [ASM] [Bugfix] Add a barrier before the round-2 amax write i... | @jgong5 | open | 2026-12-21 | 2026-12-22 |
| [#8828](https://github.com/ROCm/aiter/pull/8828) | [Triton/Gluon] [Config] Add gfx1100 fused_sigmoid_mul DEFAUL... | @klin-amd | open | 2026-11-27 | 2026-12-22 |
| [#8935](https://github.com/ROCm/aiter/pull/8935) | [Triton/Gluon] [Config] Add gfx1100 gemm_a16w16_atomic confi... | @klin-amd | open | 2026-11-30 | 2026-12-22 |
| [#6022](https://github.com/ROCm/aiter/pull/6022) | [CK] [bug fix] Fix wrong cktile 2stages `moe_gemm1_heuristic... | @fxmarty-amd | open | 2026-09-30 | 2026-12-22 |
| [#8770](https://github.com/ROCm/aiter/pull/8770) | [Triton/Gluon] [Feature] [Perf] unified_attention: support s... | @omoisis-dn | open | 2026-11-26 | 2026-12-22 |
| [#8688](https://github.com/ROCm/aiter/pull/8688) | [JIT] [Bugfix] Exclude native builds from mp_tuner execution... | @yzhou103 | open | 2026-11-25 | 2026-12-22 |
| [#7497](https://github.com/ROCm/aiter/pull/7497) | [FlyDSL] [CI] [MoE] Intra-node EP dispatch/combine without t... | @yhl-amd | open | 2026-11-05 | 2026-12-22 |
| [#10047](https://github.com/ROCm/aiter/pull/10047) | [Config] [gfx1250] Add DeepSeek-V4.1-Flash E128 grouped MoE ... | @yhl-amd | open | 2026-12-21 | 2026-12-22 |
| [#9884](https://github.com/ROCm/aiter/pull/9884) | [HIP] [Perf] topk: top_k_per_row_prefill takes min_row_len a... | @rbrugaro-amd | open | 2026-12-17 | 2026-12-22 |
| [#9985](https://github.com/ROCm/aiter/pull/9985) | [FlyDSL] MegaMoEV2: shared_in picks its own K split, synced ... | @GwilliamHu | draft | 2026-12-19 | 2026-12-22 |
| [#7789](https://github.com/ROCm/aiter/pull/7789) | [Triton/Gluon] [CI] attn_res_gate: gfx1250 Gluon TDM and arc... | @yanxuer-999 | open | 2026-11-11 | 2026-12-22 |
| [#6766](https://github.com/ROCm/aiter/pull/6766) | Add a routing-independence test for persistent fused_moe | @siliangchen-amd | open | 2026-10-21 | 2026-12-22 |
| [#6100](https://github.com/ROCm/aiter/pull/6100) | [ASM] [HIP] [JIT] Fuse the router GEMM and top-k softmax int... | @maeehart | open | 2026-10-02 | 2026-12-22 |
| [#9244](https://github.com/ROCm/aiter/pull/9244) | [Bugfix] fused_moe MXFP8: raise a clear error for gate_mode=... | @msaffari-amd | draft | 2026-12-04 | 2026-12-22 |
| [#7322](https://github.com/ROCm/aiter/pull/7322) | [Build] Ci/test marker classification | @gyohuangxin | draft | 2026-11-02 | 2026-12-22 |
| [#9100](https://github.com/ROCm/aiter/pull/9100) | [CK] [CI] Reject a8w4 MoE block_m=64: wrong results on gfx95... | @andyluo7 | open | 2026-12-02 | 2026-12-22 |
| [#7565](https://github.com/ROCm/aiter/pull/7565) | [FlyDSL] [MOE] Rotate the SwiGLU output between the two GEMM... | @jimmy-adams | open | 2026-11-06 | 2026-12-22 |
| [#5747](https://github.com/ROCm/aiter/pull/5747) | [CK] Fix/moe ck2stages dim alignment | @yzhou103 | open | 2026-09-22 | 2026-12-22 |
| [#7206](https://github.com/ROCm/aiter/pull/7206) | [FlyDSL] feat(flydsl pa_decode): expose can_use_flydsl_pa_de... | @ZhiweiYan-96 | open | 2026-10-30 | 2026-12-22 |
| [#7319](https://github.com/ROCm/aiter/pull/7319) | [FlyDSL] Support independent output layouts in gfx1250 PA de... | @zhiding512 | open | 2026-11-02 | 2026-12-22 |
| [#7422](https://github.com/ROCm/aiter/pull/7422) | [FlyDSL] Add opt-in geometry-only PA decode partition prepar... | @zhiding512 | open | 2026-11-04 | 2026-12-22 |
| [#7423](https://github.com/ROCm/aiter/pull/7423) | [FlyDSL] [PA] Avoid unused arrival counters and direct-outpu... | @zhiding512 | open | 2026-11-04 | 2026-12-22 |
| [#7447](https://github.com/ROCm/aiter/pull/7447) | [FlyDSL] Generalize gfx1250 FP8 PA to two and three query ti... | @zhiding512 | open | 2026-11-04 | 2026-12-22 |
| [#8572](https://github.com/ROCm/aiter/pull/8572) | [Triton/Gluon] Add gfx1151 3D-tiled wave32 na3d_flash forwar... | @tangzzycc | open | 2026-11-24 | 2026-12-22 |
| [#8989](https://github.com/ROCm/aiter/pull/8989) | [FlyDSL] [MoE] MegaMoEV2 large_m: pre-reduce the combine per... | @ZhangLirong-amd | open | 2026-12-01 | 2026-12-22 |
| [#9106](https://github.com/ROCm/aiter/pull/9106) | [FlyDSL] [Perf] Stream the GDN MTP verify snapshots on MI355... | @radwivedula | open | 2026-12-03 | 2026-12-22 |
| [#9304](https://github.com/ROCm/aiter/pull/9304) | [FlyDSL] MegaMoEV2 staged prepare: plan the tile metadata on... | @AMD-yanfeiwang | open | 2026-12-05 | 2026-12-22 |
| [#9305](https://github.com/ROCm/aiter/pull/9305) | [FlyDSL] MegaMoEV2 gfx950: EP8 V4.1-Flash large-input plans ... | @AMD-yanfeiwang | open | 2026-12-05 | 2026-12-22 |
| [#9306](https://github.com/ROCm/aiter/pull/9306) | [FlyDSL] MegaMoEV2 large route: spread the plan's tile loop ... | @AMD-yanfeiwang | open | 2026-12-05 | 2026-12-22 |
| [#10008](https://github.com/ROCm/aiter/pull/10008) | [Bugfix] Reject unsupported gfx11 block-FP8 CK MoE stages in... | @Woody-Hu | open | 2026-12-21 | 2026-12-22 |
| [#10013](https://github.com/ROCm/aiter/pull/10013) | [FlyDSL] [CI] [Test] Consolidate op-test CI suites | @fsx950223 | open | 2026-12-21 | 2026-12-22 |
| [#10027](https://github.com/ROCm/aiter/pull/10027) | Keep every compiled FP4 paged MQA logits prefill module | @Jacob0226 | draft | 2026-12-21 | 2026-12-22 |
| [#10051](https://github.com/ROCm/aiter/pull/10051) | [CI] Add gfx1151 (Strix Halo) CI for the ops with a gfx1151 ... | @mgehre-amd | open | 2026-12-21 | 2026-12-22 |
| [#10059](https://github.com/ROCm/aiter/pull/10059) | [FlyDSL] [Perf] MegaMoEInternode: opt-in real_rows bounds th... | @ningding01 | open | 2026-12-21 | 2026-12-22 |
| [#9546](https://github.com/ROCm/aiter/pull/9546) | [HIP] [Bugfix] Fix MLA qh8 single-split decode and planner a... | @kaiyang-1 | open | 2026-12-10 | 2026-12-22 |
| [#5887](https://github.com/ROCm/aiter/pull/5887) | [FlyDSL] [PA] Extend pa decode tile to support Qlen8 and SWA... | @sammysun0711 | open | 2026-09-27 | 2026-12-22 |
| [#5556](https://github.com/ROCm/aiter/pull/5556) | [FlyDSL] [CI] gfx950 FP8 paged-prefill attention with asymme... | @sammysun0711 | open | 2026-09-15 | 2026-12-22 |
| [#8115](https://github.com/ROCm/aiter/pull/8115) | [FlyDSL] [CI] (feat) BF16 unified attention for MiMo V2.6 on... | @damien-lejeune | open | 2026-11-17 | 2026-12-22 |
| [#8979](https://github.com/ROCm/aiter/pull/8979) | [Triton/Gluon] RMSNorm backward: compute dx without rsigma a... | @huizzhan | draft | 2026-12-01 | 2026-12-21 |
| [#8980](https://github.com/ROCm/aiter/pull/8980) | [Triton/Gluon] AdaLN: add a LayerNorm mode and a backward to... | @huizzhan | draft | 2026-12-01 | 2026-12-21 |
| [#9001](https://github.com/ROCm/aiter/pull/9001) | [Triton/Gluon] RoPE cached sbhd forward: share cos and sin o... | @huizzhan | draft | 2026-12-01 | 2026-12-21 |
| [#9371](https://github.com/ROCm/aiter/pull/9371) | [Triton/Gluon] MXFP8 convert: Transformer Engine scale mode ... | @huizzhan | draft | 2026-12-07 | 2026-12-21 |
| [#6397](https://github.com/ROCm/aiter/pull/6397) | Use the FlyDSL BF16 GEMM by default for large untuned gfx125... | @jhinpan | open | 2026-10-11 | 2026-12-21 |
| [#9485](https://github.com/ROCm/aiter/pull/9485) | [Perf] mHC: tuned fused post+pre for 304-CU gfx942 at hidden... | @phambinhfin | open | 2026-12-08 | 2026-12-21 |
| [#10077](https://github.com/ROCm/aiter/pull/10077) | [Gluon] Optimize small-M cluster split-K GEMM with direct re... | @erizheng-amd | draft | 2026-12-21 | 2026-12-21 |
| [#9388](https://github.com/ROCm/aiter/pull/9388) | [Triton/Gluon] [Tune] gfx1250: DeepSeek-V4.1-Flash gemm_a16w... | @Boss2002n | draft | 2026-12-07 | 2026-12-21 |
| [#9348](https://github.com/ROCm/aiter/pull/9348) | [Triton/Gluon] [Tune] gfx1250: GLM-5.3 gemm_a8w8_blockscale_... | @Boss2002n | draft | 2026-12-07 | 2026-12-21 |
| [#9314](https://github.com/ROCm/aiter/pull/9314) | [Triton/Gluon] [Tune] gfx1250: GLM-5.3 gemm_afp4wfp4_preshuf... | @Boss2002n | draft | 2026-12-05 | 2026-12-21 |
| [#7267](https://github.com/ROCm/aiter/pull/7267) | [Triton/Gluon] [gfx1250] a4w4 MoE configs for Qwen3.5-35B-A3... | @Boss2002n | draft | 2026-11-01 | 2026-12-21 |
| [#7268](https://github.com/ROCm/aiter/pull/7268) | [Triton] ep_sort_routing: grid size at run time, no compile ... | @Boss2002n | draft | 2026-11-01 | 2026-12-21 |
| [#7266](https://github.com/ROCm/aiter/pull/7266) | [Triton] ep_sort_routing: barrier before the last-CTA ticket... | @Boss2002n | draft | 2026-11-01 | 2026-12-21 |
| [#10076](https://github.com/ROCm/aiter/pull/10076) | [Gluon] Optimize cluster split-K GEMM with configurable buff... | @erizheng-amd | draft | 2026-12-21 | 2026-12-21 |
| [#9928](https://github.com/ROCm/aiter/pull/9928) | [FlyDSL] [Perf] Enable gfx1250 512-thread dual-WG/CU radix t... | @JiaoliangYu | open | 2026-12-18 | 2026-12-21 |
| [#9936](https://github.com/ROCm/aiter/pull/9936) | [HIP] [Perf] Enable silu_and_mul_mxfp8 on gfx1250 | @JiaoliangYu | open | 2026-12-18 | 2026-12-21 |
| [#9246](https://github.com/ROCm/aiter/pull/9246) | [Triton/Gluon] [Bugfix] gather_kv_b_proj: Use one stage on g... | @Bye-legumes | open | 2026-12-04 | 2026-12-21 |
| [#9967](https://github.com/ROCm/aiter/pull/9967) | [FlyDSL] [Perf] 8-wave a8w8 GEMM: SwiGLU epilogue | @eppaneamd | draft | 2026-12-19 | 2026-12-21 |
| [#10067](https://github.com/ROCm/aiter/pull/10067) | [FlyDSL] Fused all-reduce + RMSNorm improvements | @vpietila-amd | draft | 2026-12-21 | 2026-12-21 |
| [#9618](https://github.com/ROCm/aiter/pull/9618) | [Triton/Gluon] Use a finite clamp for the softmax exponent s... | @hyjuunn | open | 2026-12-11 | 2026-12-21 |
| [#8241](https://github.com/ROCm/aiter/pull/8241) | [Triton/Gluon] Tune gfx1151 pa_decode launch and dispatch | @klin-amd | open | 2026-11-18 | 2026-12-21 |
| [#5745](https://github.com/ROCm/aiter/pull/5745) | [HIP] Guard GroupNorm vectorization at channel boundaries | @UD-mmcminn | open | 2026-09-22 | 2026-12-21 |
| [#9460](https://github.com/ROCm/aiter/pull/9460) | [FlyDSL] [HIP] [JIT] [Perf] Decode Top-K: per-card tuned bac... | @JH-Leon-KIM-AMD | open | 2026-12-08 | 2026-12-21 |
| [#6580](https://github.com/ROCm/aiter/pull/6580) | [MHA] Tune MHA forward across every backend on the shared tu... | @amd-bartgips | draft | 2026-10-15 | 2026-12-21 |
| [#5762](https://github.com/ROCm/aiter/pull/5762) | [FlyDSL] [JIT] [CI] [MHA] Route MHA forward through a tuned ... | @amd-bartgips | open | 2026-09-22 | 2026-12-21 |
| [#9962](https://github.com/ROCm/aiter/pull/9962) | [FlyDSL] MegaMoEV2: skew/crossover/W1-cache tuning, D=4608 f... | @samremes | open | 2026-12-18 | 2026-12-21 |
| [#9954](https://github.com/ROCm/aiter/pull/9954) | [FlyDSL] MegaMoEV2: add native quant="a8w8" (MXFP8 x MXFP8) ... | @samremes | open | 2026-12-18 | 2026-12-21 |
| [#8280](https://github.com/ROCm/aiter/pull/8280) | [Triton/Gluon] [Perf] Tune gfx1150 pa_decode MHA and GQA dis... | @klin-amd | open | 2026-11-19 | 2026-12-21 |
| [#9678](https://github.com/ROCm/aiter/pull/9678) | [FlyDSL] [Perf] HC gated residual split-K: packed decode wei... | @LiuYinfeng01 | draft | 2026-12-14 | 2026-12-21 |
| [#10029](https://github.com/ROCm/aiter/pull/10029) | Spread V4.1-Flash A8W4 EP8 256-row shared GEMM1 across XCDs | @Jacob0226 | draft | 2026-12-21 | 2026-12-21 |
| [#10028](https://github.com/ROCm/aiter/pull/10028) | Keep fp8_qk_decode_64 at two waves a SIMD under clang 23 | @Jacob0226 | draft | 2026-12-21 | 2026-12-21 |
| [#9631](https://github.com/ROCm/aiter/pull/9631) | [ASM] [Bugfix] mla_a8w8_qh64_qseqlen1_gqaratio64: wait for t... | @jgong5 | open | 2026-12-12 | 2026-12-21 |
| [#9976](https://github.com/ROCm/aiter/pull/9976) | [ASM] [Bugfix] gfx942 I8gemm bf16 perTokenI8 BpreShuffle 112... | @jgong5 | open | 2026-12-19 | 2026-12-21 |
| [#9630](https://github.com/ROCm/aiter/pull/9630) | [ASM] [Bugfix] pa_bf16_noquant_gqa16_1tg_4w: retire the bloc... | @jgong5 | open | 2026-12-12 | 2026-12-21 |
| [#9377](https://github.com/ROCm/aiter/pull/9377) | [HIP] [Bugfix] Reject page sizes above 1 in the gfx942 bf16 ... | @jgong5 | open | 2026-12-07 | 2026-12-21 |
| [#9351](https://github.com/ROCm/aiter/pull/9351) | [HIP] [Bugfix] Reject page sizes above 1 in the gfx950 asm M... | @jgong5 | open | 2026-12-07 | 2026-12-21 |
| [#9331](https://github.com/ROCm/aiter/pull/9331) | [FlyDSL] [Bugfix] MXMOE GEMM2 scatter: barrier before the od... | @jgong5 | open | 2026-12-06 | 2026-12-21 |
| [#7764](https://github.com/ROCm/aiter/pull/7764) | [JIT] Bind load_hip_runtime to the HIP runtime already loade... | @Ragua1 | open | 2026-11-10 | 2026-12-21 |
| [#9579](https://github.com/ROCm/aiter/pull/9579) | [HIP] Avoid LDS bank conflicts in situv2_and_mul_quant_kerne... | @djsaunde | open | 2026-12-11 | 2026-12-21 |
| [#4782](https://github.com/ROCm/aiter/pull/4782) | [gfx950][FlyDSL] Add direct dense A4W4 MXFP4 GEMM | @LiuYinfeng01 | draft | 2026-08-16 | 2026-12-21 |
| [#9762](https://github.com/ROCm/aiter/pull/9762) | [FlyDSL] Decline batch prefill calls that the ASM CSV accept... | @MiloLurati | open | 2026-12-15 | 2026-12-21 |
| [#9857](https://github.com/ROCm/aiter/pull/9857) | [HIP] [ASM] [JIT] Dispatch gfx950 batch prefill ASM kernels ... | @MiloLurati | open | 2026-12-17 | 2026-12-21 |
| [#9959](https://github.com/ROCm/aiter/pull/9959) | [FlyDSL] MegaMoEV2: opt-in INT4 combine wire codec (combine_... | @samremes | open | 2026-12-18 | 2026-12-21 |
| [#9961](https://github.com/ROCm/aiter/pull/9961) | [FlyDSL] MegaMoEV2: generalize large_m streaming RetMerge to... | @samremes | open | 2026-12-18 | 2026-12-21 |
| [#9960](https://github.com/ROCm/aiter/pull/9960) | [FlyDSL] MegaMoEV2: fuse post-combine RMSNorm / Add+RMSNorm ... | @samremes | open | 2026-12-18 | 2026-12-21 |
| [#10037](https://github.com/ROCm/aiter/pull/10037) | [Build] Extend gfx1250 build coverage and add a BF16 smoke t... | @zufayu | draft | 2026-12-21 | 2026-12-21 |
| [#9896](https://github.com/ROCm/aiter/pull/9896) | [HIP] [ASM] [OPUS] gfx950 FP8 sparse prefill on vLLM paged K... | @AviralGoelAMD | open | 2026-12-18 | 2026-12-21 |
| [#9506](https://github.com/ROCm/aiter/pull/9506) | [Config] [Perf] dsv4 bpreshuffle: retune gfx950 M=192 N=7168... | @bingxche | open | 2026-12-09 | 2026-12-21 |
| [#7762](https://github.com/ROCm/aiter/pull/7762) | [Kimi-K3] Tune a8w8 bpreshuffle 6144x7168 prefill buckets on... | @jakki-amd | open | 2026-11-10 | 2026-12-21 |
| [#10039](https://github.com/ROCm/aiter/pull/10039) | ci: build ROCm 10.3 wheels from the GA SDK (hold until 10.3 ... | @zufayu | draft | 2026-12-21 | 2026-12-21 |
| [#6743](https://github.com/ROCm/aiter/pull/6743) | [HIP] [JIT] [Kernel] Add HipKittens H32 sparse MLA for gfx95... | @willhu-jpg | open | 2026-10-20 | 2026-12-21 |
| [#8010](https://github.com/ROCm/aiter/pull/8010) | [HIP] [JIT] Fuse gfx950 FP8 MQA prefill logits and exact top... | @sumin-hong | open | 2026-11-16 | 2026-12-21 |
| [#6390](https://github.com/ROCm/aiter/pull/6390) | [HIP] [JIT] [Build] gfx1201: SageAttention forward (INT8 QK,... | @Shan2L | open | 2026-10-10 | 2026-12-21 |
| [#9043](https://github.com/ROCm/aiter/pull/9043) | [HIP] gfx1201 Sage attention: hand-scheduled core kernel in ... | @Shan2L | draft | 2026-12-02 | 2026-12-21 |
| [#10036](https://github.com/ROCm/aiter/pull/10036) | [ASM] gfx1201: Sol sparse attention code object | @Shan2L | draft | 2026-12-21 | 2026-12-21 |
| [#10035](https://github.com/ROCm/aiter/pull/10035) | [HIP] gfx1201: Sol sparse attention | @Shan2L | draft | 2026-12-21 | 2026-12-21 |
| [#10034](https://github.com/ROCm/aiter/pull/10034) | [ASM] gfx1201: SageAttention forward code object | @Shan2L | draft | 2026-12-21 | 2026-12-21 |
| [#10033](https://github.com/ROCm/aiter/pull/10033) | [Shadow of #6390] gfx1201: SageAttention forward (INT8 QK, F... | @Shan2L | draft | 2026-12-21 | 2026-12-21 |
| [#8755](https://github.com/ROCm/aiter/pull/8755) | [KDA] Recurrence-level KDA API with chunkwise CP and a Megat... | @huizzhan | draft | 2026-11-26 | 2026-12-21 |
| [#9544](https://github.com/ROCm/aiter/pull/9544) | Fuse mHC gate completion and RMSNorm on 80-CU gfx942 | @ZhiweiYan-96 | open | 2026-12-10 | 2026-12-21 |
| [#9519](https://github.com/ROCm/aiter/pull/9519) | [FlyDSL] Mla gfx950 flydsl qh64 decode | @IzacharyI | open | 2026-12-09 | 2026-12-21 |
| [#9817](https://github.com/ROCm/aiter/pull/9817) | [Triton/Gluon] [Perf] gfx942: pa_prefill_sparse reads two KV... | @LiuYinfeng01 | open | 2026-12-16 | 2026-12-21 |
| [#9704](https://github.com/ROCm/aiter/pull/9704) | [Triton/Gluon] [Config] gfx950 gemm_afp4wfp4: eliminate VGPR... | @AviralGoelAMD | open | 2026-12-14 | 2026-12-21 |
| [#9635](https://github.com/ROCm/aiter/pull/9635) | [Triton/Gluon] [Config] gfx950 gemm_afp4wfp4: eliminate VGPR... | @AviralGoelAMD | open | 2026-12-12 | 2026-12-21 |
| [#9051](https://github.com/ROCm/aiter/pull/9051) | [Triton/Gluon] gfx950: small-M Gluon gemm_a16w16 kernel for ... | @rbrugaro-amd | open | 2026-12-02 | 2026-12-21 |
| [#9245](https://github.com/ROCm/aiter/pull/9245) | [Triton/Gluon] Improve model benchmarking tool coverage | @brunomazzottiamd | open | 2026-12-04 | 2026-12-21 |
| [#9282](https://github.com/ROCm/aiter/pull/9282) | [Triton/Gluon] Optimize UA2D k4v4pt | @lburzawa | open | 2026-12-05 | 2026-12-21 |
| [#9729](https://github.com/ROCm/aiter/pull/9729) | [Triton/Gluon] [Perf] gfx950 unified attention: BF16-Q + FP8... | @andyluo7 | open | 2026-12-14 | 2026-12-21 |
| [#9269](https://github.com/ROCm/aiter/pull/9269) | [Triton/Gluon] gfx950 unified attention: scale FP8 P to 256 | @mawong-amd | open | 2026-12-04 | 2026-12-21 |
| [#9370](https://github.com/ROCm/aiter/pull/9370) | [Triton/Gluon] [Bugfix] pa_decode: 64-bit KV page offsets to... | @klin-amd | open | 2026-12-07 | 2026-12-21 |
| [#8609](https://github.com/ROCm/aiter/pull/8609) | [CK] [Perf] Deterministic slice-K a8w8 blockscale kernels fo... | @AndreasKaratzas | open | 2026-11-24 | 2026-12-21 |
| [#9983](https://github.com/ROCm/aiter/pull/9983) | [Triton/Gluon] [Feature] moe_gemm_a8w4: fused clamped square... | @shailensobhee | open | 2026-12-19 | 2026-12-21 |
| [#9214](https://github.com/ROCm/aiter/pull/9214) | [Triton/Gluon] [Perf] Fuse grouped RMSNorm and the attention... | @junhaha666 | open | 2026-12-04 | 2026-12-21 |
| [#9278](https://github.com/ROCm/aiter/pull/9278) | [Triton/Gluon] [Kernel] gfx950: fused all-reduce + RMSNorm +... | @amd-jrosas | open | 2026-12-04 | 2026-12-21 |
| [#9016](https://github.com/ROCm/aiter/pull/9016) | [Triton/Gluon] [gfx1201] Add D_LEQ_256 decode buckets and tu... | @Zhu-Jingwen | open | 2026-12-01 | 2026-12-21 |
| [#9687](https://github.com/ROCm/aiter/pull/9687) | [Triton/Gluon] [Perf] unified_attention: don't specialize nu... | @amd-mghanimi | open | 2026-12-14 | 2026-12-21 |
| [#9146](https://github.com/ROCm/aiter/pull/9146) | [Triton/Gluon] unified_attention: one query block per short ... | @ajassani | open | 2026-12-03 | 2026-12-21 |
| [#9669](https://github.com/ROCm/aiter/pull/9669) | [Triton/Gluon] Tune gfx1201 MHA forward pe configs | @klin-amd | open | 2026-12-13 | 2026-12-21 |
| [#9560](https://github.com/ROCm/aiter/pull/9560) | [Triton/Gluon] fix(attention): scale sparse decode scores af... | @ZhiweiYan-96 | open | 2026-12-10 | 2026-12-21 |
| [#9627](https://github.com/ROCm/aiter/pull/9627) | [Triton/Gluon] [Perf] Tune gfx1250 Gluon a16w16 and Triton a... | @amd-jrosas | open | 2026-12-12 | 2026-12-21 |
| [#9068](https://github.com/ROCm/aiter/pull/9068) | [Triton/Gluon] Add fused cluster split-K for gfx1250 A16W16 ... | @AlexAUT | open | 2026-12-02 | 2026-12-21 |
| [#9248](https://github.com/ROCm/aiter/pull/9248) | [Triton/Gluon] [CI] [gfx1250] gemm_afp4wfp4_preshuffle: run ... | @azaidy | open | 2026-12-04 | 2026-12-21 |
| [#9822](https://github.com/ROCm/aiter/pull/9822) | [Triton/Gluon] [Config] Add more tuning configs for 96cu KIM... | @erizheng-amd | open | 2026-12-16 | 2026-12-21 |
| [#9632](https://github.com/ROCm/aiter/pull/9632) | [Triton/Gluon] [Config] Add gfx1151 fused_gemm_a16w16_mul_ad... | @klin-amd | open | 2026-12-12 | 2026-12-21 |
| [#9709](https://github.com/ROCm/aiter/pull/9709) | [Triton/Gluon] Tune Muse Spark Router GEMM | @farlukas | open | 2026-12-14 | 2026-12-21 |
| [#9743](https://github.com/ROCm/aiter/pull/9743) | [Triton/Gluon] [GDR] Optimize fused_rearrange_sigmoid_gdr de... | @victrgao | open | 2026-12-15 | 2026-12-21 |
| [#9628](https://github.com/ROCm/aiter/pull/9628) | [Triton/Gluon] [Config] [Perf] Tune gfx1250 Gluon a4w4 MoE f... | @amd-jrosas | open | 2026-12-12 | 2026-12-21 |
| [#9535](https://github.com/ROCm/aiter/pull/9535) | [Triton/Gluon] Add gfx1250 Gluon LDS/TDM forward kernel for ... | @NimitPtl | open | 2026-12-10 | 2026-12-21 |
| [#8235](https://github.com/ROCm/aiter/pull/8235) | [FlyDSL] [JIT] [CI] Use the full-chip tuned tiles for conv3d... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-21 |
| [#8230](https://github.com/ROCm/aiter/pull/8230) | [FlyDSL] [JIT] [CI] Use the full-chip tuned rows for A6W6, A... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-21 |
| [#8234](https://github.com/ROCm/aiter/pull/8234) | [FlyDSL] [JIT] [CI] Use the full-chip tuned rows for IQ2R GL... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-21 |
| [#8237](https://github.com/ROCm/aiter/pull/8237) | [OPUS] [FlyDSL] [JIT] Use the full-chip tuned rows for OPUS ... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-21 |
| [#8236](https://github.com/ROCm/aiter/pull/8236) | [FlyDSL] [JIT] [CI] Use the full-chip tuned BV for chunk GDN... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-21 |
| [#8231](https://github.com/ROCm/aiter/pull/8231) | [FlyDSL] [JIT] [CI] Use the full-chip tuned rows for BF16 GE... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-21 |
| [#8238](https://github.com/ROCm/aiter/pull/8238) | [FlyDSL] [JIT] [CI] [MHC] Use the full-chip tuned policy for... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-21 |
| [#8232](https://github.com/ROCm/aiter/pull/8232) | [FlyDSL] [JIT] [CI] [MoE] Use the full-chip tuned rows for f... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-21 |
| [#8233](https://github.com/ROCm/aiter/pull/8233) | [FlyDSL] [JIT] [CI] [Attention] Use the full-chip tuned rows... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-21 |
| [#8228](https://github.com/ROCm/aiter/pull/8228) | [FlyDSL] [JIT] [CI] Use the full-chip tuned rows for A4W4 GE... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-21 |
| [#8227](https://github.com/ROCm/aiter/pull/8227) | [FlyDSL] [JIT] [CI] Use the full-chip tuned rows for MXFP8 a... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-21 |
| [#8229](https://github.com/ROCm/aiter/pull/8229) | [OPUS] [FlyDSL] [JIT] Use the full-chip tuned rows for the M... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-21 |
| [#9919](https://github.com/ROCm/aiter/pull/9919) | [FlyDSL] [Bugfix] Fix s1f_stage1 flag_load npes>4 check and ... | @JiaoliangYu | open | 2026-12-18 | 2026-12-21 |
| [#9280](https://github.com/ROCm/aiter/pull/9280) | [JIT] [Bugfix] Import aiter when AITER_JIT_DIR is read-only ... | @Arist12 | open | 2026-12-05 | 2026-12-21 |
| [#9357](https://github.com/ROCm/aiter/pull/9357) | [FlyDSL] [Bugfix] Split-qkv causal conv1d: read x with its t... | @Arist12 | open | 2026-12-07 | 2026-12-21 |
| [#9840](https://github.com/ROCm/aiter/pull/9840) | [FlyDSL] [Perf] radix top-k: keep the LDS counter increment ... | @yuzhouo7 | open | 2026-12-17 | 2026-12-21 |
| [#9343](https://github.com/ROCm/aiter/pull/9343) | [ASM] [Bugfix] Wait for the A-scale LDS reads before the bar... | @jgong5 | open | 2026-12-07 | 2026-12-21 |
| [#4863](https://github.com/ROCm/aiter/pull/4863) | [ASM] [FlyDSL] [Kernel][Feature] Add Kimi-K3 AttnResidual sc... | @nehaprakriya | open | 2026-08-19 | 2026-12-21 |
| [#4864](https://github.com/ROCm/aiter/pull/4864) | [ASM] [FlyDSL] perf(flydsl): tuned BF16 TN GEMM for Kimi-K3 ... | @nehaprakriya | open | 2026-08-19 | 2026-12-21 |
| [#4999](https://github.com/ROCm/aiter/pull/4999) | [Triton/Gluon] Fix AMDGCN codegen abort in fp8_mqa_logits pa... | @kzjeef | open | 2026-08-25 | 2026-12-21 |
| [#5024](https://github.com/ROCm/aiter/pull/5024) | [HIP] [CK] [CI] Add MHA forward tuning scripts and kernel-in... | @huishi-hs | open | 2026-08-26 | 2026-12-21 |
| [#5090](https://github.com/ROCm/aiter/pull/5090) | [Triton/Gluon] [Bugfix] fwd_decode: only one K-block program... | @mark14wu | open | 2026-08-28 | 2026-12-21 |
| [#5141](https://github.com/ROCm/aiter/pull/5141) | [CK] [FlyDSL] FP8 block-scale B-preshuffle GEMM and tuned Qw... | @RElbers | open | 2026-08-31 | 2026-12-21 |
| [#5159](https://github.com/ROCm/aiter/pull/5159) | [Config] gptoss bf16 tuned gemm: drop the losing large-M QKV... | @alexnails | open | 2026-09-01 | 2026-12-21 |
| [#5163](https://github.com/ROCm/aiter/pull/5163) | [gfx1250] feat(mega_moe): add operand init modes and b2b tim... | @arakowsk-amd | open | 2026-09-01 | 2026-12-21 |
| [#5211](https://github.com/ROCm/aiter/pull/5211) | [ASM] [HIP] fix(mla): mark bf16 mla_pfl prefill CSV/lookup a... | @amd-yashagar | open | 2026-09-02 | 2026-12-21 |
| [#5220](https://github.com/ROCm/aiter/pull/5220) | [HIP] pa_sparse_prefill: address out with its own strides | @kevin-mii | open | 2026-09-03 | 2026-12-21 |
| [#5269](https://github.com/ROCm/aiter/pull/5269) | [HIP] [OPUS] [CI] fix(jit): baton liveness is undecidable fr... | @ThomasNing | open | 2026-09-03 | 2026-12-21 |
| [#5358](https://github.com/ROCm/aiter/pull/5358) | [HIP] [FlyDSL] [JIT] Add a6w4 preshuffle GEMM from FlyDSL | @amd-satre | open | 2026-09-08 | 2026-12-21 |
| [#5563](https://github.com/ROCm/aiter/pull/5563) | [JIT] Undefine __HIP_NO_HALF_{OPERATORS,CONVERSIONS}__ in CO... | @MohitAMD | open | 2026-09-15 | 2026-12-21 |
| [#5588](https://github.com/ROCm/aiter/pull/5588) | [FlyDSL] remove g2l for ep and accepts local_expert_hash as ... | @yadaish | open | 2026-09-16 | 2026-12-21 |
| [#5742](https://github.com/ROCm/aiter/pull/5742) | Guard unsupported layouts in unary operator dispatch | @UD-mmcminn | open | 2026-09-22 | 2026-12-21 |
| [#5767](https://github.com/ROCm/aiter/pull/5767) | [HIP] Mask partial vectors in sampling kernels | @UD-mmcminn | open | 2026-09-22 | 2026-12-21 |
| [#5779](https://github.com/ROCm/aiter/pull/5779) | [HIP] [JIT] Remove unintended CK dependency from plain top-k | @UD-mmcminn | open | 2026-09-23 | 2026-12-21 |
| [#5787](https://github.com/ROCm/aiter/pull/5787) | [HIP] Enable CK fmha LLC head grouping on RDNA (batch mode) | @qiangpan2 | open | 2026-09-23 | 2026-12-21 |
| [#5882](https://github.com/ROCm/aiter/pull/5882) | [FlyDSL] [MLA] DeepSeek-V4 fp8 MLA decode (v4 nm) in one Fly... | @AMD-yanfeiwang | open | 2026-09-27 | 2026-12-21 |
| [#5893](https://github.com/ROCm/aiter/pull/5893) | [HIP] fix(mla): stop gfx950 MLA decode from reading wrong KV... | @vanshbhatia-amd | open | 2026-09-27 | 2026-12-21 |
| [#5955](https://github.com/ROCm/aiter/pull/5955) | [HIP] [JIT] Fuse six-way split-K reduction and q/KV RMSNorm | @heslami | open | 2026-09-29 | 2026-12-21 |
| [#6108](https://github.com/ROCm/aiter/pull/6108) | [Triton/Gluon] Add non-causal support to unified attention | @amd-xavierwang | open | 2026-10-02 | 2026-12-21 |
| [#6111](https://github.com/ROCm/aiter/pull/6111) | [op_tests] test_gemm_a8w8_blockscale: --graph/--graph-replay... | @arakowsk-amd | open | 2026-10-02 | 2026-12-21 |
| [#6139](https://github.com/ROCm/aiter/pull/6139) | [ASM] [Bugfix] Scale gfx942 v3 FP8 FMHA probabilities before... | @akshatvishu | open | 2026-10-04 | 2026-12-21 |
| [#6141](https://github.com/ROCm/aiter/pull/6141) | [CI] [gfx950] Execute pytest regressions in standard shards ... | @chandankumr | open | 2026-10-05 | 2026-12-21 |
| [#6236](https://github.com/ROCm/aiter/pull/6236) | [FlyDSL] TP2 quick all-reduce through a passive xGMI relay | @samremes | open | 2026-10-07 | 2026-12-21 |
| [#6295](https://github.com/ROCm/aiter/pull/6295) | fix(fused_moe): rank get_block_size_M candidates by useful w... | @jiaweche | open | 2026-10-09 | 2026-12-21 |
| [#6509](https://github.com/ROCm/aiter/pull/6509) | [Config] Add gfx950 bf16 GEMM tunings for Qwen3 480B shapes | @jbelloncastro | open | 2026-10-14 | 2026-12-21 |
| [#9691](https://github.com/ROCm/aiter/pull/9691) | [FlyDSL] FlyDSL unified attention for Qwen3.8 shapes on gfx9... | @johannes-graner | open | 2026-12-14 | 2026-12-21 |
| [#9981](https://github.com/ROCm/aiter/pull/9981) | [FlyDSL] [Feature] Add a MoE decode routing + expert sort op... | @radwivedula | open | 2026-12-19 | 2026-12-21 |
| [#9984](https://github.com/ROCm/aiter/pull/9984) | [FlyDSL] [Feature] Paged FP8-KV prefill attention with bf16 ... | @radwivedula | open | 2026-12-19 | 2026-12-21 |
| [#9987](https://github.com/ROCm/aiter/pull/9987) | [FlyDSL] [Feature] Fused expert-parallel ReLU² MoE with per-... | @radwivedula | open | 2026-12-19 | 2026-12-21 |
| [#9926](https://github.com/ROCm/aiter/pull/9926) | [Config] [Perf] Qwen3.8-Flash-Next FP8 gfx950: CK block_m 64... | @chao-xu-spec | open | 2026-12-18 | 2026-12-21 |
| [#7364](https://github.com/ROCm/aiter/pull/7364) | [Triton/Gluon] [gfx1250] Add WG cluster stream-k GEMM `gemm_... | @xiaohuguo2023 | open | 2026-11-02 | 2026-12-20 |
| [#8972](https://github.com/ROCm/aiter/pull/8972) | [Triton/Gluon] [Perf] Tune gfx1100 PA decode dispatch for MH... | @klin-amd | open | 2026-12-01 | 2026-12-20 |
| [#9872](https://github.com/ROCm/aiter/pull/9872) | [HIP] [ASM] [gfx1250] TAP-optimized MXFP8 and MXFP4 persiste... | @Wanzizhu | open | 2026-12-17 | 2026-12-20 |
| [#9126](https://github.com/ROCm/aiter/pull/9126) | [Config] [Perf] Tune Muse Spark Open BF16 GEMMs on gfx1250 | @amd-ruitang3 | open | 2026-12-03 | 2026-12-20 |
| [#6919](https://github.com/ROCm/aiter/pull/6919) | [FlyDSL] [JIT] Add Mamba-2 SSD chunked scan for RDNA3 and RD... | @kashif | open | 2026-10-25 | 2026-12-20 |
| [#7691](https://github.com/ROCm/aiter/pull/7691) | [Config] [MoE] [gfx950] MXFP4 TP1 rows for Qwen3.5-397B and ... | @ZhengGong-amd | open | 2026-11-10 | 2026-12-20 |
| [#8108](https://github.com/ROCm/aiter/pull/8108) | [Triton/Gluon] [Config] [Perf] Replace seeded gfx1151 gemm_a... | @Woody-Hu | open | 2026-11-17 | 2026-12-20 |
| [#8315](https://github.com/ROCm/aiter/pull/8315) | [ASM] MXFP4 MoE stage-2 t1: parametric shape + hook the v2 s... | @sahirema | open | 2026-11-19 | 2026-12-20 |
| [#8323](https://github.com/ROCm/aiter/pull/8323) | [Triton/Gluon] [Config] [Perf] gfx950: tune gemm_afp4wfp4_pr... | @amd-jrosas | open | 2026-11-19 | 2026-12-20 |
| [#8346](https://github.com/ROCm/aiter/pull/8346) | [Triton/Gluon] [Perf] Tune fused_silu_mul_fp8_per_tensor_sta... | @amd-jrosas | open | 2026-11-20 | 2026-12-20 |
| [#8834](https://github.com/ROCm/aiter/pull/8834) | [HIP] [OPUS] [JIT] [Bugfix] Fall back when a tuned row names... | @demonsan | open | 2026-11-27 | 2026-12-20 |
| [#9192](https://github.com/ROCm/aiter/pull/9192) | [k3-455-dev] fix(rope): RotaryEmbedding.forward_triton with ... | @zejunchen-zejun | open | 2026-12-04 | 2026-12-20 |
| [#8787](https://github.com/ROCm/aiter/pull/8787) | [Triton/Gluon] Add gfx1100 MHA forward configs and optional ... | @klin-amd | open | 2026-11-26 | 2026-12-20 |
| [#8639](https://github.com/ROCm/aiter/pull/8639) | [Triton/Gluon] [Attention] Deterministic sink gradient in th... | @Z-Y00 | open | 2026-11-25 | 2026-12-20 |
| [#8416](https://github.com/ROCm/aiter/pull/8416) | [Triton/Gluon] [Perf] Add an optional out argument to the MH... | @phambinhfin | open | 2026-11-21 | 2026-12-20 |
| [#8320](https://github.com/ROCm/aiter/pull/8320) | [Triton/Gluon] [GFX12] UA3D Tunning for real number of CUs | @k50112113 | open | 2026-11-19 | 2026-12-20 |
| [#8089](https://github.com/ROCm/aiter/pull/8089) | [Triton/Gluon] unified_attention decode one query block per ... | @amd-mghanimi | open | 2026-11-17 | 2026-12-20 |
| [#8952](https://github.com/ROCm/aiter/pull/8952) | [Triton/Gluon] gfx942 unified_attention: configs for head 64... | @vpremseth23 | open | 2026-11-30 | 2026-12-20 |
| [#8505](https://github.com/ROCm/aiter/pull/8505) | [Triton/Gluon] [gfx1250] Batched mxfp8 GEMM: fused fp8 outpu... | @ahmed-bsod | open | 2026-11-23 | 2026-12-20 |
| [#8873](https://github.com/ROCm/aiter/pull/8873) | [Triton/Gluon] Optimize GFX1250 A4W4 MoE | @farlukas | open | 2026-11-27 | 2026-12-20 |
| [#8768](https://github.com/ROCm/aiter/pull/8768) | [Triton/Gluon] Fix a16wfp4 GEMM NaN flake: mask the b_scales... | @ganyi1996ppo | open | 2026-11-26 | 2026-12-20 |
| [#8110](https://github.com/ROCm/aiter/pull/8110) | [Triton/Gluon] Add scale-only MXFP4 benchmarks and tune gfx9... | @leonling-ll | open | 2026-11-17 | 2026-12-20 |
| [#8009](https://github.com/ROCm/aiter/pull/8009) | [Triton/Gluon] KDA packed decode: fold gate projections on g... | @sumin-hong | open | 2026-11-16 | 2026-12-20 |
| [#8619](https://github.com/ROCm/aiter/pull/8619) | [Triton/Gluon] Implementing depthwise conv on Triton conv2d | @saeid-rostami | open | 2026-11-24 | 2026-12-20 |
| [#8513](https://github.com/ROCm/aiter/pull/8513) | [Triton/Gluon] Optimize GFX1250 MLA Decode | @farlukas | open | 2026-11-23 | 2026-12-20 |
| [#8128](https://github.com/ROCm/aiter/pull/8128) | [Triton/Gluon] Migrate Conv2D/Conv3D benchmarks to rotating ... | @saeid-rostami | open | 2026-11-17 | 2026-12-20 |
| [#8070](https://github.com/ROCm/aiter/pull/8070) | [Triton/Gluon] [gfx1250] fp8_mqa_logits: row-group kernel an... | @omuhamma | open | 2026-11-17 | 2026-12-20 |
| [#8681](https://github.com/ROCm/aiter/pull/8681) | [Triton/Gluon] fused_indexed_gated_residual: reject overlapp... | @Shan2L | open | 2026-11-25 | 2026-12-20 |
| [#8077](https://github.com/ROCm/aiter/pull/8077) | [Triton/Gluon] [Config] Tune the gfx1150 conv2d configs | @klin-amd | open | 2026-11-17 | 2026-12-20 |
| [#8269](https://github.com/ROCm/aiter/pull/8269) | [Triton/Gluon] PA decode: start PS splits on 256-token parti... | @PerryZhang01 | open | 2026-11-19 | 2026-12-20 |
| [#8069](https://github.com/ROCm/aiter/pull/8069) | [Triton/Gluon] [gfx1250] DSA indexer prefill top-k (k=2048) | @omuhamma | open | 2026-11-17 | 2026-12-20 |
| [#8021](https://github.com/ROCm/aiter/pull/8021) | [Triton/Gluon] Capture MiniMax-M3 UTs and reproducible basel... | @Liang-jianhao97 | open | 2026-11-16 | 2026-12-20 |
| [#8125](https://github.com/ROCm/aiter/pull/8125) | [Triton/Gluon] [gfx1250] fused_qk_norm_mrope_cache: A8K4V4PT... | @k50112113 | open | 2026-11-17 | 2026-12-20 |
| [#8798](https://github.com/ROCm/aiter/pull/8798) | [Triton/Gluon] [Config] Add gfx1100 gemm_a8w8 DEFAULT.json | @klin-amd | open | 2026-11-27 | 2026-12-20 |
| [#8888](https://github.com/ROCm/aiter/pull/8888) | [Triton/Gluon] Add gfx1100 fused_gemm_a16w16_mul_add config ... | @klin-amd | open | 2026-11-29 | 2026-12-20 |
| [#8199](https://github.com/ROCm/aiter/pull/8199) | [Triton/Gluon] [Config] gfx1150 Conv3D: prepack and Winograd... | @klin-amd | open | 2026-11-18 | 2026-12-20 |
| [#7629](https://github.com/ROCm/aiter/pull/7629) | [Triton/Gluon] fused_clamp_act_mul: Do not recompile per row... | @eppaneamd | open | 2026-11-08 | 2026-12-20 |
| [#7994](https://github.com/ROCm/aiter/pull/7994) | [Triton/Gluon] Tune gfx1150 MHA forward configs and add opti... | @klin-amd | open | 2026-11-15 | 2026-12-19 |
| [#7564](https://github.com/ROCm/aiter/pull/7564) | [Triton/Gluon] gfx950: add opt-in ping-pong Gluon kernel for... | @nidal567 | open | 2026-11-06 | 2026-12-19 |
| [#8447](https://github.com/ROCm/aiter/pull/8447) | [Triton/Gluon] [Perf] Do not specialize the MHA forward on b... | @phambinhfin | open | 2026-11-22 | 2026-12-19 |
| [#7637](https://github.com/ROCm/aiter/pull/7637) | [Triton/Gluon] gemm_a16w16_atomic: fix wrong results when th... | @klin-amd | open | 2026-11-09 | 2026-12-19 |
| [#6710](https://github.com/ROCm/aiter/pull/6710) | [Triton/Gluon] Add fused_layernorm_indexed_adaln for diffusi... | @klin-amd | open | 2026-10-20 | 2026-12-19 |
| [#6986](https://github.com/ROCm/aiter/pull/6986) | [Triton/Gluon] batched_gemm_bf16: tile-major grid on gfx1151 | @klin-amd | open | 2026-10-27 | 2026-12-19 |
| [#9980](https://github.com/ROCm/aiter/pull/9980) | [FlyDSL] [Feature] Add finite_only to the one-block radix to... | @SamiAario-AMD | open | 2026-12-19 | 2026-12-19 |
| [#9968](https://github.com/ROCm/aiter/pull/9968) | [FlyDSL] [gfx950] Fuse a gate-up SwiGLU epilogue into the ha... | @eppaneamd | draft | 2026-12-19 | 2026-12-19 |
| [#9268](https://github.com/ROCm/aiter/pull/9268) | [CK] [Hardware] Skip FP8 instances when building ck_gemm_a8w... | @curvedinf | open | 2026-12-04 | 2026-12-19 |
| [#9275](https://github.com/ROCm/aiter/pull/9275) | [gfx908] Add tuned gfx908 INT8 rows to a8w8_tuned_gemm.csv | @curvedinf | open | 2026-12-04 | 2026-12-19 |
| [#9461](https://github.com/ROCm/aiter/pull/9461) | [FlyDSL] [gfx1250] Add four-stage MegaMoE for EP4 prefill (T... | @yanguahe | open | 2026-12-08 | 2026-12-19 |
| [#9827](https://github.com/ROCm/aiter/pull/9827) | [Perf] Fuse gfx1201 Sage quantization and route eligible Tri... | @klin-amd | draft | 2026-12-16 | 2026-12-19 |
| [#9449](https://github.com/ROCm/aiter/pull/9449) | [FlyDSL] [HIP] [JIT] gemm_a8w4_mxfp8 and gemm_a4w8_mxfp8 on ... | @huizzhan | open | 2026-12-08 | 2026-12-19 |
| [#9970](https://github.com/ROCm/aiter/pull/9970) | [HIP] [Perf] MHA v4: MXFP6 hd128 quantize chain in two launc... | @eppaneamd | draft | 2026-12-19 | 2026-12-19 |
| [#8092](https://github.com/ROCm/aiter/pull/8092) | [FlyDSL] DSR1 EP4 fused-shared: uncap S1F at top-9 and retun... | @XingerZhu | open | 2026-11-17 | 2026-12-19 |
| [#8736](https://github.com/ROCm/aiter/pull/8736) | [ASM] [HIP] [FlyDSL] Optimize gfx1250 PS1 FP8 MLA decode for... | @xiangM99 | open | 2026-11-26 | 2026-12-19 |
| [#8973](https://github.com/ROCm/aiter/pull/8973) | [HIP] [OPUS] Qr reduce scatter route fold | @peizhang56 | open | 2026-12-01 | 2026-12-19 |
| [#7567](https://github.com/ROCm/aiter/pull/7567) | [FlyDSL] [Bugfix] Fix MoE XCD swizzle on grids not divisible... | @eppaneamd | open | 2026-11-06 | 2026-12-19 |
| [#9050](https://github.com/ROCm/aiter/pull/9050) | [ASM] [HIP] [JIT] [gfx1250] Add Muse Spark FP8 paged attenti... | @fangche123 | open | 2026-12-02 | 2026-12-19 |
| [#9103](https://github.com/ROCm/aiter/pull/9103) | HSTU bwd: fix the prologue LDS race by zeroing the Q/dO tile... | @hellozhuo-amd | open | 2026-12-02 | 2026-12-19 |
| [#9966](https://github.com/ROCm/aiter/pull/9966) | [HIP] [Perf] MHA v4: MXFP8 hd128 quantize chain in three lau... | @eppaneamd | draft | 2026-12-18 | 2026-12-18 |
| [#9952](https://github.com/ROCm/aiter/pull/9952) | [HIP] [OPUS] mqa_logits_mxfp4 on MI455X: block-strided KV pl... | @eky-amd | draft | 2026-12-18 | 2026-12-18 |
| [#9953](https://github.com/ROCm/aiter/pull/9953) | [Triton/Gluon] pa_mqa_logits_mxfp4: let build_candidate_gath... | @eky-amd | draft | 2026-12-18 | 2026-12-18 |
| [#7752](https://github.com/ROCm/aiter/pull/7752) | [Config] [Perf] Retune gfx942 Qwen3.8-27B a8w8 blockscale de... | @phambinhfin | open | 2026-11-10 | 2026-12-18 |
| [#9385](https://github.com/ROCm/aiter/pull/9385) | [FlyDSL] MXFP6 MoE tuner, tuned config and AOT prebuild for ... | @msaffari-amd | draft | 2026-12-07 | 2026-12-18 |
| [#7011](https://github.com/ROCm/aiter/pull/7011) | [FlyDSL] [JIT] GEMM bf16 gfx942 | @damien-lejeune | open | 2026-10-27 | 2026-12-18 |
| [#9948](https://github.com/ROCm/aiter/pull/9948) | [HIP] [JIT] Tianxing/ballot indexer topk only | @Chi-Chu319 | draft | 2026-12-18 | 2026-12-18 |
| [#7819](https://github.com/ROCm/aiter/pull/7819) | [FlyDSL] route sequence-parallel reduce-scatter / all-gather... | @eppaneamd | open | 2026-11-11 | 2026-12-18 |
| [#9622](https://github.com/ROCm/aiter/pull/9622) | [FlyDSL] [Perf] pa_decode_plan: single-warp DPP minimax, ful... | @samremes | draft | 2026-12-11 | 2026-12-18 |
| [#8273](https://github.com/ROCm/aiter/pull/8273) | [FlyDSL] [HIP] [gfx1250] Optimize native MXFP8 GEMM across M... | @XiaobingSuper | open | 2026-11-19 | 2026-12-18 |
| [#9942](https://github.com/ROCm/aiter/pull/9942) | [Tune] Score close fmoe candidates on three routings and dro... | @a-canadasruiz | draft | 2026-12-18 | 2026-12-18 |
| [#9941](https://github.com/ROCm/aiter/pull/9941) | [FlyDSL] Add a unified gfx950 FHMoE tuner for DeepSeek V4 an... | @a-canadasruiz | draft | 2026-12-18 | 2026-12-18 |
| [#9937](https://github.com/ROCm/aiter/pull/9937) | [Perf] KDA decode: run the single-launch Gluon decode on gfx... | @phambinhfin | draft | 2026-12-18 | 2026-12-18 |
| [#8778](https://github.com/ROCm/aiter/pull/8778) | [FlyDSL] [CK] [HIP] [gfx1250] K3 TP1 a8w8 GEMM: compute N ta... | @aoli26 | open | 2026-11-26 | 2026-12-18 |
| [#6218](https://github.com/ROCm/aiter/pull/6218) | [FlyDSL] [CK] FlyDSL A4W4 decode GEMM for M<=16 on gfx950 | @johannes-graner | open | 2026-10-07 | 2026-12-18 |
| [#9786](https://github.com/ROCm/aiter/pull/9786) | [Triton/Gluon] [gfx950] Ergo BF16-Q/FP8-KV & non-causal SW u... | @vgokhale | open | 2026-12-16 | 2026-12-18 |
| [#6123](https://github.com/ROCm/aiter/pull/6123) | [FlyDSL] fp8 unified attention for gfx942 | @waqahmed-amd-fi | open | 2026-10-03 | 2026-12-18 |
| [#9550](https://github.com/ROCm/aiter/pull/9550) | [FlyDSL] [Kernel] [MLA] Sparse MLA prefill on the fp8_ds_mla... | @xaguilar-amd | open | 2026-12-10 | 2026-12-18 |
| [#9804](https://github.com/ROCm/aiter/pull/9804) | [HIP] [JIT] Wave32 fixes for four ops on Radeon (gfx1200/gfx... | @RichardChamberlain1 | open | 2026-12-16 | 2026-12-18 |
| [#8769](https://github.com/ROCm/aiter/pull/8769) | [FlyDSL] [HIP] [MLA] Add gfx942 FlyDSL decode kernel for low... | @amd-meskelin | open | 2026-11-26 | 2026-12-18 |
| [#9920](https://github.com/ROCm/aiter/pull/9920) | [RFC] [MLA] [gfx1250] Native FP8xFP4 Sparse MLA prototype (2... | @JiaoliangYu | draft | 2026-12-18 | 2026-12-18 |
| [#9219](https://github.com/ROCm/aiter/pull/9219) | Add gfx1250 paged attention decode kernel and optimizations | @mengfei-jiang | draft | 2026-12-04 | 2026-12-18 |
| [#6612](https://github.com/ROCm/aiter/pull/6612) | [Config] [Qwen3.5][Tuning] Add TP8 (inter_dim=128) fused-MoE... | @chuyeh | open | 2026-10-16 | 2026-12-18 |
| [#6340](https://github.com/ROCm/aiter/pull/6340) | [HIP] Avoid duplicate binary-op instantiation in the dispatc... | @kainanpeace666 | open | 2026-10-09 | 2026-12-18 |
| [#6961](https://github.com/ROCm/aiter/pull/6961) | [Triton/Gluon] [ASM] [HIP] [MLA] Add Kimi-K3 HipKittens MLA ... | @aryatsc | open | 2026-10-26 | 2026-12-18 |
| [#8160](https://github.com/ROCm/aiter/pull/8160) | [HIP] [Feature] OPUS hd128: paged KV, split-KV and attention... | @siqiy-cerebras | open | 2026-11-18 | 2026-12-18 |
| [#6824](https://github.com/ROCm/aiter/pull/6824) | [OPUS] support 1x32 bmm bpreshuffle | @yzhou103 | open | 2026-10-22 | 2026-12-18 |
| [#8506](https://github.com/ROCm/aiter/pull/8506) | [FlyDSL] gfx1250: Qwen3.8 decode fusions: route+psum for up ... | @minmengdie | open | 2026-11-23 | 2026-12-18 |
| [#8818](https://github.com/ROCm/aiter/pull/8818) | [HIP] [Bugfix] Never launch a split-K bf16 asm GEMM kernel o... | @demonsan | open | 2026-11-27 | 2026-12-18 |
| [#8874](https://github.com/ROCm/aiter/pull/8874) | [JIT] Specify target arch to CK blob generator | @ipanfilo | open | 2026-11-27 | 2026-12-18 |
| [#9222](https://github.com/ROCm/aiter/pull/9222) | [FlyDSL] [gfx1250] MegaMoE compact plan: decode keeps its ro... | @XiaobingSuper | open | 2026-12-04 | 2026-12-18 |
| [#9866](https://github.com/ROCm/aiter/pull/9866) | [HIP] [Bugfix] [MLA] Guard gfx950 bf16/bf16 persistent decod... | @samremes | open | 2026-12-17 | 2026-12-18 |
| [#8011](https://github.com/ROCm/aiter/pull/8011) | [HIP] [FlyDSL] [Perf] fused_qknorm_idxrqknorm: faster on gfx... | @lirui927 | open | 2026-11-16 | 2026-12-17 |
| [#6714](https://github.com/ROCm/aiter/pull/6714) | [Triton/Gluon] Avoid attn_fwd recompiles for new varlen max ... | @umarkovi-amd | draft | 2026-10-20 | 2026-12-17 |
| [#9825](https://github.com/ROCm/aiter/pull/9825) | [Config] Add Kimi K2 Router FlyDSL config for gfx1250 96cu v... | @erizheng-amd | open | 2026-12-16 | 2026-12-17 |
| [#8219](https://github.com/ROCm/aiter/pull/8219) | [CK] [Feature] ck2stages MoE: NK-padded bf16/fp16 instances ... | @Concurrensee | open | 2026-11-18 | 2026-12-17 |
| [#7189](https://github.com/ROCm/aiter/pull/7189) | [Triton/Gluon] [Config] [gfx1250] Kimi-K3/K3.1 tuning: a16w1... | @omuhamma | draft | 2026-10-30 | 2026-12-17 |
| [#9199](https://github.com/ROCm/aiter/pull/9199) | [FlyDSL] gfx1250 grouped a8w4 MoE: return unweighted EP slot... | @amd-ruitang3 | draft | 2026-12-04 | 2026-12-17 |
| [#9869](https://github.com/ROCm/aiter/pull/9869) | [FlyDSL][gfx950] Add fused 4-tap short convolution kernel fo... | @samremes | draft | 2026-12-17 | 2026-12-17 |
| [#9774](https://github.com/ROCm/aiter/pull/9774) | [FlyDSL] Adding FP8 KV cache to Flydsl Unified Attention | @damien-lejeune | draft | 2026-12-15 | 2026-12-17 |
| [#9566](https://github.com/ROCm/aiter/pull/9566) | [HIP] [Bugfix] MoE MX quant + sort: fix the abort for hidden... | @msaffari-amd | draft | 2026-12-10 | 2026-12-17 |
| [#5910](https://github.com/ROCm/aiter/pull/5910) | [fix] Make dropout-free varlen attention inference CUDA-grap... | @lauri9 | open | 2026-09-28 | 2026-12-17 |
| [#9870](https://github.com/ROCm/aiter/pull/9870) | opt | @binding7012 | draft | 2026-12-17 | 2026-12-17 |
| [#8261](https://github.com/ROCm/aiter/pull/8261) | [FlyDSL] [gfx1250] Fuse the MLA KV split-cat into the A16W16... | @XiaobingSuper | open | 2026-11-19 | 2026-12-17 |
| [#8431](https://github.com/ROCm/aiter/pull/8431) | [HIP] [FlyDSL] [JIT] [Perf] gfx1250 MoE router GEMM + top-k ... | @XiaobingSuper | open | 2026-11-21 | 2026-12-17 |
| [#7382](https://github.com/ROCm/aiter/pull/7382) | [Triton/Gluon] [Config] Add gfx1201 gemm_a16w16_gated config | @klin-amd | open | 2026-11-03 | 2026-12-17 |
| [#9766](https://github.com/ROCm/aiter/pull/9766) | [Config] Kimi-K3.1 gfx950 PP8xTP1 prefill a8w8_bpreshuffle r... | @tjtanaa | draft | 2026-12-15 | 2026-12-17 |
| [#9862](https://github.com/ROCm/aiter/pull/9862) | [TRITON] Add opt-in gfx950 PP dispatch to sparse MLA | @juuso-oskari | draft | 2026-12-17 | 2026-12-17 |
| [#7461](https://github.com/ROCm/aiter/pull/7461) | [Triton/Gluon] gfx942 MXFP4-KV sparse paged-attention decode | @akii96 | draft | 2026-11-04 | 2026-12-17 |
| [#7467](https://github.com/ROCm/aiter/pull/7467) | [Triton/Gluon] [Config] gfx1151 batched_gemm_a16w16: B-speci... | @klin-amd | open | 2026-11-04 | 2026-12-17 |
| [#9440](https://github.com/ROCm/aiter/pull/9440) | [FlyDSL] [Perf] Pull AR + Gemma RMSNorm: MXFP8 output in the... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-17 |
| [#9586](https://github.com/ROCm/aiter/pull/9586) | [HIP] perf(moe): use the shifted E384 top-six router on MI30... | @ZhiweiYan-96 | open | 2026-12-11 | 2026-12-17 |
| [#6356](https://github.com/ROCm/aiter/pull/6356) | [CK] [CI] [Bugfix] Fix gfx1250 grouped MoE tuning and re-tun... | @jhinpan | open | 2026-10-10 | 2026-12-17 |
| [#9427](https://github.com/ROCm/aiter/pull/9427) | [CK] [Bugfix] Time the selected GEMM1 epilogue in explicit M... | @yuychang | open | 2026-12-08 | 2026-12-17 |
| [#8868](https://github.com/ROCm/aiter/pull/8868) | [FlyDSL] gfx11 paged attention (unified_attention form): pre... | @klin-amd | draft | 2026-11-27 | 2026-12-17 |
| [#9752](https://github.com/ROCm/aiter/pull/9752) | [MoE] NVFP4 fused_moe backend: write the caller's output buf... | @sshlyapn | open | 2026-12-15 | 2026-12-17 |
| [#9666](https://github.com/ROCm/aiter/pull/9666) | [FlyDSL] [Perf] Fuse the DSv4.1 wq_b query RoPE and MXFP8 qu... | @radwivedula | open | 2026-12-13 | 2026-12-17 |
| [#9572](https://github.com/ROCm/aiter/pull/9572) | Catch subtle FP8 GEMM defects on gfx942: derived per-element... | @KHassanQazi | open | 2026-12-10 | 2026-12-17 |
| [#6237](https://github.com/ROCm/aiter/pull/6237) | [CK] Catch MoE accuracy failures that CI currently logs and ... | @KHassanQazi | open | 2026-10-07 | 2026-12-17 |
| [#9183](https://github.com/ROCm/aiter/pull/9183) | [FlyDSL] W4A16 RDNA MoE: enable gfx1152 and gfx1153 | @mgehre-amd | draft | 2026-12-03 | 2026-12-17 |
| [#9215](https://github.com/ROCm/aiter/pull/9215) | [HIP] [Perf] Fuse split router logits into HIP biased groupe... | @junhaha666 | open | 2026-12-04 | 2026-12-17 |
| [#5455](https://github.com/ROCm/aiter/pull/5455) | .agent_loop: orchestration layer driving review-pr and valid... | @demonsan | draft | 2026-09-11 | 2026-12-17 |
| [#9836](https://github.com/ROCm/aiter/pull/9836) | [HIP] [Perf] Fuse Lamport 1 shot / 2 shot with residual add ... | @jhu960213 | open | 2026-12-16 | 2026-12-17 |
| [#9777](https://github.com/ROCm/aiter/pull/9777) | [Triton] Add gfx90a MHA forward and backward configs for FP1... | @klin-amd | draft | 2026-12-15 | 2026-12-17 |
| [#9794](https://github.com/ROCm/aiter/pull/9794) | [HIP] [JIT] [Feature] gradlib: add hipb_heuristic_sol and ti... | @KKyang | open | 2026-12-16 | 2026-12-17 |
| [#5513](https://github.com/ROCm/aiter/pull/5513) | [CI] Add Some vLLM lm_eval Nightly Tests | @micah-wil | open | 2026-09-14 | 2026-12-17 |
| [#6909](https://github.com/ROCm/aiter/pull/6909) | [ASM] [gfx942] Use AI-tuned FP8 blockscale GEMM code objects | @feifei14119 | open | 2026-10-25 | 2026-12-17 |
| [#7076](https://github.com/ROCm/aiter/pull/7076) | [HIP] [FlyDSL] [JIT] GDN K5 opt: fix tuner BV override; add ... | @yicyang | open | 2026-10-28 | 2026-12-17 |
| [#7300](https://github.com/ROCm/aiter/pull/7300) | [Config] feat(minimax-m3.1): add TP4 tuned gfx950 GEMM confi... | @kevin-mii | open | 2026-11-02 | 2026-12-17 |
| [#7905](https://github.com/ROCm/aiter/pull/7905) | [Triton/Gluon] gfx950: recover three regressions from the LL... | @yanxuer-999 | open | 2026-11-13 | 2026-12-17 |
| [#8667](https://github.com/ROCm/aiter/pull/8667) | [FlyDSL] [gfx1250] MegaMoE: split cross-rank sync out of the... | @XingerZhu | open | 2026-11-25 | 2026-12-17 |
| [#8822](https://github.com/ROCm/aiter/pull/8822) | [CI] [Misc] Log GEMM tuned-config misses once per N/K unless... | @demonsan | open | 2026-11-27 | 2026-12-17 |
| [#8825](https://github.com/ROCm/aiter/pull/8825) | [CK] [CI] [Feature] a4w4 blockscale tuner: add --libtype bac... | @demonsan | open | 2026-11-27 | 2026-12-17 |
| [#8842](https://github.com/ROCm/aiter/pull/8842) | [FlyDSL] Fix >2 GiB and >4 GiB KV cache addressing in gfx950... | @samremes | open | 2026-11-27 | 2026-12-17 |
| [#8865](https://github.com/ROCm/aiter/pull/8865) | [Test] Seed test_grouped_topk inputs in test_moeTopkSoftmax | @samremes | open | 2026-11-27 | 2026-12-17 |
| [#9025](https://github.com/ROCm/aiter/pull/9025) | [ASM] [HIP] [Perf] Fuse output inverse RoPE + MXFP8 quant in... | @ahmed-bsod | open | 2026-12-01 | 2026-12-17 |
| [#8207](https://github.com/ROCm/aiter/pull/8207) | [FlyDSL] [Test] Quantize the compress-attn fp8 group referen... | @KHassanQazi | open | 2026-11-18 | 2026-12-17 |
| [#8208](https://github.com/ROCm/aiter/pull/8208) | [Test] Enforce lower-id tie-breaking in test_moeTopkSoftmax | @KHassanQazi | open | 2026-11-18 | 2026-12-17 |
| [#8209](https://github.com/ROCm/aiter/pull/8209) | [HIP] Reject the 2-way per-head fp8 quant off gfx942 | @KHassanQazi | open | 2026-11-18 | 2026-12-17 |
| [#8210](https://github.com/ROCm/aiter/pull/8210) | [FlyDSL] [Test] Compute the qk_norm_rope e8m0 reference scal... | @KHassanQazi | open | 2026-11-18 | 2026-12-17 |
| [#9534](https://github.com/ROCm/aiter/pull/9534) | [Config] [Perf] Add swiglu_limit=10 fused-MoE rows for GLM-5... | @phambinhfin | open | 2026-12-09 | 2026-12-17 |
| [#7071](https://github.com/ROCm/aiter/pull/7071) | [Triton/Gluon] [Config] Add gfx1150 fused_sigmoid_mul config | @klin-amd | open | 2026-10-28 | 2026-12-17 |
| [#9802](https://github.com/ROCm/aiter/pull/9802) | [HIP] [OPUS] [Perf] Fuse EP shared expert localization into ... | @wangyukai321 | open | 2026-12-16 | 2026-12-17 |
| [#9803](https://github.com/ROCm/aiter/pull/9803) | [HIP] Seven small fixes for Radeon (gfx1200/gfx1201) correct... | @RichardChamberlain1 | open | 2026-12-16 | 2026-12-17 |
| [#9828](https://github.com/ROCm/aiter/pull/9828) | [CI] [Test] Use ROCR_VISIBLE_DEVICES="" in CPU tests and fix... | @samremes | open | 2026-12-16 | 2026-12-17 |
| [#9837](https://github.com/ROCm/aiter/pull/9837) | [Config] [Perf] Qwen3.6-27B FP8 gfx950: tuned a8w8 block-sca... | @bichowdh | draft | 2026-12-17 | 2026-12-17 |
| [#9623](https://github.com/ROCm/aiter/pull/9623) | [Triton/Gluon] [Config] gfx950 gemm_afp4wfp4: eliminate VGPR... | @AviralGoelAMD | open | 2026-12-11 | 2026-12-16 |
| [#7998](https://github.com/ROCm/aiter/pull/7998) | [Triton/Gluon] [Config] Tune gfx1150 unified_attention confi... | @klin-amd | open | 2026-11-15 | 2026-12-16 |
| [#7891](https://github.com/ROCm/aiter/pull/7891) | [Triton/Gluon] [GFX12] sparse_mla_fwd wiring for 640-B align... | @k50112113 | open | 2026-11-12 | 2026-12-16 |
| [#7831](https://github.com/ROCm/aiter/pull/7831) | [Triton/Gluon] [Config] Add gfx1201 fused_reduce_add_rmsnorm... | @klin-amd | open | 2026-11-11 | 2026-12-16 |
| [#7530](https://github.com/ROCm/aiter/pull/7530) | [Triton/Gluon] [Kernel] Add a Triton fallback for paged_mxfp... | @Ragua1 | open | 2026-11-05 | 2026-12-16 |
| [#7511](https://github.com/ROCm/aiter/pull/7511) | [Triton/Gluon] [Config] Add gfx1201 fused_sigmoid_mul config | @klin-amd | open | 2026-11-05 | 2026-12-16 |
| [#7492](https://github.com/ROCm/aiter/pull/7492) | [Triton/Gluon] [Config] [gfx1201] Tune gemm_a16w16 for 16 N/... | @klin-amd | open | 2026-11-05 | 2026-12-16 |
| [#7378](https://github.com/ROCm/aiter/pull/7378) | [Triton/Gluon] [Config] Tune gfx1201 gemm_a16w16 defaults fo... | @klin-amd | open | 2026-11-03 | 2026-12-16 |
| [#7277](https://github.com/ROCm/aiter/pull/7277) | [Triton/Gluon] MHA fp8 prefill: run the fp16 kernel on archs... | @Ragua1 | open | 2026-11-01 | 2026-12-16 |
| [#6832](https://github.com/ROCm/aiter/pull/6832) | [Triton/Gluon] [Kernel] Add gfx950 prefill modes to the fuse... | @iraj465 | open | 2026-10-22 | 2026-12-16 |
| [#9596](https://github.com/ROCm/aiter/pull/9596) | [Triton/Gluon] [Bugfix] Fix Sonic grouped GEMM compile failu... | @DaiXindi-AMD | open | 2026-12-11 | 2026-12-16 |
| [#9592](https://github.com/ROCm/aiter/pull/9592) | [Triton/Gluon] [Kernel] Add grouped column-wise MXFP4 quanti... | @DaiXindi-AMD | open | 2026-12-11 | 2026-12-16 |
| [#7815](https://github.com/ROCm/aiter/pull/7815) | [Triton/Gluon] [QSA] Add qsa_select_paged_groups for row-sha... | @zovonoir | open | 2026-11-11 | 2026-12-16 |
| [#7782](https://github.com/ROCm/aiter/pull/7782) | [Triton/Gluon] [Config] Add gfx1201 gemm_a16w16_persistent c... | @klin-amd | open | 2026-11-10 | 2026-12-16 |
| [#7585](https://github.com/ROCm/aiter/pull/7585) | [Triton/Gluon] [Config] Add gfx1201 SonicMoE config | @klin-amd | open | 2026-11-06 | 2026-12-16 |
| [#7502](https://github.com/ROCm/aiter/pull/7502) | [Triton/Gluon] [Config] Add gfx1201 batched_gemm_a16w16 conf... | @klin-amd | open | 2026-11-05 | 2026-12-16 |
| [#7320](https://github.com/ROCm/aiter/pull/7320) | [Triton/Gluon] Add conv2d_depthwise with a fused bias, activ... | @klin-amd | open | 2026-11-02 | 2026-12-16 |
| [#7281](https://github.com/ROCm/aiter/pull/7281) | [Triton/Gluon] Mask OOB e8m0 scales on the ragged-K path of ... | @Ragua1 | open | 2026-11-01 | 2026-12-16 |
| [#7154](https://github.com/ROCm/aiter/pull/7154) | [Triton/Gluon] [Config] Add gfx1150 Conv3D configs | @klin-amd | open | 2026-10-29 | 2026-12-16 |
| [#6124](https://github.com/ROCm/aiter/pull/6124) | [Triton/Gluon] [Bugfix] Guard SiLU backward on unsupported a... | @DaiXindi-AMD | open | 2026-10-03 | 2026-12-16 |
| [#8858](https://github.com/ROCm/aiter/pull/8858) | [Triton/Gluon] gfx1250 KDA decode updates | @omuhamma | draft | 2026-11-27 | 2026-12-16 |
| [#7836](https://github.com/ROCm/aiter/pull/7836) | [Triton/Gluon] [gfx1250] unified_attention: bound 2D gathere... | @ahmed-bsod | open | 2026-11-11 | 2026-12-16 |
| [#7554](https://github.com/ROCm/aiter/pull/7554) | [Triton/Gluon] [Bugfix] gemm_afp4wfp4: mask K-tail scales wi... | @vorapolsiloai | open | 2026-11-06 | 2026-12-16 |
| [#7360](https://github.com/ROCm/aiter/pull/7360) | [Triton/Gluon] [Perf] [KDA] Optimize the gfx950 FlashKDA pre... | @waqahmed-amd-fi | open | 2026-11-02 | 2026-12-16 |
| [#6814](https://github.com/ROCm/aiter/pull/6814) | [Triton/Gluon] : Benchmarks model config changes | @rahulbatra85 | open | 2026-10-22 | 2026-12-16 |
| [#9333](https://github.com/ROCm/aiter/pull/9333) | [HIP] perf(mha_native): replace padded V LDS layout with Gra... | @djsaunde | open | 2026-12-06 | 2026-12-16 |
| [#9778](https://github.com/ROCm/aiter/pull/9778) | [Triton] Add a C/C++ API for JIT-compiled MHA forward on ROC... | @klin-amd | draft | 2026-12-15 | 2026-12-16 |
| [#7453](https://github.com/ROCm/aiter/pull/7453) | [CK] [MoE] Speed up the a16w16 CK 2-stage MoE: build without... | @waqahmed-amd-fi | draft | 2026-11-04 | 2026-12-16 |
| [#7704](https://github.com/ROCm/aiter/pull/7704) | [Triton/Gluon] [Config] Add gfx1150 gemm_a16w16_atomic confi... | @klin-amd | open | 2026-11-10 | 2026-12-16 |
| [#7986](https://github.com/ROCm/aiter/pull/7986) | [Triton/Gluon] [Config] Add gfx1150 grouped GEMM (gmm / ptgm... | @klin-amd | open | 2026-11-15 | 2026-12-16 |
| [#7976](https://github.com/ROCm/aiter/pull/7976) | [Triton/Gluon] [Config] Add gfx1150 extend_attention config | @klin-amd | open | 2026-11-15 | 2026-12-16 |
| [#7873](https://github.com/ROCm/aiter/pull/7873) | [Triton/Gluon] [Config] Add gfx1201 extend_attention config | @klin-amd | open | 2026-11-12 | 2026-12-16 |
| [#7852](https://github.com/ROCm/aiter/pull/7852) | [Triton/Gluon] [Config] Add gfx1201 mla_decode_rope config | @klin-amd | open | 2026-11-12 | 2026-12-16 |
| [#7845](https://github.com/ROCm/aiter/pull/7845) | [Triton/Gluon] [Config] Add gfx1201 grouped GEMM (gmm / ptgm... | @klin-amd | open | 2026-11-12 | 2026-12-16 |
| [#7734](https://github.com/ROCm/aiter/pull/7734) | [Triton/Gluon] [Config] Add gfx1201 gemm_a16w16_atomic confi... | @klin-amd | open | 2026-11-10 | 2026-12-16 |
| [#7597](https://github.com/ROCm/aiter/pull/7597) | [Triton/Gluon] [Config] Add gfx1201 sparse_mla_dsv4_train co... | @klin-amd | open | 2026-11-07 | 2026-12-16 |
| [#7577](https://github.com/ROCm/aiter/pull/7577) | [Triton/Gluon] Add gfx1201 gemm_a16w4 configs | @klin-amd | open | 2026-11-06 | 2026-12-16 |
| [#7533](https://github.com/ROCm/aiter/pull/7533) | [Triton/Gluon] [Hardware] Enable batched and fused FP4 GEMMs... | @Ragua1 | open | 2026-11-05 | 2026-12-16 |
| [#7293](https://github.com/ROCm/aiter/pull/7293) | [Triton/Gluon] Add gfx1150 fused_gemm_a16w16_mul_add config ... | @klin-amd | open | 2026-11-02 | 2026-12-16 |
| [#7260](https://github.com/ROCm/aiter/pull/7260) | [Triton/Gluon] Add gfx1150 gemm_a16w4 configs | @klin-amd | open | 2026-11-01 | 2026-12-16 |
| [#5975](https://github.com/ROCm/aiter/pull/5975) | [Triton/Gluon] [Bugfix] Decouple pure-Torch FP6 packers from... | @adenzhou1350 | open | 2026-09-30 | 2026-12-16 |
| [#8658](https://github.com/ROCm/aiter/pull/8658) | [FlyDSL] [MoE] [Perf] DeepSeek-V4.1-Flash TP4 A8W4: stage 1 ... | @amd-pedghazi | open | 2026-11-25 | 2026-12-16 |
| [#8650](https://github.com/ROCm/aiter/pull/8650) | [FlyDSL] [Perf] Add DeepSeek-V4.1-Flash TP4 A8W4 MoE rows fo... | @amd-pedghazi | open | 2026-11-25 | 2026-12-16 |
| [#9147](https://github.com/ROCm/aiter/pull/9147) | [HIP] [JIT] [Perf] Add bf16 head-dim-32 FMHA forward kernel ... | @samutamm | open | 2026-12-03 | 2026-12-16 |
| [#8271](https://github.com/ROCm/aiter/pull/8271) | [FlyDSL] [Perf] MI308X clamped A16W4 small-M decode | @LiuYinfeng01 | open | 2026-11-19 | 2026-12-16 |
| [#9521](https://github.com/ROCm/aiter/pull/9521) | [FlyDSL] [Perf] gfx942 MoE batch-1: 64-channel Gate/Up tile ... | @LiuYinfeng01 | open | 2026-12-09 | 2026-12-16 |
| [#7980](https://github.com/ROCm/aiter/pull/7980) | [Perf] [MoE] fused_moe: keep CK split-K under swiglu_limit | @eppaneamd | open | 2026-11-15 | 2026-12-16 |
| [#4577](https://github.com/ROCm/aiter/pull/4577) | [FlyDSL] [Feature] Add the Kimi-K3 KDA per-channel decay gat... | @waqahmed-amd-fi | open | 2026-08-05 | 2026-12-16 |
| [#9464](https://github.com/ROCm/aiter/pull/9464) | [ASM] FusedGatherAttention 2/3: MHA v4 hd128 ARRIVAL_WAIT bu... | @nsakkine | draft | 2026-12-08 | 2026-12-16 |
| [#3706](https://github.com/ROCm/aiter/pull/3706) | [fix](pa): add prebuild for pa_ps | @PerryZhang01 | open | 2026-06-13 | 2026-12-16 |
| [#4535](https://github.com/ROCm/aiter/pull/4535) | [Bugfix][Kernel][Hardware][AMD] Add gfx1201 RDNA4 architectu... | @lowbob84 | open | 2026-08-03 | 2026-12-16 |
| [#7870](https://github.com/ROCm/aiter/pull/7870) | [HIP] Add Muse Spark one-launch mega attention kernel (TP4, ... | @IzacharyI | open | 2026-11-12 | 2026-12-16 |
| [#9770](https://github.com/ROCm/aiter/pull/9770) | [ASM] [Bugfix] gfx950 MLA a8w8 qh8 qseqlen1 v3: barriers for... | @jgong5 | open | 2026-12-15 | 2026-12-16 |
| [#9764](https://github.com/ROCm/aiter/pull/9764) | [ASM] [Bugfix] gfx950 MLA a8w8 qh16 qseqlen2 ps_page: barrie... | @jgong5 | open | 2026-12-15 | 2026-12-16 |
| [#9703](https://github.com/ROCm/aiter/pull/9703) | [CI] Carry run-ci approval across update branch | @gyohuangxin | draft | 2026-12-14 | 2026-12-16 |
| [#9478](https://github.com/ROCm/aiter/pull/9478) | [ASM] [Bugfix] gfx950 MLA a16w16 qh16: wait for the KV page-... | @jgong5 | open | 2026-12-08 | 2026-12-16 |
| [#9372](https://github.com/ROCm/aiter/pull/9372) | [ASM] [Bugfix] Wait for the page-index load before the first... | @jgong5 | open | 2026-12-07 | 2026-12-16 |
| [#9340](https://github.com/ROCm/aiter/pull/9340) | [ASM] [Bugfix] Barrier before the KV loads in each stage of ... | @jgong5 | open | 2026-12-07 | 2026-12-16 |
| [#9022](https://github.com/ROCm/aiter/pull/9022) | [HIP] Add check for has_sink when decide V3 FWD attn eligibi... | @ipanfilo | open | 2026-12-01 | 2026-12-16 |
| [#8336](https://github.com/ROCm/aiter/pull/8336) | [HIP] Use type aliases for the vector types of mha_v4_quant'... | @echen4096 | open | 2026-11-20 | 2026-12-16 |
| [#7840](https://github.com/ROCm/aiter/pull/7840) | fix: set _layout_ = "ms" on packed ctypes structs in mla_dec... | @anish-01 | open | 2026-11-11 | 2026-12-16 |
| [#7547](https://github.com/ROCm/aiter/pull/7547) | [FlyDSL] [CI] perf(flydsl): route the gfx1250 TP prefill MoE... | @lirui927 | open | 2026-11-06 | 2026-12-16 |
| [#7543](https://github.com/ROCm/aiter/pull/7543) | [FlyDSL] [CI] perf(flydsl): fold the gfx1250 TP MoE route in... | @lirui927 | open | 2026-11-06 | 2026-12-16 |
| [#7207](https://github.com/ROCm/aiter/pull/7207) | [Build] [Misc] Add create-pr skill for review-ready aiter PR... | @fsx950223 | open | 2026-10-30 | 2026-12-16 |
| [#7216](https://github.com/ROCm/aiter/pull/7216) | [Docs] Persist FlyDSL kernel caches across containers | @xytpai | open | 2026-10-30 | 2026-12-16 |
| [#8910](https://github.com/ROCm/aiter/pull/8910) | [FlyDSL] [Bugfix] pa_decode: order the first tile's V page-i... | @fsx950223 | open | 2026-11-30 | 2026-12-16 |
| [#7913](https://github.com/ROCm/aiter/pull/7913) | [HIP] [FlyDSL] [gfx1250] MLA PS1: take 32/64-head multi-toke... | @gbyu-amd | open | 2026-11-13 | 2026-12-16 |
| [#6883](https://github.com/ROCm/aiter/pull/6883) | [Test] Stop test_kvcache from counting uninitialized cache b... | @KHassanQazi | open | 2026-10-23 | 2026-12-16 |
| [#4962](https://github.com/ROCm/aiter/pull/4962) | [CI] ci: add Kimi and MiniMax to ATOM DI matrix | @JiaoliangYu | draft | 2026-08-24 | 2026-12-15 |
| [#6268](https://github.com/ROCm/aiter/pull/6268) | [FlyDSL] [CI] [MoonEP] Balance MegaMoE v2 prefill with MoonE... | @JiaoliangYu | draft | 2026-10-08 | 2026-12-15 |
| [#9482](https://github.com/ROCm/aiter/pull/9482) | [Config] [gfx950] Llama-3.3-70B / Llama-3.1-405B BF16 small-... | @afriedri-amd | open | 2026-12-08 | 2026-12-15 |
| [#8723](https://github.com/ROCm/aiter/pull/8723) | [Config] perf(gfx1250): tune DSV4.1-Flash mono-TP4 grouped M... | @vecheruk-amd | open | 2026-11-26 | 2026-12-15 |
| [#9667](https://github.com/ROCm/aiter/pull/9667) | [FlyDSL] [Kernel] [MLA] Add gfx1250 split-K sparse MLA decod... | @matthewygf | open | 2026-12-13 | 2026-12-15 |
| [#9317](https://github.com/ROCm/aiter/pull/9317) | [HIP] perf(mla/fp8): eliminate gfx950 KV LDS bank conflicts | @djsaunde | open | 2026-12-06 | 2026-12-15 |
| [#9775](https://github.com/ROCm/aiter/pull/9775) | [Triton/Gluon] Add gfx950 gemm_a16w4 configs | @alexander-aurell-amd | draft | 2026-12-15 | 2026-12-15 |
| [#4136](https://github.com/ROCm/aiter/pull/4136) | [FlyDSL] [JIT] jagged_dense_bmm_broadcast_add (MI300X, MI355... | @anhminhnguyenhoang | open | 2026-07-08 | 2026-12-15 |
| [#5592](https://github.com/ROCm/aiter/pull/5592) | [ASM] [HIP] [CI] [gfx942] Optimize long-context FMHA with sp... | @amd-yashagar | open | 2026-09-16 | 2026-12-15 |
| [#8936](https://github.com/ROCm/aiter/pull/8936) | [MoE] gfx942: enable end-to-end MXFP4 a16w4 MoE via FlyDSL | @samremes | draft | 2026-11-30 | 2026-12-15 |
| [#5148](https://github.com/ROCm/aiter/pull/5148) | [FlyDSL] Single-launch decode GEMM: in-kernel blockscale, ra... | @johannes-graner | draft | 2026-08-31 | 2026-12-15 |
| [#9754](https://github.com/ROCm/aiter/pull/9754) | [gfx1250] Add Kimi-K3.1 BF16 GEMM tuned configs (TP8 shapes) | @gbyu-amd | draft | 2026-12-15 | 2026-12-15 |
| [#7918](https://github.com/ROCm/aiter/pull/7918) | [FlyDSL] MoE stage 1: XCD remap over the valid rows only | @cpersson-amd | draft | 2026-11-13 | 2026-12-15 |
| [#9545](https://github.com/ROCm/aiter/pull/9545) | [FlyDSL] Add greedy grouped MoE tuner and optimize gfx1250 F... | @yadaish | open | 2026-12-10 | 2026-12-15 |
| [#9356](https://github.com/ROCm/aiter/pull/9356) | [CK] [FlyDSL] gfx950: tuned CK GEMM and MoE rows move to Fly... | @zhiding512 | draft | 2026-12-07 | 2026-12-15 |
| [#9751](https://github.com/ROCm/aiter/pull/9751) | [MLA] Add get_mla_decode_num_heads (port of #8181 to k3.1-45... | @gbyu-amd | draft | 2026-12-15 | 2026-12-15 |
| [#7326](https://github.com/ROCm/aiter/pull/7326) | [FlyDSL] QuickAllReduce INT4/INT5/INT6: fp32 divisor and pai... | @samremes | open | 2026-11-02 | 2026-12-15 |
| [#8392](https://github.com/ROCm/aiter/pull/8392) | [Misc] review-pr: Check new tuned workload input coverage | @samremes | open | 2026-11-20 | 2026-12-15 |
| [#9345](https://github.com/ROCm/aiter/pull/9345) | [ASM] [Bugfix] gfx950 hd192 MHA v3 forward: barrier before t... | @jgong5 | open | 2026-12-07 | 2026-12-15 |
| [#8364](https://github.com/ROCm/aiter/pull/8364) | [FlyDSL] gfx1250 MoE A1 quant: emit the shared expert's MXFP... | @lirui927 | open | 2026-11-20 | 2026-12-15 |
| [#7412](https://github.com/ROCm/aiter/pull/7412) | [FlyDSL] FP8 MQA logits improvements for gfx950 | @vpietila-amd | open | 2026-11-03 | 2026-12-15 |
| [#8329](https://github.com/ROCm/aiter/pull/8329) | [FlyDSL] [Perf] GDN fused prefill: parallel prep + serial st... | @eppaneamd | draft | 2026-11-20 | 2026-12-15 |
| [#9728](https://github.com/ROCm/aiter/pull/9728) | [ASM] [Bugfix] gfx950 MLA a8w8 qh32 qseqlen1 ps: barriers in... | @jgong5 | open | 2026-12-14 | 2026-12-15 |
| [#8174](https://github.com/ROCm/aiter/pull/8174) | [MoE] Add fused_moe(stage2_fp8=True): per-call FP8 stage-2 r... | @eppaneamd | draft | 2026-11-18 | 2026-12-15 |
| [#6498](https://github.com/ROCm/aiter/pull/6498) | [Triton/Gluon] KDA: add the chunk_delta_attn backward pass | @Micky774 | open | 2026-10-13 | 2026-12-15 |
| [#6175](https://github.com/ROCm/aiter/pull/6175) | [FlyDSL] [CI] HSTU Backward performance improvement | @damien-lejeune | open | 2026-10-06 | 2026-12-15 |
| [#5778](https://github.com/ROCm/aiter/pull/5778) | [OPUS] [JIT] Exp/mx32 plain | @yzhou103 | open | 2026-09-23 | 2026-12-15 |
| [#9734](https://github.com/ROCm/aiter/pull/9734) | Add Gluon EP Sort Routing Kernel for GFX1250 | @farlukas | draft | 2026-12-15 | 2026-12-15 |
| [#8410](https://github.com/ROCm/aiter/pull/8410) | [CK] [Feature] gemm_moe_tune: tune the swiglu_limit asm 1-st... | @eppaneamd | draft | 2026-11-20 | 2026-12-14 |
| [#8328](https://github.com/ROCm/aiter/pull/8328) | [FlyDSL] [gfx950] Add opt-in vectorized prefill causal conv1... | @eppaneamd | draft | 2026-11-19 | 2026-12-14 |
| [#8407](https://github.com/ROCm/aiter/pull/8407) | [ASM] [HIP] [Kernel] swiglu_limit in gfx950 FP8 asm 1-stage ... | @eppaneamd | draft | 2026-11-20 | 2026-12-14 |
| [#9500](https://github.com/ROCm/aiter/pull/9500) | [FlyDSL] MoE stage 2: optional sorted-order A rows (a_sorted... | @mawong-amd | open | 2026-12-09 | 2026-12-14 |
| [#7243](https://github.com/ROCm/aiter/pull/7243) | [Build] Reuse preshuffle_on ck2stages modules for non-fp4 Mo... | @AndreasKaratzas | draft | 2026-10-31 | 2026-12-14 |
| [#5525](https://github.com/ROCm/aiter/pull/5525) | [FlyDSL] gfx950 FP8 paged DSA indexer score-plus-local-TopK | @samremes | draft | 2026-09-15 | 2026-12-14 |
| [#6375](https://github.com/ROCm/aiter/pull/6375) | [ASM] Rebuild gfx950 fp8 block-scale fused-MoE 64x128, 64x25... | @samremes | open | 2026-10-10 | 2026-12-14 |
| [#8409](https://github.com/ROCm/aiter/pull/8409) | [ASM] [HIP] [Kernel] swiglu_limit in gfx950 FP8-input ps_64x... | @eppaneamd | draft | 2026-11-20 | 2026-12-14 |
| [#9393](https://github.com/ROCm/aiter/pull/9393) | [Tuning] Add a per-element acceptance rule for tuned GEMM ca... | @amd-bartgips | draft | 2026-12-07 | 2026-12-14 |
| [#9396](https://github.com/ROCm/aiter/pull/9396) | [FlyDSL] [CI] [Tune] Put the MX GEMM tuner on the shared sel... | @amd-bartgips | draft | 2026-12-07 | 2026-12-14 |
| [#9389](https://github.com/ROCm/aiter/pull/9389) | [Tuning] [CI] Put A16W16 GEMM tuning on the selection contra... | @amd-bartgips | draft | 2026-12-07 | 2026-12-14 |
| [#7538](https://github.com/ROCm/aiter/pull/7538) | [CK] [JIT] [Feature] Add model-specific MXFP4 A4W4 tuning pr... | @DaiXindi-AMD | open | 2026-11-06 | 2026-12-14 |
| [#9683](https://github.com/ROCm/aiter/pull/9683) | [DO NOT MERGE] test: post-merge run-ci gate validation | @gyohuangxin | open | 2026-12-14 | 2026-12-14 |
| [#9609](https://github.com/ROCm/aiter/pull/9609) | [Triton/Gluon] [Draft] Improve model benchmarking tool cover... | @brunomazzottiamd | draft | 2026-12-11 | 2026-12-14 |
| [#9450](https://github.com/ROCm/aiter/pull/9450) | [Config] Tune DeepSeek-V4.1-Flash BF16 GEMMs on MI308X | @ZhiweiYan-96 | open | 2026-12-08 | 2026-12-14 |
| [#8388](https://github.com/ROCm/aiter/pull/8388) | [FlyDSL] FP8 Block-Scale GEMM Optimization (MiMo) | @damien-lejeune | draft | 2026-11-20 | 2026-12-14 |
| [#9576](https://github.com/ROCm/aiter/pull/9576) | [MoE tuner] Replay captured routes and validate E2E winners ... | @ZhiweiYan-96 | draft | 2026-12-10 | 2026-12-14 |
| [#9588](https://github.com/ROCm/aiter/pull/9588) | [A16W16] Preserve strided inputs and padded output views in ... | @ZhiweiYan-96 | draft | 2026-12-11 | 2026-12-14 |
| [#9665](https://github.com/ROCm/aiter/pull/9665) | [Bugfix] Pack INT4 values along the last dimension | @Zhuoxi2000 | open | 2026-12-13 | 2026-12-14 |
| [#8714](https://github.com/ROCm/aiter/pull/8714) | [HIP] [JIT] [Build] [gfx1201] FP8 per-token GEMM with a pres... | @Shan2L | open | 2026-11-25 | 2026-12-14 |
| [#7000](https://github.com/ROCm/aiter/pull/7000) | [HIP] [Perf] OPUS sparse MLA v4 prefill: warp-specialized fp... | @chushic | open | 2026-10-27 | 2026-12-14 |
| [#6904](https://github.com/ROCm/aiter/pull/6904) | [HIP] Add gfx1101 to allowed_archs in csrc/cpp_itfs/utils.py | @Ragua1 | open | 2026-10-24 | 2026-12-14 |
| [#9286](https://github.com/ROCm/aiter/pull/9286) | [ASM] [Bugfix] Set the query-length mask registers before th... | @jgong5 | open | 2026-12-05 | 2026-12-14 |
| [#8780](https://github.com/ROCm/aiter/pull/8780) | [Python] Use get_gfx_runtime() for the fp8_mqa_logits arch g... | @amd-ruitang3 | open | 2026-11-26 | 2026-12-14 |
| [#9675](https://github.com/ROCm/aiter/pull/9675) | [k3-455-dev] Rebase k3-455-dev onto main 3eb610b45 (2026-12-... | @zejunchen-zejun | draft | 2026-12-14 | 2026-12-14 |
| [#7248](https://github.com/ROCm/aiter/pull/7248) | [FlyDSL] [Perf] Avoid empty Tensor construction for omitted ... | @xytpai | open | 2026-10-31 | 2026-12-14 |
| [#9039](https://github.com/ROCm/aiter/pull/9039) | [CI] Add a ROCm hipCCL compile smoke test | @zufayu | draft | 2026-12-02 | 2026-12-14 |
| [#8907](https://github.com/ROCm/aiter/pull/8907) | [FlyDSL] [gfx1250] gather_kv_b_proj: A-resident head-loop ke... | @gbyu-amd | open | 2026-11-30 | 2026-12-14 |
| [#8906](https://github.com/ROCm/aiter/pull/8906) | [FlyDSL] [gfx1250] FP8 prefill FMHA: carry_state, persistent... | @gbyu-amd | open | 2026-11-30 | 2026-12-14 |
| [#6753](https://github.com/ROCm/aiter/pull/6753) | [Triton/Gluon] [Config] [gfx950] unified_attention: num_stag... | @azaidy | open | 2026-10-21 | 2026-12-14 |
| [#6967](https://github.com/ROCm/aiter/pull/6967) | [Triton/Gluon] Add fused MoE routing kernel | @azaidy | open | 2026-10-26 | 2026-12-14 |
| [#7916](https://github.com/ROCm/aiter/pull/7916) | [Triton/Gluon] Optimize gfx1250 KDA decode with cached launc... | @Liang-jianhao97 | open | 2026-11-13 | 2026-12-14 |
| [#9668](https://github.com/ROCm/aiter/pull/9668) | [Bugfix] sparse_mla_pp: 64-bit KV row addresses for pools ov... | @phambinhfin | draft | 2026-12-13 | 2026-12-13 |
| [#9664](https://github.com/ROCm/aiter/pull/9664) | [ROCm][Perf] Integrate iter-71-small-kernel-fusion-bundle in... | @mpashkovskii | draft | 2026-12-13 | 2026-12-13 |
| [#9084](https://github.com/ROCm/aiter/pull/9084) | [Triton/Gluon] [Kernel] Pack dual-orientation MXFP4 expert w... | @DaiXindi-AMD | draft | 2026-12-02 | 2026-12-13 |
| [#7997](https://github.com/ROCm/aiter/pull/7997) | [Triton/Gluon] [Perf] sparse_mla_fwd: optional fused Q RoPE ... | @Fangzhou-Ai | open | 2026-11-15 | 2026-12-13 |
| [#6830](https://github.com/ROCm/aiter/pull/6830) | [Triton/Gluon] [Kernel] Add an eight-row FP8 MQA logits path... | @iraj465 | open | 2026-10-22 | 2026-12-13 |
| [#7910](https://github.com/ROCm/aiter/pull/7910) | [Triton] [Bugfix] gemm_afp4wfp4: run short K loops with a ma... | @xiaobochen-amd | open | 2026-11-13 | 2026-12-13 |
| [#7090](https://github.com/ROCm/aiter/pull/7090) | [Triton/Gluon] Cache gfx1250 GEMM layout metadata on the hos... | @xytpai | open | 2026-10-28 | 2026-12-13 |
| [#7033](https://github.com/ROCm/aiter/pull/7033) | [Triton/Gluon] Fix GLM-5.3 FP8 GEMM batch consistency | @Qubitium | open | 2026-10-27 | 2026-12-13 |
| [#7031](https://github.com/ROCm/aiter/pull/7031) | [Triton/Gluon] [HIP] [OPUS] [GEMM] Keep GLM-5.3 BF16 project... | @Qubitium | open | 2026-10-27 | 2026-12-13 |
| [#7594](https://github.com/ROCm/aiter/pull/7594) | [Triton/Gluon] mha variant for varlen | @omuhamma | open | 2026-11-06 | 2026-12-13 |
| [#6868](https://github.com/ROCm/aiter/pull/6868) | [Triton/Gluon] Support non-causal right sliding window in Tr... | @Abdennacer-Badaoui | open | 2026-10-23 | 2026-12-13 |
| [#6867](https://github.com/ROCm/aiter/pull/6867) | [Triton/Gluon] Allow a right window with causal sliding-wind... | @Abdennacer-Badaoui | open | 2026-10-23 | 2026-12-13 |
| [#6851](https://github.com/ROCm/aiter/pull/6851) | [Triton/Gluon] perf(triton): tune gfx950 one-kernel MHA back... | @sunxxuns | open | 2026-10-22 | 2026-12-13 |
| [#6475](https://github.com/ROCm/aiter/pull/6475) | [Triton/Gluon] [Bugfix] unified_attention: mask the V page t... | @aaab8b | open | 2026-10-13 | 2026-12-13 |
| [#7065](https://github.com/ROCm/aiter/pull/7065) | [Triton/Gluon] [MoE] One-launch decode sort that also zeroes... | @micah-wil | open | 2026-10-28 | 2026-12-13 |
| [#6816](https://github.com/ROCm/aiter/pull/6816) | [Triton/Gluon] [GFX1250] Add bench MOE EP with no-mega suppo... | @k50112113 | open | 2026-10-22 | 2026-12-13 |
| [#7413](https://github.com/ROCm/aiter/pull/7413) | [Triton/Gluon] [Feature] FlashKDA: store the recurrent state... | @davzhuAMD | open | 2026-11-03 | 2026-12-13 |
| [#7614](https://github.com/ROCm/aiter/pull/7614) | [Triton/Gluon] [Config] [Perf] Tune gfx950 FP8 blockscale se... | @XinyuJiangCMU | open | 2026-11-07 | 2026-12-13 |
| [#6848](https://github.com/ROCm/aiter/pull/6848) | [Triton/Gluon] feat(triton): add M-FALCON candidate attentio... | @sunxxuns | open | 2026-10-22 | 2026-12-13 |
| [#7966](https://github.com/ROCm/aiter/pull/7966) | [Triton/Gluon] gfx942 a16w4: optional STRIP16 weight layout ... | @ishara0925 | open | 2026-11-14 | 2026-12-13 |
| [#7965](https://github.com/ROCm/aiter/pull/7965) | [Triton/Gluon] gfx942 a16w4: tuned prefill launch configs (b... | @ishara0925 | open | 2026-11-14 | 2026-12-13 |
| [#7964](https://github.com/ROCm/aiter/pull/7964) | [Triton/Gluon] gfx942 a16w4: fp16 B operand with the e8m0 sc... | @ishara0925 | open | 2026-11-14 | 2026-12-13 |
| [#6908](https://github.com/ROCm/aiter/pull/6908) | [Triton/Gluon] gfx942: A16W4 (bf16 x MXFP4) MoE GEMM with v_... | @ishara0925 | open | 2026-10-25 | 2026-12-13 |
| [#7902](https://github.com/ROCm/aiter/pull/7902) | [Triton/Gluon] Tune gfx1250 Gluon A4W4 MoE prefill GEMM1 BLO... | @Liang-jianhao97 | open | 2026-11-13 | 2026-12-13 |
| [#7632](https://github.com/ROCm/aiter/pull/7632) | [Triton/Gluon] [Bugfix] gfx1250 a4w4 MoE decode: store the o... | @hubertlu-tw | open | 2026-11-08 | 2026-12-13 |
| [#7417](https://github.com/ROCm/aiter/pull/7417) | [Triton/Gluon] fixed a moe bug related to swiglu on gfx1250 | @scxiao | open | 2026-11-03 | 2026-12-13 |
| [#7975](https://github.com/ROCm/aiter/pull/7975) | [Triton/Gluon] Feat/gfx1250 replayssm kda verify | @Liang-jianhao97 | open | 2026-11-15 | 2026-12-13 |
| [#7107](https://github.com/ROCm/aiter/pull/7107) | [Triton/Gluon] [gfx1250] Fused GDN speculative-verify step o... | @ahmed-bsod | open | 2026-10-28 | 2026-12-13 |
| [#6905](https://github.com/ROCm/aiter/pull/6905) | [Triton/Gluon] [gfx1250] Fused GDN decode for Qwen3.5/3.8 on... | @ahmed-bsod | open | 2026-10-24 | 2026-12-13 |
| [#7603](https://github.com/ROCm/aiter/pull/7603) | [Triton/Gluon] Add more support to mxfp8 attention | @lburzawa | open | 2026-11-07 | 2026-12-13 |
| [#6241](https://github.com/ROCm/aiter/pull/6241) | [Triton/Gluon] Add improved fused kv cache kernel for DSR1 | @azaidy | open | 2026-10-08 | 2026-12-13 |
| [#6081](https://github.com/ROCm/aiter/pull/6081) | [Triton/Gluon] Fix: gfx1250 unified attention faults and NaN... | @mqhc2020 | open | 2026-10-02 | 2026-12-13 |
| [#5010](https://github.com/ROCm/aiter/pull/5010) | [Triton/Gluon] Support caller-defined padding cache slot in ... | @tanth47 | open | 2026-08-26 | 2026-12-13 |
| [#7768](https://github.com/ROCm/aiter/pull/7768) | [Triton/Gluon] [gfx1250] gemm_a16w16: workgroup clusters on ... | @azaidy | open | 2026-11-10 | 2026-12-13 |
| [#7697](https://github.com/ROCm/aiter/pull/7697) | [Triton/Gluon] [gfx1250] gemm_a16w16: add compute_bound_clus... | @ahmed-bsod | open | 2026-11-10 | 2026-12-13 |
| [#6043](https://github.com/ROCm/aiter/pull/6043) | [Triton/Gluon] Tune bf16 a16w16 GEMM for Qwen3.5-397B on gfx... | @mqhc2020 | open | 2026-10-01 | 2026-12-13 |
| [#6372](https://github.com/ROCm/aiter/pull/6372) | [Triton/Gluon] Add gfx1201 Triton support for per-channel FP... | @jyohukuchan | open | 2026-10-10 | 2026-12-13 |
| [#8512](https://github.com/ROCm/aiter/pull/8512) | [FlyDSL] Count tile2_pad in the stage-1 XCD remap grid | @peymanr | open | 2026-11-23 | 2026-12-13 |
| [#8475](https://github.com/ROCm/aiter/pull/8475) | [Fix] skinny_gemm: make strided input contiguous before skin... | @peymanr | open | 2026-11-23 | 2026-12-13 |
| [#8059](https://github.com/ROCm/aiter/pull/8059) | [HIP] [Fix] Keep mha_bwd's deterministic split clamp compili... | @Ruturaj4 | open | 2026-11-16 | 2026-12-13 |
| [#7849](https://github.com/ROCm/aiter/pull/7849) | [CI] Re-enable single-node multi-GPU MoE tests | @gyohuangxin | open | 2026-11-12 | 2026-12-13 |
| [#7001](https://github.com/ROCm/aiter/pull/7001) | [FlyDSL] [Perf] MegaMoE: faster compact Stage1 producer and ... | @chushic | open | 2026-10-27 | 2026-12-13 |
| [#9455](https://github.com/ROCm/aiter/pull/9455) | [FlyDSL] [Perf] Add resident compact STREAM MegaMoE for gfx1... | @yanguahe | open | 2026-12-08 | 2026-12-13 |
| [#9452](https://github.com/ROCm/aiter/pull/9452) | [FlyDSL] [Perf] Tune MegaMoE S1F shared-expert prefill on gf... | @yanguahe | open | 2026-12-08 | 2026-12-13 |
| [#9211](https://github.com/ROCm/aiter/pull/9211) | [Config] Muse Spark Open gfx950 FlyDSL tuned rows: EP prefil... | @mawong-amd | open | 2026-12-04 | 2026-12-13 |
| [#7261](https://github.com/ROCm/aiter/pull/7261) | [FlyDSL] [Perf] Cache immutable grouped MoE integer config p... | @xytpai | open | 2026-11-01 | 2026-12-13 |
| [#9308](https://github.com/ROCm/aiter/pull/9308) | [ROCm][Perf] Integrate iter-09-prefill-full-attn into the pl... | @mpashkovskii | draft | 2026-12-05 | 2026-12-12 |
| [#9638](https://github.com/ROCm/aiter/pull/9638) | [ROCm][Perf] Integrate iter-62-verify-gemm-hip-m66-192-step-... | @mpashkovskii | draft | 2026-12-12 | 2026-12-12 |
| [#8071](https://github.com/ROCm/aiter/pull/8071) | [Triton/Gluon] [gfx1250] Sparse MLA with a 640 B FP8 KV reco... | @omuhamma | draft | 2026-11-17 | 2026-12-12 |
| [#9634](https://github.com/ROCm/aiter/pull/9634) | [ROCm][Perf] Integrate iter-60-hd512-verify-hip-combine-kasv... | @mpashkovskii | draft | 2026-12-12 | 2026-12-12 |
| [#8624](https://github.com/ROCm/aiter/pull/8624) | [FlyDSL] [Bugfix] [gfx950] Fix LDS races in the A16W16 GEMM ... | @thechenli | open | 2026-11-25 | 2026-12-12 |
| [#8666](https://github.com/ROCm/aiter/pull/8666) | [HIP] fmha_v3_bwd: accept rng_state=None without dropout | @JohnNikolay84 | open | 2026-11-25 | 2026-12-12 |
| [#9626](https://github.com/ROCm/aiter/pull/9626) | [ROCm][Perf] Integrate iter-53-sliding-hd256-prefill-attn in... | @mpashkovskii | draft | 2026-12-11 | 2026-12-11 |
| [#9625](https://github.com/ROCm/aiter/pull/9625) | Stacked moe kernel for inkling2small | @JohnNikolay84 | draft | 2026-12-11 | 2026-12-11 |
| [#7111](https://github.com/ROCm/aiter/pull/7111) | Alizaidy/gfx1250 qwen support | @Boss2002n | draft | 2026-10-28 | 2026-12-11 |
| [#7941](https://github.com/ROCm/aiter/pull/7941) | [ASM] [gfx950] Add single-launch fused TP MXFP4/MXFP8 MoE + ... | @samremes | draft | 2026-11-13 | 2026-12-11 |
| [#9591](https://github.com/ROCm/aiter/pull/9591) | [MoE] Align serving CSV keys across lookup and merge validat... | @ZhiweiYan-96 | draft | 2026-12-11 | 2026-12-11 |
| [#9587](https://github.com/ROCm/aiter/pull/9587) | fix(quant): include the first row in per-tensor Triton quant... | @ZhiweiYan-96 | draft | 2026-12-11 | 2026-12-11 |
| [#8673](https://github.com/ROCm/aiter/pull/8673) | [FlyDSL] [Feature] [Perf] Fused MoE routing (sqrt-softplus t... | @amd-pedghazi | draft | 2026-11-25 | 2026-12-11 |
| [#9590](https://github.com/ROCm/aiter/pull/9590) | [FlyDSL] Enable the gfx942 M32 Down tile for per-token FP8 K... | @ZhiweiYan-96 | draft | 2026-12-11 | 2026-12-11 |
| [#9584](https://github.com/ROCm/aiter/pull/9584) | fix(quant): return unit scales for zero rows in Triton per-t... | @ZhiweiYan-96 | draft | 2026-12-11 | 2026-12-11 |
| [#9237](https://github.com/ROCm/aiter/pull/9237) | [FlyDSL] MegaMoeTP ar: fused tail on the two-shot bf16 all-r... | @ganyi1996ppo | draft | 2026-12-04 | 2026-12-11 |
| [#6358](https://github.com/ROCm/aiter/pull/6358) | [Config] [gfx1250] Select the FlyDSL kernel for 20 BF16 GEMM... | @jhinpan | open | 2026-10-10 | 2026-12-11 |
| [#9568](https://github.com/ROCm/aiter/pull/9568) | [HIP] Fix dynamic per-token FP8 and INT8 scales for all-zero... | @ZhiweiYan-96 | draft | 2026-12-10 | 2026-12-11 |
| [#8757](https://github.com/ROCm/aiter/pull/8757) | KDA layer: gemm_precision="mxfp8" (Megatron-LM / TE MXFP8 re... | @huizzhan | draft | 2026-11-26 | 2026-12-11 |
| [#8754](https://github.com/ROCm/aiter/pull/8754) | [WIP] KDA projection GEMMs: full-tile epilogues (determinist... | @huizzhan | draft | 2026-11-26 | 2026-12-11 |
| [#8739](https://github.com/ROCm/aiter/pull/8739) | [FlyDSL] [gfx950] Kimi-K3 KDA layer backward ops | @huizzhan | draft | 2026-11-26 | 2026-12-11 |
| [#8741](https://github.com/ROCm/aiter/pull/8741) | [FlyDSL] [gfx950] Kimi-K3 KDA gated RMSNorm backward | @huizzhan | draft | 2026-11-26 | 2026-12-11 |
| [#9578](https://github.com/ROCm/aiter/pull/9578) | [ROCm][Perf] Integrate iter-52-hd512-prefill-pipe-m2 into th... | @mpashkovskii | draft | 2026-12-10 | 2026-12-10 |
| [#9301](https://github.com/ROCm/aiter/pull/9301) | [FlyDSL] [Bugfix] Run routed ops' bodies under FlyDSL AOT dr... | @josh-schell-amd | draft | 2026-12-05 | 2026-12-10 |
| [#9283](https://github.com/ROCm/aiter/pull/9283) | [ROCm][Perf] Integrate iter-15-verify-attn-decode-cost into ... | @mpashkovskii | draft | 2026-12-05 | 2026-12-10 |
| [#9019](https://github.com/ROCm/aiter/pull/9019) | Compare fp8 GEMM tolerance rules on identical kernel outputs... | @KHassanQazi | draft | 2026-12-01 | 2026-12-10 |
| [#9563](https://github.com/ROCm/aiter/pull/9563) | Defer gfx1250 MegaMoE stage imports to avoid optional Mori d... | @qli88 | draft | 2026-12-10 | 2026-12-10 |
| [#9561](https://github.com/ROCm/aiter/pull/9561) | [ROCm][Perf] Integrate iter-49-hd512-prefill-softmax-bound i... | @mpashkovskii | draft | 2026-12-10 | 2026-12-10 |
| [#6083](https://github.com/ROCm/aiter/pull/6083) | [FlyDSL] FlyDSL QSA indexer scorer + sparse GQA gfx942 perfo... | @SamiAario-AMD | open | 2026-10-02 | 2026-12-10 |
| [#5996](https://github.com/ROCm/aiter/pull/5996) | [FlyDSL] FlyDSL QSA indexer scorer + sparse GQA | @SamiAario-AMD | open | 2026-09-30 | 2026-12-10 |
| [#8265](https://github.com/ROCm/aiter/pull/8265) | [HIP] [Bugfix] Fall back to the mp sort when the moe_sorting... | @yuychang | draft | 2026-11-19 | 2026-12-10 |
| [#6558](https://github.com/ROCm/aiter/pull/6558) | [FlyDSL] [CI] [MoonEP] Run the planner and weight pool on gf... | @JiaoliangYu | open | 2026-10-15 | 2026-12-10 |
| [#6605](https://github.com/ROCm/aiter/pull/6605) | [FlyDSL] [Perf] [gfx950] Swap A/B in the mxfp8 8-wave epilog... | @yangyuhuiling | open | 2026-10-16 | 2026-12-10 |
| [#7153](https://github.com/ROCm/aiter/pull/7153) | [FlyDSL] a16w4 gfx942: opt-in fp8 MFMA mode, and fallback ti... | @MHYangAMD | open | 2026-10-29 | 2026-12-10 |
| [#7867](https://github.com/ROCm/aiter/pull/7867) | [FlyDSL] MegaMoEV2 EP4 V4.1-Flash: fix the large-input scale... | @zhiding512 | open | 2026-11-12 | 2026-12-10 |
| [#8386](https://github.com/ROCm/aiter/pull/8386) | [FlyDSL] [Test] pa_decode: cover four bugs the suite let thr... | @fsx950223 | open | 2026-11-20 | 2026-12-10 |
| [#7431](https://github.com/ROCm/aiter/pull/7431) | [FlyDSL] [JIT] [gfx1250] Optimize grouped MXFP4 native prefi... | @yanguahe | draft | 2026-11-04 | 2026-12-09 |
| [#8656](https://github.com/ROCm/aiter/pull/8656) | [HIP] [quant] per_group_quant_hip: allocate the padded MX-sh... | @ganyi1996ppo | open | 2026-11-25 | 2026-12-14 |
| [#9517](https://github.com/ROCm/aiter/pull/9517) | [HIP] [MLA] Metadata v1.2: plan whole-row batches in one par... | @whx-sjtu | draft | 2026-12-09 | 2026-12-09 |
| [#9515](https://github.com/ROCm/aiter/pull/9515) | [Triton] fused_qk_cat_and_cache_mla: q_nope_prestored for No... | @whx-sjtu | draft | 2026-12-09 | 2026-12-09 |
| [#9342](https://github.com/ROCm/aiter/pull/9342) | [Docs] aiter-config-shape skill: check candidate OPUS kernel... | @demonsan | draft | 2026-12-07 | 2026-12-09 |
| [#8459](https://github.com/ROCm/aiter/pull/8459) | [FlyDSL] [Perf] gfx1250 NVFP4 sparse prefill attention with ... | @XiaobingSuper | draft | 2026-11-23 | 2026-12-09 |
| [#7063](https://github.com/ROCm/aiter/pull/7063) | [FlyDSL] [Feature] Precompile MoE deployments (EP and TP), d... | @zhiding512 | open | 2026-10-28 | 2026-12-09 |
| [#7196](https://github.com/ROCm/aiter/pull/7196) | [FlyDSL] MegaMoEV2: opt-in Stage2 + combine over SDMA with a... | @yangyuhuiling | open | 2026-10-30 | 2026-12-09 |
| [#7264](https://github.com/ROCm/aiter/pull/7264) | [FlyDSL] [JIT] optimize mega moe tp for small token | @binding7012 | open | 2026-11-01 | 2026-12-09 |
| [#8358](https://github.com/ROCm/aiter/pull/8358) | [FlyDSL] MegaMoE small-M: DeepSeek-V4.1-Flash, any experts p... | @zovonoir | open | 2026-11-20 | 2026-12-09 |
| [#8360](https://github.com/ROCm/aiter/pull/8360) | [FlyDSL] [Perf] MegaMoE small-M: pipelined GEMM2, lower per-... | @zovonoir | open | 2026-11-20 | 2026-12-09 |
| [#8396](https://github.com/ROCm/aiter/pull/8396) | [FlyDSL] perf(mega_moe): gfx1250 megakernel with s1f | @XingerZhu | open | 2026-11-20 | 2026-12-09 |
| [#8422](https://github.com/ROCm/aiter/pull/8422) | [FlyDSL] fp8_mqa_logits: caller-owned output | @reger-men | open | 2026-11-21 | 2026-12-09 |
| [#7188](https://github.com/ROCm/aiter/pull/7188) | Tune gfx1250 A4W4 MoE prefill TDM GEMM, retune E96 and add E... | @yanguahe | draft | 2026-10-30 | 2026-12-09 |
| [#5454](https://github.com/ROCm/aiter/pull/5454) | [Perf][gfx1250] Add combined benchmark driver | @JiaoliangYu | draft | 2026-09-11 | 2026-12-08 |
| [#9466](https://github.com/ROCm/aiter/pull/9466) | [gfx1250] Tune Muse Spark's EP experts: grouped a4w4 rows an... | @amd-ruitang3 | draft | 2026-12-08 | 2026-12-08 |
| [#9465](https://github.com/ROCm/aiter/pull/9465) | [FlyDSL] Muse post-expert combine: read the slots from group... | @amd-ruitang3 | draft | 2026-12-08 | 2026-12-08 |
| [#6837](https://github.com/ROCm/aiter/pull/6837) | [FlyDSL] Select a16w4 stage2 reduce for fp4 | @zjin-lcf | open | 2026-10-22 | 2026-12-08 |
| [#9419](https://github.com/ROCm/aiter/pull/9419) | [FlyDSL] [QSA] Add a 304-CU MI300X entry to the sparse prefi... | @tc3oliver | draft | 2026-12-08 | 2026-12-08 |
| [#9384](https://github.com/ROCm/aiter/pull/9384) | [FlyDSL] QSA sparse prefill: head-major packed K/V for HK>1 ... | @tc3oliver | draft | 2026-12-07 | 2026-12-08 |
| [#9439](https://github.com/ROCm/aiter/pull/9439) | [ROCm][Perf] Integrate iter-47-hd512-long-prefill-hip-pipeli... | @mpashkovskii | draft | 2026-12-08 | 2026-12-08 |
| [#7989](https://github.com/ROCm/aiter/pull/7989) | Dev/ms ep32 m4096 bm96 | @Bernard-Liu | draft | 2026-11-15 | 2026-12-08 |
| [#9422](https://github.com/ROCm/aiter/pull/9422) | [FlyDSL] [gfx1250] MXFP8 256x256 PGL GEMM with exact_schedul... | @jli-melchior | draft | 2026-12-08 | 2026-12-08 |
| [#9247](https://github.com/ROCm/aiter/pull/9247) | [FlyDSL] split4: docstring: the bounded wait catches missing... | @ganyi1996ppo | draft | 2026-12-04 | 2026-12-07 |
| [#9398](https://github.com/ROCm/aiter/pull/9398) | [ROCm][Perf] Integrate iter-39-hd512-long-prefill-kernel-75p... | @mpashkovskii | draft | 2026-12-07 | 2026-12-07 |
| [#8347](https://github.com/ROCm/aiter/pull/8347) | [Triton/Gluon] [GFX12] Add a gfx1250 Gluon FP8 PTPC GEMM for... | @omuhamma | draft | 2026-11-20 | 2026-12-07 |
| [#9387](https://github.com/ROCm/aiter/pull/9387) | [gfx950] mHC fused post-pre: M<=64 config TILE_K 16, num_war... | @akash-amd | draft | 2026-12-07 | 2026-12-07 |
| [#9249](https://github.com/ROCm/aiter/pull/9249) | Add an operation catalog  | @RElbers | draft | 2026-12-04 | 2026-12-07 |
| [#9378](https://github.com/ROCm/aiter/pull/9378) | [HIP] [QuickReduce] Add the INT4 mesh all-reduce (AITER_QR_M... | @haoyangli0109 | draft | 2026-12-07 | 2026-12-07 |
| [#9373](https://github.com/ROCm/aiter/pull/9373) | [FlyDSL] gemm_a16w16: opt-in K tails on the gfx950 full-tile... | @huizzhan | draft | 2026-12-07 | 2026-12-07 |
| [#8761](https://github.com/ROCm/aiter/pull/8761) | [FlyDSL] gemm_a16w16 gfx950 HTI: fix the unsplit C-store rac... | @huizzhan | draft | 2026-11-26 | 2026-12-07 |
| [#6742](https://github.com/ROCm/aiter/pull/6742) | [HIP] [JIT] [Kernel] Add HipKittens block-FP8 MoE for gfx950 | @willhu-jpg | open | 2026-10-20 | 2026-12-07 |
| [#8365](https://github.com/ROCm/aiter/pull/8365) | [FlyDSL] gfx1250 PA decode: MXFP8 (E8M0 group-32) output for... | @lirui927 | draft | 2026-11-20 | 2026-12-07 |
| [#8371](https://github.com/ROCm/aiter/pull/8371) | [FlyDSL] [gfx1151] Add GDN prefill support | @tangzzycc | open | 2026-11-20 | 2026-12-07 |
| [#2818](https://github.com/ROCm/aiter/pull/2818) | [FlyDSL] Flydsl implementation of a8w8 blockscale for gfx125... | @omuhamma | open | 2026-04-20 | 2026-12-07 |
| [#9341](https://github.com/ROCm/aiter/pull/9341) | [ROCm][Perf] Integrate iter-37-hd512-verify-attn-read-once i... | @mpashkovskii | draft | 2026-12-07 | 2026-12-07 |
| [#9321](https://github.com/ROCm/aiter/pull/9321) | [FlyDSL] aiter picks the kernel: pull AR + Gemma RMSNorm MXF... | @ganyi1996ppo | draft | 2026-12-06 | 2026-12-06 |
| [#9324](https://github.com/ROCm/aiter/pull/9324) | [ROCm][Perf] Integrate iter-36-hd512-fp8-16k-prefill-attn-ke... | @mpashkovskii | draft | 2026-12-06 | 2026-12-06 |
| [#6524](https://github.com/ROCm/aiter/pull/6524) | [HIP] [MLA][gfx942] Fix BF16 decode dispatch for GQA 64 | @chandankumr | open | 2026-10-14 | 2026-12-06 |
| [#7082](https://github.com/ROCm/aiter/pull/7082) | [HIP] Fuse gfx1250 LL all-reduce RMSNorm FP8 epilogue | @xytpai | open | 2026-10-28 | 2026-12-06 |
| [#7391](https://github.com/ROCm/aiter/pull/7391) |  [Triton/Gluon] gfx950 a16w16: Stream-K for compute-bound sh... | @jamesbowley | draft | 2026-11-03 | 2026-12-05 |
| [#9312](https://github.com/ROCm/aiter/pull/9312) | [ROCm][Perf] Integrate iter-03-hd512-mfma-prefill-kernel int... | @mpashkovskii | draft | 2026-12-05 | 2026-12-05 |
| [#9311](https://github.com/ROCm/aiter/pull/9311) | [ROCm][Perf] Final gates I55 and I62: scale P before the FP8... | @mpashkovskii | draft | 2026-12-05 | 2026-12-05 |
| [#9309](https://github.com/ROCm/aiter/pull/9309) | [Config] [Perf] Add gfx950 block-FP8 fMoE rows for Qwen4-35B... | @hongxiayang | draft | 2026-12-05 | 2026-12-05 |
| [#7783](https://github.com/ROCm/aiter/pull/7783) | [MLA] [RFC #7240] Route mla_sparse_prefill_v41 through the k... | @zhiding512 | open | 2026-11-11 | 2026-12-05 |
| [#7911](https://github.com/ROCm/aiter/pull/7911) | [CI] [Build] [DO NOT MERGE] Use amd-triton/amd-triton-kernel... | @mengfei-jiang | open | 2026-11-13 | 2026-12-05 |
| [#8156](https://github.com/ROCm/aiter/pull/8156) | [FlyDSL] [MoE] Define W4A4 scratch on every HIP graph replay | @zjin-lcf | open | 2026-11-18 | 2026-12-05 |
| [#8292](https://github.com/ROCm/aiter/pull/8292) | [CI] [DO NOT MERGE] ci: run Triton tests on DPX 1-GPU runner | @gyohuangxin | open | 2026-11-19 | 2026-12-05 |
| [#9279](https://github.com/ROCm/aiter/pull/9279) | [Docs] docs: note when roofline analysis doesn't apply to a ... | @zufayu | draft | 2026-12-04 | 2026-12-04 |
| [#9254](https://github.com/ROCm/aiter/pull/9254) | Add moe sorting to catalog  | @RElbers | draft | 2026-12-04 | 2026-12-04 |
| [#8312](https://github.com/ROCm/aiter/pull/8312) | [Triton/Gluon] [GFX12] Add batched mxfp8 gfx1250 gluon | @eky-amd | draft | 2026-11-19 | 2026-12-04 |
| [#9234](https://github.com/ROCm/aiter/pull/9234) | [Triton][gfx1250] Speed up small K=5120 RoPE/MXFP4 query pro... | @junhaha666 | draft | 2026-12-04 | 2026-12-04 |
| [#9241](https://github.com/ROCm/aiter/pull/9241) | [FlyDSL] Allow >4 GiB stage2 reduce outputs with 64-bit addr... | @samremes | draft | 2026-12-04 | 2026-12-04 |
| [#9240](https://github.com/ROCm/aiter/pull/9240) | [ROCm][Perf] Integrate iter-08-mtp-spec-decode into the plug... | @mpashkovskii | draft | 2026-12-04 | 2026-12-04 |
| [#9223](https://github.com/ROCm/aiter/pull/9223) | [FlyDSL] [CI] MegaMoeTP: act_dtype auto takes its a16w4 rang... | @ganyi1996ppo | draft | 2026-12-04 | 2026-12-04 |
| [#8062](https://github.com/ROCm/aiter/pull/8062) | [FlyDSL] HSTU Forward performance improvement with ping-pong... | @hellozhuo-amd | draft | 2026-11-16 | 2026-12-04 |
| [#9092](https://github.com/ROCm/aiter/pull/9092) | [Triton/Gluon] [Kernel] Fuse MORI receive-side local routing | @DaiXindi-AMD | draft | 2026-12-02 | 2026-12-04 |
| [#9094](https://github.com/ROCm/aiter/pull/9094) | [Triton/Gluon] [Bugfix] Zero dK/dV before the fused MHA back... | @DaiXindi-AMD | draft | 2026-12-02 | 2026-12-04 |
| [#9079](https://github.com/ROCm/aiter/pull/9079) | [Triton/Gluon] [Feature] Add shared MXFP4 Wgrad metadata hel... | @DaiXindi-AMD | draft | 2026-12-02 | 2026-12-04 |
| [#8464](https://github.com/ROCm/aiter/pull/8464) | [OPUS] Define Latent MoE grouped-GEMM backward for Kimi-K3/K... | @minmengdie | draft | 2026-11-23 | 2026-12-04 |
| [#5549](https://github.com/ROCm/aiter/pull/5549) | [CK] [FlyDSL] [FMoE] Enable Silu A16W4 INTERLEAVE fused_moe ... | @SamiAario-AMD | open | 2026-09-15 | 2026-12-04 |
| [#7346](https://github.com/ROCm/aiter/pull/7346) | [FlyDSL] dist: public SP APIs: PCP graph_capture, head excha... | @whx-sjtu | open | 2026-11-02 | 2026-12-04 |
| [#8045](https://github.com/ROCm/aiter/pull/8045) | [Feature][MoE] fused_moe: Accept a caller's plain-layout MoE... | @EricKing626 | open | 2026-11-16 | 2026-12-04 |
| [#8145](https://github.com/ROCm/aiter/pull/8145) | [Triton/Gluon] [gfx1250] Add tuned TP4 FP4 all-gather | @vgokhale | open | 2026-11-18 | 2026-12-04 |
| [#8147](https://github.com/ROCm/aiter/pull/8147) | [Triton/Gluon] [gfx1250] Optimize TP4 BF16 all-reduce for la... | @vgokhale | open | 2026-11-18 | 2026-12-04 |
| [#9182](https://github.com/ROCm/aiter/pull/9182) | [ROCm][Perf] Integrate iter-13-fp8-kv-cache into the plugin | @mpashkovskii | draft | 2026-12-03 | 2026-12-03 |
| [#8967](https://github.com/ROCm/aiter/pull/8967) | [CK] [Bugfix] Key the A8W8 tuned lookup by weight dtype | @AndreasKaratzas | draft | 2026-11-30 | 2026-12-03 |
| [#9179](https://github.com/ROCm/aiter/pull/9179) | Omuhamma/a16w16 tail | @omuhamma | draft | 2026-12-03 | 2026-12-03 |
| [#5025](https://github.com/ROCm/aiter/pull/5025) | [FlyDSL] jdbmm backward pass | @SamiAario-AMD | draft | 2026-08-26 | 2026-12-03 |
| [#9078](https://github.com/ROCm/aiter/pull/9078) | [HIP] [Feature] Support H2560 in fused MXFP4 MoE sort and qu... | @giovanniguastiamd | draft | 2026-12-02 | 2026-12-03 |
| [#4610](https://github.com/ROCm/aiter/pull/4610) | [FlyDSL] Add Kimi K3 Attention Residual kernel | @anhminhnguyenhoang | open | 2026-08-06 | 2026-12-03 |
| [#9117](https://github.com/ROCm/aiter/pull/9117) | [ROCm][Perf] Integrate iter-27-spec-decode-dspark-pp2 into t... | @mpashkovskii | draft | 2026-12-03 | 2026-12-03 |
| [#6754](https://github.com/ROCm/aiter/pull/6754) | [FlyDSL] [Muse Spark] Muse MoE GEMM and finalize on MXFP4 we... | @azaidy | open | 2026-10-21 | 2026-12-03 |
| [#7005](https://github.com/ROCm/aiter/pull/7005) | [DSV4.1Flash][MoE tuning] MoE tuner fixes for DEP | @heachary | open | 2026-10-27 | 2026-12-03 |
| [#8642](https://github.com/ROCm/aiter/pull/8642) | [FlyDSL] mxfp8 8-wave GEMM: SwiGLU-OAI + MXFP8 (w4) epilogue... | @Jasen2201 | draft | 2026-11-25 | 2026-12-02 |
| [#8643](https://github.com/ROCm/aiter/pull/8643) | [HIP] [JIT] [Perf] [MoE] MiniMax-M3.1 TP1: one-launch MoE so... | @Jasen2201 | draft | 2026-11-25 | 2026-12-02 |
| [#8593](https://github.com/ROCm/aiter/pull/8593) | [HIP] [JIT] [Perf] [MoE] MiniMax-M3.1 TP1: ragged-tile MXFP4... | @Jasen2201 | draft | 2026-11-24 | 2026-12-02 |
| [#8641](https://github.com/ROCm/aiter/pull/8641) | [FlyDSL] [MoE] [Config] MXMOE GEMM1 _ks2_ad1_ps for MiniMax-... | @Jasen2201 | draft | 2026-11-25 | 2026-12-02 |
| [#8590](https://github.com/ROCm/aiter/pull/8590) | [Config] MiniMax-M3 / M3.1 TP1: MXFP4 MoE prefill rows (128 ... | @Jasen2201 | draft | 2026-11-24 | 2026-12-02 |
| [#9056](https://github.com/ROCm/aiter/pull/9056) | [ROCm][Perf] Global hd512 decode attention on gfx942: XCD-aw... | @mpashkovskii | draft | 2026-12-02 | 2026-12-02 |
| [#9053](https://github.com/ROCm/aiter/pull/9053) | [FlyDSL] [gfx1250] 1x32 full-M: 3-rank K split; MiniMax-M3 D... | @XiaobingSuper | draft | 2026-12-02 | 2026-12-02 |
| [#8462](https://github.com/ROCm/aiter/pull/8462) | [FlyDSL] [Perf] gfx1250 NVFP4 sparse decode: plan-free launc... | @XiaobingSuper | draft | 2026-11-23 | 2026-12-02 |
| [#8592](https://github.com/ROCm/aiter/pull/8592) | [HIP] [JIT] [Perf] MiniMax-M3.1 TP1: add+RMSNorm with MXFP8/... | @Jasen2201 | draft | 2026-11-24 | 2026-12-02 |
| [#8602](https://github.com/ROCm/aiter/pull/8602) | [Config] MiniMax-M3.1 TP1: MXFP8 linear rows (8-wave, mxpsh ... | @Jasen2201 | draft | 2026-11-24 | 2026-12-02 |
| [#9038](https://github.com/ROCm/aiter/pull/9038) | kimi-k31 pd megamoe ep | @billishyahao | draft | 2026-12-02 | 2026-12-02 |
| [#9036](https://github.com/ROCm/aiter/pull/9036) | [ROCm][Perf] Integrate iter-05-mi350p-fmoe-tuned-rows into t... | @mpashkovskii | draft | 2026-12-02 | 2026-12-02 |
| [#7210](https://github.com/ROCm/aiter/pull/7210) | [Perf] Reduce fused MoE dispatcher keyword matching overhead | @xytpai | open | 2026-10-30 | 2026-12-02 |
| [#8000](https://github.com/ROCm/aiter/pull/8000) | [FlyDSL] [Perf] pa_decode: gfx950 MXFP4 KV — MTP, large grou... | @zhiding512 | open | 2026-11-16 | 2026-12-02 |
| [#8024](https://github.com/ROCm/aiter/pull/8024) | [FlyDSL][gfx950] Tune DSV4.1 MXFP8 Q-a+KV prefill at four M ... | @xytpai | open | 2026-11-16 | 2026-12-02 |
| [#9027](https://github.com/ROCm/aiter/pull/9027) | [Triton/Gluon] [MHA] bench_mha: time the backward with do_be... | @micmelesse | draft | 2026-12-01 | 2026-12-01 |
| [#8898](https://github.com/ROCm/aiter/pull/8898) | [ASM] [Bugfix] gemm_a4w4: opt-in batch-invariant mode | @josh-schell-amd | draft | 2026-11-29 | 2026-12-01 |
| [#9028](https://github.com/ROCm/aiter/pull/9028) | [FlyDSL] sparse_mla_fwd: route rope-free prefill to an 8-wav... | @hellozhuo-amd | draft | 2026-12-01 | 2026-12-01 |
| [#9021](https://github.com/ROCm/aiter/pull/9021) | [Triton/Gluon] [Perf] gfx1250 unified attention: token-block... | @xiaohuguo2023 | draft | 2026-12-01 | 2026-12-01 |
| [#9005](https://github.com/ROCm/aiter/pull/9005) | [ROCm][Perf] gfx942 prefill launch configs for hd512/hd256 u... | @mpashkovskii | draft | 2026-12-01 | 2026-12-01 |
| [#8050](https://github.com/ROCm/aiter/pull/8050) | Waqahmed/silotiger 1364 base (Do not merge) | @waqahmed-amd-fi | draft | 2026-11-16 | 2026-12-01 |
| [#4519](https://github.com/ROCm/aiter/pull/4519) | [Triton] Fix gfx950 small-M AFP4WFP4 correctness | @LiuYinfeng01 | draft | 2026-08-03 | 2026-12-01 |
| [#7108](https://github.com/ROCm/aiter/pull/7108) | [HIP] [Feature] Allow explicit Even activation-scale selecti... | @XinyuJiangCMU | open | 2026-10-28 | 2026-12-01 |
| [#7992](https://github.com/ROCm/aiter/pull/7992) | [gfx1250] Add gfx1250 ReplaySSM KDA verification | @Liang-jianhao97 | open | 2026-11-15 | 2026-12-01 |
| [#7343](https://github.com/ROCm/aiter/pull/7343) | [FlyDSL] [Perf] fn-resident mHC pre GEMM for gfx950 prefill | @anhminhnguyenhoang | draft | 2026-11-02 | 2026-11-30 |
| [#7714](https://github.com/ROCm/aiter/pull/7714) | [FlyDSL] Add hc_seam: fused hyper-connection gated-residual ... | @johannes-graner | draft | 2026-11-10 | 2026-11-30 |
| [#8919](https://github.com/ROCm/aiter/pull/8919) | [Test] Config collision guard: check every runtime-registere... | @demonsan | draft | 2026-11-30 | 2026-11-30 |
| [#8379](https://github.com/ROCm/aiter/pull/8379) | [MoE] gfx942: fall back MXFP4 MoE activation to bf16 (no FP4... | @tnguyeng | draft | 2026-11-20 | 2026-11-30 |
| [#6172](https://github.com/ROCm/aiter/pull/6172) | [ASM] [HIP] [JIT] [Hardware][MI300X] gfx942 asm GEMM with BF... | @jhartika-amd | open | 2026-10-06 | 2026-12-16 |
| [#8909](https://github.com/ROCm/aiter/pull/8909) | [Triton/Gluon] attn_res_gate gfx1250: chunked rows, prefetch... | @gbyu-amd | draft | 2026-11-30 | 2026-11-30 |
| [#5244](https://github.com/ROCm/aiter/pull/5244) | [FlyDSL] Dev/ubench gemm | @yadaish | open | 2026-09-03 | 2026-11-30 |
| [#5260](https://github.com/ROCm/aiter/pull/5260) | [FlyDSL] Add tuned BF16 GEMM configs for GLM-5.2 decode shap... | @nehaprakriya | open | 2026-09-03 | 2026-11-30 |
| [#8569](https://github.com/ROCm/aiter/pull/8569) | [FlyDSL] pa_decode: GPU grouping planner for cascade decode | @mpashkovskii | draft | 2026-11-24 | 2026-11-30 |
| [#8900](https://github.com/ROCm/aiter/pull/8900) | [CK] [Tune] [Bugfix] a4w4: whole CK N tiles only, CK rows il... | @demonsan | draft | 2026-11-30 | 2026-11-30 |
| [#8847](https://github.com/ROCm/aiter/pull/8847) | [ASM] [Bugfix] a4w4: skip f4gemm kernels wrong at a partial ... | @demonsan | draft | 2026-11-27 | 2026-11-30 |
| [#7633](https://github.com/ROCm/aiter/pull/7633) | [Config] [FlyDSL] MiniMax-M3.1 EP4/EP8 fused-MoE tuned rows ... | @ganyi1996ppo | draft | 2026-11-09 | 2026-11-29 |
| [#3757](https://github.com/ROCm/aiter/pull/3757) | ASM support for AITERKER-112 | @JohnNikolay84 | open | 2026-06-16 | 2026-11-29 |
| [#3243](https://github.com/ROCm/aiter/pull/3243) | [FIX] fmha bwd test coverage | @JaxChen29 | open | 2026-05-18 | 2026-11-29 |
| [#8887](https://github.com/ROCm/aiter/pull/8887) | [Triton/Gluon] attn_res benchmark: separate timing and repor... | @yanxuer-999 | draft | 2026-11-29 | 2026-11-29 |
| [#7223](https://github.com/ROCm/aiter/pull/7223) | [FlyDSL] [Perf] Keep FP4 quantization K-splits before select... | @xytpai | open | 2026-10-30 | 2026-11-29 |
| [#7785](https://github.com/ROCm/aiter/pull/7785) | [Config] Add gfx950 BF16 GEMM tunings for Muse Spark | @zijiecode | open | 2026-11-11 | 2026-11-29 |
| [#7904](https://github.com/ROCm/aiter/pull/7904) | [FlyDSL] Prune gfx1250 TDM GEMM tuning search space | @xytpai | open | 2026-11-13 | 2026-11-29 |
| [#7929](https://github.com/ROCm/aiter/pull/7929) | [FlyDSL] Reduce gfx1250 TDM split-K synchronization overhead... | @xytpai | open | 2026-11-13 | 2026-11-29 |
| [#5301](https://github.com/ROCm/aiter/pull/5301) | [FlyDSL] [Kernel] gfx950 FP8 sparse MLA prefill and decode (... | @JohnQin-llm | open | 2026-09-07 | 2026-11-28 |
| [#7698](https://github.com/ROCm/aiter/pull/7698) | [HIP] [FlyDSL] conv3d gfx1250: fold small-C convs, FlyDSL pr... | @huizzhan | open | 2026-11-10 | 2026-11-28 |
| [#6510](https://github.com/ROCm/aiter/pull/6510) | [Triton/Gluon] [GFX12] 8-wave-ping-pong mxfp8 GEMM | @k50112113 | draft | 2026-10-14 | 2026-11-27 |
| [#7677](https://github.com/ROCm/aiter/pull/7677) | [Triton/Gluon] [gfx1250] unified_attention 2D: bound gathere... | @vgokhale | open | 2026-11-09 | 2026-11-27 |
| [#7342](https://github.com/ROCm/aiter/pull/7342) | [Triton/Gluon] [CI] [DO NOT MERGE] : Migrating Triton tests ... | @pelumi1163 | open | 2026-11-02 | 2026-11-27 |
| [#8857](https://github.com/ROCm/aiter/pull/8857) | [Tune] [Bugfix] --run_config <tuned_csv> runs without the de... | @demonsan | draft | 2026-11-27 | 2026-11-27 |
| [#8851](https://github.com/ROCm/aiter/pull/8851) | [FlyDSL] TP2 multi-relay (K=1..3) and TP4 sender-owned xGMI ... | @samremes | draft | 2026-11-27 | 2026-11-27 |
| [#8327](https://github.com/ROCm/aiter/pull/8327) | [FlyDSL] gfx950 paged FP8 MQA logits: write -inf past each M... | @amd-sriram | draft | 2026-11-19 | 2026-11-27 |
| [#8824](https://github.com/ROCm/aiter/pull/8824) | [Tune][MoE] gfx1250 grouped tuner: search both GEMMs' knobs,... | @gbyu-amd | draft | 2026-11-27 | 2026-11-27 |
| [#8465](https://github.com/ROCm/aiter/pull/8465) | [FlyDSL] [Perf] MiniMax-M3 prefill scorer and sparse attenti... | @ganyi1996ppo | draft | 2026-11-23 | 2026-11-27 |
| [#5543](https://github.com/ROCm/aiter/pull/5543) | [FlyDSL] Add token-major layout option to GDN prefill h kern... | @johannes-graner | open | 2026-09-15 | 2026-11-27 |
| [#5801](https://github.com/ROCm/aiter/pull/5801) | [FlyDSL] Fix gfx1250 TDM grouped GEMM bias index missing in ... | @JadenMathias | open | 2026-09-23 | 2026-11-27 |
| [#6267](https://github.com/ROCm/aiter/pull/6267) | [FlyDSL] [Build] [GEMM] Add optional RDNA3 FlyDSL A8W8 backe... | @Yasei-no-otoko | open | 2026-10-08 | 2026-11-27 |
| [#6433](https://github.com/ROCm/aiter/pull/6433) | [Config] [Perf] Add gfx950 DSV4.1 Flash TP4 fused-shared-exp... | @kevin-mii | open | 2026-10-12 | 2026-11-27 |
| [#6861](https://github.com/ROCm/aiter/pull/6861) | [FlyDSL] [MoE] Add optional per_slot_output for fused_moe | @kliuae | open | 2026-10-23 | 2026-11-27 |
| [#7017](https://github.com/ROCm/aiter/pull/7017) | [FlyDSL] Add gfx942 FP4 paged MQA logits for decode and pref... | @akii96 | open | 2026-10-27 | 2026-11-27 |
| [#7119](https://github.com/ROCm/aiter/pull/7119) | [FlyDSL] Fix gfx1250 GEMM output offset overflow | @chandankumr | open | 2026-10-29 | 2026-11-27 |
| [#7548](https://github.com/ROCm/aiter/pull/7548) | [HIP] [FlyDSL] Port gfx1250 TDM HGEMM and source tuning spac... | @xytpai | open | 2026-11-06 | 2026-11-27 |
| [#7674](https://github.com/ROCm/aiter/pull/7674) | [FlyDSL] Add FP32 output to gfx950 skinny HGEMM | @xytpai | open | 2026-11-09 | 2026-11-27 |
| [#7805](https://github.com/ROCm/aiter/pull/7805) | [FlyDSL] [AOT] Assign into FakeTensor slices without reachin... | @zhiding512 | open | 2026-11-11 | 2026-11-27 |
| [#7839](https://github.com/ROCm/aiter/pull/7839) | [FlyDSL] [Fix] Preserve inverse route map for gfx1250 TP A-p... | @xytpai | open | 2026-11-11 | 2026-11-27 |
| [#4539](https://github.com/ROCm/aiter/pull/4539) | [HIP] Cache the paged_attention_v1 launch plan to fix batch=... | @zjin-lcf | open | 2026-08-03 | 2026-11-26 |
| [#7605](https://github.com/ROCm/aiter/pull/7605) | [FlyDSL] [Bugfix] gfx1250 grouped MoE GEMM: store the output... | @hubertlu-tw | open | 2026-11-07 | 2026-11-26 |
| [#8589](https://github.com/ROCm/aiter/pull/8589) | [HIP] [FlyDSL] [CI] [MoE] MXMOE GEMM1 _bf16q: round to bf16 ... | @Jasen2201 | draft | 2026-11-24 | 2026-12-02 |
| [#8591](https://github.com/ROCm/aiter/pull/8591) | [HIP] [JIT] MiniMax-M3.1 TP1: qknorm_v3, the q/k/index norm,... | @Jasen2201 | draft | 2026-11-24 | 2026-11-25 |
| [#8594](https://github.com/ROCm/aiter/pull/8594) | [HIP] [JIT] MiniMax-M3 TP1: token-tiled FP8 sparse prefill a... | @Jasen2201 | draft | 2026-11-24 | 2026-11-25 |
| [#8595](https://github.com/ROCm/aiter/pull/8595) | [HIP] [JIT] MiniMax-M3 TP1: fused FP8 index block scorer wit... | @Jasen2201 | draft | 2026-11-24 | 2026-11-25 |
| [#8700](https://github.com/ROCm/aiter/pull/8700) | [Perf][gfx942] Route MI300X/MI325X decode top-k to the FlyDS... | @xaguilar-amd | draft | 2026-11-25 | 2026-11-25 |
| [#7879](https://github.com/ROCm/aiter/pull/7879) | [FlyDSL] [Bugfix] Support gfx950 GEMM operands of 4 GiB or m... | @amd-bartgips | draft | 2026-11-12 | 2026-11-25 |
| [#8468](https://github.com/ROCm/aiter/pull/8468) | Feat/ms ep32 opt | @Bernard-Liu | draft | 2026-11-23 | 2026-11-25 |
| [#8568](https://github.com/ROCm/aiter/pull/8568) | [FlyDSL] pa_decode: cascade (shared-prefix) decode attention... | @mpashkovskii | draft | 2026-11-24 | 2026-11-25 |
| [#8538](https://github.com/ROCm/aiter/pull/8538) | [Triton/Gluon] [gfx1250] KDA gating: take an FP16 or BF16 st... | @gbyu-amd | draft | 2026-11-24 | 2026-11-25 |
| [#8645](https://github.com/ROCm/aiter/pull/8645) | [Config] MiniMax-M3 router GEMM: fp32-accumulating 4096 and ... | @Jasen2201 | draft | 2026-11-25 | 2026-11-25 |
| [#8644](https://github.com/ROCm/aiter/pull/8644) | [HIP] [JIT] [Perf] MiniMax-M3 TP1 token-tiled sparse prefill... | @Jasen2201 | draft | 2026-11-25 | 2026-11-25 |
| [#8640](https://github.com/ROCm/aiter/pull/8640) | [HIP] [JIT] [Perf] [MoE] MiniMax-M3.1 TP1: 8-wave ragged-til... | @Jasen2201 | draft | 2026-11-25 | 2026-12-02 |
| [#8586](https://github.com/ROCm/aiter/pull/8586) | [FlyDSL] [gfx1250] Kimi-K3 TP1 decode: mxfp8_128 rows for ev... | @zejunchen-zejun | draft | 2026-11-24 | 2026-11-25 |
| [#8415](https://github.com/ROCm/aiter/pull/8415) | [HIP] Fix pa_v1 workspace region offsets for MTP | @fsx950223 | draft | 2026-11-21 | 2026-11-25 |
| [#8601](https://github.com/ROCm/aiter/pull/8601) | [Config] [gfx1250] Kimi-K3 TP1 prefill: mxfp8_128 rows at M ... | @zejunchen-zejun | draft | 2026-11-24 | 2026-11-24 |
| [#8579](https://github.com/ROCm/aiter/pull/8579) | [Config] [FlyDSL] [gfx1250] Kimi-K3 TP1 decode mx128 rows (o... | @zejunchen-zejun | draft | 2026-11-24 | 2026-11-24 |
| [#6623](https://github.com/ROCm/aiter/pull/6623) | [Config][GEMM][gfx950] Qwen3.8-27B ViT BF16 GEMM shapes (tun... | @vorapolsiloai | draft | 2026-10-16 | 2026-11-24 |
| [#7117](https://github.com/ROCm/aiter/pull/7117) | [Triton/Gluon] [Config] a4w4: dispatch triton_preshuffle tun... | @vorapolsiloai | draft | 2026-10-28 | 2026-11-24 |
| [#7280](https://github.com/ROCm/aiter/pull/7280) | [Perf] mha: flash_attn_varlen_fp8_pertensor_func writes into... | @vorapolsiloai | draft | 2026-11-01 | 2026-11-24 |
| [#8191](https://github.com/ROCm/aiter/pull/8191) | [Config] [Perf] MiniMax-M3.1 TP2 MXFP8 GEMM: qkv_proj rows a... | @vorapolsiloai | draft | 2026-11-18 | 2026-11-24 |
| [#8192](https://github.com/ROCm/aiter/pull/8192) | [Config] [Perf] MiniMax-M3.1 TP2 MXFP4 MoE (E=128): use the ... | @vorapolsiloai | draft | 2026-11-18 | 2026-11-24 |
| [#8193](https://github.com/ROCm/aiter/pull/8193) | [ASM] [Perf] MXFP4 MoE stage 2: opt-in gfx950 flat/dense ker... | @vorapolsiloai | draft | 2026-11-18 | 2026-11-24 |
| [#8542](https://github.com/ROCm/aiter/pull/8542) | [FlyDSL] gfx1250 mha bwd: hdim 128 FlyDSL backward (opt-in) | @slippedJim | draft | 2026-11-24 | 2026-11-24 |
| [#8543](https://github.com/ROCm/aiter/pull/8543) | [Triton/Gluon] [gfx1250] ReplaySSM KDA: take an FP16 or BF16... | @gbyu-amd | draft | 2026-11-24 | 2026-11-24 |
| [#8536](https://github.com/ROCm/aiter/pull/8536) | [FlyDSL] [gfx1250-strict] Fix grouped FP4 MoE WMMA on A0 | @JiaoliangYu | draft | 2026-11-24 | 2026-11-24 |
| [#5891](https://github.com/ROCm/aiter/pull/5891) | [HIP] [FlyDSL] [CI] [MoE]: Optimize MiMo MXFP4 EP8/EP16 on g... | @sammysun0711 | open | 2026-09-27 | 2026-11-24 |
| [#8477](https://github.com/ROCm/aiter/pull/8477) | [WIP] Add SiTU-and-mul backward for Kimi-K3/K3.1 | @xiangM99 | draft | 2026-11-23 | 2026-11-23 |
| [#8453](https://github.com/ROCm/aiter/pull/8453) | [FlyDSL] [MegaMoE] Tune DeepSeek-V4.1-Flash EP8 at 49 expert... | @Fangzhou-Ai | draft | 2026-11-22 | 2026-11-22 |
| [#7081](https://github.com/ROCm/aiter/pull/7081) | [FlyDSL] Optimize gfx1250 PA partitions and packed attention | @fsx950223 | open | 2026-10-28 | 2026-11-22 |
| [#4741](https://github.com/ROCm/aiter/pull/4741) | [FlyDSL] [Build] Add gfx950 Kimi Delta Attention prefill ker... | @amd-wsung102 | open | 2026-08-13 | 2026-11-21 |
| [#6511](https://github.com/ROCm/aiter/pull/6511) | [CK] [FlyDSL] fix(fused_moe): make the MXFP4 MoE stage2 epil... | @Qubitium | open | 2026-10-14 | 2026-11-21 |
| [#8345](https://github.com/ROCm/aiter/pull/8345) | [Misc] tuned_gemm: log an untuned a16w16 shape once, not onc... | @ZhengGong-amd | draft | 2026-11-20 | 2026-11-20 |
| [#7909](https://github.com/ROCm/aiter/pull/7909) | [ASM] [HIP] fix(mla): use native MI350 Q32 kernel for BF16 Q... | @fangche123 | draft | 2026-11-13 | 2026-11-19 |
| [#5849](https://github.com/ROCm/aiter/pull/5849) | [Tuning] A family-agnostic race for large candidate fields (... | @amd-bartgips | draft | 2026-09-25 | 2026-11-19 |
| [#8256](https://github.com/ROCm/aiter/pull/8256) | Dev/dsv41 flash ep8 ep16 | @yadaish | draft | 2026-11-19 | 2026-11-19 |
| [#4566](https://github.com/ROCm/aiter/pull/4566) | fix(jit): isolate AITER extensions from HIP interposers | @JohnQin-llm | open | 2026-08-05 | 2026-11-19 |
| [#4616](https://github.com/ROCm/aiter/pull/4616) | [FlyDSL] MLA kernel flydsl bf16 | @ahmed-bsod | open | 2026-08-06 | 2026-11-19 |
| [#4998](https://github.com/ROCm/aiter/pull/4998) | [bugfix] Fix caching of dynamic FlyDSL stage2 tensors | @RolaoDenthu | open | 2026-08-25 | 2026-11-19 |
| [#5460](https://github.com/ROCm/aiter/pull/5460) | [FlyDSL] Store fp8 MoE stage2 output through 64-bit pointers | @jamesbowley | open | 2026-09-11 | 2026-11-19 |
| [#7035](https://github.com/ROCm/aiter/pull/7035) | [OPUS] [CI] [GEMM] Keep GLM-5.3 indexer prefills consistent ... | @Qubitium | open | 2026-10-27 | 2026-11-19 |
| [#6969](https://github.com/ROCm/aiter/pull/6969) | Feat/proxy model gfx1250 1023 | @kkHuang-amd | draft | 2026-10-26 | 2026-11-19 |
| [#8243](https://github.com/ROCm/aiter/pull/8243) | [Triton/Gluon] [GFX12] UA3D Tunning | @k50112113 | draft | 2026-11-18 | 2026-11-18 |
| [#8132](https://github.com/ROCm/aiter/pull/8132) | [Triton/Gluon] unified_attention decode bf16 query over fp8 ... | @amd-mghanimi | draft | 2026-11-17 | 2026-11-18 |
| [#8206](https://github.com/ROCm/aiter/pull/8206) | Add embedded sorting moe kernel for conc128 | @antsaukk | draft | 2026-11-18 | 2026-11-18 |
| [#7946](https://github.com/ROCm/aiter/pull/7946) | [gfx1250] [Perf] FP8 varlen ASM prefill: split the keys of a... | @gbyu-amd | draft | 2026-11-13 | 2026-11-18 |
| [#8130](https://github.com/ROCm/aiter/pull/8130) | [Triton/Gluon] [gfx1250] Unified attention 2D prefill: fixed... | @michael604work | draft | 2026-11-17 | 2026-11-17 |
| [#8129](https://github.com/ROCm/aiter/pull/8129) | [Triton/Gluon] [gfx1250] Unified attention 2D: K/V TDM ring ... | @michael604work | draft | 2026-11-17 | 2026-11-17 |
| [#8065](https://github.com/ROCm/aiter/pull/8065) | [Gluon] KDA: batch-invariant decode (kda_bi_decode) | @indianspeedster | draft | 2026-11-16 | 2026-11-17 |
| [#8113](https://github.com/ROCm/aiter/pull/8113) | [Gluon] Attention: batch-invariant sparse MLA forward (spars... | @indianspeedster | draft | 2026-11-17 | 2026-11-17 |
| [#8112](https://github.com/ROCm/aiter/pull/8112) | [Triton/Gluon] Attention: batch-invariant DSA indexer (dsa_i... | @indianspeedster | draft | 2026-11-17 | 2026-11-17 |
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
| [#4810](https://github.com/ROCm/aiter/pull/4810) | [FlyDSL] registering ops in pytorch | @mohbasit | open | 2026-08-17 | 2026-11-14 |
| [#4905](https://github.com/ROCm/aiter/pull/4905) | [FlyDSL] [Build] Use upstream parallel scheduler for AOT bui... | @zhiding512 | open | 2026-08-21 | 2026-11-14 |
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
| [#7835](https://github.com/ROCm/aiter/pull/7835) | [Feature] gfx1250 MLA: MXFP4 packed KV cache formats (writer... | @ppalanga | draft | 2026-11-11 | 2026-11-11 |
| [#7834](https://github.com/ROCm/aiter/pull/7834) | [Bugfix] gfx1250 MLA decode: fix the NVFP4 KV cache's PV tok... | @ppalanga | draft | 2026-11-11 | 2026-11-11 |
| [#7795](https://github.com/ROCm/aiter/pull/7795) | [FlyDSL] Cache gfx1250 decode MoE gather routes within each ... | @xytpai | draft | 2026-11-11 | 2026-11-11 |
| [#7810](https://github.com/ROCm/aiter/pull/7810) | [Comm] Prefetch gfx1250 TP4 PullQ4 peer loads; M3 prefill-se... | @xytpai | draft | 2026-11-11 | 2026-11-11 |
| [#7806](https://github.com/ROCm/aiter/pull/7806) | fused_moe: take a caller presort on moe_sorting-layout pipel... | @zhuyuhua-v | draft | 2026-11-11 | 2026-11-11 |
| [#6812](https://github.com/ROCm/aiter/pull/6812) | [CI] Include tests/ directory in test sharding | @okakarpa | open | 2026-10-22 | 2026-11-11 |
| [#7766](https://github.com/ROCm/aiter/pull/7766) | [Triton/Gluon] [gfx1250] unified_attention 3D: causal-mask o... | @michael604work | draft | 2026-11-10 | 2026-11-10 |
| [#7761](https://github.com/ROCm/aiter/pull/7761) | [FlyDSL] Fuse a two-norm residual boundary into INT4 QuickRe... | @amd-mghanimi | draft | 2026-11-10 | 2026-11-10 |
| [#7749](https://github.com/ROCm/aiter/pull/7749) | [Triton/Gluon] [Config] [gfx950] unified_attention: 128-CU s... | @mpashkovskii | draft | 2026-11-10 | 2026-11-10 |
| [#7732](https://github.com/ROCm/aiter/pull/7732) | [Triton][MoE] Add a16w16 Triton stages to the fused_moe 2-st... | @amd-mghanimi | draft | 2026-11-10 | 2026-11-10 |
| [#7722](https://github.com/ROCm/aiter/pull/7722) | [Triton/Gluon] [GFX12] MLA decode: partitioned-LDS kernel fo... | @Dewei-Wang-sh | draft | 2026-11-10 | 2026-11-10 |
| [#7693](https://github.com/ROCm/aiter/pull/7693) | [FlyDSL] Add static-ring BF16 projection GEMM for gfx950 | @xytpai | draft | 2026-11-10 | 2026-11-10 |
| [#7678](https://github.com/ROCm/aiter/pull/7678) | [Triton/Gluon] [gfx1250] fused_qk_norm_mrope_cache: A8K4V8 c... | @vgokhale | draft | 2026-11-09 | 2026-11-09 |
| [#7618](https://github.com/ROCm/aiter/pull/7618) | [FlyDSL] Optimize gfx1250 MiniMax-M3 paged attention and pla... | @zhiding512 | draft | 2026-11-08 | 2026-11-09 |
| [#4647](https://github.com/ROCm/aiter/pull/4647) | [FlyDSL] [MoE]: reuse stage-1(gate up) scratch buffer across... | @xiaohuguo2023 | open | 2026-08-09 | 2026-11-08 |
| [#7368](https://github.com/ROCm/aiter/pull/7368) | Decouple MoE public names from backends (#7150 batch 1) | @zufayu | draft | 2026-11-03 | 2026-11-07 |
| [#7454](https://github.com/ROCm/aiter/pull/7454) | [Triton/Gluon] Allow pa_decode_gluon query length 8 | @amd-mghanimi | draft | 2026-11-04 | 2026-11-06 |
| [#7537](https://github.com/ROCm/aiter/pull/7537) | [FlyDSL] FP4 row-group MQA logits: opt-in |s| epilogue and 1... | @AMD-yanfeiwang | draft | 2026-11-06 | 2026-11-06 |
| [#6482](https://github.com/ROCm/aiter/pull/6482) | [Tune] Make pretune fail on tuner errors and rebuild every i... | @a-canadasruiz | draft | 2026-10-13 | 2026-11-06 |
| [#6532](https://github.com/ROCm/aiter/pull/6532) | [Tune] Report online fmoe tune failures and share one tune p... | @a-canadasruiz | draft | 2026-10-14 | 2026-11-06 |
| [#5058](https://github.com/ROCm/aiter/pull/5058) | [FlyDSL] [ROCm] Keep untuned SiLU A4W4 on native CK | @andyluo7 | open | 2026-08-27 | 2026-11-06 |
| [#7304](https://github.com/ROCm/aiter/pull/7304) | [CI] Rebalance slow op tests across shards | @zufayu | draft | 2026-11-02 | 2026-11-06 |
| [#6526](https://github.com/ROCm/aiter/pull/6526) | [FlyDSL] [gfx1250] [MoE] Copy each prequantized a1 row once ... | @lalala-sh | open | 2026-10-14 | 2026-11-05 |
| [#6305](https://github.com/ROCm/aiter/pull/6305) | [Test] Time with cuda.Event when the torch build has no Kine... | @zufayu | draft | 2026-10-09 | 2026-11-05 |
| [#7478](https://github.com/ROCm/aiter/pull/7478) | [Config] Add Gemma-4-E4B bf16 GEMM configs for gfx950 (MI350... | @mpashkovskii | draft | 2026-11-04 | 2026-11-04 |
| [#4365](https://github.com/ROCm/aiter/pull/4365) | [Bugfix][MLA] Gate gfx942 native qh64 fp8 decode to page_siz... | @MohitAMD | open | 2026-07-24 | 2026-11-04 |
| [#7448](https://github.com/ROCm/aiter/pull/7448) | [Triton/Gluon] [Config] [gfx950] unified_attention: bf16 hea... | @mpashkovskii | draft | 2026-11-04 | 2026-11-04 |
| [#7180](https://github.com/ROCm/aiter/pull/7180) | [CI] Cache compiled objects across builds with ccache (2h16m... | @zufayu | draft | 2026-10-30 | 2026-11-04 |
| [#6598](https://github.com/ROCm/aiter/pull/6598) | [FlyDSL] [MoE] Fix stage-1 grid leaving padded intermediate ... | @micah-wil | open | 2026-10-15 | 2026-11-04 |
| [#7419](https://github.com/ROCm/aiter/pull/7419) | [FlyDSL] [gfx1250] Fix a K-split race in the fused EP psum-q... | @k50112113 | draft | 2026-11-03 | 2026-11-03 |
| [#7386](https://github.com/ROCm/aiter/pull/7386) | [Bugfix] Allow gfx942 FlyDSL a16w4 and a16wi4 MoE tuning | @amd-oshkarav | draft | 2026-11-03 | 2026-11-03 |
| [#4023](https://github.com/ROCm/aiter/pull/4023) | feat(prezero): fuse split-K GEMM output zeroing into the pre... | @ColorsWind | open | 2026-06-30 | 2026-11-03 |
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
| [#4072](https://github.com/ROCm/aiter/pull/4072) | [FlyDSL] [Bugfix] Grouped MoE build should respect GPU_ARCHS | @simondanielsson | open | 2026-07-03 | 2026-11-01 |
| [#4219](https://github.com/ROCm/aiter/pull/4219) | support test csv | @yadaish | open | 2026-07-13 | 2026-11-01 |
| [#4378](https://github.com/ROCm/aiter/pull/4378) | [CI] [MLA] Deterministic single-split decode option for repr... | @MohitAMD | open | 2026-07-24 | 2026-11-01 |
| [#4848](https://github.com/ROCm/aiter/pull/4848) | [FlyDSL] [MoE] Address expert weights past 4 GB in the MoE G... | @dianzhan0124 | open | 2026-08-19 | 2026-11-01 |
| [#5450](https://github.com/ROCm/aiter/pull/5450) | [FlyDSL] [CI] [Bugfix] Rebase large MoE expert weights | @xudonlyu | open | 2026-09-11 | 2026-11-01 |
| [#5559](https://github.com/ROCm/aiter/pull/5559) | [Bugfix][MLA] Fix reduce_partial_map over-allocation when ma... | @xiaohuguo2023 | open | 2026-09-15 | 2026-11-01 |
| [#5752](https://github.com/ROCm/aiter/pull/5752) | [FlyDSL] [gfx1250] Optimize A4W4 MoE prefill with A preshuff... | @yanguahe | open | 2026-09-22 | 2026-11-01 |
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
| [#4327](https://github.com/ROCm/aiter/pull/4327) | [HIP] [MLA v4 nm] Drop kv_last_page_lens from ABI + self-con... | @amd-ruitang3 | open | 2026-07-21 | 2026-10-27 |
| [#4923](https://github.com/ROCm/aiter/pull/4923) | [Docs] : fix MI300A gfx target in attention docs (gfx942, no... | @zjin-lcf | open | 2026-08-23 | 2026-10-27 |
| [#6971](https://github.com/ROCm/aiter/pull/6971) | [MLA] Return a valid LSE from single-split BF16 QH64/QH128 d... | @maeehart | draft | 2026-10-26 | 2026-10-26 |
| [#6613](https://github.com/ROCm/aiter/pull/6613) | [Triton][MHA] Proposal: Triton harness tunes MHA tiles for t... | @amd-bartgips | draft | 2026-10-16 | 2026-10-26 |
| [#4713](https://github.com/ROCm/aiter/pull/4713) | [mla] fp8: don't KeyError on unlisted folded query widths in... | @xiaohuguo2023 | open | 2026-08-12 | 2026-10-26 |
| [#6759](https://github.com/ROCm/aiter/pull/6759) | [Triton/Gluon] Retune gfx950 Triton ops that regressed with ... | @yanxuer-999 | draft | 2026-10-21 | 2026-10-25 |
| [#6882](https://github.com/ROCm/aiter/pull/6882) | [CI] Upgrade shared PyTorch images to ROCm 10.1 and PyTorch ... | @rkayaith | draft | 2026-10-23 | 2026-10-23 |
| [#2912](https://github.com/ROCm/aiter/pull/2912) | [Triton/Gluon] rmsnorm gluon kernel created for gfx1250 | @amd-jrosas | open | 2026-04-24 | 2026-10-23 |
| [#5384](https://github.com/ROCm/aiter/pull/5384) | [Triton/Gluon] Move gluon mla_gluon kernel into _gluon_kerne... | @vgokhale | draft | 2026-09-09 | 2026-10-22 |
| [#6698](https://github.com/ROCm/aiter/pull/6698) | add bmm apf8wfp8 gemm and inverse rope quant kernel | @ahmed-bsod | draft | 2026-10-20 | 2026-10-20 |
| [#6052](https://github.com/ROCm/aiter/pull/6052) | [FlyDSL] [CI] MegaMoE: stage1_fused/stage2_fused switches, m... | @yanboshao | draft | 2026-10-01 | 2026-10-20 |
| [#6628](https://github.com/ROCm/aiter/pull/6628) | Optimize mxfp4 gfx1250 gluon | @azaidy | draft | 2026-10-16 | 2026-10-19 |
| [#5532](https://github.com/ROCm/aiter/pull/5532) | Add --fused-expert option to 2stage moe tests | @JohnNikolay84 | draft | 2026-09-15 | 2026-10-18 |
| [#5654](https://github.com/ROCm/aiter/pull/5654) | [ASM] Fix gfx950 GQA16 FP8 paged attention short-tail NaNs | @fangche123 | draft | 2026-09-18 | 2026-10-16 |
| [#5347](https://github.com/ROCm/aiter/pull/5347) | [Feature] Add manifest-driven static-page batch prefill disp... | @vstakhov-amd | draft | 2026-09-08 | 2026-10-14 |
| [#5692](https://github.com/ROCm/aiter/pull/5692) | [Triton/Gluon] [ASM] [HIP] Chefang/fix pa gqa16 short tail p... | @fangche123 | draft | 2026-09-20 | 2026-10-14 |
| [#6311](https://github.com/ROCm/aiter/pull/6311) | [Perf][gfx1250] Add  ubench for atlas runner | @JiaoliangYu | draft | 2026-10-09 | 2026-10-13 |
| [#6434](https://github.com/ROCm/aiter/pull/6434) | [Triton/Gluon] PA decode: split PS work on whole partitions,... | @jiaqiang-dot-liu | draft | 2026-10-12 | 2026-10-12 |
| [#6330](https://github.com/ROCm/aiter/pull/6330) | [FlyDSL] A4W4 compact MoE: MXFP4 prefill MoE for gfx950 (Min... | @akii96 | draft | 2026-10-09 | 2026-10-10 |
| [#4641](https://github.com/ROCm/aiter/pull/4641) | [FlyDSL] Add SwiGLU activation to moe_gemm_2stage stage1 ker... | @akii96 | draft | 2026-08-08 | 2026-10-10 |
| [#6186](https://github.com/ROCm/aiter/pull/6186) | testintel: add missing test for kernel (created by lixzhang) | @jiagaoxiang | draft | 2026-10-06 | 2026-10-09 |
| [#6155](https://github.com/ROCm/aiter/pull/6155) | [Triton/Gluon] [Do Not Merge] add multimodal prefix support ... | @amd-xavierwang | draft | 2026-10-05 | 2026-10-09 |
| [#6314](https://github.com/ROCm/aiter/pull/6314) | [FlyDSL] gfx942 a16w4: route SwiGLU through the kernel that ... | @msaffari-amd | draft | 2026-10-09 | 2026-10-09 |
| [#5445](https://github.com/ROCm/aiter/pull/5445) | [Test] Sweep the per-row top-k kernels across M, N and top_k | @zufayu | draft | 2026-09-11 | 2026-10-08 |
| [#2277](https://github.com/ROCm/aiter/pull/2277) | [Triton MoE] Add optimized Gluon kernel for AMD CDNA3 with K... | @jwu10003 | open | 2026-03-14 | 2026-10-07 |
| [#2865](https://github.com/ROCm/aiter/pull/2865) | Add qwen3.5 397b mxfp4 fmoe tuning | @mqhc2020 | open | 2026-04-22 | 2026-10-07 |
| [#2891](https://github.com/ROCm/aiter/pull/2891) | [Bug] Default value of ChunkQ in deepgemm could lead to divi... | @qli88 | draft | 2026-04-24 | 2026-10-07 |
| [#2919](https://github.com/ROCm/aiter/pull/2919) | Add paged_attention_ragged_nhd | @apinge | draft | 2026-04-27 | 2026-10-07 |
| [#3556](https://github.com/ROCm/aiter/pull/3556) | Fix e8m0 conversion to fp32 | @Arech8 | open | 2026-06-05 | 2026-10-07 |
| [#3600](https://github.com/ROCm/aiter/pull/3600) | Update flydsl to 0.2.0.dev20260608+c957349 | @xudoyuan | open | 2026-06-08 | 2026-10-07 |
| [#3763](https://github.com/ROCm/aiter/pull/3763) | Update flydsl to 0.2.2.dev658 | @xudoyuan | open | 2026-06-17 | 2026-10-07 |
| [#4061](https://github.com/ROCm/aiter/pull/4061) | docs(csrc): condense verbose comments (comments-only, no cod... | @carlushuang | draft | 2026-07-02 | 2026-10-07 |
| [#4062](https://github.com/ROCm/aiter/pull/4062) | docs(python): condense verbose comments (comments-only, no c... | @carlushuang | draft | 2026-07-02 | 2026-10-07 |
| [#4127](https://github.com/ROCm/aiter/pull/4127) | Add Opus PA decode skeleton with self-contained sp3 MFMA ker... | @fangche123 | draft | 2026-07-08 | 2026-10-07 |
| [#4182](https://github.com/ROCm/aiter/pull/4182) | CI: add SGLang DSV4Pro FP8 1P1D workflow | @gyohuangxin | draft | 2026-07-10 | 2026-10-07 |
| [#4238](https://github.com/ROCm/aiter/pull/4238) | fix gemm a16w8/a8w8 scale regression | @yanxuer-999 | draft | 2026-07-14 | 2026-10-07 |
| [#4255](https://github.com/ROCm/aiter/pull/4255) | fix(triton): support paged MQA logits on gfx1201 | @liminfei-amd | open | 2026-07-16 | 2026-10-07 |
| [#4385](https://github.com/ROCm/aiter/pull/4385) | [Bugfix][Triton] Avoid RDNA4 unified attention LDS overflow | @hogeheer499-commits | open | 2026-07-25 | 2026-10-07 |
| [#4466](https://github.com/ROCm/aiter/pull/4466) | [NO MERGE] Add gfx942 FWD split kv | @ipanfilo | draft | 2026-07-30 | 2026-10-07 |
| [#4663](https://github.com/ROCm/aiter/pull/4663) | [tune] DSv4 bf16: add gfx950 LM-head GEMM configs (N=129280,... | @jiacao-amd | draft | 2026-08-10 | 2026-10-07 |
| [#4681](https://github.com/ROCm/aiter/pull/4681) | [gluon][mla][gfx950] add M-pack MTP regime (bh16mpack) | @yanxuer-999 | draft | 2026-08-11 | 2026-10-07 |
| [#4739](https://github.com/ROCm/aiter/pull/4739) | [Misc] Harden AITER_ASM_DIR code-object loading | @fjankovi | draft | 2026-08-13 | 2026-10-07 |
| [#4762](https://github.com/ROCm/aiter/pull/4762) | feat(moe): consume prepared stage1 activation scales | @JohnQin-llm | open | 2026-08-14 | 2026-10-07 |
| [#4775](https://github.com/ROCm/aiter/pull/4775) | [Attention] Expose paged MQA SplitKV override | @AMD-yanfeiwang | draft | 2026-08-15 | 2026-10-07 |
| [#4812](https://github.com/ROCm/aiter/pull/4812) | Fix gfx1250 (NPS2, DPX mode) custom all-reduce input publica... | @hubertlu-tw | draft | 2026-08-17 | 2026-10-07 |
| [#4845](https://github.com/ROCm/aiter/pull/4845) | [HIP] Support mixed-dtype inputs in biased grouped top-k | @BadrBasowid | open | 2026-08-19 | 2026-10-07 |
| [#4881](https://github.com/ROCm/aiter/pull/4881) | [CI] ci: add DCO signoff check | @gyohuangxin | draft | 2026-08-20 | 2026-10-07 |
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
| [#8180](https://github.com/ROCm/aiter/pull/8180) | [Triton/Gluon] gfx1250 bf16 MHA forward: subtiled, warp-pipe... | @nsusanto | merged | 2026-11-18 | 2026-12-28 |
| [#10203](https://github.com/ROCm/aiter/pull/10203) | [Triton/Gluon] [Bugfix] gemm_a8w8_blockscale: compute the x ... | @XiaobingSuper | merged | 2026-12-24 | 2026-12-28 |
| [#10359](https://github.com/ROCm/aiter/pull/10359) | [FlyDSL] [gfx1250] gate_up GEMM with fused SwiGLU + MXFP8 qu... | @yhl-amd | merged | 2026-12-28 | 2026-12-28 |
| [#10280](https://github.com/ROCm/aiter/pull/10280) | [Triton/Gluon] [Bugfix] Fused RMSNorm + FP8 quant: keep eps ... | @zufayu | merged | 2026-12-25 | 2026-12-28 |
| [#10041](https://github.com/ROCm/aiter/pull/10041) | [FlyDSL] [Feature] Add deterministic BF16 fused MoE on gfx94... | @amd-yashagar | merged | 2026-12-21 | 2026-12-28 |
| [#9569](https://github.com/ROCm/aiter/pull/9569) | [Triton/Gluon] [gfx1250] gemm_a16w32: split-K in one launch,... | @nsusanto | merged | 2026-12-10 | 2026-12-28 |
| [#10362](https://github.com/ROCm/aiter/pull/10362) | [FlyDSL] [gfx942] Accelerate deterministic BF16 D128 varlen ... | @charlieguo1106 | merged | 2026-12-28 | 2026-12-28 |
| [#9821](https://github.com/ROCm/aiter/pull/9821) | [CI] PR self-review: read heavy CI from the Aiter Heavy CI S... | @eppaneamd | merged | 2026-12-16 | 2026-12-28 |
| [#10132](https://github.com/ROCm/aiter/pull/10132) | [MoE] FP8 tuned rows for Qwen3.5-397B on MI300X, 128 and 64 ... | @kevinwang-gfx9 | merged | 2026-12-23 | 2026-12-28 |
| [#10107](https://github.com/ROCm/aiter/pull/10107) | [MoE] [Bugfix] Accept num_local_tokens with a static per-ten... | @kevinwang-gfx9 | merged | 2026-12-22 | 2026-12-28 |
| [#10296](https://github.com/ROCm/aiter/pull/10296) | [CK] [Bugfix] Repin composable_kernel to 43648b36 for the de... | @sunxm2357 | merged | 2026-12-25 | 2026-12-28 |
| [#10306](https://github.com/ROCm/aiter/pull/10306) | [CI] Reuse Aiter wheel build container and pip cache | @gyohuangxin | merged | 2026-12-26 | 2026-12-28 |
| [#9510](https://github.com/ROCm/aiter/pull/9510) | [HIP] [JIT] Add gfx1201 paged prefill and dense attention fo... | @stevenshenyj | merged | 2026-12-09 | 2026-12-28 |
| [#10182](https://github.com/ROCm/aiter/pull/10182) | [Config] [Perf] DeepSeek-V4.1-Flash gfx950 TP2/TP4: retune 2... | @chao-xu-spec | merged | 2026-12-24 | 2026-12-28 |
| [#10371](https://github.com/ROCm/aiter/pull/10371) | [CI] Address weekly security scan findings | @gyohuangxin | merged | 2026-12-28 | 2026-12-28 |
| [#10355](https://github.com/ROCm/aiter/pull/10355) | [CI] CI: auto-update split test times | @aiter-gh-app[bot] | merged | 2026-12-28 | 2026-12-28 |
| [#9497](https://github.com/ROCm/aiter/pull/9497) | [CI] [Build] refactor(review-pr): a finder/reader panel run ... | @zufayu | merged | 2026-12-09 | 2026-12-28 |
| [#10060](https://github.com/ROCm/aiter/pull/10060) | [JIT] [Build] [CI] Batch-invariant BF16 D128 varlen prefill ... | @juuso-oskari | merged | 2026-12-21 | 2026-12-28 |
| [#10278](https://github.com/ROCm/aiter/pull/10278) | [HIP] fused_norm_rope_attn_rope_cast h16: dword moves remove... | @ZhangLirong-amd | merged | 2026-12-25 | 2026-12-28 |
| [#10354](https://github.com/ROCm/aiter/pull/10354) | [Docs] docs: fix BUILD.md link in May 2026 newsletter | @agilealpha1 | merged | 2026-12-28 | 2026-12-28 |
| [#10350](https://github.com/ROCm/aiter/pull/10350) | [Test] [Bugfix] a16w16 lookup test: give the mocked devices ... | @xiaohuguo2023 | merged | 2026-12-28 | 2026-12-28 |
| [#9453](https://github.com/ROCm/aiter/pull/9453) | [FlyDSL] [MI300X] MegaMoEGfx942: Muse Spark layer, per-chann... | @mjkvaak-amd | merged | 2026-12-08 | 2026-12-28 |
| [#9010](https://github.com/ROCm/aiter/pull/9010) | [gfx1250][MegaMoE] Add effective overlap ratios, stage timin... | @yanboshao | merged | 2026-12-01 | 2026-12-28 |
| [#10352](https://github.com/ROCm/aiter/pull/10352) | [CI] Move tuning tests out of standard shard | @gyohuangxin | merged | 2026-12-28 | 2026-12-28 |
| [#10201](https://github.com/ROCm/aiter/pull/10201) | [Bugfix] Drop the old MoE stage 2 scratch reference before a... | @Arist12 | merged | 2026-12-24 | 2026-12-28 |
| [#10342](https://github.com/ROCm/aiter/pull/10342) | [CI] Build the cp310 release wheels again | @eppaneamd | merged | 2026-12-27 | 2026-12-28 |
| [#9927](https://github.com/ROCm/aiter/pull/9927) | [Perf] Cache Mega-MHC workspace plans and device CU count | @JiaoliangYu | merged | 2026-12-18 | 2026-12-28 |
| [#9769](https://github.com/ROCm/aiter/pull/9769) | [FlyDSL] [gfx1250] [MoE] IOD-local MoE weights: contiguous a... | @liyjiang | merged | 2026-12-15 | 2026-12-28 |
| [#9454](https://github.com/ROCm/aiter/pull/9454) | [HIP] [JIT] fea: gfx1250 two-shot AR + RMSNorm for large inp... | @TennyWang1223 | merged | 2026-12-08 | 2026-12-28 |
| [#10022](https://github.com/ROCm/aiter/pull/10022) | [ASM] [Bugfix] Prevent out-of-bounds LSE reads in gfx942 sli... | @slippedJim | merged | 2026-12-21 | 2026-12-27 |
| [#9435](https://github.com/ROCm/aiter/pull/9435) | [FlyDSL] [CK] [HIP] [Perf] Move 49 gfx950 FP4 MoE configurat... | @Bernard-Liu | merged | 2026-12-08 | 2026-12-27 |
| [#10273](https://github.com/ROCm/aiter/pull/10273) | [CK] [HIP] [FlyDSL] Retire CK LayerNorm and tune wide rows o... | @coderfeli | merged | 2026-12-25 | 2026-12-27 |
| [#10310](https://github.com/ROCm/aiter/pull/10310) | [FlyDSL][MoE] Move the remaining gfx950 256-CU CK MoE rows t... | @coderfeli | merged | 2026-12-26 | 2026-12-27 |
| [#10200](https://github.com/ROCm/aiter/pull/10200) | [Triton/Gluon] sparse_mla: run the gfx950 fp8 kernel on cach... | @chao-xu-spec | merged | 2026-12-24 | 2026-12-27 |
| [#10064](https://github.com/ROCm/aiter/pull/10064) | [Triton/Gluon] [Config] Tune gfx1250 Gluon A8W8 blockscale G... | @lucas-santos-amd | merged | 2026-12-21 | 2026-12-27 |
| [#10172](https://github.com/ROCm/aiter/pull/10172) | [Triton/Gluon] chunk_kda: bf16 recurrent state on gfx1250 | @lucas-santos-amd | merged | 2026-12-23 | 2026-12-26 |
| [#10214](https://github.com/ROCm/aiter/pull/10214) | [Triton/Gluon] [Config] Add gfx1201 defaults and tune gemm_a... | @klin-amd | merged | 2026-12-24 | 2026-12-26 |
| [#8957](https://github.com/ROCm/aiter/pull/8957) | [Triton/Gluon] [Feature] Sol tilt: build the e4m3 planes in ... | @nsakkine | merged | 2026-11-30 | 2026-12-26 |
| [#10126](https://github.com/ROCm/aiter/pull/10126) | [Triton/Gluon] [Bugfix] Triton MHA kvcache FP8: apply softma... | @LiuYinfeng01 | merged | 2026-12-23 | 2026-12-26 |
| [#10112](https://github.com/ROCm/aiter/pull/10112) | [Triton/Gluon] [Bugfix] Triton MHA v3 FP8: keep small probab... | @LiuYinfeng01 | merged | 2026-12-22 | 2026-12-26 |
| [#10058](https://github.com/ROCm/aiter/pull/10058) | [Triton/Gluon] [Config] [Perf] Tune preshuffled FP8 blocksca... | @klin-amd | merged | 2026-12-21 | 2026-12-26 |
| [#10057](https://github.com/ROCm/aiter/pull/10057) | [Triton/Gluon] [Config] [Perf] Tune FP8 blockscale GEMM for ... | @klin-amd | merged | 2026-12-21 | 2026-12-26 |
| [#10056](https://github.com/ROCm/aiter/pull/10056) | [Triton/Gluon] [Config] [Perf] Tune BF16 GEMM for M=17-32 on... | @klin-amd | merged | 2026-12-21 | 2026-12-26 |
| [#9868](https://github.com/ROCm/aiter/pull/9868) | [Triton/Gluon] [Config] [Perf] Tune gfx1250 Gluon a4w4 MoE f... | @lucas-santos-amd | merged | 2026-12-17 | 2026-12-26 |
| [#9785](https://github.com/ROCm/aiter/pull/9785) | [Triton/Gluon] [Perf] Skip unused output clears and log-sum-... | @klin-amd | merged | 2026-12-16 | 2026-12-26 |
| [#9034](https://github.com/ROCm/aiter/pull/9034) | [Triton/Gluon] [Config] Retune the gfx1100 gemm_a16w4 per-sh... | @klin-amd | merged | 2026-12-02 | 2026-12-26 |
| [#8987](https://github.com/ROCm/aiter/pull/8987) | [Triton/Gluon] [Config] Tune gfx1100 unified_attention confi... | @klin-amd | merged | 2026-12-01 | 2026-12-26 |
| [#8446](https://github.com/ROCm/aiter/pull/8446) | [Triton/Gluon] Add fused_indexed_gated_residual_layernorm_ad... | @klin-amd | merged | 2026-11-22 | 2026-12-26 |
| [#8426](https://github.com/ROCm/aiter/pull/8426) | [Triton/Gluon] [Config] Tune gfx1151 gemm_afp4wfp4 defaults ... | @klin-amd | merged | 2026-11-21 | 2026-12-26 |
| [#8183](https://github.com/ROCm/aiter/pull/8183) | [Triton/Gluon] [Config] Tune gfx1150 gemm_afp4wfp4 defaults ... | @klin-amd | merged | 2026-11-18 | 2026-12-26 |
| [#7843](https://github.com/ROCm/aiter/pull/7843) | [Triton/Gluon] [Config] Add gfx1201 ff_a16w16_fused configs | @klin-amd | merged | 2026-11-12 | 2026-12-26 |
| [#7307](https://github.com/ROCm/aiter/pull/7307) | [Triton/Gluon] Add channel_rmsnorm: RMS norm over dim 1 + ac... | @klin-amd | merged | 2026-11-02 | 2026-12-26 |
| [#8114](https://github.com/ROCm/aiter/pull/8114) | [Triton/Gluon] [gfx950] unified_attention: keep head-192 spe... | @tkarttunen | merged | 2026-11-17 | 2026-12-26 |
| [#10286](https://github.com/ROCm/aiter/pull/10286) | [Triton/Gluon] [FlyDSL] [OPUS] [Bugfix] Read arch and CU cou... | @valarLip | merged | 2026-12-25 | 2026-12-26 |
| [#9605](https://github.com/ROCm/aiter/pull/9605) | MHA v4: causal kv_splits="auto" models the launch's work-gro... | @jcaraban | merged | 2026-12-11 | 2026-12-26 |
| [#10209](https://github.com/ROCm/aiter/pull/10209) | [FlyDSL] [Perf] Optimize V4.1-Flash EP8 A4W4 decode on gfx95... | @binding7012 | merged | 2026-12-24 | 2026-12-26 |
| [#9854](https://github.com/ROCm/aiter/pull/9854) | [GEMM] gfx1250-strict: route the fp32-scale block-scale bpre... | @JiaoliangYu | merged | 2026-12-17 | 2026-12-26 |
| [#8026](https://github.com/ROCm/aiter/pull/8026) | [OPUS] [HIP] Add opus gfx950 a8w8 mxfp8 1x32 gemm bpreshuffl... | @Fyzyukk | merged | 2026-11-16 | 2026-12-26 |
| [#10065](https://github.com/ROCm/aiter/pull/10065) | [HIP] [JIT] [gfx942] mega_mhc: add the prefill rows path for... | @bobofang11235 | merged | 2026-12-21 | 2026-12-25 |
| [#9344](https://github.com/ROCm/aiter/pull/9344) | [ASM] [Bugfix] Add barriers before LDS reuse in gfx950 fmoe ... | @jgong5 | merged | 2026-12-07 | 2026-12-25 |
| [#10274](https://github.com/ROCm/aiter/pull/10274) | [CI] ci: fallback to prior main wheel record for reuse | @gyohuangxin | merged | 2026-12-25 | 2026-12-25 |
| [#10197](https://github.com/ROCm/aiter/pull/10197) | [FlyDSL] [Perf] Add AOT caching and worker warmup for FMHA f... | @charlieguo1106 | merged | 2026-12-24 | 2026-12-25 |
| [#9739](https://github.com/ROCm/aiter/pull/9739) | [ASM] [HIP] [CI] [gfx1250] pa_decode_bf16: fix head_major me... | @fangche123 | merged | 2026-12-15 | 2026-12-25 |
| [#10198](https://github.com/ROCm/aiter/pull/10198) | [Triton/Gluon] [gfx1250] unified_attention: gate the 2D gluo... | @zhaoyuWORK-777 | merged | 2026-12-24 | 2026-12-25 |
| [#10070](https://github.com/ROCm/aiter/pull/10070) | [ASM] [Bugfix] gfx950 fmha_v3 fwd hd256 bf16 group: end the ... | @alexioslyrakis-amd | merged | 2026-12-21 | 2026-12-25 |
| [#7667](https://github.com/ROCm/aiter/pull/7667) | [FlyDSL] [gfx1250] Batched mxfp8 GEMM fused-quant epilogue: ... | @yhl-amd | merged | 2026-11-09 | 2026-12-25 |
| [#6692](https://github.com/ROCm/aiter/pull/6692) | [CK] [Bugfix] FMoE tuner: use all sources for shapes FlyDSL ... | @tc3oliver | merged | 2026-10-20 | 2026-12-25 |
| [#6693](https://github.com/ROCm/aiter/pull/6693) | [Config] Qwen3.8-Flash-Next FP8 fused-MoE tuned configs for ... | @tc3oliver | merged | 2026-10-20 | 2026-12-25 |
| [#6445](https://github.com/ROCm/aiter/pull/6445) | [Triton/Gluon] Gluon PA decode: ragged (varlen) query suppor... | @andrei-kochin | merged | 2026-10-12 | 2026-12-24 |
| [#10020](https://github.com/ROCm/aiter/pull/10020) | [OPUS] fix(bf16): fix fp32_to_bf16 rm=1 shift precedence and... | @djsaunde | merged | 2026-12-21 | 2026-12-24 |
| [#10062](https://github.com/ROCm/aiter/pull/10062) | [CK] deterministic gemm ck cohere | @Chi-Chu319 | merged | 2026-12-21 | 2026-12-24 |
| [#9931](https://github.com/ROCm/aiter/pull/9931) | [Triton/Gluon] [Bugfix] Support non-power-of-two head dimens... | @klin-amd | merged | 2026-12-18 | 2026-12-24 |
| [#8717](https://github.com/ROCm/aiter/pull/8717) | [Triton/Gluon] bench_fused_indexed_gated_residual: time the ... | @Shan2L | merged | 2026-11-26 | 2026-12-24 |
| [#8362](https://github.com/ROCm/aiter/pull/8362) | [Triton/Gluon] Opt gptoss120b long context attention | @Emmanuel0612 | merged | 2026-11-20 | 2026-12-24 |
| [#7628](https://github.com/ROCm/aiter/pull/7628) | [Triton/Gluon] [Config] Tune gfx1151 gemm_a16w16 for 18 N/K ... | @klin-amd | merged | 2026-11-08 | 2026-12-24 |
| [#10105](https://github.com/ROCm/aiter/pull/10105) | [Triton/Gluon] [Bugfix] Launch _quant_fused_add_rmsnorm_kern... | @jgong5 | merged | 2026-12-22 | 2026-12-24 |
| [#7627](https://github.com/ROCm/aiter/pull/7627) | [Triton/Gluon] [Config] Add gfx1150 batched_gemm_a16w16 conf... | @klin-amd | merged | 2026-11-08 | 2026-12-24 |
| [#9582](https://github.com/ROCm/aiter/pull/9582) | [HIP] [ASM] feat(mha): paged KV and sliding window for the g... | @fangche123 | merged | 2026-12-11 | 2026-12-24 |
| [#10015](https://github.com/ROCm/aiter/pull/10015) | [ASM] [Bugfix] Use RTNE for gfx942 FP16 FMHA v3 backward | @slippedJim | merged | 2026-12-21 | 2026-12-24 |
| [#8217](https://github.com/ROCm/aiter/pull/8217) | [HIP] [JIT] develop=True ops launch on their tensors' device... | @jcaraban | merged | 2026-11-18 | 2026-12-24 |
| [#10210](https://github.com/ROCm/aiter/pull/10210) | [FlyDSL] Revert #8057 –[gfx1250] Fused SwiGLU and MXFP8 gate... | @yadaish | merged | 2026-12-24 | 2026-12-24 |
| [#7979](https://github.com/ROCm/aiter/pull/7979) | [OPUS] [CK] [HIP] Add opus mxfp4 bpreshuffle nt gemm | @Fyzyukk | merged | 2026-11-15 | 2026-12-24 |
| [#10094](https://github.com/ROCm/aiter/pull/10094) | [HIP] [Triton/Gluon] [Feature] Round biased grouped Top-K we... | @yzhou103 | merged | 2026-12-22 | 2026-12-24 |
| [#10116](https://github.com/ROCm/aiter/pull/10116) | [Config] [Perf] Tuned MoE gate and small-M LM head GEMM rows... | @ZLkanyo009 | merged | 2026-12-22 | 2026-12-24 |

## atom (Active Development)
Repo: `ROCm/ATOM` | Last collected: 2026-12-28T18:17:08Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#4705](https://github.com/ROCm/ATOM/pull/4705) | [Mono] AOT-preload the mono runners' kernels (V4.1, Kimi-K3,... | @coderfeli | open | 2026-12-21 | 2026-12-28 |
| [#4852](https://github.com/ROCm/ATOM/pull/4852) | [Mooncake Store] Drop superseded state images once the Store... | @yitingw1 | open | 2026-12-26 | 2026-12-28 |
| [#4848](https://github.com/ROCm/ATOM/pull/4848) | [rl] DeepSeek-V4.1: LoRA adapters on the attention and the s... | @xysheng-AMD | open | 2026-12-26 | 2026-12-28 |
| [#4900](https://github.com/ROCm/ATOM/pull/4900) | perf(pp): ATOM_PP_HEAD_STEP_LAUNCH=1, the PP head launches o... | @whx-sjtu | open | 2026-12-28 | 2026-12-28 |
| [#4898](https://github.com/ROCm/ATOM/pull/4898) | perf(pp): ATOM_PP_IPC_SLOTS sets the IPC ring's slot count (... | @whx-sjtu | open | 2026-12-28 | 2026-12-28 |
| [#4903](https://github.com/ROCm/ATOM/pull/4903) | [sched] ATOM_PREFILL_SHORTEST_FIRST_MAX_WAIT_S: a bound on t... | @whx-sjtu | open | 2026-12-28 | 2026-12-28 |
| [#3446](https://github.com/ROCm/ATOM/pull/3446) | perf(dsv4): run the shared expert's SwiGLU and MXFP8 quant i... | @yhl-amd | open | 2026-11-16 | 2026-12-28 |
| [#4883](https://github.com/ROCm/ATOM/pull/4883) | Graph capture: do not wait on nccl2's watchdog (torch >= 2.1... | @yitingw1 | open | 2026-12-28 | 2026-12-28 |
| [#4901](https://github.com/ROCm/ATOM/pull/4901) | [CI] Collect GPU traces and input shapes for DeepSeek and Qw... | @mengfei-jiang | open | 2026-12-28 | 2026-12-28 |
| [#4704](https://github.com/ROCm/ATOM/pull/4704) | [Offload] Retire a session's superseded CPU state images (LM... | @ZhangLirong-amd | open | 2026-12-21 | 2026-12-28 |
| [#4405](https://github.com/ROCm/ATOM/pull/4405) | fix(pd): a Mooncake producer reclaims a finished request dec... | @ZhangLirong-amd | open | 2026-12-10 | 2026-12-28 |
| [#4835](https://github.com/ROCm/ATOM/pull/4835) | [CI] Collect GPU traces and input shapes for DeepSeek accura... | @Liang-jianhao97 | open | 2026-12-25 | 2026-12-28 |
| [#4902](https://github.com/ROCm/ATOM/pull/4902) | [dist] Keep userptr memory in workers whose RCCL collectives... | @xysheng-AMD | open | 2026-12-28 | 2026-12-28 |
| [#4642](https://github.com/ROCm/ATOM/pull/4642) | perf(postprocess): carry sampled ids and logprobs on D2HQueu... | @JiaoliangYu | open | 2026-12-18 | 2026-12-28 |
| [#4249](https://github.com/ROCm/ATOM/pull/4249) | [atomesh] share_cache: charge at selection; balance on the r... | @Yuechguo | open | 2026-12-06 | 2026-12-28 |
| [#4787](https://github.com/ROCm/ATOM/pull/4787) | [gfx1250] DeepSeek-V4.1 model-isolated TP4/DEP4 serving reci... | @Wanzizhu | open | 2026-12-24 | 2026-12-28 |
| [#4899](https://github.com/ROCm/ATOM/pull/4899) | perf(kimi_k3): K3.1 prefill hooks kvbq, vgate, ofp8 and the ... | @whx-sjtu | open | 2026-12-28 | 2026-12-28 |
| [#4850](https://github.com/ROCm/ATOM/pull/4850) | [atomrl] GRPOPerf: Qwen3-32B and Qwen3-235B-A22B cases, two ... | @xysheng-AMD | open | 2026-12-26 | 2026-12-28 |
| [#4635](https://github.com/ROCm/ATOM/pull/4635) | perf(engram): skip redundant per-layer sync events when stag... | @JiaoliangYu | open | 2026-12-18 | 2026-12-28 |
| [#4847](https://github.com/ROCm/ATOM/pull/4847) | [atomrl] DeepSeek-V4.1-Flash training model | @xysheng-AMD | open | 2026-12-26 | 2026-12-28 |
| [#4879](https://github.com/ROCm/ATOM/pull/4879) | [Kimi-K3.1] PP8 prefill on k3/perf: PP compile-cache key, si... | @whx-sjtu | open | 2026-12-28 | 2026-12-28 |
| [#3882](https://github.com/ROCm/ATOM/pull/3882) | [gfx1250] Mxfp4 MoE: shuffle weight and scale with moe_shuff... | @Boss2002n | open | 2026-11-26 | 2026-12-28 |
| [#4880](https://github.com/ROCm/ATOM/pull/4880) | [Kimi-K3.1] PD decode node: DSpark block verify, one NoPE ro... | @whx-sjtu | open | 2026-12-28 | 2026-12-28 |
| [#4414](https://github.com/ROCm/ATOM/pull/4414) | perf(moriio): move producer write servicing to a dedicated b... | @JiaoliangYu | open | 2026-12-10 | 2026-12-28 |
| [#4897](https://github.com/ROCm/ATOM/pull/4897) | Carry the FP4 sparse-indexer planes over Mooncake P/D | @MengqingCao | open | 2026-12-28 | 2026-12-28 |
| [#4668](https://github.com/ROCm/ATOM/pull/4668) | [AtomRL] Add Qwen3 DSpark RL draft co-training | @ZhangDanyang-AMD | open | 2026-12-20 | 2026-12-28 |
| [#4895](https://github.com/ROCm/ATOM/pull/4895) | fix(attention): read the MHA cache through kernel-page table... | @ZhangLirong-amd | open | 2026-12-28 | 2026-12-28 |
| [#4793](https://github.com/ROCm/ATOM/pull/4793) | EAGLE/MTP draft, LM head TP pick: fewer launches around the ... | @ZhiweiYan-96 | open | 2026-12-24 | 2026-12-28 |
| [#4872](https://github.com/ROCm/ATOM/pull/4872) | [atomrl] Keep userptr memory in ATOM replicas and teachers t... | @xysheng-AMD | open | 2026-12-27 | 2026-12-28 |
| [#4594](https://github.com/ROCm/ATOM/pull/4594) | aiter_mla: stage DCP prefill indexer key metadata through pe... | @ZhiweiYan-96 | open | 2026-12-17 | 2026-12-28 |
| [#4788](https://github.com/ROCm/ATOM/pull/4788) | feat(eplb): slot_order remote_first, a GPU's slot order for ... | @ZhangLirong-amd | open | 2026-12-24 | 2026-12-28 |
| [#4887](https://github.com/ROCm/ATOM/pull/4887) | [qwen38 mono] Pin the thread index in linear HC prefetch and... | @ZhangLirong-amd | open | 2026-12-28 | 2026-12-28 |
| [#4894](https://github.com/ROCm/ATOM/pull/4894) | MegaMoE: tell aiter's early row sends how many rows every ra... | @qichu-yun | draft | 2026-12-28 | 2026-12-28 |
| [#4278](https://github.com/ROCm/ATOM/pull/4278) | fix(qwen4_exp): gate QSA FlyDSL dispatch on AITER's public s... | @zovonoir | open | 2026-12-07 | 2026-12-28 |
| [#4572](https://github.com/ROCm/ATOM/pull/4572) | perf(qsa): tune MI308X 80-CU decode kv_splits and allow L1 K... | @zovonoir | open | 2026-12-17 | 2026-12-28 |
| [#4573](https://github.com/ROCm/ATOM/pull/4573) | perf(replayssm): resolve gfx942 factorized T<=4 verify per p... | @zovonoir | open | 2026-12-17 | 2026-12-28 |
| [#4652](https://github.com/ROCm/ATOM/pull/4652) | [Perf] Batch digest encoding for KV Store lookup and renewal... | @ZhangLirong-amd | open | 2026-12-19 | 2026-12-28 |
| [#4327](https://github.com/ROCm/ATOM/pull/4327) | fix(sglang): load Qwen4Exp checkpoints into the Native model | @zovonoir | open | 2026-12-08 | 2026-12-28 |
| [#4579](https://github.com/ROCm/ATOM/pull/4579) | Kimi-K3.1: the remaining ATOM perf changes from the optimiza... | @whx-sjtu | open | 2026-12-17 | 2026-12-28 |
| [#4761](https://github.com/ROCm/ATOM/pull/4761) | [API server] Keep prompt ids out of the GC | @ganyi1996ppo | open | 2026-12-23 | 2026-12-28 |
| [#4627](https://github.com/ROCm/ATOM/pull/4627) | perf(spec): overlap post-reply drafter execution with Engine... | @JiaoliangYu | open | 2026-12-18 | 2026-12-28 |
| [#4866](https://github.com/ROCm/ATOM/pull/4866) | loader: unloaded_param_names names a packed parameter's miss... | @ZhangDanyang-AMD | draft | 2026-12-27 | 2026-12-28 |
| [#4865](https://github.com/ROCm/ATOM/pull/4865) | [DFlash2] One layer-stride check for the multi-layer context... | @ZhangDanyang-AMD | draft | 2026-12-27 | 2026-12-28 |
| [#4864](https://github.com/ROCm/ATOM/pull/4864) | [DFlash2] Reuse the DSpark base's block_backbone and prepare... | @ZhangDanyang-AMD | draft | 2026-12-27 | 2026-12-28 |
| [#4125](https://github.com/ROCm/ATOM/pull/4125) | [Model] Add multi-family DFlash2 speculative decoding | @ZhangDanyang-AMD | open | 2026-12-03 | 2026-12-28 |
| [#4538](https://github.com/ROCm/ATOM/pull/4538) | feat(moe): dump per-forward EP expert loads and correlate th... | @amd-ruitang3 | open | 2026-12-16 | 2026-12-28 |
| [#4571](https://github.com/ROCm/ATOM/pull/4571) | perf(qwen4_exp): unlock aiter FlyDSL QSA sparse prefill for ... | @zovonoir | open | 2026-12-17 | 2026-12-28 |
| [#4785](https://github.com/ROCm/ATOM/pull/4785) | perf(dp): --dp-share-cache-lockstep also places requests ove... | @ChengYM5685 | open | 2026-12-24 | 2026-12-28 |
| [#4891](https://github.com/ROCm/ATOM/pull/4891) | pool: number of fetch threads per rank as a setting (ATOM_PO... | @Jasen2201 | draft | 2026-12-28 | 2026-12-28 |
| [#4890](https://github.com/ROCm/ATOM/pull/4890) | KV pool: admission, P/D landing and evictions in whole runs ... | @Jasen2201 | draft | 2026-12-28 | 2026-12-28 |
| [#4889](https://github.com/ROCm/ATOM/pull/4889) | api server: end a streamed request when its client leaves | @Jasen2201 | draft | 2026-12-28 | 2026-12-28 |
| [#4888](https://github.com/ROCm/ATOM/pull/4888) | scheduler: keep the DP balance floor across requests (ATOM_D... | @Jasen2201 | draft | 2026-12-28 | 2026-12-28 |
| [#4842](https://github.com/ROCm/ATOM/pull/4842) | test(gpu): count only side-stream trials that staged the rac... | @MeiFei-May | open | 2026-12-25 | 2026-12-28 |
| [#4886](https://github.com/ROCm/ATOM/pull/4886) | fix(review-pr): pin the fetch's git calls, refuse an unvoted... | @zufayu | open | 2026-12-28 | 2026-12-28 |
| [#4871](https://github.com/ROCm/ATOM/pull/4871) | fix(fla_ops): read gate and beta views of fused_sigmoid_gati... | @johnodin99 | open | 2026-12-27 | 2026-12-28 |
| [#4508](https://github.com/ROCm/ATOM/pull/4508) | feat(rdna4): gfx1201 enable in ATOM | @Zhu-Jingwen | open | 2026-12-15 | 2026-12-28 |
| [#3831](https://github.com/ROCm/ATOM/pull/3831) | perf(deepseek-v41): capture quantized prefill attention prep... | @yzhou103 | open | 2026-11-25 | 2026-12-28 |
| [#4783](https://github.com/ROCm/ATOM/pull/4783) | MiniMax-M3 indexer CP: candidate exchange inside the sparse ... | @qichu-yun | draft | 2026-12-24 | 2026-12-28 |
| [#4825](https://github.com/ROCm/ATOM/pull/4825) | ParallelLMHead TP picks: argmax tiles and a one-launch winne... | @qichu-yun | draft | 2026-12-25 | 2026-12-28 |
| [#2274](https://github.com/ROCm/ATOM/pull/2274) | [atom-rl] Enable Rollout Router Replay (R3) | @sudhu2k | open | 2026-09-17 | 2026-12-28 |
| [#4885](https://github.com/ROCm/ATOM/pull/4885) | [gfx1250] Opt DeepSeek-V4.1 MXFP8 projections into AITER GEM... | @Zzz9990 | open | 2026-12-28 | 2026-12-28 |
| [#4174](https://github.com/ROCm/ATOM/pull/4174) | [atomesh] share_cache routing for prefill and regular pools;... | @Yuechguo | open | 2026-12-04 | 2026-12-28 |
| [#4677](https://github.com/ROCm/ATOM/pull/4677) | [grpc] Prefill pull: each rank reports the prefill it can ta... | @Yuechguo | draft | 2026-12-21 | 2026-12-28 |
| [#4369](https://github.com/ROCm/ATOM/pull/4369) | Metrics: per-stage PP time, P/D send phases, deferred-free s... | @Jasen2201 | draft | 2026-12-09 | 2026-12-28 |
| [#4639](https://github.com/ROCm/ATOM/pull/4639) | [Perf] Fast-path built-in integer IDs in the DSV4 page codec | @ZhangLirong-amd | open | 2026-12-18 | 2026-12-28 |
| [#4878](https://github.com/ROCm/ATOM/pull/4878) | fix(linear): stop passing the MXFP4 output buffer as gemm_a4... | @zufayu | open | 2026-12-28 | 2026-12-28 |
| [#4611](https://github.com/ROCm/ATOM/pull/4611) | perf(sglang): Qwen3.8-Flash-Next SP over SDMA: zero the sign... | @yicyang | open | 2026-12-18 | 2026-12-28 |
| [#4348](https://github.com/ROCm/ATOM/pull/4348) | Engine tracepoints: per-request P/D and PP notes an external... | @Jasen2201 | open | 2026-12-09 | 2026-12-28 |
| [#3910](https://github.com/ROCm/ATOM/pull/3910) | feat(mesh): serve P/D legs from ATOM standalone's Rust front... | @Yuechguo | open | 2026-11-26 | 2026-12-28 |
| [#4810](https://github.com/ROCm/ATOM/pull/4810) | fix(pp): number block-table deltas and send them over the PP... | @MengqingCao | open | 2026-12-25 | 2026-12-28 |
| [#4780](https://github.com/ROCm/ATOM/pull/4780) | [SGLang] Opt-in aiter fused GDN decode and MTP verify, with ... | @yicyang | draft | 2026-12-24 | 2026-12-28 |
| [#4819](https://github.com/ROCm/ATOM/pull/4819) | feat(runtime): host waits on GPU events that can sleep inste... | @MengqingCao | open | 2026-12-25 | 2026-12-28 |
| [#4816](https://github.com/ROCm/ATOM/pull/4816) | feat(memory): measured KV memory plan and PP stage memory ad... | @MengqingCao | open | 2026-12-25 | 2026-12-28 |
| [#4884](https://github.com/ROCm/ATOM/pull/4884) | [AtomRL] Add opt-in GSPO loss and token-weighted clipping me... | @MeiFei-May | open | 2026-12-28 | 2026-12-28 |
| [#4790](https://github.com/ROCm/ATOM/pull/4790) | [Offload] DSV4: SLOT loads of consecutive steps share one st... | @yitingw1 | open | 2026-12-24 | 2026-12-28 |
| [#4815](https://github.com/ROCm/ATOM/pull/4815) | feat(scheduler): soft seat cap for new admissions (ATOM_MNS_... | @MengqingCao | open | 2026-12-25 | 2026-12-28 |
| [#4813](https://github.com/ROCm/ATOM/pull/4813) | feat(metrics): count graph-replayed and eager forwards | @MengqingCao | open | 2026-12-25 | 2026-12-28 |
| [#4811](https://github.com/ROCm/ATOM/pull/4811) | fix(prefill-delayer): do not repeat a DP group prefill tick ... | @MengqingCao | open | 2026-12-25 | 2026-12-28 |
| [#4812](https://github.com/ROCm/ATOM/pull/4812) | feat(engine): send a finished step's stream outputs before f... | @MengqingCao | open | 2026-12-25 | 2026-12-28 |
| [#4809](https://github.com/ROCm/ATOM/pull/4809) | feat(pd): a [PD-SEND] line per Mooncake producer rank every ... | @MengqingCao | open | 2026-12-25 | 2026-12-28 |
| [#4700](https://github.com/ROCm/ATOM/pull/4700) | feat(eplb): support canonical-order expert migration for IOD... | @yhl-amd | open | 2026-12-21 | 2026-12-28 |
| [#4192](https://github.com/ROCm/ATOM/pull/4192) | Replay DeepSeek V4 mixed prefill and decode with token graph... | @jiayyu | open | 2026-12-04 | 2026-12-28 |
| [#4823](https://github.com/ROCm/ATOM/pull/4823) | feat(offload): OFFLOAD_KEEP_UNALIGNED_HIT keeps a tier hit b... | @MengqingCao | open | 2026-12-25 | 2026-12-28 |
| [#4808](https://github.com/ROCm/ATOM/pull/4808) | feat(h2d): optional zero-copy scatter from the pinned packed... | @MengqingCao | open | 2026-12-25 | 2026-12-28 |
| [#4822](https://github.com/ROCm/ATOM/pull/4822) | feat(pd): ATOM_PD_SLOT_WRITE_READY orders a slot write after... | @MengqingCao | open | 2026-12-25 | 2026-12-28 |
| [#4191](https://github.com/ROCm/ATOM/pull/4191) | Support native eager mixed prefill and decode on DeepSeek V4... | @jiayyu | open | 2026-12-04 | 2026-12-28 |
| [#4653](https://github.com/ROCm/ATOM/pull/4653) | [Perf] Avoid redundant free-list work on fresh KV block allo... | @ZhangLirong-amd | open | 2026-12-19 | 2026-12-28 |
| [#4814](https://github.com/ROCm/ATOM/pull/4814) | feat(dp): least_kv DP routing by request slots and KV pool f... | @MengqingCao | open | 2026-12-25 | 2026-12-28 |
| [#4824](https://github.com/ROCm/ATOM/pull/4824) | feat(offload): PP head sends Store loads ahead to later stag... | @MengqingCao | open | 2026-12-25 | 2026-12-28 |
| [#4818](https://github.com/ROCm/ATOM/pull/4818) | feat(offload): lmcache_mp switches to keep event work off th... | @MengqingCao | open | 2026-12-25 | 2026-12-28 |
| [#4807](https://github.com/ROCm/ATOM/pull/4807) | feat(pd): send process notifier thread, 1 ms switch interval... | @MengqingCao | open | 2026-12-25 | 2026-12-28 |
| [#4817](https://github.com/ROCm/ATOM/pull/4817) | feat(scheduler): free a finished P/D source's unread prefix ... | @MengqingCao | open | 2026-12-25 | 2026-12-28 |
| [#4869](https://github.com/ROCm/ATOM/pull/4869) | [atomrl] Fix wrong labels in --lumen-cross-entropy at micro-... | @johnodin99 | open | 2026-12-27 | 2026-12-28 |
| [#4713](https://github.com/ROCm/ATOM/pull/4713) | feat(mesh): dp_session decode prefix cache model and cost pl... | @MengqingCao | open | 2026-12-21 | 2026-12-28 |
| [#4711](https://github.com/ROCm/ATOM/pull/4711) | feat(mesh): dp_session decode policy, a DP rank per session ... | @MengqingCao | open | 2026-12-21 | 2026-12-28 |
| [#4717](https://github.com/ROCm/ATOM/pull/4717) | feat(mesh): --dp-session-instance-group all, one lockstep in... | @MengqingCao | open | 2026-12-21 | 2026-12-28 |
| [#4716](https://github.com/ROCm/ATOM/pull/4716) | feat(mesh): dp_session cache model context-rise term | @MengqingCao | open | 2026-12-21 | 2026-12-28 |
| [#4715](https://github.com/ROCm/ATOM/pull/4715) | feat(mesh): gRPC dispatch records the worker and DP rank eac... | @MengqingCao | open | 2026-12-21 | 2026-12-28 |
| [#4714](https://github.com/ROCm/ATOM/pull/4714) | feat(mesh): dp_session --dp-session-late-bind, the decode ra... | @MengqingCao | open | 2026-12-21 | 2026-12-28 |
| [#4712](https://github.com/ROCm/ATOM/pull/4712) | feat(mesh): dp_session --dp-session-sent-room and --dp-sessi... | @MengqingCao | open | 2026-12-21 | 2026-12-28 |
| [#4553](https://github.com/ROCm/ATOM/pull/4553) | [atomrl] Enable DSV4-Flash FP8 GRPO with ATOM rollouts | @ZhuoBohang-AMD | open | 2026-12-16 | 2026-12-28 |
| [#4821](https://github.com/ROCm/ATOM/pull/4821) | feat(pp): opt-in runner-side last-stage reports and stage KV... | @MengqingCao | open | 2026-12-25 | 2026-12-28 |
| [#4820](https://github.com/ROCm/ATOM/pull/4820) | feat(pp): opt-in lean PP head loop (lagged forward reply, on... | @MengqingCao | open | 2026-12-25 | 2026-12-28 |
| [#4767](https://github.com/ROCm/ATOM/pull/4767) | [Offload] Mooncake Store on a DWDP P/D prefill: pack / unpac... | @yitingw1 | open | 2026-12-23 | 2026-12-28 |
| [#4727](https://github.com/ROCm/ATOM/pull/4727) | perf(tokenizer): cache long text between added tokens in chu... | @ZhangLirong-amd | open | 2026-12-22 | 2026-12-28 |
| [#4725](https://github.com/ROCm/ATOM/pull/4725) | [Offload] Publish prompt blocks only and cap state images pe... | @ZhangLirong-amd | open | 2026-12-22 | 2026-12-28 |
| [#4792](https://github.com/ROCm/ATOM/pull/4792) | [AtomRL] Add opt-in GRESO pre-rollout selection for DAPO | @MeiFei-May | open | 2026-12-24 | 2026-12-28 |
| [#4791](https://github.com/ROCm/ATOM/pull/4791) | [AtomRL] Consolidate duplicate training config definitions | @MeiFei-May | open | 2026-12-24 | 2026-12-28 |
| [#4701](https://github.com/ROCm/ATOM/pull/4701) | feat(dsv41): fuse local MXFP8 shared experts into MegaMoE S1... | @yhl-amd | open | 2026-12-21 | 2026-12-28 |
| [#4784](https://github.com/ROCm/ATOM/pull/4784) | fix(offload): count a request once when it prefills to a chu... | @ChengYM5685 | open | 2026-12-24 | 2026-12-28 |
| [#4853](https://github.com/ROCm/ATOM/pull/4853) | recipes: Qwen4-35B MI308X TP1 TTFT/TPOT tuning recipe | @Luciacao | open | 2026-12-26 | 2026-12-28 |
| [#4828](https://github.com/ROCm/ATOM/pull/4828) | [Kimi-K3.1] DSpark: the greedy Markov block under TP in one ... | @whx-sjtu | open | 2026-12-25 | 2026-12-27 |
| [#4630](https://github.com/ROCm/ATOM/pull/4630) | fix(pd): enable early handoff with multi-worker API servers ... | @JiaoliangYu | open | 2026-12-18 | 2026-12-27 |
| [#4385](https://github.com/ROCm/ATOM/pull/4385) | [DeepSeek V4.1][gfx942] Fuse Decode BF16 grouped output proj... | @TianHao65 | open | 2026-12-10 | 2026-12-27 |
| [#4860](https://github.com/ROCm/ATOM/pull/4860) | feat(glm5.4): GLM-5.4 (GlmLoopForConditionalGeneration), tex... | @carlushuang | draft | 2026-12-27 | 2026-12-27 |
| [#4837](https://github.com/ROCm/ATOM/pull/4837) | feat(mesh): vLLM PD late decode leg with router-picked DP ra... | @whx-sjtu | draft | 2026-12-25 | 2026-12-26 |
| [#4806](https://github.com/ROCm/ATOM/pull/4806) | fix(sglang-plugin): MHA prefill with a prefix faults; graph ... | @junyyang-amd | open | 2026-12-25 | 2026-12-26 |
| [#4826](https://github.com/ROCm/ATOM/pull/4826) | [Kimi-K3.1] GDN spec decode: the metadata tail in one launch... | @whx-sjtu | open | 2026-12-25 | 2026-12-26 |
| [#4827](https://github.com/ROCm/ATOM/pull/4827) | [Kimi-K3.1] Sparse MLA DCP decode: a DSA indexer launch may ... | @whx-sjtu | open | 2026-12-25 | 2026-12-26 |
| [#4829](https://github.com/ROCm/ATOM/pull/4829) | [Kimi-K3.1] NUMA bind: ATOM_NUMA_BIND_L3 binds each GPU's wo... | @whx-sjtu | open | 2026-12-25 | 2026-12-26 |
| [#4629](https://github.com/ROCm/ATOM/pull/4629) | perf(dp): add lock-free /dev/shm hierarchical DP metadata sy... | @JiaoliangYu | open | 2026-12-18 | 2026-12-26 |
| [#4634](https://github.com/ROCm/ATOM/pull/4634) | perf(h2d): gate block-table RowPlan by transfer byte budget ... | @JiaoliangYu | open | 2026-12-18 | 2026-12-26 |
| [#4643](https://github.com/ROCm/ATOM/pull/4643) | perf(prepare_model): eliminate speculative decode metadata d... | @JiaoliangYu | open | 2026-12-18 | 2026-12-26 |
| [#4631](https://github.com/ROCm/ATOM/pull/4631) | perf(gc): add opt-in step-synchronized worker GC safety valv... | @JiaoliangYu | open | 2026-12-18 | 2026-12-26 |
| [#4760](https://github.com/ROCm/ATOM/pull/4760) | [PD] pd_admission num_receives_ahead: a full decode pulls th... | @ganyi1996ppo | draft | 2026-12-23 | 2026-12-25 |
| [#4646](https://github.com/ROCm/ATOM/pull/4646) | [Fix] Scale b_A in FP32 before FP16 downcast in fla_ops chun... | @TsingZYY | open | 2026-12-18 | 2026-12-25 |
| [#4718](https://github.com/ROCm/ATOM/pull/4718) | [DO NOT MERGE] DeepSeek-V4.1-Flash RL on MI355X: bitwise tra... | @xysheng-AMD | draft | 2026-12-22 | 2026-12-25 |
| [#4356](https://github.com/ROCm/ATOM/pull/4356) | feat(mesh): UMBP L1 + DRAM 2/2 — cache_aware counts prefixes... | @wanzhenchn | open | 2026-12-09 | 2026-12-25 |
| [#4406](https://github.com/ROCm/ATOM/pull/4406) | moe: one prefilled top-k buffer per routing layout of fused ... | @bobofang11235 | open | 2026-12-10 | 2026-12-25 |
| [#4709](https://github.com/ROCm/ATOM/pull/4709) | fix(mesh): a DP-aware vLLM prefill's bootstrap is on its hos... | @MengqingCao | open | 2026-12-21 | 2026-12-25 |
| [#4710](https://github.com/ROCm/ATOM/pull/4710) | feat(mesh): opt-in pull-after-prefill dispatch for vLLM Moon... | @MengqingCao | open | 2026-12-21 | 2026-12-25 |
| [#4805](https://github.com/ROCm/ATOM/pull/4805) | perf(deepseek_v4): gather MoE rows in MXFP8 when aiter takes... | @zufayu | draft | 2026-12-25 | 2026-12-25 |
| [#4797](https://github.com/ROCm/ATOM/pull/4797) | perf(tbo): cap RCCL channels for DeepSeek-V4 DPA TBO on gfx9... | @zufayu | open | 2026-12-24 | 2026-12-25 |
| [#4216](https://github.com/ROCm/ATOM/pull/4216) | feat(mesh): a store vLLM engines share is declared to the ro... | @wanzhenchn | open | 2026-12-04 | 2026-12-25 |
| [#4451](https://github.com/ROCm/ATOM/pull/4451) | feat(mesh): atomesh-mocker calibrate, service-time tables fi... | @wanzhenchn | draft | 2026-12-12 | 2026-12-25 |
| [#4768](https://github.com/ROCm/ATOM/pull/4768) | [SGL ATOM] Upgrade SGLang to 1.0.0 | @zhangxinyuanliuhengyu | open | 2026-12-23 | 2026-12-25 |
| [#4217](https://github.com/ROCm/ATOM/pull/4217) | feat(mesh): a declared store's key rule is held to its reade... | @wanzhenchn | open | 2026-12-04 | 2026-12-25 |
| [#4363](https://github.com/ROCm/ATOM/pull/4363) | feat(mesh): agentic prices a load from the store and caps a ... | @wanzhenchn | open | 2026-12-09 | 2026-12-25 |
| [#4781](https://github.com/ROCm/ATOM/pull/4781) | recipes: GLM-5.3 AgentX on MI355X, single node C1-C16 (seven... | @ZhiweiYan-96 | open | 2026-12-24 | 2026-12-25 |
| [#4362](https://github.com/ROCm/ATOM/pull/4362) | feat(mesh): a worker's KV event sources can be declared to t... | @wanzhenchn | open | 2026-12-09 | 2026-12-25 |
| [#4386](https://github.com/ROCm/ATOM/pull/4386) | [DeepSeek V4.1][gfx942] Fuse dual RMSNorm, FP8 quantization,... | @TianHao65 | open | 2026-12-10 | 2026-12-24 |
| [#4384](https://github.com/ROCm/ATOM/pull/4384) | [DeepSeek V4.1][gfx942] Shard paged FP8 Prefill Indexer rows... | @TianHao65 | open | 2026-12-10 | 2026-12-24 |
| [#4600](https://github.com/ROCm/ATOM/pull/4600) | mooncake_store: P/D tiers - paired HBM, local DRAM, decode D... | @zejunchen-zejun | draft | 2026-12-17 | 2026-12-24 |
| [#4795](https://github.com/ROCm/ATOM/pull/4795) | MiniMax-M3: wide-row all-reduce + RMSNorm hook, also on the ... | @qichu-yun | draft | 2026-12-24 | 2026-12-24 |
| [#4770](https://github.com/ROCm/ATOM/pull/4770) | perf(eplb): hot_slots_middle, a slot order for MegaMoE's lar... | @binding7012 | draft | 2026-12-23 | 2026-12-24 |
| [#4434](https://github.com/ROCm/ATOM/pull/4434) | perf(moriio): vectorize fabric _page_batch offsets with NumP... | @amd-ruitang3 | open | 2026-12-11 | 2026-12-24 |
| [#4782](https://github.com/ROCm/ATOM/pull/4782) | [Kimi-K3.1] recipe: MI355X single-node best-perf serving | @whx-sjtu | draft | 2026-12-24 | 2026-12-24 |
| [#4672](https://github.com/ROCm/ATOM/pull/4672) | [Kimi-K3.1] DSA row-parallel prefill: run the front on the r... | @whx-sjtu | draft | 2026-12-20 | 2026-12-24 |
| [#4374](https://github.com/ROCm/ATOM/pull/4374) | qwen4_exp: keep the PLE n-gram table on host in SGLang plugi... | @bobofang11235 | open | 2026-12-10 | 2026-12-24 |
| [#4764](https://github.com/ROCm/ATOM/pull/4764) | fix(moriio): move per-request state with PAGE regions for hy... | @peyuan99 | open | 2026-12-23 | 2026-12-24 |
| [#4609](https://github.com/ROCm/ATOM/pull/4609) | [atomrl] Let an actor from another package train and sync it... | @i-chaochen | draft | 2026-12-18 | 2026-12-23 |
| [#4774](https://github.com/ROCm/ATOM/pull/4774) | [atomrl] Start vLLM's engines on PyTorch's default allocator... | @i-chaochen | draft | 2026-12-23 | 2026-12-23 |
| [#4773](https://github.com/ROCm/ATOM/pull/4773) | [atomrl] Sync an actor's weights through a generic weight-sy... | @i-chaochen | draft | 2026-12-23 | 2026-12-23 |
| [#4287](https://github.com/ROCm/ATOM/pull/4287) | [atomrl] Insight P2: offline analysis, RFC-layout reports, m... | @MeiFei-May | open | 2026-12-07 | 2026-12-23 |
| [#3525](https://github.com/ROCm/ATOM/pull/3525) | feat(mesh): session affinity 4/4 — the session table around ... | @MengqingCao | open | 2026-11-18 | 2026-12-23 |
| [#4563](https://github.com/ROCm/ATOM/pull/4563) | perf(dsv41): serve MI308X CSA calls of 192+ rows with aiter ... | @LiuYinfeng01 | open | 2026-12-16 | 2026-12-23 |
| [#4285](https://github.com/ROCm/ATOM/pull/4285) | feat(mesh): vLLM Mooncake P/D over gRPC | @whx-sjtu | open | 2026-12-07 | 2026-12-23 |
| [#4306](https://github.com/ROCm/ATOM/pull/4306) | perf(offload): share_cache P-side stack: deferred Store unpa... | @ZhangLirong-amd | draft | 2026-12-08 | 2026-12-23 |
| [#4763](https://github.com/ROCm/ATOM/pull/4763) | dcp_ops: let DCP decode merges up to 160 tokens take the mai... | @ZhiweiYan-96 | draft | 2026-12-23 | 2026-12-23 |
| [#4762](https://github.com/ROCm/ATOM/pull/4762) | aiter_mla: use the whole-row sparse DCP decode template at 6... | @ZhiweiYan-96 | draft | 2026-12-23 | 2026-12-23 |
| [#4724](https://github.com/ROCm/ATOM/pull/4724) | perf(qwen4_exp): gfx950 Gluon kernels for QSA sparse attenti... | @ZhangLirong-amd | open | 2026-12-22 | 2026-12-23 |
| [#4728](https://github.com/ROCm/ATOM/pull/4728) | perf(qwen4_exp): gfx950 Gluon up GEMM + gated mean for hyper... | @ZhangLirong-amd | open | 2026-12-22 | 2026-12-23 |
| [#4731](https://github.com/ROCm/ATOM/pull/4731) | perf(qwen4_exp): gfx950 Gluon GDN chunk prefill for Qwen3.8-... | @ZhangLirong-amd | open | 2026-12-22 | 2026-12-23 |
| [#4736](https://github.com/ROCm/ATOM/pull/4736) | test(gpu): stabilize weight-cache compaction fixture | @zufayu | open | 2026-12-22 | 2026-12-23 |
| [#4732](https://github.com/ROCm/ATOM/pull/4732) | perf(qwen4_exp): gfx950 Gluon QSA prefill schedule and a 1 G... | @ZhangLirong-amd | open | 2026-12-22 | 2026-12-22 |
| [#4608](https://github.com/ROCm/ATOM/pull/4608) | fix(engine): a rank that fails alone ends its process | @XiaobingSuper | open | 2026-12-18 | 2026-12-22 |
| [#4184](https://github.com/ROCm/ATOM/pull/4184) | Add gfx1250 H3 execution options and VideoGenX request compa... | @ZLkanyo009 | open | 2026-12-04 | 2026-12-22 |
| [#4692](https://github.com/ROCm/ATOM/pull/4692) | [atomesh] --atom-prefill-preload: tell a pair's prefill rank... | @Yuechguo | draft | 2026-12-21 | 2026-12-22 |
| [#4691](https://github.com/ROCm/ATOM/pull/4691) | [grpc] Preload instruction: a rank loads a prompt's prefix i... | @Yuechguo | draft | 2026-12-21 | 2026-12-22 |
| [#4737](https://github.com/ROCm/ATOM/pull/4737) | [gfx1250] DSV4.1 TP8 c1 mono kernel | @yifehuan | draft | 2026-12-22 | 2026-12-22 |
| [#4698](https://github.com/ROCm/ATOM/pull/4698) | Add XGMI backend selection for PD with mori | @peyuan99 | open | 2026-12-21 | 2026-12-22 |
| [#4693](https://github.com/ROCm/ATOM/pull/4693) | build: move the ROCm 10.3 image to the GA SDK (hold until 10... | @zufayu | draft | 2026-12-21 | 2026-12-22 |
| [#4702](https://github.com/ROCm/ATOM/pull/4702) | feat(scheduler): add scheduler_max_num_seqs cap and prefill_... | @yhl-amd | open | 2026-12-21 | 2026-12-22 |
| [#3937](https://github.com/ROCm/ATOM/pull/3937) | [DO NOT MERGE] AtomRL running NeMo-RL v0.8's GRPO on MI355X:... | @xysheng-AMD | draft | 2026-11-27 | 2026-12-22 |
| [#3992](https://github.com/ROCm/ATOM/pull/3992) | feat(kimi-k3.1): land a PP stage's MLA token rows on a DCP d... | @MengqingCao | open | 2026-11-30 | 2026-12-22 |
| [#4688](https://github.com/ROCm/ATOM/pull/4688) | fix(umbp): the FABRIC pool takes the extension MORI accepts,... | @isytwu | open | 2026-12-21 | 2026-12-22 |
| [#3861](https://github.com/ROCm/ATOM/pull/3861) | feat(mesh): charge non-streaming single-worker prefill, rele... | @MengqingCao | open | 2026-11-25 | 2026-12-21 |
| [#3860](https://github.com/ROCm/ATOM/pull/3860) | feat(mesh): charge ext-proc single-worker streaming prefill | @MengqingCao | open | 2026-11-25 | 2026-12-21 |
| [#4484](https://github.com/ROCm/ATOM/pull/4484) | perf(qwen4_exp): MI308X hyper-connection mix through aiter's... | @LiuYinfeng01 | draft | 2026-12-14 | 2026-12-21 |
| [#4694](https://github.com/ROCm/ATOM/pull/4694) | fix(umbp): the FABRIC pool reads no version attribute of the... | @isytwu | open | 2026-12-21 | 2026-12-21 |
| [#3763](https://github.com/ROCm/ATOM/pull/3763) | [Qwen3.8-Flash-Next] Run the QSA FlyDSL prefill attention un... | @zovonoir | open | 2026-11-24 | 2026-12-21 |
| [#3590](https://github.com/ROCm/ATOM/pull/3590) | [MoE] Opt in to native FlyDSL A16W4 routed experts for DeepS... | @LiuYinfeng01 | draft | 2026-11-19 | 2026-12-21 |
| [#4690](https://github.com/ROCm/ATOM/pull/4690) | docs(weight_cache): the weight contract | @HaonanWang98 | draft | 2026-12-21 | 2026-12-21 |
| [#4095](https://github.com/ROCm/ATOM/pull/4095) | [MiniMax-M3.1] TP1 prefill: MoE per-route rows summed in the... | @MengqingCao | open | 2026-12-02 | 2026-12-21 |
| [#4373](https://github.com/ROCm/ATOM/pull/4373) | perf(dsa-indexer): dense HIP prefill scoring for the packed ... | @rbrugaro-amd | open | 2026-12-09 | 2026-12-21 |
| [#4676](https://github.com/ROCm/ATOM/pull/4676) | [BugFix] multimodal_cache_seed: hash only the image spans of... | @Perch-Terminal-AI | open | 2026-12-21 | 2026-12-21 |
| [#4632](https://github.com/ROCm/ATOM/pull/4632) | perf(h2d): use 8-slot pinned-host staging ring to eliminate ... | @JiaoliangYu | open | 2026-12-18 | 2026-12-21 |
| [#4633](https://github.com/ROCm/ATOM/pull/4633) | perf(sampler): add V=129280 zero-mat HIP online-softmax samp... | @JiaoliangYu | open | 2026-12-18 | 2026-12-21 |
| [#4681](https://github.com/ROCm/ATOM/pull/4681) | fix(kimi-k3): compare QuantType by value in the quant-fusion... | @qichu-yun | draft | 2026-12-21 | 2026-12-21 |
| [#4680](https://github.com/ROCm/ATOM/pull/4680) | [atomesh] pull: start a request's store load ahead of its ra... | @Yuechguo | draft | 2026-12-21 | 2026-12-21 |
| [#4679](https://github.com/ROCm/ATOM/pull/4679) | [atomesh] pull: a rank takes a request whose prefix it holds... | @Yuechguo | draft | 2026-12-21 | 2026-12-21 |
| [#4678](https://github.com/ROCm/ATOM/pull/4678) | [atomesh] pull: a prefill policy that holds requests until a... | @Yuechguo | draft | 2026-12-21 | 2026-12-21 |
| [#4666](https://github.com/ROCm/ATOM/pull/4666) | [SGLang] Reduce DeepSeek V4.1 short-prompt TTFT with direct ... | @ZhiweiYan-96 | open | 2026-12-20 | 2026-12-21 |
| [#4669](https://github.com/ROCm/ATOM/pull/4669) | perf(sglang): reduce long-prefill TTFT on MI308X for DeepSee... | @ZhiweiYan-96 | open | 2026-12-20 | 2026-12-21 |
| [#4549](https://github.com/ROCm/ATOM/pull/4549) | perf(dsv41): one MI308X launch for a decode row's inverse Ro... | @LiuYinfeng01 | open | 2026-12-16 | 2026-12-21 |
| [#4620](https://github.com/ROCm/ATOM/pull/4620) | [SGLang] Speed up DeepSeek V4.1 long-prompt prefill on MI308... | @ZhiweiYan-96 | open | 2026-12-18 | 2026-12-21 |
| [#4644](https://github.com/ROCm/ATOM/pull/4644) | perf(activation): enable fused silu_and_mul_mxfp8 on gfx1250 | @JiaoliangYu | open | 2026-12-18 | 2026-12-21 |
| [#4062](https://github.com/ROCm/ATOM/pull/4062) | [AtomRL] Load tied-embedding checkpoints that omit lm_head.w... | @wenchenvincent | open | 2026-12-01 | 2026-12-20 |
| [#4445](https://github.com/ROCm/ATOM/pull/4445) | feat(mesh): doctor, the routing scorecard of a run, with com... | @wanzhenchn | draft | 2026-12-12 | 2026-12-19 |
| [#4449](https://github.com/ROCm/ATOM/pull/4449) | feat(mesh): shadow policy beside the prefill pool's policy (... | @wanzhenchn | draft | 2026-12-12 | 2026-12-19 |
| [#4447](https://github.com/ROCm/ATOM/pull/4447) | feat(mesh): decision record of each routing decision, dispat... | @wanzhenchn | draft | 2026-12-12 | 2026-12-19 |
| [#4446](https://github.com/ROCm/ATOM/pull/4446) | fix(mesh): reconcile a vLLM P/D request with the cached toke... | @wanzhenchn | draft | 2026-12-12 | 2026-12-19 |
| [#4546](https://github.com/ROCm/ATOM/pull/4546) | [Muse Spark] MoE entry: router and pre_expert_proj as one GE... | @amd-ruitang3 | draft | 2026-12-16 | 2026-12-19 |
| [#4658](https://github.com/ROCm/ATOM/pull/4658) | [Muse Spark] lm_head on AITER's tuned BF16 GEMM | @amd-ruitang3 | draft | 2026-12-19 | 2026-12-19 |
| [#2961](https://github.com/ROCm/ATOM/pull/2961) | perf(mla): opt-in opus flat-row decode for DCP8/DCP1 MTP (AT... | @nehmathe2 | open | 2026-11-04 | 2026-12-18 |
| [#4641](https://github.com/ROCm/ATOM/pull/4641) | perf(moe): reuse fused FFN MXFP8 input in dual-stream shared... | @JiaoliangYu | draft | 2026-12-18 | 2026-12-18 |
| [#4624](https://github.com/ROCm/ATOM/pull/4624) | [P/D] A PP prefill's stage 0 gives back a source its decode ... | @wanzhenchn | draft | 2026-12-18 | 2026-12-18 |
| [#4619](https://github.com/ROCm/ATOM/pull/4619) | ci: rerun GPU unit tests whose xdist worker crashed (tempora... | @MeiFei-May | draft | 2026-12-18 | 2026-12-18 |
| [#4531](https://github.com/ROCm/ATOM/pull/4531) | [AtomRL] Correct the stale allocator-cache docstrings after ... | @wenchenvincent | open | 2026-12-15 | 2026-12-18 |
| [#4582](https://github.com/ROCm/ATOM/pull/4582) | feat(mesh): RL control plane 2/3 — per-worker engine proxy b... | @junyyang-amd | open | 2026-12-17 | 2026-12-18 |
| [#4583](https://github.com/ROCm/ATOM/pull/4583) | feat(mesh): RL control plane 3/3 — selector and control fan-... | @junyyang-amd | open | 2026-12-17 | 2026-12-18 |
| [#3228](https://github.com/ROCm/ATOM/pull/3228) | feat(moe): add DSv4.1 two-node EP16 MegaMoE | @JiaoliangYu | open | 2026-11-12 | 2026-12-18 |
| [#4548](https://github.com/ROCm/ATOM/pull/4548) | perf(dsv41): launch the CSA split combine per head for 1-8 t... | @LiuYinfeng01 | draft | 2026-12-16 | 2026-12-18 |
| [#4427](https://github.com/ROCm/ATOM/pull/4427) | [P/D] A finished prefill's source is given back when no deco... | @wanzhenchn | open | 2026-12-11 | 2026-12-18 |
| [#4581](https://github.com/ROCm/ATOM/pull/4581) | feat(mesh): RL control plane 1/3 — /v1/rl read routes, capab... | @junyyang-amd | open | 2026-12-17 | 2026-12-18 |
| [#4515](https://github.com/ROCm/ATOM/pull/4515) | [atomrl] Unify SDPA backend switches | @huizzhan | open | 2026-12-15 | 2026-12-18 |
| [#4604](https://github.com/ROCm/ATOM/pull/4604) | fix(loader): a failed checkpoint listing is not an empty che... | @XiaobingSuper | open | 2026-12-17 | 2026-12-18 |
| [#4585](https://github.com/ROCm/ATOM/pull/4585) | [SGLang] Integrate AITER QSA indexers for Qwen3.8 on gfx942 | @apinge | draft | 2026-12-17 | 2026-12-18 |
| [#4107](https://github.com/ROCm/ATOM/pull/4107) | perf(engine): P/D decode consumer places and moves sessions ... | @XiaobingSuper | draft | 2026-12-02 | 2026-12-18 |
| [#4376](https://github.com/ROCm/ATOM/pull/4376) | [atomrl] MORI pull weight sync: an optimized trainer-to-roll... | @sudhu2k | open | 2026-12-10 | 2026-12-18 |
| [#4616](https://github.com/ROCm/ATOM/pull/4616) | feat(umbp): fence reserved slots at prefill chunk and fetch ... | @TianDi101 | draft | 2026-12-18 | 2026-12-18 |
| [#4586](https://github.com/ROCm/ATOM/pull/4586) | feat(moriio): fabric pushes on the GPU's SDMA engines (ATOM_... | @isytwu | draft | 2026-12-17 | 2026-12-18 |
| [#4522](https://github.com/ROCm/ATOM/pull/4522) | docs(recipes): DeepSeek-V4.1-Flash on gfx942 runs its prefil... | @LiuYinfeng01 | open | 2026-12-15 | 2026-12-18 |
| [#4469](https://github.com/ROCm/ATOM/pull/4469) | perf(engram): split the replicated wkv rows across TP ranks ... | @LiuYinfeng01 | open | 2026-12-14 | 2026-12-18 |
| [#4353](https://github.com/ROCm/ATOM/pull/4353) | perf(dsv41): split-KV for few-token window-only sparse atten... | @LiuYinfeng01 | open | 2026-12-09 | 2026-12-18 |
| [#4589](https://github.com/ROCm/ATOM/pull/4589) | [feat] vLLM DeepSeek-V4.1: enable DP attention under TP=1 DP... | @demonsan | open | 2026-12-17 | 2026-12-18 |
| [#4128](https://github.com/ROCm/ATOM/pull/4128) | perf(minimax-m3): take the greedy Markov block at TP 1 too | @XiaobingSuper | open | 2026-12-03 | 2026-12-18 |
| [#4132](https://github.com/ROCm/ATOM/pull/4132) | perf(minimax-m3): DSpark Markov block on the DP vocab shards... | @XiaobingSuper | draft | 2026-12-03 | 2026-12-18 |
| [#3702](https://github.com/ROCm/ATOM/pull/3702) | perf(offload): MiniMax-M3 in-process LMCache saves ship as p... | @XiaobingSuper | draft | 2026-11-23 | 2026-12-17 |
| [#4333](https://github.com/ROCm/ATOM/pull/4333) | [Muse Spark] gfx1250: FP8 KV cache on AITER's head-major FP8... | @amd-ruitang3 | draft | 2026-12-08 | 2026-12-17 |
| [#4332](https://github.com/ROCm/ATOM/pull/4332) | feat(kv): the unified-attention builder admits the SWA windo... | @amd-ruitang3 | draft | 2026-12-08 | 2026-12-17 |
| [#4168](https://github.com/ROCm/ATOM/pull/4168) | [Muse Spark] gfx1250: load the prefill kernels on every rank... | @amd-ruitang3 | draft | 2026-12-04 | 2026-12-17 |
| [#4331](https://github.com/ROCm/ATOM/pull/4331) | [Muse Spark] EP: hand the experts the top-k ids and combine ... | @amd-ruitang3 | draft | 2026-12-08 | 2026-12-17 |
| [#4170](https://github.com/ROCm/ATOM/pull/4170) | [KV offload] Keep a draft's fixed per-tensor K/V scale out o... | @amd-ruitang3 | draft | 2026-12-04 | 2026-12-17 |
| [#4167](https://github.com/ROCm/ATOM/pull/4167) | [Muse Spark] Log which experts each rank owns under expert p... | @amd-ruitang3 | draft | 2026-12-04 | 2026-12-17 |
| [#4166](https://github.com/ROCm/ATOM/pull/4166) | [Muse Spark] gfx1250: project QKV and the attention output g... | @amd-ruitang3 | draft | 2026-12-04 | 2026-12-17 |
| [#4165](https://github.com/ROCm/ATOM/pull/4165) | [Muse Spark] gfx1250: router logits from one BF16 GEMM, top-... | @amd-ruitang3 | draft | 2026-12-04 | 2026-12-17 |
| [#4164](https://github.com/ROCm/ATOM/pull/4164) | [Muse Spark] gfx1250: run the BF16 expert layers on AITER's ... | @amd-ruitang3 | draft | 2026-12-04 | 2026-12-17 |
| [#4113](https://github.com/ROCm/ATOM/pull/4113) | fix(triton): keep a runtime eps FP32 in every Triton kernel ... | @XiaobingSuper | open | 2026-12-02 | 2026-12-17 |
| [#4288](https://github.com/ROCm/ATOM/pull/4288) | feat(mesh): a vLLM gRPC model profile that renders and reads... | @whx-sjtu | open | 2026-12-07 | 2026-12-17 |
| [#4491](https://github.com/ROCm/ATOM/pull/4491) | fix(api): a streaming client that hangs up ends its engine r... | @XiaobingSuper | open | 2026-12-14 | 2026-12-17 |
| [#4597](https://github.com/ROCm/ATOM/pull/4597) | feat(rl): refit from a trainer over RCCL behind --enable-rl | @junyyang-amd | open | 2026-12-17 | 2026-12-17 |
| [#4595](https://github.com/ROCm/ATOM/pull/4595) | feat(rl): pause, continue, flush and refit-from-disk routes ... | @junyyang-amd | open | 2026-12-17 | 2026-12-17 |
| [#4476](https://github.com/ROCm/ATOM/pull/4476) | feat(openai): report the prefix-cache hit in /v1/completions... | @LiuYinfeng01 | open | 2026-12-14 | 2026-12-17 |
| [#4596](https://github.com/ROCm/ATOM/pull/4596) | feat(rl): SGLang-shaped /generate behind --enable-rl | @junyyang-amd | open | 2026-12-17 | 2026-12-17 |
| [#4462](https://github.com/ROCm/ATOM/pull/4462) | fix(block-manager): table an admission's fresh KV blocks in ... | @XiaobingSuper | open | 2026-12-14 | 2026-12-17 |
| [#3996](https://github.com/ROCm/ATOM/pull/3996) | fix(compile): key the torch.compile cache on the traced grap... | @XiaobingSuper | open | 2026-11-30 | 2026-12-17 |
| [#4312](https://github.com/ROCm/ATOM/pull/4312) | [Scheduler] ATOM_PREFILL_DELAYER_MIN_NEW_TOKENS: hold prefil... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-17 |
| [#4501](https://github.com/ROCm/ATOM/pull/4501) | Feat/pd disagg recapture on 4080 | @demonsan | draft | 2026-12-15 | 2026-12-17 |
| [#2500](https://github.com/ROCm/ATOM/pull/2500) | tools/roofline: system-level roofline with per-operator dril... | @zufayu | draft | 2026-10-08 | 2026-12-17 |
| [#4472](https://github.com/ROCm/ATOM/pull/4472) | feat(scheduler): part of a pass's prefill budget for short w... | @isytwu | open | 2026-12-14 | 2026-12-17 |
| [#4565](https://github.com/ROCm/ATOM/pull/4565) | [MoE] MiniMax-M3.1-Flash: MXFP8 1x32 shared expert inside th... | @GwilliamHu | open | 2026-12-16 | 2026-12-17 |
| [#4381](https://github.com/ROCm/ATOM/pull/4381) | feat(mesh): MiniMax-M3 nested tool-call parameters and mm:th... | @MengqingCao | open | 2026-12-10 | 2026-12-17 |
| [#2958](https://github.com/ROCm/ATOM/pull/2958) | Enable DSpark adaptive ragged verification | @ykamiset | draft | 2026-11-03 | 2026-12-16 |
| [#4018](https://github.com/ROCm/ATOM/pull/4018) | [atomrl] Lumen conv: aiter_conv="flydsl", and the SimWAM Wan... | @huizzhan | draft | 2026-12-01 | 2026-12-16 |
| [#4033](https://github.com/ROCm/ATOM/pull/4033) | [atomrl] SimWAM NAVSIM FlowGRPO example | @huizzhan | draft | 2026-12-01 | 2026-12-16 |
| [#4269](https://github.com/ROCm/ATOM/pull/4269) | Profile EngineCore alongside ModelRunner and merge their tra... | @JiaoliangYu | draft | 2026-12-07 | 2026-12-16 |
| [#4471](https://github.com/ROCm/ATOM/pull/4471) | perf(linear): one launch for a single token's per-token FP8 ... | @LiuYinfeng01 | open | 2026-12-14 | 2026-12-16 |
| [#4480](https://github.com/ROCm/ATOM/pull/4480) | perf(dsv41): project one decode token's indexer query in one... | @LiuYinfeng01 | open | 2026-12-14 | 2026-12-16 |
| [#4479](https://github.com/ROCm/ATOM/pull/4479) | perf(dsv41): route one decode token through a Triton router ... | @LiuYinfeng01 | open | 2026-12-14 | 2026-12-16 |
| [#4382](https://github.com/ROCm/ATOM/pull/4382) | fix(mesh): a MiniMax-M3 thinking prompt opens reasoning at <... | @MengqingCao | open | 2026-12-10 | 2026-12-16 |
| [#3643](https://github.com/ROCm/ATOM/pull/3643) | ci(sglang): add MI308 Qwen3.8 and Qwen3.5 PTPC cases (base, ... | @yicyang | draft | 2026-11-20 | 2026-12-16 |
| [#4378](https://github.com/ROCm/ATOM/pull/4378) | [SGLang] Support Qwen3.8 Flash Next FP8 QSA KV on MI308X | @apinge | open | 2026-12-10 | 2026-12-16 |
| [#4504](https://github.com/ROCm/ATOM/pull/4504) | [Muse Spark] gfx950: serve the drafter's forward hooks in th... | @yhl-amd | open | 2026-12-15 | 2026-12-16 |
| [#4513](https://github.com/ROCm/ATOM/pull/4513) | fix(mesh): accept top_k=0 on /v1/chat/completions as "top-k ... | @yhl-amd | open | 2026-12-15 | 2026-12-16 |
| [#4392](https://github.com/ROCm/ATOM/pull/4392) | ci(diag): checksum the loading steps and locate NaN/Inf in w... | @MeiFei-May | draft | 2026-12-10 | 2026-12-15 |
| [#4485](https://github.com/ROCm/ATOM/pull/4485) | fix(mesh): flush a tool parser's held text at end of stream | @MengqingCao | open | 2026-12-14 | 2026-12-15 |
| [#3979](https://github.com/ROCm/ATOM/pull/3979) | fix(mesh): serve a prefill DP rank registered after the ATOM... | @PerryZhang01 | open | 2026-11-30 | 2026-12-15 |
| [#4512](https://github.com/ROCm/ATOM/pull/4512) | fix(spec): lossless DSpark sampling under forced acceptance ... | @gbyu-amd | draft | 2026-12-15 | 2026-12-15 |
| [#4510](https://github.com/ROCm/ATOM/pull/4510) | [DSpark][DCP] Speculative decode with DCP on gfx1250, includ... | @gbyu-amd | draft | 2026-12-15 | 2026-12-15 |
| [#4273](https://github.com/ROCm/ATOM/pull/4273) | [MiniMax-M3.1] Recipes: TP4 single node and 1P2D P/D (TP Meg... | @MengqingCao | open | 2026-12-07 | 2026-12-15 |
| [#3568](https://github.com/ROCm/ATOM/pull/3568) | ci(mesh): select agentic prefill and least_load decode on tw... | @MengqingCao | open | 2026-11-19 | 2026-12-15 |
| [#4185](https://github.com/ROCm/ATOM/pull/4185) | MiniMax-M3: keep 1/TP of the index K cache per rank under AT... | @georgelin0825 | open | 2026-12-04 | 2026-12-15 |
| [#4497](https://github.com/ROCm/ATOM/pull/4497) | [k3-455-dev] D mono: fused MoE claim state in registers and ... | @xytpai | draft | 2026-12-15 | 2026-12-15 |
| [#4489](https://github.com/ROCm/ATOM/pull/4489) | [k3-455-dev] scheduler: opt-in short-first admission behind ... | @qichu-yun | draft | 2026-12-14 | 2026-12-15 |
| [#4034](https://github.com/ROCm/ATOM/pull/4034) | [atomrl] SimWAM NAVSIM: exact gate, Triton RoPE, RMSNorm bac... | @huizzhan | draft | 2026-12-01 | 2026-12-15 |
| [#4466](https://github.com/ROCm/ATOM/pull/4466) | PD role switch: a GPU group switches between decode and pref... | @ganyi1996ppo | open | 2026-12-14 | 2026-12-15 |
| [#4482](https://github.com/ROCm/ATOM/pull/4482) | fix(tool-parser): MiniMax-M3 nested tool-call parameters on ... | @MengqingCao | open | 2026-12-14 | 2026-12-15 |
| [#4319](https://github.com/ROCm/ATOM/pull/4319) | perf(dsv41): feed per-token FP8 from the mHC seam to attenti... | @ZhiweiYan-96 | draft | 2026-12-08 | 2026-12-14 |
| [#4423](https://github.com/ROCm/ATOM/pull/4423) | perf(attention): specialize complete CSR rows in MI308X V4.1... | @ZhiweiYan-96 | draft | 2026-12-11 | 2026-12-14 |
| [#3054](https://github.com/ROCm/ATOM/pull/3054) | feat(kimi-k3): fold the consumer's E8M0 activation quant int... | @qichu-yun | draft | 2026-11-06 | 2026-12-14 |
| [#4421](https://github.com/ROCm/ATOM/pull/4421) | perf(dsv41): stage compact KV for full 12288-token MI308X pr... | @ZhiweiYan-96 | open | 2026-12-10 | 2026-12-14 |
| [#4415](https://github.com/ROCm/ATOM/pull/4415) | perf(moe): reduce TP row maxima for online MXFP4 to per-chan... | @ZhiweiYan-96 | draft | 2026-12-10 | 2026-12-14 |
| [#4417](https://github.com/ROCm/ATOM/pull/4417) | perf(quant): fuse packed MXFP4 gate/up conversion on MI308X ... | @ZhiweiYan-96 | draft | 2026-12-10 | 2026-12-14 |
| [#4444](https://github.com/ROCm/ATOM/pull/4444) | feat(mesh): mocker trace format, AgentX import, replay drive... | @wanzhenchn | draft | 2026-12-12 | 2026-12-14 |
| [#4090](https://github.com/ROCm/ATOM/pull/4090) | feat(mesh): vLLM MoRI-IO per-node peer addressing; refuse to... | @whx-sjtu | open | 2026-12-02 | 2026-12-14 |
| [#4463](https://github.com/ROCm/ATOM/pull/4463) | feat(weight_cache): stop / load on P/D servers, and a daemon... | @HaonanWang98 | draft | 2026-12-14 | 2026-12-14 |
| [#4443](https://github.com/ROCm/ATOM/pull/4443) | feat(mesh): mocker virtual workers model a KV cache, KV even... | @wanzhenchn | draft | 2026-12-12 | 2026-12-12 |
| [#4450](https://github.com/ROCm/ATOM/pull/4450) | fix(mesh): a streamed P/D response does not declare its deco... | @wanzhenchn | draft | 2026-12-12 | 2026-12-12 |
| [#4422](https://github.com/ROCm/ATOM/pull/4422) | perf(loader): reuse per-expert checkpoint name matches acros... | @ZhiweiYan-96 | open | 2026-12-10 | 2026-12-12 |
| [#4297](https://github.com/ROCm/ATOM/pull/4297) | feat: enable Kimi-K3 pipeline prefill token graphs | @ZLkanyo009 | draft | 2026-12-08 | 2026-12-11 |
| [#4058](https://github.com/ROCm/ATOM/pull/4058) | [atomesh] Rust frontend: /v1/messages, /v1/responses, /beta ... | @Yuechguo | open | 2026-12-01 | 2026-12-11 |
| [#2800](https://github.com/ROCm/ATOM/pull/2800) | Alizaidy/gfx1250 qwen support | @Boss2002n | draft | 2026-10-28 | 2026-12-11 |
| [#4094](https://github.com/ROCm/ATOM/pull/4094) | [Kimi-K3.1] recipe: agentic serving configuration (draft) | @whx-sjtu | draft | 2026-12-02 | 2026-12-11 |
| [#4091](https://github.com/ROCm/ATOM/pull/4091) | fix(mesh): MoRI-IO READ stops dispatching to an unreadable p... | @whx-sjtu | open | 2026-12-02 | 2026-12-11 |
| [#4316](https://github.com/ROCm/ATOM/pull/4316) | perf(attention): tune MI308X CSA splits and warps for decode... | @ZhiweiYan-96 | open | 2026-12-08 | 2026-12-11 |
| [#3922](https://github.com/ROCm/ATOM/pull/3922) | Perf/kda conv1d opt | @yanxuer-999 | draft | 2026-11-27 | 2026-12-11 |
| [#4429](https://github.com/ROCm/ATOM/pull/4429) | feat(pool): re-ask and bound a waiting request's prefix copi... | @isytwu | open | 2026-12-11 | 2026-12-11 |
| [#3695](https://github.com/ROCm/ATOM/pull/3695) | fix(mla): 64-bit offsets in the fused QKV quant past 2**31 e... | @zejunchen-zejun | open | 2026-11-22 | 2026-12-11 |
| [#4426](https://github.com/ROCm/ATOM/pull/4426) | perf(quant): decode E2M1 byte pairs together in the eager MX... | @ZhiweiYan-96 | draft | 2026-12-11 | 2026-12-11 |
| [#4232](https://github.com/ROCm/ATOM/pull/4232) | [k3-455-dev] moriio fabric: DeepSeek-V4 P/D over the scale-u... | @arakowsk-amd | open | 2026-12-04 | 2026-12-11 |
| [#4163](https://github.com/ROCm/ATOM/pull/4163) | [MiniMax-M3] #3788 follow-up: one gfx950 prefill selector ru... | @ganyi1996ppo | open | 2026-12-04 | 2026-12-11 |
| [#4338](https://github.com/ROCm/ATOM/pull/4338) | [MiniMax-M3] SP prefill MegaMoE: MXFP8 reduce-scatter partia... | @ganyi1996ppo | draft | 2026-12-08 | 2026-12-11 |
| [#4298](https://github.com/ROCm/ATOM/pull/4298) | [MiniMax-M3] QKV chain: take the preshuffled MXFP8 activatio... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-11 |
| [#4428](https://github.com/ROCm/ATOM/pull/4428) | feat(weight_cache): ATOM_PRELOAD=parallel, a first start run... | @HaonanWang98 | draft | 2026-12-11 | 2026-12-11 |
| [#3421](https://github.com/ROCm/ATOM/pull/3421) | [Offload] Extend UMBP Store with shared-prefix routing and e... | @ZhangLirong-amd | draft | 2026-11-16 | 2026-12-11 |
| [#4313](https://github.com/ROCm/ATOM/pull/4313) | perf(dsv41): speed up long-prompt CSA and BF16 output projec... | @ZhiweiYan-96 | open | 2026-12-08 | 2026-12-11 |
| [#4250](https://github.com/ROCm/ATOM/pull/4250) | [Refactor] Keep MiniMax-M3 code out of shared components: M3... | @ganyi1996ppo | open | 2026-12-06 | 2026-12-11 |
| [#3542](https://github.com/ROCm/ATOM/pull/3542) | fix(kv): under PP prefill an abort before decode's pull reti... | @PerryZhang01 | open | 2026-11-19 | 2026-12-11 |
| [#3560](https://github.com/ROCm/ATOM/pull/3560) | test(mono): name the compile-only builds' target with FLYDSL... | @PerryZhang01 | open | 2026-11-19 | 2026-12-11 |
| [#3744](https://github.com/ROCm/ATOM/pull/3744) | fix(fla): with ATOM_FLA_PIN_AUTOTUNE=1 every autotuned FLA k... | @PerryZhang01 | open | 2026-11-23 | 2026-12-11 |
| [#4368](https://github.com/ROCm/ATOM/pull/4368) | tests: lay out test_compact_moves_weights_out_of_segments_wi... | @PerryZhang01 | open | 2026-12-09 | 2026-12-11 |
| [#3919](https://github.com/ROCm/ATOM/pull/3919) | feat(kv): Mooncake P/D over a shared umbp_pool, and scheduli... | @TianDi101 | draft | 2026-11-27 | 2026-12-11 |
| [#4380](https://github.com/ROCm/ATOM/pull/4380) | [P/D] Mooncake staging: gather a slot's items in one launch | @PerryZhang01 | open | 2026-12-10 | 2026-12-11 |
| [#4409](https://github.com/ROCm/ATOM/pull/4409) | perf(quant): reuse tiled FP4 decode for online MXFP4 expert ... | @ZhiweiYan-96 | open | 2026-12-10 | 2026-12-11 |
| [#4397](https://github.com/ROCm/ATOM/pull/4397) | perf(dsv41): stage BF16 KV by logical page for long MI308X p... | @ZhiweiYan-96 | open | 2026-12-10 | 2026-12-10 |
| [#4315](https://github.com/ROCm/ATOM/pull/4315) | perf(quant): use power-of-two scales for MXFP4 to E4M3FNUZ e... | @ZhiweiYan-96 | open | 2026-12-08 | 2026-12-10 |
| [#4281](https://github.com/ROCm/ATOM/pull/4281) | [SGLang plugin] DeepSeek-V4.1-Flash recipe: aiter aa62b8657 ... | @ZhiweiYan-96 | open | 2026-12-07 | 2026-12-10 |
| [#4314](https://github.com/ROCm/ATOM/pull/4314) | fix(dspark): respect the device LDS budget for wide draft at... | @ZhiweiYan-96 | open | 2026-12-08 | 2026-12-10 |
| [#4320](https://github.com/ROCm/ATOM/pull/4320) | [Docs] Describe AITER-owned delayed mHC dispatch on MI308X | @ZhiweiYan-96 | open | 2026-12-08 | 2026-12-10 |
| [#4399](https://github.com/ROCm/ATOM/pull/4399) | feat(mooncake_store): save_policy lazy, the Store holds what... | @lirui927 | draft | 2026-12-10 | 2026-12-10 |
| [#4400](https://github.com/ROCm/ATOM/pull/4400) | fix(moriio): an incremental-push receive keeps its prefix hi... | @lirui927 | draft | 2026-12-10 | 2026-12-10 |
| [#3775](https://github.com/ROCm/ATOM/pull/3775) | [Scheduler] Opt-in prefill policies for decode-heavy serving... | @ganyi1996ppo | open | 2026-11-24 | 2026-12-10 |
| [#3741](https://github.com/ROCm/ATOM/pull/3741) | perf(dp): the per-step DP sync packs and reads its rows in o... | @PerryZhang01 | open | 2026-11-23 | 2026-12-10 |
| [#4328](https://github.com/ROCm/ATOM/pull/4328) | [Scheduler] Promote a landed P/D receive to its first decode... | @PerryZhang01 | open | 2026-12-08 | 2026-12-10 |
| [#4346](https://github.com/ROCm/ATOM/pull/4346) | fix(pd): a Mooncake producer connects to each consumer befor... | @PerryZhang01 | open | 2026-12-09 | 2026-12-10 |
| [#4349](https://github.com/ROCm/ATOM/pull/4349) | feat(kv): SWA window KV pool beside the Mooncake Store offlo... | @yhl-amd | open | 2026-12-09 | 2026-12-10 |
| [#4358](https://github.com/ROCm/ATOM/pull/4358) | fix(quant): blockscale FP8 constants import with no GPU, fro... | @PerryZhang01 | open | 2026-12-09 | 2026-12-10 |
| [#4359](https://github.com/ROCm/ATOM/pull/4359) | test(ci-gate): tracked_files works on a copy of the tree wit... | @PerryZhang01 | open | 2026-12-09 | 2026-12-10 |
| [#4364](https://github.com/ROCm/ATOM/pull/4364) | test(replayssm): launch-config fixture undoes its patches be... | @PerryZhang01 | open | 2026-12-09 | 2026-12-10 |
| [#4351](https://github.com/ROCm/ATOM/pull/4351) | feat(kv-transfer): MoRIIO 支持 PP prefill 到 TP+DCP decode 的 KV... | @ZLkanyo009 | draft | 2026-12-09 | 2026-12-09 |
| [#2629](https://github.com/ROCm/ATOM/pull/2629) | follow-up(#2535): mono review items that need no GPU | @ganyi1996ppo | open | 2026-10-19 | 2026-12-09 |
| [#4337](https://github.com/ROCm/ATOM/pull/4337) | [MiniMax-M3] SP prefill: SP-prefill MegaMoE steps ignore the... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-09 |
| [#4308](https://github.com/ROCm/ATOM/pull/4308) | [MiniMax-M3] QKV chain: shuffled activation for the split ti... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-09 |
| [#3545](https://github.com/ROCm/ATOM/pull/3545) | fix(compile): a non-first PP stage marks its received tensor... | @PerryZhang01 | open | 2026-11-19 | 2026-12-09 |
| [#3752](https://github.com/ROCm/ATOM/pull/3752) | perf(pp): a PP stage posts a frame's RCCL receives without a... | @PerryZhang01 | open | 2026-11-23 | 2026-12-09 |
| [#3747](https://github.com/ROCm/ATOM/pull/3747) | fix(rapidserve): an eager decode process compiles its model ... | @PerryZhang01 | open | 2026-11-23 | 2026-12-09 |
| [#3746](https://github.com/ROCm/ATOM/pull/3746) | fix(runner): the startup memory profile covers a DP group's ... | @PerryZhang01 | open | 2026-11-23 | 2026-12-09 |
| [#4345](https://github.com/ROCm/ATOM/pull/4345) | Opt into local MXFP8 shared experts on gfx1250 MoRI v2 | @JiaoliangYu | draft | 2026-12-09 | 2026-12-09 |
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
| [#4325](https://github.com/ROCm/ATOM/pull/4325) | fix(pp): keep a dynamic chunk whose root rounds a few ulp of... | @PerryZhang01 | open | 2026-12-08 | 2026-12-09 |
| [#4342](https://github.com/ROCm/ATOM/pull/4342) | feat(minimax-m3): NVFP4 sparse KV on gfx1250 with plan-free ... | @XiaobingSuper | draft | 2026-12-09 | 2026-12-09 |
| [#3971](https://github.com/ROCm/ATOM/pull/3971) |  fix(moe): run 128x128 block-FP8 experts on aiter's Triton M... | @hubertlu-tw | open | 2026-11-30 | 2026-12-09 |
| [#3550](https://github.com/ROCm/ATOM/pull/3550) | feat(dp): optional RCCL backend for the per-step DP metadata... | @JiaoliangYu | draft | 2026-11-19 | 2026-12-08 |
| [#3770](https://github.com/ROCm/ATOM/pull/3770) | fix(eplb): bring up the migration communicator at the first ... | @JiaoliangYu | draft | 2026-11-24 | 2026-12-08 |
| [#3978](https://github.com/ROCm/ATOM/pull/3978) | recipes: the M3.1 P/D Store recipe runs in an image without ... | @PerryZhang01 | open | 2026-11-30 | 2026-12-08 |
| [#4317](https://github.com/ROCm/ATOM/pull/4317) | [Muse Spark] gfx1250 TP+EP: run the real top-8 routes with A... | @JiaoliangYu | draft | 2026-12-08 | 2026-12-08 |
| [#2203](https://github.com/ROCm/ATOM/pull/2203) | [KV-events] match vLLM/SGLang ZMQ framing and per-DP-rank po... | @vMaroon | draft | 2026-09-11 | 2026-12-07 |
| [#2701](https://github.com/ROCm/ATOM/pull/2701) | fix(kimi-k3): load a checkpoint with statically FP8-quantize... | @rbrugaro-amd | open | 2026-10-25 | 2026-12-07 |
| [#4003](https://github.com/ROCm/ATOM/pull/4003) | feat(umbp): enable M3 canonical PP-DP HBM and DRAM sharing | @wuyl1 | draft | 2026-11-30 | 2026-12-07 |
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
| [#4187](https://github.com/ROCm/ATOM/pull/4187) | fix: update ROCDL attribute syntax to match FlyDSL main | @jli-melchior | open | 2026-12-04 | 2026-12-07 |
| [#4228](https://github.com/ROCm/ATOM/pull/4228) | [DeepSeek-V4] MI450 A0: bf16 KV cache and no gfx1250 B0+ ASM... | @azaidy | open | 2026-12-04 | 2026-12-07 |
| [#4239](https://github.com/ROCm/ATOM/pull/4239) | feat(moe): ATOM_MORI_ZERO_COPY writes the routed experts' ou... | @amirakb89 | draft | 2026-12-05 | 2026-12-05 |
| [#3724](https://github.com/ROCm/ATOM/pull/3724) | [MiniMax-M3.1] Step watchdog and GPU guard for Mono decode s... | @ganyi1996ppo | draft | 2026-11-23 | 2026-12-05 |
| [#4059](https://github.com/ROCm/ATOM/pull/4059) | perf(dsv4): write wo_a's fp8 input from the gfx1250 ASM atte... | @ahmed-bsod | open | 2026-12-01 | 2026-12-04 |
| [#3753](https://github.com/ROCm/ATOM/pull/3753) | perf(dsv4): fuse wo_b's input quant into wo_a's GEMM epilogu... | @ahmed-bsod | open | 2026-11-23 | 2026-12-04 |
| [#4220](https://github.com/ROCm/ATOM/pull/4220) | [Qwen4] Apply the qwen4_moe aliases before SGLang parses the... | @zovonoir | draft | 2026-12-04 | 2026-12-04 |
| [#2074](https://github.com/ROCm/ATOM/pull/2074) | [DO NOT MERGE] bench: fixed-length prompts and no warmup | @JiaoliangYu | draft | 2026-08-28 | 2026-12-04 |
| [#2737](https://github.com/ROCm/ATOM/pull/2737) | [DCP] Prefetch the next MLA layer's cached-prefix KV all-gat... | @ganyi1996ppo | draft | 2026-10-27 | 2026-12-04 |
| [#4079](https://github.com/ROCm/ATOM/pull/4079) | [atomrl] doc: refresh AtomRL docs with current examples, fea... | @ZhangDanyang-AMD | open | 2026-12-02 | 2026-12-04 |
| [#3783](https://github.com/ROCm/ATOM/pull/3783) | [MiniMax-M3] Deterministic GPU test: padded prefill token-gr... | @ganyi1996ppo | open | 2026-11-24 | 2026-12-04 |
| [#4057](https://github.com/ROCm/ATOM/pull/4057) | [atomesh] Rust frontend: logprobs, streamed n > 1, grammar-h... | @Yuechguo | open | 2026-12-01 | 2026-12-04 |
| [#4056](https://github.com/ROCm/ATOM/pull/4056) | [atomesh] Rust frontend: /health, /metrics and the engine's ... | @Yuechguo | open | 2026-12-01 | 2026-12-04 |
| [#4123](https://github.com/ROCm/ATOM/pull/4123) | feat(encoder-only): /start_profile and /stop_profile trace t... | @junyyang-amd | open | 2026-12-03 | 2026-12-04 |
| [#2605](https://github.com/ROCm/ATOM/pull/2605) | [Scheduler] DP phase lockstep: idle beside a peer's prefill ... | @karverma-amd | open | 2026-10-16 | 2026-12-03 |
| [#2600](https://github.com/ROCm/ATOM/pull/2600) | scheduler: DP prefill-sync — align prefill waves across DP r... | @karverma-amd | open | 2026-10-15 | 2026-12-03 |
| [#4144](https://github.com/ROCm/ATOM/pull/4144) | [k3-455-dev] State checkpoint: a turn that files no anchor p... | @gbyu-amd | draft | 2026-12-03 | 2026-12-03 |
| [#4145](https://github.com/ROCm/ATOM/pull/4145) | [k3-455-dev] umbp_store on the Kimi-K3 prefill node: UMBP DR... | @gbyu-amd | draft | 2026-12-03 | 2026-12-03 |
| [#4052](https://github.com/ROCm/ATOM/pull/4052) | scheduler: preempt by swap to host memory (--preemption-mode... | @gbyu-amd | draft | 2026-12-01 | 2026-12-03 |
| [#4051](https://github.com/ROCm/ATOM/pull/4051) | scheduler: re-pull a preempted P/D request from its producer... | @gbyu-amd | draft | 2026-12-01 | 2026-12-03 |
| [#4050](https://github.com/ROCm/ATOM/pull/4050) | pd_admission: KV-aware admission on a MoRIIO consumer with p... | @gbyu-amd | draft | 2026-12-01 | 2026-12-03 |
| [#4131](https://github.com/ROCm/ATOM/pull/4131) | [P/D] DeepSeek-V4.1 over MoRIIO fabric read: receive only th... | @ZhangLirong-amd | draft | 2026-12-03 | 2026-12-03 |
| [#4078](https://github.com/ROCm/ATOM/pull/4078) | feat(ergo): Amazon Ergo (ErgoForCausalLM), MXFP4 text path | @carlushuang | draft | 2026-12-02 | 2026-12-03 |
| [#4133](https://github.com/ROCm/ATOM/pull/4133) | test(moe): the router-weight routing under DP attention (EP ... | @XiaobingSuper | draft | 2026-12-03 | 2026-12-03 |
| [#3800](https://github.com/ROCm/ATOM/pull/3800) | [MiniMax-M3.1] P/D prefill PP stage boundary over HIP IPC: S... | @Jasen2201 | open | 2026-11-24 | 2026-12-03 |
| [#3536](https://github.com/ROCm/ATOM/pull/3536) | [PD][Mooncake] Hold a failed receive only when a producer ra... | @Jasen2201 | open | 2026-11-19 | 2026-12-03 |
| [#2814](https://github.com/ROCm/ATOM/pull/2814) | kimi-k3: route gfx1250 attention residual through AITER Gluo... | @yanxuer-999 | open | 2026-10-29 | 2026-12-03 |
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
| [#3405](https://github.com/ROCm/ATOM/pull/3405) | perf(mha): Gemma q/k norm + RoPE + KV write through aiter fu... | @lirui927 | draft | 2026-11-16 | 2026-12-01 |
| [#2922](https://github.com/ROCm/ATOM/pull/2922) | [ATOMesh] Add Kimi-K2.6-MXFP4 1P1D TP8 + 2P1D TP8 Mooncake d... | @itej89 | open | 2026-11-02 | 2026-12-01 |
| [#3757](https://github.com/ROCm/ATOM/pull/3757) | [Feature] IQ2R glm53_moe: load IQ2R-v2 checkpoints (glm53-pa... | @ssharma4-amd | open | 2026-11-23 | 2026-12-01 |
| [#4053](https://github.com/ROCm/ATOM/pull/4053) | feat(models): add GLM-OCR and WeMM-Video (image, audio, vide... | @chuanbowang2026 | draft | 2026-12-01 | 2026-12-02 |
| [#3790](https://github.com/ROCm/ATOM/pull/3790) | docs(recipes): MiniMax-M3.1 TP4 AgentX opt-in flags and the ... | @ganyi1996ppo | open | 2026-11-24 | 2026-12-01 |
| [#4036](https://github.com/ROCm/ATOM/pull/4036) | feat(kimi-k3): static expert placement from a file (ATOM_EXP... | @qichu-yun | draft | 2026-12-01 | 2026-12-01 |
| [#3739](https://github.com/ROCm/ATOM/pull/3739) | perf(qwen38): Triton router top-k and fused hyper-connection... | @minmengdie | open | 2026-11-23 | 2026-12-01 |
| [#3513](https://github.com/ROCm/ATOM/pull/3513) | feat(pd): MoRIIO P/D KV over the UALoE fabric (moriio_backen... | @Yuechguo | open | 2026-11-18 | 2026-12-01 |
| [#4014](https://github.com/ROCm/ATOM/pull/4014) | feat(pd): DeepSeek-V4.1 over MoRI-IO keeps the prefix the de... | @TianDi101 | draft | 2026-12-01 | 2026-12-01 |
| [#4013](https://github.com/ROCm/ATOM/pull/4013) | perf(kv): a pass waits for the pool copies it has started an... | @TianDi101 | draft | 2026-12-01 | 2026-12-01 |
| [#4012](https://github.com/ROCm/ATOM/pull/4012) | feat(kv): MoRI-IO P/D over a shared umbp_pool, and schedulin... | @TianDi101 | draft | 2026-12-01 | 2026-12-01 |
| [#3101](https://github.com/ROCm/ATOM/pull/3101) | [feature] LeapQuant for GDN: int8 recurrent state, with pref... | @haoyangli0109 | open | 2026-11-09 | 2026-12-01 |
| [#3925](https://github.com/ROCm/ATOM/pull/3925) | review-pr: add N7 from ATOM#3353 — no mode-specific attribut... | @yhl-amd | open | 2026-11-27 | 2026-12-01 |
| [#3944](https://github.com/ROCm/ATOM/pull/3944) | fix(engram): mark the page-locked host shards MADV_NOHUGEPAG... | @demonsan | open | 2026-11-27 | 2026-12-01 |
| [#3982](https://github.com/ROCm/ATOM/pull/3982) | fix(dsv4 mono): read launch params from JitFunction.func, no... | @coderfeli | open | 2026-11-30 | 2026-12-01 |
| [#3987](https://github.com/ROCm/ATOM/pull/3987) | feat(sglang): support Qwen4Exp PD prefill prefix caching | @apinge | open | 2026-11-30 | 2026-12-01 |
| [#4011](https://github.com/ROCm/ATOM/pull/4011) | feat(v41): DeepSeek-V4.1 P/D over MoRI-IO | @TianDi101 | draft | 2026-12-01 | 2026-12-01 |
| [#3447](https://github.com/ROCm/ATOM/pull/3447) | [Sampling] presence_penalty on decode and speculative-verify... | @vgokhale | open | 2026-11-16 | 2026-11-30 |
| [#3990](https://github.com/ROCm/ATOM/pull/3990) | fix(pd): MoRIIO transfers wait for the forwards that write t... | @Yuechguo | draft | 2026-11-30 | 2026-11-30 |
| [#3835](https://github.com/ROCm/ATOM/pull/3835) | moriio: incremental push and held-prefix verify on the fabri... | @lirui927 | draft | 2026-11-25 | 2026-11-30 |
| [#3488](https://github.com/ROCm/ATOM/pull/3488) | GFX1250 PD fix | @zejunchen-zejun | draft | 2026-11-18 | 2026-11-30 |
| [#3041](https://github.com/ROCm/ATOM/pull/3041) | [Bugfix][Qwen3.5] Give image prompts embedding spans so pref... | @syang-genai | open | 2026-11-05 | 2026-11-30 |
| [#3975](https://github.com/ROCm/ATOM/pull/3975) | [Draft][Feat] ATOMesh + vllm moriio WRITE mode | @tjtanaa | draft | 2026-11-30 | 2026-11-30 |
| [#3833](https://github.com/ROCm/ATOM/pull/3833) | Default ATOM_MORI_V2 to on for gfx1250 | @lirui927 | draft | 2026-11-25 | 2026-11-30 |
| [#2959](https://github.com/ROCm/ATOM/pull/2959) | [Kimi-K3] Midstep KDA state checkpoints from the FlashKDA re... | @davzhuAMD | open | 2026-11-03 | 2026-11-27 |
| [#3761](https://github.com/ROCm/ATOM/pull/3761) | Atom plugin poc | @demonsan | draft | 2026-11-24 | 2026-11-27 |
| [#3931](https://github.com/ROCm/ATOM/pull/3931) | perf(minimax-m3): opt-in FlyDSL decode indexer on the NVFP4 ... | @lirui927 | draft | 2026-11-27 | 2026-11-27 |
| [#3923](https://github.com/ROCm/ATOM/pull/3923) | [PP] Draft K3 same-host IPC transport with CPU completion me... | @ZLkanyo009 | draft | 2026-11-27 | 2026-11-27 |
| [#3905](https://github.com/ROCm/ATOM/pull/3905) | [PP] Opt in to receiving stage tensors on a separate stream | @ZLkanyo009 | draft | 2026-11-26 | 2026-11-26 |
| [#3897](https://github.com/ROCm/ATOM/pull/3897) | [MiniMax-M3] TP 1 norms write the native MXFP8 linear's inpu... | @lirui927 | draft | 2026-11-26 | 2026-11-26 |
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
| [#2585](https://github.com/ROCm/ATOM/pull/2585) | Test ATOM accuracy on DI MI350X8 runner | @gyohuangxin | draft | 2026-10-15 | 2026-11-25 |
| [#2222](https://github.com/ROCm/ATOM/pull/2222) | perf(loader): separate streaming and drain concurrency | @JiaoliangYu | draft | 2026-09-14 | 2026-11-25 |
| [#1952](https://github.com/ROCm/ATOM/pull/1952) | perf(dsv4): let low-concurrency serving turn the side stream... | @zufayu | draft | 2026-08-19 | 2026-11-25 |
| [#3762](https://github.com/ROCm/ATOM/pull/3762) | fix(pd): a failed Mooncake write frees prefill's pages, and ... | @Phi-C | open | 2026-11-24 | 2026-11-25 |
| [#3832](https://github.com/ROCm/ATOM/pull/3832) | PP: receive and send stage payloads through resident row-bou... | @lirui927 | draft | 2026-11-25 | 2026-11-25 |
| [#3554](https://github.com/ROCm/ATOM/pull/3554) | [MLA] [gfx1250] Write BF16 prefill K/V in final layout | @XiaobingSuper | draft | 2026-11-19 | 2026-11-25 |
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
| [#3693](https://github.com/ROCm/ATOM/pull/3693) | kimi_k3: 64-bit row offsets in the SiTUv2-and-mul kernel | @zejunchen-zejun | open | 2026-11-22 | 2026-11-23 |
| [#3697](https://github.com/ROCm/ATOM/pull/3697) | state checkpoints: LRU policy for an anchor's first restore ... | @zejunchen-zejun | open | 2026-11-22 | 2026-11-23 |
| [#3634](https://github.com/ROCm/ATOM/pull/3634) | [MiniMax-M3] NVFP4 sparse attention writes o_proj's MXFP8 in... | @lirui927 | draft | 2026-11-20 | 2026-11-23 |
| [#3650](https://github.com/ROCm/ATOM/pull/3650) | [ATOMesh] Add GLM-5.3-Quark-MXFP4-AttnFP8 disagg tests | @itej89 | open | 2026-11-21 | 2026-11-23 |
| [#3696](https://github.com/ROCm/ATOM/pull/3696) | fix(compile): key the torch.compile cache by each PP stage's... | @zejunchen-zejun | open | 2026-11-22 | 2026-11-23 |
| [#3594](https://github.com/ROCm/ATOM/pull/3594) | [PP] Run one pipeline's stages on several nodes (multi-node ... | @zejunchen-zejun | draft | 2026-11-19 | 2026-11-22 |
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
| [#3532](https://github.com/ROCm/ATOM/pull/3532) | ci(agentic): add the DSv4.1 DEP8 c256 cell (8192-token prefi... | @xytpai | open | 2026-11-19 | 2026-11-20 |
| [#3604](https://github.com/ROCm/ATOM/pull/3604) | feat(pd): Mooncake receives only the suffix past the decode'... | @rbrugaro-amd | draft | 2026-11-19 | 2026-11-19 |
| [#3479](https://github.com/ROCm/ATOM/pull/3479) | fix(pd): apply the decode reserve to every Mooncake P/D rece... | @Jasen2201 | open | 2026-11-17 | 2026-11-19 |
| [#3527](https://github.com/ROCm/ATOM/pull/3527) | fix(dsv41): launch the router GEMV through its compiled func... | @zhiding512 | draft | 2026-11-18 | 2026-11-19 |
| [#3520](https://github.com/ROCm/ATOM/pull/3520) | feat(plugins): v41.block.ffn capability carries the FFN modu... | @zhiding512 | draft | 2026-11-18 | 2026-11-18 |
| [#2656](https://github.com/ROCm/ATOM/pull/2656) | feat(qwen3.5): Qwen3.5-397B mono decode | @amd-weisun | open | 2026-10-20 | 2026-11-18 |
| [#1933](https://github.com/ROCm/ATOM/pull/1933) | ci: prefer commit-specific Aiter S3 manifest | @gyohuangxin | open | 2026-08-17 | 2026-11-18 |
| [#1601](https://github.com/ROCm/ATOM/pull/1601) | Fix(mxfp4): align activation quant rounding with Quark offli... | @thpereir | open | 2026-07-14 | 2026-11-18 |
| [#1890](https://github.com/ROCm/ATOM/pull/1890) | Fuse block-banking cat into attn_res kernel | @yanxuer-999 | open | 2026-08-13 | 2026-11-18 |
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
| [#3049](https://github.com/ROCm/ATOM/pull/3049) | perf(minimax-m3): quantize the dense MLP activation in the S... | @lirui927 | draft | 2026-11-06 | 2026-11-17 |
| [#3399](https://github.com/ROCm/ATOM/pull/3399) | feat(plugins): boot-only v41.mono.install seam for a plugin ... | @zhiding512 | draft | 2026-11-16 | 2026-11-17 |
| [#2355](https://github.com/ROCm/ATOM/pull/2355) | CI: allow overriding ATOM inference watchdog threshold | @gyohuangxin | open | 2026-09-22 | 2026-11-17 |
| [#3298](https://github.com/ROCm/ATOM/pull/3298) | test: cover PR welcome CI label table | @gyohuangxin | open | 2026-11-13 | 2026-11-16 |
| [#3193](https://github.com/ROCm/ATOM/pull/3193) | perf(dcp): merge decode partials with aiter's fused DCP merg... | @zejunchen-zejun | open | 2026-11-11 | 2026-11-16 |
| [#3401](https://github.com/ROCm/ATOM/pull/3401) | Yzhou103/dsv41 planar followup 20261116 | @yzhou103 | draft | 2026-11-16 | 2026-11-16 |
| [#3199](https://github.com/ROCm/ATOM/pull/3199) | [MiniMax-M3.1] Fused all-reduce + Gemma RMSNorm writes qkv_p... | @zhuyuhua-v | draft | 2026-11-11 | 2026-11-16 |
| [#3398](https://github.com/ROCm/ATOM/pull/3398) | Kimi-K3: fold the KDA f_a gather into the block-FP8 activati... | @gbyu-amd | draft | 2026-11-16 | 2026-11-16 |
| [#3373](https://github.com/ROCm/ATOM/pull/3373) | [gfx1250] Integrate AITER ReplaySSM KDA backend | @Liang-jianhao97 | open | 2026-11-15 | 2026-11-16 |
| [#3188](https://github.com/ROCm/ATOM/pull/3188) | perf(engram): tune quantized UVA lookup geometry on gfx1250 | @amd-ruitang3 | open | 2026-11-11 | 2026-11-15 |
| [#2960](https://github.com/ROCm/ATOM/pull/2960) | [Kimi-K3] Prefill token graphs: the KDA/MLA backend takes a ... | @davzhuAMD | open | 2026-11-03 | 2026-11-14 |
| [#3351](https://github.com/ROCm/ATOM/pull/3351) | ReplaySSM: park the prefill record cursors without a device ... | @gbyu-amd | draft | 2026-11-14 | 2026-11-14 |
| [#3267](https://github.com/ROCm/ATOM/pull/3267) | feat(kv): pluggable KV pool backend, with MORI-UMBP owning t... | @TianDi101 | draft | 2026-11-12 | 2026-11-14 |
| [#3338](https://github.com/ROCm/ATOM/pull/3338) | ci: cover the Kimi-K3 DSpark GQA draft (accuracy entry + GPU... | @rbrugaro-amd | draft | 2026-11-14 | 2026-11-14 |
| [#3087](https://github.com/ROCm/ATOM/pull/3087) | refactor(mono): set FlyDSL's target arch through FLYDSL_GPU_... | @coderfeli | open | 2026-11-07 | 2026-11-14 |
| [#3339](https://github.com/ROCm/ATOM/pull/3339) | feat(aiter-providers): a2a_gemm_fused provider rail + gated ... | @demonsan | draft | 2026-11-14 | 2026-11-14 |
| [#3084](https://github.com/ROCm/ATOM/pull/3084) | [SP] Fuse the MiniMax-M3 QKV GEMM with the Ulysses exchange ... | @whx-sjtu | draft | 2026-11-06 | 2026-11-14 |
| [#3332](https://github.com/ROCm/ATOM/pull/3332) | Kimi-K3: KDA prefill on the state pool in place (FlashKDA pa... | @gbyu-amd | draft | 2026-11-13 | 2026-11-13 |
| [#3330](https://github.com/ROCm/ATOM/pull/3330) | KDA ReplaySSM: optional HIP decode / verify step (ATOM_REPLA... | @gbyu-amd | draft | 2026-11-13 | 2026-11-13 |
| [#2873](https://github.com/ROCm/ATOM/pull/2873) | [Perf] Use finer gfx1250 index-score chunks for small decode... | @xytpai | open | 2026-10-31 | 2026-11-13 |
| [#3088](https://github.com/ROCm/ATOM/pull/3088) | [Docs] Add contributing guide, area contacts and review guid... | @zufayu | draft | 2026-11-07 | 2026-11-13 |
| [#2909](https://github.com/ROCm/ATOM/pull/2909) | feat(dsv41): carry the mHC residual in Mega-MHC's res_preshu... | @junhaha666 | draft | 2026-11-02 | 2026-11-13 |
| [#3258](https://github.com/ROCm/ATOM/pull/3258) | perf(kda): reuse Conv1D state and input registers for decode | @yanxuer-999 | draft | 2026-11-12 | 2026-11-12 |
| [#3251](https://github.com/ROCm/ATOM/pull/3251) | feat(minimax-m3): read DSpark taps from the next layer all-r... | @zhuyuhua-v | draft | 2026-11-12 | 2026-11-12 |
| [#2557](https://github.com/ROCm/ATOM/pull/2557) | fix(mla): plan persistent decode over the rows q/o have | @gbyu-amd | open | 2026-10-13 | 2026-11-12 |
| [#2947](https://github.com/ROCm/ATOM/pull/2947) | Qsa index scorer/stage2 | @demonsan | draft | 2026-11-03 | 2026-11-12 |
| [#2990](https://github.com/ROCm/ATOM/pull/2990) | [Kimi-K3] Video inputs with chunked prefill and bounded visi... | @IvanShan177 | open | 2026-11-04 | 2026-11-12 |
| [#2511](https://github.com/ROCm/ATOM/pull/2511) | feat(attention): add BLASST block skipping to the Triton pre... | @amd-sonsingh | open | 2026-10-10 | 2026-11-12 |
| [#3220](https://github.com/ROCm/ATOM/pull/3220) | feat(mla): packed FP4 KV cache (MXFP4 / NVFP4) for the gfx12... | @ppalanga | draft | 2026-11-11 | 2026-11-11 |
| [#3219](https://github.com/ROCm/ATOM/pull/3219) | fix(mla): pass the Triton decode only the sequences that own... | @ppalanga | draft | 2026-11-11 | 2026-11-11 |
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
| [#2976](https://github.com/ROCm/ATOM/pull/2976) | perf(kimi-k3): no k copy before the DFlash draft's context k... | @davzhuAMD | draft | 2026-11-04 | 2026-11-04 |
| [#2975](https://github.com/ROCm/ATOM/pull/2975) | perf(dspark): one-launch draft KV addressing (context slots ... | @davzhuAMD | draft | 2026-11-04 | 2026-11-04 |
| [#2968](https://github.com/ROCm/ATOM/pull/2968) | [DO NOT MERGE] [Qwen3.5][GDN] chunk_h paired TDM loads + chu... | @Boss2002n | draft | 2026-11-04 | 2026-11-04 |
| [#2967](https://github.com/ROCm/ATOM/pull/2967) | [DO NOT MERGE] [Qwen3.5][GDN] Gluon inverse/WY kernel for gf... | @Boss2002n | draft | 2026-11-04 | 2026-11-04 |
| [#2966](https://github.com/ROCm/ATOM/pull/2966) | [DO NOT MERGE] [Qwen3.5][GDN] Gates inside the KKT kernel (A... | @Boss2002n | draft | 2026-11-04 | 2026-11-04 |
| [#2963](https://github.com/ROCm/ATOM/pull/2963) | [GDN] Write the linear-attention output into the graph buffe... | @Boss2002n | draft | 2026-11-04 | 2026-11-04 |
| [#2899](https://github.com/ROCm/ATOM/pull/2899) | [MLA] Opt-in FP8 prefill attention on gfx1250: ASM or FlyDSL | @gbyu-amd | draft | 2026-11-02 | 2026-11-03 |
| [#1995](https://github.com/ROCm/ATOM/pull/1995) | [ATOM] add persistent path for DCP GLM5.2 | @zhuyuhua-v | open | 2026-08-24 | 2026-11-03 |
| [#2673](https://github.com/ROCm/ATOM/pull/2673) | feat(eplb): add step_peak placement policy | @HaonanWang98 | open | 2026-10-22 | 2026-11-03 |
| [#2887](https://github.com/ROCm/ATOM/pull/2887) | optimize dsv4 flash opt | @binding7012 | draft | 2026-11-01 | 2026-11-03 |
| [#2806](https://github.com/ROCm/ATOM/pull/2806) | [GDN] Fix the KV cache writes of the Gemma Q/K norm + RoPE p... | @Boss2002n | draft | 2026-10-29 | 2026-11-02 |
| [#2860](https://github.com/ROCm/ATOM/pull/2860) | feat(v41): replay the decoder graph on over-band prefills (o... | @carlushuang | draft | 2026-10-30 | 2026-11-02 |
| [#2744](https://github.com/ROCm/ATOM/pull/2744) | [MiniMax-M3.1] FP4 index cache and NVFP4 sparse KV cache | @zhuyuhua-v | open | 2026-10-27 | 2026-11-02 |
| [#2848](https://github.com/ROCm/ATOM/pull/2848) | feat(eplb): add DeepInfer hot expert selection | @JiaoliangYu | open | 2026-10-30 | 2026-11-02 |
| [#2858](https://github.com/ROCm/ATOM/pull/2858) | Fix standalone Inductor/Triton cache persistence across cont... | @xytpai | open | 2026-10-30 | 2026-11-02 |
| [#2881](https://github.com/ROCm/ATOM/pull/2881) | [gfx1250] GemmaRMSNorm: aiter Gluon fused_rmsnorm_add in pla... | @Boss2002n | draft | 2026-11-01 | 2026-11-01 |
| [#2880](https://github.com/ROCm/ATOM/pull/2880) | [gfx1250] Triton MoE over MegaMoE: SwiGLU clamp default 0.0 ... | @Boss2002n | draft | 2026-11-01 | 2026-11-01 |
| [#2563](https://github.com/ROCm/ATOM/pull/2563) | feat(eplb): decode expert swap | @JiaoliangYu | open | 2026-10-14 | 2026-10-31 |
| [#2826](https://github.com/ROCm/ATOM/pull/2826) | [gfx1250] Qwen3.5: o_proj / out_proj + all-reduce + RMSNorm ... | @Boss2002n | draft | 2026-10-29 | 2026-10-30 |
| [#2805](https://github.com/ROCm/ATOM/pull/2805) | [gfx1250] Qwen3.5: Q/K norm + MRoPE + KV cache write in one ... | @Boss2002n | draft | 2026-10-29 | 2026-10-30 |
| [#2793](https://github.com/ROCm/ATOM/pull/2793) | [Triton/Gluon] [GFX12] Add spec_decode flag To Unified Atten... | @k50112113 | draft | 2026-10-28 | 2026-10-30 |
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
| [#4862](https://github.com/ROCm/ATOM/pull/4862) | refactor(muse_spark): consolidate muse_spark package, ship m... | @yhl-amd | merged | 2026-12-27 | 2026-12-28 |
| [#4892](https://github.com/ROCm/ATOM/pull/4892) | ci: install the atom-mono wheel in the nightly image | @yifehuan | merged | 2026-12-28 | 2026-12-28 |
| [#4834](https://github.com/ROCm/ATOM/pull/4834) | tests: pass the Markov tables to poisoned_work in two TP tes... | @ganyi1996ppo | merged | 2026-12-25 | 2026-12-28 |
| [#4794](https://github.com/ROCm/ATOM/pull/4794) | Skip the unread dense work plan at sparse MTP verify | @ZhiweiYan-96 | merged | 2026-12-24 | 2026-12-28 |
| [#4617](https://github.com/ROCm/ATOM/pull/4617) | fix(mesh): /engine_metrics keeps the engines' metric names a... | @wanzhenchn | merged | 2026-12-18 | 2026-12-28 |
| [#4651](https://github.com/ROCm/ATOM/pull/4651) | [Perf] Decode pre-tokenized OpenAI prompts with msgspec | @ZhangLirong-amd | merged | 2026-12-19 | 2026-12-28 |
| [#4833](https://github.com/ROCm/ATOM/pull/4833) | fix(api): hold Kimi-K3 tool calls to their schemas on Messag... | @junyyang-amd | merged | 2026-12-25 | 2026-12-28 |
| [#4877](https://github.com/ROCm/ATOM/pull/4877) | [gfx1250] Fix the MXFP4 IOD placement test for AITER #9769 | @liyjiang | merged | 2026-12-28 | 2026-12-28 |
| [#4876](https://github.com/ROCm/ATOM/pull/4876) | Fix NaNs in MiniMax M3 Triton sparse attention on masked and... | @jiayyu | merged | 2026-12-28 | 2026-12-28 |
| [#4843](https://github.com/ROCm/ATOM/pull/4843) | umbp: a waiting request reserves the KV it needs before it r... | @Jasen2201 | merged | 2026-12-25 | 2026-12-28 |
| [#4840](https://github.com/ROCm/ATOM/pull/4840) | umbp: pool bookkeeping under the forward, and asks that only... | @Jasen2201 | merged | 2026-12-25 | 2026-12-28 |
| [#4682](https://github.com/ROCm/ATOM/pull/4682) | umbp: draft window over the UMBP pool, #4616 reservations an... | @zejunchen-zejun | merged | 2026-12-21 | 2026-12-28 |
| [#4047](https://github.com/ROCm/ATOM/pull/4047) | feat(pd): MoRIIO P/D KV over the UALoE fabric and DeepSeek-V... | @JiaoliangYu | merged | 2026-12-01 | 2026-12-28 |
| [#4756](https://github.com/ROCm/ATOM/pull/4756) | fix(runtime): restore GTT-backed GPU worker host memory on R... | @yifehuan | merged | 2026-12-23 | 2026-12-28 |
| [#4856](https://github.com/ROCm/ATOM/pull/4856) | [gfx1250] DSV4.1 single-launch step: fix c16 poll timeout af... | @yifehuan | merged | 2026-12-26 | 2026-12-28 |
| [#4875](https://github.com/ROCm/ATOM/pull/4875) | perf(v41): settle verify steps in place, read Engram rows in... | @valarLip | merged | 2026-12-28 | 2026-12-28 |
| [#4882](https://github.com/ROCm/ATOM/pull/4882) | ci(nightly-deadline): do not fail when no scheduled MI355 ru... | @zufayu | merged | 2026-12-28 | 2026-12-28 |
| [#4778](https://github.com/ROCm/ATOM/pull/4778) | [Offload] In-process KV offload loads wait for the forwards ... | @yitingw1 | merged | 2026-12-24 | 2026-12-28 |
| [#4851](https://github.com/ROCm/ATOM/pull/4851) | LMCache MP: hand LMCache the request's token array, not a li... | @yitingw1 | merged | 2026-12-26 | 2026-12-28 |
| [#4858](https://github.com/ROCm/ATOM/pull/4858) | [455-CI] tools: judge DeepSeek R1 by its speed over every ge... | @qichu-yun | merged | 2026-12-26 | 2026-12-28 |
| [#4873](https://github.com/ROCm/ATOM/pull/4873) | [455-CI] recipe: DeepSeek-V4.1-Flash bench samples with its ... | @qichu-yun | merged | 2026-12-27 | 2026-12-28 |
| [#4857](https://github.com/ROCm/ATOM/pull/4857) | [455-CI] tools: report links use '/' on Windows; GSM8K headi... | @qichu-yun | merged | 2026-12-26 | 2026-12-28 |
| [#4733](https://github.com/ROCm/ATOM/pull/4733) | [qwen4_exp] Fuse the QSA decode prologues into one launch ea... | @ZhangLirong-amd | merged | 2026-12-22 | 2026-12-28 |
| [#4854](https://github.com/ROCm/ATOM/pull/4854) | [455-CI] 2026-12-26 session (MLPerf Endpoint + 8K/1K): 8/8 p... | @qichu-yun | merged | 2026-12-26 | 2026-12-27 |
| [#4855](https://github.com/ROCm/ATOM/pull/4855) | feat(muse_mono): add prebuilt gfx950 mono decode StepOverrid... | @yhl-amd | merged | 2026-12-26 | 2026-12-27 |
| [#4804](https://github.com/ROCm/ATOM/pull/4804) | fix(plugin): do not hand vLLM's KV connector name to ATOM's ... | @yitingw1 | merged | 2026-12-25 | 2026-12-26 |
| [#4836](https://github.com/ROCm/ATOM/pull/4836) | fix(region_graph): pause GC while a graph is recorded | @MeiFei-May | merged | 2026-12-25 | 2026-12-26 |
| [#4470](https://github.com/ROCm/ATOM/pull/4470) | [atomrl] Support large Megatron models with pipeline weight ... | @xysheng-AMD | merged | 2026-12-14 | 2026-12-26 |
| [#4845](https://github.com/ROCm/ATOM/pull/4845) | LM head: the wide kernel in two halves at 193-384 rows (opt-... | @Jasen2201 | merged | 2026-12-25 | 2026-12-25 |
| [#4588](https://github.com/ROCm/ATOM/pull/4588) | gfx1250: match gfx1250-strict through aiter's family predica... | @JiaoliangYu | merged | 2026-12-17 | 2026-12-25 |
| [#4844](https://github.com/ROCm/ATOM/pull/4844) | scheduler: log a preemption | @Jasen2201 | merged | 2026-12-25 | 2026-12-25 |
| [#4830](https://github.com/ROCm/ATOM/pull/4830) | [qwen38 mono] Follow-up to #4708: GateMode for the gate/up l... | @ZhangLirong-amd | merged | 2026-12-25 | 2026-12-25 |
| [#4838](https://github.com/ROCm/ATOM/pull/4838) | Clear inherited rocprofiler-register env before spawning wor... | @ZhangLirong-amd | merged | 2026-12-25 | 2026-12-25 |
| [#4772](https://github.com/ROCm/ATOM/pull/4772) | [Perf][Spec] Lossless race: fuse the race sampling into the ... | @ZhangLirong-amd | merged | 2026-12-23 | 2026-12-25 |
| [#4432](https://github.com/ROCm/ATOM/pull/4432) | Session affinity: credit a later turn only the history it re... | @yitingw1 | merged | 2026-12-11 | 2026-12-25 |
| [#4551](https://github.com/ROCm/ATOM/pull/4551) | [atomrl] Sync DeepSeek-V4 FP8 checkpoint-format weights over... | @ZhuoBohang-AMD | merged | 2026-12-16 | 2026-12-25 |
| [#4796](https://github.com/ROCm/ATOM/pull/4796) | feat(m3.1): lossless DSpark sampling with block verification | @ganyi1996ppo | merged | 2026-12-24 | 2026-12-25 |
| [#4841](https://github.com/ROCm/ATOM/pull/4841) | Install LMCache ROCm runtime dependencies in nightly images | @zufayu | merged | 2026-12-25 | 2026-12-25 |
| [#4488](https://github.com/ROCm/ATOM/pull/4488) | [atomrl] Update the release image's dependencies and harden ... | @xysheng-AMD | merged | 2026-12-14 | 2026-12-25 |
| [#4752](https://github.com/ROCm/ATOM/pull/4752) | perf(offload): use pinned host lanes and async copy for Moon... | @yhl-amd | merged | 2026-12-23 | 2026-12-25 |
| [#4839](https://github.com/ROCm/ATOM/pull/4839) | P/D prefill: reply at launch, prompts end in one pass, pushe... | @Jasen2201 | merged | 2026-12-25 | 2026-12-25 |
| [#4623](https://github.com/ROCm/ATOM/pull/4623) | perf(spec): gfx1250 async copies and whole-row stores in mar... | @junhaha666 | merged | 2026-12-18 | 2026-12-25 |
| [#4786](https://github.com/ROCm/ATOM/pull/4786) | fix(api): a chat template's refusal is a 400, not a 500 | @yitingw1 | merged | 2026-12-24 | 2026-12-25 |
| [#4832](https://github.com/ROCm/ATOM/pull/4832) | [Fix][Test] qwen4_exp MTP prefill last-rows UT: bind caches ... | @ZhangLirong-amd | merged | 2026-12-25 | 2026-12-25 |
| [#4777](https://github.com/ROCm/ATOM/pull/4777) | fix(qsa): bound MFMA scorer tail page-table loads | @Gongen-Ali | merged | 2026-12-24 | 2026-12-25 |
| [#4708](https://github.com/ROCm/ATOM/pull/4708) | [qwen38 mono] Read ATOM's MXFP4 experts in place instead of ... | @ZhangLirong-amd | merged | 2026-12-21 | 2026-12-25 |
| [#4800](https://github.com/ROCm/ATOM/pull/4800) | Fix LMCache wheel imports in nightly Docker builds | @zufayu | merged | 2026-12-25 | 2026-12-25 |
| [#4394](https://github.com/ROCm/ATOM/pull/4394) | feat(kv): UMBP L1 + DRAM 1/2 — a rank reports the DRAM store... | @wanzhenchn | merged | 2026-12-10 | 2026-12-25 |
| [#4735](https://github.com/ROCm/ATOM/pull/4735) | perf(qwen4_exp): MTP draft prefill computes only the rows it... | @ZhangLirong-amd | merged | 2026-12-22 | 2026-12-25 |
| [#4726](https://github.com/ROCm/ATOM/pull/4726) | [qwen4_exp] Keep a window of raw index keys a page in the QS... | @ZhangLirong-amd | merged | 2026-12-22 | 2026-12-25 |
| [#3896](https://github.com/ROCm/ATOM/pull/3896) | Kimi-K3.1 KDA prefill: paged FlashKDA state, aiter tile conv... | @whx-sjtu | merged | 2026-11-26 | 2026-12-25 |
| [#4798](https://github.com/ROCm/ATOM/pull/4798) | perf(spec): DeepSeek-V4.1 mono LM head verifies lossless DSp... | @valarLip | merged | 2026-12-24 | 2026-12-25 |
| [#4215](https://github.com/ROCm/ATOM/pull/4215) | feat(mesh): the keys vLLM's Mooncake Store connector gives a... | @wanzhenchn | merged | 2026-12-04 | 2026-12-25 |
| [#4578](https://github.com/ROCm/ATOM/pull/4578) | [PD] P/D prefill and decode admission and DSpark draft ring ... | @ganyi1996ppo | merged | 2026-12-17 | 2026-12-24 |
| [#4743](https://github.com/ROCm/ATOM/pull/4743) | [SGLang] Qwen4Exp: compute logits with ParallelLMHead.local_... | @ZLkanyo009 | merged | 2026-12-22 | 2026-12-24 |
| [#4605](https://github.com/ROCm/ATOM/pull/4605) | [atomrl] Sync FP8 checkpoint-format weights into a DeepSeek-... | @ZhuoBohang-AMD | merged | 2026-12-17 | 2026-12-24 |
| [#4536](https://github.com/ROCm/ATOM/pull/4536) | feat(eplb): add MoRIIO (fabric/rdma) & MoRI CCO symm_mem com... | @JiaoliangYu | merged | 2026-12-16 | 2026-12-24 |
| [#4789](https://github.com/ROCm/ATOM/pull/4789) | Integrate validated Store support and destination-ready GET ... | @Jasen2201 | merged | 2026-12-24 | 2026-12-24 |
| [#4776](https://github.com/ROCm/ATOM/pull/4776) | [SGL ATOM] Pause GC while SGLang records a CUDA graph | @ZLkanyo009 | merged | 2026-12-24 | 2026-12-24 |
| [#4524](https://github.com/ROCm/ATOM/pull/4524) | fix(api): n > 1 and multimodal answers report the cached tok... | @wanzhenchn | merged | 2026-12-15 | 2026-12-24 |
| [#4753](https://github.com/ROCm/ATOM/pull/4753) | feat(muse): add SWA hybrid KV pool, offload plumbing, admiss... | @yhl-amd | merged | 2026-12-23 | 2026-12-24 |
| [#4723](https://github.com/ROCm/ATOM/pull/4723) | perf(gdn): compute the GDN gates in the conv launch on a Rep... | @ZhangLirong-amd | merged | 2026-12-22 | 2026-12-24 |
| [#4754](https://github.com/ROCm/ATOM/pull/4754) | feat(muse): add Muse Spark model core with FlyDSL attention,... | @yhl-amd | merged | 2026-12-23 | 2026-12-24 |
| [#4755](https://github.com/ROCm/ATOM/pull/4755) | feat(muse): add DFlash2 speculative decoding with fused conv... | @yhl-amd | merged | 2026-12-23 | 2026-12-24 |
| [#4720](https://github.com/ROCm/ATOM/pull/4720) | [atomrl] GRPOPerf docs: give AtomRL's own MI355X figures onl... | @xysheng-AMD | merged | 2026-12-22 | 2026-12-24 |
| [#4706](https://github.com/ROCm/ATOM/pull/4706) | perf(qwen4_exp): serve Qwen3.8 with a BF16 GDN state (mm ver... | @ZhangLirong-amd | merged | 2026-12-21 | 2026-12-24 |
| [#4771](https://github.com/ROCm/ATOM/pull/4771) | [kv_transfer] lmcache_mp: support client_chunk_hashes and bu... | @yhl-amd | merged | 2026-12-23 | 2026-12-23 |
| [#4758](https://github.com/ROCm/ATOM/pull/4758) | ROCm 10.3 follow-ups: image ROCPROFILER default, pp_ipc coun... | @zufayu | merged | 2026-12-23 | 2026-12-23 |
| [#4622](https://github.com/ROCm/ATOM/pull/4622) | [gfx1250] DSV4.1 decode (TP4, TP8 c1): single-launch step as... | @yifehuan | merged | 2026-12-18 | 2026-12-23 |
| [#4498](https://github.com/ROCm/ATOM/pull/4498) | aiter_mla: split the FP4 prefill indexer's rows over TP | @ZhiweiYan-96 | merged | 2026-12-15 | 2026-12-23 |
| [#4391](https://github.com/ROCm/ATOM/pull/4391) | [GDN] Opt-in aiter FlyDSL prefill front for SGLang eager bat... | @ZLkanyo009 | merged | 2026-12-10 | 2026-12-23 |
| [#4580](https://github.com/ROCm/ATOM/pull/4580) | KVV: Kimi-K3 OpenAI front-end fixes (structured output, tool... | @whx-sjtu | merged | 2026-12-17 | 2026-12-23 |
| [#4664](https://github.com/ROCm/ATOM/pull/4664) | [Perf][Spec] Lossless draft by an exponential race, no top-n... | @ZhangLirong-amd | merged | 2026-12-19 | 2026-12-23 |
| [#4707](https://github.com/ROCm/ATOM/pull/4707) | [Qwen3.8] tools: serve the official FP8 PLE n-gram table wit... | @ZhangLirong-amd | merged | 2026-12-21 | 2026-12-23 |
| [#4370](https://github.com/ROCm/ATOM/pull/4370) | feat(mesh): the gRPC routers tell a policy of the request th... | @wanzhenchn | merged | 2026-12-09 | 2026-12-23 |
| [#3888](https://github.com/ROCm/ATOM/pull/3888) | [SGL ATOM] Upgrade SGLang to 0.5.23 | @zhangxinyuanliuhengyu | merged | 2026-11-26 | 2026-12-23 |
| [#4593](https://github.com/ROCm/ATOM/pull/4593) | [atomrl] Fix DSV4 rollout sleep/wake and packed H2D launches | @ZhuoBohang-AMD | merged | 2026-12-17 | 2026-12-23 |

## mori (Active Development)
Repo: `ROCm/mori` | Last collected: 2026-12-28T18:17:20Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#1191](https://github.com/ROCm/mori/pull/1191) | feat(io/xgmi): strided batch reads as 2D copy batches | @sudhu2k | open | 2026-12-09 | 2026-12-28 |
| [#966](https://github.com/ROCm/mori/pull/966) | feat(ep): GPU-free dispatch/combine simulation with config-d... | @TianDi101 | open | 2026-11-10 | 2026-12-28 |
| [#1313](https://github.com/ROCm/mori/pull/1313) | feat(io): fence same-node XGMI peers so their KV buffers can... | @tjtanaa | open | 2026-12-27 | 2026-12-28 |
| [#1321](https://github.com/ROCm/mori/pull/1321) | feat(fused): kernel-initiated async SDMA EPLB and in-kernel ... | @kawhil-amd | draft | 2026-12-28 | 2026-12-28 |
| [#1322](https://github.com/ROCm/mori/pull/1322) | feat(tools): agent-native mori check, record and setup, and ... | @QizhouZhang97 | open | 2026-12-28 | 2026-12-28 |
| [#1323](https://github.com/ROCm/mori/pull/1323) | perf(umbp): write an SSD record's whole blocks straight from... | @haoshan98 | open | 2026-12-28 | 2026-12-28 |
| [#1325](https://github.com/ROCm/mori/pull/1325) | feat(umbp): let ranged reads take their pointers, sizes and ... | @kliuae | open | 2026-12-28 | 2026-12-28 |
| [#1315](https://github.com/ROCm/mori/pull/1315) | fix(EPv2): stale data after the FlyDSL intranode dispatch on... | @AMD-yanfeiwang | open | 2026-12-27 | 2026-12-28 |
| [#1310](https://github.com/ROCm/mori/pull/1310) | feat(umbp): split tier transition delay by stage | @Flink-ddd | open | 2026-12-25 | 2026-12-28 |
| [#1324](https://github.com/ROCm/mori/pull/1324) | perf(umbp): the standalone server copies over the fabric on ... | @isytwu | draft | 2026-12-28 | 2026-12-28 |
| [#1314](https://github.com/ROCm/mori/pull/1314) | fix(umbp): engines keep running when the master or the stand... | @isytwu | draft | 2026-12-27 | 2026-12-28 |
| [#1318](https://github.com/ROCm/mori/pull/1318) | feat(umbp): a read asks the L1 master where a block is | @isytwu | draft | 2026-12-27 | 2026-12-28 |
| [#1311](https://github.com/ROCm/mori/pull/1311) | feat(ops): UlyssesA2AOp, the all-to-alls around Ulysses atte... | @AMD-yanfeiwang | open | 2026-12-25 | 2026-12-28 |
| [#1142](https://github.com/ROCm/mori/pull/1142) | perf(umbp): batch promotions with deep-queue reads, parallel... | @Duyi-Wang | open | 2026-12-02 | 2026-12-28 |
| [#1143](https://github.com/ROCm/mori/pull/1143) | perf(umbp): asynchronous BatchPrefetch with a read-aware bud... | @Duyi-Wang | open | 2026-12-02 | 2026-12-28 |
| [#1301](https://github.com/ROCm/mori/pull/1301) | feat(io): XGMI transfers can run on the SDMA engines, posted... | @jhchouuu | open | 2026-12-24 | 2026-12-28 |
| [#1217](https://github.com/ROCm/mori/pull/1217) | feat(umbp): lock each SSD directory | @Hoipang | open | 2026-12-14 | 2026-12-28 |
| [#1319](https://github.com/ROCm/mori/pull/1319) | feat(umbp): add a replayable KV traffic dashboard with nativ... | @TianDi101 | open | 2026-12-28 | 2026-12-28 |
| [#1320](https://github.com/ROCm/mori/pull/1320) | feat(umbp-l1): transfer KV writeback ownership to decode aft... | @TianDi101 | draft | 2026-12-28 | 2026-12-28 |
| [#1144](https://github.com/ROCm/mori/pull/1144) | docs(umbp): RFC for SSD tier recovery across a process resta... | @Hoipang | open | 2026-12-02 | 2026-12-28 |
| [#1220](https://github.com/ROCm/mori/pull/1220) | fix(umbp): let the master take a full sync in several heartb... | @ZeXi0308 | open | 2026-12-14 | 2026-12-28 |
| [#1300](https://github.com/ROCm/mori/pull/1300) | feat(EPv2/gfx1250): pair combine returns a TP pair's rows to... | @EricKing626 | open | 2026-12-24 | 2026-12-28 |
| [#1317](https://github.com/ROCm/mori/pull/1317) | fix(umbp-l1): load and remove waits for a copy that has land... | @isytwu | open | 2026-12-27 | 2026-12-28 |
| [#1316](https://github.com/ROCm/mori/pull/1316) | perf(umbp): keep up with full stores under the L1 master | @isytwu | draft | 2026-12-27 | 2026-12-27 |
| [#1287](https://github.com/ROCm/mori/pull/1287) | feat(umbp): a directory of the L1 pools in the master (UMBP_... | @isytwu | open | 2026-12-22 | 2026-12-27 |
| [#1206](https://github.com/ROCm/mori/pull/1206) | Umbp/integrity checksum | @amirakb89 | open | 2026-12-13 | 2026-12-27 |
| [#1193](https://github.com/ROCm/mori/pull/1193) | feat(umbp-l1): UMBP_L1_DRAM_WRITE=off for pools that never w... | @TianDi101 | open | 2026-12-09 | 2026-12-26 |
| [#1307](https://github.com/ROCm/mori/pull/1307) | feat(umbp): give reused SSD keys a bounded eviction preferen... | @TianDi101 | open | 2026-12-25 | 2026-12-26 |
| [#1305](https://github.com/ROCm/mori/pull/1305) | feat(umbp): take the DRAM pool from hipHostMalloc where huge... | @isytwu | draft | 2026-12-24 | 2026-12-24 |
| [#1306](https://github.com/ROCm/mori/pull/1306) | test(umbp): order the memset before the copy in HostRegistra... | @isytwu | draft | 2026-12-24 | 2026-12-24 |
| [#1304](https://github.com/ROCm/mori/pull/1304) | perf(umbp): objects of one tensor per layer take the SDMA ba... | @isytwu | draft | 2026-12-24 | 2026-12-24 |
| [#1295](https://github.com/ROCm/mori/pull/1295) | perf(cco): gfx950 ptpc tile for the fused ops' Triton GEMMs | @yangyuhuiling | open | 2026-12-23 | 2026-12-24 |
| [#1187](https://github.com/ROCm/mori/pull/1187) | UMBP: add HiSparse refill, sealed KV and ROCm graph windows | @ChongHu1123 | open | 2026-12-09 | 2026-12-24 |
| [#1190](https://github.com/ROCm/mori/pull/1190) | feat(ep/v2): KIWI as an EPv2 internode kernel family (#935 s... | @charlifu | draft | 2026-12-09 | 2026-12-24 |
| [#1175](https://github.com/ROCm/mori/pull/1175) | fix(umbp): measure transfer time from Submit, not Wait | @Flink-ddd | open | 2026-12-07 | 2026-12-24 |
| [#1260](https://github.com/ROCm/mori/pull/1260) | feat(umbp_tuning): the settings document tells a weight's lo... | @lixiufei-leo | open | 2026-12-18 | 2026-12-24 |
| [#1134](https://github.com/ROCm/mori/pull/1134) | feat(ep): peer-wait timeout, fault mask and recovery for the... | @Rohan138 | open | 2026-12-01 | 2026-12-23 |
| [#1184](https://github.com/ROCm/mori/pull/1184) | fix(ep/v2): launch the FlyDSL intranode kernels through Pinn... | @Rohan138 | open | 2026-12-08 | 2026-12-23 |
| [#911](https://github.com/ROCm/mori/pull/911) | feat(ras): host NIC inventory, topology, and labels in the i... | @i-chaochen | open | 2026-11-04 | 2026-12-23 |
| [#1297](https://github.com/ROCm/mori/pull/1297) | perf(umbp): skip the gap between range clusters in SSD range... | @amd-weisun | draft | 2026-12-23 | 2026-12-23 |
| [#1216](https://github.com/ROCm/mori/pull/1216) | fix(umbp): CRC fixes in the SSD tier | @Hoipang | open | 2026-12-14 | 2026-12-23 |
| [#1234](https://github.com/ROCm/mori/pull/1234) | feat(umbp): read-only admin HTTP API and mori umbp CLI | @amd-weisun | open | 2026-12-15 | 2026-12-22 |
| [#816](https://github.com/ROCm/mori/pull/816) | Draft collectives develop | @pemeliya | draft | 2026-10-20 | 2026-12-22 |
| [#1194](https://github.com/ROCm/mori/pull/1194) | feat(umbp-l1): refresh a deduplicated write and recheck a st... | @TianDi101 | open | 2026-12-09 | 2026-12-22 |
| [#1275](https://github.com/ROCm/mori/pull/1275) | fix(umbp): R1 short grant + R6 HBM→DRAM async copy | @TianDi101 | draft | 2026-12-20 | 2026-12-22 |
| [#797](https://github.com/ROCm/mori/pull/797) | Fall back to scoped 64-bit atomics when b128 global builtins... | @aokblast | open | 2026-10-18 | 2026-12-21 |
| [#1235](https://github.com/ROCm/mori/pull/1235) | feat(umbp): master/server container images, CI smoke test an... | @amd-weisun | open | 2026-12-15 | 2026-12-21 |
| [#1246](https://github.com/ROCm/mori/pull/1246) | fix(umbp): let the standalone server's Flush run alongside r... | @kliuae | open | 2026-12-16 | 2026-12-17 |
| [#1172](https://github.com/ROCm/mori/pull/1172) | feat(ep/v1): zero-copy combine for InterNodeV1 and InterNode... | @amirakb89 | open | 2026-12-04 | 2026-12-16 |
| [#1236](https://github.com/ROCm/mori/pull/1236) | Introduce rbe builder | @alekstheod | draft | 2026-12-15 | 2026-12-16 |
| [#1176](https://github.com/ROCm/mori/pull/1176) | feat(umbp): eager DRAM->SSD write-through, instant clean rec... | @benenzhu | open | 2026-12-07 | 2026-12-16 |
| [#1116](https://github.com/ROCm/mori/pull/1116) | fix(umbp): say why an SSD write failed, and keep the SSD tie... | @ChengYM5685 | draft | 2026-11-30 | 2026-12-16 |
| [#1240](https://github.com/ROCm/mori/pull/1240) | feat(integrations): SGLang plugin for MiniMax-H3's attention... | @yangyuhuiling | draft | 2026-12-16 | 2026-12-16 |
| [#1243](https://github.com/ROCm/mori/pull/1243) | ops/ep v2 1250x: sync block before advancing cross-device ba... | @EricKing626 | open | 2026-12-16 | 2026-12-16 |
| [#1238](https://github.com/ROCm/mori/pull/1238) | feat(fused): MegaMoeOp decode options: direct SDMA dispatch,... | @kawhil-amd | draft | 2026-12-16 | 2026-12-16 |
| [#1185](https://github.com/ROCm/mori/pull/1185) | Add fixed per-deployment DRAM budgets to standalone UMBP | @maralbahari | open | 2026-12-09 | 2026-12-16 |
| [#1233](https://github.com/ROCm/mori/pull/1233) | feat(umbp): PoolReplay, the pool's own code as a replay mode... | @TianDi101 | draft | 2026-12-15 | 2026-12-15 |
| [#1232](https://github.com/ROCm/mori/pull/1232) | feat(umbp): pool rules through the master: one table for a c... | @TianDi101 | draft | 2026-12-15 | 2026-12-15 |
| [#1164](https://github.com/ROCm/mori/pull/1164) | feat(umbp): add single-owner branch soft retention | @ChongHu1123 | open | 2026-12-04 | 2026-12-15 |
| [#1227](https://github.com/ROCm/mori/pull/1227) | ci(claude-review): a review cut short is a failed job, not a... | @TianDi101 | draft | 2026-12-15 | 2026-12-15 |
| [#1152](https://github.com/ROCm/mori/pull/1152) | feat(m2n): add the M2N resharding planner (RFC #952, P1) | @i-chaochen | open | 2026-12-02 | 2026-12-15 |
| [#842](https://github.com/ROCm/mori/pull/842) | fix(umbp): master routes a repeat put of an in-flight key to... | @TianDi101 | open | 2026-10-26 | 2026-12-14 |
| [#1109](https://github.com/ROCm/mori/pull/1109) |  feat(metrics): IO / EP traffic metrics with Prometheus expo... | @QizhouZhang97 | open | 2026-11-27 | 2026-12-11 |
| [#997](https://github.com/ROCm/mori/pull/997) | feat(sdma): plan gfx942/gfx950 SDMA engines per link and ski... | @jhchouuu | open | 2026-11-13 | 2026-12-10 |
| [#1173](https://github.com/ROCm/mori/pull/1173) | perf(umbp): relay the SDMA batch copy over other GPUs' copy ... | @kawhil-amd | draft | 2026-12-06 | 2026-12-10 |
| [#1186](https://github.com/ROCm/mori/pull/1186) | fix(umbp): map a standalone client's GPU to the server's ord... | @ChengYM5685 | draft | 2026-12-09 | 2026-12-09 |
| [#1161](https://github.com/ROCm/mori/pull/1161) | feat(m2n): executor within and across nodes, and the torch f... | @yangyuhuiling | draft | 2026-12-03 | 2026-12-09 |
| [#1166](https://github.com/ROCm/mori/pull/1166) | perf(umbp): route HbmCopyEngine copies by a table measured w... | @isytwu | open | 2026-12-04 | 2026-12-08 |
| [#1181](https://github.com/ROCm/mori/pull/1181) | feat(opt): one process topology, group views agreed at M2N a... | @i-chaochen | draft | 2026-12-08 | 2026-12-08 |
| [#1180](https://github.com/ROCm/mori/pull/1180) | feat(opt): libmori_opt boundaries, M2N region maps and the s... | @i-chaochen | draft | 2026-12-08 | 2026-12-08 |
| [#850](https://github.com/ROCm/mori/pull/850) | [UMBP] Add async prefetch requests for Router integration | @wuyl1 | open | 2026-10-27 | 2026-12-07 |
| [#1136](https://github.com/ROCm/mori/pull/1136) | feat(umbp): opt-in madvise THP for prefaulted anonymous host... | @seungrokj | open | 2026-12-02 | 2026-12-04 |
| [#1033](https://github.com/ROCm/mori/pull/1033) | feat(cco): per-comm config with cpuAffinity and an lsaOnly g... | @jhchouuu | draft | 2026-11-17 | 2026-12-04 |
| [#1035](https://github.com/ROCm/mori/pull/1035) | feat(allocator): contract-complete torch.symm_mem backend, d... | @jhchouuu | draft | 2026-11-17 | 2026-12-04 |
| [#1034](https://github.com/ROCm/mori/pull/1034) | feat(cco): versioned host C ABI (cco_c.h 1.1) and libmori_cc... | @jhchouuu | draft | 2026-11-17 | 2026-12-04 |
| [#1056](https://github.com/ROCm/mori/pull/1056) | docs(umbp): RFC for agent context retention | @GL-AMD | draft | 2026-11-20 | 2026-12-04 |
| [#1129](https://github.com/ROCm/mori/pull/1129) | docs(umbp): RFC for KV cache retention (P1-1) | @ChongHu1123 | open | 2026-12-01 | 2026-12-04 |
| [#1132](https://github.com/ROCm/mori/pull/1132) | feat(umbp): a lookup leases keys held by other nodes, and in... | @isytwu | open | 2026-12-01 | 2026-12-03 |
| [#1162](https://github.com/ROCm/mori/pull/1162) | ci: /ci-rerun falls back to a re-run when the merge would re... | @jhchouuu | open | 2026-12-03 | 2026-12-03 |
| [#1153](https://github.com/ROCm/mori/pull/1153) | test(cco): add the M2N P0 substrate test over LSA, SDMA and ... | @i-chaochen | draft | 2026-12-02 | 2026-12-02 |
| [#1140](https://github.com/ROCm/mori/pull/1140) | feat(umbp): restore ranges to multiple GPU destinations [3/N... | @BadrBasowid | draft | 2026-12-02 | 2026-12-02 |
| [#1093](https://github.com/ROCm/mori/pull/1093) | perf(umbp): enable fused paged gather for striped restores [... | @BadrBasowid | draft | 2026-11-25 | 2026-12-02 |
| [#1127](https://github.com/ROCm/mori/pull/1127) | feat(umbp): BatchRemove drops copies under a master too | @isytwu | open | 2026-12-01 | 2026-12-01 |
| [#1083](https://github.com/ROCm/mori/pull/1083) | perf(cco): write SDMA packets back to back, without NOP padd... | @dsidler | open | 2026-11-24 | 2026-12-01 |
| [#1110](https://github.com/ROCm/mori/pull/1110) | fix(umbp): a lookup changes nothing; a client touches what i... | @isytwu | draft | 2026-11-27 | 2026-12-01 |
| [#1112](https://github.com/ROCm/mori/pull/1112) | feat(umbp/l1): one copy - a load takes the store's copy with... | @TianDi101 | draft | 2026-11-29 | 2026-12-01 |
| [#1004](https://github.com/ROCm/mori/pull/1004) | feat(ep/v2): internode dispatch can write aiter's moe_sortin... | @jhchouuu | open | 2026-11-13 | 2026-11-30 |
| [#1069](https://github.com/ROCm/mori/pull/1069) | perf(fused): SDMA MoE stage1 gemm tile-loop changes behind -... | @kawhil-amd | draft | 2026-11-22 | 2026-11-27 |
| [#1096](https://github.com/ROCm/mori/pull/1096) | perf(umbp): borrow NumPy descriptors for ranged restores | @BadrBasowid | draft | 2026-11-25 | 2026-11-25 |
| [#1088](https://github.com/ROCm/mori/pull/1088) | feat(umbp/l1): carry the per-step pool calls in shared memor... | @TianDi101 | open | 2026-11-24 | 2026-11-25 |
| [#1091](https://github.com/ROCm/mori/pull/1091) | perf(umbp): a remote reader's report makes its DRAM/HBM key ... | @TianDi101 | open | 2026-11-25 | 2026-11-25 |
| [#1054](https://github.com/ROCm/mori/pull/1054) | perf(gemm-ar): stage the fp8-scatter epilogue in LDS and wid... | @kawhil-amd | open | 2026-11-19 | 2026-11-25 |
| [#1038](https://github.com/ROCm/mori/pull/1038) | fix(jit): add rocm_sysdeps include dir so hipcc finds libdrm... | @IzacharyI | open | 2026-11-18 | 2026-11-24 |
| [#1081](https://github.com/ROCm/mori/pull/1081) | Ci/radeon r9700 io dispatch | @amirakb89 | open | 2026-11-23 | 2026-11-23 |
| [#1080](https://github.com/ROCm/mori/pull/1080) | Fix/io xgmi python test stream race | @amirakb89 | open | 2026-11-23 | 2026-11-23 |
| [#1079](https://github.com/ROCm/mori/pull/1079) | [Bugfix][UMBP] Reclaim registrations of exited standalone wo... | @YukioZzz | draft | 2026-11-23 | 2026-11-23 |
| [#1077](https://github.com/ROCm/mori/pull/1077) | [Bugfix][UMBP] Keep standalone client IDs unique across PID ... | @YukioZzz | draft | 2026-11-23 | 2026-11-23 |
| [#1072](https://github.com/ROCm/mori/pull/1072) | ci: i132ghgate-mori bounded runner gate (auto-close) | @lijinhan21 | open | 2026-11-22 | 2026-11-22 |
| [#1071](https://github.com/ROCm/mori/pull/1071) | fix(umbp): ack resent delta bundles without requesting a ful... | @ZeXi0308 | open | 2026-11-22 | 2026-11-22 |
| [#1058](https://github.com/ROCm/mori/pull/1058) | docs(umbp): RFC for role-independent KV lifetime and handoff | @GL-AMD | draft | 2026-11-20 | 2026-11-20 |
| [#1057](https://github.com/ROCm/mori/pull/1057) | docs(umbp): RFC for KV readiness estimates and routing | @GL-AMD | draft | 2026-11-20 | 2026-11-20 |
| [#1023](https://github.com/ROCm/mori/pull/1023) | feat(umbp): server-side group eviction for umbp_store (LinkG... | @TianDi101 | open | 2026-11-17 | 2026-11-19 |
| [#846](https://github.com/ROCm/mori/pull/846) | feat(io): add version/mode/layout compatibility check to han... | @kudomcho | open | 2026-10-26 | 2026-11-18 |
| [#1037](https://github.com/ROCm/mori/pull/1037) | Fix/io deregister tears down peer | @amirakb89 | open | 2026-11-18 | 2026-11-18 |
| [#1031](https://github.com/ROCm/mori/pull/1031) | docs(skills): add umbp-tuning, a framework for analyzing and... | @TianDi101 | open | 2026-11-17 | 2026-11-17 |
| [#1026](https://github.com/ROCm/mori/pull/1026) | fix(umbp): a remote read that outlives the peer's read lease... | @TianDi101 | draft | 2026-11-17 | 2026-11-17 |
| [#891](https://github.com/ROCm/mori/pull/891) | [DSV4.1] Vectorize the top-6 fp4_blockwise intranode combine... | @heachary | open | 2026-11-02 | 2026-11-16 |
| [#1005](https://github.com/ROCm/mori/pull/1005) | feat(io,umbp): serve RDMA reads as owner-side writes on NICs... | @TianDi101 | open | 2026-11-14 | 2026-11-14 |
| [#941](https://github.com/ROCm/mori/pull/941) | fix(umbp): re-register standalone memory after the server re... | @charxwu | open | 2026-11-09 | 2026-11-12 |
| [#986](https://github.com/ROCm/mori/pull/986) | feat(umbp): add low-priority gather copies | @BadrBasowid | draft | 2026-11-11 | 2026-11-11 |
| [#980](https://github.com/ROCm/mori/pull/980) | [Fix][IO] Bound TCP control frames by a shared receive deadl... | @Lzy17 | open | 2026-11-10 | 2026-11-10 |
| [#699](https://github.com/ROCm/mori/pull/699) | chore: add security scanning workflows | @haribabug | open | 2026-09-22 | 2026-11-10 |
| [#962](https://github.com/ROCm/mori/pull/962) | gemm_ar: run the triggered all-reduce's reducer beside the G... | @BKP | open | 2026-11-09 | 2026-11-10 |
| [#888](https://github.com/ROCm/mori/pull/888) | feat(umbp): direct pool ranged GET with missing-range dedupl... | @wuyl1 | open | 2026-11-02 | 2026-11-10 |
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
| [#1309](https://github.com/ROCm/mori/pull/1309) | feat(io): expose MemoryDesc fabric fields in Python and rais... | @JiaoliangYu | merged | 2026-12-25 | 2026-12-28 |
| [#1115](https://github.com/ROCm/mori/pull/1115) | mori-ras CI : Add ASan/UBSan, TSan, MSan checks and nightly ... | @linchen1-robot | merged | 2026-11-30 | 2026-12-28 |
| [#1312](https://github.com/ROCm/mori/pull/1312) | fix(io,umbp): load on a ROCr without hsa_amd_memory_async_ba... | @jhchouuu | merged | 2026-12-26 | 2026-12-28 |
| [#1290](https://github.com/ROCm/mori/pull/1290) | perf(umbp): read whole blocks of an odd-length SSD value str... | @haoshan98 | merged | 2026-12-22 | 2026-12-26 |
| [#1302](https://github.com/ROCm/mori/pull/1302) | fix(umbp): owner push re-asks for keys the SSD staging arena... | @wuyl1 | merged | 2026-12-24 | 2026-12-26 |
| [#1165](https://github.com/ROCm/mori/pull/1165) | feat(umbp): batch fragmented L1 peer copies with SDMA | @wuyl1 | merged | 2026-12-04 | 2026-12-26 |
| [#1308](https://github.com/ROCm/mori/pull/1308) | ci(mega_moe): two-node tests over SDMA and IBGDA, and nightl... | @jhchouuu | merged | 2026-12-25 | 2026-12-25 |
| [#1298](https://github.com/ROCm/mori/pull/1298) | refactor(umbp): one agent table and signal pool for both use... | @isytwu | merged | 2026-12-24 | 2026-12-25 |
| [#1299](https://github.com/ROCm/mori/pull/1299) | fix(EPv2/gfx1250): LL128 waits never time out; add EP8 topk ... | @EricKing626 | merged | 2026-12-24 | 2026-12-25 |
| [#1282](https://github.com/ROCm/mori/pull/1282) | feat(mega_moe): MegaMoeInternodeOp, the MoE layer with its s... | @jhchouuu | merged | 2026-12-21 | 2026-12-25 |
| [#1303](https://github.com/ROCm/mori/pull/1303) | perf(EPv2/gfx1250): LL128 sends a token through TDM on split... | @zhangfei829 | merged | 2026-12-24 | 2026-12-24 |
| [#1296](https://github.com/ROCm/mori/pull/1296) | perf(gemm_a2a): Triton GEMM stores the staged C write-throug... | @yangyuhuiling | merged | 2026-12-23 | 2026-12-24 |
| [#1293](https://github.com/ROCm/mori/pull/1293) | perf(gemm_ar): pipe_groups above world_size 4 | @yangyuhuiling | merged | 2026-12-22 | 2026-12-24 |
| [#1281](https://github.com/ROCm/mori/pull/1281) | feat(mega_moe): DeepSeek V4 Pro / V4.1 Flash, MiniMax M3 and... | @jhchouuu | merged | 2026-12-21 | 2026-12-24 |
| [#1263](https://github.com/ROCm/mori/pull/1263) | fix(io,cco): FabricMalloc, ccoMemAlloc and ccoDevCommCreate ... | @JiaoliangYu | merged | 2026-12-19 | 2026-12-24 |
| [#1289](https://github.com/ROCm/mori/pull/1289) | perf(io): reuse XGMI scatter/gather metadata per stream | @ChengYM5685 | merged | 2026-12-22 | 2026-12-24 |
| [#1286](https://github.com/ROCm/mori/pull/1286) | feat(umbp): expose client-side lookup latency | @Flink-ddd | merged | 2026-12-22 | 2026-12-24 |
| [#1215](https://github.com/ROCm/mori/pull/1215) | perf(umbp): fabric copies can run on the SDMA engines | @isytwu | merged | 2026-12-14 | 2026-12-24 |
| [#1284](https://github.com/ROCm/mori/pull/1284) | feat(ops): five fused mxfp8 GEMM + communication operators (... | @yangyuhuiling | merged | 2026-12-21 | 2026-12-24 |
| [#1279](https://github.com/ROCm/mori/pull/1279) | perf(fused): MegaMoe: GEMM2 with W2 as the MFMA's A operand,... | @kawhil-amd | merged | 2026-12-21 | 2026-12-23 |
| [#1277](https://github.com/ROCm/mori/pull/1277) | feat(agents): cco-fusion and EP kernel agents, the kernel ro... | @kawhil-amd | merged | 2026-12-21 | 2026-12-23 |
| [#1292](https://github.com/ROCm/mori/pull/1292) | fix(umbp): preserve standalone SSD settings and replace exte... | @TianDi101 | merged | 2026-12-22 | 2026-12-23 |
| [#1130](https://github.com/ROCm/mori/pull/1130) | feat(umbp): opt-in offset_allocator layout for the file SSD ... | @Hoipang | merged | 2026-12-01 | 2026-12-23 |
| [#1200](https://github.com/ROCm/mori/pull/1200) | perf(umbp-l1): DRAM-tier loads copy to all of a pool's GPUs ... | @kawhil-amd | merged | 2026-12-10 | 2026-12-23 |
| [#1291](https://github.com/ROCm/mori/pull/1291) | docs(umbp): update backend, transfer and PR review skills | @TianDi101 | merged | 2026-12-22 | 2026-12-23 |
| [#1288](https://github.com/ROCm/mori/pull/1288) | test(cco): default MORI_FLUSH_L2_ON_UNCACHED_FREE for every ... | @yangyuhuiling | merged | 2026-12-22 | 2026-12-22 |
| [#1262](https://github.com/ROCm/mori/pull/1262) | feat(a2a_gemm): A2aGemmOp(waves=4), the bf16 GEMM on four wa... | @yangyuhuiling | merged | 2026-12-18 | 2026-12-22 |
| [#1120](https://github.com/ROCm/mori/pull/1120) | feat(jax): inter-node EP kernels and a differentiable MoE bl... | @pemeliya | merged | 2026-11-30 | 2026-12-22 |
| [#1196](https://github.com/ROCm/mori/pull/1196) | perf(umbp): several GPUs can serve host endpoints of fabric ... | @TianDi101 | merged | 2026-12-09 | 2026-12-22 |
| [#1280](https://github.com/ROCm/mori/pull/1280) | perf(umbp): owner pulls over the fabric run side by side | @isytwu | merged | 2026-12-21 | 2026-12-22 |
| [#1195](https://github.com/ROCm/mori/pull/1195) | perf(umbp): owner pushes over the fabric run side by side | @TianDi101 | merged | 2026-12-09 | 2026-12-22 |
| [#1188](https://github.com/ROCm/mori/pull/1188) | fix(application): link hsakmt against ROCm's rocm_sysdeps li... | @mjkvaak-amd | merged | 2026-12-09 | 2026-12-22 |
| [#1218](https://github.com/ROCm/mori/pull/1218) | perf(gemm_a2a): store the staged C write-through, no system ... | @yangyuhuiling | merged | 2026-12-14 | 2026-12-22 |
| [#1221](https://github.com/ROCm/mori/pull/1221) | feat(umbp): mori.umbp_tuning, what a tuner of pool rules nee... | @TianDi101 | merged | 2026-12-14 | 2026-12-22 |
| [#1211](https://github.com/ROCm/mori/pull/1211) | feat(umbp): peer-aware last copy for the L1 pools' backing s... | @isytwu | merged | 2026-12-14 | 2026-12-21 |
| [#1283](https://github.com/ROCm/mori/pull/1283) | fix(umbp): the native L1 helpers test for what they call, no... | @isytwu | merged | 2026-12-21 | 2026-12-21 |
| [#1285](https://github.com/ROCm/mori/pull/1285) | fix(io): the wait for a GPU stream to drain says that it is ... | @isytwu | merged | 2026-12-21 | 2026-12-21 |
| [#1278](https://github.com/ROCm/mori/pull/1278) | docs(known-issues): add the HIP VMM fd and release issues 8-... | @jhchouuu | merged | 2026-12-21 | 2026-12-21 |
| [#1274](https://github.com/ROCm/mori/pull/1274) | fix(shmem): VMM heap passes the shmem, EP and CCL suites | @jhchouuu | merged | 2026-12-20 | 2026-12-21 |
| [#1105](https://github.com/ROCm/mori/pull/1105) | perf(EPv2/AsyncLL): direct sources, compact reserve, send ph... | @jhchouuu | merged | 2026-11-26 | 2026-12-21 |
| [#1259](https://github.com/ROCm/mori/pull/1259) | feat(umbp): switch L1 writeback policy on backing store pres... | @TianDi101 | merged | 2026-12-18 | 2026-12-21 |
| [#1273](https://github.com/ROCm/mori/pull/1273) | refactor(umbp): share packaged binary discovery | @TianDi101 | merged | 2026-12-20 | 2026-12-21 |
| [#1272](https://github.com/ROCm/mori/pull/1272) | refactor(umbp): drop unused L1 writer and SPDK proxy state | @TianDi101 | merged | 2026-12-20 | 2026-12-21 |
| [#1271](https://github.com/ROCm/mori/pull/1271) | test(umbp): share server fixtures and simplify test registra... | @TianDi101 | merged | 2026-12-20 | 2026-12-21 |
| [#1258](https://github.com/ROCm/mori/pull/1258) | feat(umbp): reserve L1 slots while eviction writes drain | @TianDi101 | merged | 2026-12-18 | 2026-12-21 |
| [#1256](https://github.com/ROCm/mori/pull/1256) | feat(gemm_a2a): GemmA2AOp(waves=4), the bf16 GEMM on four wa... | @yangyuhuiling | merged | 2026-12-17 | 2026-12-21 |
| [#1276](https://github.com/ROCm/mori/pull/1276) | perf(EPv2/gfx1250): rows for topk 8 at world 16 on split car... | @zhangfei829 | merged | 2026-12-20 | 2026-12-21 |
| [#1251](https://github.com/ROCm/mori/pull/1251) | fix(gemm_a2a): the bench defaults bf16 to the operator's 256... | @yangyuhuiling | merged | 2026-12-17 | 2026-12-21 |
| [#1270](https://github.com/ROCm/mori/pull/1270) | docs(umbp): trim redundant comments and correct stale contra... | @TianDi101 | merged | 2026-12-20 | 2026-12-20 |
| [#1268](https://github.com/ROCm/mori/pull/1268) | refactor(umbp): drop unused block state and obsolete standal... | @TianDi101 | merged | 2026-12-20 | 2026-12-20 |
| [#1269](https://github.com/ROCm/mori/pull/1269) | test(umbp): remove unused test scaffolding and exercise empt... | @TianDi101 | merged | 2026-12-20 | 2026-12-20 |
| [#1267](https://github.com/ROCm/mori/pull/1267) | docs(umbp): retire obsolete guides and trim stale source com... | @TianDi101 | merged | 2026-12-20 | 2026-12-20 |
| [#1266](https://github.com/ROCm/mori/pull/1266) | chore(umbp): remove unused metric definitions and five stale... | @TianDi101 | merged | 2026-12-20 | 2026-12-20 |
| [#1192](https://github.com/ROCm/mori/pull/1192) | feat(umbp): load-and-remove for the L1 pools' backing store | @TianDi101 | merged | 2026-12-09 | 2026-12-20 |
| [#1249](https://github.com/ROCm/mori/pull/1249) | fix(ep): make the internode lane-prefix count independent of... | @paklui | merged | 2026-12-17 | 2026-12-20 |
| [#1119](https://github.com/ROCm/mori/pull/1119) | feat(umbp): support multipart FABRIC HBM and canonical DRAM ... | @wuyl1 | merged | 2026-11-30 | 2026-12-20 |
| [#1265](https://github.com/ROCm/mori/pull/1265) | fix(umbp): keep frame pointers in UMBP so abseil's stack wal... | @TianDi101 | merged | 2026-12-19 | 2026-12-19 |
| [#1044](https://github.com/ROCm/mori/pull/1044) | feat(umbp): pool rules, a per-pool table for the put, evict,... | @TianDi101 | merged | 2026-11-19 | 2026-12-19 |
| [#1244](https://github.com/ROCm/mori/pull/1244) | fix(io): run every IOEngine and session binding without the ... | @jhchouuu | merged | 2026-12-16 | 2026-12-19 |
| [#1255](https://github.com/ROCm/mori/pull/1255) | test(io): wait for the GPU fills before mori-io transfers | @jhchouuu | merged | 2026-12-17 | 2026-12-18 |
| [#1261](https://github.com/ROCm/mori/pull/1261) | feat(umbp): maximize cache reads within an SSD write budget | @TianDi101 | merged | 2026-12-18 | 2026-12-18 |
| [#1231](https://github.com/ROCm/mori/pull/1231) | fix(shmem): shmem_finalize releases live allocations the way... | @jhchouuu | merged | 2026-12-15 | 2026-12-18 |
| [#1248](https://github.com/ROCm/mori/pull/1248) | perf(fused): MegaMoe: faster SiLU, prepare and layout acquir... | @kawhil-amd | merged | 2026-12-16 | 2026-12-18 |
| [#1228](https://github.com/ROCm/mori/pull/1228) | feat(gemm_ar_decode): MXFP8 GEMM + all-reduce + MXFP8 quant ... | @yangyuhuiling | merged | 2026-12-15 | 2026-12-17 |
| [#1252](https://github.com/ROCm/mori/pull/1252) | test(cco): default MORI_FLUSH_L2_ON_UNCACHED_FREE in bench_r... | @yangyuhuiling | merged | 2026-12-17 | 2026-12-17 |
| [#1010](https://github.com/ROCm/mori/pull/1010) | docs(readme): add a MORI-FUSED GEMM + all-reduce benchmark | @yangyuhuiling | merged | 2026-11-16 | 2026-12-17 |
| [#805](https://github.com/ROCm/mori/pull/805) | feat(cco): 2D SDMA put/get via the LINEAR_LARGE_SUB_WINDOW p... | @yangyuhuiling | merged | 2026-10-19 | 2026-12-17 |
| [#968](https://github.com/ROCm/mori/pull/968) | docs: link the README to the documentation site | @yangyuhuiling | merged | 2026-11-10 | 2026-12-17 |
| [#913](https://github.com/ROCm/mori/pull/913) | docs: a guide to the fused GEMM + collective operators; fold... | @yangyuhuiling | merged | 2026-11-04 | 2026-12-17 |
| [#872](https://github.com/ROCm/mori/pull/872) | feat(gemm-ar): BF16 GEMM + all-reduce for layers the checkpo... | @yangyuhuiling | merged | 2026-10-29 | 2026-12-17 |
| [#807](https://github.com/ROCm/mori/pull/807) | gemm_ag: GEMM fused with an all-gather over cco | @yangyuhuiling | merged | 2026-10-19 | 2026-12-17 |
| [#806](https://github.com/ROCm/mori/pull/806) | perf(gemm-ar): mxfp8 with row-major scales staged through LD... | @yangyuhuiling | merged | 2026-10-19 | 2026-12-17 |
| [#748](https://github.com/ROCm/mori/pull/748) | perf(gemm-ar): opt-in optimization paths, and their measurem... | @yangyuhuiling | merged | 2026-10-12 | 2026-12-17 |
| [#979](https://github.com/ROCm/mori/pull/979) | fix(fused-ops): make supports() and the tile check match con... | @yangyuhuiling | merged | 2026-11-10 | 2026-12-17 |
| [#973](https://github.com/ROCm/mori/pull/973) | docs: organize the site by component, add a UMBP overview, d... | @yangyuhuiling | merged | 2026-11-10 | 2026-12-17 |
| [#972](https://github.com/ROCm/mori/pull/972) | docs: organize the site by component, and fix pages that no ... | @yangyuhuiling | merged | 2026-11-10 | 2026-12-17 |
| [#695](https://github.com/ROCm/mori/pull/695) | gemm_a2a: fuse a column-sharded all-to-all into the fp8 GEMM... | @yangyuhuiling | merged | 2026-09-22 | 2026-12-17 |
| [#875](https://github.com/ROCm/mori/pull/875) | fix(ep/v2): AsyncLL fused-receive deadlock under two streams... | @yangyuhuiling | merged | 2026-10-30 | 2026-12-17 |
| [#809](https://github.com/ROCm/mori/pull/809) | ag_gemm: all-gather fused into the fp8 GEMM that consumes it | @yangyuhuiling | merged | 2026-10-19 | 2026-12-17 |
| [#1245](https://github.com/ROCm/mori/pull/1245) | fix(EPv2/gfx1250): advance the barrier epoch after the block... | @zhangfei829 | merged | 2026-12-16 | 2026-12-16 |
| [#1230](https://github.com/ROCm/mori/pull/1230) | feat(ops): aiter's Triton GEMMs on the fusion hooks, and bf1... | @yangyuhuiling | merged | 2026-12-15 | 2026-12-16 |
| [#1229](https://github.com/ROCm/mori/pull/1229) | feat(cco,ops): fusion hooks, and the FlyDSL fused ops on the... | @yangyuhuiling | merged | 2026-12-15 | 2026-12-16 |
| [#1237](https://github.com/ROCm/mori/pull/1237) | feat(umbp_tuning): autotune, a rule table from a recorded pr... | @TianDi101 | merged | 2026-12-16 | 2026-12-16 |

## flydsl (Active Development)
Repo: `ROCm/FlyDSL` | Last collected: 2026-12-28T18:17:27Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#1687](https://github.com/ROCm/FlyDSL/pull/1687) | [Kernel][Bugfix] Reject bf16/f16 rows with a stride or anoth... | @johnodin99 | open | 2026-12-27 | 2026-12-28 |
| [#1681](https://github.com/ROCm/FlyDSL/pull/1681) | [Dialect][DSL] Add GFX1250 SWMMAC 2:4 sparse MMA atom | @dimitri91209 | draft | 2026-12-26 | 2026-12-28 |
| [#1680](https://github.com/ROCm/FlyDSL/pull/1680) | [Dialect][DSL] Add CDNA3/CDNA4 SMFMAC 2:4 sparse MMA atom | @dimitri91209 | draft | 2026-12-26 | 2026-12-28 |
| [#1679](https://github.com/ROCm/FlyDSL/pull/1679) | [Dialect][DSL] Add GFX120X SWMMAC 2:4 sparse MMA atom | @dimitri91209 | draft | 2026-12-26 | 2026-12-28 |
| [#1678](https://github.com/ROCm/FlyDSL/pull/1678) | [Dialect][DSL] Add CuTe-style sparsity abstraction (SparseEl... | @dimitri91209 | draft | 2026-12-26 | 2026-12-28 |
| [#1690](https://github.com/ROCm/FlyDSL/pull/1690) | [DSL] Select the machine form when a call uses a force-only ... | @sjfeng1999 | open | 2026-12-28 | 2026-12-28 |
| [#1675](https://github.com/ROCm/FlyDSL/pull/1675) | [DSL] Expose assembly-level control in experimental.inst | @sjfeng1999 | open | 2026-12-25 | 2026-12-28 |
| [#1676](https://github.com/ROCm/FlyDSL/pull/1676) | [Doc] Add core maintainers to every CODEOWNERS rule and exte... | @coderfeli | open | 2026-12-26 | 2026-12-28 |
| [#1673](https://github.com/ROCm/FlyDSL/pull/1673) | [Bugfix][Dialect] Preserve alignment in UniversalCopy SSA lo... | @Peter9606 | open | 2026-12-25 | 2026-12-28 |
| [#1608](https://github.com/ROCm/FlyDSL/pull/1608) | [DSL][LLT] Enable explicit AMDGPU instruction selection in F... | @Phil-amd | open | 2026-12-09 | 2026-12-28 |
| [#1689](https://github.com/ROCm/FlyDSL/pull/1689) | [DSL] Unify instruction scheduling modes in ScheduleRegion | @Phil-amd | open | 2026-12-28 | 2026-12-28 |
| [#1377](https://github.com/ROCm/FlyDSL/pull/1377) | [Dialect][DSL] Add GFX120X SWMMAC 2:4 sparse MMA dialect ato... | @dimitri91209 | draft | 2026-11-05 | 2026-12-26 |
| [#1628](https://github.com/ROCm/FlyDSL/pull/1628) | [Bugfix] Isolate kernel state during concurrent JIT tracing | @sjfeng1999 | open | 2026-12-17 | 2026-12-24 |
| [#1667](https://github.com/ROCm/FlyDSL/pull/1667) | [Bugfix] Reject a16wmix MoE GEMM tiles with TILE_K below 128 | @francois141 | open | 2026-12-23 | 2026-12-24 |
| [#1665](https://github.com/ROCm/FlyDSL/pull/1665) | [Bugfix] Reject fp4_gemm_4wave with fewer than four K-steps | @francois141 | open | 2026-12-23 | 2026-12-24 |
| [#1663](https://github.com/ROCm/FlyDSL/pull/1663) | [Bugfix] Reject K == BLOCK_K in the fp8 4-wave and 8-wave GE... | @francois141 | open | 2026-12-23 | 2026-12-24 |
| [#1661](https://github.com/ROCm/FlyDSL/pull/1661) | [Bugfix] Retire LDS reads before the fp8_gemm_4wave 256x256 ... | @francois141 | open | 2026-12-23 | 2026-12-24 |
| [#1659](https://github.com/ROCm/FlyDSL/pull/1659) | [Bugfix] Retire LDS reads before the fp8_gemm_8wave B0 refil... | @francois141 | open | 2026-12-23 | 2026-12-24 |
| [#1657](https://github.com/ROCm/FlyDSL/pull/1657) | [Bugfix] Apply the moe_gemm_2stage stage-1 routed weight aft... | @francois141 | open | 2026-12-23 | 2026-12-24 |
| [#1655](https://github.com/ROCm/FlyDSL/pull/1655) | [Bugfix] Pick the unmasked generic flash attention build by ... | @francois141 | open | 2026-12-23 | 2026-12-24 |
| [#1653](https://github.com/ROCm/FlyDSL/pull/1653) | [Bugfix] Port the #1269 and #1502 HTI waits to the monokerne... | @francois141 | open | 2026-12-23 | 2026-12-24 |
| [#1650](https://github.com/ROCm/FlyDSL/pull/1650) | [Bugfix] Fix the stagger V read/overwrite LDS race in flash_... | @francois141 | open | 2026-12-23 | 2026-12-24 |
| [#1671](https://github.com/ROCm/FlyDSL/pull/1671) | [Kernel][Bugfix] Fix the RDNA4 GEMM swizzle for a partial la... | @menglcai-amd | open | 2026-12-24 | 2026-12-24 |
| [#1670](https://github.com/ROCm/FlyDSL/pull/1670) | [Bugfix] Use the selected dtype in the RDNA3 GEMM benchmark ... | @menglcai-amd | open | 2026-12-24 | 2026-12-24 |
| [#1669](https://github.com/ROCm/FlyDSL/pull/1669) | [Bugfix] Reject ragged seqlen_k on the dense paged flash att... | @francois141 | open | 2026-12-23 | 2026-12-23 |
| [#1645](https://github.com/ROCm/FlyDSL/pull/1645) | [Kernel][Perf] Optimize BF16 forward convolutions on gfx950 | @amd-nprotaso | open | 2026-12-22 | 2026-12-23 |
| [#1621](https://github.com/ROCm/FlyDSL/pull/1621) | [LLVM] Add WMMA RAM bank hint for gfx1250 register allocatio... | @jli-melchior | open | 2026-12-15 | 2026-12-23 |
| [#1489](https://github.com/ROCm/FlyDSL/pull/1489) | [Bugfix] Reject a non-contiguous out in flydsl_flash_attn_fu... | @Nikunj-Mehndiratta | open | 2026-11-23 | 2026-12-23 |
| [#1557](https://github.com/ROCm/FlyDSL/pull/1557) | [Runtime] Reuse a live ROCm torch context for arch detection | @Shan2L | open | 2026-12-02 | 2026-12-22 |
| [#1640](https://github.com/ROCm/FlyDSL/pull/1640) | [ROCDL][Bugfix] Harden ScheduleRegion against competing ops,... | @jhinpan | open | 2026-12-20 | 2026-12-20 |
| [#1639](https://github.com/ROCm/FlyDSL/pull/1639) | [DNM][Compiler] Add pre-trace L1 dependency-manifest cache f... | @benenzhu | draft | 2026-12-20 | 2026-12-20 |
| [#1635](https://github.com/ROCm/FlyDSL/pull/1635) | [Bugfix] Load CompiledArtifact GPU module per active device | @jhinpan | open | 2026-12-19 | 2026-12-19 |
| [#1634](https://github.com/ROCm/FlyDSL/pull/1634) | [DSL][Bugfix] Use arith and vector bitcasts for narrow-float... | @jhinpan | open | 2026-12-19 | 2026-12-19 |
| [#1632](https://github.com/ROCm/FlyDSL/pull/1632) | [Kernel][Bugfix] Use K_SWZ_ROWMASK for FlashAttention K LDS ... | @jhinpan | open | 2026-12-19 | 2026-12-19 |
| [#1633](https://github.com/ROCm/FlyDSL/pull/1633) | [Kernel][Bugfix] Lower block_m=256 FlashAttention K/V row gu... | @jhinpan | open | 2026-12-19 | 2026-12-19 |
| [#1624](https://github.com/ROCm/FlyDSL/pull/1624) | [LLVM] Update pin to CoExecScheduler base 1cc8189160 | @jli-melchior | draft | 2026-12-17 | 2026-12-18 |
| [#1603](https://github.com/ROCm/FlyDSL/pull/1603) | [Kernel][Perf] Launch rmsnorm_autotuned through a cached com... | @menglcai-amd | open | 2026-12-08 | 2026-12-17 |
| [#1430](https://github.com/ROCm/FlyDSL/pull/1430) | [Bugfix] Wait for the last B0 and A0 tiles in the FP8 8-wave... | @Arist12 | open | 2026-11-18 | 2026-12-17 |
| [#1572](https://github.com/ROCm/FlyDSL/pull/1572) | [Bugfix] Reject fx.rocdl.wave_id() before gfx12 instead of a... | @jhinpan | open | 2026-12-04 | 2026-12-17 |
| [#1537](https://github.com/ROCm/FlyDSL/pull/1537) | [Coop] Add warp_sort: the call picks the bitonic network or ... | @jhinpan | open | 2026-11-27 | 2026-12-17 |
| [#1478](https://github.com/ROCm/FlyDSL/pull/1478) | [Bugfix] Add the missing barrier before p23_kernel overwrite... | @merrittttt | open | 2026-11-22 | 2026-12-17 |
| [#1550](https://github.com/ROCm/FlyDSL/pull/1550) | [Test] Add a regression test for the fp8 flash-attn stagger ... | @thechenli | open | 2026-12-01 | 2026-12-17 |
| [#1514](https://github.com/ROCm/FlyDSL/pull/1514) | [Bugfix] Fix the A-buffer refill LDS race in fp8_gemm_4wave | @thechenli | open | 2026-11-25 | 2026-12-17 |
| [#1507](https://github.com/ROCm/FlyDSL/pull/1507) | [Bugfix] Fix the query-scale LDS race in pa_decode_sw_kernel | @thechenli | open | 2026-11-25 | 2026-12-17 |
| [#1505](https://github.com/ROCm/FlyDSL/pull/1505) | [Bugfix] Fix the P/query LDS race in pa_decode_metadata_kern... | @thechenli | open | 2026-11-25 | 2026-12-17 |
| [#1504](https://github.com/ROCm/FlyDSL/pull/1504) | [Bugfix] Fix the KV buffer reuse race in mla_fwd_decode_m16x... | @thechenli | open | 2026-11-25 | 2026-12-17 |
| [#1554](https://github.com/ROCm/FlyDSL/pull/1554) | [DSL] Document control flow and fix error-prone rewriter pat... | @sjfeng1999 | open | 2026-12-01 | 2026-12-16 |
| [#1593](https://github.com/ROCm/FlyDSL/pull/1593) | [Kernel][Perf] Launch the RDNA3 GEMMs through a cached compi... | @menglcai-amd | open | 2026-12-07 | 2026-12-15 |
| [#1384](https://github.com/ROCm/FlyDSL/pull/1384) | [Feature][DSL] Add warp vote collectives and warp argmax/arg... | @dimitri91209 | open | 2026-11-07 | 2026-12-13 |
| [#1385](https://github.com/ROCm/FlyDSL/pull/1385) | [Feature][DSL] Add Fast Walsh-Hadamard Transform (fx.hadamar... | @dimitri91209 | open | 2026-11-07 | 2026-12-13 |
| [#1375](https://github.com/ROCm/FlyDSL/pull/1375) | [DSL] Add ROCDL wrappers for FP8/BF8/F16 conversion, dot, ma... | @dimitri91209 | open | 2026-11-05 | 2026-12-13 |
| [#901](https://github.com/ROCm/FlyDSL/pull/901) | Add Optimized MoE Routing Path | @amd-wsung102 | open | 2026-07-24 | 2026-12-08 |
| [#1574](https://github.com/ROCm/FlyDSL/pull/1574) | [Doc] Say that every range() loop is a runtime scf.for; docu... | @jhinpan | open | 2026-12-04 | 2026-12-07 |
| [#1227](https://github.com/ROCm/FlyDSL/pull/1227) | [Kernel][Perf] Tune RMSNorm for gfx1250: BF16 hardware conve... | @jhinpan | open | 2026-10-06 | 2026-12-07 |
| [#1585](https://github.com/ROCm/FlyDSL/pull/1585) | [CI] Downstream jobs: count only the failures the CI wheel c... | @coderfeli | open | 2026-12-07 | 2026-12-07 |
| [#1577](https://github.com/ROCm/FlyDSL/pull/1577) | [Bugfix] Compile without the disk cache when its directory c... | @Arist12 | open | 2026-12-05 | 2026-12-07 |
| [#1583](https://github.com/ROCm/FlyDSL/pull/1583) | [LLVM] Access CodeGenOptions::Global directly for scoped llv... | @jli-melchior | draft | 2026-12-07 | 2026-12-07 |
| [#1528](https://github.com/ROCm/FlyDSL/pull/1528) | [Bugfix] Stop products of dynamic shape extents from wrappin... | @Phil-amd | open | 2026-11-26 | 2026-12-04 |
| [#1453](https://github.com/ROCm/FlyDSL/pull/1453) | [Kernel][Perf] Pick the MXFP4 GEMM geometry from M and pipel... | @Monstertail | open | 2026-11-19 | 2026-12-03 |
| [#1350](https://github.com/ROCm/FlyDSL/pull/1350) | [CDNA5] Add indexed-addressing plumbing to the TDM atom | @xudoyuan | draft | 2026-10-30 | 2026-12-03 |
| [#1490](https://github.com/ROCm/FlyDSL/pull/1490) | [Bugfix] Require flat_out_scale for the quantizing mxfp_moe ... | @Nikunj-Mehndiratta | open | 2026-11-23 | 2026-12-03 |
| [#1515](https://github.com/ROCm/FlyDSL/pull/1515) | [ROCDL] Hoist loop-invariant lane intrinsics and LDS DMA M0 ... | @sjfeng1999 | draft | 2026-11-25 | 2026-12-03 |
| [#1535](https://github.com/ROCm/FlyDSL/pull/1535) | [Refactor] Align registration with upstream MLIR and make ba... | @sjfeng1999 | open | 2026-11-26 | 2026-12-03 |
| [#1495](https://github.com/ROCm/FlyDSL/pull/1495) | [Bugfix] Fix the NeoX pair lane in fused_rope_cache for head... | @merrittttt | open | 2026-11-24 | 2026-11-30 |
| [#1506](https://github.com/ROCm/FlyDSL/pull/1506) | [Bugfix] Fix the V page-id LDS race in pa_decode_tile_kernel | @thechenli | open | 2026-11-25 | 2026-11-30 |
| [#1531](https://github.com/ROCm/FlyDSL/pull/1531) | [Feat] Add a max_flat_work_group_size compile hint | @Phil-amd | open | 2026-11-26 | 2026-11-29 |
| [#1527](https://github.com/ROCm/FlyDSL/pull/1527) | [Bugfix] Reject a gfx1250 WMMA C modifier in a multi-K fx.ge... | @Phil-amd | open | 2026-11-25 | 2026-11-29 |
| [#1487](https://github.com/ROCm/FlyDSL/pull/1487) | [Bugfix] Add FLYDSL_RUNTIME_LINE_BUFFERED_STDOUT so device p... | @Nikunj-Mehndiratta | open | 2026-11-23 | 2026-11-28 |
| [#976](https://github.com/ROCm/FlyDSL/pull/976) | [Feat] Add an experimental cuda nvvm backend | @sjfeng1999 | open | 2026-08-06 | 2026-11-28 |
| [#1510](https://github.com/ROCm/FlyDSL/pull/1510) | [Bugfix] Fix early flag stores in the write-mode custom all-... | @thechenli | draft | 2026-11-25 | 2026-11-25 |
| [#1508](https://github.com/ROCm/FlyDSL/pull/1508) | [Bugfix] Add an end handshake to the 1-stage custom all-redu... | @thechenli | draft | 2026-11-25 | 2026-11-25 |
| [#1343](https://github.com/ROCm/FlyDSL/pull/1343) | [Bugfix] Keep every frame of an op's call chain in debug inf... | @hanli0612 | open | 2026-10-28 | 2026-11-24 |
| [#1485](https://github.com/ROCm/FlyDSL/pull/1485) | [Bugfix] Step 4 and 6-bit view offsets in bytes | @Phil-amd | open | 2026-11-23 | 2026-11-23 |
| [#1484](https://github.com/ROCm/FlyDSL/pull/1484) | [Feat] Add CompiledFunction.kernel_names() | @coderfeli | open | 2026-11-23 | 2026-11-23 |
| [#1486](https://github.com/ROCm/FlyDSL/pull/1486) | [Skills] Batch: debug-flydsl-kernel, prefetch-data-load, fly... | @fsx950223 | open | 2026-11-23 | 2026-11-23 |
| [#1326](https://github.com/ROCm/FlyDSL/pull/1326) | [JIT] flyc.compile[hints] no longer leaves its hints on the ... | @Phil-amd | open | 2026-10-26 | 2026-11-23 |
| [#1479](https://github.com/ROCm/FlyDSL/pull/1479) | [Bugfix] Fix wrong flash_attn_generic cross-attention result... | @merrittttt | open | 2026-11-22 | 2026-11-22 |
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
| [#1688](https://github.com/ROCm/FlyDSL/pull/1688) | [Dialect][Bugfix] Stop annotating grid bounds by default | @coderfeli | merged | 2026-12-28 | 2026-12-28 |
| [#1672](https://github.com/ROCm/FlyDSL/pull/1672) | [Dialect] Promote register memory across GPU control flow an... | @sjfeng1999 | merged | 2026-12-25 | 2026-12-27 |
| [#1685](https://github.com/ROCm/FlyDSL/pull/1685) | [Misc] Bump version to 0.6.1 | @coderfeli | merged | 2026-12-27 | 2026-12-27 |
| [#1600](https://github.com/ROCm/FlyDSL/pull/1600) | [DSL][LLT] Introduce a low-level tuning framework for FlyDSL | @Phil-amd | merged | 2026-12-08 | 2026-12-27 |
| [#1498](https://github.com/ROCm/FlyDSL/pull/1498) | [Bugfix] Fix the cross-wave-group C copy race in the gemm_a1... | @merrittttt | merged | 2026-11-24 | 2026-12-25 |
| [#1649](https://github.com/ROCm/FlyDSL/pull/1649) | [Bugfix] Round up the shuffled scale stride in MXFP4 MoE sta... | @Arist12 | merged | 2026-12-23 | 2026-12-24 |
| [#1647](https://github.com/ROCm/FlyDSL/pull/1647) | Bump aws-actions/configure-aws-credentials from 6.3.2 to 6.3... | @dependabot[bot] | merged | 2026-12-23 | 2026-12-24 |
| [#1642](https://github.com/ROCm/FlyDSL/pull/1642) | [ROCDL] Add transcendental and V_CVT_PK_BF16_F32 wrappers to... | @jhinpan | merged | 2026-12-20 | 2026-12-24 |
| [#1648](https://github.com/ROCm/FlyDSL/pull/1648) | [DSL] Add Tensor.ref and Tensor.view for zero-copy tensor vi... | @sjfeng1999 | merged | 2026-12-23 | 2026-12-24 |
| [#1646](https://github.com/ROCm/FlyDSL/pull/1646) | [Dialect] Annotate GPU IDs and dimensions with target bounds | @sjfeng1999 | merged | 2026-12-22 | 2026-12-24 |
| [#1641](https://github.com/ROCm/FlyDSL/pull/1641) | [ROCDL][Bugfix] Guard experimental.inst wrappers against mis... | @jhinpan | merged | 2026-12-20 | 2026-12-24 |
| [#1615](https://github.com/ROCm/FlyDSL/pull/1615) | [Bugfix] Preserve full benchmark keys in the table parsed by... | @Zhuoxi2000 | merged | 2026-12-13 | 2026-12-23 |
| [#1596](https://github.com/ROCm/FlyDSL/pull/1596) | Bump ROCm/rocm-security-gh/.github/workflows/security-baseli... | @dependabot[bot] | merged | 2026-12-07 | 2026-12-23 |
| [#1588](https://github.com/ROCm/FlyDSL/pull/1588) | [Docs] Slim CLAUDE.md and move task-specific guidance into s... | @sjfeng1999 | merged | 2026-12-07 | 2026-12-22 |
| [#1643](https://github.com/ROCm/FlyDSL/pull/1643) | [DSL] Add a deprecated decorator and report warnings at user... | @sjfeng1999 | merged | 2026-12-21 | 2026-12-22 |
| [#1630](https://github.com/ROCm/FlyDSL/pull/1630) | [ROCDL] Fix buffer addressing, operand validation and schedu... | @coderfeli | merged | 2026-12-17 | 2026-12-22 |
| [#1626](https://github.com/ROCm/FlyDSL/pull/1626) | [Bugfix] Convert vectors to the tensor element type in Tenso... | @menglcai-amd | merged | 2026-12-17 | 2026-12-21 |
| [#1631](https://github.com/ROCm/FlyDSL/pull/1631) | [Runtime] Cover gfx1100-gfx1153 and gfx1200 in the LDS capac... | @mgehre-amd | merged | 2026-12-18 | 2026-12-19 |
| [#1627](https://github.com/ROCm/FlyDSL/pull/1627) | [Bugfix] Skip invalid expert ids in MoE sorting | @Arist12 | merged | 2026-12-17 | 2026-12-19 |
| [#1625](https://github.com/ROCm/FlyDSL/pull/1625) | [gfx1250] Add opt-in IOD-local BF16 MAB GEMM weights | @Zzz9990 | merged | 2026-12-17 | 2026-12-19 |
| [#1610](https://github.com/ROCm/FlyDSL/pull/1610) | [ROCDL] Introduce experimental inst module | @sjfeng1999 | merged | 2026-12-10 | 2026-12-17 |
| [#1620](https://github.com/ROCm/FlyDSL/pull/1620) | [Bugfix] Avoid MLIR library file name clashes with other pac... | @ehsantn | merged | 2026-12-14 | 2026-12-16 |
| [#1614](https://github.com/ROCm/FlyDSL/pull/1614) | [Bugfix] Check the value type in tensor[i] = value and conve... | @menglcai-amd | merged | 2026-12-13 | 2026-12-16 |
| [#1609](https://github.com/ROCm/FlyDSL/pull/1609) | Bump the github-actions group across 1 directory with 11 upd... | @dependabot[bot] | merged | 2026-12-10 | 2026-12-16 |
| [#1616](https://github.com/ROCm/FlyDSL/pull/1616) | [ROCDL] Let fx.rocdl.s_barrier_join take a named-barrier han... | @ruanjm | merged | 2026-12-14 | 2026-12-15 |
| [#1611](https://github.com/ROCm/FlyDSL/pull/1611) | [DSL] Add fx.fake_use to keep values live through llvm.fake.... | @ruanjm | merged | 2026-12-11 | 2026-12-15 |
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

## transformer_engine (Active Development)
Repo: `ROCm/TransformerEngine` | Last collected: 2026-12-28T18:17:32Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#837](https://github.com/ROCm/TransformerEngine/pull/837) | Bump the github-actions group across 1 directory with 10 upd... | @dependabot[bot] | open | 2026-12-11 | 2026-12-28 |
| [#836](https://github.com/ROCm/TransformerEngine/pull/836) | Bump ROCm/rocm-security-gh/.github/workflows/security-baseli... | @dependabot[bot] | open | 2026-12-11 | 2026-12-28 |
| [#853](https://github.com/ROCm/TransformerEngine/pull/853) | [ROCm] Skip redundant zero fills in Triton LayerNorm backwar... | @Lzeray | open | 2026-12-24 | 2026-12-24 |
| [#848](https://github.com/ROCm/TransformerEngine/pull/848) | [gfx950][FlyDSL] GEMM Optimizations | @aris134 | draft | 2026-12-21 | 2026-12-23 |
| [#852](https://github.com/ROCm/TransformerEngine/pull/852) | [TE] Quantize fused MXFP8 norm output from FP32 | @AllenFarcas | open | 2026-12-22 | 2026-12-22 |
| [#851](https://github.com/ROCm/TransformerEngine/pull/851) | [TE] Check CP per-step backend configs with the layout CP ac... | @wenchenvincent | open | 2026-12-22 | 2026-12-22 |
| [#850](https://github.com/ROCm/TransformerEngine/pull/850) | [ROCm] CK: reject dropout for 128 < head_dim_qk <= 192 with ... | @wenchenvincent | open | 2026-12-22 | 2026-12-22 |
| [#849](https://github.com/ROCm/TransformerEngine/pull/849) | [ROCm] Use TECUDAGuard for every device guard in the PyTorch... | @wenchenvincent | open | 2026-12-22 | 2026-12-22 |
| [#705](https://github.com/ROCm/TransformerEngine/pull/705) | TE-wide kernel autotuning | @matthiasdiener | draft | 2026-08-18 | 2026-12-21 |
| [#845](https://github.com/ROCm/TransformerEngine/pull/845) | Update microbenchmark shapes | @alextmagro | open | 2026-12-17 | 2026-12-21 |
| [#846](https://github.com/ROCm/TransformerEngine/pull/846) | Add opt-in MI450 (gfx1250) fused attention backend from te-m... | @Micky774 | draft | 2026-12-18 | 2026-12-18 |
| [#810](https://github.com/ROCm/TransformerEngine/pull/810) | [HK] Relaxes alignment requirements for gfx950 mxfp8 GEMMs | @alextmagro | open | 2026-11-19 | 2026-12-17 |
| [#815](https://github.com/ROCm/TransformerEngine/pull/815) | 16-bit grouped GEMMs with HK | @alextmagro | open | 2026-11-23 | 2026-12-17 |
| [#796](https://github.com/ROCm/TransformerEngine/pull/796) | add warmup to hipblaslt tuning | @matthiasdiener | open | 2026-11-06 | 2026-12-16 |
| [#841](https://github.com/ROCm/TransformerEngine/pull/841) | [gfx1250] FlyDSL mxfp8 GEMMs, host optimizations | @matthiasdiener | open | 2026-12-14 | 2026-12-16 |
| [#844](https://github.com/ROCm/TransformerEngine/pull/844) | [Docs] Update TE wheel install instructions for new package ... | @aris134 | open | 2026-12-16 | 2026-12-16 |
| [#843](https://github.com/ROCm/TransformerEngine/pull/843) | Avoid pybind11 kwargs overhead in general_gemm | @matthiasdiener | open | 2026-12-15 | 2026-12-15 |
| [#814](https://github.com/ROCm/TransformerEngine/pull/814) | Install the CI test environment at runtime instead of a CI i... | @VeeraRajasekhar | open | 2026-11-23 | 2026-12-15 |
| [#839](https://github.com/ROCm/TransformerEngine/pull/839) | microbenchmarks: also capture hipblaslt's Custom_Cijk kernel... | @matthiasdiener | open | 2026-12-14 | 2026-12-15 |
| [#831](https://github.com/ROCm/TransformerEngine/pull/831) | [gfx1250] optimize NT hipblaslt GEMM | @matthiasdiener | open | 2026-12-08 | 2026-12-15 |
| [#833](https://github.com/ROCm/TransformerEngine/pull/833) | IFU dev 20261117 v2.22 | @wangye805 | open | 2026-12-09 | 2026-12-15 |
| [#820](https://github.com/ROCm/TransformerEngine/pull/820) | AITER/CK per-arch build | @ipanfilo | open | 2026-11-30 | 2026-12-14 |
| [#762](https://github.com/ROCm/TransformerEngine/pull/762) | Ipanfilo/security scaning | @ipanfilo | open | 2026-10-16 | 2026-12-14 |
| [#835](https://github.com/ROCm/TransformerEngine/pull/835) | [FlyDSL][gfx1250] Add FP8 block-scaling GEMM to FlyDSL backe... | @aris134 | open | 2026-12-10 | 2026-12-14 |
| [#547](https://github.com/ROCm/TransformerEngine/pull/547) | Enable CI lint gh action on ROCm | @VeeraRajasekhar | open | 2026-04-17 | 2026-12-11 |
| [#825](https://github.com/ROCm/TransformerEngine/pull/825) | [gfx1250] Score NVFP4 4over6 candidates 8 values per convers... | @matthiasdiener | open | 2026-12-04 | 2026-12-10 |
| [#724](https://github.com/ROCm/TransformerEngine/pull/724) | Comm overlap microbenchmarks | @matthiasdiener | draft | 2026-08-31 | 2026-12-08 |
| [#827](https://github.com/ROCm/TransformerEngine/pull/827) | [TE] Fix JAX Triton block size on wave32 GPUs | @AllenFarcas | open | 2026-12-07 | 2026-12-08 |
| [#770](https://github.com/ROCm/TransformerEngine/pull/770) | Dynamic WS sizing | @matthiasdiener | draft | 2026-10-20 | 2026-12-07 |
| [#819](https://github.com/ROCm/TransformerEngine/pull/819) | [ROCm] Pass short vectors to the bf16 MFMAs of the small-seq... | @mhalk | open | 2026-11-27 | 2026-12-04 |
| [#792](https://github.com/ROCm/TransformerEngine/pull/792) | pin Triton RMSNorm/LayerNorm launch configs instead of autot... | @matthiasdiener | open | 2026-11-02 | 2026-12-04 |
| [#800](https://github.com/ROCm/TransformerEngine/pull/800) | Shrink the CI deps image from 9.8 to 5.9 GB and switch CI to... | @VeeraRajasekhar | draft | 2026-11-10 | 2026-11-23 |
| [#759](https://github.com/ROCm/TransformerEngine/pull/759) | speed up multi-stream execution | @matthiasdiener | draft | 2026-10-13 | 2026-11-19 |
| [#694](https://github.com/ROCm/TransformerEngine/pull/694) | Permute-Free Grouped GEMM for MoE (bf16, gfx950) | @sudhu2k | open | 2026-08-06 | 2026-11-19 |
| [#807](https://github.com/ROCm/TransformerEngine/pull/807) | CI: pilot DPX runner for mi35x mGPU (8-GPU) tests | @pelumi1163 | open | 2026-11-17 | 2026-11-19 |
| [#809](https://github.com/ROCm/TransformerEngine/pull/809) | [Draft][test] Solve OOM issue on new runners | @VeeraRajasekhar | draft | 2026-11-19 | 2026-11-19 |
| [#663](https://github.com/ROCm/TransformerEngine/pull/663) | Integration of AITER a4w4 GEMM | @Micky774 | open | 2026-07-07 | 2026-11-18 |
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
| [#718](https://github.com/ROCm/TransformerEngine/pull/718) | Add gfx950 MXFP8 CK grouped GEMM | @aris134 | draft | 2026-08-26 | 2026-10-16 |
| [#712](https://github.com/ROCm/TransformerEngine/pull/712) | CI: upload Python coverage.json from pytest (non-blocking) | @jiagaoxiang | open | 2026-08-21 | 2026-10-16 |
| [#708](https://github.com/ROCm/TransformerEngine/pull/708) | [ROCm] Route dense CP softmax-LSE correction through a nativ... | @zjin-lcf | open | 2026-08-19 | 2026-10-16 |
| [#700](https://github.com/ROCm/TransformerEngine/pull/700) | [gfx1250] detect when building on gfx1250, add to build arch... | @matthiasdiener | open | 2026-08-11 | 2026-10-16 |
| [#695](https://github.com/ROCm/TransformerEngine/pull/695) | Compile CP softmax LSE corrections with dynamic shapes | @JessicaJiang-123 | open | 2026-08-06 | 2026-10-16 |
| [#847](https://github.com/ROCm/TransformerEngine/pull/847) | [gfx1250] [CK] Fix CK MXFP8 grouped GEMM and non-blocking CK... | @aris134 | merged | 2026-12-21 | 2026-12-23 |
| [#838](https://github.com/ROCm/TransformerEngine/pull/838) | Integrate KOSMOS fused MoE BF16 into TE | @aris134 | merged | 2026-12-14 | 2026-12-22 |
| [#829](https://github.com/ROCm/TransformerEngine/pull/829) | [TE] Mark Unfused attention BMM views for CPU offload | @AllenFarcas | merged | 2026-12-07 | 2026-12-21 |
| [#842](https://github.com/ROCm/TransformerEngine/pull/842) | Backport some fixes from dev | @ipanfilo | merged | 2026-12-15 | 2026-12-16 |
| [#840](https://github.com/ROCm/TransformerEngine/pull/840) | [TE] Remove hipFuncSetAttribute from ROCm norm kernels | @AllenFarcas | merged | 2026-12-14 | 2026-12-15 |
| [#834](https://github.com/ROCm/TransformerEngine/pull/834) | [FlyDSL][gfx950] Reduce gfx950 dense GEMM compile time with ... | @aris134 | merged | 2026-12-09 | 2026-12-15 |
| [#811](https://github.com/ROCm/TransformerEngine/pull/811) | fix hipBLASLt autotuning issues | @matthiasdiener | merged | 2026-11-20 | 2026-12-14 |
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
