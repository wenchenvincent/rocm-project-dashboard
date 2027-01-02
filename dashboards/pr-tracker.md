# PR Tracker

All tracked PRs across projects, grouped by project.

## pytorch (Upstream Watch)
Repo: `pytorch/pytorch` | Last collected: 2027-01-02T14:54:22Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#210166](https://github.com/pytorch/pytorch/pull/210166) | Floor the threshold to fp16/bf16 in CUDA and MPS threshold k... | @leimao | open | 2026-12-18 | 2027-01-02 |
| [#211225](https://github.com/pytorch/pytorch/pull/211225) | [inductor] Add regression tests for convolution_backward gra... | @leimao | open | 2026-12-26 | 2027-01-02 |
| [#202734](https://github.com/pytorch/pytorch/pull/202734) | [Inductor][AOTI] Add FlyDSL external AOT adapter | @XiaobingSuper | open | 2026-10-30 | 2027-01-02 |
| [#212124](https://github.com/pytorch/pytorch/pull/212124) | test(inductor): make test_strict_numerics.py device-agnostic | @li-lizhe | draft | 2026-12-31 | 2027-01-02 |
| [#203229](https://github.com/pytorch/pytorch/pull/203229) | [CPU] Add USE_MKLDNN_ZENDNN to build oneDNN with ZenDNN | @naveenthangudu | open | 2026-11-03 | 2027-01-02 |
| [#203221](https://github.com/pytorch/pytorch/pull/203221) | [Inductor] Prepare Triton templates for other Triton-based D... | @alexsamardzic | open | 2026-11-03 | 2027-01-02 |
| [#212222](https://github.com/pytorch/pytorch/pull/212222) | [Inductor] Group movable CPU scalar placeholders by dtype in... | @Zephyrex21 | open | 2027-01-01 | 2027-01-02 |
| [#210049](https://github.com/pytorch/pytorch/pull/210049) | [inductor] Keep `_grouped_mm` out of the CUDA graph only whe... | @pengyanai | open | 2026-12-17 | 2027-01-02 |
| [#212379](https://github.com/pytorch/pytorch/pull/212379) | [XPU] Store ragged-M grouped_mm output tiles through per-gro... | @etaf | draft | 2027-01-02 | 2027-01-02 |
| [#202051](https://github.com/pytorch/pytorch/pull/202051) | [Inductor] Upgrade FlyDSL to 0.4 | @XiaobingSuper | open | 2026-10-26 | 2027-01-02 |
| [#211276](https://github.com/pytorch/pytorch/pull/211276) | [XPU] Enable the persistent Triton grouped_mm template for m... | @etaf | open | 2026-12-27 | 2027-01-02 |
| [#212400](https://github.com/pytorch/pytorch/pull/212400) | [Inductor] Fix non-binary attn_mask handling in _sfdp_replac... | @zabr1314 | open | 2027-01-02 | 2027-01-02 |
| [#211261](https://github.com/pytorch/pytorch/pull/211261) | [inductor] Round bf16/fp16 comparison operands to their dtyp... | @fr3on | open | 2026-12-27 | 2027-01-02 |
| [#202321](https://github.com/pytorch/pytorch/pull/202321) | [optim] Capture foreach Adam with device Tensor betas | @Lev7us | open | 2026-10-28 | 2027-01-02 |
| [#208217](https://github.com/pytorch/pytorch/pull/208217) | [ROCm] Bump trunk ROCm version to 10.3 | @zjliu-amd | draft | 2026-12-05 | 2027-01-02 |
| [#202870](https://github.com/pytorch/pytorch/pull/202870) | [Inductor] Emit explicit FMA for subtraction with alpha | @warrendeng | draft | 2026-10-31 | 2027-01-02 |
| [#207481](https://github.com/pytorch/pytorch/pull/207481) | [inductor] Stop applying subgraph view offsets twice in Mult... | @gavinwang269 | draft | 2026-12-02 | 2027-01-01 |
| [#211984](https://github.com/pytorch/pytorch/pull/211984) | [CD] Verify Linux wheels against build attestations before u... | @atalman | open | 2026-12-30 | 2027-01-01 |
| [#196280](https://github.com/pytorch/pytorch/pull/196280) | [CUDA] Add histogram and histogramdd kernels | @zupengwang | draft | 2026-09-08 | 2027-01-01 |
| [#115316](https://github.com/pytorch/pytorch/pull/115316) | Automated submodule update: FBGEMM | @facebook-github-bot | open | 2023-12-07 | 2027-01-01 |
| [#210856](https://github.com/pytorch/pytorch/pull/210856) | [functorch] Replay the default CUDA RNG state in chunked `vm... | @chsu-amd | open | 2026-12-23 | 2027-01-01 |
| [#202417](https://github.com/pytorch/pytorch/pull/202417) | [Draft][triton] Update Triton pin to 1b9ee7ae (prerelease 3.... | @warrendeng | draft | 2026-10-28 | 2027-01-01 |
| [#212214](https://github.com/pytorch/pytorch/pull/212214) | [CI] Don't start run_test.py's worker pool when no file runs... | @jathu | open | 2027-01-01 | 2027-01-01 |
| [#210858](https://github.com/pytorch/pytorch/pull/210858) | [TensorBoard] Preserve per-module training modes after Summa... | @chsu-amd | draft | 2026-12-23 | 2027-01-01 |
| [#210696](https://github.com/pytorch/pytorch/pull/210696) | Add deterministic CUDA backward kernel for antialiased bilin... | @Eppiehu | open | 2026-12-22 | 2027-01-01 |
| [#212217](https://github.com/pytorch/pytorch/pull/212217) | [Inductor] Disable unintended elementwise type promotion on ... | @abhiksark | draft | 2027-01-01 | 2027-01-01 |
| [#212215](https://github.com/pytorch/pytorch/pull/212215) | [inductor] Keep relu and floordiv constants in the operand's... | @yhna940 | open | 2027-01-01 | 2027-01-01 |
| [#209312](https://github.com/pytorch/pytorch/pull/209312) | [dlpack] Report the real error kind from managed_tensor_allo... | @rohitkrchandoliya | draft | 2026-12-12 | 2027-01-01 |
| [#198080](https://github.com/pytorch/pytorch/pull/198080) | [dynamo] Compile privateuse1 stream/synchronize/exchange_dev... | @kingdomhit | open | 2026-09-22 | 2026-12-31 |
| [#190993](https://github.com/pytorch/pytorch/pull/190993) | [RFC] [Testcase Refactoring]Make distributed data parallel t... | @zhaiyaxing001 | open | 2026-07-24 | 2026-12-31 |
| [#212152](https://github.com/pytorch/pytorch/pull/212152) | [Inductor][XPU][5/5] Add tl.dot_scaled MXFP8 Triton template... | @hoshibara | draft | 2026-12-31 | 2026-12-31 |
| [#212149](https://github.com/pytorch/pytorch/pull/212149) | [Inductor][Triton] Guard integer mod/truncdiv and SymPyOps a... | @abhiksark | open | 2026-12-31 | 2026-12-31 |
| [#203782](https://github.com/pytorch/pytorch/pull/203782) | [inductor] Add Turin runner labels for nightly and periodic ... | @charan-ponnada | open | 2026-11-06 | 2026-12-31 |
| [#211222](https://github.com/pytorch/pytorch/pull/211222) | [CPU] Add AVX-512 and AVX2 NVFP4 support to scaled_mm and _s... | @dimitri91209 | open | 2026-12-26 | 2026-12-30 |
| [#211058](https://github.com/pytorch/pytorch/pull/211058) | [ROCm][symm_mem] FlyDSL AsyncTP: FP8 with tensor-wise and ro... | @chinmaydk99 | draft | 2026-12-24 | 2026-12-30 |
| [#205640](https://github.com/pytorch/pytorch/pull/205640) | [ROCm][symm_mem] FlyDSL all-gather: 128x256 tile for narrow ... | @chinmaydk99 | draft | 2026-11-19 | 2026-12-30 |
| [#205039](https://github.com/pytorch/pytorch/pull/205039) | [ROCm][symm_mem] FlyDSL fused all-gather+matmul on gfx950 | @chinmaydk99 | draft | 2026-11-15 | 2026-12-30 |
| [#211893](https://github.com/pytorch/pytorch/pull/211893) | [AOTInductor][MI450X] Gate AOTI_CONST_ALIGNMENT=256 for gfx1... | @sjtuphoenix | open | 2026-12-30 | 2026-12-30 |
| [#211678](https://github.com/pytorch/pytorch/pull/211678) | [ATen] Vectorize strided CUDA elementwise ops along a contig... | @pdesupinski | open | 2026-12-29 | 2026-12-30 |
| [#209049](https://github.com/pytorch/pytorch/pull/209049) | Build AOTriton runtime from source on non-x86_64 hosts | @benrichard-amd | open | 2026-12-10 | 2026-12-30 |
| [#205040](https://github.com/pytorch/pytorch/pull/205040) | [ROCm][symm_mem] FlyDSL fused matmul+reduce-scatter on gfx95... | @chinmaydk99 | draft | 2026-11-15 | 2026-12-30 |
| [#209034](https://github.com/pytorch/pytorch/pull/209034) | [inductor] Enable scatter pre-aggregation on ROCm and remove... | @jataylo | open | 2026-12-10 | 2026-12-30 |
| [#205278](https://github.com/pytorch/pytorch/pull/205278) | [CPU] Fix BF16 int8pack_mm for unaligned inputs and K tails | @Super262 | open | 2026-11-17 | 2026-12-30 |
| [#201106](https://github.com/pytorch/pytorch/pull/201106) | [ROCm] Remove per-trip __syncthreads() from the distribution... | @anatoliylitv | open | 2026-10-15 | 2026-12-30 |
| [#211873](https://github.com/pytorch/pytorch/pull/211873) | [ROCm] Cached-row softmax forward kernels for gfx950 | @anatoliylitv | draft | 2026-12-29 | 2026-12-30 |
| [#202314](https://github.com/pytorch/pytorch/pull/202314) | [PyTorch][ROCm] Remove unreachable breaks after cuSPARSELt d... | @SeaTuKeMa | open | 2026-10-27 | 2026-12-29 |
| [#210829](https://github.com/pytorch/pytorch/pull/210829) | [ROCm][CI] Split trunk mi350 inductor tests into 4 shards | @georgehong | open | 2026-12-22 | 2026-12-29 |
| [#208613](https://github.com/pytorch/pytorch/pull/208613) | [ROCm][CI] Run the ROCm manywheel test in the public builder... | @amdfaa | open | 2026-12-08 | 2026-12-29 |
| [#198790](https://github.com/pytorch/pytorch/pull/198790) | [lintrunner] Add PUBLIC_API_CHECKS for scoped public API che... | @KaiOnCode | open | 2026-09-27 | 2026-12-29 |
| [#208192](https://github.com/pytorch/pytorch/pull/208192) | [ROCm] Speed up cumsum/cumprod/logcumsumexp on a few long ro... | @anatoliylitv | open | 2026-12-04 | 2026-12-29 |
| [#187778](https://github.com/pytorch/pytorch/pull/187778) | Flatten all_to_all_nd copy to fix narrow-row throughput | @kwen2501 | open | 2026-06-20 | 2026-12-29 |
| [#204647](https://github.com/pytorch/pytorch/pull/204647) | [ROCm] Fall back to rocBLAS for _int_mm on archs without hip... | @anaathan | open | 2026-11-12 | 2026-12-29 |
| [#206620](https://github.com/pytorch/pytorch/pull/206620) | [ATen] Pack narrow rows per block in vectorized layer_norm/r... | @FelixFrenchFry | open | 2026-11-25 | 2026-12-29 |
| [#211697](https://github.com/pytorch/pytorch/pull/211697) | [inductor] Keep mutated-argument copies out of autotune timi... | @desertfire | draft | 2026-12-29 | 2026-12-29 |
| [#207110](https://github.com/pytorch/pytorch/pull/207110) | [CPU] Add torch.backends.mkldnn.matmul.allow_fp16_accumulati... | @mriganks-amd | open | 2026-11-30 | 2026-12-29 |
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
Repo: `jax-ml/jax` | Last collected: 2027-01-02T14:54:27Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#43781](https://github.com/jax-ml/jax/pull/43781) | [ROCm] Use non hermetic llvm from rules_ml_toolchain for roc... | @alekstheod | open | 2026-12-28 | 2026-12-31 |
| [#43159](https://github.com/jax-ml/jax/pull/43159) | [ROCm] Add amd internal rbe config that can be used within a... | @alekstheod | open | 2026-12-03 | 2026-12-28 |
| [#43719](https://github.com/jax-ml/jax/pull/43719) | [ROCm] Use rocm distro downloader from within rules_ml_toolc... | @alekstheod | open | 2026-12-22 | 2026-12-22 |
| [#42612](https://github.com/jax-ml/jax/pull/42612) | [ROCm] Build debug-symbol and ASAN ROCm wheels in nightly an... | @gulsumgudukbay | open | 2026-11-14 | 2026-12-22 |
| [#43161](https://github.com/jax-ml/jax/pull/43161) | [ROCm] Cap pytest workers by host memory | @mminutoli | merged | 2026-12-03 | 2026-12-15 |
| [#42746](https://github.com/jax-ml/jax/pull/42746) | [ROCm] Edit testScaledMatmul against an fp32 accumulation bo... | @shurale-nkn | open | 2026-11-18 | 2026-12-15 |
| [#43453](https://github.com/jax-ml/jax/pull/43453) | [jax-buildcop] Raise XLA GPU rendezvous timeout in ROCm pyte... | @copybara-service[bot] | merged | 2026-12-14 | 2026-12-14 |
| [#43305](https://github.com/jax-ml/jax/pull/43305) | [jax-buildcop] Accept OCI manifests and retry GHCR lookup in... | @copybara-service[bot] | merged | 2026-12-08 | 2026-12-08 |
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
Repo: `vllm-project/vllm` | Last collected: 2027-01-02T14:54:35Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#79729](https://github.com/vllm-project/vllm/pull/79729) | [Perf][Kernel] Mask padded rows in the batch-invariant persi... | @gulldan | open | 2027-01-02 | 2027-01-02 |
| [#78376](https://github.com/vllm-project/vllm/pull/78376) | [Bugfix][Frontend] Honor HF sanitize_control_tokens in chat ... | @LightRadiance | open | 2026-12-28 | 2027-01-02 |
| [#79731](https://github.com/vllm-project/vllm/pull/79731) | [Refactor][Distributed] Let device communicators manage coll... | @ZJY0516 | open | 2027-01-02 | 2027-01-02 |
| [#79059](https://github.com/vllm-project/vllm/pull/79059) | [Bugfix][HiSparse] Pack device and hot groups into aligned p... | @liser0019 | open | 2026-12-30 | 2027-01-02 |
| [#79727](https://github.com/vllm-project/vllm/pull/79727) | [Config][CLI] Migrate VLLM_RAY_DP_PACK_STRATEGY to --ray-dp-... | @GXL911 | open | 2027-01-02 | 2027-01-02 |
| [#79730](https://github.com/vllm-project/vllm/pull/79730) | [Perf][MoE] Skip unused NVFP4 scales for non-local experts d... | @jackie020527 | open | 2027-01-02 | 2027-01-02 |
| [#74064](https://github.com/vllm-project/vllm/pull/74064) | [Bugfix][Spec Decode] Avoid temporary vocabulary allocations... | @Ch3nYuY | open | 2026-12-13 | 2027-01-02 |
| [#79716](https://github.com/vllm-project/vllm/pull/79716) | [Bugfix][MRV2] Restore blocking D2H waits on PyTorch < 2.16 | @ZJY0516 | open | 2027-01-02 | 2027-01-02 |
| [#70309](https://github.com/vllm-project/vllm/pull/70309) | [ROCm][Perf] ROCM_AITER_UNIFIED_ATTN: separate decode and pr... | @mpashkovskii | open | 2026-11-27 | 2027-01-02 |
| [#74649](https://github.com/vllm-project/vllm/pull/74649) | [KV Connector] Declare per-layer KV hook use; refuse hook-de... | @mpashkovskii | open | 2026-12-15 | 2027-01-02 |
| [#76162](https://github.com/vllm-project/vllm/pull/76162) | [Kernel][Batch Invariance] Add quantized FlashInfer batch-in... | @feih-nv | open | 2026-12-21 | 2027-01-02 |
| [#79242](https://github.com/vllm-project/vllm/pull/79242) | [Bugfix][ROCm][MoE] Apply top-1 router weight once across mo... | @abhiksark | open | 2026-12-31 | 2027-01-02 |
| [#78410](https://github.com/vllm-project/vllm/pull/78410) | [Bugfix][Kernel] Fix Mamba-2 prefill precision loss after st... | @amazingljd | open | 2026-12-28 | 2027-01-02 |
| [#78740](https://github.com/vllm-project/vllm/pull/78740) | [Bugfix][Model] Support batch invariance for Kimi Linear | @amazingljd | open | 2026-12-29 | 2027-01-02 |
| [#78685](https://github.com/vllm-project/vllm/pull/78685) | [Bugfix][MLA] Keep context splits batch invariant | @amazingljd | open | 2026-12-29 | 2027-01-02 |
| [#79100](https://github.com/vllm-project/vllm/pull/79100) | [Bugfix][ROCm][MoE] Handle negative padding expert IDs acros... | @abhiksark | open | 2026-12-30 | 2027-01-02 |
| [#79035](https://github.com/vllm-project/vllm/pull/79035) | [Perf][DeepSeek-V4.1][SM90] Enable NVLink multicast mHC fusi... | @zhongxxxx | open | 2026-12-30 | 2027-01-02 |
| [#79092](https://github.com/vllm-project/vllm/pull/79092) | [Bugfix][ROCm] Fix TurboQuant and UltraQuant continuation pr... | @vito-lin-dev | open | 2026-12-30 | 2027-01-02 |
| [#76375](https://github.com/vllm-project/vllm/pull/76375) | [ROCm][Docs] Install requirements/rocm.txt with uv | @vito-lin-dev | open | 2026-12-21 | 2027-01-02 |
| [#79501](https://github.com/vllm-project/vllm/pull/79501) | [Test] Fix the test_indexer_k tolerance where RoPE cancels | @vito-lin-dev | open | 2027-01-01 | 2027-01-02 |
| [#79494](https://github.com/vllm-project/vllm/pull/79494) | [ROCm][Test] Fix test_mla_backends collection on gfx12 witho... | @vito-lin-dev | draft | 2027-01-01 | 2027-01-02 |
| [#79726](https://github.com/vllm-project/vllm/pull/79726) | [Bugfix] Compute response_end_idx after stripping response_s... | @nakanoh | open | 2027-01-02 | 2027-01-02 |
| [#79719](https://github.com/vllm-project/vllm/pull/79719) | [Perf][KV Offload] Avoid a generator per chunk in BlockRemov... | @mkchen0903-stack | open | 2027-01-02 | 2027-01-02 |
| [#79672](https://github.com/vllm-project/vllm/pull/79672) | [Bugfix][ROCm] Fix GPU hang with FP8 KV cache and a padded h... | @vito-lin-dev | draft | 2027-01-02 | 2027-01-02 |
| [#79724](https://github.com/vllm-project/vllm/pull/79724) | fix(parser): handle malformed ASCII quotes and '=' in Gemma4... | @achrafmarmoul-oss | open | 2027-01-02 | 2027-01-02 |
| [#79701](https://github.com/vllm-project/vllm/pull/79701) | fix(decisions): clamp smart-resize dimensions to factor on t... | @passionworkeer | open | 2027-01-02 | 2027-01-02 |
| [#79632](https://github.com/vllm-project/vllm/pull/79632) | [Bugfix][Multimodal] Sort nested dict keys in MultiModalHash... | @0xKattyEye | open | 2027-01-01 | 2027-01-02 |
| [#79668](https://github.com/vllm-project/vllm/pull/79668) | [Bugfix][NIXL] Record remote disconnect on send_notif failur... | @zupengwang | open | 2027-01-02 | 2027-01-02 |
| [#56953](https://github.com/vllm-project/vllm/pull/56953) | [Perf][KV Offload] Trim direct packed group transfers to eac... | @zupengwang | open | 2026-09-15 | 2027-01-02 |
| [#79720](https://github.com/vllm-project/vllm/pull/79720) | [Bugfix][Structured Output] Don't send unanchored JSON Schem... | @yuecao365 | open | 2027-01-02 | 2027-01-02 |
| [#67950](https://github.com/vllm-project/vllm/pull/67950) | [Bugfix][Spec Decode] Reject token budgets below one decode ... | @weikhor | open | 2026-11-16 | 2027-01-02 |
| [#69008](https://github.com/vllm-project/vllm/pull/69008) | [NIXL] Pair P/D cache groups of different block sizes | @ssghost | closed | 2026-11-20 | 2027-01-02 |
| [#69230](https://github.com/vllm-project/vllm/pull/69230) | [Bugfix][MRV2][Spec Decode] Profile the verify-step logits | @Ar4ikov | open | 2026-11-22 | 2027-01-02 |
| [#79648](https://github.com/vllm-project/vllm/pull/79648) | [Bugfix][Quantization] Require --quantization-config with --... | @Zeknes | open | 2027-01-02 | 2027-01-02 |
| [#79708](https://github.com/vllm-project/vllm/pull/79708) | [Bugfix][Profiler] Preserve short kernel times in the Nsight... | @1clipse | open | 2027-01-02 | 2027-01-02 |
| [#76475](https://github.com/vllm-project/vllm/pull/76475) | [Perf][Multimodal] Fuse Qwen-VL ViT RoPE and preserve contig... | @grYe99 | open | 2026-12-21 | 2027-01-02 |
| [#79718](https://github.com/vllm-project/vllm/pull/79718) | [ROCm][Bugfix] W4A4 MoE: do not clamp SILU experts that conf... | @ahmed-bsod | draft | 2027-01-02 | 2027-01-02 |
| [#73574](https://github.com/vllm-project/vllm/pull/73574) | [ROCm][gfx1250] Plan AITER's persistent MLA decode for the s... | @ahmed-bsod | draft | 2026-12-11 | 2027-01-02 |
| [#79717](https://github.com/vllm-project/vllm/pull/79717) | [ROCm][Perf] HY4.1 Flash: cut five kernel launches per layer... | @ZhengGong-amd | draft | 2027-01-02 | 2027-01-02 |
| [#76101](https://github.com/vllm-project/vllm/pull/76101) | [ROCm][Perf][DSv4.1] amd_kernels route wq_b_rope: wq_b with ... | @whx-sjtu | open | 2026-12-21 | 2027-01-02 |
| [#69542](https://github.com/vllm-project/vllm/pull/69542) | [Bugfix][Quantization] Run CompressedTensorsWNA8Int's declar... | @cpuchip | open | 2026-11-24 | 2027-01-02 |
| [#74934](https://github.com/vllm-project/vllm/pull/74934) | [Perf][Warmup] Shard DeepGEMM JIT warmup across workers | @ZephyrZHU1 | merged | 2026-12-16 | 2027-01-02 |
| [#79663](https://github.com/vllm-project/vllm/pull/79663) | [Refactor][Core] Use PyTorch's current stream and remove the... | @ZJY0516 | merged | 2027-01-02 | 2027-01-02 |
| [#79260](https://github.com/vllm-project/vllm/pull/79260) | [Core] Cache prefixes of hybrid models as snapshots | @Pb314314 | open | 2026-12-31 | 2027-01-02 |
| [#77921](https://github.com/vllm-project/vllm/pull/77921) | [ROCm][Perf][Qwen4Exp] Specialized decode (--monokernel) for... | @ndegirme | draft | 2026-12-25 | 2027-01-02 |
| [#70530](https://github.com/vllm-project/vllm/pull/70530) | [Perf][Inkling2] Fuse the loop message controllers for small... | @devanshi-code18 | open | 2026-11-28 | 2027-01-02 |
| [#67921](https://github.com/vllm-project/vllm/pull/67921) | [CI][Test] Fix flaky test assumptions: reserved test ports a... | @khluu | open | 2026-11-16 | 2027-01-02 |
| [#75980](https://github.com/vllm-project/vllm/pull/75980) | [ROCm][Perf][DSv4.1] Mono: faster decode steps of one to thr... | @amd-Wang-TianLe | open | 2026-12-20 | 2027-01-02 |
| [#78513](https://github.com/vllm-project/vllm/pull/78513) | [MM][Perf] Capture exact encoder token budgets for dots.ocr,... | @Andrushika | open | 2026-12-28 | 2027-01-02 |
| [#79702](https://github.com/vllm-project/vllm/pull/79702) | [Compile] Remove fast_moe_cold_start and use LayerName uncon... | @ZJY0516 | open | 2027-01-02 | 2027-01-02 |
| [#78878](https://github.com/vllm-project/vllm/pull/78878) | [ROCm][Kimi-K3] Support RecoverSSM for KDA speculative decod... | @vllmellm | open | 2026-12-30 | 2027-01-02 |
| [#72279](https://github.com/vllm-project/vllm/pull/72279) | [Qwen4Exp][Quantization] Let checkpoints quantize HyperConne... | @kirillbilchenko | open | 2026-12-06 | 2027-01-02 |
| [#75840](https://github.com/vllm-project/vllm/pull/75840) | [Bugfix][Determinism] Keep fp32 accumulation in unfused addm... | @Thysrael | open | 2026-12-19 | 2027-01-02 |
| [#67816](https://github.com/vllm-project/vllm/pull/67816) | [KV Offload] generic backend for KV cache DRAM offload | @rikvanriel | open | 2026-11-15 | 2027-01-02 |
| [#75696](https://github.com/vllm-project/vllm/pull/75696) | [Model] Add Muse Glimmer 1.5 support | @ruanslv | merged | 2026-12-18 | 2027-01-02 |
| [#79664](https://github.com/vllm-project/vllm/pull/79664) | [Bugfix][ROCm][Attention] Fix gfx950 ZAYA DMA m0 hazard | @pratim994 | open | 2027-01-02 | 2027-01-02 |
| [#78496](https://github.com/vllm-project/vllm/pull/78496) | [Bugfix][KV Offload] Write FileSystemTierManager config.json... | @LinQi0777 | open | 2026-12-28 | 2027-01-02 |
| [#75949](https://github.com/vllm-project/vllm/pull/75949) | [Bugfix][Benchmark] Bound latency prompts by model vocabular... | @yihong-w | merged | 2026-12-20 | 2027-01-02 |
| [#68865](https://github.com/vllm-project/vllm/pull/68865) | [ROCm][Perf][DSpark] Stack the DeepSeek-V4/V4.1 context WKV ... | @ZhengGong-amd | closed | 2026-11-20 | 2027-01-02 |
| [#74854](https://github.com/vllm-project/vllm/pull/74854) | [ROCm][Perf] Add Triton WMMA prefill GEMM for medium batches... | @kxyk99 | open | 2026-12-16 | 2027-01-02 |
| [#79637](https://github.com/vllm-project/vllm/pull/79637) | [ROCm][Perf] W4A16: speed up gfx12x prefill up to 3.6x with ... | @jraw95 | open | 2027-01-02 | 2027-01-02 |
| [#79106](https://github.com/vllm-project/vllm/pull/79106) | [Config][CLI] Migrate VLLM_LOG_MODEL_INSPECTION to --log-mod... | @baisiqi6 | merged | 2026-12-30 | 2027-01-02 |
| [#79560](https://github.com/vllm-project/vllm/pull/79560) | [ROCm][Kimi-K3.1] MI355X TP8 C1 mono decode kernel: matches ... | @Fangzhou-Ai | draft | 2027-01-01 | 2027-01-02 |
| [#78914](https://github.com/vllm-project/vllm/pull/78914) | [Feature][V1][KVConnector] Add MongrelKVConnector for sparse... | @visorcraft | open | 2026-12-30 | 2027-01-01 |
| [#79621](https://github.com/vllm-project/vllm/pull/79621) | [ROCm] Enable RDNA3 W4A16 HIP kernels on gfx1101, gfx1102, g... | @rikvanriel | open | 2027-01-01 | 2027-01-01 |
| [#76049](https://github.com/vllm-project/vllm/pull/76049) | [ROCm][Perf][GLM-5.3-Flash] MonoKernel: MTP verify steps on ... | @amd-Wang-TianLe | draft | 2026-12-20 | 2027-01-01 |
| [#63083](https://github.com/vllm-project/vllm/pull/63083) | [Bugfix][Core] Set TRITON_CACHE_DIR at worker startup so Tri... | @menglcai-amd | open | 2026-10-22 | 2027-01-01 |
| [#72427](https://github.com/vllm-project/vllm/pull/72427) | [Perf][Kernel] Add bounded 40 KiB radix top-k path in persis... | @MoHelmyNY | open | 2026-12-07 | 2027-01-01 |
| [#73138](https://github.com/vllm-project/vllm/pull/73138) | [Kernel][ROCm] Native MXFP6 W6A16 linear kernel for gfx942 (... | @Koyingtw | open | 2026-12-09 | 2027-01-01 |
| [#79596](https://github.com/vllm-project/vllm/pull/79596) | [KV Offload] Fail fast on disk mode without pinned staging | @rikvanriel | open | 2027-01-01 | 2027-01-01 |
| [#79303](https://github.com/vllm-project/vllm/pull/79303) | [ROCm][Kernel] Add FlyDSL fractional_q4 linear kernels for R... | @big-yellow-duck | draft | 2026-12-31 | 2027-01-01 |
| [#79181](https://github.com/vllm-project/vllm/pull/79181) | [Bugfix][Core] Defer worker group SIGTERM and drain committe... | @abhiksark | open | 2026-12-30 | 2027-01-01 |
| [#78932](https://github.com/vllm-project/vllm/pull/78932) | [Bugfix][ROCm] Skip backends without logits_soft_cap support... | @abhiksark | open | 2026-12-30 | 2027-01-01 |
| [#78997](https://github.com/vllm-project/vllm/pull/78997) | [Bugfix][SpecDecode] Propagate is_padding in draft speculato... | @abhiksark | open | 2026-12-30 | 2027-01-01 |
| [#79019](https://github.com/vllm-project/vllm/pull/79019) | [Bugfix][ROCm] Prune KDA intra_sub_intra autotune warps by t... | @abhiksark | open | 2026-12-30 | 2027-01-01 |
| [#78717](https://github.com/vllm-project/vllm/pull/78717) | [Dependency] Upgrade FlashInfer to 0.7.8.post1 | @feih-nv | merged | 2026-12-29 | 2027-01-01 |
| [#77406](https://github.com/vllm-project/vllm/pull/77406) | [Bugfix][Core] Skip the decode step in admission when prefil... | @rebel-jinhwan | merged | 2026-12-24 | 2027-01-01 |
| [#79247](https://github.com/vllm-project/vllm/pull/79247) | [Perf][ROCm][Qwen4Exp] No Triton JIT during serving for QSA ... | @haoshan98 | open | 2026-12-31 | 2027-01-01 |
| [#67388](https://github.com/vllm-project/vllm/pull/67388) | [ROCm][Perf] W4A16: deferred-scale bf16 kernel for gfx1151 d... | @Koyingtw | open | 2026-11-13 | 2027-01-01 |
| [#74717](https://github.com/vllm-project/vllm/pull/74717) | [Perf] Refreeze GC on non-rocm Platforms for Clean Shutdown | @alex-jw-brooks | merged | 2026-12-15 | 2027-01-01 |
| [#67971](https://github.com/vllm-project/vllm/pull/67971) | [Bugfix][ROCm] Make FlexAttention paged mask batch invariant... | @Koyingtw | open | 2026-11-16 | 2027-01-01 |
| [#69686](https://github.com/vllm-project/vllm/pull/69686) | [ROCm][RDNA][MoE] Hybrid W4A16 MoE: Triton 3.9 prep | @stoivonen-amd | open | 2026-11-24 | 2027-01-01 |
| [#74496](https://github.com/vllm-project/vllm/pull/74496) | [ROCm][Perf] Add group-aligned int4 W4A16 fast path in fused... | @kxyk99 | merged | 2026-12-15 | 2027-01-01 |
| [#79361](https://github.com/vllm-project/vllm/pull/79361) | [Refactor][KV Offload] Use public accessors across internal ... | @6Riemann9 | merged | 2026-12-31 | 2027-01-01 |
| [#78508](https://github.com/vllm-project/vllm/pull/78508) | [Perf][KV Offload] Skip idle write-candidate tracking and pr... | @Jad-yehya | merged | 2026-12-28 | 2027-01-01 |
| [#74054](https://github.com/vllm-project/vllm/pull/74054) | [Perf][Spec Decode] Skip draft sampling at K=0 in full CUDA ... | @QinXi-ai | open | 2026-12-13 | 2027-01-01 |
| [#71377](https://github.com/vllm-project/vllm/pull/71377) | [Perf][Mamba2] Fuse grouped gated RMSNorm for rank-local ten... | @jeremylyn0001-sudo | open | 2026-12-02 | 2027-01-01 |
| [#76697](https://github.com/vllm-project/vllm/pull/76697) | [Refactor][MRV2] Let each component release its own CUDA gra... | @yiz-liu | merged | 2026-12-22 | 2027-01-01 |
| [#42903](https://github.com/vllm-project/vllm/pull/42903) | [Bugfix][kv_offload] Skip reallocated GPU blocks in eager Si... | @alexbi29 | open | 2026-05-18 | 2027-01-01 |
| [#79533](https://github.com/vllm-project/vllm/pull/79533) | [ROCm][Bugfix] Fix int32 token-offset overflow across Kimi-K... | @zabr1314 | open | 2027-01-01 | 2027-01-01 |
| [#79524](https://github.com/vllm-project/vllm/pull/79524) | [ROCm][Bugfix] Fix int32 pointer offset overflow (>87K token... | @zabr1314 | open | 2027-01-01 | 2027-01-01 |
| [#76913](https://github.com/vllm-project/vllm/pull/76913) | [Hardware] Admit sm_110 (Thor) into SM100-family build and r... | @idemetriss | merged | 2026-12-22 | 2027-01-01 |
| [#79362](https://github.com/vllm-project/vllm/pull/79362) | [Perf][KV Offload] Transfer commit pins directly and batch f... | @6Riemann9 | merged | 2026-12-31 | 2027-01-01 |
| [#78797](https://github.com/vllm-project/vllm/pull/78797) | [Bugfix][KV Offload] Protect pending stores from unordered M... | @1ucayu | merged | 2026-12-29 | 2027-01-01 |
| [#78591](https://github.com/vllm-project/vllm/pull/78591) | [Bugfix][KV Offload] Inherit backpressure defaults in second... | @junli1026 | merged | 2026-12-29 | 2027-01-01 |
| [#79021](https://github.com/vllm-project/vllm/pull/79021) | [Perf][KV Offload] Skip store trigger evaluation until the n... | @xiandan-erizo | merged | 2026-12-30 | 2027-01-01 |
| [#78983](https://github.com/vllm-project/vllm/pull/78983) | [Metrics][NixlConnector] Track KV transfer request preparati... | @zhou-yuhan | merged | 2026-12-30 | 2027-01-01 |
| [#77932](https://github.com/vllm-project/vllm/pull/77932) | [Docs][KV Offload] Say when to send the CPU cache hints | @sohom-cs | merged | 2026-12-25 | 2027-01-01 |
| [#79471](https://github.com/vllm-project/vllm/pull/79471) | [Test][DSv4.1] Allow host reads in StepRecorder._record unde... | @hlin99 | merged | 2027-01-01 | 2027-01-01 |
| [#76906](https://github.com/vllm-project/vllm/pull/76906) | [Bugfix][Spec Decode] Clear padded input IDs before standalo... | @tgghzyh | merged | 2026-12-22 | 2026-12-31 |
| [#77936](https://github.com/vllm-project/vllm/pull/77936) | [Perf][KV Offload] Grant the retain leases of a request in o... | @sohom-cs | merged | 2026-12-25 | 2026-12-31 |
| [#57506](https://github.com/vllm-project/vllm/pull/57506) | [Test][KV Offload] Keep CPU rows alive after store-handler s... | @Alex-ai-future | merged | 2026-09-18 | 2026-12-31 |
| [#78940](https://github.com/vllm-project/vllm/pull/78940) | [Perf][KV Offload] Send one BlockStored for chunks that foll... | @sohom-cs | merged | 2026-12-30 | 2026-12-31 |
| [#77393](https://github.com/vllm-project/vllm/pull/77393) | [Bugfix][KV Offload] Count requests with a failed promotion ... | @sohom-cs | merged | 2026-12-24 | 2026-12-31 |
| [#79317](https://github.com/vllm-project/vllm/pull/79317) | [KV Offload] Record transfer metrics directly in OffloadingS... | @HerronWonder | merged | 2026-12-31 | 2026-12-31 |
| [#79155](https://github.com/vllm-project/vllm/pull/79155) | [Bugfix][KV Offload] Remove is_landing and claim demanded ke... | @yourskenny | merged | 2026-12-30 | 2026-12-31 |
| [#78273](https://github.com/vllm-project/vllm/pull/78273) | [Bugfix][KV Offload] Store the sliding window at the last al... | @drakosha | merged | 2026-12-27 | 2026-12-31 |
| [#74824](https://github.com/vllm-project/vllm/pull/74824) | [Bugfix][KV Offload] Publish replicated FS files from one wr... | @Alex-ai-future | merged | 2026-12-16 | 2026-12-31 |
| [#79158](https://github.com/vllm-project/vllm/pull/79158) | [KV Offload] Support store_trigger="on_preemption" in FSOffl... | @Mengmj | merged | 2026-12-30 | 2026-12-31 |
| [#79134](https://github.com/vllm-project/vllm/pull/79134) | [Bugfix][KV Offload] Fix wrong output when a Mamba state is ... | @Andrushika | merged | 2026-12-30 | 2026-12-31 |
| [#79359](https://github.com/vllm-project/vllm/pull/79359) | [Bugfix][MoE] Keep current_stream() in step around the share... | @stefankoncarevic | merged | 2026-12-31 | 2026-12-31 |
| [#79049](https://github.com/vllm-project/vllm/pull/79049) | [CI][ROCm] Mirror Weight Reload Refit on AMD | @stefankoncarevic | merged | 2026-12-30 | 2026-12-31 |
| [#70395](https://github.com/vllm-project/vllm/pull/70395) | [Bugfix] FP8: keep layers inside modules_to_not_convert modu... | @nikheal2 | merged | 2026-11-27 | 2026-12-31 |
| [#78510](https://github.com/vllm-project/vllm/pull/78510) | [Perf][MoE] Tune batch-invariant Qwen3-30B FP8 on Hopper | @amazingljd | merged | 2026-12-28 | 2026-12-31 |
| [#78248](https://github.com/vllm-project/vllm/pull/78248) | [Bugfix][Kernel] Fix Triton GDN prefill crash when sequences... | @amazingljd | merged | 2026-12-27 | 2026-12-31 |
| [#77326](https://github.com/vllm-project/vllm/pull/77326) | [Spec Decode][DSv4.1] Support adaptive verification in the s... | @ai-jz | merged | 2026-12-23 | 2026-12-31 |
| [#77359](https://github.com/vllm-project/vllm/pull/77359) | [KV Offload] Validate remaining offload options at startup | @Heman10x-NGU | merged | 2026-12-24 | 2026-12-31 |
| [#63471](https://github.com/vllm-project/vllm/pull/63471) | [Bugfix][GLM] Preserve kpool history at unaligned prefill bo... | @Loken-Lau | merged | 2026-10-24 | 2026-12-31 |
| [#79058](https://github.com/vllm-project/vllm/pull/79058) | [Feature][MoE] Use device-neutral streams for shared-expert ... | @stormchasingg | merged | 2026-12-30 | 2026-12-31 |
| [#78515](https://github.com/vllm-project/vllm/pull/78515) | [Bugfix][ROCm] Do not treat gfx1201 as SM120 in get_paged_mq... | @vito-lin-dev | merged | 2026-12-28 | 2026-12-31 |
| [#75250](https://github.com/vllm-project/vllm/pull/75250) | [CI][CP] Refactor nightly context parallel tests and remove ... | @pisceskkk | merged | 2026-12-17 | 2026-12-31 |
| [#78970](https://github.com/vllm-project/vllm/pull/78970) | [Core][Platform] Unify VMM driver dispatch via Platform.get_... | @Angazenn | merged | 2026-12-30 | 2026-12-31 |
| [#71502](https://github.com/vllm-project/vllm/pull/71502) | [Frontend][DeepSeek-V4.1] Use the prefix token cache in the ... | @whx-sjtu | merged | 2026-12-03 | 2026-12-31 |
| [#78961](https://github.com/vllm-project/vllm/pull/78961) | [CI][Test] Drop stale num_cpu_blocks assertion from test_eng... | @chaojun-zhang | merged | 2026-12-30 | 2026-12-31 |
| [#75182](https://github.com/vllm-project/vllm/pull/75182) | [Bugfix][Model] Load Qwen3.5 pooling checkpoints saved by Tr... | @nimdrak | merged | 2026-12-17 | 2026-12-30 |
| [#78165](https://github.com/vllm-project/vllm/pull/78165) | [Bugfix][Build] Honor explicit non-ROCm wheel variants on RO... | @conboy | merged | 2026-12-27 | 2026-12-30 |
| [#72566](https://github.com/vllm-project/vllm/pull/72566) | [Bugfix] Limit the KV-sizing spread step to max_num_active_s... | @indivats | merged | 2026-12-07 | 2026-12-30 |
| [#69825](https://github.com/vllm-project/vllm/pull/69825) | [ROCm][Build] Declare every file hipify writes as a byproduc... | @Shan2L | merged | 2026-11-25 | 2026-12-30 |
| [#59221](https://github.com/vllm-project/vllm/pull/59221) | [ROCm][Perf][GLM-5.3-Flash] Enable AITER fused shared expert... | @jin-amd | merged | 2026-09-29 | 2026-12-30 |
| [#77452](https://github.com/vllm-project/vllm/pull/77452) | [Platform] Drop hard-coded device check in Mamba aligned sta... | @yzeyu71 | merged | 2026-12-24 | 2026-12-30 |
| [#77515](https://github.com/vllm-project/vllm/pull/77515) | [ROCm] Bump AITER to v0.1.33, installed from AMD's release w... | @bogdan-petkovic | merged | 2026-12-24 | 2026-12-30 |
| [#78245](https://github.com/vllm-project/vllm/pull/78245) | [Bugfix][PCP][Spec Decode] Fix MTP with prefill context and ... | @chao-xu-spec | merged | 2026-12-27 | 2026-12-30 |
| [#73233](https://github.com/vllm-project/vllm/pull/73233) | [ROCm] Enable HY4 Flash on gfx942 (MI300X / MI325X) | @kevinwang-gfx9 | merged | 2026-12-10 | 2026-12-30 |
| [#78586](https://github.com/vllm-project/vllm/pull/78586) | [ROCm][Bugfix][RL] Re-shuffle AITER MegaMoE weights in place... | @aoshen02 | merged | 2026-12-29 | 2026-12-29 |
| [#78201](https://github.com/vllm-project/vllm/pull/78201) | [ROCm][DSv4.1] Engram HIP VMM host table: find the GPU's NUM... | @whx-sjtu | merged | 2026-12-27 | 2026-12-29 |
| [#62666](https://github.com/vllm-project/vllm/pull/62666) | [ROCm][Perf] Extend ROCM_SEGMENTED_ATTN to D=512 for Gemma 4 | @big-yellow-duck | merged | 2026-10-20 | 2026-12-29 |
| [#69501](https://github.com/vllm-project/vllm/pull/69501) | [Bugfix][ROCm] Pad K to 64 in the hipBLASLt per-token FP8 li... | @frida-andersson | merged | 2026-11-23 | 2026-12-29 |
| [#67507](https://github.com/vllm-project/vllm/pull/67507) | [ROCm][Bugfix][Kimi-K3.1] Let the DSpark draft start on gfx9... | @xaguilar-amd | merged | 2026-11-13 | 2026-12-29 |
| [#78584](https://github.com/vllm-project/vllm/pull/78584) | [KV Connector][MooncakeStore] Add opt-in canonical_kv for on... | @aoshen02 | merged | 2026-12-29 | 2026-12-29 |
| [#72178](https://github.com/vllm-project/vllm/pull/72178) | [Bugfix][ROCm] Keep HIPBMM FP8 eligible with --linear-backen... | @gwokhou | merged | 2026-12-06 | 2026-12-26 |
| [#78001](https://github.com/vllm-project/vllm/pull/78001) | [Bugfix][RL][DSv4] Only record loaded_params when EP rank wr... | @aoshen02 | merged | 2026-12-26 | 2026-12-26 |
| [#77968](https://github.com/vllm-project/vllm/pull/77968) | [Bugfix][RL][ROCm] Refill amd_kernels handles and derived te... | @aoshen02 | merged | 2026-12-26 | 2026-12-26 |
| [#64465](https://github.com/vllm-project/vllm/pull/64465) | [Bugfix][CuMem] Retry the host backup copy in wake_up | @fuhefei | merged | 2026-10-29 | 2026-12-26 |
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

## sglang (Upstream Watch)
Repo: `sgl-project/sglang` | Last collected: 2027-01-02T14:54:47Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#64186](https://github.com/sgl-project/sglang/pull/64186) | fix(kernels): bound-check conv-state indices in causal_conv1... | @lhy-dcf | open | 2027-01-02 | 2027-01-02 |
| [#61927](https://github.com/sgl-project/sglang/pull/61927) | [Perf] vlm: Add unified deferred GPU image preprocessing pro... | @mickqian | open | 2026-12-26 | 2027-01-02 |
| [#62260](https://github.com/sgl-project/sglang/pull/62260) | [Fix] function_call: Preserve invalid Pythonic tool calls | @LightRadiance | open | 2026-12-28 | 2027-01-02 |
| [#64185](https://github.com/sgl-project/sglang/pull/64185) | [Fix] function_call: Gate Granite streaming tags on active c... | @hunt337 | open | 2027-01-02 | 2027-01-02 |
| [#64184](https://github.com/sgl-project/sglang/pull/64184) | fix(kernels): validate quant_type and dispatch shapes in ggm... | @lhy-dcf | open | 2027-01-02 | 2027-01-02 |
| [#49668](https://github.com/sgl-project/sglang/pull/49668) | [Refactor] moe: Unify MoE router GEMM behind shared RouterGa... | @Ant39140 | open | 2026-11-10 | 2027-01-02 |
| [#64183](https://github.com/sgl-project/sglang/pull/64183) | [Fix] benchmark: Preserve formulas in OCR HTML reports | @williamwangpeng64-tech | open | 2027-01-02 | 2027-01-02 |
| [#58946](https://github.com/sgl-project/sglang/pull/58946) | [Fix] multimodal: Preserve MediaBudgetExceeded in media snap... | @PrimaLuz | open | 2026-12-17 | 2027-01-02 |
| [#63320](https://github.com/sgl-project/sglang/pull/63320) | [Feat] diffusion: Add background copies for layerwise offloa... | @rwang5203 | open | 2026-12-30 | 2027-01-02 |
| [#64182](https://github.com/sgl-project/sglang/pull/64182) | fix(dsv4): bound-check out_loc in fused_k_norm_rope_flashmla... | @lhy-dcf | open | 2027-01-02 | 2027-01-02 |
| [#63745](https://github.com/sgl-project/sglang/pull/63745) | [Perf] qwen3: Run the last layer's prefill MLP on last token... | @jaewie | open | 2027-01-01 | 2027-01-02 |
| [#63934](https://github.com/sgl-project/sglang/pull/63934) | [Fix] [AMD] kvcache: Accept either float8_e4m3fn NaN in pref... | @littlecutebird | open | 2027-01-01 | 2027-01-02 |
| [#63046](https://github.com/sgl-project/sglang/pull/63046) | [Perf] [NVIDIA] dsv41: SM90 MoE kernels with fused communica... | @huaiyu-jiang | open | 2026-12-30 | 2027-01-02 |
| [#64181](https://github.com/sgl-project/sglang/pull/64181) | fix(kernels): validate K, row, and quant_type in ggml mul_ma... | @lhy-dcf | open | 2027-01-02 | 2027-01-02 |
| [#64180](https://github.com/sgl-project/sglang/pull/64180) | fix(kernels): validate quant_type and declared shape in ggml... | @lhy-dcf | open | 2027-01-02 | 2027-01-02 |
| [#63668](https://github.com/sgl-project/sglang/pull/63668) | [Perf] [NVIDIA] speculative: Fuse the seeded draft draw into... | @jaewie | open | 2026-12-31 | 2027-01-02 |
| [#43009](https://github.com/sgl-project/sglang/pull/43009) | [Feat] deepseek-v4: Rebuild the evicted SWA window on a cach... | @vincentzed | open | 2026-10-07 | 2027-01-02 |
| [#64179](https://github.com/sgl-project/sglang/pull/64179) | fix(kernels): validate pad_slot_id in causal_conv1d_fwd befo... | @lhy-dcf | open | 2027-01-02 | 2027-01-02 |
| [#64178](https://github.com/sgl-project/sglang/pull/64178) | fix(kernels): validate dst2src_map bounds in shuffle_rows be... | @lhy-dcf | open | 2027-01-02 | 2027-01-02 |
| [#55082](https://github.com/sgl-project/sglang/pull/55082) | [Fix] rl: Flush KV cache before pausing KV memory saver and ... | @OttaL | open | 2026-12-03 | 2027-01-02 |
| [#64177](https://github.com/sgl-project/sglang/pull/64177) | fix(kernels): validate batch indices in apply_token_bitmask_... | @lhy-dcf | open | 2027-01-02 | 2027-01-02 |
| [#64176](https://github.com/sgl-project/sglang/pull/64176) | [Perf] model_loader: Stage sharded-state copies through chun... | @zakoverflow | open | 2027-01-02 | 2027-01-02 |
| [#62674](https://github.com/sgl-project/sglang/pull/62674) | [Fix] disaggregation: Refuse MXFP8 draft KV whose scales PD ... | @jlee5814 | open | 2026-12-29 | 2027-01-02 |
| [#61881](https://github.com/sgl-project/sglang/pull/61881) | [Feat] mem_cache/disagg: Add hybrid SWA KV pools, PD SWA adm... | @JustinTong0323 | open | 2026-12-26 | 2027-01-02 |
| [#63807](https://github.com/sgl-project/sglang/pull/63807) | [Perf] [MLU] attention: Avoid redundant index casts in MLA a... | @chenxb002 | open | 2027-01-01 | 2027-01-02 |
| [#64169](https://github.com/sgl-project/sglang/pull/64169) | [Fix] mamba: bound-check causal_conv1d conv-state indices | @Li-Jicheng | draft | 2027-01-02 | 2027-01-02 |
| [#51413](https://github.com/sgl-project/sglang/pull/51413) | [Fix] fla: Keep sequence ids of empty sequences in chunk ind... | @lkhun9311 | merged | 2026-11-19 | 2027-01-02 |
| [#56769](https://github.com/sgl-project/sglang/pull/56769) | [Fix] hicache: fix non-contiguous HiCacheFile._get_file read... | @Hilbert0Ron0Anjou | merged | 2026-12-09 | 2027-01-02 |
| [#55641](https://github.com/sgl-project/sglang/pull/55641) | [Fix] hicache/hf3fs: Key storage pages by pipeline stage | @Ankit1478 | merged | 2026-12-05 | 2027-01-02 |
| [#44170](https://github.com/sgl-project/sglang/pull/44170) | [Fix] memory: Reserve the symmetric-memory prealloc out of t... | @huangxiaobai-ydmy | merged | 2026-10-14 | 2027-01-02 |
| [#35683](https://github.com/sgl-project/sglang/pull/35683) | [Fix] jit-kernel: Forward an explicit CXX to nvcc via -ccbin | @hoteye-go | merged | 2026-08-20 | 2027-01-02 |
| [#55640](https://github.com/sgl-project/sglang/pull/55640) | [Fix] hicache/eic: Key storage pages by pipeline stage | @Ankit1478 | merged | 2026-12-05 | 2027-01-02 |
| [#55173](https://github.com/sgl-project/sglang/pull/55173) | [Fix] rust-server: Pass max_output_tokens through to the cha... | @yunweili3 | merged | 2026-12-04 | 2027-01-02 |
| [#49515](https://github.com/sgl-project/sglang/pull/49515) | [Feat] kv-cache: Mooncake v2 adds statistics for bandwidth a... | @hhy-seven | merged | 2026-11-10 | 2027-01-02 |
| [#61579](https://github.com/sgl-project/sglang/pull/61579) | [Fix] mem_cache: Wait for fenced write-back acks before host... | @paolagiagnorio576-dot | merged | 2026-12-25 | 2027-01-02 |
| [#41290](https://github.com/sgl-project/sglang/pull/41290) | [Test] sampling: Count each sample in overlapped penalty ste... | @sohom-cs | merged | 2026-09-25 | 2027-01-02 |
| [#44448](https://github.com/sgl-project/sglang/pull/44448) | [Fix] [NVIDIA] allreduce: Stage VMM graph inputs in CustomAl... | @adi-suresh01 | merged | 2026-10-15 | 2027-01-02 |
| [#47050](https://github.com/sgl-project/sglang/pull/47050) | [Feat] bench: Add timed-trace replay to sglang-bench | @roG0d | merged | 2026-10-28 | 2027-01-02 |
| [#36401](https://github.com/sgl-project/sglang/pull/36401) | [Test] deterministic: Run the radix_cache mode in CI | @mosya415 | merged | 2026-08-26 | 2027-01-02 |
| [#62236](https://github.com/sgl-project/sglang/pull/62236) | [Fix] [NVIDIA] kda: Fix race that can deadlock the PTX KDA p... | @tyler-utah | merged | 2026-12-27 | 2027-01-02 |
| [#55804](https://github.com/sgl-project/sglang/pull/55804) | [Fix] speculative: Raise a clear error when topk or draft to... | @elvern18 | merged | 2026-12-06 | 2027-01-02 |
| [#42488](https://github.com/sgl-project/sglang/pull/42488) | [Fix] hicache: Continue eviction after a failed file unlink | @apex-mochen | merged | 2026-10-04 | 2027-01-02 |
| [#48965](https://github.com/sgl-project/sglang/pull/48965) | [Fix] gemma4: Keep brackets inside strings in nested tool-ca... | @tianjiaoliu-google | merged | 2026-11-06 | 2027-01-02 |
| [#28196](https://github.com/sgl-project/sglang/pull/28196) | [Fix] spec: Don't inherit target quantization for an unquant... | @Sunt-ing | merged | 2026-06-14 | 2027-01-02 |
| [#47953](https://github.com/sgl-project/sglang/pull/47953) | [Perf] diffusion: Cache FLUX.2 Klein reference K/V across st... | @kevin-mii | open | 2026-11-02 | 2027-01-02 |
| [#56939](https://github.com/sgl-project/sglang/pull/56939) | [Perf] [AMD] diffusion/ideogram: Optimize Ideogram 4.6 dev o... | @kevin-mii | merged | 2026-12-10 | 2027-01-02 |
| [#61200](https://github.com/sgl-project/sglang/pull/61200) | [Feat] [AMD] deepseek_v4: Add monokernel hooks for the DSpar... | @kkHuang-amd | open | 2026-12-24 | 2027-01-02 |
| [#59371](https://github.com/sgl-project/sglang/pull/59371) | [Fix] deepseek-v4.1: Capture request-local indexer top-k for... | @Zhichenzzz | open | 2026-12-18 | 2027-01-02 |
| [#63875](https://github.com/sgl-project/sglang/pull/63875) | [Perf] [AMD] quantization: Enable native 1x32 MXFP8 dense GE... | @matthewygf | open | 2027-01-01 | 2027-01-02 |
| [#58567](https://github.com/sgl-project/sglang/pull/58567) | [Feat] [NPU] minimax: Support M3.1 Flash with ModelSlim MXFP... | @JinyanYi | open | 2026-12-16 | 2027-01-02 |
| [#60074](https://github.com/sgl-project/sglang/pull/60074) | [Perf] [NVIDIA] gdn: Add SM90 low-rank W=4 Tensor Core Trito... | @mearod | open | 2026-12-21 | 2027-01-02 |
| [#63650](https://github.com/sgl-project/sglang/pull/63650) | [Fix] [AMD] speculative: Honour explicit speculative_use_rej... | @zupengwang | open | 2026-12-31 | 2027-01-02 |
| [#63871](https://github.com/sgl-project/sglang/pull/63871) | [Perf] diffusion: Fuse BF16 SwiGLU for MiniMax-H3, Z-Image a... | @BBuf | open | 2027-01-01 | 2027-01-02 |
| [#51915](https://github.com/sgl-project/sglang/pull/51915) | [Fix] scheduler: Keep chunked prefill cuts on the QSA compre... | @eppaneamd | open | 2026-11-20 | 2027-01-02 |
| [#52822](https://github.com/sgl-project/sglang/pull/52822) | [Perf] [NVIDIA] attention: Add opt-in FlashTopK prefill inde... | @Ma1oneZhang | open | 2026-11-24 | 2027-01-02 |
| [#61230](https://github.com/sgl-project/sglang/pull/61230) | [Perf] [NVIDIA] moe: Fuse FP32 router gate GEMM with biased ... | @mearod | open | 2026-12-24 | 2027-01-02 |
| [#60810](https://github.com/sgl-project/sglang/pull/60810) | [Fix] diffusion: Allocate MiniMax-H3 AdaLN cache slabs outsi... | @GitHubAlterd | merged | 2026-12-23 | 2027-01-02 |
| [#48396](https://github.com/sgl-project/sglang/pull/48396) | [Feat] [AMD] kv-shard: Support GLM DSA KV cache sharding on ... | @AMD-yanfeiwang | open | 2026-11-04 | 2027-01-02 |
| [#64102](https://github.com/sgl-project/sglang/pull/64102) | [Perf] [AMD] aiter: Fuse decode KV indptr prefix sum with to... | @BiboyQG | open | 2027-01-02 | 2027-01-02 |
| [#64092](https://github.com/sgl-project/sglang/pull/64092) | [Refactor] diffusion: Simplify and deduplicate auto-residenc... | @mickqian | merged | 2027-01-02 | 2027-01-02 |
| [#55944](https://github.com/sgl-project/sglang/pull/55944) | [Perf] [AMD] attention: Add a gfx950 split-KV kernel for cau... | @hsthe29 | open | 2026-12-07 | 2027-01-02 |
| [#64047](https://github.com/sgl-project/sglang/pull/64047) | [Fix] [AMD] qwen3_5: Pass the input width to the GDN FP8 pre... | @BBuf | merged | 2027-01-02 | 2027-01-02 |
| [#63855](https://github.com/sgl-project/sglang/pull/63855) | [Fix] diffusion: Preserve Spectrum config with CLI overrides | @williamwangpeng64-tech | merged | 2027-01-01 | 2027-01-02 |
| [#59716](https://github.com/sgl-project/sglang/pull/59716) | [Perf] models: Enable fused RoPE+KV store for Qwen2, Qwen2-M... | @AasheeshT | open | 2026-12-19 | 2027-01-02 |
| [#55528](https://github.com/sgl-project/sglang/pull/55528) | [Perf] [NVIDIA] qsa: Run Qwen4-35B-A3B sparse prefill throug... | @huaiyu-jiang | open | 2026-12-05 | 2027-01-02 |
| [#63685](https://github.com/sgl-project/sglang/pull/63685) | [Perf] [Ascend] attention: Capture DeepSeek-V4.1 static veri... | @xiedeyantu | merged | 2026-12-31 | 2027-01-02 |
| [#58316](https://github.com/sgl-project/sglang/pull/58316) | [Perf] [AMD] deepseek-v4.1: Opt-in fused mHC boundary on gfx... | @JoursBleu | open | 2026-12-15 | 2027-01-02 |
| [#58315](https://github.com/sgl-project/sglang/pull/58315) | [Fix] [AMD] deepseek-v4: Serve FP8 C4-indexer logits from th... | @JoursBleu | open | 2026-12-15 | 2027-01-02 |
| [#63521](https://github.com/sgl-project/sglang/pull/63521) | [Feat] diffusion: Support optional 1080p Preview refinement ... | @niehen6174 | merged | 2026-12-31 | 2027-01-02 |
| [#56629](https://github.com/sgl-project/sglang/pull/56629) | [Feat] nex_n3: Add Nex-N3 support | @sgwhat | open | 2026-12-09 | 2027-01-02 |
| [#60297](https://github.com/sgl-project/sglang/pull/60297) | [Perf] activation: Add JIT unary kernels for NewGELU and Qui... | @VitalyAnkh | merged | 2026-12-21 | 2027-01-02 |
| [#61883](https://github.com/sgl-project/sglang/pull/61883) | [Feat] dsa/spec/cg: Add 1M DSA indexer chunking, breakable p... | @JustinTong0323 | open | 2026-12-26 | 2027-01-02 |
| [#64076](https://github.com/sgl-project/sglang/pull/64076) | [Fix] startup-log: Drop false NUMA warnings and repeated sta... | @merrymercy | merged | 2027-01-02 | 2027-01-02 |
| [#63339](https://github.com/sgl-project/sglang/pull/63339) | [Perf] [AMD] runner: Elide unpadded-bucket MoE row-count fil... | @abhiksark | open | 2026-12-30 | 2027-01-02 |
| [#63192](https://github.com/sgl-project/sglang/pull/63192) | [Perf] [AMD] kernels/gemm: Expand gfx950 small-M FP8 block-s... | @abhiksark | open | 2026-12-30 | 2027-01-02 |
| [#63128](https://github.com/sgl-project/sglang/pull/63128) | [Perf] [AMD] dsv4/cp: Enable prefill, CP gather, and strided... | @abhiksark | open | 2026-12-30 | 2027-01-02 |
| [#63382](https://github.com/sgl-project/sglang/pull/63382) | [Refactor] [NVIDIA] kernels: harden Diffusion and Multimodal... | @DarkSharpness | draft | 2026-12-31 | 2027-01-02 |
| [#64011](https://github.com/sgl-project/sglang/pull/64011) | [Fix] diffusion: Harden kernel host boundaries, HIP/SM gates... | @BBuf | open | 2027-01-02 | 2027-01-02 |
| [#64086](https://github.com/sgl-project/sglang/pull/64086) | [Perf] [AMD] diffusion/attention: Scale Ulysses peer stores ... | @chuyeh | open | 2027-01-02 | 2027-01-02 |
| [#51226](https://github.com/sgl-project/sglang/pull/51226) | [Chore] [AMD] docker: Remove the ROCm 7.0 stages from rocm.D... | @bingxche | merged | 2026-11-18 | 2027-01-02 |
| [#62847](https://github.com/sgl-project/sglang/pull/62847) | [Fix] [AMD] quick-reduce: Keep IPC buffers live across JIT t... | @zx3xyy | open | 2026-12-29 | 2027-01-02 |
| [#48768](https://github.com/sgl-project/sglang/pull/48768) | [Perf] [AMD] diffusion: Let aiter RMSNorm read strided Q/K r... | @yichiche | merged | 2026-11-06 | 2027-01-02 |
| [#55771](https://github.com/sgl-project/sglang/pull/55771) | [Fix] rocm: Install tml-renderers with the ROCm extras | @sahirema | open | 2026-12-06 | 2027-01-02 |
| [#59417](https://github.com/sgl-project/sglang/pull/59417) | [Perf] diffusion: Keep the Ulysses all-to-all in the graph t... | @chuyeh | merged | 2026-12-18 | 2027-01-02 |
| [#55565](https://github.com/sgl-project/sglang/pull/55565) | [Feat] [SM80] deepseek_v4: Add a Triton sparse MLA kernel fo... | @syang-genai | open | 2026-12-05 | 2027-01-02 |
| [#43360](https://github.com/sgl-project/sglang/pull/43360) | [Feat] [AMD] fp4: Select the Quark MXFP4 dense GEMM with --f... | @vorapolsiloai | open | 2026-10-09 | 2027-01-02 |
| [#47154](https://github.com/sgl-project/sglang/pull/47154) | [Perf] [AMD] qwen3_5: Fuse add+RMSNorm and the attention out... | @vorapolsiloai | draft | 2026-10-28 | 2027-01-02 |
| [#43785](https://github.com/sgl-project/sglang/pull/43785) | [Perf] [AMD] qwen3_5: Pack GDN in_proj_qkvz+ba into one AITE... | @vorapolsiloai | open | 2026-10-12 | 2027-01-02 |
| [#51249](https://github.com/sgl-project/sglang/pull/51249) | [Perf] [AMD] kimi-k3.1: Run decode GEMMs from a per-M kernel... | @AMD-yanfeiwang | open | 2026-11-18 | 2027-01-02 |
| [#59053](https://github.com/sgl-project/sglang/pull/59053) | [Feat] [AMD] dsa: Enable gfx950 native MXFP4 KV-cache for GL... | @long10024070 | open | 2026-12-17 | 2027-01-02 |
| [#62303](https://github.com/sgl-project/sglang/pull/62303) | [Test] [AMD] deepseek-v4: Publish the CP rank in the prefill... | @bingxche | merged | 2026-12-28 | 2027-01-02 |
| [#62300](https://github.com/sgl-project/sglang/pull/62300) | [Test] [AMD] ci: Make the AMD suites run or skip correctly o... | @bingxche | merged | 2026-12-28 | 2027-01-01 |
| [#63622](https://github.com/sgl-project/sglang/pull/63622) | [Perf] diffusion/magi2: Direct NVLink EP2/4/8, MoE workspace... | @BBuf | merged | 2026-12-31 | 2027-01-01 |
| [#58964](https://github.com/sgl-project/sglang/pull/58964) | [Perf] [AMD] inkling2: Add opt-in BF16 expert-parallel combi... | @vorapolsiloai | merged | 2026-12-17 | 2027-01-01 |
| [#62299](https://github.com/sgl-project/sglang/pull/62299) | [Fix] [AMD] attention: Decode DeepSeek-V4 with the Triton ke... | @bingxche | merged | 2026-12-28 | 2027-01-01 |
| [#63040](https://github.com/sgl-project/sglang/pull/63040) | [Perf] [AMD] qsa: Run FP8 sparse decode on a gfx950 Gluon ke... | @raikonenfnu | merged | 2026-12-30 | 2027-01-01 |
| [#63559](https://github.com/sgl-project/sglang/pull/63559) | [Fix] quant: support Bailing V3 CSA with mixed FP8/MXFP4 and... | @JustinTong0323 | merged | 2026-12-31 | 2027-01-01 |
| [#63442](https://github.com/sgl-project/sglang/pull/63442) | [Fix] [AMD] deepseek_v4: Serve DeepSeek-V4.1-Flash on gfx125... | @kkHuang-amd | merged | 2026-12-31 | 2027-01-01 |
| [#63680](https://github.com/sgl-project/sglang/pull/63680) | [Refactor] multimodal_gen: Fix SM103 HIP guard, MAGI-2 CUDA ... | @BBuf | merged | 2026-12-31 | 2027-01-01 |
| [#63682](https://github.com/sgl-project/sglang/pull/63682) | [Perf] diffusion: Fused 3D QK-Norm+RoPE CUDA kernel, BNSD GQ... | @BBuf | merged | 2026-12-31 | 2027-01-01 |
| [#61060](https://github.com/sgl-project/sglang/pull/61060) | [Perf] kernels: Enable TopKSplit path on non-cluster CUDA GP... | @BBuf | merged | 2026-12-24 | 2026-12-31 |
| [#63674](https://github.com/sgl-project/sglang/pull/63674) | Revert "[Perf] diffusion: Dispatch SM100 large-M per-tensor ... | @BBuf | merged | 2026-12-31 | 2026-12-31 |
| [#62900](https://github.com/sgl-project/sglang/pull/62900) | [Perf] speculative: Fuse EAGLE retrieval initialization into... | @Julian-Zhu-Coder | merged | 2026-12-29 | 2026-12-31 |
| [#58639](https://github.com/sgl-project/sglang/pull/58639) | [Perf] fp8: Enable block-wise FP8 GEMV and Triton Split-K/SW... | @kaitzu868 | merged | 2026-12-16 | 2026-12-31 |
| [#59381](https://github.com/sgl-project/sglang/pull/59381) | [Fix] AITER: Check K alignment before selecting FP8 preshuff... | @dharaghodasara | merged | 2026-12-18 | 2026-12-31 |
| [#62745](https://github.com/sgl-project/sglang/pull/62745) | [Feat] diffusion/magi2: Add cross-node Ring x Ulysses suppor... | @mickqian | merged | 2026-12-29 | 2026-12-31 |
| [#61415](https://github.com/sgl-project/sglang/pull/61415) | [Perf] [AMD] GLM-5.x: One-launch MoE front and striped share... | @zhaoan12-prc | merged | 2026-12-25 | 2026-12-31 |
| [#41615](https://github.com/sgl-project/sglang/pull/41615) | [Perf] [AMD] GLM5: Use Triton sparse attention for GLM-5.3 o... | @Raiden-Makoto | merged | 2026-09-29 | 2026-12-31 |
| [#56005](https://github.com/sgl-project/sglang/pull/56005) | [Fix] [AMD] moe: Restore int4 W4A16 Triton MoE speed on gfx9... | @akao-amd | merged | 2026-12-07 | 2026-12-31 |
| [#63322](https://github.com/sgl-project/sglang/pull/63322) | [Perf] [AMD] attention: Opt-in pipelined Triton GQA decode o... | @metamergebot | merged | 2026-12-30 | 2026-12-31 |
| [#48340](https://github.com/sgl-project/sglang/pull/48340) | [Feat] hicache: Add a direct_kernel IO backend on page_row f... | @nvjullin | merged | 2026-11-04 | 2026-12-31 |
| [#63495](https://github.com/sgl-project/sglang/pull/63495) | [Chore] [AMD] monokernels: Pin sgl-amd-mono at 3c3d6343 | @sglang-bot | merged | 2026-12-31 | 2026-12-31 |
| [#62989](https://github.com/sgl-project/sglang/pull/62989) | [Perf] diffusion: Fuse MAGI-2 single-rank attention sink, pa... | @mickqian | merged | 2026-12-29 | 2026-12-31 |
| [#60069](https://github.com/sgl-project/sglang/pull/60069) | [Perf] [AMD] dsv4: gfx950 attention-block fast paths and tun... | @zhaoan12-prc | merged | 2026-12-21 | 2026-12-31 |
| [#62409](https://github.com/sgl-project/sglang/pull/62409) | [Refactor] cleanup: Fix ROCm arch-gate leaks, remove dead co... | @BBuf | merged | 2026-12-28 | 2026-12-30 |
| [#63002](https://github.com/sgl-project/sglang/pull/63002) | [Doc] [AMD] cookbook: Run GLM-5.4's dense MXFP8 weights as b... | @aarnetalman | merged | 2026-12-29 | 2026-12-30 |

## triton (Upstream Watch)
Repo: `triton-lang/triton` | Last collected: 2027-01-02T14:54:52Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#12610](https://github.com/triton-lang/triton/pull/12610) | [AMD] Staged asyncmark handling for gfx1250 (async wait coun... | @njriasan | draft | 2026-11-03 | 2027-01-01 |
| [#13132](https://github.com/triton-lang/triton/pull/13132) | [AMD][GLUON] Count ds_read_tr* bank conflicts on the address... | @njriasan | open | 2026-12-05 | 2027-01-01 |
| [#13409](https://github.com/triton-lang/triton/pull/13409) | [AMD] Use LLVM intrinsics in hip memrealtime and smid | @njriasan | open | 2026-12-23 | 2027-01-01 |
| [#13416](https://github.com/triton-lang/triton/pull/13416) | [TritonGPU][AMD] Guard null and non-linear layouts in inferS... | @SakshamKapoor2911 | open | 2026-12-24 | 2026-12-31 |
| [#13447](https://github.com/triton-lang/triton/pull/13447) | [AMD][BACKEND] Conservatively handle call ops in UpdateAsync... | @AlexAUT | open | 2026-12-31 | 2026-12-31 |
| [#13433](https://github.com/triton-lang/triton/pull/13433) | [AMD] Fix round-tripping of single-warp and batched WMMA lay... | @hxaxd | merged | 2026-12-27 | 2026-12-31 |
| [#12809](https://github.com/triton-lang/triton/pull/12809) | [AMD] Remove preshuffle overhead from MXFP4 GEMM on gfx950 | @leonling-ll | draft | 2026-11-17 | 2026-12-30 |
| [#13402](https://github.com/triton-lang/triton/pull/13402) | [AMD] Support TDM load padding intervals above 1024 bytes wi... | @yanxuer-999 | draft | 2026-12-23 | 2026-12-29 |
| [#13393](https://github.com/triton-lang/triton/pull/13393) | [AMD] Use transposing LDS loads for local_load -> trans with... | @mengfei-jiang | draft | 2026-12-22 | 2026-12-29 |
| [#13403](https://github.com/triton-lang/triton/pull/13403) | [AMD][BACKEND] Fix AsyncCopyGlobalToLocal masking via LDS ad... | @AlexAUT | open | 2026-12-23 | 2026-12-29 |
| [#13234](https://github.com/triton-lang/triton/pull/13234) | [AMD] [gfx1251] gfx1251 target basic enablement | @erizheng-amd | open | 2026-12-11 | 2026-12-29 |
| [#13203](https://github.com/triton-lang/triton/pull/13203) | [AMD] Verify row-major shared layout for TDM load/store into... | @tnguyeng | open | 2026-12-10 | 2026-12-29 |
| [#13183](https://github.com/triton-lang/triton/pull/13183) | [AMD] Scale CDNA3 software MXFP4 upcast in f32 before the si... | @tnguyeng | open | 2026-12-09 | 2026-12-29 |
| [#12802](https://github.com/triton-lang/triton/pull/12802) | [AMD] Add warp_k_bases to the WMMA layout for per-warp K ord... | @Dewei-Wang-sh | open | 2026-11-17 | 2026-12-29 |
| [#13233](https://github.com/triton-lang/triton/pull/13233) | [AMD] Propagate AxisInfo through amdg.buffer_load results | @haowu14 | open | 2026-12-11 | 2026-12-29 |
| [#13340](https://github.com/triton-lang/triton/pull/13340) | [AMD] [gfx1251] Enable FP64 WMMA for tl.dot and Gluon | @bdevorem | open | 2026-12-19 | 2026-12-28 |
| [#12645](https://github.com/triton-lang/triton/pull/12645) | [AMD][TritonGPU] Keep the partition when reshaping a partiti... | @Dewei-Wang-sh | open | 2026-11-06 | 2026-12-27 |
| [#13434](https://github.com/triton-lang/triton/pull/13434) | [AMD][Gluon] Resolve automatic layouts for scaled FP4 and FP... | @Miiikuuu | open | 2026-12-27 | 2026-12-27 |
| [#12604](https://github.com/triton-lang/triton/pull/12604) | [AMD][gfx1250] Keep whole-line epilogue stores for WMMA | @reger-men | open | 2026-11-03 | 2026-12-26 |
| [#13295](https://github.com/triton-lang/triton/pull/13295) | [AMD] Allow TDM copies with block dimensions above 65535 | @Liang-jianhao97 | merged | 2026-12-17 | 2026-12-26 |
| [#13069](https://github.com/triton-lang/triton/pull/13069) | [AMD] Convert bool loads and stores to buffer ops | @reger-men | open | 2026-12-03 | 2026-12-25 |
| [#13310](https://github.com/triton-lang/triton/pull/13310) | [AMD] Fix scratch allocation and program counts for multi-CT... | @PMylon | merged | 2026-12-17 | 2026-12-25 |
| [#13371](https://github.com/triton-lang/triton/pull/13371) | [AMD] Add HIP support for libdevice.cbrt | @huadeng408 | open | 2026-12-21 | 2026-12-25 |
| [#13413](https://github.com/triton-lang/triton/pull/13413) | [AMD] Add sdot8 and udot8 to libdevice | @harrisonGPU | open | 2026-12-24 | 2026-12-24 |
| [#12115](https://github.com/triton-lang/triton/pull/12115) | [AMD] Use native F8F6F4 MFMAs when scales are absent | @dhernandez0 | draft | 2026-10-05 | 2026-12-24 |
| [#12133](https://github.com/triton-lang/triton/pull/12133) | [AMD] Allow chain-dot detection across one level of scf.if | @amd-sonsingh | open | 2026-10-05 | 2026-12-23 |
| [#13372](https://github.com/triton-lang/triton/pull/13372) | [AMD] Preserve loop attributes in OptimizeBufferOpPtr | @sriharinmn | merged | 2026-12-21 | 2026-12-23 |
| [#13380](https://github.com/triton-lang/triton/pull/13380) | [AMD] Hoist fences for multi-element non-relaxed global atom... | @haoyuz | merged | 2026-12-22 | 2026-12-23 |
| [#13286](https://github.com/triton-lang/triton/pull/13286) | [AMD][GFX1250] Enable 8bit wide `AsyncCopyGlobalToLocal` | @AlexAUT | merged | 2026-12-16 | 2026-12-23 |
| [#13400](https://github.com/triton-lang/triton/pull/13400) | [AMD] Account for partition padding in UpdateAsyncWaitCount | @nzaghen | merged | 2026-12-23 | 2026-12-23 |
| [#13272](https://github.com/triton-lang/triton/pull/13272) | [AMD][CDNA4] Deduce the shared encoding for transposed dot o... | @yiqian1 | open | 2026-12-15 | 2026-12-23 |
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
| [#12593](https://github.com/triton-lang/triton/pull/12593) | [AMD][CDNA5] Emulate descriptor reductions with global atomi... | @nzaghen | merged | 2026-11-02 | 2026-12-15 |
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

## migraphx (Active Development)
Repo: `ROCm/AMDMIGraphX` | Last collected: 2027-01-02T14:54:54Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#5773](https://github.com/ROCm/AMDMIGraphX/pull/5773) | Onnxruntime Weekly Sync 2027-01-01 | @github-actions[bot] | open | 2027-01-01 | 2027-01-01 |
| [#5772](https://github.com/ROCm/AMDMIGraphX/pull/5772) | docs: fix dead ONNX links in super resolution example README | @agilealpha1 | open | 2027-01-01 | 2027-01-01 |
| [#5753](https://github.com/ROCm/AMDMIGraphX/pull/5753) | Bump the github-actions group across 1 directory with 15 upd... | @dependabot[bot] | open | 2026-12-23 | 2027-01-01 |
| [#5562](https://github.com/ROCm/AMDMIGraphX/pull/5562) | split_sym_dim: specialize the branches of an If with a run-t... | @klin-amd | open | 2026-11-17 | 2027-01-01 |
| [#5680](https://github.com/ROCm/AMDMIGraphX/pull/5680) | Evaluate loops with constant inputs at compile time | @klin-amd | open | 2026-12-08 | 2026-12-31 |
| [#5521](https://github.com/ROCm/AMDMIGraphX/pull/5521) | Accept Loop body outputs with fixed symbolic shapes | @klin-amd | open | 2026-11-13 | 2026-12-31 |
| [#5766](https://github.com/ROCm/AMDMIGraphX/pull/5766) | [ROCM-37638] Fix fp16 LRN lowering in rewrite_pooling | @SanjayAMD | open | 2026-12-30 | 2026-12-31 |
| [#5767](https://github.com/ROCm/AMDMIGraphX/pull/5767) | [ROCM-37638] Run int8 and fp8 calibration on ref when cross-... | @SanjayAMD | open | 2026-12-30 | 2026-12-31 |
| [#5682](https://github.com/ROCm/AMDMIGraphX/pull/5682) | Fix test_verify aborting on Windows when the ref target is l... | @klin-amd | open | 2026-12-08 | 2026-12-31 |
| [#5744](https://github.com/ROCm/AMDMIGraphX/pull/5744) | Bound the channelwise_conv exhaustive tuning grid  | @SanjayAMD | open | 2026-12-21 | 2026-12-31 |
| [#5733](https://github.com/ROCm/AMDMIGraphX/pull/5733) | Prevent FP16 scale overflow in quantized add and concat | @drakestapleton | open | 2026-12-17 | 2026-12-31 |
| [#5740](https://github.com/ROCm/AMDMIGraphX/pull/5740) | Fix GPU If argument binding and branches that return an oute... | @klin-amd | open | 2026-12-20 | 2026-12-31 |
| [#5556](https://github.com/ROCm/AMDMIGraphX/pull/5556) | split_sym_dim: specialize attention over a variable KV cache | @klin-amd | open | 2026-11-17 | 2026-12-31 |
| [#5756](https://github.com/ROCm/AMDMIGraphX/pull/5756) | [AIRADSW-1247] Fold convolution input layout changes into co... | @ppetrovi-amd | open | 2026-12-25 | 2026-12-30 |
| [#5755](https://github.com/ROCm/AMDMIGraphX/pull/5755) | [AIRADSW-1247] Avoid materializing shared widening conversio... | @ppetrovi-amd | open | 2026-12-24 | 2026-12-30 |
| [#5750](https://github.com/ROCm/AMDMIGraphX/pull/5750) | [AIRADSW-1247] Prefer contiguous groups when splitting multi... | @ppetrovi-amd | open | 2026-12-23 | 2026-12-30 |
| [#5749](https://github.com/ROCm/AMDMIGraphX/pull/5749) | Quantize only convolution and dot in quantize_fp8  | @anupsing-amd | open | 2026-12-23 | 2026-12-30 |
| [#5760](https://github.com/ROCm/AMDMIGraphX/pull/5760) | Fix typo that prevented the channels_last safety check | @kart747 | open | 2026-12-26 | 2026-12-29 |
| [#5764](https://github.com/ROCm/AMDMIGraphX/pull/5764) | Open a PR automatically when rocmlirTriton publishes a new r... | @apinapak-amd | open | 2026-12-29 | 2026-12-29 |
| [#5754](https://github.com/ROCm/AMDMIGraphX/pull/5754) | Fix wrong MatMulInteger results from zero-point handling | @royzhang-amd | open | 2026-12-24 | 2026-12-29 |
| [#5669](https://github.com/ROCm/AMDMIGraphX/pull/5669) | Fix MaskRCNN int8 QDQ with dynamic shapes on GPU | @urpetkov-amd | open | 2026-12-07 | 2026-12-29 |
| [#5763](https://github.com/ROCm/AMDMIGraphX/pull/5763) | Leave large fp8 GEMMs to hipBLASLt again (ROCM-35692) | @anupsing-amd | open | 2026-12-29 | 2026-12-29 |
| [#5758](https://github.com/ROCm/AMDMIGraphX/pull/5758) | [AIRADSW-1247] Limit FP32 Winograd on gfx1151 to convolution... | @ppetrovi-amd | open | 2026-12-25 | 2026-12-28 |
| [#5762](https://github.com/ROCm/AMDMIGraphX/pull/5762) | Use cached loads for large packed FP32 layout copies on gfx1... | @klin-amd | draft | 2026-12-27 | 2026-12-28 |
| [#5761](https://github.com/ROCm/AMDMIGraphX/pull/5761) | Vectorize packed FP16 concatenation along the fastest axis | @klin-amd | draft | 2026-12-27 | 2026-12-28 |
| [#5759](https://github.com/ROCm/AMDMIGraphX/pull/5759) | Onnxruntime Weekly Sync 2026-12-25 | @github-actions[bot] | open | 2026-12-25 | 2026-12-25 |
| [#5757](https://github.com/ROCm/AMDMIGraphX/pull/5757) | Standardize GPU outputs after eliminate_contiguous | @urpetkov-amd | open | 2026-12-25 | 2026-12-25 |
| [#5735](https://github.com/ROCm/AMDMIGraphX/pull/5735) | Require exact 1/-1 matching in unit op simplification | @drakestapleton | open | 2026-12-18 | 2026-12-24 |
| [#5713](https://github.com/ROCm/AMDMIGraphX/pull/5713) | Calculate auto_pad pooling padding when parsing if only the ... | @menglcai-amd | open | 2026-12-12 | 2026-12-24 |
| [#5751](https://github.com/ROCm/AMDMIGraphX/pull/5751) | Fix Concat parsing when an input is an empty ONNX constant | @urpetkov-amd | open | 2026-12-23 | 2026-12-24 |
| [#5695](https://github.com/ROCm/AMDMIGraphX/pull/5695) | [AIRADSW-1247] Do not fuse concat inputs whose other users f... | @ppetrovi-amd | open | 2026-12-09 | 2026-12-24 |
| [#5664](https://github.com/ROCm/AMDMIGraphX/pull/5664) | Keep constant Resize scales and sizes when the input is dyna... | @menglcai-amd | open | 2026-12-06 | 2026-12-24 |
| [#5738](https://github.com/ROCm/AMDMIGraphX/pull/5738) | Remove additions of zero on symbolic shapes before split_sym... | @anilmartha | open | 2026-12-18 | 2026-12-24 |
| [#5736](https://github.com/ROCm/AMDMIGraphX/pull/5736) | Fix split_sym_dim symbolic compile for values absorbed by mu... | @anilmartha | open | 2026-12-18 | 2026-12-24 |
| [#5752](https://github.com/ROCm/AMDMIGraphX/pull/5752) | Fix two fused_concat fp8 compile failures that abort the dri... | @VishalX | open | 2026-12-23 | 2026-12-24 |
| [#5745](https://github.com/ROCm/AMDMIGraphX/pull/5745) | Add mlir_fuse_conv_chains backend option for clustered convo... | @anilmartha | open | 2026-12-21 | 2026-12-22 |
| [#5743](https://github.com/ROCm/AMDMIGraphX/pull/5743) | Make the Python shape constructor give a scalar shape for an... | @menglcai-amd | open | 2026-12-21 | 2026-12-22 |
| [#5741](https://github.com/ROCm/AMDMIGraphX/pull/5741) | Cherry-pick #5644 to rocm-rel-10.3: use the channelwise conv... | @anilmartha | open | 2026-12-21 | 2026-12-22 |
| [#5522](https://github.com/ROCm/AMDMIGraphX/pull/5522) | Lower a bounded dynamic_range to the host on the GPU | @klin-amd | open | 2026-11-13 | 2026-12-21 |
| [#5661](https://github.com/ROCm/AMDMIGraphX/pull/5661) | Enable the FP16 Winograd F(2,3) kernel on gfx1100 | @klin-amd | open | 2026-12-06 | 2026-12-21 |
| [#5684](https://github.com/ROCm/AMDMIGraphX/pull/5684) | Compare boxes only with selected boxes in the GPU NonMaxSupp... | @klin-amd | open | 2026-12-08 | 2026-12-21 |
| [#5728](https://github.com/ROCm/AMDMIGraphX/pull/5728) | Remove conv3x3s2 and tune direct convolution on gfx1100, gfx... | @klin-amd | open | 2026-12-16 | 2026-12-21 |
| [#5520](https://github.com/ROCm/AMDMIGraphX/pull/5520) | Resolve Slice bounds computed from a comparison of the axis ... | @klin-amd | open | 2026-11-13 | 2026-12-20 |
| [#5686](https://github.com/ROCm/AMDMIGraphX/pull/5686) | Sort only the boxes that reach the score threshold in the GP... | @klin-amd | open | 2026-12-08 | 2026-12-20 |
| [#5560](https://github.com/ROCm/AMDMIGraphX/pull/5560) | Allow If branches with different symbolic output shapes | @klin-amd | open | 2026-11-17 | 2026-12-20 |
| [#5555](https://github.com/ROCm/AMDMIGraphX/pull/5555) | Keep the rank of a one-element tensor in rewrites that meet ... | @klin-amd | open | 2026-11-17 | 2026-12-19 |
| [#5538](https://github.com/ROCm/AMDMIGraphX/pull/5538) | Fix a GPU Loop body that returns a fixed_pad | @klin-amd | open | 2026-11-14 | 2026-12-19 |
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
| [#5765](https://github.com/ROCm/AMDMIGraphX/pull/5765) | Fixes for SSD-MobileNet on the GPU (Loop unroll, dynamic inp... | @SanjayAMD | merged | 2026-12-29 | 2026-12-31 |
| [#5502](https://github.com/ROCm/AMDMIGraphX/pull/5502) | Enable OCP fp8 for gfx117x | @ppetrovi-amd | merged | 2026-11-11 | 2026-12-31 |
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

## aiter (Active Development)
Repo: `ROCm/aiter` | Last collected: 2027-01-02T14:55:08Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#7704](https://github.com/ROCm/aiter/pull/7704) | [Triton/Gluon] [Config] Add gfx1150 gemm_a16w16_atomic confi... | @klin-amd | open | 2026-11-10 | 2027-01-02 |
| [#7986](https://github.com/ROCm/aiter/pull/7986) | [Triton/Gluon] [Config] Add gfx1150 grouped GEMM (gmm / ptgm... | @klin-amd | open | 2026-11-15 | 2027-01-02 |
| [#8199](https://github.com/ROCm/aiter/pull/8199) | [Triton/Gluon] [Config] gfx1150 Conv3D: prepack and Winograd... | @klin-amd | open | 2026-11-18 | 2027-01-02 |
| [#7260](https://github.com/ROCm/aiter/pull/7260) | [Triton/Gluon] Add gfx1150 gemm_a16w4 configs | @klin-amd | open | 2026-11-01 | 2027-01-02 |
| [#8077](https://github.com/ROCm/aiter/pull/8077) | [Triton/Gluon] [Config] Tune the gfx1150 conv2d configs | @klin-amd | open | 2026-11-17 | 2027-01-02 |
| [#7998](https://github.com/ROCm/aiter/pull/7998) | [Triton/Gluon] [Config] Tune gfx1150 unified_attention confi... | @klin-amd | open | 2026-11-15 | 2027-01-02 |
| [#10268](https://github.com/ROCm/aiter/pull/10268) | [ASM] [Perf] mla_decode_fwd: opt-in fast gfx942 decode for b... | @kevinwang-gfx9 | open | 2026-12-25 | 2027-01-02 |
| [#10230](https://github.com/ROCm/aiter/pull/10230) | [ASM] [Perf] mla_decode_fwd: opt-in fast gfx942 decode for b... | @kevinwang-gfx9 | open | 2026-12-24 | 2027-01-02 |
| [#8763](https://github.com/ROCm/aiter/pull/8763) | [CI] Kimi-K3.1: MoE prefill tuned-row tier per shape, row-st... | @whx-sjtu | open | 2026-11-26 | 2027-01-02 |
| [#9977](https://github.com/ROCm/aiter/pull/9977) | [Triton/Gluon] FlashKDA: no NaN from fp16 overflow at a larg... | @whx-sjtu | open | 2026-12-19 | 2027-01-02 |
| [#8977](https://github.com/ROCm/aiter/pull/8977) | [Triton/Gluon] Re-select the gfx1100 fav3_sage table on the ... | @klin-amd | open | 2026-12-01 | 2027-01-02 |
| [#8972](https://github.com/ROCm/aiter/pull/8972) | [Triton/Gluon] [Perf] Tune gfx1100 PA decode dispatch for MH... | @klin-amd | open | 2026-12-01 | 2027-01-02 |
| [#10560](https://github.com/ROCm/aiter/pull/10560) | [FlyDSL] [CI] [Comm] Add gated-residual RMSNorm epilogue var... | @yhl-amd | open | 2027-01-01 | 2027-01-02 |
| [#9642](https://github.com/ROCm/aiter/pull/9642) | [Triton/Gluon] Tune gfx1100 fused feed-forward configs separ... | @klin-amd | open | 2026-12-13 | 2027-01-02 |
| [#8787](https://github.com/ROCm/aiter/pull/8787) | [Triton/Gluon] Add gfx1100 MHA forward configs and optional ... | @klin-amd | open | 2026-11-26 | 2027-01-02 |
| [#9956](https://github.com/ROCm/aiter/pull/9956) | [ASM] [Perf] fused_moe: gfx942 MoE sorting + fp8 quant in on... | @kevinwang-gfx9 | open | 2026-12-18 | 2027-01-02 |
| [#10118](https://github.com/ROCm/aiter/pull/10118) | [Bugfix] Launch code objects through the HIP runtime torch u... | @kevinwang-gfx9 | open | 2026-12-22 | 2027-01-02 |
| [#8882](https://github.com/ROCm/aiter/pull/8882) | [Triton/Gluon] [Config] Enable unshuffled MXFP4 GEMM on gfx1... | @klin-amd | open | 2026-11-28 | 2027-01-02 |
| [#10580](https://github.com/ROCm/aiter/pull/10580) | [HIP] [gfx950] [Bugfix] Fix wrong mhc_fused_post_pre results... | @yzhou103 | open | 2027-01-02 | 2027-01-02 |
| [#10338](https://github.com/ROCm/aiter/pull/10338) | [FlyDSL] [CK] [Perf] Move gfx950 per-token FP8 MoE off CK fo... | @Bernard-Liu | open | 2026-12-27 | 2027-01-02 |
| [#8888](https://github.com/ROCm/aiter/pull/8888) | [Triton/Gluon] Add gfx1100 fused_gemm_a16w16_mul_add configs | @klin-amd | open | 2026-11-29 | 2027-01-02 |
| [#8683](https://github.com/ROCm/aiter/pull/8683) | [Triton/Gluon] Sol-Attn: hd256 pooled K/V packing, value til... | @nsakkine | open | 2026-11-25 | 2027-01-02 |
| [#10493](https://github.com/ROCm/aiter/pull/10493) | [JIT] [Perf] MHA v4: enable direct-eager dispatch for produc... | @jcaraban | open | 2026-12-30 | 2027-01-02 |
| [#10170](https://github.com/ROCm/aiter/pull/10170) | [HIP] MHA v4: quantize per-tensor FP8/INT8 and per-channel F... | @jcaraban | open | 2026-12-23 | 2027-01-02 |
| [#10168](https://github.com/ROCm/aiter/pull/10168) | [ASM] gfx942 MHA v4 hd128 INT8/FP8 and FP8/FP8: cheaper over... | @jcaraban | open | 2026-12-23 | 2027-01-02 |
| [#10165](https://github.com/ROCm/aiter/pull/10165) | [ASM] gfx942 MHA v4 hd128 BF16/FP8: faster dense and causal ... | @jcaraban | open | 2026-12-23 | 2027-01-02 |
| [#10072](https://github.com/ROCm/aiter/pull/10072) | [ASM] gfx942 MHA v4 hd128: BF16/FP8 row-local rollback; FP8 ... | @jcaraban | open | 2026-12-21 | 2027-01-02 |
| [#10495](https://github.com/ROCm/aiter/pull/10495) | [HIP] [Perf] MHA v4: fuse per-tensor/FP8 scale launches and ... | @jcaraban | open | 2026-12-30 | 2027-01-02 |
| [#10074](https://github.com/ROCm/aiter/pull/10074) | [HIP] MHA v4 FP8: choose Q's scale so the folded QK factor i... | @jcaraban | open | 2026-12-21 | 2027-01-02 |
| [#8280](https://github.com/ROCm/aiter/pull/8280) | [Triton/Gluon] [Perf] Tune gfx1150 pa_decode MHA and GQA dis... | @klin-amd | open | 2026-11-19 | 2027-01-02 |
| [#7994](https://github.com/ROCm/aiter/pull/7994) | [Triton/Gluon] Tune gfx1150 MHA forward configs and add opti... | @klin-amd | open | 2026-11-15 | 2027-01-02 |
| [#7293](https://github.com/ROCm/aiter/pull/7293) | [Triton/Gluon] Add gfx1150 fused_gemm_a16w16_mul_add configs | @klin-amd | open | 2026-11-02 | 2027-01-02 |
| [#7976](https://github.com/ROCm/aiter/pull/7976) | [Triton/Gluon] [Config] Add gfx1150 extend_attention config | @klin-amd | open | 2026-11-15 | 2027-01-02 |
| [#10446](https://github.com/ROCm/aiter/pull/10446) | [FlyDSL] [Bugfix] Copy misaligned BF16 GEMM operands for the... | @eppaneamd | open | 2026-12-29 | 2027-01-02 |
| [#10092](https://github.com/ROCm/aiter/pull/10092) | [HIP] [Perf] MI350P custom all-reduce: cap the Lamport and L... | @cpersson-amd | open | 2026-12-22 | 2027-01-02 |
| [#8861](https://github.com/ROCm/aiter/pull/8861) | [Triton/Gluon] Add gfx1100 SonicMoE (sonicmoe_bf16) DEFAULT.... | @klin-amd | open | 2026-11-27 | 2027-01-02 |
| [#10494](https://github.com/ROCm/aiter/pull/10494) | [HIP] [FlyDSL] [Perf] MHA v4: coalesce MXFP6 K/V packing and... | @jcaraban | open | 2026-12-30 | 2027-01-02 |
| [#7502](https://github.com/ROCm/aiter/pull/7502) | [Triton/Gluon] [Config] Add gfx1201 batched_gemm_a16w16 conf... | @klin-amd | open | 2026-11-05 | 2027-01-02 |
| [#8798](https://github.com/ROCm/aiter/pull/8798) | [Triton/Gluon] [Config] Add gfx1100 gemm_a8w8 DEFAULT.json | @klin-amd | open | 2026-11-27 | 2027-01-02 |
| [#10572](https://github.com/ROCm/aiter/pull/10572) | [gfx1250] MiniMax-M3 o_proj tuned rows at M=256, 512, 640, 7... | @qichu-yun | draft | 2027-01-02 | 2027-01-02 |
| [#10422](https://github.com/ROCm/aiter/pull/10422) | [CI] CI: select AITER standard tests by PR impact | @gyohuangxin | open | 2026-12-29 | 2027-01-02 |
| [#10527](https://github.com/ROCm/aiter/pull/10527) | [FlyDSL] [gfx1250] [Bugfix] Skip LOC1 fallback in iod_locali... | @yhl-amd | open | 2026-12-31 | 2027-01-02 |
| [#7782](https://github.com/ROCm/aiter/pull/7782) | [Triton/Gluon] [Config] Add gfx1201 gemm_a16w16_persistent c... | @klin-amd | open | 2026-11-10 | 2027-01-02 |
| [#10315](https://github.com/ROCm/aiter/pull/10315) | [Triton/Gluon] Tune gfx1201 fused_gemm_a16w16_mul_add | @klin-amd | open | 2026-12-26 | 2027-01-02 |
| [#9632](https://github.com/ROCm/aiter/pull/9632) | [Triton/Gluon] [Config] Add gfx1151 fused_gemm_a16w16_mul_ad... | @klin-amd | open | 2026-12-12 | 2027-01-02 |
| [#7577](https://github.com/ROCm/aiter/pull/7577) | [Triton/Gluon] Add gfx1201 gemm_a16w4 configs | @klin-amd | open | 2026-11-06 | 2027-01-02 |
| [#10311](https://github.com/ROCm/aiter/pull/10311) | [gfx1201] Tune Triton gemm_a16w16 for vision and video proje... | @klin-amd | draft | 2026-12-26 | 2027-01-02 |
| [#10367](https://github.com/ROCm/aiter/pull/10367) | [Triton/Gluon] [Perf] Speed up gfx1151 gemm_a16w16_gated wit... | @klin-amd | draft | 2026-12-28 | 2027-01-02 |
| [#8225](https://github.com/ROCm/aiter/pull/8225) | [FlyDSL] [HIP] [JIT] Add the partition rule for tuned CU cou... | @AndreasKaratzas | open | 2026-11-18 | 2027-01-02 |
| [#10423](https://github.com/ROCm/aiter/pull/10423) | [FlyDSL] [gfx1250] [Perf] MegaMoE: MiniMax-M3.1 EP2/EP4 pref... | @yanboshao | open | 2026-12-29 | 2027-01-02 |
| [#10504](https://github.com/ROCm/aiter/pull/10504) | [OPUS] [Bugfix] gfx1250 BF16 GEMM: fix an LDS race that can ... | @Jasen2201 | draft | 2026-12-31 | 2027-01-02 |
| [#7467](https://github.com/ROCm/aiter/pull/7467) | [Triton/Gluon] [Config] gfx1151 batched_gemm_a16w16: B-speci... | @klin-amd | open | 2026-11-04 | 2027-01-02 |
| [#6986](https://github.com/ROCm/aiter/pull/6986) | [Triton/Gluon] batched_gemm_bf16: tile-major grid on gfx1151 | @klin-amd | open | 2026-10-27 | 2027-01-02 |
| [#10573](https://github.com/ROCm/aiter/pull/10573) | [Triton/Gluon] [Bugfix] Match BF16 BMM, A16W16 and A8WFP4 tu... | @klin-amd | open | 2027-01-02 | 2027-01-02 |
| [#10554](https://github.com/ROCm/aiter/pull/10554) | [ASM] [Bugfix] Add a barrier after the LDS reads of each til... | @jgong5 | open | 2027-01-01 | 2027-01-02 |
| [#10473](https://github.com/ROCm/aiter/pull/10473) | [ASM] [Bugfix] Store the final LSE in gfx950 MLA a8w8 qh32 q... | @jgong5 | open | 2026-12-30 | 2027-01-02 |
| [#9728](https://github.com/ROCm/aiter/pull/9728) | [ASM] [Bugfix] gfx950 MLA a8w8 qh32 qseqlen1 ps: barriers in... | @jgong5 | open | 2026-12-14 | 2027-01-02 |
| [#7589](https://github.com/ROCm/aiter/pull/7589) | [CK] [JIT] [CI] [Bugfix] Give every GPU_ARCHS arch its own c... | @aarushjain29 | open | 2026-11-06 | 2027-01-02 |
| [#8609](https://github.com/ROCm/aiter/pull/8609) | [CK] [Perf] Deterministic slice-K a8w8 blockscale kernels fo... | @AndreasKaratzas | open | 2026-11-24 | 2027-01-02 |
| [#8224](https://github.com/ROCm/aiter/pull/8224) | [HIP] [JIT] [CI] Read the compute partition count of the nod... | @AndreasKaratzas | open | 2026-11-18 | 2027-01-02 |
| [#5897](https://github.com/ROCm/aiter/pull/5897) | [Triton/Gluon] gfx950 a16w16: compute-bound Gluon kernel sch... | @zhanglx13 | open | 2026-09-28 | 2027-01-02 |
| [#10568](https://github.com/ROCm/aiter/pull/10568) | [FlyDSL] [Feature] MegaMoE combine-tail hook: a registered l... | @Jasen2201 | open | 2027-01-01 | 2027-01-02 |
| [#9339](https://github.com/ROCm/aiter/pull/9339) | [FlyDSL] [CI] [Perf] gfx1250 grouped MoE with FP8 activation... | @xiaohuguo2023 | open | 2026-12-06 | 2027-01-02 |
| [#10571](https://github.com/ROCm/aiter/pull/10571) | [Bugfix] [MoE] Reject doweight_stage1 for int4 (a16wi4) fuse... | @wjabbour | open | 2027-01-02 | 2027-01-02 |
| [#10534](https://github.com/ROCm/aiter/pull/10534) | [Test] Add an XNACK page-fault case for the gfx942 fmoe_g1u1... | @jgong5 | open | 2026-12-31 | 2027-01-02 |
| [#7852](https://github.com/ROCm/aiter/pull/7852) | [Triton/Gluon] [Config] Add gfx1201 mla_decode_rope config | @klin-amd | open | 2026-11-12 | 2027-01-02 |
| [#7870](https://github.com/ROCm/aiter/pull/7870) | [HIP] Add Muse Spark one-launch mega attention kernel (TP4, ... | @IzacharyI | open | 2026-11-12 | 2027-01-02 |
| [#7873](https://github.com/ROCm/aiter/pull/7873) | [Triton/Gluon] [Config] Add gfx1201 extend_attention config | @klin-amd | open | 2026-11-12 | 2027-01-02 |
| [#8219](https://github.com/ROCm/aiter/pull/8219) | [CK] [Feature] ck2stages MoE: NK-padded bf16/fp16 instances ... | @Concurrensee | open | 2026-11-18 | 2027-01-02 |
| [#8261](https://github.com/ROCm/aiter/pull/8261) | [FlyDSL] [gfx1250] Fuse the MLA KV split-cat into the A16W16... | @XiaobingSuper | open | 2026-11-19 | 2027-01-02 |
| [#8431](https://github.com/ROCm/aiter/pull/8431) | [HIP] [FlyDSL] [JIT] [Perf] gfx1250 MoE router GEMM + top-k ... | @XiaobingSuper | open | 2026-11-21 | 2027-01-02 |
| [#8874](https://github.com/ROCm/aiter/pull/8874) | [JIT] Specify target arch to CK blob generator | @ipanfilo | open | 2026-11-27 | 2027-01-02 |
| [#9222](https://github.com/ROCm/aiter/pull/9222) | [FlyDSL] [gfx1250] MegaMoE compact plan: decode keeps its ro... | @XiaobingSuper | open | 2026-12-04 | 2027-01-02 |
| [#9427](https://github.com/ROCm/aiter/pull/9427) | [CK] [Bugfix] Time the selected GEMM1 epilogue in explicit M... | @yuychang | open | 2026-12-08 | 2027-01-02 |
| [#9572](https://github.com/ROCm/aiter/pull/9572) | Catch subtle FP8 GEMM defects on gfx942: derived per-element... | @KHassanQazi | open | 2026-12-10 | 2027-01-02 |
| [#9586](https://github.com/ROCm/aiter/pull/9586) | [HIP] perf(moe): use the shifted E384 top-six router on MI30... | @ZhiweiYan-96 | open | 2026-12-11 | 2027-01-02 |
| [#9794](https://github.com/ROCm/aiter/pull/9794) | [HIP] [JIT] [Feature] gradlib: add hipb_heuristic_sol and ti... | @KKyang | open | 2026-12-16 | 2027-01-02 |
| [#9825](https://github.com/ROCm/aiter/pull/9825) | [Config] Add Kimi K2 Router FlyDSL config for gfx1250 96cu v... | @erizheng-amd | open | 2026-12-16 | 2027-01-02 |
| [#9866](https://github.com/ROCm/aiter/pull/9866) | [HIP] [Bugfix] [MLA] Guard gfx950 bf16/bf16 persistent decod... | @samremes | open | 2026-12-17 | 2027-01-02 |
| [#7423](https://github.com/ROCm/aiter/pull/7423) | [FlyDSL] [PA] Avoid unused arrival counters and direct-outpu... | @zhiding512 | open | 2026-11-04 | 2027-01-02 |
| [#10563](https://github.com/ROCm/aiter/pull/10563) | [Triton/Gluon] [Perf] Tune gfx1100 single-token causal Conv1... | @klin-amd | open | 2027-01-01 | 2027-01-02 |
| [#10561](https://github.com/ROCm/aiter/pull/10561) | [Triton/Gluon] [Perf] Tune gfx1100 causal Conv1d prefill by ... | @klin-amd | open | 2027-01-01 | 2027-01-02 |
| [#9105](https://github.com/ROCm/aiter/pull/9105) | [JIT] [Bugfix] Keep symlinks in executable_path so a symlink... | @Bye-legumes | open | 2026-12-03 | 2027-01-02 |
| [#9562](https://github.com/ROCm/aiter/pull/9562) | [Config] Kimi-K3.1 gfx950: FlyDSL BF16 GEMM rows for decode ... | @whx-sjtu | open | 2026-12-10 | 2027-01-02 |
| [#10558](https://github.com/ROCm/aiter/pull/10558) | [gfx1250] MiniMax-M3 decode indexer: split the scorer for on... | @qichu-yun | draft | 2027-01-01 | 2027-01-02 |
| [#10559](https://github.com/ROCm/aiter/pull/10559) | [gfx1250] MiniMax-M3 decode indexer: split the scorer for on... | @qichu-yun | draft | 2027-01-01 | 2027-01-02 |
| [#10266](https://github.com/ROCm/aiter/pull/10266) | [Triton/Gluon] FlashKDA: keep A_seg diagonal in fp32 in Trit... | @zabr1314 | open | 2026-12-25 | 2027-01-01 |
| [#7053](https://github.com/ROCm/aiter/pull/7053) | [FlyDSL] [Bugfix] gfx950 A16W16: reduce split-K and slice-K ... | @AndreasKaratzas | open | 2026-10-28 | 2027-01-01 |
| [#8152](https://github.com/ROCm/aiter/pull/8152) | [OPUS] [Bugfix] Run OPUS GEMM on compute partitions and othe... | @AndreasKaratzas | open | 2026-11-18 | 2027-01-01 |
| [#7959](https://github.com/ROCm/aiter/pull/7959) | [MLA] mla_decode_fwd: size persistent split buffers by the p... | @AndreasKaratzas | open | 2026-11-14 | 2027-01-01 |
| [#8166](https://github.com/ROCm/aiter/pull/8166) | [hipBLASLt] [Bugfix] Skip tuned BF16 rows whose solution ind... | @AndreasKaratzas | open | 2026-11-18 | 2027-01-01 |
| [#10552](https://github.com/ROCm/aiter/pull/10552) | [FlyDSL] [Perf] mla: Add gfx1250 raw-FP8 sparse MLA prefill ... | @matthewygf | draft | 2027-01-01 | 2027-01-01 |
| [#6891](https://github.com/ROCm/aiter/pull/6891) | [HIP] [FlyDSL] [MLA] Fix dropped and misplaced KV ranges in ... | @m8than | open | 2026-10-23 | 2027-01-01 |
| [#6218](https://github.com/ROCm/aiter/pull/6218) | [FlyDSL] [CK] FlyDSL A4W4 decode GEMM for M<=16 on gfx950 | @johannes-graner | open | 2026-10-07 | 2027-01-01 |
| [#10567](https://github.com/ROCm/aiter/pull/10567) | [Config] [Perf] gfx950: 72 FlyDSL BF16 GEMM rows at 1 to 64 ... | @vorapolsiloai | draft | 2027-01-01 | 2027-01-01 |
| [#6908](https://github.com/ROCm/aiter/pull/6908) | [Triton/Gluon] gfx942: A16W4 (bf16 x MXFP4) MoE GEMM with v_... | @ishara0925 | open | 2026-10-25 | 2027-01-01 |
| [#10566](https://github.com/ROCm/aiter/pull/10566) | [HIP] [JIT] [Perf] gfx950: sparse paged attention for one K/... | @vorapolsiloai | draft | 2027-01-01 | 2027-01-01 |
| [#10565](https://github.com/ROCm/aiter/pull/10565) | [Triton/Gluon] [Feature] Gated DeltaProduct decode for gfx95... | @vorapolsiloai | draft | 2027-01-01 | 2027-01-01 |
| [#10564](https://github.com/ROCm/aiter/pull/10564) | [Triton/Gluon] [Perf] Tune gfx1100 fused QKVZ reshape and ca... | @klin-amd | open | 2027-01-01 | 2027-01-01 |
| [#10562](https://github.com/ROCm/aiter/pull/10562) | [Triton/Gluon] [Perf] Tune gfx1100 causal Conv1d update by s... | @klin-amd | open | 2027-01-01 | 2027-01-01 |
| [#9298](https://github.com/ROCm/aiter/pull/9298) | [Triton/Gluon] [Config] [QSA] Add gfx1201 tuned tile config | @Shan2L | open | 2026-12-05 | 2027-01-01 |
| [#10557](https://github.com/ROCm/aiter/pull/10557) | [Triton/Gluon] [Config] Add native Triton MHA configs for gf... | @klin-amd | draft | 2027-01-01 | 2027-01-01 |
| [#10454](https://github.com/ROCm/aiter/pull/10454) | [FlyDSL] [CI] [Perf] gfx1250 grouped a8w8 MoE: model_dim and... | @xiaohuguo2023 | open | 2026-12-30 | 2027-01-01 |
| [#9297](https://github.com/ROCm/aiter/pull/9297) | [Triton/Gluon] [QSA] Fit the >256-row scorer's FP32 key tile... | @Shan2L | open | 2026-12-05 | 2027-01-01 |
| [#9433](https://github.com/ROCm/aiter/pull/9433) | Fix padded queries and output contracts in gfx1250 FP8 split... | @ZLkanyo009 | open | 2026-12-08 | 2027-01-01 |
| [#10461](https://github.com/ROCm/aiter/pull/10461) | [CI] [Bugfix] Stop the job when RCCL init fails on one rank ... | @gbyu-amd | open | 2026-12-30 | 2027-01-01 |
| [#10513](https://github.com/ROCm/aiter/pull/10513) | [FlyDSL] [JIT] [gfx1250] grouped MoE: a tuned row that names... | @qichu-yun | open | 2026-12-31 | 2027-01-01 |
| [#10496](https://github.com/ROCm/aiter/pull/10496) | [FlyDSL] [Perf] Unify gfx1250 MX32 A8W8 prefetch and split b... | @yadaish | open | 2026-12-30 | 2027-01-01 |
| [#10553](https://github.com/ROCm/aiter/pull/10553) | [gfx950] Add Inkling-2-Small MXFP4/MXFP8 block_m 64 fused-Mo... | @vorapolsiloai | open | 2027-01-01 | 2027-01-01 |
| [#10489](https://github.com/ROCm/aiter/pull/10489) | [gfx1250] MiniMax-M3.1 EP grouped MoE: tuned rows for 16 loc... | @qichu-yun | draft | 2026-12-30 | 2027-01-01 |
| [#8684](https://github.com/ROCm/aiter/pull/8684) | [HIP] [ASM] MHA v4: hd256 block-sparse and Sol-Attn on gfx95... | @nsakkine | open | 2026-11-25 | 2027-01-01 |
| [#10556](https://github.com/ROCm/aiter/pull/10556) | [FlyDSL] [gfx1250] [MoE] Tune EP16 MegaKernel shared_in sche... | @JiaoliangYu | open | 2027-01-01 | 2027-01-01 |
| [#10555](https://github.com/ROCm/aiter/pull/10555) | [FlyDSL] [gfx1250] [MoE] Add AITER_MEGAKERNEL_MIN_EXPERTS ga... | @JiaoliangYu | open | 2027-01-01 | 2027-01-01 |
| [#10535](https://github.com/ROCm/aiter/pull/10535) | [FlyDSL] [moev2] PR 9: close the remaining gaps before phase... | @qli88 | open | 2027-01-01 | 2027-01-01 |
| [#9766](https://github.com/ROCm/aiter/pull/9766) | [Config] Kimi-K3.1 gfx950 TP1 prefill a8w8_bpreshuffle rows | @tjtanaa | open | 2026-12-15 | 2027-01-01 |
| [#10435](https://github.com/ROCm/aiter/pull/10435) | [FlyDSL] [gfx1250] Tune EP16 MegaKernel for DSV4.1-Flash (38... | @JiaoliangYu | open | 2026-12-29 | 2027-01-01 |
| [#10453](https://github.com/ROCm/aiter/pull/10453) | [FlyDSL] [Perf] gfx950 4-wave a8w8 GEMM: FP8 operands and a ... | @eppaneamd | open | 2026-12-30 | 2027-01-01 |
| [#8459](https://github.com/ROCm/aiter/pull/8459) | [FlyDSL] [Perf] gfx1250 NVFP4 sparse prefill attention with ... | @XiaobingSuper | open | 2026-11-23 | 2027-01-01 |
| [#10109](https://github.com/ROCm/aiter/pull/10109) | [Config] [Perf] Add gfx942 a8w8_bpreshuffle CK/CKTile/FlyDSL... | @akii96 | open | 2026-12-22 | 2027-01-01 |
| [#10213](https://github.com/ROCm/aiter/pull/10213) | [Triton/Gluon] [Hardware] Enable gfx1151 Triton A16W16 MoE G... | @klin-amd | open | 2026-12-24 | 2027-01-01 |
| [#10270](https://github.com/ROCm/aiter/pull/10270) | [Triton/Gluon] [Config] [Hardware] Add gfx1100 defaults for ... | @klin-amd | open | 2026-12-25 | 2027-01-01 |
| [#10340](https://github.com/ROCm/aiter/pull/10340) | [Triton/Gluon] [Feature] Support RMSNorm in fused indexed ga... | @klin-amd | open | 2026-12-27 | 2027-01-01 |
| [#10380](https://github.com/ROCm/aiter/pull/10380) | [JIT] [Build] [CI] Build each module for the GPU_ARCHS it su... | @zhaoyuWORK-777 | open | 2026-12-28 | 2027-01-01 |
| [#10390](https://github.com/ROCm/aiter/pull/10390) | [FlyDSL] [Feature] Add FP32 Conv3d with direct and Winograd ... | @klin-amd | open | 2026-12-28 | 2027-01-01 |
| [#10406](https://github.com/ROCm/aiter/pull/10406) | [Triton/Gluon] [Perf] gfx950 MHA: add 16x16 MFMAs variant | @leonling-ll | open | 2026-12-29 | 2027-01-01 |
| [#10408](https://github.com/ROCm/aiter/pull/10408) | [FlyDSL] [Feature] Track declared tuning files in FlyDSL cal... | @klin-amd | open | 2026-12-29 | 2027-01-01 |
| [#10434](https://github.com/ROCm/aiter/pull/10434) | [FlyDSL] [gfx1250] DSv4.1-Flash grouped MoE: add E28 rows an... | @JiaoliangYu | open | 2026-12-29 | 2027-01-01 |
| [#10456](https://github.com/ROCm/aiter/pull/10456) | [Triton/Gluon] Add quant_fp8_per_tensor_segment_m | @xysheng-AMD | open | 2026-12-30 | 2027-01-01 |
| [#10464](https://github.com/ROCm/aiter/pull/10464) | [Triton/Gluon] [Bugfix] chunked_pa_prefill: accumulate QK do... | @Woody-Hu | open | 2026-12-30 | 2027-01-01 |
| [#10465](https://github.com/ROCm/aiter/pull/10465) | [HIP] [Bugfix] gfx950 V3.2 MLA decode: equal barrier counts ... | @jgong5 | open | 2026-12-30 | 2027-01-01 |
| [#10466](https://github.com/ROCm/aiter/pull/10466) | [HIP] [MLA] [Bugfix] Fix wrong output in the gfx950 V4.0 MLA... | @jgong5 | open | 2026-12-30 | 2027-01-01 |
| [#10467](https://github.com/ROCm/aiter/pull/10467) | [FlyDSL] [MoE] [Bugfix] Convert the a16w stage 2 result for ... | @jgong5 | open | 2026-12-30 | 2027-01-01 |
| [#10469](https://github.com/ROCm/aiter/pull/10469) | [FlyDSL] [gfx1250] [MoE] Place IOD weights for any expert co... | @JiaoliangYu | open | 2026-12-30 | 2027-01-01 |
| [#10474](https://github.com/ROCm/aiter/pull/10474) | [FlyDSL] [Perf] Causal conv1d prefill: launch running decode... | @eppaneamd | open | 2026-12-30 | 2027-01-01 |
| [#10475](https://github.com/ROCm/aiter/pull/10475) | [HIP] [Bugfix] [MLA] Store the request's number in folded pl... | @jgong5 | open | 2026-12-30 | 2027-01-01 |
| [#10476](https://github.com/ROCm/aiter/pull/10476) | [Triton/Gluon] [Bugfix] Add a barrier before the quant RMSNo... | @jgong5 | open | 2026-12-30 | 2027-01-01 |
| [#10477](https://github.com/ROCm/aiter/pull/10477) | [Config] [Perf] gfx950: retune 3 MiniMax-M3 MXFP8 bpreshuffl... | @XiaobingSuper | open | 2026-12-30 | 2027-01-01 |
| [#10482](https://github.com/ROCm/aiter/pull/10482) | [ASM] [Bugfix] Wait for LDS reads before reusing dO in gfx94... | @slippedJim | open | 2026-12-30 | 2027-01-01 |
| [#10484](https://github.com/ROCm/aiter/pull/10484) | [CI] Reuse FlyDSL runtime snapshots across Standard Test run... | @gyohuangxin | open | 2026-12-30 | 2027-01-01 |
| [#10490](https://github.com/ROCm/aiter/pull/10490) | [ASM] [Bugfix] Keep the gfx942 blockscale MoE stage-1 reads ... | @jgong5 | open | 2026-12-30 | 2027-01-01 |
| [#10491](https://github.com/ROCm/aiter/pull/10491) | [HIP] [Bugfix] [MLA] Refuse packed byte KV at page sizes oth... | @jgong5 | open | 2026-12-30 | 2027-01-01 |
| [#10499](https://github.com/ROCm/aiter/pull/10499) | [FlyDSL] [Bugfix] Fused GDN prefill: isolate sequences from ... | @eppaneamd | open | 2026-12-30 | 2027-01-01 |
| [#10500](https://github.com/ROCm/aiter/pull/10500) | [FlyDSL] [Feature] mha_batch_prefill_func(deterministic=True... | @jatseng-ai | open | 2026-12-31 | 2027-01-01 |
| [#10501](https://github.com/ROCm/aiter/pull/10501) | [ASM] [Bugfix] Add missing barriers and store waits to the s... | @jgong5 | open | 2026-12-31 | 2027-01-01 |
| [#10503](https://github.com/ROCm/aiter/pull/10503) | [FlyDSL] [Perf] Tune gfx1250 A4W4 MoE with probe-free K4 IOD... | @Zzz9990 | open | 2026-12-31 | 2027-01-01 |
| [#10505](https://github.com/ROCm/aiter/pull/10505) | [ASM] [Bugfix] Add missing barriers in four gfx950 MXFP4 ems... | @eppaneamd | open | 2026-12-31 | 2027-01-01 |
| [#10518](https://github.com/ROCm/aiter/pull/10518) | [ASM] [Bugfix] Wait for the LDS reads before the barrier in ... | @jgong5 | open | 2026-12-31 | 2027-01-01 |
| [#10520](https://github.com/ROCm/aiter/pull/10520) | [HIP] [MLA] mla_sparse_prefill_v41: faster NVFP4 kernel for ... | @yzhou103 | open | 2026-12-31 | 2027-01-01 |
| [#10521](https://github.com/ROCm/aiter/pull/10521) | [Triton/Gluon] [Perf] [gfx1250] unified attention: two-KV-he... | @Emmanuel0612 | open | 2026-12-31 | 2027-01-01 |
| [#10522](https://github.com/ROCm/aiter/pull/10522) | [Triton/Gluon] [Bugfix] Add barriers before the quant LayerN... | @jgong5 | open | 2026-12-31 | 2027-01-01 |
| [#10523](https://github.com/ROCm/aiter/pull/10523) | [MoE] [Bugfix] fused_moe: run CK-Tile calls past int32 row o... | @seungrokj | open | 2026-12-31 | 2027-01-01 |
| [#10524](https://github.com/ROCm/aiter/pull/10524) | [FlyDSL] [Feature] [QSA] Sparse prefill: FP8 K/V on gfx950 t... | @samutamm | open | 2026-12-31 | 2027-01-01 |
| [#10526](https://github.com/ROCm/aiter/pull/10526) | [Triton/Gluon] [Bugfix] Free the Gluon all-reduce inboxes in... | @zejunchen-zejun | open | 2026-12-31 | 2027-01-01 |
| [#10528](https://github.com/ROCm/aiter/pull/10528) | [Bugfix] Skip FlyDSL hgemm launch for zero-row inputs | @yhl-amd | open | 2026-12-31 | 2027-01-01 |
| [#10531](https://github.com/ROCm/aiter/pull/10531) | [FlyDSL] [gfx1250] [MoE] Read iod_locality weights in the Me... | @JiaoliangYu | open | 2026-12-31 | 2027-01-01 |
| [#10532](https://github.com/ROCm/aiter/pull/10532) | [FlyDSL] [gfx1250] [Bugfix] Gate 256x256 MXFP8 sched_vgpr an... | @yhl-amd | open | 2026-12-31 | 2027-01-01 |
| [#10533](https://github.com/ROCm/aiter/pull/10533) | [Triton/Gluon] [Bugfix] Use num_stages 1 in the gfx950 absor... | @radwivedula | open | 2026-12-31 | 2027-01-01 |
| [#10538](https://github.com/ROCm/aiter/pull/10538) | [Triton/Gluon] [Feature] Gated DeltaProduct prefill for gfx9... | @vorapolsiloai | open | 2027-01-01 | 2027-01-01 |
| [#10540](https://github.com/ROCm/aiter/pull/10540) | [Config] [Perf] GLM-5.4 MXFP8 TP8: FlyDSL fused-MoE rows for... | @chao-xu-spec | open | 2027-01-01 | 2027-01-01 |
| [#10543](https://github.com/ROCm/aiter/pull/10543) | [ASM] [Bugfix] Wait for all LDS reads before the barrier in ... | @jgong5 | open | 2027-01-01 | 2027-01-01 |
| [#10544](https://github.com/ROCm/aiter/pull/10544) | [Triton/Gluon] [Bugfix] Widen row offsets to int64 in softma... | @zabr1314 | open | 2027-01-01 | 2027-01-01 |
| [#10545](https://github.com/ROCm/aiter/pull/10545) | [Triton/Gluon] [Bugfix] Use the sum the fused add LayerNorm ... | @jgong5 | open | 2027-01-01 | 2027-01-01 |
| [#10546](https://github.com/ROCm/aiter/pull/10546) | [FlyDSL] [Perf] Roll 8-wave FP8 GEMM K-loop and coalesce 128... | @jhinpan | open | 2027-01-01 | 2027-01-01 |
| [#10547](https://github.com/ROCm/aiter/pull/10547) | [FlyDSL] [Perf] Fix preshuffle GEMM asyncmark waits, AGPR32 ... | @jhinpan | open | 2027-01-01 | 2027-01-01 |
| [#10548](https://github.com/ROCm/aiter/pull/10548) | [FlyDSL] [Fix] Pass explicit vmcnt/lgkmcnt kwargs to rocdl.s... | @jhinpan | open | 2027-01-01 | 2027-01-01 |
| [#9577](https://github.com/ROCm/aiter/pull/9577) | [MoE] Kimi K3 A4W4: FP8 route output per row | @nehmathe2 | open | 2026-12-10 | 2027-01-01 |
| [#10550](https://github.com/ROCm/aiter/pull/10550) | [Bugfix] Expand per-tensor FP8 descales on the dense Triton ... | @vorapolsiloai | open | 2027-01-01 | 2027-01-01 |
| [#8239](https://github.com/ROCm/aiter/pull/8239) | [Triton/Gluon] Tune gfx1151 MHA forward configs and add opti... | @klin-amd | open | 2026-11-18 | 2027-01-01 |
| [#9669](https://github.com/ROCm/aiter/pull/9669) | [Triton/Gluon] Tune gfx1201 MHA forward pe configs | @klin-amd | open | 2026-12-13 | 2027-01-01 |
| [#8811](https://github.com/ROCm/aiter/pull/8811) | [Triton/Gluon] MHA v4: quantize strided BSHD views in the Tr... | @nsakkine | open | 2026-11-27 | 2027-01-01 |
| [#10426](https://github.com/ROCm/aiter/pull/10426) | [HIP] [mHC] mhc_pre: Add a deterministic mode whose output d... | @aarnetalman | open | 2026-12-29 | 2027-01-01 |
| [#8322](https://github.com/ROCm/aiter/pull/8322) | [Config] [Tuning] Qwen3-VL MXFP4: scatter stage-2 at block_m... | @sahirema | open | 2026-11-19 | 2027-01-01 |
| [#10316](https://github.com/ROCm/aiter/pull/10316) | [FlyDSL] [HIP] Split K in the A6W6 GEMM where the output is ... | @jcaraban | open | 2026-12-26 | 2027-01-01 |
| [#9998](https://github.com/ROCm/aiter/pull/9998) | [ASM] [HIP] MHA v4: any GQA ratio on gfx950; hd128 BF16 and ... | @jcaraban | open | 2026-12-20 | 2027-01-01 |
| [#7558](https://github.com/ROCm/aiter/pull/7558) | [fused_moe] Keep Swiglu MXFP4 A4W4 off a numerically-broken ... | @sahirema | open | 2026-11-06 | 2027-01-01 |
| [#10322](https://github.com/ROCm/aiter/pull/10322) | [ASM] [Perf] Add mla_decode_96h: decode of Kimi-K3's 96-head... | @kevinwang-gfx9 | open | 2026-12-27 | 2027-01-01 |
| [#10542](https://github.com/ROCm/aiter/pull/10542) | [CI] Fix the daily tuning tests | @yzhou103 | draft | 2027-01-01 | 2027-01-01 |
| [#10541](https://github.com/ROCm/aiter/pull/10541) | [FlyDSL] One-stage fused MoE: model dim 512 (bf16, MXFP8, MX... | @nholmber | draft | 2027-01-01 | 2027-01-01 |
| [#10313](https://github.com/ROCm/aiter/pull/10313) | [HIP] [Bugfix] Fix RMSNorm for strided and size-1-axis views | @johnodin99 | open | 2026-12-26 | 2027-01-01 |
| [#10539](https://github.com/ROCm/aiter/pull/10539) | [FlyDSL] [Feature] gfx950: BF16 GEMM with FP32 and MXFP8 out... | @vorapolsiloai | draft | 2027-01-01 | 2027-01-01 |
| [#7391](https://github.com/ROCm/aiter/pull/7391) |  [Triton/Gluon] gfx950 a16w16: Stream-K for compute-bound sh... | @jamesbowley | draft | 2026-11-03 | 2027-01-01 |
| [#7154](https://github.com/ROCm/aiter/pull/7154) | [Triton/Gluon] [Config] Add gfx1150 Conv3D configs | @klin-amd | open | 2026-10-29 | 2027-01-01 |
| [#10271](https://github.com/ROCm/aiter/pull/10271) | [FlyDSL] [Perf] [gfx1250] MegaMoE EP4/EP8/EP16: share scratc... | @XingerZhu | open | 2026-12-25 | 2027-01-01 |
| [#8198](https://github.com/ROCm/aiter/pull/8198) | [Triton/Gluon] [Config] gfx1150 SonicMoE: measured forward g... | @klin-amd | open | 2026-11-18 | 2027-01-01 |
| [#7891](https://github.com/ROCm/aiter/pull/7891) | [Triton/Gluon] [GFX12] sparse_mla_fwd wiring for 640-B align... | @k50112113 | open | 2026-11-12 | 2027-01-01 |
| [#7905](https://github.com/ROCm/aiter/pull/7905) | [Triton/Gluon] gfx950: recover three regressions from the LL... | @yanxuer-999 | open | 2026-11-13 | 2027-01-01 |
| [#8207](https://github.com/ROCm/aiter/pull/8207) | [FlyDSL] [Test] Quantize the compress-attn fp8 group referen... | @KHassanQazi | open | 2026-11-18 | 2027-01-01 |
| [#8209](https://github.com/ROCm/aiter/pull/8209) | [HIP] Reject the 2-way per-head fp8 quant off gfx942 | @KHassanQazi | open | 2026-11-18 | 2027-01-01 |
| [#8210](https://github.com/ROCm/aiter/pull/8210) | [FlyDSL] [Test] Compute the qk_norm_rope e8m0 reference scal... | @KHassanQazi | open | 2026-11-18 | 2027-01-01 |
| [#8271](https://github.com/ROCm/aiter/pull/8271) | [FlyDSL] [Perf] MI308X clamped A16W4 small-M decode | @LiuYinfeng01 | open | 2026-11-19 | 2027-01-01 |
| [#8650](https://github.com/ROCm/aiter/pull/8650) | [FlyDSL] [Perf] Add DeepSeek-V4.1-Flash TP4 A8W4 MoE rows fo... | @amd-pedghazi | open | 2026-11-25 | 2027-01-01 |
| [#8658](https://github.com/ROCm/aiter/pull/8658) | [FlyDSL] [MoE] [Perf] DeepSeek-V4.1-Flash TP4 A8W4: stage 1 ... | @amd-pedghazi | open | 2026-11-25 | 2027-01-01 |
| [#8667](https://github.com/ROCm/aiter/pull/8667) | [FlyDSL] [gfx1250] MegaMoE: split cross-rank sync out of the... | @XingerZhu | open | 2026-11-25 | 2027-01-01 |
| [#9022](https://github.com/ROCm/aiter/pull/9022) | [HIP] Add check for has_sink when decide V3 FWD attn eligibi... | @ipanfilo | open | 2026-12-01 | 2027-01-01 |
| [#9106](https://github.com/ROCm/aiter/pull/9106) | [FlyDSL] [Perf] Stream the GDN MTP verify snapshots on MI355... | @radwivedula | open | 2026-12-03 | 2027-01-01 |
| [#9333](https://github.com/ROCm/aiter/pull/9333) | [HIP] perf(mha_native): replace padded V LDS layout with Gra... | @djsaunde | open | 2026-12-06 | 2027-01-01 |
| [#9340](https://github.com/ROCm/aiter/pull/9340) | [ASM] [Bugfix] Barrier before the KV loads in each stage of ... | @jgong5 | open | 2026-12-07 | 2027-01-01 |
| [#9372](https://github.com/ROCm/aiter/pull/9372) | [ASM] [Bugfix] Wait for the page-index load before the first... | @jgong5 | open | 2026-12-07 | 2027-01-01 |
| [#9432](https://github.com/ROCm/aiter/pull/9432) | [FlyDSL] [Perf] QKV front chain: read the preshuffled MXFP8 ... | @ganyi1996ppo | open | 2026-12-08 | 2027-01-01 |
| [#9458](https://github.com/ROCm/aiter/pull/9458) | [FlyDSL] [CI] [Perf] MegaMoE EP2 small-input: balance the GE... | @radwivedula | open | 2026-12-08 | 2027-01-01 |
| [#9475](https://github.com/ROCm/aiter/pull/9475) | [Config] [Perf] MiniMax-M3.1 TP4 lm_head BF16 (N50016 K6144)... | @ganyi1996ppo | open | 2026-12-08 | 2027-01-01 |
| [#9478](https://github.com/ROCm/aiter/pull/9478) | [ASM] [Bugfix] gfx950 MLA a16w16 qh16: wait for the KV page-... | @jgong5 | open | 2026-12-08 | 2027-01-01 |
| [#9521](https://github.com/ROCm/aiter/pull/9521) | [FlyDSL] [Perf] gfx942 MoE batch-1: 64-channel Gate/Up tile ... | @LiuYinfeng01 | open | 2026-12-09 | 2027-01-01 |
| [#9592](https://github.com/ROCm/aiter/pull/9592) | [Triton/Gluon] [Kernel] Add grouped column-wise MXFP4 quanti... | @DaiXindi-AMD | open | 2026-12-11 | 2027-01-01 |
| [#9596](https://github.com/ROCm/aiter/pull/9596) | [Triton/Gluon] [Bugfix] Fix Sonic grouped GEMM compile failu... | @DaiXindi-AMD | open | 2026-12-11 | 2027-01-01 |
| [#9623](https://github.com/ROCm/aiter/pull/9623) | [Triton/Gluon] [Config] gfx950 gemm_afp4wfp4: eliminate VGPR... | @AviralGoelAMD | open | 2026-12-11 | 2027-01-01 |
| [#9667](https://github.com/ROCm/aiter/pull/9667) | [FlyDSL] [Kernel] [MLA] Add gfx1250 split-K sparse MLA decod... | @matthewygf | open | 2026-12-13 | 2027-01-01 |
| [#9764](https://github.com/ROCm/aiter/pull/9764) | [ASM] [Bugfix] gfx950 MLA a8w8 qh16 qseqlen2 ps_page: barrie... | @jgong5 | open | 2026-12-15 | 2027-01-01 |
| [#9802](https://github.com/ROCm/aiter/pull/9802) | [HIP] [OPUS] [Perf] Fuse EP shared expert localization into ... | @wangyukai321 | open | 2026-12-16 | 2027-01-01 |
| [#10023](https://github.com/ROCm/aiter/pull/10023) | [ASM] [Bugfix] Add a barrier before the round-2 amax write i... | @jgong5 | open | 2026-12-21 | 2026-12-31 |
| [#9992](https://github.com/ROCm/aiter/pull/9992) | [ASM] [Bugfix] gfx942 fmoe: end the scalar load clause befor... | @jgong5 | open | 2026-12-20 | 2026-12-31 |
| [#10346](https://github.com/ROCm/aiter/pull/10346) | [ASM] [Bugfix] Wait for all LDS reads before the barrier in ... | @jgong5 | open | 2026-12-27 | 2026-12-31 |
| [#6920](https://github.com/ROCm/aiter/pull/6920) | [HIP] [Bugfix] Fix LDS races in HIP chunk_gated_delta_rule_f... | @eppaneamd | open | 2026-10-25 | 2026-12-31 |
| [#10325](https://github.com/ROCm/aiter/pull/10325) | [Triton/Gluon] [Test] unified_attention: pass num_queries_pe... | @akao-amd | draft | 2026-12-27 | 2026-12-31 |
| [#9597](https://github.com/ROCm/aiter/pull/9597) | [HIP] [JIT] [Perf] Two-rank quantized reduce-scatter with an... | @radwivedula | open | 2026-12-11 | 2026-12-31 |
| [#9481](https://github.com/ROCm/aiter/pull/9481) | [Triton/Gluon] Add non-causal support to unified attention | @hyjuunn | open | 2026-12-08 | 2026-12-31 |
| [#9791](https://github.com/ROCm/aiter/pull/9791) | [Triton/Gluon] Add multimodal prefix mask support to unified... | @hyjuunn | open | 2026-12-16 | 2026-12-31 |
| [#4698](https://github.com/ROCm/aiter/pull/4698) | [Triton/Gluon] [GDN] Accept token-major w/u/g in opt-VK pref... | @JohnQin-llm | open | 2026-08-12 | 2026-12-31 |
| [#4640](https://github.com/ROCm/aiter/pull/4640) | feat(triton): enable gfx1100 MXFP4 MoE | @skyguan92 | open | 2026-08-08 | 2026-12-31 |
| [#10330](https://github.com/ROCm/aiter/pull/10330) | [ASM] [Perf] Add gfx942 MoE kernels for DeepSeek-V4.1-Flash:... | @kevinwang-gfx9 | open | 2026-12-27 | 2026-12-31 |
| [#10119](https://github.com/ROCm/aiter/pull/10119) | [ASM] [Perf] moe_w4a16: gfx942 prebuilt kernels for DeepSeek... | @kevinwang-gfx9 | open | 2026-12-22 | 2026-12-31 |
| [#9374](https://github.com/ROCm/aiter/pull/9374) | [Triton/Gluon] [Bugfix] SmoothQuant/DynamicQuant RMSNorm and... | @yhna940 | open | 2026-12-07 | 2026-12-31 |
| [#7244](https://github.com/ROCm/aiter/pull/7244) | [Triton/Gluon] [Feature] unified_attention: support causal=F... | @yuychang | open | 2026-10-31 | 2026-12-31 |
| [#10481](https://github.com/ROCm/aiter/pull/10481) | [Triton/Gluon] QSA indexer: gfx950 Gluon score and top-k ker... | @mengfei-jiang | open | 2026-12-30 | 2026-12-31 |
| [#10460](https://github.com/ROCm/aiter/pull/10460) | [Triton/Gluon] QSA sparse paged GQA: paired tiles for gfx950... | @mengfei-jiang | open | 2026-12-30 | 2026-12-31 |
| [#10492](https://github.com/ROCm/aiter/pull/10492) | [Triton/Gluon] Hyper-connection up GEMM + gated mean for gfx... | @mengfei-jiang | open | 2026-12-30 | 2026-12-31 |
| [#9743](https://github.com/ROCm/aiter/pull/9743) | [Triton/Gluon] [GDR] Optimize fused_rearrange_sigmoid_gdr de... | @victrgao | open | 2026-12-15 | 2026-12-31 |
| [#9706](https://github.com/ROCm/aiter/pull/9706) | [Triton/Gluon] [gfx1250] Gluon MXFP4 preshuffle GEMM: tuning... | @Boss2002n | open | 2026-12-14 | 2026-12-31 |
| [#7256](https://github.com/ROCm/aiter/pull/7256) | [Triton/Gluon] [CI] [gfx1250] fused_rmsnorm_add: row kernel,... | @Boss2002n | open | 2026-10-31 | 2026-12-31 |
| [#10437](https://github.com/ROCm/aiter/pull/10437) | [Triton/Gluon] [Perf] Skip the padded N of moe_gemm_a8w4 at ... | @samutamm | open | 2026-12-29 | 2026-12-31 |
| [#6830](https://github.com/ROCm/aiter/pull/6830) | [Triton/Gluon] [Kernel] Add an eight-row FP8 MQA logits path... | @iraj465 | open | 2026-10-22 | 2026-12-31 |
| [#8863](https://github.com/ROCm/aiter/pull/8863) | [Triton/Gluon] [GFX12] Add a gfx1250 Gluon AttnRes path | @omuhamma | open | 2026-11-27 | 2026-12-31 |
| [#10530](https://github.com/ROCm/aiter/pull/10530) | [Config] [gfx1250] Add 301-bucket HIP 7.18 MXFP8 32x32 IOD G... | @JiaoliangYu | open | 2026-12-31 | 2026-12-31 |
| [#10529](https://github.com/ROCm/aiter/pull/10529) | [Config] [gfx1250] Tune DSv4.1-Flash E28/E32 grouped MoE IOD... | @JiaoliangYu | open | 2026-12-31 | 2026-12-31 |
| [#10084](https://github.com/ROCm/aiter/pull/10084) | [Triton/Gluon] [Perf] FlashKDA: do not recompile the prefill... | @phambinhfin | open | 2026-12-22 | 2026-12-31 |
| [#10215](https://github.com/ROCm/aiter/pull/10215) | [ASM] [Perf] Add gemm_a16w16_decode: BF16 linear for 8 to 48... | @kevinwang-gfx9 | open | 2026-12-24 | 2026-12-31 |
| [#9147](https://github.com/ROCm/aiter/pull/9147) | [HIP] [JIT] [Perf] Add bf16 head-dim-32 FMHA forward kernel ... | @samutamm | open | 2026-12-03 | 2026-12-31 |
| [#10399](https://github.com/ROCm/aiter/pull/10399) | [FlyDSL] [Bugfix] Count complete GPU calls and reuse warmed ... | @yzhou103 | open | 2026-12-29 | 2026-12-31 |
| [#10463](https://github.com/ROCm/aiter/pull/10463) | [gfx1250] MiniMax-M3.1 EP grouped MoE: tuned rows for 16 loc... | @qichu-yun | open | 2026-12-30 | 2026-12-31 |
| [#10199](https://github.com/ROCm/aiter/pull/10199) | [ASM] [FlyDSL] [HIP] [gfx1250] DeepSeek-V4.1 TP4/DEP4 persis... | @Wanzizhu | open | 2026-12-24 | 2026-12-31 |
| [#10487](https://github.com/ROCm/aiter/pull/10487) | [Config] [gfx1250] Add DeepSeek-V4.1-Flash DEP4 tuned CSV ro... | @yhl-amd | open | 2026-12-30 | 2026-12-31 |
| [#10438](https://github.com/ROCm/aiter/pull/10438) | [FlyDSL] [Perf] Pipeline gfx1250 MegaMoE for DSV4.1 Flash EP... | @yadaish | open | 2026-12-29 | 2026-12-31 |
| [#10047](https://github.com/ROCm/aiter/pull/10047) | [Config] [gfx1250] Reuse E96/E97 grouped MoE tiles for DeepS... | @yhl-amd | open | 2026-12-21 | 2026-12-31 |
| [#10050](https://github.com/ROCm/aiter/pull/10050) | [FlyDSL] [gfx1250] Keep IOD persistent GEMM2 resident when c... | @yhl-amd | open | 2026-12-21 | 2026-12-31 |
| [#9051](https://github.com/ROCm/aiter/pull/9051) | [Triton/Gluon] gfx950: small-M Gluon gemm_a16w16 kernel for ... | @rbrugaro-amd | open | 2026-12-02 | 2026-12-31 |
| [#9625](https://github.com/ROCm/aiter/pull/9625) | Stacked moe kernel for inkling2small | @JohnNikolay84 | draft | 2026-12-11 | 2026-12-31 |
| [#10387](https://github.com/ROCm/aiter/pull/10387) | [MoE] [Bugfix] Keep calls with another block_size_M off FlyD... | @amd-bishwoadhikari | open | 2026-12-28 | 2026-12-31 |
| [#10517](https://github.com/ROCm/aiter/pull/10517) | [FlyDSL] [gfx1250] NVFP4 index scorer: ROCDL WMMA enum attri... | @qichu-yun | draft | 2026-12-31 | 2026-12-31 |
| [#10516](https://github.com/ROCm/aiter/pull/10516) | fix(mega_moe): build failures at the edges of the gfx950 Meg... | @Yaowu-Xiong | open | 2026-12-31 | 2026-12-31 |
| [#10240](https://github.com/ROCm/aiter/pull/10240) | [HIP] [Bugfix] mhc_pre_big_fuse_rmsnorm: keep the row sums o... | @francois141 | open | 2026-12-25 | 2026-12-31 |
| [#10512](https://github.com/ROCm/aiter/pull/10512) | [FlyDSL] gfx1250 MiniMax-M3.1 decode indexer: scorer XCD pla... | @qichu-yun | draft | 2026-12-31 | 2026-12-31 |
| [#7471](https://github.com/ROCm/aiter/pull/7471) | [Triton/Gluon] fp8_mqa_logits: add a deterministic option | @aarnetalman | open | 2026-11-04 | 2026-12-31 |
| [#7913](https://github.com/ROCm/aiter/pull/7913) | [FlyDSL] [HIP] [JIT] [gfx1250] MLA PS1: take 32/64-head mult... | @gbyu-amd | open | 2026-11-13 | 2026-12-31 |
| [#10515](https://github.com/ROCm/aiter/pull/10515) | [gfx1250] MiniMax-M3 decode indexer: one scorer plan for all... | @qichu-yun | draft | 2026-12-31 | 2026-12-31 |
| [#10514](https://github.com/ROCm/aiter/pull/10514) | [gfx1250] MiniMax-M3 decode index select: opt-in XCD-aligned... | @qichu-yun | draft | 2026-12-31 | 2026-12-31 |
| [#10511](https://github.com/ROCm/aiter/pull/10511) | [FlyDSL] Specialize gfx1250 grouped MXFP4 MoE execution for ... | @dorado269 | draft | 2026-12-31 | 2026-12-31 |
| [#9730](https://github.com/ROCm/aiter/pull/9730) | [FlyDSL] [CI] [QSA] Gate the FlyDSL scorer on the kernel's o... | @zovonoir | open | 2026-12-15 | 2026-12-31 |
| [#10510](https://github.com/ROCm/aiter/pull/10510) | [FlyDSL] Extend gfx1250 fused MoE route scans and specialize... | @dorado269 | draft | 2026-12-31 | 2026-12-31 |
| [#10509](https://github.com/ROCm/aiter/pull/10509) | [FlyDSL] [Perf] Add compute-bound per-token FP8 projection t... | @dorado269 | draft | 2026-12-31 | 2026-12-31 |
| [#10508](https://github.com/ROCm/aiter/pull/10508) | [FlyDSL] [Perf] Use a wave per row for large stable top-512 ... | @dorado269 | draft | 2026-12-31 | 2026-12-31 |
| [#10507](https://github.com/ROCm/aiter/pull/10507) | [Config] [gfx1250] Tune Gluon A16W16 router GEMM for N=512 a... | @dorado269 | draft | 2026-12-31 | 2026-12-31 |
| [#10506](https://github.com/ROCm/aiter/pull/10506) | [Fix] [FlyDSL] Include N in the grouped A8W4 GEMM specializa... | @dorado269 | draft | 2026-12-31 | 2026-12-31 |
| [#9666](https://github.com/ROCm/aiter/pull/9666) | [FlyDSL] [Perf] Fuse the DSv4.1 wq_b query RoPE and MXFP8 qu... | @radwivedula | open | 2026-12-13 | 2026-12-31 |
| [#10411](https://github.com/ROCm/aiter/pull/10411) | [FlyDSL] [Kernel] Improve gfx1250 activation, TopK and paged... | @yanguahe | open | 2026-12-29 | 2026-12-31 |
| [#10409](https://github.com/ROCm/aiter/pull/10409) | [FlyDSL] [Kernel] Add gfx1250 RoPE and RMSNorm FlyDSL paths | @yanguahe | open | 2026-12-29 | 2026-12-31 |
| [#10410](https://github.com/ROCm/aiter/pull/10410) | [FlyDSL] [Feature] Add FlyDSL peer all-gather on gfx1250 | @yanguahe | open | 2026-12-29 | 2026-12-31 |
| [#10398](https://github.com/ROCm/aiter/pull/10398) | [FlyDSL] [Fix] MegaMoEV2: combine_wire="bf16" assertion on E... | @Yaowu-Xiong | open | 2026-12-29 | 2026-12-31 |
| [#9939](https://github.com/ROCm/aiter/pull/9939) | [FlyDSL] [gfx1250] Introduce single-copy IOD-aware weight pl... | @Zzz9990 | open | 2026-12-18 | 2026-12-31 |
| [#9445](https://github.com/ROCm/aiter/pull/9445) | [Config] Tune Qwen3.5 & Qwen3.8 FP8 PTPC GEMMs on MI308X | @sammysun0711 | open | 2026-12-08 | 2026-12-31 |
| [#9383](https://github.com/ROCm/aiter/pull/9383) | perf(moe): skip gfx942 block-scale stage-1 split-K above one... | @tc3oliver | open | 2026-12-07 | 2026-12-31 |
| [#7342](https://github.com/ROCm/aiter/pull/7342) | [Triton/Gluon] [CI] [DO NOT MERGE] : Migrating Triton tests ... | @pelumi1163 | open | 2026-11-02 | 2026-12-31 |
| [#7412](https://github.com/ROCm/aiter/pull/7412) | [FlyDSL] FP8 MQA logits improvements for gfx950 | @vpietila-amd | open | 2026-11-03 | 2026-12-31 |
| [#8364](https://github.com/ROCm/aiter/pull/8364) | [FlyDSL] gfx1250 MoE A1 quant: emit the shared expert's MXFP... | @lirui927 | open | 2026-11-20 | 2026-12-31 |
| [#8723](https://github.com/ROCm/aiter/pull/8723) | [Config] perf(gfx1250): tune DSV4.1-Flash mono-TP4 grouped M... | @vecheruk-amd | open | 2026-11-26 | 2026-12-31 |
| [#9317](https://github.com/ROCm/aiter/pull/9317) | [HIP] perf(mla/fp8): eliminate gfx950 KV LDS bank conflicts | @djsaunde | open | 2026-12-06 | 2026-12-31 |
| [#9345](https://github.com/ROCm/aiter/pull/9345) | [ASM] [Bugfix] gfx950 hd192 MHA v3 forward: barrier before t... | @jgong5 | open | 2026-12-07 | 2026-12-31 |
| [#9482](https://github.com/ROCm/aiter/pull/9482) | [Config] [gfx950] Llama-3.3-70B / Llama-3.1-405B BF16 small-... | @afriedri-amd | open | 2026-12-08 | 2026-12-31 |
| [#9545](https://github.com/ROCm/aiter/pull/9545) | [FlyDSL] Add greedy grouped MoE tuner and optimize gfx1250 F... | @yadaish | open | 2026-12-10 | 2026-12-31 |
| [#10291](https://github.com/ROCm/aiter/pull/10291) | [FlyDSL] [Feature] Add pre_act_hook to flydsl_moe_stage1 and... | @xysheng-AMD | open | 2026-12-25 | 2026-12-31 |
| [#10008](https://github.com/ROCm/aiter/pull/10008) | [Bugfix] Reject unsupported gfx11 block-FP8 CK MoE stages in... | @Woody-Hu | open | 2026-12-21 | 2026-12-31 |
| [#8107](https://github.com/ROCm/aiter/pull/8107) | [Triton/Gluon] [Bugfix] Derive split-K params for explicit g... | @Woody-Hu | open | 2026-11-17 | 2026-12-31 |
| [#8883](https://github.com/ROCm/aiter/pull/8883) | [Triton/Gluon] [Perf] [gfx1250] unified attention: two-KV-he... | @akao-amd | open | 2026-11-28 | 2026-12-31 |
| [#9966](https://github.com/ROCm/aiter/pull/9966) | [HIP] [Perf] MHA v4: MXFP8 hd128 quantize chain in three lau... | @eppaneamd | draft | 2026-12-18 | 2026-12-30 |
| [#10181](https://github.com/ROCm/aiter/pull/10181) | [HIP] Leave execution headroom for gfx1250 Lamport all-reduc... | @akao-amd | draft | 2026-12-24 | 2026-12-30 |
| [#10428](https://github.com/ROCm/aiter/pull/10428) | [Docs] Fix relative link to op_tests/opus in README | @agilealpha1 | open | 2026-12-29 | 2026-12-30 |
| [#9988](https://github.com/ROCm/aiter/pull/9988) | [HIP] [CI] fix(fp8): fix OCP E4M3FN on gfx950/gfx12xx and 32... | @djsaunde | open | 2026-12-19 | 2026-12-30 |
| [#9714](https://github.com/ROCm/aiter/pull/9714) | MHA v4: gfx942 constants for the causal kv_splits="auto" mod... | @jcaraban | open | 2026-12-14 | 2026-12-30 |
| [#10483](https://github.com/ROCm/aiter/pull/10483) | [ASM] [HIP] MHA v4: native in-kernel dense kv_splits for hd1... | @jcaraban | open | 2026-12-30 | 2026-12-30 |
| [#9735](https://github.com/ROCm/aiter/pull/9735) | [Triton/Gluon] [Feature] Add FP8-compressed all-reduce + res... | @amgddm | open | 2026-12-15 | 2026-12-30 |
| [#9846](https://github.com/ROCm/aiter/pull/9846) | [Triton/Gluon] [gfx1250] Gluon A8W8 blockscale GEMM: tuning ... | @Boss2002n | open | 2026-12-17 | 2026-12-30 |
| [#8727](https://github.com/ROCm/aiter/pull/8727) | [Triton/Gluon] [Bugfix] Fix zero outputs of RMSNorm forward ... | @menglcai-amd | open | 2026-11-26 | 2026-12-30 |
| [#9044](https://github.com/ROCm/aiter/pull/9044) | [Triton/Gluon] Reduce the tuning search space | @Boss2002n | open | 2026-12-02 | 2026-12-30 |
| [#9847](https://github.com/ROCm/aiter/pull/9847) | [Triton/Gluon] [gfx1250] Gluon A8W8 blockscale GEMM: tuning ... | @Boss2002n | open | 2026-12-17 | 2026-12-30 |
| [#6810](https://github.com/ROCm/aiter/pull/6810) | [FlyDSL] FlyDSL FCA | @Boss2002n | open | 2026-10-21 | 2026-12-30 |
| [#7118](https://github.com/ROCm/aiter/pull/7118) | [Triton/Gluon] gfx1250 fused Q/K Gemma RMSNorm + MRoPE for Q... | @Boss2002n | open | 2026-10-28 | 2026-12-30 |
| [#9874](https://github.com/ROCm/aiter/pull/9874) | [Triton/Gluon] [gfx1250] Gluon BF16 GEMM: tuning keys (kerne... | @Boss2002n | open | 2026-12-17 | 2026-12-30 |
| [#7041](https://github.com/ROCm/aiter/pull/7041) | [Triton/Gluon] tuning_on_benchmarks | @Boss2002n | open | 2026-10-27 | 2026-12-30 |
| [#9783](https://github.com/ROCm/aiter/pull/9783) | [Triton/Gluon] [gfx1250] Gluon MXFP8 preshuffle GEMM: tuning... | @Boss2002n | open | 2026-12-15 | 2026-12-30 |
| [#9782](https://github.com/ROCm/aiter/pull/9782) | [Triton/Gluon] [gfx1250] Gluon MXFP8 preshuffle GEMM: tuning... | @Boss2002n | open | 2026-12-15 | 2026-12-30 |
| [#9707](https://github.com/ROCm/aiter/pull/9707) | [Triton/Gluon] [Config] [gfx1250] Gluon MXFP4 preshuffle GEM... | @Boss2002n | open | 2026-12-14 | 2026-12-30 |
| [#9875](https://github.com/ROCm/aiter/pull/9875) | [Triton/Gluon] [Config] [gfx1250] Gluon BF16 GEMM: tuning ke... | @Boss2002n | open | 2026-12-17 | 2026-12-30 |
| [#9876](https://github.com/ROCm/aiter/pull/9876) | [Triton/Gluon] [gfx1250] Gluon BF16 GEMM: tuning keys (tuner... | @Boss2002n | open | 2026-12-17 | 2026-12-30 |
| [#9781](https://github.com/ROCm/aiter/pull/9781) | [Triton/Gluon] [Config] [gfx1250] Gluon MXFP8 preshuffle GEM... | @Boss2002n | open | 2026-12-15 | 2026-12-30 |
| [#9708](https://github.com/ROCm/aiter/pull/9708) | [Triton/Gluon] [gfx1250] Gluon MXFP4 preshuffle GEMM: tuning... | @Boss2002n | open | 2026-12-14 | 2026-12-30 |
| [#9848](https://github.com/ROCm/aiter/pull/9848) | [Triton/Gluon] [gfx1250] Gluon A8W8 blockscale GEMM: tuning ... | @Boss2002n | open | 2026-12-17 | 2026-12-30 |
| [#6755](https://github.com/ROCm/aiter/pull/6755) | [Triton/Gluon] gfx950 Gluon unified attention: skip stale V ... | @WhatGhost | open | 2026-10-21 | 2026-12-30 |
| [#10439](https://github.com/ROCm/aiter/pull/10439) | [Triton/Gluon] fix(quant): guard zero-scale division in _gen... | @ankitgala007 | open | 2026-12-29 | 2026-12-30 |
| [#7789](https://github.com/ROCm/aiter/pull/7789) | [Triton/Gluon] [CI] attn_res_gate: gfx1250 Gluon TDM and arc... | @yanxuer-999 | open | 2026-11-11 | 2026-12-30 |
| [#9793](https://github.com/ROCm/aiter/pull/9793) | [Triton/Gluon] Add fused RMSNorm indexed gated residual | @leiwan-amdeng | open | 2026-12-16 | 2026-12-30 |
| [#9214](https://github.com/ROCm/aiter/pull/9214) | [Triton/Gluon] [Perf] Fuse grouped RMSNorm and the attention... | @junhaha666 | open | 2026-12-04 | 2026-12-30 |
| [#10471](https://github.com/ROCm/aiter/pull/10471) | [Triton/Gluon] [gfx950] [Bugfix] FlashKDA: row offsets of ev... | @whx-sjtu | draft | 2026-12-30 | 2026-12-30 |
| [#10442](https://github.com/ROCm/aiter/pull/10442) | [Triton/Gluon] [Config] [gfx908] Add preshuffled INT8 and A1... | @curvedinf | open | 2026-12-29 | 2026-12-30 |
| [#10444](https://github.com/ROCm/aiter/pull/10444) | [Triton/Gluon] [Config] [gfx908] Add gated/fused A16W16 GEMM... | @curvedinf | open | 2026-12-29 | 2026-12-30 |
| [#10440](https://github.com/ROCm/aiter/pull/10440) | [Triton/Gluon] Parameterize w_blockscale_n in moe_gemm_a8w8_... | @curvedinf | open | 2026-12-29 | 2026-12-30 |
| [#9466](https://github.com/ROCm/aiter/pull/9466) | [Triton/Gluon] [Config] [gfx1250] Tune Muse Spark's EP exper... | @amd-ruitang3 | open | 2026-12-08 | 2026-12-30 |
| [#10216](https://github.com/ROCm/aiter/pull/10216) | [ASM] Add gemm_a16w16_large_m: BF16 linear for 1024 to 65536... | @kevinwang-gfx9 | open | 2026-12-24 | 2026-12-30 |
| [#10459](https://github.com/ROCm/aiter/pull/10459) | [gfx1250] MiniMax-M3 decode indexer: one scorer plan for all... | @qichu-yun | open | 2026-12-30 | 2026-12-30 |
| [#10373](https://github.com/ROCm/aiter/pull/10373) | [Config] [Perf] Add gfx942 decode rows for the Qwen3.5/3.6/4... | @jin-amd | open | 2026-12-28 | 2026-12-30 |
| [#7980](https://github.com/ROCm/aiter/pull/7980) | [CK] [Perf] [MoE] fused_moe: keep CK split-K under swiglu_li... | @eppaneamd | open | 2026-11-15 | 2026-12-30 |
| [#7280](https://github.com/ROCm/aiter/pull/7280) | [Perf] mha: flash_attn_varlen_fp8_pertensor_func writes into... | @vorapolsiloai | open | 2026-11-01 | 2026-12-30 |
| [#10307](https://github.com/ROCm/aiter/pull/10307) | [ASM] [Perf] gemm_a16w16_decode: packed-weight kernels for 1... | @kevinwang-gfx9 | open | 2026-12-26 | 2026-12-30 |
| [#10376](https://github.com/ROCm/aiter/pull/10376) | [Config] [Perf] Add gfx942 BF16 GEMM rows for Qwen4-35B-A3B ... | @jin-amd | open | 2026-12-28 | 2026-12-30 |
| [#10193](https://github.com/ROCm/aiter/pull/10193) | [FlyDSL] gfx942 a16w4: decode MXFP4 weights through bf16 byt... | @MHYangAMD | open | 2026-12-24 | 2026-12-30 |
| [#10458](https://github.com/ROCm/aiter/pull/10458) | [gfx1250] MiniMax-M3 decode index select: opt-in XCD-aligned... | @qichu-yun | open | 2026-12-30 | 2026-12-30 |
| [#10480](https://github.com/ROCm/aiter/pull/10480) | [Feature] Add FlyDSL block-sparse attention for gfx1151 | @klin-amd | draft | 2026-12-30 | 2026-12-30 |
| [#10457](https://github.com/ROCm/aiter/pull/10457) | [gfx1250] MiniMax-M3.1 TP1 QKV chain: an opt-in entry for 49... | @qichu-yun | draft | 2026-12-30 | 2026-12-30 |
| [#6955](https://github.com/ROCm/aiter/pull/6955) | [Triton/Gluon] Take sparse MLA's native fp8 dtype from get_f... | @jin-amd | open | 2026-10-26 | 2026-12-30 |
| [#9744](https://github.com/ROCm/aiter/pull/9744) | [Triton/Gluon] [Bugfix] [MoE] clip(): stop inline-asm v_min_... | @yuzhouo7 | open | 2026-12-15 | 2026-12-30 |
| [#10261](https://github.com/ROCm/aiter/pull/10261) | [ASM] [CI] [Bugfix] Scale softmax P before the FP8 cast in t... | @yuzhouo7 | open | 2026-12-25 | 2026-12-30 |
| [#9852](https://github.com/ROCm/aiter/pull/9852) | [FlyDSL] [Perf] radix top-k: larger candidate buffer on gfx9... | @yuzhouo7 | open | 2026-12-17 | 2026-12-30 |
| [#10383](https://github.com/ROCm/aiter/pull/10383) | [ASM] [FlyDSL] [OPUS] [PA] Survey gfx1250 KV page homes at s... | @fangche123 | open | 2026-12-28 | 2026-12-30 |
| [#10419](https://github.com/ROCm/aiter/pull/10419) | [HIP] [ASM] Build per-layer routing records for gfx1250 FP8 ... | @fangche123 | open | 2026-12-29 | 2026-12-30 |
| [#10421](https://github.com/ROCm/aiter/pull/10421) | [ASM] [HIP] [Perf] Launch paired and automatic gfx1250 PA re... | @fangche123 | open | 2026-12-29 | 2026-12-30 |
| [#10031](https://github.com/ROCm/aiter/pull/10031) | [Config] [MoE] Add Kimi-K2 MXFP4 grouped MoE tuning configs ... | @mqhc2020 | draft | 2026-12-21 | 2026-12-30 |
| [#9864](https://github.com/ROCm/aiter/pull/9864) | [HIP] [Perf] skinny_gemm: GLM-5.3-Flash in_proj, lm_head and... | @kevinwang-gfx9 | open | 2026-12-17 | 2026-12-30 |
| [#10361](https://github.com/ROCm/aiter/pull/10361) | [FlyDSL] [Perf] gfx942 a8w4 gemm1: decode MXFP4 through a ne... | @MHYangAMD | open | 2026-12-28 | 2026-12-30 |
| [#9752](https://github.com/ROCm/aiter/pull/9752) | [MoE] NVFP4 fused_moe backend: write the caller's output buf... | @sshlyapn | open | 2026-12-15 | 2026-12-30 |
| [#10472](https://github.com/ROCm/aiter/pull/10472) | [FlyDSL] Post-attention monokernel on the INT8 GEMM | @ksikiric | draft | 2026-12-30 | 2026-12-30 |
| [#10386](https://github.com/ROCm/aiter/pull/10386) | [HIP] [gfx950] [Bugfix] MLA RoPE: keep the sin products out ... | @yzhou103 | open | 2026-12-28 | 2026-12-30 |
| [#9126](https://github.com/ROCm/aiter/pull/9126) | [Config] [Perf] Tune Muse Spark Open BF16 GEMMs on gfx1250 | @amd-ruitang3 | open | 2026-12-03 | 2026-12-30 |
| [#9199](https://github.com/ROCm/aiter/pull/9199) | [FlyDSL] gfx1250 grouped a8w4 MoE: return unweighted EP slot... | @amd-ruitang3 | open | 2026-12-04 | 2026-12-30 |
| [#9465](https://github.com/ROCm/aiter/pull/9465) | [FlyDSL] Muse post-expert combine: read the slots from group... | @amd-ruitang3 | open | 2026-12-08 | 2026-12-30 |
| [#10449](https://github.com/ROCm/aiter/pull/10449) | [ASM] [Bugfix] Keep the gfx950 blockscale MoE stage-1 reads ... | @jgong5 | open | 2026-12-29 | 2026-12-30 |
| [#10451](https://github.com/ROCm/aiter/pull/10451) | [Bugfix] Return the final LSE from gfx950 MLA decode with on... | @jgong5 | open | 2026-12-29 | 2026-12-30 |
| [#10293](https://github.com/ROCm/aiter/pull/10293) | [Triton/Gluon] [Perf] Tune dense Dao-AI FA3 FP8 forward on g... | @klin-amd | draft | 2026-12-25 | 2026-12-30 |
| [#10290](https://github.com/ROCm/aiter/pull/10290) | [Triton/Gluon] [Perf] Tune dense Dao-AI FA2 and FA3 forward ... | @klin-amd | draft | 2026-12-25 | 2026-12-30 |
| [#9778](https://github.com/ROCm/aiter/pull/9778) | [Triton] Add a C/C++ API for JIT-compiled MHA forward on ROC... | @klin-amd | draft | 2026-12-15 | 2026-12-30 |
| [#10289](https://github.com/ROCm/aiter/pull/10289) | [Triton/Gluon] [Perf] Tune dense Dao-AI FA2 and FA3 forward ... | @klin-amd | draft | 2026-12-25 | 2026-12-30 |
| [#9991](https://github.com/ROCm/aiter/pull/9991) | [Feature] Add gfx1201 MHA v4 forward with FlyDSL | @klin-amd | draft | 2026-12-20 | 2026-12-30 |
| [#10288](https://github.com/ROCm/aiter/pull/10288) | [Triton/Gluon] [Perf] Tune dense Dao-AI FA2 and FA3 forward ... | @klin-amd | draft | 2026-12-25 | 2026-12-30 |
| [#9990](https://github.com/ROCm/aiter/pull/9990) | [Triton/Gluon] [Feature] Add gfx1201 MHA v4 forward with Tri... | @klin-amd | draft | 2026-12-20 | 2026-12-30 |
| [#10284](https://github.com/ROCm/aiter/pull/10284) | [Triton/Gluon] [Perf] Tune dense Dao-AI FA2 and FA3 forward ... | @klin-amd | draft | 2026-12-25 | 2026-12-30 |
| [#10275](https://github.com/ROCm/aiter/pull/10275) | [Triton/Gluon] [Hardware] Add gfx1100 defaults for batched a... | @klin-amd | draft | 2026-12-25 | 2026-12-30 |
| [#7746](https://github.com/ROCm/aiter/pull/7746) | [Triton/Gluon] [Perf] [gfx1250] RMSNorm forward: 4 programs ... | @akao-amd | open | 2026-11-10 | 2026-12-30 |
| [#9380](https://github.com/ROCm/aiter/pull/9380) | [Triton/Gluon] [Perf] [gfx1250] Fuse decode histogram and st... | @akao-amd | open | 2026-12-07 | 2026-12-30 |
| [#5571](https://github.com/ROCm/aiter/pull/5571) | [CK] Yzhou/fmoe runcfg gatemode verify | @yzhou103 | open | 2026-09-16 | 2026-12-30 |
| [#10337](https://github.com/ROCm/aiter/pull/10337) | [ASM] [HIP] [Bugfix] Launch the gfx942 emsort fmoe kernel on... | @eppaneamd | open | 2026-12-27 | 2026-12-30 |
| [#7148](https://github.com/ROCm/aiter/pull/7148) | [JIT] [CI] fix(jit): treat a zombie lock holder as dead in F... | @Woody-Hu | open | 2026-10-29 | 2026-12-30 |
| [#10179](https://github.com/ROCm/aiter/pull/10179) | [Bugfix] [MoE] fused_moe: refuse a block_size_M the a8w4 Fly... | @Arist12 | open | 2026-12-23 | 2026-12-30 |
| [#9486](https://github.com/ROCm/aiter/pull/9486) | [Triton/Gluon] [Bugfix] Honor row strides in GDN/KDA l2norm ... | @yhna940 | open | 2026-12-08 | 2026-12-30 |
| [#9268](https://github.com/ROCm/aiter/pull/9268) | [CK] [Hardware] Skip FP8 instances when building ck_gemm_a8w... | @curvedinf | open | 2026-12-04 | 2026-12-30 |
| [#10417](https://github.com/ROCm/aiter/pull/10417) | [review-pr] Lead the card with code defects, and close the g... | @zufayu | open | 2026-12-29 | 2026-12-30 |
| [#10415](https://github.com/ROCm/aiter/pull/10415) | [FlyDSL] [Perf] Two-pass GDN prefill for FP32 and BF16 state... | @eppaneamd | open | 2026-12-29 | 2026-12-30 |
| [#8408](https://github.com/ROCm/aiter/pull/8408) | [CK] [Bugfix] gemm_moe_tune: give FLAT asm candidates fused_... | @eppaneamd | open | 2026-11-20 | 2026-12-30 |
| [#9979](https://github.com/ROCm/aiter/pull/9979) | [Config] [Perf] Qwen3.8-Flash-Next gfx950: 9 FlyDSL BF16 GEM... | @eppaneamd | open | 2026-12-19 | 2026-12-30 |
| [#10443](https://github.com/ROCm/aiter/pull/10443) | [Bugfix] Use uncached IPC input pool for custom all-reduce o... | @curvedinf | open | 2026-12-29 | 2026-12-30 |
| [#10447](https://github.com/ROCm/aiter/pull/10447) | [ASM] [Bugfix] Bound the Q reads in gfx950 MLA a16w16 qh8 qs... | @jgong5 | open | 2026-12-29 | 2026-12-30 |
| [#10448](https://github.com/ROCm/aiter/pull/10448) | [Bugfix] Pass the split limit to the reduce in mla_v40_decod... | @jgong5 | open | 2026-12-29 | 2026-12-30 |
| [#10450](https://github.com/ROCm/aiter/pull/10450) | [ASM] [Bugfix] Add the missing load waits in two gfx950 novs... | @jgong5 | open | 2026-12-29 | 2026-12-30 |
| [#9789](https://github.com/ROCm/aiter/pull/9789) | [Triton/Gluon] Extend gemm_a16w8_blockscale with bias, per-c... | @kxyk99 | open | 2026-12-16 | 2026-12-30 |
| [#9844](https://github.com/ROCm/aiter/pull/9844) | [Triton/Gluon] : Add rel_bias calculation to unified attenti... | @rahulbatra85 | open | 2026-12-17 | 2026-12-30 |
| [#9898](https://github.com/ROCm/aiter/pull/9898) | [Triton/Gluon] [Perf] unified_attention: 3D split-KV launch ... | @mpashkovskii | open | 2026-12-18 | 2026-12-30 |
| [#9266](https://github.com/ROCm/aiter/pull/9266) | [Triton/Gluon] [gfx908] Add gemm_a8w8_blockscale DEFAULT.jso... | @curvedinf | open | 2026-12-04 | 2026-12-30 |
| [#9806](https://github.com/ROCm/aiter/pull/9806) | [CK] [MoE] [Bugfix] CK-Tile MXFP4 MoE stage 1: sum split-K p... | @eppaneamd | open | 2026-12-16 | 2026-12-30 |
| [#7538](https://github.com/ROCm/aiter/pull/7538) | [CK] [JIT] [Feature] Add model-specific MXFP4 A4W4 tuning pr... | @DaiXindi-AMD | open | 2026-11-06 | 2026-12-30 |
| [#7849](https://github.com/ROCm/aiter/pull/7849) | [CI] Re-enable single-node multi-GPU MoE tests | @gyohuangxin | open | 2026-11-12 | 2026-12-30 |
| [#8336](https://github.com/ROCm/aiter/pull/8336) | [HIP] Use type aliases for the vector types of mha_v4_quant'... | @echen4096 | open | 2026-11-20 | 2026-12-30 |
| [#8656](https://github.com/ROCm/aiter/pull/8656) | [HIP] [quant] per_group_quant_hip: allocate the padded MX-sh... | @ganyi1996ppo | open | 2026-11-25 | 2026-12-30 |
| [#8880](https://github.com/ROCm/aiter/pull/8880) | [FlyDSL] [gfx1250] MegaMoE compact plan: flush LDS stores be... | @yhl-amd | open | 2026-11-28 | 2026-12-30 |
| [#8906](https://github.com/ROCm/aiter/pull/8906) | [FlyDSL] [gfx1250] FP8 prefill FMHA: carry_state, persistent... | @gbyu-amd | open | 2026-11-30 | 2026-12-30 |
| [#8907](https://github.com/ROCm/aiter/pull/8907) | [FlyDSL] [gfx1250] gather_kv_b_proj: A-resident head-loop ke... | @gbyu-amd | open | 2026-11-30 | 2026-12-30 |
| [#9103](https://github.com/ROCm/aiter/pull/9103) | HSTU bwd: fix the prologue LDS race by zeroing the Q/dO tile... | @hellozhuo-amd | open | 2026-12-02 | 2026-12-30 |
| [#9286](https://github.com/ROCm/aiter/pull/9286) | [ASM] [Bugfix] Set the query-length mask registers before th... | @jgong5 | open | 2026-12-05 | 2026-12-30 |
| [#9315](https://github.com/ROCm/aiter/pull/9315) | [Triton/Gluon] [Feature] Add Mamba2 selective_state_update k... | @arcusbuilds | open | 2026-12-05 | 2026-12-30 |
| [#9450](https://github.com/ROCm/aiter/pull/9450) | [Config] Tune DeepSeek-V4.1-Flash BF16 GEMMs on MI308X | @ZhiweiYan-96 | open | 2026-12-08 | 2026-12-30 |
| [#9500](https://github.com/ROCm/aiter/pull/9500) | [FlyDSL] MoE stage 2: optional sorted-order A rows (a_sorted... | @mawong-amd | open | 2026-12-09 | 2026-12-30 |
| [#9665](https://github.com/ROCm/aiter/pull/9665) | [Bugfix] Pack INT4 values along the last dimension | @Zhuoxi2000 | open | 2026-12-13 | 2026-12-30 |
| [#9683](https://github.com/ROCm/aiter/pull/9683) | [DO NOT MERGE] test: post-merge run-ci gate validation | @gyohuangxin | open | 2026-12-14 | 2026-12-30 |
| [#9969](https://github.com/ROCm/aiter/pull/9969) | [op_tests] Share MiniMax M3 prefill test helpers | @fsx950223 | draft | 2026-12-19 | 2026-12-30 |
| [#10351](https://github.com/ROCm/aiter/pull/10351) | [FlyDSL] [QSA] Expose sparse-prefill head-shape capability q... | @zovonoir | open | 2026-12-28 | 2026-12-30 |
| [#10024](https://github.com/ROCm/aiter/pull/10024) | [ASM] [Bugfix] gfx950 MLA a8w8 qh16 qseqlen4 msk0_ps: comple... | @jgong5 | open | 2026-12-21 | 2026-12-29 |
| [#9546](https://github.com/ROCm/aiter/pull/9546) | [HIP] [Bugfix] Fix MLA qh8 single-split decode and planner a... | @kaiyang-1 | open | 2026-12-10 | 2026-12-29 |
| [#6175](https://github.com/ROCm/aiter/pull/6175) | [FlyDSL] [CI] HSTU Backward performance improvement | @damien-lejeune | open | 2026-10-06 | 2026-12-29 |
| [#9452](https://github.com/ROCm/aiter/pull/9452) | [FlyDSL] [Perf] Tune MegaMoE S1F shared-expert prefill on gf... | @yanguahe | draft | 2026-12-08 | 2026-12-29 |
| [#9455](https://github.com/ROCm/aiter/pull/9455) | [FlyDSL] [Perf] Add resident compact STREAM MegaMoE for gfx1... | @yanguahe | draft | 2026-12-08 | 2026-12-29 |
| [#9461](https://github.com/ROCm/aiter/pull/9461) | [FlyDSL] [gfx1250] Add four-stage MegaMoE for EP4 prefill (T... | @yanguahe | draft | 2026-12-08 | 2026-12-29 |
| [#4136](https://github.com/ROCm/aiter/pull/4136) | [FlyDSL] [JIT] jagged_dense_bmm_broadcast_add (MI300X, MI355... | @anhminhnguyenhoang | open | 2026-07-08 | 2026-12-29 |
| [#9187](https://github.com/ROCm/aiter/pull/9187) | [FlyDSL] One-stage fused MoE for many small experts: bf16, M... | @nholmber | open | 2026-12-03 | 2026-12-29 |
| [#9261](https://github.com/ROCm/aiter/pull/9261) | [HIP] [Bugfix] Restrict v_pk_mul_f32 inline asm guards to CD... | @curvedinf | open | 2026-12-04 | 2026-12-29 |
| [#9970](https://github.com/ROCm/aiter/pull/9970) | [HIP] [Perf] MHA v4: MXFP6 hd128 quantize chain in two launc... | @eppaneamd | draft | 2026-12-19 | 2026-12-29 |
| [#9263](https://github.com/ROCm/aiter/pull/9263) | [Triton/Gluon] [Config] [gfx908] Add gemm_a16w16 DEFAULT.jso... | @curvedinf | open | 2026-12-04 | 2026-12-29 |
| [#9267](https://github.com/ROCm/aiter/pull/9267) | [Triton/Gluon] [Config] [gfx908] Add mha DEFAULT.json config | @curvedinf | open | 2026-12-04 | 2026-12-29 |
| [#9275](https://github.com/ROCm/aiter/pull/9275) | [gfx908] Add tuned gfx908 INT8 rows to a8w8_tuned_gemm.csv | @curvedinf | open | 2026-12-04 | 2026-12-29 |
| [#9272](https://github.com/ROCm/aiter/pull/9272) | [Triton/Gluon] [Config] [gfx908] Add pa_decode, mla_decode_r... | @curvedinf | open | 2026-12-04 | 2026-12-29 |
| [#9271](https://github.com/ROCm/aiter/pull/9271) | [Triton/Gluon] [Config] [gfx908] Add INT8 and batched GEMM D... | @curvedinf | open | 2026-12-04 | 2026-12-29 |
| [#9265](https://github.com/ROCm/aiter/pull/9265) | [Triton/Gluon] [Config] [gfx908] Add unified_attention DEFAU... | @curvedinf | open | 2026-12-04 | 2026-12-29 |
| [#9273](https://github.com/ROCm/aiter/pull/9273) | [Triton/Gluon] [Bugfix] Zero-initialize dk/dv for causal fus... | @curvedinf | open | 2026-12-04 | 2026-12-29 |
| [#9755](https://github.com/ROCm/aiter/pull/9755) | [HIP] [FlyDSL] [JIT] [Perf] gfx942: 2-16 token MoE for DeepS... | @LiuYinfeng01 | open | 2026-12-15 | 2026-12-29 |
| [#7497](https://github.com/ROCm/aiter/pull/7497) | [FlyDSL] [CI] [MoE] Intra-node EP dispatch/combine without t... | @yhl-amd | open | 2026-11-05 | 2026-12-29 |
| [#9264](https://github.com/ROCm/aiter/pull/9264) | [HIP] [Hardware] Allow gfx908 in cpp_itfs JIT arch validatio... | @curvedinf | open | 2026-12-04 | 2026-12-29 |
| [#9259](https://github.com/ROCm/aiter/pull/9259) | [Triton/Gluon] [JIT] [Hardware] Add gfx908 arch support | @curvedinf | open | 2026-12-04 | 2026-12-29 |
| [#9688](https://github.com/ROCm/aiter/pull/9688) | [HIP] [FlyDSL] [JIT] [Perf] gfx942: deterministic one-token ... | @LiuYinfeng01 | open | 2026-12-14 | 2026-12-29 |
| [#10287](https://github.com/ROCm/aiter/pull/10287) | [ROCm] Tune FP8 block-scaled GEMM for gfx1151 projection sha... | @keneoneth | draft | 2026-12-25 | 2026-12-29 |
| [#10207](https://github.com/ROCm/aiter/pull/10207) | [ASM] [Perf] Add gemm_bf16_small_m: gfx942 BF16 GEMM for up ... | @kevinwang-gfx9 | open | 2026-12-24 | 2026-12-29 |
| [#10309](https://github.com/ROCm/aiter/pull/10309) | [ASM] [Perf] Add paged_attn_decode and paged_attn_decode_lon... | @kevinwang-gfx9 | open | 2026-12-26 | 2026-12-29 |
| [#9440](https://github.com/ROCm/aiter/pull/9440) | [FlyDSL] [Perf] Pull AR + Gemma RMSNorm: MXFP8 output in the... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-29 |
| [#8646](https://github.com/ROCm/aiter/pull/8646) | [HIP] [OPUS] [JIT] [Feature] MoE token permute/unpermute, fo... | @Fyzyukk | open | 2026-11-25 | 2026-12-29 |
| [#8698](https://github.com/ROCm/aiter/pull/8698) | [Triton/Gluon] Dynamic per-token FP8 outputs for the DiT Ada... | @Shan2L | open | 2026-11-25 | 2026-12-29 |
| [#10384](https://github.com/ROCm/aiter/pull/10384) | [FlyDSL] [HIP] [gfx1250] MiniMax-M3.1 decode launch kernels ... | @nsusanto | draft | 2026-12-28 | 2026-12-29 |
| [#9834](https://github.com/ROCm/aiter/pull/9834) | [Config] MiniMax-M3.1 TP4 gfx1250: 34 retuned mxscale bpresh... | @nsusanto | draft | 2026-12-16 | 2026-12-29 |
| [#9804](https://github.com/ROCm/aiter/pull/9804) | [HIP] [JIT] Wave32 fixes for four ops on Radeon (gfx1200/gfx... | @RichardChamberlain1 | open | 2026-12-16 | 2026-12-29 |
| [#8707](https://github.com/ROCm/aiter/pull/8707) | [HIP] [JIT] [Perf] Fuse MoE route sort and MXFP8 activation ... | @cpersson-amd | open | 2026-11-25 | 2026-12-29 |
| [#9803](https://github.com/ROCm/aiter/pull/9803) | [HIP] Seven small fixes for Radeon (gfx1200/gfx1201) correct... | @RichardChamberlain1 | open | 2026-12-16 | 2026-12-29 |
| [#9233](https://github.com/ROCm/aiter/pull/9233) | [FlyDSL] [gfx1250] DSv4.1 bmm mx32 rows: pick the pipelined ... | @yhl-amd | open | 2026-12-04 | 2026-12-29 |
| [#8732](https://github.com/ROCm/aiter/pull/8732) | [FlyDSL] [Feature] Add gfx11 varlen attention and fused QKV ... | @klin-amd | open | 2026-11-26 | 2026-12-29 |
| [#10431](https://github.com/ROCm/aiter/pull/10431) | [Perf] Tune gfx1151 Flash Attention for strided QKV and sing... | @klin-amd | draft | 2026-12-29 | 2026-12-29 |
| [#9509](https://github.com/ROCm/aiter/pull/9509) | [HIP] [gfx1250] comms: CU and SDMA all-to-all for the DP lm_... | @TennyWang1223 | open | 2026-12-09 | 2026-12-29 |
| [#8058](https://github.com/ROCm/aiter/pull/8058) | [FlyDSL] [gfx1250] mx32 GEMM: the _pl K loop also runs at ti... | @yhl-amd | open | 2026-11-16 | 2026-12-29 |
| [#9773](https://github.com/ROCm/aiter/pull/9773) | [HIP] [Feature] Lamport one-shot all-reduce of fp16/bf16 inp... | @eppaneamd | open | 2026-12-15 | 2026-12-29 |
| [#7720](https://github.com/ROCm/aiter/pull/7720) | [JIT] [Bugfix] Config merge: catch live duplicates that diff... | @eppaneamd | open | 2026-11-10 | 2026-12-29 |
| [#9691](https://github.com/ROCm/aiter/pull/9691) | [FlyDSL] FlyDSL unified attention for Qwen3.8 shapes on gfx9... | @johannes-graner | open | 2026-12-14 | 2026-12-29 |
| [#10430](https://github.com/ROCm/aiter/pull/10430) | [FlyDSL] unified_attention: per-variant support checks and a... | @johannes-graner | draft | 2026-12-29 | 2026-12-29 |
| [#8110](https://github.com/ROCm/aiter/pull/8110) | [Triton/Gluon] Add scale-only MXFP4 benchmarks and tune gfx9... | @leonling-ll | open | 2026-11-17 | 2026-12-29 |
| [#7554](https://github.com/ROCm/aiter/pull/7554) | [Triton/Gluon] [Bugfix] gemm_afp4wfp4: mask K-tail scales wi... | @vorapolsiloai | open | 2026-11-06 | 2026-12-29 |
| [#10379](https://github.com/ROCm/aiter/pull/10379) | [Feature] Support FP16 and BF16 normalized outputs with an F... | @klin-amd | draft | 2026-12-28 | 2026-12-29 |
| [#10356](https://github.com/ROCm/aiter/pull/10356) | [Perf] Tune fused indexed gated residual normalization by M ... | @klin-amd | draft | 2026-12-28 | 2026-12-29 |
| [#10344](https://github.com/ROCm/aiter/pull/10344) | [Feature] Support LayerScale with FP32 residuals in fused ga... | @klin-amd | draft | 2026-12-27 | 2026-12-29 |
| [#10318](https://github.com/ROCm/aiter/pull/10318) | [Triton/Gluon] [Bugfix] quant: fix row strides and int32 row... | @johnodin99 | open | 2026-12-27 | 2026-12-29 |
| [#7821](https://github.com/ROCm/aiter/pull/7821) | [Triton/Gluon] [HIP] [OPUS] FP8 DMA deepseek prefill | @Chi-Chu319 | open | 2026-11-11 | 2026-12-29 |
| [#9299](https://github.com/ROCm/aiter/pull/9299) | [Triton/Gluon] [QSA] Select tokens without the HIP/FlyDSL to... | @Shan2L | open | 2026-12-05 | 2026-12-29 |
| [#8681](https://github.com/ROCm/aiter/pull/8681) | [Triton/Gluon] fused_indexed_gated_residual: reject overlapp... | @Shan2L | open | 2026-11-25 | 2026-12-29 |
| [#10183](https://github.com/ROCm/aiter/pull/10183) | [Triton/Gluon] [Bugfix] Mask out-of-bounds weight scales in ... | @klin-amd | open | 2026-12-24 | 2026-12-29 |
| [#9534](https://github.com/ROCm/aiter/pull/9534) | [Config] [Perf] Add swiglu_limit=10 fused-MoE rows for GLM-5... | @phambinhfin | open | 2026-12-09 | 2026-12-29 |
| [#8301](https://github.com/ROCm/aiter/pull/8301) | [CK] [CI] [Tune] Split the FMoE tuner into aiter.tuning.moe | @a-canadasruiz | open | 2026-11-19 | 2026-12-29 |
| [#8714](https://github.com/ROCm/aiter/pull/8714) | [HIP] [JIT] [Build] [gfx1201] FP8 per-token GEMM with a pres... | @Shan2L | open | 2026-11-25 | 2026-12-29 |
| [#9046](https://github.com/ROCm/aiter/pull/9046) | topk_select: enable gfx1100 | @Shan2L | open | 2026-12-02 | 2026-12-29 |
| [#6390](https://github.com/ROCm/aiter/pull/6390) | [HIP] [JIT] [Build] gfx1201: SageAttention forward (INT8 QK,... | @Shan2L | open | 2026-10-10 | 2026-12-29 |
| [#7543](https://github.com/ROCm/aiter/pull/7543) | [FlyDSL] [CI] perf(flydsl): fold the gfx1250 TP MoE route in... | @lirui927 | open | 2026-11-06 | 2026-12-29 |
| [#10166](https://github.com/ROCm/aiter/pull/10166) | [ASM] MHA v4: hd128 FP8, INT8/FP8 and MXFP8 objects scale P ... | @jcaraban | open | 2026-12-23 | 2026-12-29 |
| [#9836](https://github.com/ROCm/aiter/pull/9836) | [HIP] [Perf] Fuse Lamport 1 shot / 2 shot with residual add ... | @jhu960213 | open | 2026-12-16 | 2026-12-29 |
| [#8868](https://github.com/ROCm/aiter/pull/8868) | [FlyDSL] gfx11 paged attention (unified_attention form): pre... | @klin-amd | draft | 2026-11-27 | 2026-12-29 |
| [#10265](https://github.com/ROCm/aiter/pull/10265) | [CK] [HIP] [JIT] Trim GEMM prebuilds for single-target gfx95... | @coderfeli | open | 2026-12-25 | 2026-12-29 |
| [#7608](https://github.com/ROCm/aiter/pull/7608) | [FlyDSL] gfx1201 flash attention: head_dim % 8, GQA, packed ... | @klin-amd | open | 2026-11-07 | 2026-12-29 |
| [#10329](https://github.com/ROCm/aiter/pull/10329) | [CI] [MoE] moev2 checks: compute the legacy reference live, ... | @coderfeli | open | 2026-12-27 | 2026-12-29 |
| [#7547](https://github.com/ROCm/aiter/pull/7547) | [FlyDSL] [CI] perf(flydsl): route the gfx1250 TP prefill MoE... | @lirui927 | open | 2026-11-06 | 2026-12-29 |
| [#9823](https://github.com/ROCm/aiter/pull/9823) | [Triton/Gluon] Add gfx1250-strict packed FP8 sparse MLA fall... | @jamesETsmith | open | 2026-12-16 | 2026-12-29 |
| [#10381](https://github.com/ROCm/aiter/pull/10381) | [FlyDSL] Opt-in A4W4 decode GEMM for M 1-64 on gfx950 | @eppaneamd | open | 2026-12-28 | 2026-12-29 |
| [#8193](https://github.com/ROCm/aiter/pull/8193) | [ASM] [Perf] MXFP4 MoE stage 2: opt-in gfx950 flat/dense ker... | @vorapolsiloai | open | 2026-11-18 | 2026-12-29 |
| [#10339](https://github.com/ROCm/aiter/pull/10339) | [FlyDSL] [CI] [JIT] [Feature] Fuse local MXFP8 shared expert... | @yadaish | open | 2026-12-27 | 2026-12-29 |
| [#8948](https://github.com/ROCm/aiter/pull/8948) | [CI] PR self-review: read check runs past the first page | @AndreasKaratzas | open | 2026-11-30 | 2026-12-29 |
| [#10099](https://github.com/ROCm/aiter/pull/10099) | [FlyDSL] unified attention: 2-way KV split for long-KV prefi... | @johannes-graner | open | 2026-12-22 | 2026-12-29 |
| [#9215](https://github.com/ROCm/aiter/pull/9215) | [HIP] [Perf] Fuse split router logits into HIP biased groupe... | @junhaha666 | open | 2026-12-04 | 2026-12-29 |
| [#9522](https://github.com/ROCm/aiter/pull/9522) | [FlyDSL] [CI] Lamport quick reduce-scatter and all-gather | @vpietila-amd | open | 2026-12-09 | 2026-12-29 |
| [#9447](https://github.com/ROCm/aiter/pull/9447) | [FlyDSL] [Feature] Add a standalone gfx1201 Sage attention f... | @klin-amd | open | 2026-12-08 | 2026-12-29 |
| [#9470](https://github.com/ROCm/aiter/pull/9470) | [CI] Run MI300 GPU jobs as container jobs | @amdfaa | open | 2026-12-08 | 2026-12-29 |
| [#7890](https://github.com/ROCm/aiter/pull/7890) | [FlyDSL] Remove padding copies from gfx1201 attention | @pds-amd | open | 2026-11-12 | 2026-12-29 |
| [#9828](https://github.com/ROCm/aiter/pull/9828) | [CI] [Test] Use ROCR_VISIBLE_DEVICES="" in CPU tests and fix... | @samremes | open | 2026-12-16 | 2026-12-29 |
| [#10002](https://github.com/ROCm/aiter/pull/10002) | [ASM] [Perf] fused_moe: gfx942 MoE sorting + fp8 quant in on... | @kevinwang-gfx9 | open | 2026-12-20 | 2026-12-29 |
| [#9999](https://github.com/ROCm/aiter/pull/9999) | [ASM] [Perf] fused_moe: gfx942 MoE sorting + fp8 quant in on... | @kevinwang-gfx9 | open | 2026-12-20 | 2026-12-29 |
| [#9763](https://github.com/ROCm/aiter/pull/9763) | [FlyDSL] conv: repack inference-tensor weights instead of ca... | @jcaraban | open | 2026-12-15 | 2026-12-29 |
| [#8392](https://github.com/ROCm/aiter/pull/8392) | [Misc] review-pr: Check new tuned workload input coverage | @samremes | open | 2026-11-20 | 2026-12-29 |
| [#7326](https://github.com/ROCm/aiter/pull/7326) | [FlyDSL] QuickAllReduce INT4/INT5/INT6: fp32 divisor and pai... | @samremes | open | 2026-11-02 | 2026-12-29 |
| [#9692](https://github.com/ROCm/aiter/pull/9692) | [ASM] gfx942 MHA v4: hd128 causal and block-causal rows | @jcaraban | open | 2026-12-14 | 2026-12-29 |
| [#6356](https://github.com/ROCm/aiter/pull/6356) | [CK] [CI] [Bugfix] Fix gfx1250 grouped MoE tuning and re-tun... | @jhinpan | open | 2026-10-10 | 2026-12-29 |
| [#6397](https://github.com/ROCm/aiter/pull/6397) | Use the FlyDSL BF16 GEMM by default for large untuned gfx125... | @jhinpan | open | 2026-10-11 | 2026-12-29 |
| [#10152](https://github.com/ROCm/aiter/pull/10152) | [ASM] [Perf] kda_packed_decode: gfx942 kernel for the Kimi-K... | @kevinwang-gfx9 | open | 2026-12-23 | 2026-12-29 |
| [#10151](https://github.com/ROCm/aiter/pull/10151) | [ASM] [Perf] mla_sparse_decode: gfx942 prebuilt kernels for ... | @kevinwang-gfx9 | open | 2026-12-23 | 2026-12-29 |
| [#10108](https://github.com/ROCm/aiter/pull/10108) | [FlyDSL] Post-attention monokernel on the A4W4 host (MXFP4) | @ksikiric | draft | 2026-12-22 | 2026-12-29 |
| [#10224](https://github.com/ROCm/aiter/pull/10224) | [ASM] Add gemm_a8w8_small_m: FP8 linear layers with 1 to 16 ... | @kevinwang-gfx9 | open | 2026-12-24 | 2026-12-29 |
| [#10218](https://github.com/ROCm/aiter/pull/10218) | [ASM] [Perf] Add mla_query_bf16_small_m: gfx942 query side o... | @kevinwang-gfx9 | open | 2026-12-24 | 2026-12-29 |
| [#10314](https://github.com/ROCm/aiter/pull/10314) | [ASM] [Perf] Add paged_mqa_topk: the decode index of sparse ... | @kevinwang-gfx9 | open | 2026-12-26 | 2026-12-29 |
| [#10332](https://github.com/ROCm/aiter/pull/10332) | [ASM] [Perf] Add gemm_mid_m: linear layers with 5 to 64 rows... | @kevinwang-gfx9 | open | 2026-12-27 | 2026-12-29 |
| [#10321](https://github.com/ROCm/aiter/pull/10321) | [ASM] [Perf] Add gemm_a16w16_large_nk: BF16 linear layers wi... | @kevinwang-gfx9 | open | 2026-12-27 | 2026-12-29 |
| [#10066](https://github.com/ROCm/aiter/pull/10066) | [FlyDSL] A4W4 GEMM host for the pre-attention monokernel, bi... | @ksikiric | draft | 2026-12-21 | 2026-12-29 |
| [#8208](https://github.com/ROCm/aiter/pull/8208) | [Test] Enforce lower-id tie-breaking in test_moeTopkSoftmax | @KHassanQazi | open | 2026-11-18 | 2026-12-29 |
| [#10385](https://github.com/ROCm/aiter/pull/10385) | [FlyDSL] [Feature] Prepare MXFP4 experts for FlyDSL W4A8 MoE... | @guoeho | open | 2026-12-28 | 2026-12-29 |
| [#10192](https://github.com/ROCm/aiter/pull/10192) | [FlyDSL] Fused GDN verify on ReplaySSM records | @yicyang | open | 2026-12-24 | 2026-12-29 |
| [#10006](https://github.com/ROCm/aiter/pull/10006) | [ASM] [Perf] mla: gfx942 bf16-KV 16-head decode, prebuilt ke... | @kevinwang-gfx9 | open | 2026-12-20 | 2026-12-29 |
| [#8011](https://github.com/ROCm/aiter/pull/8011) | [HIP] [FlyDSL] [Perf] fused_qknorm_idxrqknorm: faster on gfx... | @lirui927 | open | 2026-11-16 | 2026-12-29 |
| [#7629](https://github.com/ROCm/aiter/pull/7629) | [Triton/Gluon] fused_clamp_act_mul: Do not recompile per row... | @eppaneamd | open | 2026-11-08 | 2026-12-29 |
| [#7996](https://github.com/ROCm/aiter/pull/7996) | [FlyDSL] Causal conv1d prefill: accept strided one-element i... | @eppaneamd | open | 2026-11-15 | 2026-12-29 |
| [#10111](https://github.com/ROCm/aiter/pull/10111) | [FlyDSL] [CI] [Bugfix] Collectives: fix hangs when ranks' op... | @eppaneamd | open | 2026-12-22 | 2026-12-29 |
| [#10334](https://github.com/ROCm/aiter/pull/10334) | [CI] [JIT] [Bugfix] MLA sparse prefill: attn_sink=None gave ... | @eppaneamd | open | 2026-12-27 | 2026-12-29 |
| [#10139](https://github.com/ROCm/aiter/pull/10139) | [FlyDSL] [Bugfix] Use CU counts for FlyDSL call warm-up on R... | @klin-amd | open | 2026-12-23 | 2026-12-29 |
| [#10277](https://github.com/ROCm/aiter/pull/10277) | [HIP] [Bugfix] paged_attention: reject head sizes the kernel... | @blackdragoon26 | open | 2026-12-25 | 2026-12-29 |
| [#10255](https://github.com/ROCm/aiter/pull/10255) | [HIP] [Bugfix] concat_and_cache_mla: copy all of k_pe for sm... | @francois141 | open | 2026-12-25 | 2026-12-29 |
| [#6022](https://github.com/ROCm/aiter/pull/6022) | [CK] [bug fix] Fix wrong cktile 2stages `moe_gemm1_heuristic... | @fxmarty-amd | open | 2026-09-30 | 2026-12-29 |
| [#10254](https://github.com/ROCm/aiter/pull/10254) | [HIP] [Bugfix] MLA per-head decode: write every RoPE channel... | @francois141 | open | 2026-12-25 | 2026-12-29 |
| [#10252](https://github.com/ROCm/aiter/pull/10252) | [HIP] [Bugfix] MLA prefill cache: size the kv_c buffer from ... | @francois141 | open | 2026-12-25 | 2026-12-29 |
| [#7355](https://github.com/ROCm/aiter/pull/7355) | [FlyDSL] [CI] [Bugfix] MoE sorting: allocate the multiphase ... | @yelkhamra | open | 2026-11-02 | 2026-12-29 |
| [#7413](https://github.com/ROCm/aiter/pull/7413) | [Triton/Gluon] [Feature] FlashKDA: store the recurrent state... | @davzhuAMD | open | 2026-11-03 | 2026-12-29 |
| [#7417](https://github.com/ROCm/aiter/pull/7417) | [Triton/Gluon] fixed a moe bug related to swiglu on gfx1250 | @scxiao | open | 2026-11-03 | 2026-12-29 |
| [#7594](https://github.com/ROCm/aiter/pull/7594) | [Triton/Gluon] mha variant for varlen | @omuhamma | open | 2026-11-06 | 2026-12-29 |
| [#7697](https://github.com/ROCm/aiter/pull/7697) | [Triton/Gluon] [gfx1250] gemm_a16w16: add compute_bound_clus... | @ahmed-bsod | open | 2026-11-10 | 2026-12-29 |
| [#7768](https://github.com/ROCm/aiter/pull/7768) | [Triton/Gluon] [gfx1250] gemm_a16w16: workgroup clusters on ... | @azaidy | open | 2026-11-10 | 2026-12-29 |
| [#7910](https://github.com/ROCm/aiter/pull/7910) | [Triton] [Bugfix] gemm_afp4wfp4: run short K loops with a ma... | @xiaobochen-amd | open | 2026-11-13 | 2026-12-29 |
| [#7916](https://github.com/ROCm/aiter/pull/7916) | [Triton/Gluon] Optimize gfx1250 KDA decode with cached launc... | @Liang-jianhao97 | open | 2026-11-13 | 2026-12-29 |
| [#7966](https://github.com/ROCm/aiter/pull/7966) | [Triton/Gluon] gfx942 a16w4: optional STRIP16 weight layout ... | @ishara0925 | open | 2026-11-14 | 2026-12-29 |
| [#7997](https://github.com/ROCm/aiter/pull/7997) | [Triton/Gluon] [Perf] sparse_mla_fwd: optional fused Q RoPE ... | @Fangzhou-Ai | open | 2026-11-15 | 2026-12-29 |
| [#9211](https://github.com/ROCm/aiter/pull/9211) | [Config] Muse Spark Open gfx950 FlyDSL tuned rows: EP prefil... | @mawong-amd | open | 2026-12-04 | 2026-12-29 |
| [#8111](https://github.com/ROCm/aiter/pull/8111) | [Triton/Gluon] [gfx1250] Gluon a4w4 DP MoE: fused EP sort, o... | @Boss2002n | open | 2026-11-17 | 2026-12-29 |
| [#8124](https://github.com/ROCm/aiter/pull/8124) | [Triton/Gluon] [gfx1250] Gluon a8w4 MoE: warp layouts, TDM s... | @Boss2002n | open | 2026-11-17 | 2026-12-29 |
| [#10345](https://github.com/ROCm/aiter/pull/10345) | [ASM] [Bugfix] gfx950 MLA a8w8 qh16 qseqlen1 ps: barriers be... | @jgong5 | open | 2026-12-27 | 2026-12-29 |
| [#10347](https://github.com/ROCm/aiter/pull/10347) | [ASM] [Bugfix] Add the missing amax barrier in ten gfx950 bf... | @jgong5 | open | 2026-12-27 | 2026-12-29 |
| [#10348](https://github.com/ROCm/aiter/pull/10348) | [Triton/Gluon] [Config] Add gfx1201 gemm_a8w8_per_token_scal... | @haojin2 | open | 2026-12-27 | 2026-12-29 |
| [#10349](https://github.com/ROCm/aiter/pull/10349) | [Triton/Gluon] [Config] Add gfx1201 batched_gemm_a8w8 config | @haojin2 | open | 2026-12-28 | 2026-12-29 |
| [#10363](https://github.com/ROCm/aiter/pull/10363) | [FlyDSL] [gfx942] GDN prefill front: contiguous 8-head workg... | @yicyang | open | 2026-12-28 | 2026-12-29 |
| [#10370](https://github.com/ROCm/aiter/pull/10370) | [OPUS] [Bugfix] Fix wrong GEMM output from a store data haza... | @WhatGhost | open | 2026-12-28 | 2026-12-29 |
| [#10372](https://github.com/ROCm/aiter/pull/10372) | [CI] pr-self-review: read every page of check runs; a skippe... | @zufayu | open | 2026-12-28 | 2026-12-29 |
| [#10388](https://github.com/ROCm/aiter/pull/10388) | [Config] [Perf] Qwen3.8-27B FP8 block-scale GEMMs on MI308X ... | @itikhono | open | 2026-12-28 | 2026-12-29 |
| [#9770](https://github.com/ROCm/aiter/pull/9770) | [ASM] [Bugfix] gfx950 MLA a8w8 qh8 qseqlen1 v3: complete the... | @jgong5 | open | 2026-12-15 | 2026-12-29 |
| [#9654](https://github.com/ROCm/aiter/pull/9654) | [ASM] MHA v4: causal and block-causal BF16 hd256 on BSHD (gf... | @jcaraban | open | 2026-12-13 | 2026-12-29 |
| [#7721](https://github.com/ROCm/aiter/pull/7721) | [CK] [Bugfix] MoE tuner: skip v2 stage-1 k_wave splits that ... | @eppaneamd | open | 2026-11-10 | 2026-12-29 |
| [#10326](https://github.com/ROCm/aiter/pull/10326) | [Triton/Gluon] dd rel_bias calculation to unified attention ... | @rahulbatra85 | draft | 2026-12-27 | 2026-12-28 |
| [#9810](https://github.com/ROCm/aiter/pull/9810) | [FlyDSL] [MoE] [Perf] Interleaved split-K activations read t... | @eppaneamd | open | 2026-12-16 | 2026-12-28 |
| [#5868](https://github.com/ROCm/aiter/pull/5868) | [Triton/Gluon] unified_attention 2D: optional block skipping... | @amd-sonsingh | open | 2026-09-26 | 2026-12-28 |
| [#9643](https://github.com/ROCm/aiter/pull/9643) | [Triton/Gluon] [Bugfix] Keep the raw E8M0 254 scale from flu... | @DaiXindi-AMD | open | 2026-12-13 | 2026-12-28 |
| [#10336](https://github.com/ROCm/aiter/pull/10336) | [Triton/Gluon] [Bugfix] fused_qk_norm_rope_cached: read all ... | @johnodin99 | open | 2026-12-27 | 2026-12-28 |
| [#10324](https://github.com/ROCm/aiter/pull/10324) | [Triton/Gluon] [Perf] moe_gemm_a16w4: disable XCD swizzle wi... | @Nickeymaths | open | 2026-12-27 | 2026-12-28 |
| [#10229](https://github.com/ROCm/aiter/pull/10229) | [Triton/Gluon] FA dao_ai: gfx1150 head-dim-aware backward ti... | @davidglogan | open | 2026-12-24 | 2026-12-28 |
| [#10055](https://github.com/ROCm/aiter/pull/10055) | [FlyDSL] [CI] MegaMoE Gfx942 Fp8: EP 2 / 4 / 8 Qwen3 / Qwen3... | @IzacharyI | open | 2026-12-21 | 2026-12-28 |
| [#9712](https://github.com/ROCm/aiter/pull/9712) | FlyDSL unified attention: FP8 extend kernel for Muse prefill... | @johannes-graner | draft | 2026-12-14 | 2026-12-28 |
| [#10004](https://github.com/ROCm/aiter/pull/10004) | [ASM] [Bugfix] Order LDS reuse and pending loads in the gfx9... | @jgong5 | open | 2026-12-20 | 2026-12-28 |
| [#10377](https://github.com/ROCm/aiter/pull/10377) | [ASM] [Bugfix] gfx950 MLA a16w16 qh64 qseqlen1: barrier befo... | @jgong5 | open | 2026-12-28 | 2026-12-28 |
| [#10299](https://github.com/ROCm/aiter/pull/10299) | [HIP] [Bugfix] Wait for emulated LDS stores in s_wait_all_lo... | @johnodin99 | open | 2026-12-26 | 2026-12-28 |
| [#10114](https://github.com/ROCm/aiter/pull/10114) | [CK] Enable deterministic FP8 blockscale split-K reduction o... | @Chi-Chu319 | draft | 2026-12-22 | 2026-12-28 |
| [#10104](https://github.com/ROCm/aiter/pull/10104) | [ASM] [Bugfix] gfx950 MLA a8w8 qh16 qseqlen4 ps: wait for th... | @jgong5 | open | 2026-12-22 | 2026-12-28 |
| [#10308](https://github.com/ROCm/aiter/pull/10308) | [ASM] [CI] [Bugfix] MLA decode: fix the gfx950 fp8 gqa16 qle... | @jgong5 | open | 2026-12-26 | 2026-12-28 |
| [#10378](https://github.com/ROCm/aiter/pull/10378) | [FlyDSL] gfx1250 MegaMoE stage 1: decode knobs and early row... | @qichu-yun | draft | 2026-12-28 | 2026-12-28 |
| [#10328](https://github.com/ROCm/aiter/pull/10328) | [Bugfix] Reject FP8 output on GPUs without hardware FP8 conv... | @johnodin99 | open | 2026-12-27 | 2026-12-28 |
| [#9477](https://github.com/ROCm/aiter/pull/9477) | [ASM] [Bugfix] gfx950 MLA a8w8 qh16 qseqlen1 msk0, msk0_ps a... | @jgong5 | open | 2026-12-08 | 2026-12-28 |
| [#10298](https://github.com/ROCm/aiter/pull/10298) | [OPUS] [Bugfix] Fix gfx11/gfx120x s_waitcnt bit layout in op... | @johnodin99 | open | 2026-12-26 | 2026-12-28 |
| [#10231](https://github.com/ROCm/aiter/pull/10231) | [OPUS] [Bugfix] Detect gfx11 without the CK headers in buffe... | @johnodin99 | open | 2026-12-24 | 2026-12-28 |
| [#9390](https://github.com/ROCm/aiter/pull/9390) | [FlyDSL] [CI] [Perf] Kimi MXMOE stage 1: 1-rcp SiTUv2 and op... | @yuychang | open | 2026-12-07 | 2026-12-28 |
| [#10016](https://github.com/ROCm/aiter/pull/10016) | [FlyDSL] [CI] [Test] Run standard operator correctness once ... | @fsx950223 | open | 2026-12-21 | 2026-12-28 |
| [#10063](https://github.com/ROCm/aiter/pull/10063) | [FlyDSL] [Feature] Enable band-stream HGEMM for merged Kimi-... | @yuychang | open | 2026-12-21 | 2026-12-28 |
| [#8950](https://github.com/ROCm/aiter/pull/8950) | [HIP] [OPUS] [Kernels] Fix clang<20 BF16 value conversions a... | @vpremseth23 | open | 2026-11-30 | 2026-12-28 |
| [#9929](https://github.com/ROCm/aiter/pull/9929) | [FlyDSL] [Perf] gfx1250: fuse a gelu_tanh epilogue into the ... | @yichiche | open | 2026-12-18 | 2026-12-28 |
| [#8953](https://github.com/ROCm/aiter/pull/8953) | [Config] [Perf] [AMD] Add Gemma 4 26B padded BF16 CK MoE tun... | @vpremseth23 | open | 2026-11-30 | 2026-12-28 |
| [#6016](https://github.com/ROCm/aiter/pull/6016) | [CK] [CI] [Bugfix] Align FMoE tuning token buckets with runt... | @yuzhouo7 | open | 2026-09-30 | 2026-12-28 |
| [#10304](https://github.com/ROCm/aiter/pull/10304) | [Triton/Gluon] Add fused_gemm_lowrank_add for LoRA deltas | @xysheng-AMD | open | 2026-12-26 | 2026-12-28 |
| [#7024](https://github.com/ROCm/aiter/pull/7024) | [FlyDSL] [Feature] mega_moe_tp: Make the cross-rank wait tim... | @eppaneamd | open | 2026-10-27 | 2026-12-28 |
| [#8835](https://github.com/ROCm/aiter/pull/8835) | [FlyDSL] [Kernel] Add gfx1151 FlyDSL dense MXFP4 W4A16 GEMM | @big-yellow-duck | open | 2026-11-27 | 2026-12-28 |
| [#5268](https://github.com/ROCm/aiter/pull/5268) | feat(tune): record untuned shapes for every GEMM family, not... | @ThomasNing | open | 2026-09-03 | 2026-12-28 |
| [#7736](https://github.com/ROCm/aiter/pull/7736) | [JIT] [Bugfix] Exclude FP8 kernels from BF16 varlen attentio... | @lauri9 | open | 2026-11-10 | 2026-12-28 |
| [#7876](https://github.com/ROCm/aiter/pull/7876) | [HIP] [Perf] Wave-per-head MLA reduce for wave32 (gfx1250) d... | @gbyu-amd | open | 2026-11-12 | 2026-12-28 |
| [#8756](https://github.com/ROCm/aiter/pull/8756) | [FlyDSL] Block-FP8 MoE ping-pong kernels as a fused_moe back... | @hellozhuo-amd | open | 2026-11-26 | 2026-12-28 |
| [#9141](https://github.com/ROCm/aiter/pull/9141) | [FlyDSL] [CI] [Bugfix] MoE stage 1: fix wrong output for hid... | @msaffari-amd | open | 2026-12-03 | 2026-12-28 |
| [#9570](https://github.com/ROCm/aiter/pull/9570) | [Triton/Gluon] unified_attention: use the 3D split-KV kernel... | @azaidy | open | 2026-12-10 | 2026-12-28 |
| [#10115](https://github.com/ROCm/aiter/pull/10115) | [FlyDSL] [Bugfix] KFD readers: skip the files a container ca... | @eppaneamd | open | 2026-12-22 | 2026-12-28 |
| [#10173](https://github.com/ROCm/aiter/pull/10173) | [Triton/Gluon] chunk_kda: prefill checkpoint in the gfx1250 ... | @lucas-santos-amd | open | 2026-12-23 | 2026-12-28 |
| [#10300](https://github.com/ROCm/aiter/pull/10300) | [CI] [Bugfix] MLA decode: merge only the splits gfx950 fp8 g... | @jgong5 | open | 2026-12-26 | 2026-12-28 |
| [#10222](https://github.com/ROCm/aiter/pull/10222) | [ASM] Add fused_gdn_decode: one-launch Gated DeltaNet decode... | @kevinwang-gfx9 | open | 2026-12-24 | 2026-12-28 |
| [#10343](https://github.com/ROCm/aiter/pull/10343) | [Perf] gfx942 a16w4 MoE: MI325X table rows for N=4096,K=8192... | @phambinhfin | draft | 2026-12-27 | 2026-12-27 |
| [#10237](https://github.com/ROCm/aiter/pull/10237) | [HIP] [Bugfix] moe_fused_gate: wrap the shared expert round-... | @francois141 | open | 2026-12-24 | 2026-12-27 |
| [#9932](https://github.com/ROCm/aiter/pull/9932) | [HIP] [JIT] [Perf] mla: gfx942 HIP stage 1 at every batch si... | @kevinwang-gfx9 | open | 2026-12-18 | 2026-12-27 |
| [#9889](https://github.com/ROCm/aiter/pull/9889) | [HIP] [JIT] [Perf] mla: gfx942 bf16/fp8 16-head decode stage... | @kevinwang-gfx9 | open | 2026-12-18 | 2026-12-27 |
| [#10208](https://github.com/ROCm/aiter/pull/10208) | [ASM] [Perf] Add paged_mqa_scores: gfx942 paged FP8 MQA scor... | @kevinwang-gfx9 | open | 2026-12-24 | 2026-12-27 |
| [#10157](https://github.com/ROCm/aiter/pull/10157) | [Triton/Gluon] MoE a16w4 configs for Qwen3.5-397B on gfx942 | @kevinwang-gfx9 | open | 2026-12-23 | 2026-12-27 |
| [#10272](https://github.com/ROCm/aiter/pull/10272) | [FlyDSL] [CK] [MoE] Tune gfx950 FP8 block scale, GPT-OSS A16... | @coderfeli | open | 2026-12-25 | 2026-12-27 |
| [#7122](https://github.com/ROCm/aiter/pull/7122) | [Triton/Gluon] Add a gfx1250 Gluon gemm_a16w16 + all-reduce ... | @Boss2002n | open | 2026-10-29 | 2026-12-27 |
| [#10285](https://github.com/ROCm/aiter/pull/10285) | [Perf] mha_v4_packed: split per-tensor keys with kv_splits | @jcaraban | open | 2026-12-25 | 2026-12-27 |
| [#10319](https://github.com/ROCm/aiter/pull/10319) | [HIP] [CI] [Perf] cpp_itfs compile_lib: include the headers ... | @AndreasKaratzas | draft | 2026-12-27 | 2026-12-27 |
| [#8483](https://github.com/ROCm/aiter/pull/8483) | [FlyDSL] MegaMoE gfx1250 S1F: fix the stage-1 plan's LDS ove... | @zejunchen-zejun | open | 2026-11-23 | 2026-12-27 |
| [#8726](https://github.com/ROCm/aiter/pull/8726) | [FlyDSL] [MI350X] causal conv1d backward support for Kimi-K3 | @huizzhan | open | 2026-11-26 | 2026-12-27 |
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
| [#10120](https://github.com/ROCm/aiter/pull/10120) | [ASM] [Perf] MI300X: kernels for 128x128 block-scaled FP8 GE... | @kevinwang-gfx9 | draft | 2026-12-22 | 2026-12-26 |
| [#10125](https://github.com/ROCm/aiter/pull/10125) | [ASM] Add gemm_a16w4_mxfp4: MXFP4 (W4A4) linear for gfx942 | @kevinwang-gfx9 | draft | 2026-12-23 | 2026-12-26 |
| [#10153](https://github.com/ROCm/aiter/pull/10153) | [ASM] [Perf] gemm_a16w16: gfx942 kernels for the Kimi-K3 KDA... | @kevinwang-gfx9 | draft | 2026-12-23 | 2026-12-26 |
| [#10156](https://github.com/ROCm/aiter/pull/10156) | [ASM] Add gemm_a16w8_blockscale: FP8 block-scale linear for ... | @kevinwang-gfx9 | draft | 2026-12-23 | 2026-12-26 |
| [#10223](https://github.com/ROCm/aiter/pull/10223) | [ASM] Add gemm_a16w8_blockscale_large_m: MI300X FP8 block-sc... | @kevinwang-gfx9 | draft | 2026-12-24 | 2026-12-26 |
| [#10225](https://github.com/ROCm/aiter/pull/10225) | [Config] [Bugfix] Use deterministic kernels for 25 gfx942 bl... | @kevinwang-gfx9 | draft | 2026-12-24 | 2026-12-26 |
| [#10007](https://github.com/ROCm/aiter/pull/10007) | [ASM] MHA v4: hd256 MX causal objects skip fully masked diag... | @jcaraban | open | 2026-12-20 | 2026-12-26 |
| [#10005](https://github.com/ROCm/aiter/pull/10005) | [ASM] MHA v4: newer hd256 BF16 dense and causal objects (gfx... | @jcaraban | open | 2026-12-20 | 2026-12-26 |
| [#6855](https://github.com/ROCm/aiter/pull/6855) | [HIP] fused_qk_norm_rope_group_quant: multi-row TDM kernel f... | @Boss2002n | open | 2026-10-23 | 2026-12-26 |
| [#10267](https://github.com/ROCm/aiter/pull/10267) | [Triton/Gluon] [CI] gfx942 a16w4 MoE: dequantize MXFP4 in re... | @ZhengGong-amd | open | 2026-12-25 | 2026-12-26 |
| [#10253](https://github.com/ROCm/aiter/pull/10253) | [Triton/Gluon] [Bugfix] 64-bit KV page offsets in four more ... | @francois141 | open | 2026-12-25 | 2026-12-26 |
| [#9624](https://github.com/ROCm/aiter/pull/9624) | [Triton/Gluon] [Config] [Perf] gfx950 GEMM rows: Ergo prefil... | @mawong-amd | open | 2026-12-11 | 2026-12-26 |
| [#8122](https://github.com/ROCm/aiter/pull/8122) | [Triton/Gluon] Mask OOB e8m0 scales on the ragged-K path of ... | @Ragua1 | open | 2026-11-17 | 2026-12-26 |
| [#10236](https://github.com/ROCm/aiter/pull/10236) | [HIP] [Bugfix] block_quant_shuffle: process a last token tha... | @francois141 | open | 2026-12-24 | 2026-12-26 |
| [#10251](https://github.com/ROCm/aiter/pull/10251) | [HIP] [Bugfix] cache_pts_quant_shuffle: read the right strid... | @francois141 | open | 2026-12-25 | 2026-12-26 |
| [#10256](https://github.com/ROCm/aiter/pull/10256) | [HIP] [Bugfix] fused_split_gdr_update: skip value columns pa... | @francois141 | open | 2026-12-25 | 2026-12-26 |
| [#10235](https://github.com/ROCm/aiter/pull/10235) | [HIP] [Bugfix] silu_and_mul_quant: fix the group scales for ... | @francois141 | open | 2026-12-24 | 2026-12-26 |
| [#10238](https://github.com/ROCm/aiter/pull/10238) | [HIP] [Bugfix] moe_fused_gate: reject group counts that are ... | @francois141 | open | 2026-12-25 | 2026-12-26 |
| [#10239](https://github.com/ROCm/aiter/pull/10239) | [HIP] [Bugfix] causal_conv1d_fwd_split_qkv: handle tiles acr... | @francois141 | open | 2026-12-25 | 2026-12-26 |
| [#10241](https://github.com/ROCm/aiter/pull/10241) | [HIP] [Bugfix] moe_smooth_per_token_scaled_quant_v2: add the... | @francois141 | open | 2026-12-25 | 2026-12-26 |
| [#10243](https://github.com/ROCm/aiter/pull/10243) | [ASM] [Bugfix] gfx942 fmoe flat_pf3: wait for the output's z... | @jgong5 | open | 2026-12-25 | 2026-12-26 |
| [#10257](https://github.com/ROCm/aiter/pull/10257) | [HIP] [Bugfix] LLMM1: use a power-of-two number of waves and... | @francois141 | open | 2026-12-25 | 2026-12-26 |
| [#10258](https://github.com/ROCm/aiter/pull/10258) | [HIP] [Bugfix] sytrd: add the missing LDS barrier between bl... | @francois141 | open | 2026-12-25 | 2026-12-26 |
| [#8886](https://github.com/ROCm/aiter/pull/8886) | [OPUS] [JIT] [Feature] Add fp8-folded A8W8 GEMM for gfx1201 | @shaoycuhao | draft | 2026-11-28 | 2026-12-26 |
| [#10162](https://github.com/ROCm/aiter/pull/10162) | [HIP] [MLA] mla_sparse_prefill_v41: faster mxfp8 kernel for ... | @yzhou103 | open | 2026-12-23 | 2026-12-26 |
| [#10085](https://github.com/ROCm/aiter/pull/10085) | [FlyDSL] [Perf] Fold M128 expert blocks and honor compact Mo... | @lalala-sh | open | 2026-12-22 | 2026-12-26 |
| [#6932](https://github.com/ROCm/aiter/pull/6932) | [Config] [Perf] Add DSV4 EP8 MXFP4 (a4w4) fused-MoE rows for... | @jbelofamd | open | 2026-10-26 | 2026-12-26 |
| [#8037](https://github.com/ROCm/aiter/pull/8037) | [FlyDSL] Add finite_only and compact modes to one-workgroup ... | @SamiAario-AMD | open | 2026-11-16 | 2026-12-26 |
| [#8268](https://github.com/ROCm/aiter/pull/8268) | [Bugfix] top-k-first sampling: pass deterministic to the top... | @PerryZhang01 | open | 2026-11-19 | 2026-12-26 |
| [#9367](https://github.com/ROCm/aiter/pull/9367) | [Config] [MoE] Add gfx1250 Muse Spark tuning for non-EP and ... | @yadaish | open | 2026-12-07 | 2026-12-26 |
| [#9571](https://github.com/ROCm/aiter/pull/9571) | [FlyDSL] [MoE] Top-1 reduce stage 2: write out directly, ski... | @azaidy | open | 2026-12-10 | 2026-12-26 |
| [#9894](https://github.com/ROCm/aiter/pull/9894) | [FlyDSL] [Perf] QSA sparse decode: fp8 K/V attention kernel | @Arist12 | open | 2026-12-18 | 2026-12-26 |
| [#7621](https://github.com/ROCm/aiter/pull/7621) | [MLA] [Test] Check the gfx950 FP8 QH16 qseqlen2 MLA decode f... | @AndreasKaratzas | open | 2026-11-08 | 2026-12-25 |
| [#8100](https://github.com/ROCm/aiter/pull/8100) | [Triton/Gluon] Probe the arch from KFD sysfs so import aiter... | @AndreasKaratzas | open | 2026-11-17 | 2026-12-25 |
| [#7735](https://github.com/ROCm/aiter/pull/7735) | [CI] [Build] Prebuild opus fwd and four more mha_varlen_fwd ... | @stefankoncarevic | open | 2026-11-10 | 2026-12-25 |
| [#8634](https://github.com/ROCm/aiter/pull/8634) | [Config] [gfx1250] Kimi-K3 TP1 decode: BF16 router, latent a... | @zejunchen-zejun | open | 2026-11-25 | 2026-12-25 |
| [#9950](https://github.com/ROCm/aiter/pull/9950) | [HIP] [Feature] Fused custom all-reduce + short convolution ... | @eppaneamd | draft | 2026-12-18 | 2026-12-25 |
| [#10190](https://github.com/ROCm/aiter/pull/10190) | [FlyDSL] [MI300X] MegaMoeTPGfx942: TP A8W4 MoE for Deepseek ... | @luocheng25 | draft | 2026-12-24 | 2026-12-25 |
| [#4689](https://github.com/ROCm/aiter/pull/4689) | [Triton/Gluon] [gemm] gemm_a16wfp4: mask the b_scales load w... | @lijinpei-amd | open | 2026-08-11 | 2026-12-25 |
| [#8608](https://github.com/ROCm/aiter/pull/8608) | [FlyDSL] [JIT] fused_moe: gfx1151 backend for W4A16 (int4 we... | @mgehre-amd | open | 2026-11-24 | 2026-12-25 |
| [#10185](https://github.com/ROCm/aiter/pull/10185) | [ASM] [HIP] [JIT] [Feature] Add gfx1250 paged_block_attentio... | @fangche123 | open | 2026-12-24 | 2026-12-25 |
| [#10219](https://github.com/ROCm/aiter/pull/10219) | [FlyDSL] [Kernel] Add persistent gfx1250 TP4 MoE decode with... | @binding7012 | draft | 2026-12-24 | 2026-12-25 |
| [#7596](https://github.com/ROCm/aiter/pull/7596) | [HIP] [FlyDSL] [Perf] gfx950 A16W16: non-power-of-two tile s... | @xiaohuguo2023 | open | 2026-11-06 | 2026-12-25 |
| [#7657](https://github.com/ROCm/aiter/pull/7657) | [CK] [Tuner] fmoe FlyDSL: random routing for v2 tuning data,... | @cpersson-amd | open | 2026-11-09 | 2026-12-25 |
| [#7817](https://github.com/ROCm/aiter/pull/7817) | [Triton/Gluon] unified_attention: run causal=False on the gf... | @WhatGhost | open | 2026-11-11 | 2026-12-25 |
| [#9428](https://github.com/ROCm/aiter/pull/9428) | [FlyDSL] [Perf] MiniMax-M3 split4 scorer: half-run work spli... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-25 |
| [#9444](https://github.com/ROCm/aiter/pull/9444) | [FlyDSL] [Perf] QKV split chain: 129-512 decode rows on the ... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-25 |
| [#9476](https://github.com/ROCm/aiter/pull/9476) | [FlyDSL] MiniMax-M3 NVFP4 decode index score: scan scorer at... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-25 |
| [#9479](https://github.com/ROCm/aiter/pull/9479) | [FlyDSL] MegaMoeTP small chain: slot + shared reduce inside ... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-25 |
| [#10191](https://github.com/ROCm/aiter/pull/10191) | [FlyDSL] [Perf] pa_decode: multi-page K/V staging for FP8 pa... | @fsx950223 | open | 2026-12-24 | 2026-12-25 |
| [#10195](https://github.com/ROCm/aiter/pull/10195) | [Config] [Perf] Qwen4-35B-A3B BF16 GEMM rows for 80-CU gfx94... | @LiuYinfeng01 | open | 2026-12-24 | 2026-12-25 |
| [#10196](https://github.com/ROCm/aiter/pull/10196) | [Config] [Perf] Add gfx950 MXFP8 (1x32 e8m0) GEMM rows for G... | @chao-xu-spec | open | 2026-12-24 | 2026-12-25 |
| [#10211](https://github.com/ROCm/aiter/pull/10211) | [ASM] [Bugfix] gfx950 fmoe flat: finish zeroing the output b... | @jgong5 | open | 2026-12-24 | 2026-12-25 |
| [#9473](https://github.com/ROCm/aiter/pull/9473) | [FlyDSL] FusedGatherAttention 3/3: Attention2D with the K/V ... | @nsakkine | draft | 2026-12-08 | 2026-12-24 |
| [#9463](https://github.com/ROCm/aiter/pull/9463) | [Triton/Gluon] FusedGatherAttention 1/3: copy_heads, K smoot... | @nsakkine | draft | 2026-12-08 | 2026-12-24 |
| [#9700](https://github.com/ROCm/aiter/pull/9700) | [Triton/Gluon] Sol^3 3/3: op_benchmarks: time the mha_v4 Sol... | @nsakkine | draft | 2026-12-14 | 2026-12-24 |
| [#9699](https://github.com/ROCm/aiter/pull/9699) | [ASM] [HIP] Sol^3 2/3: MHA v4 mode-4 kernels (gfx942, gfx950... | @nsakkine | draft | 2026-12-14 | 2026-12-24 |
| [#9698](https://github.com/ROCm/aiter/pull/9698) | [Triton/Gluon] Sol^3 1/3: routing (sol3_prepare) for MHA v4 ... | @nsakkine | draft | 2026-12-14 | 2026-12-24 |
| [#9239](https://github.com/ROCm/aiter/pull/9239) | [Triton/Gluon] [MLA] Add masked keys to the gfx950 FP8 spars... | @juuso-oskari | open | 2026-12-04 | 2026-12-24 |
| [#10159](https://github.com/ROCm/aiter/pull/10159) | [Triton/Gluon] [Perf] Reuse row-strided gradients in tiled R... | @Lzeray | open | 2026-12-23 | 2026-12-24 |
| [#9337](https://github.com/ROCm/aiter/pull/9337) | [Triton/Gluon] : Add rep field for RotatingBuffer bench func... | @rahulbatra85 | open | 2026-12-06 | 2026-12-24 |
| [#7470](https://github.com/ROCm/aiter/pull/7470) | [Triton/Gluon] [Perf] Add optional gfx942 small-M MoE sorter | @LiuYinfeng01 | open | 2026-11-04 | 2026-12-24 |
| [#10147](https://github.com/ROCm/aiter/pull/10147) | [Triton/Gluon] [Perf] Optimize BF16 QSA sparse GQA and index... | @tangzzycc | open | 2026-12-23 | 2026-12-24 |
| [#10161](https://github.com/ROCm/aiter/pull/10161) | [Triton/Gluon] [Perf] Add opt-in single-block mode to the cr... | @Lzeray | open | 2026-12-23 | 2026-12-24 |
| [#9538](https://github.com/ROCm/aiter/pull/9538) | [ASM] [Bugfix] gfx942 mla_a8w8 qh16 qseqlen4 ps: wait for th... | @jgong5 | open | 2026-12-10 | 2026-12-24 |
| [#9288](https://github.com/ROCm/aiter/pull/9288) | [ASM] [Bugfix] Add s_nop before gfx942 flatmm f16f8 MFMA res... | @jgong5 | open | 2026-12-05 | 2026-12-24 |
| [#7069](https://github.com/ROCm/aiter/pull/7069) | [Triton/Gluon] GDR decode: optional deferred spec-decode sta... | @zhentaocc | open | 2026-10-28 | 2026-12-24 |
| [#9448](https://github.com/ROCm/aiter/pull/9448) | [gfx942] Emit per-token FP8 from the Mega-MHC ASM seam | @ZhiweiYan-96 | open | 2026-12-08 | 2026-12-24 |
| [#8744](https://github.com/ROCm/aiter/pull/8744) | [FlyDSL] [HIP] [gfx950] KDA chunk forward for Kimi-K3 | @huizzhan | draft | 2026-11-26 | 2026-12-24 |
| [#8740](https://github.com/ROCm/aiter/pull/8740) | [FlyDSL] [HIP] [gfx950] Kimi-K3 KDA chunk backward (96 heads... | @huizzhan | draft | 2026-11-26 | 2026-12-24 |
| [#8335](https://github.com/ROCm/aiter/pull/8335) | [Config] Add tuned gfx950 BF16 GEMM configs for Qwen3-14B de... | @WhatGhost | open | 2026-11-20 | 2026-12-24 |
| [#7091](https://github.com/ROCm/aiter/pull/7091) | [CK] Check fmoe tuning candidates and run_config results aga... | @RElbers | open | 2026-10-28 | 2026-12-24 |
| [#9811](https://github.com/ROCm/aiter/pull/9811) | [HIP] [JIT] [Perf] gfx942: DeepSeek-V4.1 decode inverse RoPE... | @LiuYinfeng01 | open | 2026-12-16 | 2026-12-24 |
| [#7179](https://github.com/ROCm/aiter/pull/7179) | [HIP] [Bugfix] Raise a clear error when hipconfig is missing... | @zoroyihan7 | open | 2026-10-29 | 2026-12-24 |
| [#10175](https://github.com/ROCm/aiter/pull/10175) | [FlyDSL] [Perf] Split small 4-wave MXFP8 grids into 128x256 ... | @Arist12 | open | 2026-12-23 | 2026-12-24 |
| [#7222](https://github.com/ROCm/aiter/pull/7222) | [FlyDSL] [Fix] Guard dropped expert IDs in fused MoE route a... | @xytpai | open | 2026-10-30 | 2026-12-24 |
| [#7262](https://github.com/ROCm/aiter/pull/7262) | [FlyDSL] [Perf] Avoid allocating an unread MoE quantizer pla... | @xytpai | open | 2026-11-01 | 2026-12-24 |
| [#7263](https://github.com/ROCm/aiter/pull/7263) | [FlyDSL] [Fix] Use legal buffer access widths for vec8 MoE g... | @xytpai | open | 2026-11-01 | 2026-12-24 |
| [#7274](https://github.com/ROCm/aiter/pull/7274) | [FlyDSL] [Test] Honor the requested grouped MoE activation f... | @xytpai | open | 2026-11-01 | 2026-12-24 |
| [#7372](https://github.com/ROCm/aiter/pull/7372) | [HIP] [FlyDSL] conv3d gfx950: kernel-only timing in tuner an... | @huizzhan | open | 2026-11-03 | 2026-12-24 |
| [#7409](https://github.com/ROCm/aiter/pull/7409) | [FlyDSL] gfx942 a16wi4: faster int4 MoE dequant via v_perm_b... | @xaguilar-amd | open | 2026-11-03 | 2026-12-24 |
| [#7526](https://github.com/ROCm/aiter/pull/7526) | [OPUS] [Build] Extract C++ code in generators to jinja templ... | @jbelloncastro | open | 2026-11-05 | 2026-12-24 |
| [#7580](https://github.com/ROCm/aiter/pull/7580) | [HIP] [Tune] GLM-5 MQA logits: retune with clean_logits=Fals... | @amd-sriram | open | 2026-11-06 | 2026-12-24 |
| [#8544](https://github.com/ROCm/aiter/pull/8544) | mega_moe bench: fix mixed DPX/SPX weights, bf16 ref cache | @yanboshao | open | 2026-11-24 | 2026-12-24 |
| [#8659](https://github.com/ROCm/aiter/pull/8659) | [Triton/Gluon] [Bugfix] MHA: treat window_size=(0, -1) as a ... | @merrittttt | open | 2026-11-25 | 2026-12-24 |
| [#8823](https://github.com/ROCm/aiter/pull/8823) | [HIP] [CI] [JIT] [Bugfix] gemm_a16w16: select the ASM kernel... | @demonsan | open | 2026-11-27 | 2026-12-24 |
| [#8968](https://github.com/ROCm/aiter/pull/8968) | [HIP] QuickReduce reduce-scatter: support 8 ranks and ragged... | @peizhang56 | open | 2026-11-30 | 2026-12-24 |
| [#9121](https://github.com/ROCm/aiter/pull/9121) | [ASM] [Bugfix] Add the missing barrier before the P write in... | @maeehart | open | 2026-12-03 | 2026-12-24 |
| [#9319](https://github.com/ROCm/aiter/pull/9319) | [Config] [MoE] Tuned FlyDSL MXFP4 fused-MoE rows for Muse Sp... | @yhl-amd | open | 2026-12-06 | 2026-12-24 |
| [#9358](https://github.com/ROCm/aiter/pull/9358) | [FlyDSL] MegaMoE: large-input schedule for V4.1-Flash with r... | @GwilliamHu | open | 2026-12-07 | 2026-12-24 |
| [#9362](https://github.com/ROCm/aiter/pull/9362) | [FlyDSL] Unroll the nt0 accumulator split with range_constex... | @sjfeng1999 | open | 2026-12-07 | 2026-12-24 |
| [#7269](https://github.com/ROCm/aiter/pull/7269) | [FlyDSL] Generalize gfx1250 BF16 wave query tiles | @zhiding512 | open | 2026-11-01 | 2026-12-24 |
| [#9855](https://github.com/ROCm/aiter/pull/9855) | [FlyDSL] MegaMoEInternode: SwiGLU-OAI GEMM1 activation | @MengqingCao | open | 2026-12-17 | 2026-12-24 |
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
| [#10167](https://github.com/ROCm/aiter/pull/10167) | [FlyDSL] MegaMoEV2: Muse Spark tune and AOT profiles with ex... | @amd-mghanimi | draft | 2026-12-23 | 2026-12-23 |
| [#6712](https://github.com/ROCm/aiter/pull/6712) | [Test] Check that an A16W16 AOT replay cache serves a RUN_ON... | @yuychang | open | 2026-10-20 | 2026-12-23 |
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
| [#10071](https://github.com/ROCm/aiter/pull/10071) | [Triton/Gluon] [Config] [Bugfix] normalization: Add the rmsn... | @Bye-legumes | open | 2026-12-21 | 2026-12-23 |
| [#9971](https://github.com/ROCm/aiter/pull/9971) | [FlyDSL] [CK] [Triton/Gluon] [MoE] Group the MoE kernels und... | @coderfeli | open | 2026-12-19 | 2026-12-23 |
| [#7312](https://github.com/ROCm/aiter/pull/7312) | [Triton/Gluon] Add fused_qk_norm_rope_across_heads: cross-he... | @klin-amd | open | 2026-11-02 | 2026-12-23 |
| [#3355](https://github.com/ROCm/aiter/pull/3355) | [gluon gemm_afp4wfp4] Fix data access pattern to remove redu... | @Arech8 | open | 2026-05-26 | 2026-12-23 |
| [#9995](https://github.com/ROCm/aiter/pull/9995) | [Triton/Gluon] Fuse grouped BF16 GEMV and row-wise FP8 quant... | @TianHao65 | open | 2026-12-20 | 2026-12-23 |
| [#9111](https://github.com/ROCm/aiter/pull/9111) | [Triton/Gluon] [Bugfix] ep_sort_routing: keep padding and ou... | @ajassani | open | 2026-12-03 | 2026-12-23 |
| [#9048](https://github.com/ROCm/aiter/pull/9048) | [Triton/Gluon] MoE: Gluon kernels for 1- and 2-token DeepSee... | @rbrugaro-amd | open | 2026-12-02 | 2026-12-23 |
| [#8001](https://github.com/ROCm/aiter/pull/8001) | [Triton/Gluon] [Feature] fused_qk_rope_reshape_and_cache: op... | @chelnnexy | open | 2026-11-16 | 2026-12-23 |
| [#10164](https://github.com/ROCm/aiter/pull/10164) | [HIP] [JIT] [WIP] gfx1201 packed varlen flash-attention forw... | @stevenshenyj | draft | 2026-12-23 | 2026-12-23 |
| [#10019](https://github.com/ROCm/aiter/pull/10019) | [HIP] fix(quant,mla): apply scale in float->fp8 conversion a... | @djsaunde | open | 2026-12-21 | 2026-12-23 |
| [#8781](https://github.com/ROCm/aiter/pull/8781) | [Triton/Gluon] [Feature] RMSNorm: optional input bias and ac... | @hiteshK03 | open | 2026-11-26 | 2026-12-23 |
| [#9257](https://github.com/ROCm/aiter/pull/9257) | [Triton/Gluon] Sparse mla dsv4 prefill | @jamesETsmith | open | 2026-12-04 | 2026-12-23 |
| [#10086](https://github.com/ROCm/aiter/pull/10086) | [HIP] [JIT] [MLA] Add gfx942 FP8-KV split partials for DSv4.... | @bobofang11235 | open | 2026-12-22 | 2026-12-23 |
| [#9867](https://github.com/ROCm/aiter/pull/9867) | [Test] [Perf] [MLA] Speed up test_mla_persistent CI 3.7x (~1... | @samremes | open | 2026-12-17 | 2026-12-23 |
| [#8290](https://github.com/ROCm/aiter/pull/8290) | [HIP] fused_qknorm_idxrqknorm: write NVFP4 K/V and the index... | @lirui927 | open | 2026-11-19 | 2026-12-23 |
| [#10080](https://github.com/ROCm/aiter/pull/10080) | [FlyDSL] [Perf] pa_decode: gfx950 K/V streaming, MTP query s... | @fsx950223 | open | 2026-12-22 | 2026-12-23 |
| [#6877](https://github.com/ROCm/aiter/pull/6877) | [HIP] Fix the hardcoded die count in the HIP kernels | @RElbers | open | 2026-10-23 | 2026-12-23 |
| [#9880](https://github.com/ROCm/aiter/pull/9880) | [FlyDSL] [MoE] Add W4A6 (MXFP4 weights x MXFP6 E2M3 activati... | @amd-satre | draft | 2026-12-17 | 2026-12-23 |
| [#7184](https://github.com/ROCm/aiter/pull/7184) | [HIP] [JIT] Add gfx950 paged FP8 MQA logits | @sumin-hong | open | 2026-10-30 | 2026-12-23 |
| [#10143](https://github.com/ROCm/aiter/pull/10143) | [FlyDSL] Widen the DCP top-k merge select kernel to 1024 thr... | @ZhiweiYan-96 | draft | 2026-12-23 | 2026-12-23 |
| [#10141](https://github.com/ROCm/aiter/pull/10141) | [Config] [Tune] GLM-5.3 decode GEMM rows for gfx950 (TP8 x D... | @ZhiweiYan-96 | draft | 2026-12-23 | 2026-12-23 |
| [#10142](https://github.com/ROCm/aiter/pull/10142) | [Triton/Gluon] [Config] Smaller gfx950 tiles for the MLA abs... | @ZhiweiYan-96 | draft | 2026-12-23 | 2026-12-23 |
| [#10106](https://github.com/ROCm/aiter/pull/10106) | [HIP] [MLA] mla_sparse_prefill_v41: faster split-K reduce | @yzhou103 | open | 2026-12-22 | 2026-12-23 |
| [#10093](https://github.com/ROCm/aiter/pull/10093) | [HIP] [OPUS] [JIT] Mla decode fwd gfx950 opt | @fangche123 | open | 2026-12-22 | 2026-12-23 |
| [#8549](https://github.com/ROCm/aiter/pull/8549) | [Triton/Gluon] ​ Add gfx1151 GDN decode tuning configs | @tangzzycc | open | 2026-11-24 | 2026-12-23 |
| [#8246](https://github.com/ROCm/aiter/pull/8246) | [FlyDSL] [HIP] [CK] [gfx1250] Fused split-K for the generic ... | @aoli26 | open | 2026-11-19 | 2026-12-23 |
| [#10087](https://github.com/ROCm/aiter/pull/10087) | [HIP] [Bugfix] topk sampled: drop __restrict__ from the shar... | @AMD-yanfeiwang | open | 2026-12-22 | 2026-12-23 |
| [#10095](https://github.com/ROCm/aiter/pull/10095) | [FlyDSL] [Perf] MegaMoEInternode: fuse the DeepSeek-V4.1-Fla... | @ningding01 | open | 2026-12-22 | 2026-12-23 |
| [#8454](https://github.com/ROCm/aiter/pull/8454) | [Triton/Gluon] [Amnaro][AMD][MI300X][DS V4.1 Flash] moe_gemm... | @Qam2ng | open | 2026-11-22 | 2026-12-23 |
| [#9394](https://github.com/ROCm/aiter/pull/9394) | [FlyDSL] [CI] [Perf] MegaMoEV2 staged route: faster DeepSeek... | @chao-xu-spec | draft | 2026-12-07 | 2026-12-22 |
| [#8222](https://github.com/ROCm/aiter/pull/8222) | [Triton/Gluon] [Feature] Fused DSA indexer prepare for block... | @rbrugaro-amd | open | 2026-11-18 | 2026-12-22 |
| [#8815](https://github.com/ROCm/aiter/pull/8815) | [HIP] MHA v4: read strided BSHD rows in the HIP quantizers a... | @nsakkine | open | 2026-11-27 | 2026-12-22 |
| [#9726](https://github.com/ROCm/aiter/pull/9726) | [HIP] [Perf] skinny_gemm: bf16 small-M GEMM for GLM-5.3-Flas... | @kevinwang-gfx9 | open | 2026-12-14 | 2026-12-22 |
| [#7420](https://github.com/ROCm/aiter/pull/7420) | [Triton/Gluon] [Config] [gfx1250] Qwen3.5-35B-A3B DP: retune... | @Boss2002n | open | 2026-11-03 | 2026-12-22 |
| [#10068](https://github.com/ROCm/aiter/pull/10068) | [HIP] [Bugfix] top_k_per_row: charge only the stable instant... | @Bye-legumes | open | 2026-12-21 | 2026-12-22 |
| [#9594](https://github.com/ROCm/aiter/pull/9594) | [FlyDSL] [CK] [MoE] Gate-only ReLU² experts (a16w4, a8w4) wi... | @cpersson-amd | open | 2026-12-11 | 2026-12-22 |
| [#10073](https://github.com/ROCm/aiter/pull/10073) | [JIT] Don't pass compiler default include dirs with -isystem | @Bye-legumes | draft | 2026-12-21 | 2026-12-22 |
| [#9186](https://github.com/ROCm/aiter/pull/9186) | [Triton/Gluon] [Bugfix] normalization: Cap the rmsnorm block... | @Bye-legumes | open | 2026-12-03 | 2026-12-22 |
| [#9883](https://github.com/ROCm/aiter/pull/9883) | [Triton/Gluon] sparse_mla_fwd: gfx1250 Gluon kernel for the ... | @eky-amd | draft | 2026-12-17 | 2026-12-22 |
| [#9955](https://github.com/ROCm/aiter/pull/9955) | [FlyDSL] [CI] MegaMoeTP BigM: occupancy-2 asymmetric D-band ... | @samremes | open | 2026-12-18 | 2026-12-22 |
| [#6164](https://github.com/ROCm/aiter/pull/6164) | [FlyDSL] fp8_mqa_logits gfx942: add LDS-staged variant, use ... | @akii96 | open | 2026-10-06 | 2026-12-22 |
| [#7436](https://github.com/ROCm/aiter/pull/7436) | [FlyDSL] [CK] [HIP] SwiGLU-step activation and exact FP8 blo... | @akii96 | open | 2026-11-04 | 2026-12-22 |
| [#8471](https://github.com/ROCm/aiter/pull/8471) | [Triton/Gluon] [Bugfix] gfx1250 moe_gemm_a8w4: size GFX1250_... | @YingZhang-ML | open | 2026-11-23 | 2026-12-22 |
| [#9949](https://github.com/ROCm/aiter/pull/9949) | [Triton/Gluon] [Bugfix] Scale b_A and b_ds in FP32 before FP... | @TsingZYY | open | 2026-12-18 | 2026-12-22 |
| [#9799](https://github.com/ROCm/aiter/pull/9799) | [Triton/Gluon] Extend cached QK norm RoPE fusion | @leiwan-amdeng | open | 2026-12-16 | 2026-12-22 |
| [#9670](https://github.com/ROCm/aiter/pull/9670) | [Triton/Gluon] [Feature] fused_nhwc_to_nchw_add on a transpo... | @klin-amd | open | 2026-12-14 | 2026-12-22 |
| [#9663](https://github.com/ROCm/aiter/pull/9663) | [Triton/Gluon] [Bugfix] Stop the pre-routed MoE token-count ... | @DaiXindi-AMD | open | 2026-12-13 | 2026-12-22 |
| [#9606](https://github.com/ROCm/aiter/pull/9606) | [Triton/Gluon] [Perf] Optimize Qwen4 BF16 sparse paged GQA o... | @apinge | open | 2026-12-11 | 2026-12-22 |
| [#9007](https://github.com/ROCm/aiter/pull/9007) | [Triton/Gluon] [Bugfix] Mask padded heads in the RoPE 2c equ... | @thanhnx12 | open | 2026-12-01 | 2026-12-22 |
| [#8654](https://github.com/ROCm/aiter/pull/8654) | [Triton/Gluon] Enable moe_gemm_a16w4 on software-emulated FP... | @tangzzycc | open | 2026-11-25 | 2026-12-22 |
| [#8570](https://github.com/ROCm/aiter/pull/8570) | [FlyDSL] [Triton/Gluon] [CI] Add gfx942 QSA prefill and deco... | @apinge | open | 2026-11-24 | 2026-12-22 |
| [#8226](https://github.com/ROCm/aiter/pull/8226) | [HIP] [CK] [FlyDSL] Use the full-chip tuned rows for CK GEMM... | @AndreasKaratzas | open | 2026-11-18 | 2026-12-22 |
| [#8220](https://github.com/ROCm/aiter/pull/8220) | [Triton/Gluon] sparse_mla_fwd: 64-head fp8 decode kernels fo... | @rbrugaro-amd | open | 2026-11-18 | 2026-12-22 |
| [#8218](https://github.com/ROCm/aiter/pull/8218) | [Triton/Gluon] Add fused MLA qkv_a projection + q/kv RMSNorm... | @rbrugaro-amd | open | 2026-11-18 | 2026-12-22 |
| [#7339](https://github.com/ROCm/aiter/pull/7339) | [Triton/Gluon] Add conv2d_nearest_up2x_3x3: nearest x2 upsam... | @klin-amd | open | 2026-11-02 | 2026-12-22 |
| [#10102](https://github.com/ROCm/aiter/pull/10102) | [FlyDSL] [Perf] Add gfx950 paged MXFP4 MQA logits kernel (pa... | @amd-bartgips | draft | 2026-12-22 | 2026-12-22 |
| [#10098](https://github.com/ROCm/aiter/pull/10098) | [FlyDSL] [Perf] Add gfx950 sparse MLA fp8_ds_mla kernel (pa_... | @amd-bartgips | draft | 2026-12-22 | 2026-12-22 |
| [#10100](https://github.com/ROCm/aiter/pull/10100) | [FlyDSL] Mesh quick-allreduce: low-latency knobs for small L... | @cpersson-amd | draft | 2026-12-22 | 2026-12-22 |
| [#9771](https://github.com/ROCm/aiter/pull/9771) | [FlyDSL] MegaMoEV2: Ergo gate-only ReLU², BF16 combine rows ... | @mjkvaak-amd | open | 2026-12-15 | 2026-12-22 |
| [#9601](https://github.com/ROCm/aiter/pull/9601) | [ASM] [Kernel] Add gfx950 sparse MLA ping-pong for prefill a... | @juuso-oskari | open | 2026-12-11 | 2026-12-22 |
| [#8770](https://github.com/ROCm/aiter/pull/8770) | [Triton/Gluon] [Feature] [Perf] unified_attention: support s... | @omoisis-dn | open | 2026-11-26 | 2026-12-22 |
| [#8688](https://github.com/ROCm/aiter/pull/8688) | [JIT] [Bugfix] Exclude native builds from mp_tuner execution... | @yzhou103 | open | 2026-11-25 | 2026-12-22 |
| [#9884](https://github.com/ROCm/aiter/pull/9884) | [HIP] [Perf] topk: top_k_per_row_prefill takes min_row_len a... | @rbrugaro-amd | open | 2026-12-17 | 2026-12-22 |
| [#9985](https://github.com/ROCm/aiter/pull/9985) | [FlyDSL] MegaMoEV2: shared_in picks its own K split, synced ... | @GwilliamHu | draft | 2026-12-19 | 2026-12-22 |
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
| [#7447](https://github.com/ROCm/aiter/pull/7447) | [FlyDSL] Generalize gfx1250 FP8 PA to two and three query ti... | @zhiding512 | open | 2026-11-04 | 2026-12-22 |
| [#8572](https://github.com/ROCm/aiter/pull/8572) | [Triton/Gluon] Add gfx1151 3D-tiled wave32 na3d_flash forwar... | @tangzzycc | open | 2026-11-24 | 2026-12-22 |
| [#8989](https://github.com/ROCm/aiter/pull/8989) | [FlyDSL] [MoE] MegaMoEV2 large_m: pre-reduce the combine per... | @ZhangLirong-amd | open | 2026-12-01 | 2026-12-22 |
| [#9304](https://github.com/ROCm/aiter/pull/9304) | [FlyDSL] MegaMoEV2 staged prepare: plan the tile metadata on... | @AMD-yanfeiwang | open | 2026-12-05 | 2026-12-22 |
| [#9305](https://github.com/ROCm/aiter/pull/9305) | [FlyDSL] MegaMoEV2 gfx950: EP8 V4.1-Flash large-input plans ... | @AMD-yanfeiwang | open | 2026-12-05 | 2026-12-22 |
| [#9306](https://github.com/ROCm/aiter/pull/9306) | [FlyDSL] MegaMoEV2 large route: spread the plan's tile loop ... | @AMD-yanfeiwang | open | 2026-12-05 | 2026-12-22 |
| [#10013](https://github.com/ROCm/aiter/pull/10013) | [FlyDSL] [CI] [Test] Consolidate op-test CI suites | @fsx950223 | open | 2026-12-21 | 2026-12-22 |
| [#10027](https://github.com/ROCm/aiter/pull/10027) | Keep every compiled FP4 paged MQA logits prefill module | @Jacob0226 | draft | 2026-12-21 | 2026-12-22 |
| [#10051](https://github.com/ROCm/aiter/pull/10051) | [CI] Add gfx1151 (Strix Halo) CI for the ops with a gfx1151 ... | @mgehre-amd | open | 2026-12-21 | 2026-12-22 |
| [#10059](https://github.com/ROCm/aiter/pull/10059) | [FlyDSL] [Perf] MegaMoEInternode: opt-in real_rows bounds th... | @ningding01 | open | 2026-12-21 | 2026-12-22 |
| [#5887](https://github.com/ROCm/aiter/pull/5887) | [FlyDSL] [PA] Extend pa decode tile to support Qlen8 and SWA... | @sammysun0711 | open | 2026-09-27 | 2026-12-22 |
| [#5556](https://github.com/ROCm/aiter/pull/5556) | [FlyDSL] [CI] gfx950 FP8 paged-prefill attention with asymme... | @sammysun0711 | open | 2026-09-15 | 2026-12-22 |
| [#8115](https://github.com/ROCm/aiter/pull/8115) | [FlyDSL] [CI] (feat) BF16 unified attention for MiMo V2.6 on... | @damien-lejeune | open | 2026-11-17 | 2026-12-22 |
| [#8979](https://github.com/ROCm/aiter/pull/8979) | [Triton/Gluon] RMSNorm backward: compute dx without rsigma a... | @huizzhan | draft | 2026-12-01 | 2026-12-21 |
| [#8980](https://github.com/ROCm/aiter/pull/8980) | [Triton/Gluon] AdaLN: add a LayerNorm mode and a backward to... | @huizzhan | draft | 2026-12-01 | 2026-12-21 |
| [#9001](https://github.com/ROCm/aiter/pull/9001) | [Triton/Gluon] RoPE cached sbhd forward: share cos and sin o... | @huizzhan | draft | 2026-12-01 | 2026-12-21 |
| [#9371](https://github.com/ROCm/aiter/pull/9371) | [Triton/Gluon] MXFP8 convert: Transformer Engine scale mode ... | @huizzhan | draft | 2026-12-07 | 2026-12-21 |
| [#9485](https://github.com/ROCm/aiter/pull/9485) | [Perf] mHC: tuned fused post+pre for 304-CU gfx942 at hidden... | @phambinhfin | open | 2026-12-08 | 2026-12-21 |
| [#10077](https://github.com/ROCm/aiter/pull/10077) | [Gluon] Optimize small-M cluster split-K GEMM with direct re... | @erizheng-amd | draft | 2026-12-21 | 2026-12-21 |
| [#9388](https://github.com/ROCm/aiter/pull/9388) | [Triton/Gluon] [Tune] gfx1250: DeepSeek-V4.1-Flash gemm_a16w... | @Boss2002n | draft | 2026-12-07 | 2026-12-21 |
| [#9348](https://github.com/ROCm/aiter/pull/9348) | [Triton/Gluon] [Tune] gfx1250: GLM-5.3 gemm_a8w8_blockscale_... | @Boss2002n | draft | 2026-12-07 | 2026-12-21 |
| [#9314](https://github.com/ROCm/aiter/pull/9314) | [Triton/Gluon] [Tune] gfx1250: GLM-5.3 gemm_afp4wfp4_preshuf... | @Boss2002n | draft | 2026-12-05 | 2026-12-21 |
| [#7267](https://github.com/ROCm/aiter/pull/7267) | [Triton/Gluon] [gfx1250] a4w4 MoE configs for Qwen3.5-35B-A3... | @Boss2002n | draft | 2026-11-01 | 2026-12-21 |
| [#7268](https://github.com/ROCm/aiter/pull/7268) | [Triton] ep_sort_routing: grid size at run time, no compile ... | @Boss2002n | draft | 2026-11-01 | 2026-12-21 |
| [#7266](https://github.com/ROCm/aiter/pull/7266) | [Triton] ep_sort_routing: barrier before the last-CTA ticket... | @Boss2002n | draft | 2026-11-01 | 2026-12-21 |
| [#10076](https://github.com/ROCm/aiter/pull/10076) | [Gluon] Optimize cluster split-K GEMM with configurable buff... | @erizheng-amd | draft | 2026-12-21 | 2026-12-21 |
| [#9936](https://github.com/ROCm/aiter/pull/9936) | [HIP] [Perf] Enable silu_and_mul_mxfp8 on gfx1250 | @JiaoliangYu | open | 2026-12-18 | 2026-12-21 |
| [#9246](https://github.com/ROCm/aiter/pull/9246) | [Triton/Gluon] [Bugfix] gather_kv_b_proj: Use one stage on g... | @Bye-legumes | open | 2026-12-04 | 2026-12-21 |
| [#10067](https://github.com/ROCm/aiter/pull/10067) | [FlyDSL] Fused all-reduce + RMSNorm improvements | @vpietila-amd | draft | 2026-12-21 | 2026-12-21 |
| [#8241](https://github.com/ROCm/aiter/pull/8241) | [Triton/Gluon] Tune gfx1151 pa_decode launch and dispatch | @klin-amd | open | 2026-11-18 | 2026-12-21 |
| [#5745](https://github.com/ROCm/aiter/pull/5745) | [HIP] Guard GroupNorm vectorization at channel boundaries | @UD-mmcminn | open | 2026-09-22 | 2026-12-21 |
| [#9460](https://github.com/ROCm/aiter/pull/9460) | [FlyDSL] [HIP] [JIT] [Perf] Decode Top-K: per-card tuned bac... | @JH-Leon-KIM-AMD | open | 2026-12-08 | 2026-12-21 |
| [#6580](https://github.com/ROCm/aiter/pull/6580) | [MHA] Tune MHA forward across every backend on the shared tu... | @amd-bartgips | draft | 2026-10-15 | 2026-12-21 |
| [#5762](https://github.com/ROCm/aiter/pull/5762) | [FlyDSL] [JIT] [CI] [MHA] Route MHA forward through a tuned ... | @amd-bartgips | open | 2026-09-22 | 2026-12-21 |
| [#9962](https://github.com/ROCm/aiter/pull/9962) | [FlyDSL] MegaMoEV2: skew/crossover/W1-cache tuning, D=4608 f... | @samremes | open | 2026-12-18 | 2026-12-21 |
| [#9954](https://github.com/ROCm/aiter/pull/9954) | [FlyDSL] MegaMoEV2: add native quant="a8w8" (MXFP8 x MXFP8) ... | @samremes | open | 2026-12-18 | 2026-12-21 |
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
| [#9245](https://github.com/ROCm/aiter/pull/9245) | [Triton/Gluon] Improve model benchmarking tool coverage | @brunomazzottiamd | open | 2026-12-04 | 2026-12-21 |
| [#9282](https://github.com/ROCm/aiter/pull/9282) | [Triton/Gluon] Optimize UA2D k4v4pt | @lburzawa | open | 2026-12-05 | 2026-12-21 |
| [#9729](https://github.com/ROCm/aiter/pull/9729) | [Triton/Gluon] [Perf] gfx950 unified attention: BF16-Q + FP8... | @andyluo7 | open | 2026-12-14 | 2026-12-21 |
| [#9269](https://github.com/ROCm/aiter/pull/9269) | [Triton/Gluon] gfx950 unified attention: scale FP8 P to 256 | @mawong-amd | open | 2026-12-04 | 2026-12-21 |
| [#9370](https://github.com/ROCm/aiter/pull/9370) | [Triton/Gluon] [Bugfix] pa_decode: 64-bit KV page offsets to... | @klin-amd | open | 2026-12-07 | 2026-12-21 |
| [#9983](https://github.com/ROCm/aiter/pull/9983) | [Triton/Gluon] [Feature] moe_gemm_a8w4: fused clamped square... | @shailensobhee | open | 2026-12-19 | 2026-12-21 |
| [#9278](https://github.com/ROCm/aiter/pull/9278) | [Triton/Gluon] [Kernel] gfx950: fused all-reduce + RMSNorm +... | @amd-jrosas | open | 2026-12-04 | 2026-12-21 |
| [#9016](https://github.com/ROCm/aiter/pull/9016) | [Triton/Gluon] [gfx1201] Add D_LEQ_256 decode buckets and tu... | @Zhu-Jingwen | open | 2026-12-01 | 2026-12-21 |
| [#9687](https://github.com/ROCm/aiter/pull/9687) | [Triton/Gluon] [Perf] unified_attention: don't specialize nu... | @amd-mghanimi | open | 2026-12-14 | 2026-12-21 |
| [#9146](https://github.com/ROCm/aiter/pull/9146) | [Triton/Gluon] unified_attention: one query block per short ... | @ajassani | open | 2026-12-03 | 2026-12-21 |
| [#9560](https://github.com/ROCm/aiter/pull/9560) | [Triton/Gluon] fix(attention): scale sparse decode scores af... | @ZhiweiYan-96 | open | 2026-12-10 | 2026-12-21 |
| [#9627](https://github.com/ROCm/aiter/pull/9627) | [Triton/Gluon] [Perf] Tune gfx1250 Gluon a16w16 and Triton a... | @amd-jrosas | open | 2026-12-12 | 2026-12-21 |
| [#9068](https://github.com/ROCm/aiter/pull/9068) | [Triton/Gluon] Add fused cluster split-K for gfx1250 A16W16 ... | @AlexAUT | open | 2026-12-02 | 2026-12-21 |
| [#9248](https://github.com/ROCm/aiter/pull/9248) | [Triton/Gluon] [CI] [gfx1250] gemm_afp4wfp4_preshuffle: run ... | @azaidy | open | 2026-12-04 | 2026-12-21 |
| [#9822](https://github.com/ROCm/aiter/pull/9822) | [Triton/Gluon] [Config] Add more tuning configs for 96cu KIM... | @erizheng-amd | open | 2026-12-16 | 2026-12-21 |
| [#9709](https://github.com/ROCm/aiter/pull/9709) | [Triton/Gluon] Tune Muse Spark Router GEMM | @farlukas | open | 2026-12-14 | 2026-12-21 |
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
| [#9981](https://github.com/ROCm/aiter/pull/9981) | [FlyDSL] [Feature] Add a MoE decode routing + expert sort op... | @radwivedula | open | 2026-12-19 | 2026-12-21 |
| [#9984](https://github.com/ROCm/aiter/pull/9984) | [FlyDSL] [Feature] Paged FP8-KV prefill attention with bf16 ... | @radwivedula | open | 2026-12-19 | 2026-12-21 |
| [#9987](https://github.com/ROCm/aiter/pull/9987) | [FlyDSL] [Feature] Fused expert-parallel ReLU² MoE with per-... | @radwivedula | open | 2026-12-19 | 2026-12-21 |
| [#7364](https://github.com/ROCm/aiter/pull/7364) | [Triton/Gluon] [gfx1250] Add WG cluster stream-k GEMM `gemm_... | @xiaohuguo2023 | open | 2026-11-02 | 2026-12-20 |
| [#9872](https://github.com/ROCm/aiter/pull/9872) | [HIP] [ASM] [gfx1250] TAP-optimized MXFP8 and MXFP4 persiste... | @Wanzizhu | open | 2026-12-17 | 2026-12-20 |
| [#6919](https://github.com/ROCm/aiter/pull/6919) | [FlyDSL] [JIT] Add Mamba-2 SSD chunked scan for RDNA3 and RD... | @kashif | open | 2026-10-25 | 2026-12-20 |
| [#7691](https://github.com/ROCm/aiter/pull/7691) | [Config] [MoE] [gfx950] MXFP4 TP1 rows for Qwen3.5-397B and ... | @ZhengGong-amd | open | 2026-11-10 | 2026-12-20 |
| [#8108](https://github.com/ROCm/aiter/pull/8108) | [Triton/Gluon] [Config] [Perf] Replace seeded gfx1151 gemm_a... | @Woody-Hu | open | 2026-11-17 | 2026-12-20 |
| [#8315](https://github.com/ROCm/aiter/pull/8315) | [ASM] MXFP4 MoE stage-2 t1: parametric shape + hook the v2 s... | @sahirema | open | 2026-11-19 | 2026-12-20 |
| [#8323](https://github.com/ROCm/aiter/pull/8323) | [Triton/Gluon] [Config] [Perf] gfx950: tune gemm_afp4wfp4_pr... | @amd-jrosas | open | 2026-11-19 | 2026-12-20 |
| [#8346](https://github.com/ROCm/aiter/pull/8346) | [Triton/Gluon] [Perf] Tune fused_silu_mul_fp8_per_tensor_sta... | @amd-jrosas | open | 2026-11-20 | 2026-12-20 |
| [#8834](https://github.com/ROCm/aiter/pull/8834) | [HIP] [OPUS] [JIT] [Bugfix] Fall back when a tuned row names... | @demonsan | open | 2026-11-27 | 2026-12-20 |
| [#9192](https://github.com/ROCm/aiter/pull/9192) | [k3-455-dev] fix(rope): RotaryEmbedding.forward_triton with ... | @zejunchen-zejun | open | 2026-12-04 | 2026-12-20 |
| [#8639](https://github.com/ROCm/aiter/pull/8639) | [Triton/Gluon] [Attention] Deterministic sink gradient in th... | @Z-Y00 | open | 2026-11-25 | 2026-12-20 |
| [#8416](https://github.com/ROCm/aiter/pull/8416) | [Triton/Gluon] [Perf] Add an optional out argument to the MH... | @phambinhfin | open | 2026-11-21 | 2026-12-20 |
| [#8320](https://github.com/ROCm/aiter/pull/8320) | [Triton/Gluon] [GFX12] UA3D Tunning for real number of CUs | @k50112113 | open | 2026-11-19 | 2026-12-20 |
| [#8089](https://github.com/ROCm/aiter/pull/8089) | [Triton/Gluon] unified_attention decode one query block per ... | @amd-mghanimi | open | 2026-11-17 | 2026-12-20 |
| [#8952](https://github.com/ROCm/aiter/pull/8952) | [Triton/Gluon] gfx942 unified_attention: configs for head 64... | @vpremseth23 | open | 2026-11-30 | 2026-12-20 |
| [#8505](https://github.com/ROCm/aiter/pull/8505) | [Triton/Gluon] [gfx1250] Batched mxfp8 GEMM: fused fp8 outpu... | @ahmed-bsod | open | 2026-11-23 | 2026-12-20 |
| [#8873](https://github.com/ROCm/aiter/pull/8873) | [Triton/Gluon] Optimize GFX1250 A4W4 MoE | @farlukas | open | 2026-11-27 | 2026-12-20 |
| [#8768](https://github.com/ROCm/aiter/pull/8768) | [Triton/Gluon] Fix a16wfp4 GEMM NaN flake: mask the b_scales... | @ganyi1996ppo | open | 2026-11-26 | 2026-12-20 |
| [#8009](https://github.com/ROCm/aiter/pull/8009) | [Triton/Gluon] KDA packed decode: fold gate projections on g... | @sumin-hong | open | 2026-11-16 | 2026-12-20 |
| [#8619](https://github.com/ROCm/aiter/pull/8619) | [Triton/Gluon] Implementing depthwise conv on Triton conv2d | @saeid-rostami | open | 2026-11-24 | 2026-12-20 |
| [#8513](https://github.com/ROCm/aiter/pull/8513) | [Triton/Gluon] Optimize GFX1250 MLA Decode | @farlukas | open | 2026-11-23 | 2026-12-20 |
| [#8128](https://github.com/ROCm/aiter/pull/8128) | [Triton/Gluon] Migrate Conv2D/Conv3D benchmarks to rotating ... | @saeid-rostami | open | 2026-11-17 | 2026-12-20 |
| [#8070](https://github.com/ROCm/aiter/pull/8070) | [Triton/Gluon] [gfx1250] fp8_mqa_logits: row-group kernel an... | @omuhamma | open | 2026-11-17 | 2026-12-20 |
| [#8269](https://github.com/ROCm/aiter/pull/8269) | [Triton/Gluon] PA decode: start PS splits on 256-token parti... | @PerryZhang01 | open | 2026-11-19 | 2026-12-20 |
| [#8069](https://github.com/ROCm/aiter/pull/8069) | [Triton/Gluon] [gfx1250] DSA indexer prefill top-k (k=2048) | @omuhamma | open | 2026-11-17 | 2026-12-20 |
| [#8021](https://github.com/ROCm/aiter/pull/8021) | [Triton/Gluon] Capture MiniMax-M3 UTs and reproducible basel... | @Liang-jianhao97 | open | 2026-11-16 | 2026-12-20 |
| [#8125](https://github.com/ROCm/aiter/pull/8125) | [Triton/Gluon] [gfx1250] fused_qk_norm_mrope_cache: A8K4V4PT... | @k50112113 | open | 2026-11-17 | 2026-12-20 |
| [#7564](https://github.com/ROCm/aiter/pull/7564) | [Triton/Gluon] gfx950: add opt-in ping-pong Gluon kernel for... | @nidal567 | open | 2026-11-06 | 2026-12-19 |
| [#8447](https://github.com/ROCm/aiter/pull/8447) | [Triton/Gluon] [Perf] Do not specialize the MHA forward on b... | @phambinhfin | open | 2026-11-22 | 2026-12-19 |
| [#7637](https://github.com/ROCm/aiter/pull/7637) | [Triton/Gluon] gemm_a16w16_atomic: fix wrong results when th... | @klin-amd | open | 2026-11-09 | 2026-12-19 |
| [#6710](https://github.com/ROCm/aiter/pull/6710) | [Triton/Gluon] Add fused_layernorm_indexed_adaln for diffusi... | @klin-amd | open | 2026-10-20 | 2026-12-19 |
| [#9980](https://github.com/ROCm/aiter/pull/9980) | [FlyDSL] [Feature] Add finite_only to the one-block radix to... | @SamiAario-AMD | open | 2026-12-19 | 2026-12-19 |
| [#9827](https://github.com/ROCm/aiter/pull/9827) | [Perf] Fuse gfx1201 Sage quantization and route eligible Tri... | @klin-amd | draft | 2026-12-16 | 2026-12-19 |
| [#9449](https://github.com/ROCm/aiter/pull/9449) | [FlyDSL] [HIP] [JIT] gemm_a8w4_mxfp8 and gemm_a4w8_mxfp8 on ... | @huizzhan | open | 2026-12-08 | 2026-12-19 |
| [#8092](https://github.com/ROCm/aiter/pull/8092) | [FlyDSL] DSR1 EP4 fused-shared: uncap S1F at top-9 and retun... | @XingerZhu | open | 2026-11-17 | 2026-12-19 |
| [#8736](https://github.com/ROCm/aiter/pull/8736) | [ASM] [HIP] [FlyDSL] Optimize gfx1250 PS1 FP8 MLA decode for... | @xiangM99 | open | 2026-11-26 | 2026-12-19 |
| [#8973](https://github.com/ROCm/aiter/pull/8973) | [HIP] [OPUS] Qr reduce scatter route fold | @peizhang56 | open | 2026-12-01 | 2026-12-19 |
| [#9050](https://github.com/ROCm/aiter/pull/9050) | [ASM] [HIP] [JIT] [gfx1250] Add Muse Spark FP8 paged attenti... | @fangche123 | open | 2026-12-02 | 2026-12-19 |
| [#9952](https://github.com/ROCm/aiter/pull/9952) | [HIP] [OPUS] mqa_logits_mxfp4 on MI455X: block-strided KV pl... | @eky-amd | draft | 2026-12-18 | 2026-12-18 |
| [#9953](https://github.com/ROCm/aiter/pull/9953) | [Triton/Gluon] pa_mqa_logits_mxfp4: let build_candidate_gath... | @eky-amd | draft | 2026-12-18 | 2026-12-18 |
| [#7752](https://github.com/ROCm/aiter/pull/7752) | [Config] [Perf] Retune gfx942 Qwen3.8-27B a8w8 blockscale de... | @phambinhfin | open | 2026-11-10 | 2026-12-18 |
| [#9385](https://github.com/ROCm/aiter/pull/9385) | [FlyDSL] MXFP6 MoE tuner, tuned config and AOT prebuild for ... | @msaffari-amd | draft | 2026-12-07 | 2026-12-18 |
| [#7011](https://github.com/ROCm/aiter/pull/7011) | [FlyDSL] [JIT] GEMM bf16 gfx942 | @damien-lejeune | open | 2026-10-27 | 2026-12-18 |
| [#9948](https://github.com/ROCm/aiter/pull/9948) | [HIP] [JIT] Tianxing/ballot indexer topk only | @Chi-Chu319 | draft | 2026-12-18 | 2026-12-18 |
| [#9622](https://github.com/ROCm/aiter/pull/9622) | [FlyDSL] [Perf] pa_decode_plan: single-warp DPP minimax, ful... | @samremes | draft | 2026-12-11 | 2026-12-18 |
| [#8273](https://github.com/ROCm/aiter/pull/8273) | [FlyDSL] [HIP] [gfx1250] Optimize native MXFP8 GEMM across M... | @XiaobingSuper | open | 2026-11-19 | 2026-12-18 |
| [#9942](https://github.com/ROCm/aiter/pull/9942) | [Tune] Score close fmoe candidates on three routings and dro... | @a-canadasruiz | draft | 2026-12-18 | 2026-12-18 |
| [#9941](https://github.com/ROCm/aiter/pull/9941) | [FlyDSL] Add a unified gfx950 FHMoE tuner for DeepSeek V4 an... | @a-canadasruiz | draft | 2026-12-18 | 2026-12-18 |
| [#9937](https://github.com/ROCm/aiter/pull/9937) | [Perf] KDA decode: run the single-launch Gluon decode on gfx... | @phambinhfin | draft | 2026-12-18 | 2026-12-18 |
| [#8778](https://github.com/ROCm/aiter/pull/8778) | [FlyDSL] [CK] [HIP] [gfx1250] K3 TP1 a8w8 GEMM: compute N ta... | @aoli26 | open | 2026-11-26 | 2026-12-18 |
| [#9786](https://github.com/ROCm/aiter/pull/9786) | [Triton/Gluon] [gfx950] Ergo BF16-Q/FP8-KV & non-causal SW u... | @vgokhale | open | 2026-12-16 | 2026-12-18 |
| [#6123](https://github.com/ROCm/aiter/pull/6123) | [FlyDSL] fp8 unified attention for gfx942 | @waqahmed-amd-fi | open | 2026-10-03 | 2026-12-18 |
| [#9550](https://github.com/ROCm/aiter/pull/9550) | [FlyDSL] [Kernel] [MLA] Sparse MLA prefill on the fp8_ds_mla... | @xaguilar-amd | open | 2026-12-10 | 2026-12-18 |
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
| [#6714](https://github.com/ROCm/aiter/pull/6714) | [Triton/Gluon] Avoid attn_fwd recompiles for new varlen max ... | @umarkovi-amd | draft | 2026-10-20 | 2026-12-17 |
| [#7189](https://github.com/ROCm/aiter/pull/7189) | [Triton/Gluon] [Config] [gfx1250] Kimi-K3/K3.1 tuning: a16w1... | @omuhamma | draft | 2026-10-30 | 2026-12-17 |
| [#9869](https://github.com/ROCm/aiter/pull/9869) | [FlyDSL][gfx950] Add fused 4-tap short convolution kernel fo... | @samremes | draft | 2026-12-17 | 2026-12-17 |
| [#9774](https://github.com/ROCm/aiter/pull/9774) | [FlyDSL] Adding FP8 KV cache to Flydsl Unified Attention | @damien-lejeune | draft | 2026-12-15 | 2026-12-17 |
| [#9566](https://github.com/ROCm/aiter/pull/9566) | [HIP] [Bugfix] MoE MX quant + sort: fix the abort for hidden... | @msaffari-amd | draft | 2026-12-10 | 2026-12-17 |
| [#5910](https://github.com/ROCm/aiter/pull/5910) | [fix] Make dropout-free varlen attention inference CUDA-grap... | @lauri9 | open | 2026-09-28 | 2026-12-17 |
| [#9870](https://github.com/ROCm/aiter/pull/9870) | opt | @binding7012 | draft | 2026-12-17 | 2026-12-17 |
| [#7382](https://github.com/ROCm/aiter/pull/7382) | [Triton/Gluon] [Config] Add gfx1201 gemm_a16w16_gated config | @klin-amd | open | 2026-11-03 | 2026-12-17 |
| [#9862](https://github.com/ROCm/aiter/pull/9862) | [TRITON] Add opt-in gfx950 PP dispatch to sparse MLA | @juuso-oskari | draft | 2026-12-17 | 2026-12-17 |
| [#7461](https://github.com/ROCm/aiter/pull/7461) | [Triton/Gluon] gfx942 MXFP4-KV sparse paged-attention decode | @akii96 | draft | 2026-11-04 | 2026-12-17 |
| [#6237](https://github.com/ROCm/aiter/pull/6237) | [CK] Catch MoE accuracy failures that CI currently logs and ... | @KHassanQazi | open | 2026-10-07 | 2026-12-17 |
| [#9183](https://github.com/ROCm/aiter/pull/9183) | [FlyDSL] W4A16 RDNA MoE: enable gfx1152 and gfx1153 | @mgehre-amd | draft | 2026-12-03 | 2026-12-17 |
| [#5455](https://github.com/ROCm/aiter/pull/5455) | .agent_loop: orchestration layer driving review-pr and valid... | @demonsan | draft | 2026-09-11 | 2026-12-17 |
| [#5513](https://github.com/ROCm/aiter/pull/5513) | [CI] Add Some vLLM lm_eval Nightly Tests | @micah-wil | open | 2026-09-14 | 2026-12-17 |
| [#6909](https://github.com/ROCm/aiter/pull/6909) | [ASM] [gfx942] Use AI-tuned FP8 blockscale GEMM code objects | @feifei14119 | open | 2026-10-25 | 2026-12-17 |
| [#7076](https://github.com/ROCm/aiter/pull/7076) | [HIP] [FlyDSL] [JIT] GDN K5 opt: fix tuner BV override; add ... | @yicyang | open | 2026-10-28 | 2026-12-17 |
| [#7300](https://github.com/ROCm/aiter/pull/7300) | [Config] feat(minimax-m3.1): add TP4 tuned gfx950 GEMM confi... | @kevin-mii | open | 2026-11-02 | 2026-12-17 |
| [#8822](https://github.com/ROCm/aiter/pull/8822) | [CI] [Misc] Log GEMM tuned-config misses once per N/K unless... | @demonsan | open | 2026-11-27 | 2026-12-17 |
| [#8825](https://github.com/ROCm/aiter/pull/8825) | [CK] [CI] [Feature] a4w4 blockscale tuner: add --libtype bac... | @demonsan | open | 2026-11-27 | 2026-12-17 |
| [#8842](https://github.com/ROCm/aiter/pull/8842) | [FlyDSL] Fix >2 GiB and >4 GiB KV cache addressing in gfx950... | @samremes | open | 2026-11-27 | 2026-12-17 |
| [#8865](https://github.com/ROCm/aiter/pull/8865) | [Test] Seed test_grouped_topk inputs in test_moeTopkSoftmax | @samremes | open | 2026-11-27 | 2026-12-17 |
| [#9025](https://github.com/ROCm/aiter/pull/9025) | [ASM] [HIP] [Perf] Fuse output inverse RoPE + MXFP8 quant in... | @ahmed-bsod | open | 2026-12-01 | 2026-12-17 |
| [#9837](https://github.com/ROCm/aiter/pull/9837) | [Config] [Perf] Qwen3.6-27B FP8 gfx950: tuned a8w8 block-sca... | @bichowdh | draft | 2026-12-17 | 2026-12-17 |
| [#7831](https://github.com/ROCm/aiter/pull/7831) | [Triton/Gluon] [Config] Add gfx1201 fused_reduce_add_rmsnorm... | @klin-amd | open | 2026-11-11 | 2026-12-16 |
| [#7530](https://github.com/ROCm/aiter/pull/7530) | [Triton/Gluon] [Kernel] Add a Triton fallback for paged_mxfp... | @Ragua1 | open | 2026-11-05 | 2026-12-16 |
| [#7511](https://github.com/ROCm/aiter/pull/7511) | [Triton/Gluon] [Config] Add gfx1201 fused_sigmoid_mul config | @klin-amd | open | 2026-11-05 | 2026-12-16 |
| [#7492](https://github.com/ROCm/aiter/pull/7492) | [Triton/Gluon] [Config] [gfx1201] Tune gemm_a16w16 for 16 N/... | @klin-amd | open | 2026-11-05 | 2026-12-16 |
| [#7378](https://github.com/ROCm/aiter/pull/7378) | [Triton/Gluon] [Config] Tune gfx1201 gemm_a16w16 defaults fo... | @klin-amd | open | 2026-11-03 | 2026-12-16 |
| [#7277](https://github.com/ROCm/aiter/pull/7277) | [Triton/Gluon] MHA fp8 prefill: run the fp16 kernel on archs... | @Ragua1 | open | 2026-11-01 | 2026-12-16 |
| [#6832](https://github.com/ROCm/aiter/pull/6832) | [Triton/Gluon] [Kernel] Add gfx950 prefill modes to the fuse... | @iraj465 | open | 2026-10-22 | 2026-12-16 |
| [#7815](https://github.com/ROCm/aiter/pull/7815) | [Triton/Gluon] [QSA] Add qsa_select_paged_groups for row-sha... | @zovonoir | open | 2026-11-11 | 2026-12-16 |
| [#7585](https://github.com/ROCm/aiter/pull/7585) | [Triton/Gluon] [Config] Add gfx1201 SonicMoE config | @klin-amd | open | 2026-11-06 | 2026-12-16 |
| [#7320](https://github.com/ROCm/aiter/pull/7320) | [Triton/Gluon] Add conv2d_depthwise with a fused bias, activ... | @klin-amd | open | 2026-11-02 | 2026-12-16 |
| [#7281](https://github.com/ROCm/aiter/pull/7281) | [Triton/Gluon] Mask OOB e8m0 scales on the ragged-K path of ... | @Ragua1 | open | 2026-11-01 | 2026-12-16 |
| [#6124](https://github.com/ROCm/aiter/pull/6124) | [Triton/Gluon] [Bugfix] Guard SiLU backward on unsupported a... | @DaiXindi-AMD | open | 2026-10-03 | 2026-12-16 |
| [#8858](https://github.com/ROCm/aiter/pull/8858) | [Triton/Gluon] gfx1250 KDA decode updates | @omuhamma | draft | 2026-11-27 | 2026-12-16 |
| [#7836](https://github.com/ROCm/aiter/pull/7836) | [Triton/Gluon] [gfx1250] unified_attention: bound 2D gathere... | @ahmed-bsod | open | 2026-11-11 | 2026-12-16 |
| [#7360](https://github.com/ROCm/aiter/pull/7360) | [Triton/Gluon] [Perf] [KDA] Optimize the gfx950 FlashKDA pre... | @waqahmed-amd-fi | open | 2026-11-02 | 2026-12-16 |
| [#6814](https://github.com/ROCm/aiter/pull/6814) | [Triton/Gluon] : Benchmarks model config changes | @rahulbatra85 | open | 2026-10-22 | 2026-12-16 |
| [#7453](https://github.com/ROCm/aiter/pull/7453) | [CK] [MoE] Speed up the a16w16 CK 2-stage MoE: build without... | @waqahmed-amd-fi | draft | 2026-11-04 | 2026-12-16 |
| [#7845](https://github.com/ROCm/aiter/pull/7845) | [Triton/Gluon] [Config] Add gfx1201 grouped GEMM (gmm / ptgm... | @klin-amd | open | 2026-11-12 | 2026-12-16 |
| [#7734](https://github.com/ROCm/aiter/pull/7734) | [Triton/Gluon] [Config] Add gfx1201 gemm_a16w16_atomic confi... | @klin-amd | open | 2026-11-10 | 2026-12-16 |
| [#7597](https://github.com/ROCm/aiter/pull/7597) | [Triton/Gluon] [Config] Add gfx1201 sparse_mla_dsv4_train co... | @klin-amd | open | 2026-11-07 | 2026-12-16 |
| [#7533](https://github.com/ROCm/aiter/pull/7533) | [Triton/Gluon] [Hardware] Enable batched and fused FP4 GEMMs... | @Ragua1 | open | 2026-11-05 | 2026-12-16 |
| [#5975](https://github.com/ROCm/aiter/pull/5975) | [Triton/Gluon] [Bugfix] Decouple pure-Torch FP6 packers from... | @adenzhou1350 | open | 2026-09-30 | 2026-12-16 |
| [#4577](https://github.com/ROCm/aiter/pull/4577) | [FlyDSL] [Feature] Add the Kimi-K3 KDA per-channel decay gat... | @waqahmed-amd-fi | open | 2026-08-05 | 2026-12-16 |
| [#9464](https://github.com/ROCm/aiter/pull/9464) | [ASM] FusedGatherAttention 2/3: MHA v4 hd128 ARRIVAL_WAIT bu... | @nsakkine | draft | 2026-12-08 | 2026-12-16 |
| [#4535](https://github.com/ROCm/aiter/pull/4535) | [Bugfix][Kernel][Hardware][AMD] Add gfx1201 RDNA4 architectu... | @lowbob84 | open | 2026-08-03 | 2026-12-16 |
| [#9703](https://github.com/ROCm/aiter/pull/9703) | [CI] Carry run-ci approval across update branch | @gyohuangxin | draft | 2026-12-14 | 2026-12-16 |
| [#7840](https://github.com/ROCm/aiter/pull/7840) | fix: set _layout_ = "ms" on packed ctypes structs in mla_dec... | @anish-01 | open | 2026-11-11 | 2026-12-16 |
| [#7207](https://github.com/ROCm/aiter/pull/7207) | [Build] [Misc] Add create-pr skill for review-ready aiter PR... | @fsx950223 | open | 2026-10-30 | 2026-12-16 |
| [#7216](https://github.com/ROCm/aiter/pull/7216) | [Docs] Persist FlyDSL kernel caches across containers | @xytpai | open | 2026-10-30 | 2026-12-16 |
| [#8910](https://github.com/ROCm/aiter/pull/8910) | [FlyDSL] [Bugfix] pa_decode: order the first tile's V page-i... | @fsx950223 | open | 2026-11-30 | 2026-12-16 |
| [#6883](https://github.com/ROCm/aiter/pull/6883) | [Test] Stop test_kvcache from counting uninitialized cache b... | @KHassanQazi | open | 2026-10-23 | 2026-12-16 |
| [#4962](https://github.com/ROCm/aiter/pull/4962) | [CI] ci: add Kimi and MiniMax to ATOM DI matrix | @JiaoliangYu | draft | 2026-08-24 | 2026-12-15 |
| [#6268](https://github.com/ROCm/aiter/pull/6268) | [FlyDSL] [CI] [MoonEP] Balance MegaMoE v2 prefill with MoonE... | @JiaoliangYu | draft | 2026-10-08 | 2026-12-15 |
| [#9775](https://github.com/ROCm/aiter/pull/9775) | [Triton/Gluon] Add gfx950 gemm_a16w4 configs | @alexander-aurell-amd | draft | 2026-12-15 | 2026-12-15 |
| [#5592](https://github.com/ROCm/aiter/pull/5592) | [ASM] [HIP] [CI] [gfx942] Optimize long-context FMHA with sp... | @amd-yashagar | open | 2026-09-16 | 2026-12-15 |
| [#8936](https://github.com/ROCm/aiter/pull/8936) | [MoE] gfx942: enable end-to-end MXFP4 a16w4 MoE via FlyDSL | @samremes | draft | 2026-11-30 | 2026-12-15 |
| [#5148](https://github.com/ROCm/aiter/pull/5148) | [FlyDSL] Single-launch decode GEMM: in-kernel blockscale, ra... | @johannes-graner | draft | 2026-08-31 | 2026-12-15 |
| [#9754](https://github.com/ROCm/aiter/pull/9754) | [gfx1250] Add Kimi-K3.1 BF16 GEMM tuned configs (TP8 shapes) | @gbyu-amd | draft | 2026-12-15 | 2026-12-15 |
| [#7918](https://github.com/ROCm/aiter/pull/7918) | [FlyDSL] MoE stage 1: XCD remap over the valid rows only | @cpersson-amd | draft | 2026-11-13 | 2026-12-15 |
| [#9356](https://github.com/ROCm/aiter/pull/9356) | [CK] [FlyDSL] gfx950: tuned CK GEMM and MoE rows move to Fly... | @zhiding512 | draft | 2026-12-07 | 2026-12-15 |
| [#9751](https://github.com/ROCm/aiter/pull/9751) | [MLA] Add get_mla_decode_num_heads (port of #8181 to k3.1-45... | @gbyu-amd | draft | 2026-12-15 | 2026-12-15 |
| [#8329](https://github.com/ROCm/aiter/pull/8329) | [FlyDSL] [Perf] GDN fused prefill: parallel prep + serial st... | @eppaneamd | draft | 2026-11-20 | 2026-12-15 |
| [#6498](https://github.com/ROCm/aiter/pull/6498) | [Triton/Gluon] KDA: add the chunk_delta_attn backward pass | @Micky774 | open | 2026-10-13 | 2026-12-15 |
| [#5778](https://github.com/ROCm/aiter/pull/5778) | [OPUS] [JIT] Exp/mx32 plain | @yzhou103 | open | 2026-09-23 | 2026-12-15 |
| [#9734](https://github.com/ROCm/aiter/pull/9734) | Add Gluon EP Sort Routing Kernel for GFX1250 | @farlukas | draft | 2026-12-15 | 2026-12-15 |
| [#7243](https://github.com/ROCm/aiter/pull/7243) | [Build] Reuse preshuffle_on ck2stages modules for non-fp4 Mo... | @AndreasKaratzas | draft | 2026-10-31 | 2026-12-14 |
| [#5525](https://github.com/ROCm/aiter/pull/5525) | [FlyDSL] gfx950 FP8 paged DSA indexer score-plus-local-TopK | @samremes | draft | 2026-09-15 | 2026-12-14 |
| [#6375](https://github.com/ROCm/aiter/pull/6375) | [ASM] Rebuild gfx950 fp8 block-scale fused-MoE 64x128, 64x25... | @samremes | open | 2026-10-10 | 2026-12-14 |
| [#9393](https://github.com/ROCm/aiter/pull/9393) | [Tuning] Add a per-element acceptance rule for tuned GEMM ca... | @amd-bartgips | draft | 2026-12-07 | 2026-12-14 |
| [#9396](https://github.com/ROCm/aiter/pull/9396) | [FlyDSL] [CI] [Tune] Put the MX GEMM tuner on the shared sel... | @amd-bartgips | draft | 2026-12-07 | 2026-12-14 |
| [#9389](https://github.com/ROCm/aiter/pull/9389) | [Tuning] [CI] Put A16W16 GEMM tuning on the selection contra... | @amd-bartgips | draft | 2026-12-07 | 2026-12-14 |
| [#9609](https://github.com/ROCm/aiter/pull/9609) | [Triton/Gluon] [Draft] Improve model benchmarking tool cover... | @brunomazzottiamd | draft | 2026-12-11 | 2026-12-14 |
| [#8388](https://github.com/ROCm/aiter/pull/8388) | [FlyDSL] FP8 Block-Scale GEMM Optimization (MiMo) | @damien-lejeune | draft | 2026-11-20 | 2026-12-14 |
| [#9576](https://github.com/ROCm/aiter/pull/9576) | [MoE tuner] Replay captured routes and validate E2E winners ... | @ZhiweiYan-96 | draft | 2026-12-10 | 2026-12-14 |
| [#9588](https://github.com/ROCm/aiter/pull/9588) | [A16W16] Preserve strided inputs and padded output views in ... | @ZhiweiYan-96 | draft | 2026-12-11 | 2026-12-14 |
| [#7000](https://github.com/ROCm/aiter/pull/7000) | [HIP] [Perf] OPUS sparse MLA v4 prefill: warp-specialized fp... | @chushic | open | 2026-10-27 | 2026-12-14 |
| [#6904](https://github.com/ROCm/aiter/pull/6904) | [HIP] Add gfx1101 to allowed_archs in csrc/cpp_itfs/utils.py | @Ragua1 | open | 2026-10-24 | 2026-12-14 |
| [#8780](https://github.com/ROCm/aiter/pull/8780) | [Python] Use get_gfx_runtime() for the fp8_mqa_logits arch g... | @amd-ruitang3 | open | 2026-11-26 | 2026-12-14 |
| [#7248](https://github.com/ROCm/aiter/pull/7248) | [FlyDSL] [Perf] Avoid empty Tensor construction for omitted ... | @xytpai | open | 2026-10-31 | 2026-12-14 |
| [#9039](https://github.com/ROCm/aiter/pull/9039) | [CI] Add a ROCm hipCCL compile smoke test | @zufayu | draft | 2026-12-02 | 2026-12-14 |
| [#6753](https://github.com/ROCm/aiter/pull/6753) | [Triton/Gluon] [Config] [gfx950] unified_attention: num_stag... | @azaidy | open | 2026-10-21 | 2026-12-14 |
| [#6967](https://github.com/ROCm/aiter/pull/6967) | [Triton/Gluon] Add fused MoE routing kernel | @azaidy | open | 2026-10-26 | 2026-12-14 |
| [#9668](https://github.com/ROCm/aiter/pull/9668) | [Bugfix] sparse_mla_pp: 64-bit KV row addresses for pools ov... | @phambinhfin | draft | 2026-12-13 | 2026-12-13 |
| [#9664](https://github.com/ROCm/aiter/pull/9664) | [ROCm][Perf] Integrate iter-71-small-kernel-fusion-bundle in... | @mpashkovskii | draft | 2026-12-13 | 2026-12-13 |
| [#9084](https://github.com/ROCm/aiter/pull/9084) | [Triton/Gluon] [Kernel] Pack dual-orientation MXFP4 expert w... | @DaiXindi-AMD | draft | 2026-12-02 | 2026-12-13 |
| [#7090](https://github.com/ROCm/aiter/pull/7090) | [Triton/Gluon] Cache gfx1250 GEMM layout metadata on the hos... | @xytpai | open | 2026-10-28 | 2026-12-13 |
| [#7033](https://github.com/ROCm/aiter/pull/7033) | [Triton/Gluon] Fix GLM-5.3 FP8 GEMM batch consistency | @Qubitium | open | 2026-10-27 | 2026-12-13 |
| [#7031](https://github.com/ROCm/aiter/pull/7031) | [Triton/Gluon] [HIP] [OPUS] [GEMM] Keep GLM-5.3 BF16 project... | @Qubitium | open | 2026-10-27 | 2026-12-13 |
| [#6868](https://github.com/ROCm/aiter/pull/6868) | [Triton/Gluon] Support non-causal right sliding window in Tr... | @Abdennacer-Badaoui | open | 2026-10-23 | 2026-12-13 |
| [#6867](https://github.com/ROCm/aiter/pull/6867) | [Triton/Gluon] Allow a right window with causal sliding-wind... | @Abdennacer-Badaoui | open | 2026-10-23 | 2026-12-13 |
| [#6851](https://github.com/ROCm/aiter/pull/6851) | [Triton/Gluon] perf(triton): tune gfx950 one-kernel MHA back... | @sunxxuns | open | 2026-10-22 | 2026-12-13 |
| [#6475](https://github.com/ROCm/aiter/pull/6475) | [Triton/Gluon] [Bugfix] unified_attention: mask the V page t... | @aaab8b | open | 2026-10-13 | 2026-12-13 |
| [#7065](https://github.com/ROCm/aiter/pull/7065) | [Triton/Gluon] [MoE] One-launch decode sort that also zeroes... | @micah-wil | open | 2026-10-28 | 2026-12-13 |
| [#6816](https://github.com/ROCm/aiter/pull/6816) | [Triton/Gluon] [GFX1250] Add bench MOE EP with no-mega suppo... | @k50112113 | open | 2026-10-22 | 2026-12-13 |
| [#7614](https://github.com/ROCm/aiter/pull/7614) | [Triton/Gluon] [Config] [Perf] Tune gfx950 FP8 blockscale se... | @XinyuJiangCMU | open | 2026-11-07 | 2026-12-13 |
| [#6848](https://github.com/ROCm/aiter/pull/6848) | [Triton/Gluon] feat(triton): add M-FALCON candidate attentio... | @sunxxuns | open | 2026-10-22 | 2026-12-13 |
| [#7965](https://github.com/ROCm/aiter/pull/7965) | [Triton/Gluon] gfx942 a16w4: tuned prefill launch configs (b... | @ishara0925 | open | 2026-11-14 | 2026-12-13 |
| [#7964](https://github.com/ROCm/aiter/pull/7964) | [Triton/Gluon] gfx942 a16w4: fp16 B operand with the e8m0 sc... | @ishara0925 | open | 2026-11-14 | 2026-12-13 |
| [#7902](https://github.com/ROCm/aiter/pull/7902) | [Triton/Gluon] Tune gfx1250 Gluon A4W4 MoE prefill GEMM1 BLO... | @Liang-jianhao97 | open | 2026-11-13 | 2026-12-13 |
| [#7632](https://github.com/ROCm/aiter/pull/7632) | [Triton/Gluon] [Bugfix] gfx1250 a4w4 MoE decode: store the o... | @hubertlu-tw | open | 2026-11-08 | 2026-12-13 |
| [#7975](https://github.com/ROCm/aiter/pull/7975) | [Triton/Gluon] Feat/gfx1250 replayssm kda verify | @Liang-jianhao97 | open | 2026-11-15 | 2026-12-13 |
| [#7107](https://github.com/ROCm/aiter/pull/7107) | [Triton/Gluon] [gfx1250] Fused GDN speculative-verify step o... | @ahmed-bsod | open | 2026-10-28 | 2026-12-13 |
| [#6905](https://github.com/ROCm/aiter/pull/6905) | [Triton/Gluon] [gfx1250] Fused GDN decode for Qwen3.5/3.8 on... | @ahmed-bsod | open | 2026-10-24 | 2026-12-13 |
| [#7603](https://github.com/ROCm/aiter/pull/7603) | [Triton/Gluon] Add more support to mxfp8 attention | @lburzawa | open | 2026-11-07 | 2026-12-13 |
| [#6241](https://github.com/ROCm/aiter/pull/6241) | [Triton/Gluon] Add improved fused kv cache kernel for DSR1 | @azaidy | open | 2026-10-08 | 2026-12-13 |
| [#6081](https://github.com/ROCm/aiter/pull/6081) | [Triton/Gluon] Fix: gfx1250 unified attention faults and NaN... | @mqhc2020 | open | 2026-10-02 | 2026-12-13 |
| [#5010](https://github.com/ROCm/aiter/pull/5010) | [Triton/Gluon] Support caller-defined padding cache slot in ... | @tanth47 | open | 2026-08-26 | 2026-12-13 |
| [#6043](https://github.com/ROCm/aiter/pull/6043) | [Triton/Gluon] Tune bf16 a16w16 GEMM for Qwen3.5-397B on gfx... | @mqhc2020 | open | 2026-10-01 | 2026-12-13 |
| [#6372](https://github.com/ROCm/aiter/pull/6372) | [Triton/Gluon] Add gfx1201 Triton support for per-channel FP... | @jyohukuchan | open | 2026-10-10 | 2026-12-13 |
| [#8512](https://github.com/ROCm/aiter/pull/8512) | [FlyDSL] Count tile2_pad in the stage-1 XCD remap grid | @peymanr | open | 2026-11-23 | 2026-12-13 |
| [#8475](https://github.com/ROCm/aiter/pull/8475) | [Fix] skinny_gemm: make strided input contiguous before skin... | @peymanr | open | 2026-11-23 | 2026-12-13 |
| [#8059](https://github.com/ROCm/aiter/pull/8059) | [HIP] [Fix] Keep mha_bwd's deterministic split clamp compili... | @Ruturaj4 | open | 2026-11-16 | 2026-12-13 |
| [#7001](https://github.com/ROCm/aiter/pull/7001) | [FlyDSL] [Perf] MegaMoE: faster compact Stage1 producer and ... | @chushic | open | 2026-10-27 | 2026-12-13 |
| [#7261](https://github.com/ROCm/aiter/pull/7261) | [FlyDSL] [Perf] Cache immutable grouped MoE integer config p... | @xytpai | open | 2026-11-01 | 2026-12-13 |
| [#9308](https://github.com/ROCm/aiter/pull/9308) | [ROCm][Perf] Integrate iter-09-prefill-full-attn into the pl... | @mpashkovskii | draft | 2026-12-05 | 2026-12-12 |
| [#9638](https://github.com/ROCm/aiter/pull/9638) | [ROCm][Perf] Integrate iter-62-verify-gemm-hip-m66-192-step-... | @mpashkovskii | draft | 2026-12-12 | 2026-12-12 |
| [#8071](https://github.com/ROCm/aiter/pull/8071) | [Triton/Gluon] [gfx1250] Sparse MLA with a 640 B FP8 KV reco... | @omuhamma | draft | 2026-11-17 | 2026-12-12 |
| [#9634](https://github.com/ROCm/aiter/pull/9634) | [ROCm][Perf] Integrate iter-60-hd512-verify-hip-combine-kasv... | @mpashkovskii | draft | 2026-12-12 | 2026-12-12 |
| [#8624](https://github.com/ROCm/aiter/pull/8624) | [FlyDSL] [Bugfix] [gfx950] Fix LDS races in the A16W16 GEMM ... | @thechenli | open | 2026-11-25 | 2026-12-12 |
| [#8666](https://github.com/ROCm/aiter/pull/8666) | [HIP] fmha_v3_bwd: accept rng_state=None without dropout | @JohnNikolay84 | open | 2026-11-25 | 2026-12-12 |
| [#9626](https://github.com/ROCm/aiter/pull/9626) | [ROCm][Perf] Integrate iter-53-sliding-hd256-prefill-attn in... | @mpashkovskii | draft | 2026-12-11 | 2026-12-11 |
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
| [#9517](https://github.com/ROCm/aiter/pull/9517) | [HIP] [MLA] Metadata v1.2: plan whole-row batches in one par... | @whx-sjtu | draft | 2026-12-09 | 2026-12-09 |
| [#9515](https://github.com/ROCm/aiter/pull/9515) | [Triton] fused_qk_cat_and_cache_mla: q_nope_prestored for No... | @whx-sjtu | draft | 2026-12-09 | 2026-12-09 |
| [#9342](https://github.com/ROCm/aiter/pull/9342) | [Docs] aiter-config-shape skill: check candidate OPUS kernel... | @demonsan | draft | 2026-12-07 | 2026-12-09 |
| [#7063](https://github.com/ROCm/aiter/pull/7063) | [FlyDSL] [Feature] Precompile MoE deployments (EP and TP), d... | @zhiding512 | open | 2026-10-28 | 2026-12-09 |
| [#7196](https://github.com/ROCm/aiter/pull/7196) | [FlyDSL] MegaMoEV2: opt-in Stage2 + combine over SDMA with a... | @yangyuhuiling | open | 2026-10-30 | 2026-12-09 |
| [#7264](https://github.com/ROCm/aiter/pull/7264) | [FlyDSL] [JIT] optimize mega moe tp for small token | @binding7012 | open | 2026-11-01 | 2026-12-09 |
| [#8358](https://github.com/ROCm/aiter/pull/8358) | [FlyDSL] MegaMoE small-M: DeepSeek-V4.1-Flash, any experts p... | @zovonoir | open | 2026-11-20 | 2026-12-09 |
| [#8360](https://github.com/ROCm/aiter/pull/8360) | [FlyDSL] [Perf] MegaMoE small-M: pipelined GEMM2, lower per-... | @zovonoir | open | 2026-11-20 | 2026-12-09 |
| [#8422](https://github.com/ROCm/aiter/pull/8422) | [FlyDSL] fp8_mqa_logits: caller-owned output | @reger-men | open | 2026-11-21 | 2026-12-09 |
| [#7188](https://github.com/ROCm/aiter/pull/7188) | Tune gfx1250 A4W4 MoE prefill TDM GEMM, retune E96 and add E... | @yanguahe | draft | 2026-10-30 | 2026-12-09 |
| [#5454](https://github.com/ROCm/aiter/pull/5454) | [Perf][gfx1250] Add combined benchmark driver | @JiaoliangYu | draft | 2026-09-11 | 2026-12-08 |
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
| [#9056](https://github.com/ROCm/aiter/pull/9056) | [ROCm][Perf] Global hd512 decode attention on gfx942: XCD-aw... | @mpashkovskii | draft | 2026-12-02 | 2026-12-02 |
| [#9053](https://github.com/ROCm/aiter/pull/9053) | [FlyDSL] [gfx1250] 1x32 full-M: 3-rank K split; MiniMax-M3 D... | @XiaobingSuper | draft | 2026-12-02 | 2026-12-02 |
| [#8462](https://github.com/ROCm/aiter/pull/8462) | [FlyDSL] [Perf] gfx1250 NVFP4 sparse decode: plan-free launc... | @XiaobingSuper | draft | 2026-11-23 | 2026-12-02 |
| [#8592](https://github.com/ROCm/aiter/pull/8592) | [HIP] [JIT] [Perf] MiniMax-M3.1 TP1: add+RMSNorm with MXFP8/... | @Jasen2201 | draft | 2026-11-24 | 2026-12-02 |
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
| [#8415](https://github.com/ROCm/aiter/pull/8415) | [HIP] Fix pa_v1 workspace region offsets for MTP | @fsx950223 | draft | 2026-11-21 | 2026-11-25 |
| [#6623](https://github.com/ROCm/aiter/pull/6623) | [Config][GEMM][gfx950] Qwen3.8-27B ViT BF16 GEMM shapes (tun... | @vorapolsiloai | draft | 2026-10-16 | 2026-11-24 |
| [#7117](https://github.com/ROCm/aiter/pull/7117) | [Triton/Gluon] [Config] a4w4: dispatch triton_preshuffle tun... | @vorapolsiloai | draft | 2026-10-28 | 2026-11-24 |
| [#8191](https://github.com/ROCm/aiter/pull/8191) | [Config] [Perf] MiniMax-M3.1 TP2 MXFP8 GEMM: qkv_proj rows a... | @vorapolsiloai | draft | 2026-11-18 | 2026-11-24 |
| [#8192](https://github.com/ROCm/aiter/pull/8192) | [Config] [Perf] MiniMax-M3.1 TP2 MXFP4 MoE (E=128): use the ... | @vorapolsiloai | draft | 2026-11-18 | 2026-11-24 |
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
| [#10549](https://github.com/ROCm/aiter/pull/10549) | [CI] [Bugfix] Keep the test step summary under GitHub's 1 Mi... | @vorapolsiloai | merged | 2027-01-01 | 2027-01-02 |
| [#8959](https://github.com/ROCm/aiter/pull/8959) | [ASM] [Feature] MHA v4: low-rank pooled value tilt on the gf... | @nsakkine | merged | 2026-11-30 | 2027-01-02 |
| [#9994](https://github.com/ROCm/aiter/pull/9994) | [HIP] gemm_a16w16: write out at its row stride (out may be a... | @whx-sjtu | merged | 2026-12-20 | 2027-01-02 |
| [#10479](https://github.com/ROCm/aiter/pull/10479) | [HIP] [ASM] [Bugfix] Fix an SGPR race and flush LDS before r... | @kaiyang-1 | merged | 2026-12-30 | 2027-01-01 |
| [#10133](https://github.com/ROCm/aiter/pull/10133) | [FlyDSL] [Perf] gemm_a8w8_blockscale: read padded FP8 weight... | @kevinwang-gfx9 | merged | 2026-12-23 | 2027-01-01 |
| [#10358](https://github.com/ROCm/aiter/pull/10358) | [HIP] chunk_gated_delta_rule_fwd_h: Repeatability test at 48... | @yueliu14 | merged | 2026-12-28 | 2026-12-31 |
| [#9619](https://github.com/ROCm/aiter/pull/9619) | [FlyDSL] [Fix] gfx1250 NVFP4 index kernels: ROCDL attributes... | @nsusanto | merged | 2026-12-11 | 2026-12-31 |
| [#10441](https://github.com/ROCm/aiter/pull/10441) | [CI] chore(deps): bump peter-evans/create-pull-request from ... | @dependabot[bot] | merged | 2026-12-29 | 2026-12-31 |
| [#10436](https://github.com/ROCm/aiter/pull/10436) | [Triton/Gluon] [Bugfix] sparse_mla_dsv4_train: fp32 dots in ... | @vgokhale | merged | 2026-12-29 | 2026-12-31 |
| [#7071](https://github.com/ROCm/aiter/pull/7071) | [Triton/Gluon] [Config] Add gfx1150 fused_sigmoid_mul config | @klin-amd | merged | 2026-10-28 | 2026-12-31 |
| [#8845](https://github.com/ROCm/aiter/pull/8845) | [Triton/Gluon] [Config] Add gfx1100 batched_gemm_a8w8 prequa... | @klin-amd | merged | 2026-11-27 | 2026-12-31 |
| [#7738](https://github.com/ROCm/aiter/pull/7738) | [Triton/Gluon] [Config] Add gfx1151 extend_attention config | @klin-amd | merged | 2026-11-10 | 2026-12-31 |
| [#8788](https://github.com/ROCm/aiter/pull/8788) | [Triton/Gluon] [Config] Add gfx1100 gemm_a16w16_gated DEFAUL... | @klin-amd | merged | 2026-11-27 | 2026-12-31 |
| [#8828](https://github.com/ROCm/aiter/pull/8828) | [Triton/Gluon] [Config] Add gfx1100 fused_sigmoid_mul DEFAUL... | @klin-amd | merged | 2026-11-27 | 2026-12-31 |
| [#8935](https://github.com/ROCm/aiter/pull/8935) | [Triton/Gluon] [Config] Add gfx1100 gemm_a16w16_atomic confi... | @klin-amd | merged | 2026-11-30 | 2026-12-31 |
| [#8924](https://github.com/ROCm/aiter/pull/8924) | [Triton/Gluon] fused_indexed_gated_residual: make column blo... | @Shan2L | merged | 2026-11-30 | 2026-12-31 |
| [#8872](https://github.com/ROCm/aiter/pull/8872) | [Triton/Gluon] [Config] Add gfx1100 mla_decode_rope DEFAULT.... | @klin-amd | merged | 2026-11-27 | 2026-12-31 |
| [#7763](https://github.com/ROCm/aiter/pull/7763) | [Triton/Gluon] [Config] Add gfx1151 mla_decode_rope config | @klin-amd | merged | 2026-11-10 | 2026-12-31 |
| [#7978](https://github.com/ROCm/aiter/pull/7978) | [Triton/Gluon] [Config] Add gfx1150 gemm_a16w16_persistent c... | @klin-amd | merged | 2026-11-15 | 2026-12-31 |
| [#7703](https://github.com/ROCm/aiter/pull/7703) | [Triton/Gluon] [Config] Add gfx1151 gemm_a16w16_persistent c... | @klin-amd | merged | 2026-11-10 | 2026-12-31 |
| [#10478](https://github.com/ROCm/aiter/pull/10478) | [Triton/Gluon] [Config] [Perf] Tune gemm_a16w16_gated for MI... | @klin-amd | merged | 2026-12-30 | 2026-12-31 |
| [#10418](https://github.com/ROCm/aiter/pull/10418) | [Triton/Gluon] MHA v4 Sol-Attn: pin the pooled means' layout... | @ksikiric | merged | 2026-12-29 | 2026-12-31 |
| [#10301](https://github.com/ROCm/aiter/pull/10301) | [Triton/Gluon] [Bugfix] Do not specialize the QSA scorers on... | @vorapolsiloai | merged | 2026-12-26 | 2026-12-31 |
| [#7830](https://github.com/ROCm/aiter/pull/7830) | [Triton/Gluon] Enable unshuffled MXFP4 GEMM on gfx1201 | @klin-amd | merged | 2026-11-11 | 2026-12-31 |
| [#10497](https://github.com/ROCm/aiter/pull/10497) | [Config] [Muse Spark] Add gfx950 tuned GEMM and EP4 FMoE row... | @yhl-amd | merged | 2026-12-30 | 2026-12-31 |
| [#10488](https://github.com/ROCm/aiter/pull/10488) | [CI] a8w8 gemm aot prebuild | @solinzby1 | merged | 2026-12-30 | 2026-12-31 |
| [#10425](https://github.com/ROCm/aiter/pull/10425) | [Config] [gfx1250] DSv4.1-Flash grouped MoE: reuse E24 tiles... | @JiaoliangYu | merged | 2026-12-29 | 2026-12-31 |
| [#10502](https://github.com/ROCm/aiter/pull/10502) | [CI] Skip wheel cache restore and save for the main gfx950 s... | @gyohuangxin | merged | 2026-12-31 | 2026-12-31 |
| [#10405](https://github.com/ROCm/aiter/pull/10405) | [Config] [Perf] gfx950: DeepSeek-V4 attention wqkv_a FP8 blo... | @zhaoan12-prc | merged | 2026-12-29 | 2026-12-31 |
| [#10206](https://github.com/ROCm/aiter/pull/10206) | [ASM] [Perf] Add batched_gemm_bf16_small_m: gfx942 grouped B... | @kevinwang-gfx9 | merged | 2026-12-24 | 2026-12-31 |
| [#10368](https://github.com/ROCm/aiter/pull/10368) | [CK] [JIT] [CI] [Bugfix] Generate CK kernels for all GPU_ARC... | @zhaoyuWORK-777 | merged | 2026-12-28 | 2026-12-31 |
| [#9336](https://github.com/ROCm/aiter/pull/9336) | [FlyDSL] [MoE] [Bugfix] Run SiLU a16w4 fused_moe on the FlyD... | @xiaohong42 | merged | 2026-12-06 | 2026-12-31 |
| [#9756](https://github.com/ROCm/aiter/pull/9756) | [HIP] [Feature] Add the model-sensitive (T5) RMSNorm roundin... | @stefankoncarevic | merged | 2026-12-15 | 2026-12-30 |
| [#9391](https://github.com/ROCm/aiter/pull/9391) | [FlyDSL] [Bugfix] Fix a hang in the exact one-shot all-reduc... | @vpietila-amd | merged | 2026-12-07 | 2026-12-30 |
| [#10433](https://github.com/ROCm/aiter/pull/10433) | [Triton/Gluon] GDN decode tests: check the FP8 scales agains... | @eppaneamd | merged | 2026-12-29 | 2026-12-30 |
| [#10432](https://github.com/ROCm/aiter/pull/10432) | [Triton/Gluon] [Bugfix] Respect independent gradient strides... | @slippedJim | merged | 2026-12-29 | 2026-12-30 |
| [#10294](https://github.com/ROCm/aiter/pull/10294) | [Triton/Gluon] [Perf] Avoid clearing the dense Dao-AI FA2 ou... | @klin-amd | merged | 2026-12-25 | 2026-12-30 |
| [#10069](https://github.com/ROCm/aiter/pull/10069) | [Triton/Gluon] Fuse QKV GEMM, RoPE and FP8 KV-cache write | @samutamm | merged | 2026-12-21 | 2026-12-30 |
| [#8120](https://github.com/ROCm/aiter/pull/8120) | [Triton/Gluon] [Perf] GDN prefill: Do not specialize kernels... | @eppaneamd | merged | 2026-11-17 | 2026-12-30 |
| [#10389](https://github.com/ROCm/aiter/pull/10389) | [FlyDSL] [gfx1250] [MoE] [Feature] Read and write IOD-placed... | @JiaoliangYu | merged | 2026-12-28 | 2026-12-30 |
| [#10365](https://github.com/ROCm/aiter/pull/10365) | [HIP] Fix H64 single-tile decode correctness and optimize MF... | @yzhou103 | merged | 2026-12-28 | 2026-12-30 |
| [#9842](https://github.com/ROCm/aiter/pull/9842) | [HIP] mxfp4_moe_sort: gfx950 112-byte scale rows always take... | @whx-sjtu | merged | 2026-12-17 | 2026-12-30 |
| [#9776](https://github.com/ROCm/aiter/pull/9776) | [CK] [MoE] [Bugfix] FP8 block-scale split-K stage 1: sum the... | @eppaneamd | merged | 2026-12-15 | 2026-12-30 |
| [#3257](https://github.com/ROCm/aiter/pull/3257) | [Bugfix][Triton][Hardware][MI300X] fp8_mqa_logits: shrink BL... | @jin-amd | merged | 2026-05-18 | 2026-12-30 |
| [#5072](https://github.com/ROCm/aiter/pull/5072) | [CK] Add GLM-5.2 (TP4) a8w8 blockscale GEMM tunings for gfx9... | @jin-amd | merged | 2026-08-28 | 2026-12-30 |
| [#4963](https://github.com/ROCm/aiter/pull/4963) | [FlyDSL] gfx942 fp8_mqa_logits: let _auto_variant choose row... | @jin-amd | merged | 2026-08-24 | 2026-12-30 |
| [#5979](https://github.com/ROCm/aiter/pull/5979) | [CK] [Bugfix] Keep two K tiles per split in blockscale MoE s... | @jin-amd | merged | 2026-09-30 | 2026-12-30 |
| [#5721](https://github.com/ROCm/aiter/pull/5721) | [Triton/Gluon] [gfx942] Enable sparse_mla_fwd on gfx942 | @jin-amd | merged | 2026-09-21 | 2026-12-30 |
| [#5953](https://github.com/ROCm/aiter/pull/5953) | [Config] config: GLM-5.3-Flash fused shared MoE rows for gfx... | @jin-amd | merged | 2026-09-29 | 2026-12-30 |
| [#5500](https://github.com/ROCm/aiter/pull/5500) | [Config] configs: GLM-5.3-Flash a8w8 blockscale fused-MoE co... | @jin-amd | merged | 2026-09-14 | 2026-12-30 |
| [#6199](https://github.com/ROCm/aiter/pull/6199) | [Triton/Gluon] [gfx942] Support fp8 KV caches and fp8 dots i... | @jin-amd | merged | 2026-10-07 | 2026-12-30 |
| [#10485](https://github.com/ROCm/aiter/pull/10485) | [CI] Deduplicate pip caches for Aiter wheel builds | @gyohuangxin | merged | 2026-12-30 | 2026-12-30 |
| [#9928](https://github.com/ROCm/aiter/pull/9928) | [FlyDSL] [Perf] Enable gfx1250 512-thread dual-WG/CU radix t... | @JiaoliangYu | merged | 2026-12-18 | 2026-12-30 |
| [#10113](https://github.com/ROCm/aiter/pull/10113) | [Triton/Gluon] [Perf] Faster LM head GEMM for Qwen3.8-Flash-... | @ZLkanyo009 | merged | 2026-12-22 | 2026-12-30 |
| [#10470](https://github.com/ROCm/aiter/pull/10470) | [CI] Give each wheel build its own sccache Unix socket | @gyohuangxin | merged | 2026-12-30 | 2026-12-30 |
| [#10468](https://github.com/ROCm/aiter/pull/10468) | [CI] Skip saving the pip cache on pull requests | @gyohuangxin | merged | 2026-12-30 | 2026-12-30 |
| [#10242](https://github.com/ROCm/aiter/pull/10242) | [ASM] [Bugfix] Bound the D and DQ reads in gfx942 fmoe a16 v... | @jgong5 | merged | 2026-12-25 | 2026-12-30 |
| [#10391](https://github.com/ROCm/aiter/pull/10391) | [moev2] PR 8: port the remaining gaps: gfx1201, per_1x32 rem... | @qli88 | merged | 2026-12-28 | 2026-12-30 |
| [#10413](https://github.com/ROCm/aiter/pull/10413) | [ASM] [Bugfix] Fix gfx942 FMHA v3 backward batch offsets and... | @slippedJim | merged | 2026-12-29 | 2026-12-30 |
| [#10462](https://github.com/ROCm/aiter/pull/10462) | [CI] Fall back to hipcc when PR wheels cannot restore sccach... | @gyohuangxin | merged | 2026-12-30 | 2026-12-30 |
| [#10429](https://github.com/ROCm/aiter/pull/10429) | [FlyDSL] [Perf] Tune gfx1250 MX32 GEMM buffer selection and ... | @yadaish | merged | 2026-12-29 | 2026-12-30 |
| [#10455](https://github.com/ROCm/aiter/pull/10455) | [CI] Preserve run-ci when Update branch shifts hunk offsets | @gyohuangxin | merged | 2026-12-30 | 2026-12-30 |
| [#10269](https://github.com/ROCm/aiter/pull/10269) | [Triton/Gluon] [Hardware] Enable unshuffled gemm_a16wfp4 on ... | @klin-amd | merged | 2026-12-25 | 2026-12-30 |
| [#10404](https://github.com/ROCm/aiter/pull/10404) | [CI] [JIT] Restore HIP sccache and add a gfx950 main wheel m... | @gyohuangxin | merged | 2026-12-29 | 2026-12-30 |
| [#10194](https://github.com/ROCm/aiter/pull/10194) | [Triton/Gluon] QSA sparse paged GQA: gfx950 Gluon kernel | @mengfei-jiang | merged | 2026-12-24 | 2026-12-30 |
| [#9879](https://github.com/ROCm/aiter/pull/9879) | [Triton/Gluon] [Config] [Perf] Tune gfx950 unified attention... | @samutamm | merged | 2026-12-17 | 2026-12-30 |
| [#9127](https://github.com/ROCm/aiter/pull/9127) | [Triton/Gluon] Optimize gfx1250 MXFP8 MHA | @leonling-ll | merged | 2026-12-03 | 2026-12-30 |
| [#10220](https://github.com/ROCm/aiter/pull/10220) | [FlyDSL] [Bugfix] Keep one JIT kernel per GPU | @amd-yashagar | merged | 2026-12-24 | 2026-12-29 |
| [#10202](https://github.com/ROCm/aiter/pull/10202) | [FlyDSL] fix(moe): refuse block_size_M in deterministic mode... | @amd-yashagar | merged | 2026-12-24 | 2026-12-29 |

## atom (Active Development)
Repo: `ROCm/ATOM` | Last collected: 2027-01-02T14:55:31Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#5123](https://github.com/ROCm/ATOM/pull/5123) | perf(h2d): scatter packed metadata straight from the host ar... | @zhuyuhua-v | open | 2027-01-02 | 2027-01-02 |
| [#4822](https://github.com/ROCm/ATOM/pull/4822) | fix(pd): a producer reads a request's slot only after its pr... | @MengqingCao | open | 2026-12-25 | 2027-01-02 |
| [#5047](https://github.com/ROCm/ATOM/pull/5047) | feat(metrics): export host KV offload cache usage gauges fro... | @yhl-amd | open | 2026-12-31 | 2027-01-02 |
| [#4930](https://github.com/ROCm/ATOM/pull/4930) | Mooncake Store: store KV when HBM is about to evict it (ATOM... | @yitingw1 | open | 2026-12-29 | 2027-01-02 |
| [#5108](https://github.com/ROCm/ATOM/pull/5108) | feat(mesh): a vLLM request with a cache_salt or prompt logpr... | @wanzhenchn | open | 2027-01-02 | 2027-01-02 |
| [#5088](https://github.com/ROCm/ATOM/pull/5088) | feat(pd): hand over a prompt from its last pass on (ATOM_PD_... | @zhuyuhua-v | open | 2027-01-01 | 2027-01-02 |
| [#5130](https://github.com/ROCm/ATOM/pull/5130) | feat(eplb): node_swap, a policy that swaps experts inside ea... | @zhuyuhua-v | open | 2027-01-02 | 2027-01-02 |
| [#5100](https://github.com/ROCm/ATOM/pull/5100) | feat(pd): prefill stages can take turns writing into a decod... | @zhuyuhua-v | open | 2027-01-01 | 2027-01-02 |
| [#5117](https://github.com/ROCm/ATOM/pull/5117) | fix(engine): stop every engine when one that the others depe... | @MengqingCao | open | 2027-01-02 | 2027-01-02 |
| [#5056](https://github.com/ROCm/ATOM/pull/5056) | fix(offload): send no KV save while a request's state load i... | @zhuyuhua-v | open | 2026-12-31 | 2027-01-02 |
| [#5113](https://github.com/ROCm/ATOM/pull/5113) | images: a thin image keeps one pixel on its short side with ... | @Jasen2201 | open | 2027-01-02 | 2027-01-02 |
| [#5043](https://github.com/ROCm/ATOM/pull/5043) | [Muse Spark] TP4/EP4 gfx950 lossless sampling, FlyDSL decode... | @yhl-amd | open | 2026-12-30 | 2027-01-02 |
| [#5107](https://github.com/ROCm/ATOM/pull/5107) | feat(mesh): --kv-storage-source declares a Mooncake Store vL... | @wanzhenchn | open | 2027-01-02 | 2027-01-02 |
| [#5061](https://github.com/ROCm/ATOM/pull/5061) | fix(kv_transfer): a mid-forward load waits for a slower TP r... | @zhuyuhua-v | open | 2026-12-31 | 2027-01-02 |
| [#4812](https://github.com/ROCm/ATOM/pull/4812) | feat(engine): send a finished step's stream outputs before f... | @MengqingCao | open | 2026-12-25 | 2027-01-02 |
| [#4823](https://github.com/ROCm/ATOM/pull/4823) | fix(offload): every hand-off prefill chunk stops at its boun... | @MengqingCao | open | 2026-12-25 | 2027-01-02 |
| [#4973](https://github.com/ROCm/ATOM/pull/4973) | Metrics: P/D send phases and engine GC pauses | @Jasen2201 | open | 2026-12-29 | 2027-01-02 |
| [#5089](https://github.com/ROCm/ATOM/pull/5089) | feat(scheduler): cap the contexts a prefill step holds toget... | @zhuyuhua-v | open | 2027-01-01 | 2027-01-02 |
| [#5028](https://github.com/ROCm/ATOM/pull/5028) | fix(pd): answer a request that lost its KV with an error, no... | @Jasen2201 | open | 2026-12-30 | 2027-01-02 |
| [#5112](https://github.com/ROCm/ATOM/pull/5112) | feat(pp): size a pass by the prefill at hand (ATOM_PP_ADAPTI... | @zhuyuhua-v | open | 2027-01-02 | 2027-01-02 |
| [#5039](https://github.com/ROCm/ATOM/pull/5039) | scheduler: shortest-first admission on a P/D prefill server | @Jasen2201 | open | 2026-12-30 | 2027-01-02 |
| [#5111](https://github.com/ROCm/ATOM/pull/5111) | feat(pp): bound how many forwards a stage launches ahead (AT... | @zhuyuhua-v | open | 2027-01-02 | 2027-01-02 |
| [#4993](https://github.com/ROCm/ATOM/pull/4993) | Engine tracepoints: P/D, PP and offload notes an external pr... | @Jasen2201 | open | 2026-12-30 | 2027-01-02 |
| [#5122](https://github.com/ROCm/ATOM/pull/5122) | feat(scheduler): order waiting prompts past the CPU tier's h... | @zhuyuhua-v | open | 2027-01-02 | 2027-01-02 |
| [#5116](https://github.com/ROCm/ATOM/pull/5116) | feat(logging): write the console log on a thread of its own ... | @zhuyuhua-v | open | 2027-01-02 | 2027-01-02 |
| [#5019](https://github.com/ROCm/ATOM/pull/5019) | feat(moriio): over the fabric, push only the blocks past the... | @Jasen2201 | open | 2026-12-30 | 2027-01-02 |
| [#4966](https://github.com/ROCm/ATOM/pull/4966) | fix(pd): give back a prefill's source with pipeline stages a... | @Jasen2201 | open | 2026-12-29 | 2027-01-02 |
| [#4285](https://github.com/ROCm/ATOM/pull/4285) | feat(mesh): vLLM Mooncake P/D over gRPC | @whx-sjtu | open | 2026-12-07 | 2027-01-02 |
| [#5126](https://github.com/ROCm/ATOM/pull/5126) | feat(memory): cap torch's cache on an eager server too (ATOM... | @zhuyuhua-v | open | 2027-01-02 | 2027-01-02 |
| [#5127](https://github.com/ROCm/ATOM/pull/5127) | perf(spec): a launch stores a step's outputs in host memory,... | @zhuyuhua-v | open | 2027-01-02 | 2027-01-02 |
| [#5125](https://github.com/ROCm/ATOM/pull/5125) | perf(spec): a head's verify writes the next token ids itself... | @zhuyuhua-v | open | 2027-01-02 | 2027-01-02 |
| [#5057](https://github.com/ROCm/ATOM/pull/5057) | feat(utils): warn at start about AITER JIT modules older tha... | @whx-sjtu | open | 2026-12-31 | 2027-01-02 |
| [#3725](https://github.com/ROCm/ATOM/pull/3725) | fix(pd): raise the RLIMIT_MEMLOCK soft limit where memory is... | @Jasen2201 | open | 2026-11-23 | 2027-01-02 |
| [#5128](https://github.com/ROCm/ATOM/pull/5128) | feat(pd): move the released Kimi-K3.1 DSpark draft's window ... | @zhuyuhua-v | open | 2027-01-02 | 2027-01-02 |
| [#3860](https://github.com/ROCm/ATOM/pull/3860) | feat(mesh): charge ext-proc single-worker streaming prefill | @MengqingCao | open | 2026-11-25 | 2027-01-02 |
| [#5129](https://github.com/ROCm/ATOM/pull/5129) | feat(pp): the IPC stage boundary for Kimi-K3 at PP4 and PP8 ... | @zhuyuhua-v | open | 2027-01-02 | 2027-01-02 |
| [#4760](https://github.com/ROCm/ATOM/pull/4760) | [PD] pd_admission num_receives_ahead: a full decode pulls th... | @ganyi1996ppo | open | 2026-12-23 | 2027-01-02 |
| [#5118](https://github.com/ROCm/ATOM/pull/5118) | feat(pd): opt-in push of a send process's P/D releases to th... | @MengqingCao | open | 2027-01-02 | 2027-01-02 |
| [#5124](https://github.com/ROCm/ATOM/pull/5124) | perf(indexer): build a DCP prefill's FP4 gather plan when a ... | @zhuyuhua-v | open | 2027-01-02 | 2027-01-02 |
| [#5106](https://github.com/ROCm/ATOM/pull/5106) | feat(mesh): agentic counts what a worker's engine will load ... | @wanzhenchn | open | 2027-01-02 | 2027-01-02 |
| [#4954](https://github.com/ROCm/ATOM/pull/4954) | [Mooncake Store] Quarantine a buffer whose transfer is not k... | @Jasen2201 | open | 2026-12-29 | 2027-01-02 |
| [#5121](https://github.com/ROCm/ATOM/pull/5121) | feat(mesh): --session-affinity-mode soft lets cache_aware mo... | @MengqingCao | open | 2027-01-02 | 2027-01-02 |
| [#5115](https://github.com/ROCm/ATOM/pull/5115) | feat(pp): the last stage launches ahead with a drafter that ... | @zhuyuhua-v | open | 2027-01-02 | 2027-01-02 |
| [#5075](https://github.com/ROCm/ATOM/pull/5075) | scheduler: waiting requests reserve their place in a shared ... | @Jasen2201 | open | 2026-12-31 | 2027-01-02 |
| [#5120](https://github.com/ROCm/ATOM/pull/5120) | feat(mesh): session affinity teaches the wrapped policy its ... | @MengqingCao | open | 2027-01-02 | 2027-01-02 |
| [#5119](https://github.com/ROCm/ATOM/pull/5119) | feat(mesh): mesh_session_affinity_total{result,scope} counts... | @MengqingCao | open | 2027-01-02 | 2027-01-02 |
| [#5054](https://github.com/ROCm/ATOM/pull/5054) | feat(block_manager): a smallest gap for demand state checkpo... | @zhuyuhua-v | open | 2026-12-31 | 2027-01-02 |
| [#4848](https://github.com/ROCm/ATOM/pull/4848) | [rl] DeepSeek-V4.1: LoRA adapters on the attention and the s... | @xysheng-AMD | open | 2026-12-26 | 2027-01-02 |
| [#5050](https://github.com/ROCm/ATOM/pull/5050) | feat(minimax-m3): NVFP4 KV for the sparse layers on gfx1250 | @Jasen2201 | open | 2026-12-31 | 2027-01-02 |
| [#5032](https://github.com/ROCm/ATOM/pull/5032) | fix(minimax-m3): score a bf16 / FP8 index prefill into one w... | @Jasen2201 | open | 2026-12-30 | 2027-01-02 |
| [#4938](https://github.com/ROCm/ATOM/pull/4938) | feat(moriio): move the DSpark draft window's ring over the f... | @Jasen2201 | open | 2026-12-29 | 2027-01-02 |
| [#3525](https://github.com/ROCm/ATOM/pull/3525) | feat(mesh): session affinity 4/4 — the session table around ... | @MengqingCao | open | 2026-11-18 | 2027-01-02 |
| [#4817](https://github.com/ROCm/ATOM/pull/4817) | feat(pd): free a finished P/D source's unread prefix (Moonca... | @MengqingCao | open | 2026-12-25 | 2027-01-02 |
| [#5090](https://github.com/ROCm/ATOM/pull/5090) | feat(offload): Mooncake Store lookups stop leasing supersede... | @MengqingCao | open | 2027-01-01 | 2027-01-02 |
| [#5103](https://github.com/ROCm/ATOM/pull/5103) | MiniMax-M3 on gfx1250: the MoE's last launch applies the rou... | @Jasen2201 | draft | 2027-01-02 | 2027-01-02 |
| [#4897](https://github.com/ROCm/ATOM/pull/4897) | Carry the FP4 sparse-indexer planes over Mooncake P/D | @MengqingCao | open | 2026-12-28 | 2027-01-02 |
| [#4810](https://github.com/ROCm/ATOM/pull/4810) | perf(pp): send block-table deltas over the PP metadata fan-o... | @MengqingCao | open | 2026-12-25 | 2027-01-02 |
| [#4995](https://github.com/ROCm/ATOM/pull/4995) | fix(pd): give an old request no KV after a prefill restart | @Jasen2201 | open | 2026-12-30 | 2027-01-02 |
| [#5086](https://github.com/ROCm/ATOM/pull/5086) | feat(replayssm): KDA k and u records can be kept in fp32 (AT... | @zhuyuhua-v | open | 2027-01-01 | 2027-01-02 |
| [#5101](https://github.com/ROCm/ATOM/pull/5101) | feat(kimi_k3): a pipeline stage border may lie inside a laye... | @zhuyuhua-v | open | 2027-01-01 | 2027-01-02 |
| [#5110](https://github.com/ROCm/ATOM/pull/5110) | feat(pp): bound the work in flight in tokens (ATOM_PP_INFLIG... | @zhuyuhua-v | open | 2027-01-02 | 2027-01-02 |
| [#5114](https://github.com/ROCm/ATOM/pull/5114) | feat(block_manager): limit the state images the interval lad... | @zhuyuhua-v | open | 2027-01-02 | 2027-01-02 |
| [#4095](https://github.com/ROCm/ATOM/pull/4095) | TP1 prefill: MoE per-route rows summed in the next layer's n... | @MengqingCao | open | 2026-12-02 | 2027-01-02 |
| [#4813](https://github.com/ROCm/ATOM/pull/4813) | feat(metrics): count graph-replayed and eager forwards | @MengqingCao | open | 2026-12-25 | 2027-01-02 |
| [#4818](https://github.com/ROCm/ATOM/pull/4818) | fix(offload): a fresh transfer-thread fence per step (stale ... | @MengqingCao | open | 2026-12-25 | 2027-01-02 |
| [#4819](https://github.com/ROCm/ATOM/pull/4819) | feat(runtime): host waits on GPU events that can sleep inste... | @MengqingCao | open | 2026-12-25 | 2027-01-02 |
| [#5063](https://github.com/ROCm/ATOM/pull/5063) | fix(pd): a decode whose KV receive failed ends the request a... | @MengqingCao | draft | 2026-12-31 | 2027-01-02 |
| [#5104](https://github.com/ROCm/ATOM/pull/5104) | MiniMax-M3 EP combine tail on gfx1250: one launch for the co... | @qichu-yun | draft | 2027-01-02 | 2027-01-02 |
| [#5068](https://github.com/ROCm/ATOM/pull/5068) | fix(pd): a rejected transfer ID reuse no longer overwrites i... | @zhuyuhua-v | open | 2026-12-31 | 2027-01-02 |
| [#5062](https://github.com/ROCm/ATOM/pull/5062) | feat(api): a P/D decode server holds Kimi-K3 tool calls to t... | @zhuyuhua-v | open | 2026-12-31 | 2027-01-02 |
| [#5105](https://github.com/ROCm/ATOM/pull/5105) | fix(lmcache_mp): a DP rank of ATOM's engine does not stop it... | @yitingw1 | open | 2027-01-02 | 2027-01-02 |
| [#5055](https://github.com/ROCm/ATOM/pull/5055) | feat(scheduler): end the prefill decode interval early while... | @zhuyuhua-v | open | 2026-12-31 | 2027-01-02 |
| [#5092](https://github.com/ROCm/ATOM/pull/5092) | feat(scheduler): start a tier load when its request is near ... | @zhuyuhua-v | open | 2027-01-01 | 2027-01-02 |
| [#5091](https://github.com/ROCm/ATOM/pull/5091) | feat(scheduler): shortest prefill first on a server with a K... | @zhuyuhua-v | open | 2027-01-01 | 2027-01-02 |
| [#5109](https://github.com/ROCm/ATOM/pull/5109) | fix(sglang): a V4 draft step no longer reads and writes past... | @yitingw1 | open | 2027-01-02 | 2027-01-02 |
| [#5097](https://github.com/ROCm/ATOM/pull/5097) | perf(dspark): a prefill computes only the draft context rows... | @ZLkanyo009 | open | 2027-01-01 | 2027-01-02 |
| [#5083](https://github.com/ROCm/ATOM/pull/5083) | perf(pd): a prefill echoes its prompt's ids to decode as one... | @ZLkanyo009 | open | 2026-12-31 | 2027-01-02 |
| [#4968](https://github.com/ROCm/ATOM/pull/4968) | MiniMax-M3: sparse attention writes its caller's output, so ... | @ZLkanyo009 | open | 2026-12-29 | 2027-01-02 |
| [#5018](https://github.com/ROCm/ATOM/pull/5018) | MiniMax-M3.1: a prefill does not build batch_id_per_k_token,... | @ZLkanyo009 | open | 2026-12-30 | 2027-01-02 |
| [#5070](https://github.com/ROCm/ATOM/pull/5070) | [atomrl] Reload file-synced weights into an fp8_per_block vL... | @i-chaochen | open | 2026-12-31 | 2027-01-02 |
| [#4979](https://github.com/ROCm/ATOM/pull/4979) | [AtomRL] Add BF16 delta weight sync and initial update verif... | @MeiFei-May | open | 2026-12-29 | 2027-01-02 |
| [#3992](https://github.com/ROCm/ATOM/pull/3992) | feat(pd): land a PP stage's MLA token rows on a slot-path mo... | @MengqingCao | open | 2026-11-30 | 2027-01-02 |
| [#4992](https://github.com/ROCm/ATOM/pull/4992) | fix(sglang): a DeepSeek-V4 graph's padding requests write no... | @yitingw1 | open | 2026-12-30 | 2027-01-02 |
| [#5064](https://github.com/ROCm/ATOM/pull/5064) | fix(engine): end every request and refuse new ones once an e... | @yitingw1 | open | 2026-12-31 | 2027-01-02 |
| [#5071](https://github.com/ROCm/ATOM/pull/5071) | perf(offload): the dense codec copies padded GPU-memory slot... | @zhuyuhua-v | open | 2026-12-31 | 2027-01-02 |
| [#4807](https://github.com/ROCm/ATOM/pull/4807) | feat(pd): send process notifier thread, 1 ms switch interval... | @MengqingCao | open | 2026-12-25 | 2027-01-01 |
| [#5087](https://github.com/ROCm/ATOM/pull/5087) | perf(h2d): upload_numpy from a pinned block at every size (A... | @zhuyuhua-v | open | 2027-01-01 | 2027-01-01 |
| [#4978](https://github.com/ROCm/ATOM/pull/4978) | Send the deferred step output before launching the next draf... | @ZhiweiYan-96 | open | 2026-12-29 | 2027-01-01 |
| [#5099](https://github.com/ROCm/ATOM/pull/5099) | perf(api): encode a non-stream chat or completion answer wit... | @ZLkanyo009 | open | 2027-01-01 | 2027-01-01 |
| [#5030](https://github.com/ROCm/ATOM/pull/5030) | Metrics: where a pipeline-parallel stage's time goes | @Jasen2201 | draft | 2026-12-30 | 2027-01-01 |
| [#5026](https://github.com/ROCm/ATOM/pull/5026) | Metrics: why prefill admission stops, and what holds deferre... | @Jasen2201 | draft | 2026-12-30 | 2027-01-01 |
| [#4815](https://github.com/ROCm/ATOM/pull/4815) | feat(scheduler): soft seat cap for new admissions (ATOM_SCHE... | @MengqingCao | open | 2026-12-25 | 2027-01-01 |
| [#4573](https://github.com/ROCm/ATOM/pull/4573) | perf(replayssm): enable mm verify route on MI308X cache-32 p... | @zovonoir | open | 2026-12-17 | 2027-01-01 |
| [#5059](https://github.com/ROCm/ATOM/pull/5059) | fix(pd): send a chunked source from the blocks its prompt wa... | @zhuyuhua-v | open | 2026-12-31 | 2027-01-01 |
| [#4790](https://github.com/ROCm/ATOM/pull/4790) | [Offload] DSV4: do not refuse SLOT loads while earlier loads... | @yitingw1 | open | 2026-12-24 | 2027-01-01 |
| [#5020](https://github.com/ROCm/ATOM/pull/5020) | fix(engine): raise the open-file soft limit before engine ra... | @zejunchen-zejun | open | 2026-12-30 | 2027-01-01 |
| [#4572](https://github.com/ROCm/ATOM/pull/4572) | perf(qsa): tune MI308X 80-CU decode kv_splits and allow L1 K... | @zovonoir | open | 2026-12-17 | 2027-01-01 |
| [#3831](https://github.com/ROCm/ATOM/pull/3831) | perf(deepseek-v41): capture quantized prefill attention prep... | @yzhou103 | open | 2026-11-25 | 2027-01-01 |
| [#4816](https://github.com/ROCm/ATOM/pull/4816) | feat(memory): measured KV memory plan and PP stage memory ad... | @MengqingCao | open | 2026-12-25 | 2027-01-01 |
| [#5073](https://github.com/ROCm/ATOM/pull/5073) | feat(minimax-m3): static expert placement from a file (ATOM_... | @qichu-yun | draft | 2026-12-31 | 2027-01-01 |
| [#5098](https://github.com/ROCm/ATOM/pull/5098) | perf(moe): preserve dual-stream shared experts for layers ex... | @JiaoliangYu | open | 2027-01-01 | 2027-01-01 |
| [#4428](https://github.com/ROCm/ATOM/pull/4428) | feat(weight_cache): ATOM_PRELOAD=parallel, a first start run... | @HaonanWang98 | open | 2026-12-11 | 2027-01-01 |
| [#5003](https://github.com/ROCm/ATOM/pull/5003) | [CI] Run GPU unit tests for fork PRs after GitHub review app... | @MeiFei-May | open | 2026-12-30 | 2027-01-01 |
| [#5006](https://github.com/ROCm/ATOM/pull/5006) | [atomrl] Serve causal BF16 MLA DSpark drafts for Kimi K3.1 P... | @ZhuoBohang-AMD | open | 2026-12-30 | 2027-01-01 |
| [#5011](https://github.com/ROCm/ATOM/pull/5011) | fix(eplb): refuse redundant experts where EP ranks run the s... | @JiaoliangYu | open | 2026-12-30 | 2027-01-01 |
| [#5015](https://github.com/ROCm/ATOM/pull/5015) | docs(recipes): update gfx1250 DEP4 serving settings for Deep... | @yhl-amd | open | 2026-12-30 | 2027-01-01 |
| [#5023](https://github.com/ROCm/ATOM/pull/5023) | fix(scheduler): keep a request's last steps inside its conte... | @yitingw1 | open | 2026-12-30 | 2027-01-01 |
| [#5042](https://github.com/ROCm/ATOM/pull/5042) | fix(state): a load slot is held only while its load is out | @MengqingCao | open | 2026-12-30 | 2027-01-01 |
| [#5049](https://github.com/ROCm/ATOM/pull/5049) | [plugin][DeepSeek-V4.1] Serve PD disaggregation (1 prefill +... | @bobofang11235 | open | 2026-12-31 | 2027-01-01 |
| [#5053](https://github.com/ROCm/ATOM/pull/5053) | [Diffusion] Add MAGI-2 text-to-video-and-audio | @ZhangLirong-amd | open | 2026-12-31 | 2027-01-01 |
| [#5060](https://github.com/ROCm/ATOM/pull/5060) | feat(offload): keep CPU-tier eviction from rescanning pinned... | @XiaobingSuper | open | 2026-12-31 | 2027-01-01 |
| [#5067](https://github.com/ROCm/ATOM/pull/5067) | [Diffusion] Preserve aborted job status and release worker s... | @MeiFei-May | open | 2026-12-31 | 2027-01-01 |
| [#5072](https://github.com/ROCm/ATOM/pull/5072) | fix(attention): one-query decode on a bf16 KV cache of 4 GiB... | @MengqingCao | open | 2026-12-31 | 2027-01-01 |
| [#5076](https://github.com/ROCm/ATOM/pull/5076) | perf(spec): enable replicated lossless draft launch on gfx12... | @yhl-amd | open | 2026-12-31 | 2027-01-01 |
| [#5077](https://github.com/ROCm/ATOM/pull/5077) | feat(spec): support multi-pass TP4 and multi-shard TP1/DEP8 ... | @yhl-amd | open | 2026-12-31 | 2027-01-01 |
| [#5078](https://github.com/ROCm/ATOM/pull/5078) | perf(engram): hash row ids on the side stream from the froze... | @yhl-amd | open | 2026-12-31 | 2027-01-01 |
| [#5080](https://github.com/ROCm/ATOM/pull/5080) | perf(moe): disable redundant side-stream shared experts and ... | @JiaoliangYu | open | 2026-12-31 | 2027-01-01 |
| [#5084](https://github.com/ROCm/ATOM/pull/5084) | fix(openai): take sampling that a request leaves out from th... | @jgong5 | open | 2026-12-31 | 2027-01-01 |
| [#4809](https://github.com/ROCm/ATOM/pull/4809) | feat(pd): a [PD-SEND] line per Mooncake producer rank every ... | @MengqingCao | open | 2026-12-25 | 2027-01-01 |
| [#4718](https://github.com/ROCm/ATOM/pull/4718) | DeepSeek-V4.1-Flash RL on MI355X: LoRA with bitwise train/ro... | @xysheng-AMD | draft | 2026-12-22 | 2027-01-01 |
| [#5052](https://github.com/ROCm/ATOM/pull/5052) | perf(minimax-m3): prefill over the NVFP4 pool through aiter'... | @Jasen2201 | draft | 2026-12-31 | 2027-01-01 |
| [#4704](https://github.com/ROCm/ATOM/pull/4704) | [Offload] Demote a session's superseded CPU state images (LM... | @ZhangLirong-amd | open | 2026-12-21 | 2027-01-01 |
| [#5051](https://github.com/ROCm/ATOM/pull/5051) | perf(minimax-m3): the NVFP4 pool's attention writes o_proj's... | @Jasen2201 | draft | 2026-12-31 | 2027-01-01 |
| [#5066](https://github.com/ROCm/ATOM/pull/5066) | feat(minimax-m3): NVFP4 index keys beside the NVFP4 K/V pool... | @ZLkanyo009 | draft | 2026-12-31 | 2027-01-01 |
| [#4485](https://github.com/ROCm/ATOM/pull/4485) | fix(mesh): flush a tool parser's held text at end of stream | @MengqingCao | open | 2026-12-14 | 2027-01-01 |
| [#4482](https://github.com/ROCm/ATOM/pull/4482) | fix(tool-parser): MiniMax-M3 nested tool-call parameters on ... | @MengqingCao | open | 2026-12-14 | 2027-01-01 |
| [#4273](https://github.com/ROCm/ATOM/pull/4273) | [MiniMax-M3.1] Recipes: TP4 single node and 1P2D P/D (TP Meg... | @MengqingCao | open | 2026-12-07 | 2027-01-01 |
| [#3861](https://github.com/ROCm/ATOM/pull/3861) | feat(mesh): charge non-streaming single-worker prefill, rele... | @MengqingCao | open | 2026-11-25 | 2027-01-01 |
| [#4382](https://github.com/ROCm/ATOM/pull/4382) | fix(mesh): a MiniMax-M3 thinking prompt opens reasoning at <... | @MengqingCao | open | 2026-12-10 | 2027-01-01 |
| [#4381](https://github.com/ROCm/ATOM/pull/4381) | feat(mesh): MiniMax-M3 nested tool-call parameters and mm:th... | @MengqingCao | open | 2026-12-10 | 2027-01-01 |
| [#4631](https://github.com/ROCm/ATOM/pull/4631) | perf(gc): add opt-in step-synchronized worker GC safety valv... | @JiaoliangYu | draft | 2026-12-18 | 2026-12-31 |
| [#4635](https://github.com/ROCm/ATOM/pull/4635) | perf(engram): skip redundant per-layer sync events when stag... | @JiaoliangYu | draft | 2026-12-18 | 2026-12-31 |
| [#4821](https://github.com/ROCm/ATOM/pull/4821) | feat(pp): opt-in runner-side last-stage reports and stage KV... | @MengqingCao | open | 2026-12-25 | 2026-12-31 |
| [#4820](https://github.com/ROCm/ATOM/pull/4820) | feat(pp): opt-in lean PP head loop (lagged forward reply, on... | @MengqingCao | open | 2026-12-25 | 2026-12-31 |
| [#4811](https://github.com/ROCm/ATOM/pull/4811) | fix(prefill-delayer): do not repeat a DP group prefill tick ... | @MengqingCao | open | 2026-12-25 | 2026-12-31 |
| [#4814](https://github.com/ROCm/ATOM/pull/4814) | feat(dp): least_kv DP routing by request slots and KV pool f... | @MengqingCao | open | 2026-12-25 | 2026-12-31 |
| [#4824](https://github.com/ROCm/ATOM/pull/4824) | feat(offload): PP head sends Store loads ahead to later stag... | @MengqingCao | open | 2026-12-25 | 2026-12-31 |
| [#4908](https://github.com/ROCm/ATOM/pull/4908) | [atomesh] Add KV cache routing based on Dynamo's default cos... | @Yuechguo | open | 2026-12-29 | 2026-12-31 |
| [#5081](https://github.com/ROCm/ATOM/pull/5081) | [Diffusion] Document MAGI-2 benchmarks and collect blind aud... | @MeiFei-May | open | 2026-12-31 | 2026-12-31 |
| [#5082](https://github.com/ROCm/ATOM/pull/5082) | perf(gdn): ATOM_GDN_PREFILL_NO_WAIT, a prefill's metadata wi... | @ganyi1996ppo | draft | 2026-12-31 | 2026-12-31 |
| [#4337](https://github.com/ROCm/ATOM/pull/4337) | [MiniMax-M3] SP prefill: SP-prefill MegaMoE steps ignore the... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-31 |
| [#3783](https://github.com/ROCm/ATOM/pull/3783) | [MiniMax-M3] Deterministic GPU test: padded prefill token-gr... | @ganyi1996ppo | open | 2026-11-24 | 2026-12-31 |
| [#5079](https://github.com/ROCm/ATOM/pull/5079) | fix(moe): guard gfx1250 MegaMoE shared expert on fused dispa... | @JiaoliangYu | open | 2026-12-31 | 2026-12-31 |
| [#3790](https://github.com/ROCm/ATOM/pull/3790) | docs(recipes): MiniMax-M3.1 TP4 AgentX opt-in flags and the ... | @ganyi1996ppo | open | 2026-11-24 | 2026-12-31 |
| [#4701](https://github.com/ROCm/ATOM/pull/4701) | feat(dsv41): fuse local MXFP8 shared experts into MegaMoE S1... | @yhl-amd | open | 2026-12-21 | 2026-12-31 |
| [#5074](https://github.com/ROCm/ATOM/pull/5074) | [Diffusion] MAGI-2: optional MXFP8 MoE experts | @JiaoliangYu | open | 2026-12-31 | 2026-12-31 |
| [#4702](https://github.com/ROCm/ATOM/pull/4702) | feat(scheduler): add scheduler_max_num_seqs cap and prefill_... | @yhl-amd | open | 2026-12-21 | 2026-12-31 |
| [#4791](https://github.com/ROCm/ATOM/pull/4791) | [AtomRL] Consolidate duplicate training config definitions | @MeiFei-May | open | 2026-12-24 | 2026-12-31 |
| [#4609](https://github.com/ROCm/ATOM/pull/4609) | [atomrl] Let an actor from another package train and sync it... | @i-chaochen | open | 2026-12-18 | 2026-12-31 |
| [#4773](https://github.com/ROCm/ATOM/pull/4773) | [atomrl] Sync an actor's weights through a generic weight-sy... | @i-chaochen | draft | 2026-12-23 | 2026-12-31 |
| [#4792](https://github.com/ROCm/ATOM/pull/4792) | [AtomRL] Add opt-in GRESO pre-rollout selection for DAPO | @MeiFei-May | open | 2026-12-24 | 2026-12-31 |
| [#4287](https://github.com/ROCm/ATOM/pull/4287) | [atomrl] Insight P2: offline analysis, RFC-layout reports, m... | @MeiFei-May | open | 2026-12-07 | 2026-12-31 |
| [#4113](https://github.com/ROCm/ATOM/pull/4113) | fix(triton): keep a runtime eps FP32 in every Triton kernel ... | @XiaobingSuper | open | 2026-12-02 | 2026-12-31 |
| [#4768](https://github.com/ROCm/ATOM/pull/4768) | [SGL ATOM] Upgrade SGLang to 1.0.0 | @zhangxinyuanliuhengyu | open | 2026-12-23 | 2026-12-31 |
| [#4787](https://github.com/ROCm/ATOM/pull/4787) | [gfx1250] DeepSeek-V4.1 model-isolated TP4/DEP4 serving reci... | @Wanzizhu | open | 2026-12-24 | 2026-12-31 |
| [#4288](https://github.com/ROCm/ATOM/pull/4288) | feat(mesh): a vLLM gRPC model profile that renders and reads... | @whx-sjtu | open | 2026-12-07 | 2026-12-31 |
| [#4974](https://github.com/ROCm/ATOM/pull/4974) | fix(utils): the AITER JIT check skips a stand-in config itse... | @whx-sjtu | open | 2026-12-29 | 2026-12-31 |
| [#4782](https://github.com/ROCm/ATOM/pull/4782) | [Kimi-K3.1] recipe: MI355X single-node best-perf serving | @whx-sjtu | draft | 2026-12-24 | 2026-12-31 |
| [#4105](https://github.com/ROCm/ATOM/pull/4105) | feat(pd): DeepSeek-V4.1: admit a MoRIIO fabric producer besi... | @JiaoliangYu | open | 2026-12-02 | 2026-12-31 |
| [#4125](https://github.com/ROCm/ATOM/pull/4125) | [Model] Add multi-family DFlash2 speculative decoding | @ZhangDanyang-AMD | open | 2026-12-03 | 2026-12-31 |
| [#4634](https://github.com/ROCm/ATOM/pull/4634) | perf(h2d): gate block-table RowPlan by transfer byte budget ... | @JiaoliangYu | open | 2026-12-18 | 2026-12-31 |
| [#4943](https://github.com/ROCm/ATOM/pull/4943) | [Muse Spark] gfx1250: FP8 KV cache on AITER's head-major FP8... | @amd-ruitang3 | open | 2026-12-29 | 2026-12-31 |
| [#3741](https://github.com/ROCm/ATOM/pull/3741) | perf(dp): the per-step DP sync packs and reads its rows in o... | @PerryZhang01 | open | 2026-11-23 | 2026-12-31 |
| [#4949](https://github.com/ROCm/ATOM/pull/4949) | [Muse Spark] gfx1250 MoE entry: router and pre_expert_proj a... | @amd-ruitang3 | open | 2026-12-29 | 2026-12-31 |
| [#4948](https://github.com/ROCm/ATOM/pull/4948) | [Muse Spark] gfx1250 EP: hand the experts the top-k ids, com... | @amd-ruitang3 | open | 2026-12-29 | 2026-12-31 |
| [#5007](https://github.com/ROCm/ATOM/pull/5007) | perf(minimax-m3): EP combine tail + norm: issue a row's read... | @qichu-yun | open | 2026-12-30 | 2026-12-31 |
| [#4950](https://github.com/ROCm/ATOM/pull/4950) | [Muse Spark] gfx1250: load prefill kernels on every rank bef... | @amd-ruitang3 | open | 2026-12-29 | 2026-12-31 |
| [#4941](https://github.com/ROCm/ATOM/pull/4941) | feat(spec): ATOM_SPEC_BLOCK_VERIFY forces block verification... | @amd-ruitang3 | open | 2026-12-29 | 2026-12-31 |
| [#4278](https://github.com/ROCm/ATOM/pull/4278) | fix(qwen4_exp): gate QSA FlyDSL dispatch on AITER's public s... | @zovonoir | open | 2026-12-07 | 2026-12-31 |
| [#4967](https://github.com/ROCm/ATOM/pull/4967) | MiniMax-M3: the gfx1250 prefill's block selection, one wave ... | @ZLkanyo009 | open | 2026-12-29 | 2026-12-31 |
| [#4901](https://github.com/ROCm/ATOM/pull/4901) | [CI] Collect GPU traces and input shapes for DeepSeek and Qw... | @mengfei-jiang | open | 2026-12-28 | 2026-12-31 |
| [#4185](https://github.com/ROCm/ATOM/pull/4185) | MiniMax-M3: keep 1/TP of the index K cache per rank under AT... | @georgelin0825 | open | 2026-12-04 | 2026-12-31 |
| [#3971](https://github.com/ROCm/ATOM/pull/3971) |  fix(moe): run 128x128 block-FP8 experts on aiter's Triton M... | @hubertlu-tw | open | 2026-11-30 | 2026-12-31 |
| [#5031](https://github.com/ROCm/ATOM/pull/5031) | MiniMax-M3: a prefill step of short requests gets aiter's in... | @ZLkanyo009 | draft | 2026-12-30 | 2026-12-31 |
| [#5033](https://github.com/ROCm/ATOM/pull/5033) | MiniMax-M3: the softmax scale in the prefill query, and the ... | @ZLkanyo009 | draft | 2026-12-30 | 2026-12-31 |
| [#5041](https://github.com/ROCm/ATOM/pull/5041) | MiniMax-M3: the fused router up to 2048 rows, the norm's MXF... | @ZLkanyo009 | draft | 2026-12-30 | 2026-12-31 |
| [#5013](https://github.com/ROCm/ATOM/pull/5013) | MiniMax-M3: the QKV GEMM does the q / k / index norm, RoPE a... | @ZLkanyo009 | draft | 2026-12-30 | 2026-12-31 |
| [#5009](https://github.com/ROCm/ATOM/pull/5009) | MiniMax-M3: the prefill index scorer launched by a plan of t... | @ZLkanyo009 | draft | 2026-12-30 | 2026-12-31 |
| [#4342](https://github.com/ROCm/ATOM/pull/4342) | feat(minimax-m3): NVFP4 sparse KV on gfx1250 with plan-free ... | @XiaobingSuper | draft | 2026-12-09 | 2026-12-31 |
| [#4571](https://github.com/ROCm/ATOM/pull/4571) | perf(qwen4_exp): unlock aiter FlyDSL QSA sparse prefill for ... | @zovonoir | open | 2026-12-17 | 2026-12-31 |
| [#4965](https://github.com/ROCm/ATOM/pull/4965) | feat(offload): early tier load for the Mooncake Store state ... | @Jasen2201 | draft | 2026-12-29 | 2026-12-31 |
| [#4627](https://github.com/ROCm/ATOM/pull/4627) | perf(spec): overlap post-reply drafter execution with Engine... | @JiaoliangYu | open | 2026-12-18 | 2026-12-31 |
| [#4414](https://github.com/ROCm/ATOM/pull/4414) | perf(moriio): move producer write servicing to a dedicated b... | @JiaoliangYu | open | 2026-12-10 | 2026-12-31 |
| [#4957](https://github.com/ROCm/ATOM/pull/4957) | Scheduler: opt-in bound on the requests parked for an offloa... | @Jasen2201 | draft | 2026-12-29 | 2026-12-31 |
| [#5022](https://github.com/ROCm/ATOM/pull/5022) | scheduler: opt-in tail-first order for partial prefills (ATO... | @Jasen2201 | draft | 2026-12-30 | 2026-12-31 |
| [#3164](https://github.com/ROCm/ATOM/pull/3164) | [DSV4.1] Fuse the FP8 shared expert into the MXFP4 MoE under... | @JiaoliangYu | draft | 2026-11-10 | 2026-12-30 |
| [#4934](https://github.com/ROCm/ATOM/pull/4934) | fix(scheduler): the DP prefill balancing floor holds for adm... | @Jasen2201 | draft | 2026-12-29 | 2026-12-30 |
| [#5044](https://github.com/ROCm/ATOM/pull/5044) | [atomrl] Re-apply vLLM's post-load weight transforms after R... | @sudhu2k | draft | 2026-12-30 | 2026-12-30 |
| [#3479](https://github.com/ROCm/ATOM/pull/3479) | fix(pd): apply the decode reserve to every P/D receive | @Jasen2201 | open | 2026-11-17 | 2026-12-30 |
| [#4192](https://github.com/ROCm/ATOM/pull/4192) | Replay DeepSeek V4 mixed prefill and decode with token graph... | @jiayyu | open | 2026-12-04 | 2026-12-30 |
| [#3990](https://github.com/ROCm/ATOM/pull/3990) | fix(pd): MoRIIO transfers wait for the forwards that write t... | @Yuechguo | draft | 2026-11-30 | 2026-12-30 |
| [#2274](https://github.com/ROCm/ATOM/pull/2274) | [atom-rl] Enable Rollout Router Replay (R3) | @sudhu2k | open | 2026-09-17 | 2026-12-30 |
| [#5038](https://github.com/ROCm/ATOM/pull/5038) | fix(moriio): give back a prefill's source that no decode tak... | @Jasen2201 | draft | 2026-12-30 | 2026-12-30 |
| [#5037](https://github.com/ROCm/ATOM/pull/5037) | fix(pd): give back a prefill's source when the decode drops ... | @Jasen2201 | draft | 2026-12-30 | 2026-12-30 |
| [#4942](https://github.com/ROCm/ATOM/pull/4942) | [Muse Spark] Split the QKVG projection with torch.split | @amd-ruitang3 | open | 2026-12-29 | 2026-12-30 |
| [#4947](https://github.com/ROCm/ATOM/pull/4947) | [Muse Spark] gfx1250: fused residual gate, split-router top-... | @amd-ruitang3 | open | 2026-12-29 | 2026-12-30 |
| [#4944](https://github.com/ROCm/ATOM/pull/4944) | [Muse Spark] gfx1250: lm_head on AITER's tuned BF16 GEMM, bf... | @amd-ruitang3 | open | 2026-12-29 | 2026-12-30 |
| [#4946](https://github.com/ROCm/ATOM/pull/4946) | [Muse Spark] gfx1250: DFlash2 window attention in Triton, se... | @amd-ruitang3 | open | 2026-12-29 | 2026-12-30 |
| [#4932](https://github.com/ROCm/ATOM/pull/4932) | api server: end a streamed request when its client leaves | @Jasen2201 | draft | 2026-12-29 | 2026-12-30 |
| [#3201](https://github.com/ROCm/ATOM/pull/3201) | fix(kv): an abort before decode's pull retires prefill's sen... | @PerryZhang01 | open | 2026-11-11 | 2026-12-30 |
| [#3740](https://github.com/ROCm/ATOM/pull/3740) | fix(kv): a MoRIIO prefill frees an unread request's blocks a... | @PerryZhang01 | open | 2026-11-23 | 2026-12-30 |
| [#3542](https://github.com/ROCm/ATOM/pull/3542) | fix(kv): under PP prefill an abort before decode's pull reti... | @PerryZhang01 | open | 2026-11-19 | 2026-12-30 |
| [#3543](https://github.com/ROCm/ATOM/pull/3543) | fix(kv): a MoRIIO decode that ends before its transfer frees... | @PerryZhang01 | open | 2026-11-19 | 2026-12-30 |
| [#5035](https://github.com/ROCm/ATOM/pull/5035) | scheduler: a waiting request may wait for the running prefil... | @Jasen2201 | draft | 2026-12-30 | 2026-12-30 |
| [#4553](https://github.com/ROCm/ATOM/pull/4553) | [atomrl] Enable DSV4-Flash FP8 GRPO with ATOM rollouts | @ZhuoBohang-AMD | open | 2026-12-16 | 2026-12-30 |
| [#3550](https://github.com/ROCm/ATOM/pull/3550) | feat(dp): optional RCCL backend for the per-step DP metadata... | @JiaoliangYu | draft | 2026-11-19 | 2026-12-30 |
| [#4953](https://github.com/ROCm/ATOM/pull/4953) | [Benchmarks] Add paired multimodal and agent evaluations | @jiayyu | open | 2026-12-29 | 2026-12-30 |
| [#5002](https://github.com/ROCm/ATOM/pull/5002) | [DeepSeek V4.1] Bucket mixed decoder graphs by request count... | @jiayyu | open | 2026-12-30 | 2026-12-30 |
| [#4003](https://github.com/ROCm/ATOM/pull/4003) | feat(umbp): enable M3 canonical PP-DP HBM and DRAM sharing | @wuyl1 | draft | 2026-11-30 | 2026-12-30 |
| [#4653](https://github.com/ROCm/ATOM/pull/4653) | [Perf] Avoid redundant free-list work on fresh KV block allo... | @ZhangLirong-amd | open | 2026-12-19 | 2026-12-30 |
| [#4672](https://github.com/ROCm/ATOM/pull/4672) | [Kimi-K3.1] DSA row-parallel prefill: run the front on the r... | @whx-sjtu | draft | 2026-12-20 | 2026-12-30 |
| [#5010](https://github.com/ROCm/ATOM/pull/5010) | DeepSeek-V4.1 gfx1250: run the shared expert inside the Mega... | @XingerZhu | draft | 2026-12-30 | 2026-12-30 |
| [#3886](https://github.com/ROCm/ATOM/pull/3886) | feat(kv): umbp_pool under tensor-parallel attention, and for... | @TianDi101 | draft | 2026-11-26 | 2026-12-30 |
| [#4711](https://github.com/ROCm/ATOM/pull/4711) | feat(mesh): dp_session decode policy, a DP rank per session ... | @MengqingCao | open | 2026-12-21 | 2026-12-30 |
| [#4713](https://github.com/ROCm/ATOM/pull/4713) | feat(mesh): dp_session decode prefix cache model and cost pl... | @MengqingCao | open | 2026-12-21 | 2026-12-30 |
| [#4959](https://github.com/ROCm/ATOM/pull/4959) | fix(atomrl): score sharded logits across the full vocabulary | @Lzeray | open | 2026-12-29 | 2026-12-30 |
| [#4629](https://github.com/ROCm/ATOM/pull/4629) | perf(dp): add lock-free single-node /dev/shm DP metadata syn... | @JiaoliangYu | open | 2026-12-18 | 2026-12-30 |
| [#4997](https://github.com/ROCm/ATOM/pull/4997) | fix(moriio): push to the decode that asked, not the one befo... | @Jasen2201 | draft | 2026-12-30 | 2026-12-30 |
| [#4630](https://github.com/ROCm/ATOM/pull/4630) | fix(pd): enable early handoff with multi-worker API servers ... | @JiaoliangYu | open | 2026-12-18 | 2026-12-30 |
| [#4643](https://github.com/ROCm/ATOM/pull/4643) | perf(prepare_model): add 1-band, power-of-2, and H2D metadat... | @JiaoliangYu | open | 2026-12-18 | 2026-12-30 |
| [#4884](https://github.com/ROCm/ATOM/pull/4884) | [AtomRL] Add opt-in GSPO loss and token-weighted clipping me... | @MeiFei-May | open | 2026-12-28 | 2026-12-30 |
| [#4902](https://github.com/ROCm/ATOM/pull/4902) | [dist] Keep userptr memory in workers whose RCCL collectives... | @xysheng-AMD | open | 2026-12-28 | 2026-12-30 |
| [#4781](https://github.com/ROCm/ATOM/pull/4781) | recipes: GLM-5.3 AgentX on MI355X, single node C1-C12 and P/... | @ZhiweiYan-96 | open | 2026-12-24 | 2026-12-30 |
| [#4931](https://github.com/ROCm/ATOM/pull/4931) | DP LM head calibration: time a losing count again before bel... | @MeiFei-May | open | 2026-12-29 | 2026-12-30 |
| [#4363](https://github.com/ROCm/ATOM/pull/4363) | feat(mesh): agentic prices a load from the store and caps a ... | @wanzhenchn | open | 2026-12-09 | 2026-12-30 |
| [#4362](https://github.com/ROCm/ATOM/pull/4362) | feat(mesh): a worker's KV event sources can be declared to t... | @wanzhenchn | open | 2026-12-09 | 2026-12-30 |
| [#4217](https://github.com/ROCm/ATOM/pull/4217) | feat(mesh): a declared store's key rule is held to its reade... | @wanzhenchn | open | 2026-12-04 | 2026-12-30 |
| [#4991](https://github.com/ROCm/ATOM/pull/4991) | [AtomRL] Do not use a Mooncake buffer again that a failed tr... | @Jasen2201 | draft | 2026-12-29 | 2026-12-30 |
| [#4994](https://github.com/ROCm/ATOM/pull/4994) | [EPD][PD] Do not use a Mooncake buffer again that a slow rea... | @Jasen2201 | draft | 2026-12-30 | 2026-12-30 |
| [#4872](https://github.com/ROCm/ATOM/pull/4872) | [atomrl] Keep userptr memory in ATOM replicas and teachers t... | @xysheng-AMD | open | 2026-12-27 | 2026-12-30 |
| [#4976](https://github.com/ROCm/ATOM/pull/4976) | KV offload: the engine can start and stop its own LMCache MP... | @ZhangLirong-amd | open | 2026-12-29 | 2026-12-30 |
| [#4981](https://github.com/ROCm/ATOM/pull/4981) | perf(lm_head): DP all2all logits exchange through aiter's al... | @TennyWang1223 | open | 2026-12-29 | 2026-12-30 |
| [#4835](https://github.com/ROCm/ATOM/pull/4835) | [CI] Collect GPU traces and input shapes for DeepSeek accura... | @Liang-jianhao97 | open | 2026-12-25 | 2026-12-30 |
| [#4785](https://github.com/ROCm/ATOM/pull/4785) | feat(dp): --dp-share-cache-lockstep also applies to a UMBP s... | @ChengYM5685 | open | 2026-12-24 | 2026-12-30 |
| [#4774](https://github.com/ROCm/ATOM/pull/4774) | [atomrl] Start vLLM's engines on PyTorch's default allocator... | @i-chaochen | draft | 2026-12-23 | 2026-12-29 |
| [#4850](https://github.com/ROCm/ATOM/pull/4850) | [atomrl] GRPOPerf: Qwen3-32B and Qwen3-235B-A22B cases, two ... | @xysheng-AMD | open | 2026-12-26 | 2026-12-29 |
| [#3196](https://github.com/ROCm/ATOM/pull/3196) | fix(scheduler): a DP prefill rank whose cost sets the step's... | @PerryZhang01 | open | 2026-11-11 | 2026-12-29 |
| [#4866](https://github.com/ROCm/ATOM/pull/4866) | loader: unloaded_param_names names a packed parameter's miss... | @ZhangDanyang-AMD | draft | 2026-12-27 | 2026-12-29 |
| [#4865](https://github.com/ROCm/ATOM/pull/4865) | [DFlash2] One layer-stride check for the multi-layer context... | @ZhangDanyang-AMD | draft | 2026-12-27 | 2026-12-29 |
| [#4864](https://github.com/ROCm/ATOM/pull/4864) | [DFlash2] Reuse the DSpark base's block_backbone and prepare... | @ZhangDanyang-AMD | draft | 2026-12-27 | 2026-12-29 |
| [#4977](https://github.com/ROCm/ATOM/pull/4977) | feat(glm5.4): KV offload to host memory (lmcache_offload, lm... | @carlushuang | draft | 2026-12-29 | 2026-12-29 |
| [#4860](https://github.com/ROCm/ATOM/pull/4860) | feat(glm5.4): GLM-5.4 (GlmLoopForConditionalGeneration), tex... | @carlushuang | draft | 2026-12-27 | 2026-12-29 |
| [#4907](https://github.com/ROCm/ATOM/pull/4907) | fix(qwen3_5_vl): keep vision attention within one frame | @jgong5 | open | 2026-12-29 | 2026-12-29 |
| [#4975](https://github.com/ROCm/ATOM/pull/4975) | fix(state): rebuild draft windows for cached shared-pool pre... | @wuyl1 | draft | 2026-12-29 | 2026-12-29 |
| [#3298](https://github.com/ROCm/ATOM/pull/3298) | test: cover PR welcome CI label table | @gyohuangxin | open | 2026-11-13 | 2026-12-29 |
| [#4359](https://github.com/ROCm/ATOM/pull/4359) | test(ci-gate): tracked_files works on a copy of the tree wit... | @PerryZhang01 | open | 2026-12-09 | 2026-12-29 |
| [#4952](https://github.com/ROCm/ATOM/pull/4952) | MiniMax-M3 indexer CP: dealt scorer workgroups, and the cand... | @gbyu-amd | draft | 2026-12-29 | 2026-12-29 |
| [#3188](https://github.com/ROCm/ATOM/pull/3188) | perf(engram): tune quantized UVA lookup geometry on gfx1250 | @amd-ruitang3 | open | 2026-11-11 | 2026-12-29 |
| [#4174](https://github.com/ROCm/ATOM/pull/4174) | [atomesh] share_cache routing for prefill and regular pools;... | @Yuechguo | open | 2026-12-04 | 2026-12-29 |
| [#4186](https://github.com/ROCm/ATOM/pull/4186) | [Muse][Perf] Integrate the gfx1250 AITER and FlyDSL operator... | @junhaha666 | draft | 2026-12-04 | 2026-12-29 |
| [#4886](https://github.com/ROCm/ATOM/pull/4886) | fix(review-pr): pin the fetch's git calls, refuse an unvoted... | @zufayu | open | 2026-12-28 | 2026-12-29 |
| [#4784](https://github.com/ROCm/ATOM/pull/4784) | fix(offload): count a request once when it prefills to a chu... | @ChengYM5685 | open | 2026-12-24 | 2026-12-29 |
| [#4608](https://github.com/ROCm/ATOM/pull/4608) | fix(engine): a rank that fails alone ends its process | @XiaobingSuper | open | 2026-12-18 | 2026-12-29 |
| [#4191](https://github.com/ROCm/ATOM/pull/4191) | Support native eager mixed prefill and decode on DeepSeek V4... | @jiayyu | open | 2026-12-04 | 2026-12-29 |
| [#4676](https://github.com/ROCm/ATOM/pull/4676) | [BugFix] multimodal_cache_seed: hash only the image spans of... | @Perch-Terminal-AI | open | 2026-12-21 | 2026-12-29 |
| [#4885](https://github.com/ROCm/ATOM/pull/4885) | [gfx1250] Opt DeepSeek-V4.1 MXFP8 projections into AITER GEM... | @Zzz9990 | open | 2026-12-28 | 2026-12-29 |
| [#4895](https://github.com/ROCm/ATOM/pull/4895) | fix(attention): read the MHA cache through kernel-page table... | @ZhangLirong-amd | open | 2026-12-28 | 2026-12-29 |
| [#4847](https://github.com/ROCm/ATOM/pull/4847) | [atomrl] DeepSeek-V4.1-Flash training model | @xysheng-AMD | open | 2026-12-26 | 2026-12-28 |
| [#4249](https://github.com/ROCm/ATOM/pull/4249) | [atomesh] share_cache: charge at selection; balance on the r... | @Yuechguo | open | 2026-12-06 | 2026-12-28 |
| [#3882](https://github.com/ROCm/ATOM/pull/3882) | [gfx1250] Mxfp4 MoE: shuffle weight and scale with moe_shuff... | @Boss2002n | open | 2026-11-26 | 2026-12-28 |
| [#4894](https://github.com/ROCm/ATOM/pull/4894) | MegaMoE: tell aiter's early row sends how many rows every ra... | @qichu-yun | draft | 2026-12-28 | 2026-12-28 |
| [#4652](https://github.com/ROCm/ATOM/pull/4652) | [Perf] Batch digest encoding for KV Store lookup and renewal... | @ZhangLirong-amd | open | 2026-12-19 | 2026-12-28 |
| [#4871](https://github.com/ROCm/ATOM/pull/4871) | fix(fla_ops): read gate and beta views of fused_sigmoid_gati... | @johnodin99 | open | 2026-12-27 | 2026-12-28 |
| [#4508](https://github.com/ROCm/ATOM/pull/4508) | feat(rdna4): gfx1201 enable in ATOM | @Zhu-Jingwen | open | 2026-12-15 | 2026-12-28 |
| [#4783](https://github.com/ROCm/ATOM/pull/4783) | MiniMax-M3 indexer CP: candidate exchange inside the sparse ... | @qichu-yun | draft | 2026-12-24 | 2026-12-28 |
| [#4825](https://github.com/ROCm/ATOM/pull/4825) | ParallelLMHead TP picks: argmax tiles and a one-launch winne... | @qichu-yun | draft | 2026-12-25 | 2026-12-28 |
| [#4677](https://github.com/ROCm/ATOM/pull/4677) | [grpc] Prefill pull: each rank reports the prefill it can ta... | @Yuechguo | draft | 2026-12-21 | 2026-12-28 |
| [#4639](https://github.com/ROCm/ATOM/pull/4639) | [Perf] Fast-path built-in integer IDs in the DSV4 page codec | @ZhangLirong-amd | open | 2026-12-18 | 2026-12-28 |
| [#4878](https://github.com/ROCm/ATOM/pull/4878) | fix(linear): stop passing the MXFP4 output buffer as gemm_a4... | @zufayu | open | 2026-12-28 | 2026-12-28 |
| [#4611](https://github.com/ROCm/ATOM/pull/4611) | perf(sglang): Qwen3.8-Flash-Next SP over SDMA: zero the sign... | @yicyang | open | 2026-12-18 | 2026-12-28 |
| [#3910](https://github.com/ROCm/ATOM/pull/3910) | feat(mesh): serve P/D legs from ATOM standalone's Rust front... | @Yuechguo | open | 2026-11-26 | 2026-12-28 |
| [#4780](https://github.com/ROCm/ATOM/pull/4780) | [SGLang] Opt-in aiter fused GDN decode and MTP verify, with ... | @yicyang | draft | 2026-12-24 | 2026-12-28 |
| [#4869](https://github.com/ROCm/ATOM/pull/4869) | [atomrl] Fix wrong labels in --lumen-cross-entropy at micro-... | @johnodin99 | open | 2026-12-27 | 2026-12-28 |
| [#4717](https://github.com/ROCm/ATOM/pull/4717) | feat(mesh): --dp-session-instance-group all, one lockstep in... | @MengqingCao | open | 2026-12-21 | 2026-12-28 |
| [#4716](https://github.com/ROCm/ATOM/pull/4716) | feat(mesh): dp_session cache model context-rise term | @MengqingCao | open | 2026-12-21 | 2026-12-28 |
| [#4715](https://github.com/ROCm/ATOM/pull/4715) | feat(mesh): gRPC dispatch records the worker and DP rank eac... | @MengqingCao | open | 2026-12-21 | 2026-12-28 |
| [#4714](https://github.com/ROCm/ATOM/pull/4714) | feat(mesh): dp_session --dp-session-late-bind, the decode ra... | @MengqingCao | open | 2026-12-21 | 2026-12-28 |
| [#4712](https://github.com/ROCm/ATOM/pull/4712) | feat(mesh): dp_session --dp-session-sent-room and --dp-sessi... | @MengqingCao | open | 2026-12-21 | 2026-12-28 |
| [#4727](https://github.com/ROCm/ATOM/pull/4727) | perf(tokenizer): cache long text between added tokens in chu... | @ZhangLirong-amd | open | 2026-12-22 | 2026-12-28 |
| [#4853](https://github.com/ROCm/ATOM/pull/4853) | recipes: Qwen4-35B MI308X TP1 TTFT/TPOT tuning recipe | @Luciacao | open | 2026-12-26 | 2026-12-28 |
| [#4385](https://github.com/ROCm/ATOM/pull/4385) | [DeepSeek V4.1][gfx942] Fuse Decode BF16 grouped output proj... | @TianHao65 | open | 2026-12-10 | 2026-12-27 |
| [#4837](https://github.com/ROCm/ATOM/pull/4837) | feat(mesh): vLLM PD late decode leg with router-picked DP ra... | @whx-sjtu | draft | 2026-12-25 | 2026-12-26 |
| [#4806](https://github.com/ROCm/ATOM/pull/4806) | fix(sglang-plugin): MHA prefill with a prefix faults; graph ... | @junyyang-amd | open | 2026-12-25 | 2026-12-26 |
| [#4646](https://github.com/ROCm/ATOM/pull/4646) | [Fix] Scale b_A in FP32 before FP16 downcast in fla_ops chun... | @TsingZYY | open | 2026-12-18 | 2026-12-25 |
| [#4356](https://github.com/ROCm/ATOM/pull/4356) | feat(mesh): UMBP L1 + DRAM 2/2 — cache_aware counts prefixes... | @wanzhenchn | open | 2026-12-09 | 2026-12-25 |
| [#4406](https://github.com/ROCm/ATOM/pull/4406) | moe: one prefilled top-k buffer per routing layout of fused ... | @bobofang11235 | open | 2026-12-10 | 2026-12-25 |
| [#4710](https://github.com/ROCm/ATOM/pull/4710) | feat(mesh): opt-in pull-after-prefill dispatch for vLLM Moon... | @MengqingCao | open | 2026-12-21 | 2026-12-25 |
| [#4805](https://github.com/ROCm/ATOM/pull/4805) | perf(deepseek_v4): gather MoE rows in MXFP8 when aiter takes... | @zufayu | draft | 2026-12-25 | 2026-12-25 |
| [#4797](https://github.com/ROCm/ATOM/pull/4797) | perf(tbo): cap RCCL channels for DeepSeek-V4 DPA TBO on gfx9... | @zufayu | open | 2026-12-24 | 2026-12-25 |
| [#4451](https://github.com/ROCm/ATOM/pull/4451) | feat(mesh): atomesh-mocker calibrate, service-time tables fi... | @wanzhenchn | draft | 2026-12-12 | 2026-12-25 |
| [#4386](https://github.com/ROCm/ATOM/pull/4386) | [DeepSeek V4.1][gfx942] Fuse dual RMSNorm, FP8 quantization,... | @TianHao65 | open | 2026-12-10 | 2026-12-24 |
| [#4384](https://github.com/ROCm/ATOM/pull/4384) | [DeepSeek V4.1][gfx942] Shard paged FP8 Prefill Indexer rows... | @TianHao65 | open | 2026-12-10 | 2026-12-24 |
| [#4795](https://github.com/ROCm/ATOM/pull/4795) | MiniMax-M3: wide-row all-reduce + RMSNorm hook, also on the ... | @qichu-yun | draft | 2026-12-24 | 2026-12-24 |
| [#4770](https://github.com/ROCm/ATOM/pull/4770) | perf(eplb): hot_slots_middle, a slot order for MegaMoE's lar... | @binding7012 | draft | 2026-12-23 | 2026-12-24 |
| [#4434](https://github.com/ROCm/ATOM/pull/4434) | perf(moriio): vectorize fabric _page_batch offsets with NumP... | @amd-ruitang3 | open | 2026-12-11 | 2026-12-24 |
| [#4374](https://github.com/ROCm/ATOM/pull/4374) | qwen4_exp: keep the PLE n-gram table on host in SGLang plugi... | @bobofang11235 | open | 2026-12-10 | 2026-12-24 |
| [#4764](https://github.com/ROCm/ATOM/pull/4764) | fix(moriio): move per-request state with PAGE regions for hy... | @peyuan99 | open | 2026-12-23 | 2026-12-24 |
| [#4563](https://github.com/ROCm/ATOM/pull/4563) | perf(dsv41): serve MI308X CSA calls of 192+ rows with aiter ... | @LiuYinfeng01 | open | 2026-12-16 | 2026-12-23 |
| [#4306](https://github.com/ROCm/ATOM/pull/4306) | perf(offload): share_cache P-side stack: deferred Store unpa... | @ZhangLirong-amd | draft | 2026-12-08 | 2026-12-23 |
| [#4763](https://github.com/ROCm/ATOM/pull/4763) | dcp_ops: let DCP decode merges up to 160 tokens take the mai... | @ZhiweiYan-96 | draft | 2026-12-23 | 2026-12-23 |
| [#4762](https://github.com/ROCm/ATOM/pull/4762) | aiter_mla: use the whole-row sparse DCP decode template at 6... | @ZhiweiYan-96 | draft | 2026-12-23 | 2026-12-23 |
| [#4724](https://github.com/ROCm/ATOM/pull/4724) | perf(qwen4_exp): gfx950 Gluon kernels for QSA sparse attenti... | @ZhangLirong-amd | open | 2026-12-22 | 2026-12-23 |
| [#4728](https://github.com/ROCm/ATOM/pull/4728) | perf(qwen4_exp): gfx950 Gluon up GEMM + gated mean for hyper... | @ZhangLirong-amd | open | 2026-12-22 | 2026-12-23 |
| [#4731](https://github.com/ROCm/ATOM/pull/4731) | perf(qwen4_exp): gfx950 Gluon GDN chunk prefill for Qwen3.8-... | @ZhangLirong-amd | open | 2026-12-22 | 2026-12-23 |
| [#4736](https://github.com/ROCm/ATOM/pull/4736) | test(gpu): stabilize weight-cache compaction fixture | @zufayu | open | 2026-12-22 | 2026-12-23 |
| [#4732](https://github.com/ROCm/ATOM/pull/4732) | perf(qwen4_exp): gfx950 Gluon QSA prefill schedule and a 1 G... | @ZhangLirong-amd | open | 2026-12-22 | 2026-12-22 |
| [#4184](https://github.com/ROCm/ATOM/pull/4184) | Add gfx1250 H3 execution options and VideoGenX request compa... | @ZLkanyo009 | open | 2026-12-04 | 2026-12-22 |
| [#4692](https://github.com/ROCm/ATOM/pull/4692) | [atomesh] --atom-prefill-preload: tell a pair's prefill rank... | @Yuechguo | draft | 2026-12-21 | 2026-12-22 |
| [#4691](https://github.com/ROCm/ATOM/pull/4691) | [grpc] Preload instruction: a rank loads a prompt's prefix i... | @Yuechguo | draft | 2026-12-21 | 2026-12-22 |
| [#4737](https://github.com/ROCm/ATOM/pull/4737) | [gfx1250] DSV4.1 TP8 c1 mono kernel | @yifehuan | draft | 2026-12-22 | 2026-12-22 |
| [#4698](https://github.com/ROCm/ATOM/pull/4698) | Add XGMI backend selection for PD with mori | @peyuan99 | open | 2026-12-21 | 2026-12-22 |
| [#4693](https://github.com/ROCm/ATOM/pull/4693) | build: move the ROCm 10.3 image to the GA SDK (hold until 10... | @zufayu | draft | 2026-12-21 | 2026-12-22 |
| [#3937](https://github.com/ROCm/ATOM/pull/3937) | [DO NOT MERGE] AtomRL running NeMo-RL v0.8's GRPO on MI355X:... | @xysheng-AMD | draft | 2026-11-27 | 2026-12-22 |
| [#4688](https://github.com/ROCm/ATOM/pull/4688) | fix(umbp): the FABRIC pool takes the extension MORI accepts,... | @isytwu | open | 2026-12-21 | 2026-12-22 |
| [#4484](https://github.com/ROCm/ATOM/pull/4484) | perf(qwen4_exp): MI308X hyper-connection mix through aiter's... | @LiuYinfeng01 | draft | 2026-12-14 | 2026-12-21 |
| [#4694](https://github.com/ROCm/ATOM/pull/4694) | fix(umbp): the FABRIC pool reads no version attribute of the... | @isytwu | open | 2026-12-21 | 2026-12-21 |
| [#3763](https://github.com/ROCm/ATOM/pull/3763) | [Qwen3.8-Flash-Next] Run the QSA FlyDSL prefill attention un... | @zovonoir | open | 2026-11-24 | 2026-12-21 |
| [#3590](https://github.com/ROCm/ATOM/pull/3590) | [MoE] Opt in to native FlyDSL A16W4 routed experts for DeepS... | @LiuYinfeng01 | draft | 2026-11-19 | 2026-12-21 |
| [#4373](https://github.com/ROCm/ATOM/pull/4373) | perf(dsa-indexer): dense HIP prefill scoring for the packed ... | @rbrugaro-amd | open | 2026-12-09 | 2026-12-21 |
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
| [#2961](https://github.com/ROCm/ATOM/pull/2961) | perf(mla): opt-in opus flat-row decode for DCP8/DCP1 MTP (AT... | @nehmathe2 | open | 2026-11-04 | 2026-12-18 |
| [#4641](https://github.com/ROCm/ATOM/pull/4641) | perf(moe): reuse fused FFN MXFP8 input in dual-stream shared... | @JiaoliangYu | draft | 2026-12-18 | 2026-12-18 |
| [#4624](https://github.com/ROCm/ATOM/pull/4624) | [P/D] A PP prefill's stage 0 gives back a source its decode ... | @wanzhenchn | draft | 2026-12-18 | 2026-12-18 |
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
| [#2958](https://github.com/ROCm/ATOM/pull/2958) | Enable DSpark adaptive ragged verification | @ykamiset | draft | 2026-11-03 | 2026-12-16 |
| [#4018](https://github.com/ROCm/ATOM/pull/4018) | [atomrl] Lumen conv: aiter_conv="flydsl", and the SimWAM Wan... | @huizzhan | draft | 2026-12-01 | 2026-12-16 |
| [#4033](https://github.com/ROCm/ATOM/pull/4033) | [atomrl] SimWAM NAVSIM FlowGRPO example | @huizzhan | draft | 2026-12-01 | 2026-12-16 |
| [#4269](https://github.com/ROCm/ATOM/pull/4269) | Profile EngineCore alongside ModelRunner and merge their tra... | @JiaoliangYu | draft | 2026-12-07 | 2026-12-16 |
| [#4471](https://github.com/ROCm/ATOM/pull/4471) | perf(linear): one launch for a single token's per-token FP8 ... | @LiuYinfeng01 | open | 2026-12-14 | 2026-12-16 |
| [#4480](https://github.com/ROCm/ATOM/pull/4480) | perf(dsv41): project one decode token's indexer query in one... | @LiuYinfeng01 | open | 2026-12-14 | 2026-12-16 |
| [#4479](https://github.com/ROCm/ATOM/pull/4479) | perf(dsv41): route one decode token through a Triton router ... | @LiuYinfeng01 | open | 2026-12-14 | 2026-12-16 |
| [#3643](https://github.com/ROCm/ATOM/pull/3643) | ci(sglang): add MI308 Qwen3.8 and Qwen3.5 PTPC cases (base, ... | @yicyang | draft | 2026-11-20 | 2026-12-16 |
| [#4378](https://github.com/ROCm/ATOM/pull/4378) | [SGLang] Support Qwen3.8 Flash Next FP8 QSA KV on MI308X | @apinge | open | 2026-12-10 | 2026-12-16 |
| [#4504](https://github.com/ROCm/ATOM/pull/4504) | [Muse Spark] gfx950: serve the drafter's forward hooks in th... | @yhl-amd | open | 2026-12-15 | 2026-12-16 |
| [#4513](https://github.com/ROCm/ATOM/pull/4513) | fix(mesh): accept top_k=0 on /v1/chat/completions as "top-k ... | @yhl-amd | open | 2026-12-15 | 2026-12-16 |
| [#3979](https://github.com/ROCm/ATOM/pull/3979) | fix(mesh): serve a prefill DP rank registered after the ATOM... | @PerryZhang01 | open | 2026-11-30 | 2026-12-15 |
| [#4512](https://github.com/ROCm/ATOM/pull/4512) | fix(spec): lossless DSpark sampling under forced acceptance ... | @gbyu-amd | draft | 2026-12-15 | 2026-12-15 |
| [#4510](https://github.com/ROCm/ATOM/pull/4510) | [DSpark][DCP] Speculative decode with DCP on gfx1250, includ... | @gbyu-amd | draft | 2026-12-15 | 2026-12-15 |
| [#4497](https://github.com/ROCm/ATOM/pull/4497) | [k3-455-dev] D mono: fused MoE claim state in registers and ... | @xytpai | draft | 2026-12-15 | 2026-12-15 |
| [#4489](https://github.com/ROCm/ATOM/pull/4489) | [k3-455-dev] scheduler: opt-in short-first admission behind ... | @qichu-yun | draft | 2026-12-14 | 2026-12-15 |
| [#4034](https://github.com/ROCm/ATOM/pull/4034) | [atomrl] SimWAM NAVSIM: exact gate, Triton RoPE, RMSNorm bac... | @huizzhan | draft | 2026-12-01 | 2026-12-15 |
| [#4466](https://github.com/ROCm/ATOM/pull/4466) | PD role switch: a GPU group switches between decode and pref... | @ganyi1996ppo | open | 2026-12-14 | 2026-12-15 |
| [#4319](https://github.com/ROCm/ATOM/pull/4319) | perf(dsv41): feed per-token FP8 from the mHC seam to attenti... | @ZhiweiYan-96 | draft | 2026-12-08 | 2026-12-14 |
| [#4423](https://github.com/ROCm/ATOM/pull/4423) | perf(attention): specialize complete CSR rows in MI308X V4.1... | @ZhiweiYan-96 | draft | 2026-12-11 | 2026-12-14 |
| [#3054](https://github.com/ROCm/ATOM/pull/3054) | feat(kimi-k3): fold the consumer's E8M0 activation quant int... | @qichu-yun | draft | 2026-11-06 | 2026-12-14 |
| [#4421](https://github.com/ROCm/ATOM/pull/4421) | perf(dsv41): stage compact KV for full 12288-token MI308X pr... | @ZhiweiYan-96 | open | 2026-12-10 | 2026-12-14 |
| [#4415](https://github.com/ROCm/ATOM/pull/4415) | perf(moe): reduce TP row maxima for online MXFP4 to per-chan... | @ZhiweiYan-96 | draft | 2026-12-10 | 2026-12-14 |
| [#4417](https://github.com/ROCm/ATOM/pull/4417) | perf(quant): fuse packed MXFP4 gate/up conversion on MI308X ... | @ZhiweiYan-96 | draft | 2026-12-10 | 2026-12-14 |
| [#4444](https://github.com/ROCm/ATOM/pull/4444) | feat(mesh): mocker trace format, AgentX import, replay drive... | @wanzhenchn | draft | 2026-12-12 | 2026-12-14 |
| [#4463](https://github.com/ROCm/ATOM/pull/4463) | feat(weight_cache): stop / load on P/D servers, and a daemon... | @HaonanWang98 | draft | 2026-12-14 | 2026-12-14 |
| [#4443](https://github.com/ROCm/ATOM/pull/4443) | feat(mesh): mocker virtual workers model a KV cache, KV even... | @wanzhenchn | draft | 2026-12-12 | 2026-12-12 |
| [#4450](https://github.com/ROCm/ATOM/pull/4450) | fix(mesh): a streamed P/D response does not declare its deco... | @wanzhenchn | draft | 2026-12-12 | 2026-12-12 |
| [#4422](https://github.com/ROCm/ATOM/pull/4422) | perf(loader): reuse per-expert checkpoint name matches acros... | @ZhiweiYan-96 | open | 2026-12-10 | 2026-12-12 |
| [#4297](https://github.com/ROCm/ATOM/pull/4297) | feat: enable Kimi-K3 pipeline prefill token graphs | @ZLkanyo009 | draft | 2026-12-08 | 2026-12-11 |
| [#4058](https://github.com/ROCm/ATOM/pull/4058) | [atomesh] Rust frontend: /v1/messages, /v1/responses, /beta ... | @Yuechguo | open | 2026-12-01 | 2026-12-11 |
| [#2800](https://github.com/ROCm/ATOM/pull/2800) | Alizaidy/gfx1250 qwen support | @Boss2002n | draft | 2026-10-28 | 2026-12-11 |
| [#4094](https://github.com/ROCm/ATOM/pull/4094) | [Kimi-K3.1] recipe: agentic serving configuration (draft) | @whx-sjtu | draft | 2026-12-02 | 2026-12-11 |
| [#4316](https://github.com/ROCm/ATOM/pull/4316) | perf(attention): tune MI308X CSA splits and warps for decode... | @ZhiweiYan-96 | open | 2026-12-08 | 2026-12-11 |
| [#3922](https://github.com/ROCm/ATOM/pull/3922) | Perf/kda conv1d opt | @yanxuer-999 | draft | 2026-11-27 | 2026-12-11 |
| [#4429](https://github.com/ROCm/ATOM/pull/4429) | feat(pool): re-ask and bound a waiting request's prefix copi... | @isytwu | open | 2026-12-11 | 2026-12-11 |
| [#3695](https://github.com/ROCm/ATOM/pull/3695) | fix(mla): 64-bit offsets in the fused QKV quant past 2**31 e... | @zejunchen-zejun | open | 2026-11-22 | 2026-12-11 |
| [#4426](https://github.com/ROCm/ATOM/pull/4426) | perf(quant): decode E2M1 byte pairs together in the eager MX... | @ZhiweiYan-96 | draft | 2026-12-11 | 2026-12-11 |
| [#4232](https://github.com/ROCm/ATOM/pull/4232) | [k3-455-dev] moriio fabric: DeepSeek-V4 P/D over the scale-u... | @arakowsk-amd | open | 2026-12-04 | 2026-12-11 |
| [#4163](https://github.com/ROCm/ATOM/pull/4163) | [MiniMax-M3] #3788 follow-up: one gfx950 prefill selector ru... | @ganyi1996ppo | open | 2026-12-04 | 2026-12-11 |
| [#4338](https://github.com/ROCm/ATOM/pull/4338) | [MiniMax-M3] SP prefill MegaMoE: MXFP8 reduce-scatter partia... | @ganyi1996ppo | draft | 2026-12-08 | 2026-12-11 |
| [#4298](https://github.com/ROCm/ATOM/pull/4298) | [MiniMax-M3] QKV chain: take the preshuffled MXFP8 activatio... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-11 |
| [#3421](https://github.com/ROCm/ATOM/pull/3421) | [Offload] Extend UMBP Store with shared-prefix routing and e... | @ZhangLirong-amd | draft | 2026-11-16 | 2026-12-11 |
| [#4313](https://github.com/ROCm/ATOM/pull/4313) | perf(dsv41): speed up long-prompt CSA and BF16 output projec... | @ZhiweiYan-96 | open | 2026-12-08 | 2026-12-11 |
| [#4250](https://github.com/ROCm/ATOM/pull/4250) | [Refactor] Keep MiniMax-M3 code out of shared components: M3... | @ganyi1996ppo | open | 2026-12-06 | 2026-12-11 |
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
| [#4328](https://github.com/ROCm/ATOM/pull/4328) | [Scheduler] Promote a landed P/D receive to its first decode... | @PerryZhang01 | open | 2026-12-08 | 2026-12-10 |
| [#4346](https://github.com/ROCm/ATOM/pull/4346) | fix(pd): a Mooncake producer connects to each consumer befor... | @PerryZhang01 | open | 2026-12-09 | 2026-12-10 |
| [#4349](https://github.com/ROCm/ATOM/pull/4349) | feat(kv): SWA window KV pool beside the Mooncake Store offlo... | @yhl-amd | open | 2026-12-09 | 2026-12-10 |
| [#4358](https://github.com/ROCm/ATOM/pull/4358) | fix(quant): blockscale FP8 constants import with no GPU, fro... | @PerryZhang01 | open | 2026-12-09 | 2026-12-10 |
| [#4364](https://github.com/ROCm/ATOM/pull/4364) | test(replayssm): launch-config fixture undoes its patches be... | @PerryZhang01 | open | 2026-12-09 | 2026-12-10 |
| [#4351](https://github.com/ROCm/ATOM/pull/4351) | feat(kv-transfer): MoRIIO 支持 PP prefill 到 TP+DCP decode 的 KV... | @ZLkanyo009 | draft | 2026-12-09 | 2026-12-09 |
| [#2629](https://github.com/ROCm/ATOM/pull/2629) | follow-up(#2535): mono review items that need no GPU | @ganyi1996ppo | open | 2026-10-19 | 2026-12-09 |
| [#4308](https://github.com/ROCm/ATOM/pull/4308) | [MiniMax-M3] QKV chain: shuffled activation for the split ti... | @ganyi1996ppo | open | 2026-12-08 | 2026-12-09 |
| [#3545](https://github.com/ROCm/ATOM/pull/3545) | fix(compile): a non-first PP stage marks its received tensor... | @PerryZhang01 | open | 2026-11-19 | 2026-12-09 |
| [#3752](https://github.com/ROCm/ATOM/pull/3752) | perf(pp): a PP stage posts a frame's RCCL receives without a... | @PerryZhang01 | open | 2026-11-23 | 2026-12-09 |
| [#3747](https://github.com/ROCm/ATOM/pull/3747) | fix(rapidserve): an eager decode process compiles its model ... | @PerryZhang01 | open | 2026-11-23 | 2026-12-09 |
| [#3746](https://github.com/ROCm/ATOM/pull/3746) | fix(runner): the startup memory profile covers a DP group's ... | @PerryZhang01 | open | 2026-11-23 | 2026-12-09 |
| [#3559](https://github.com/ROCm/ATOM/pull/3559) | test(gfx1250): skip pa_fwd_asm and gfx950-only FP4 / GLM-5.2... | @PerryZhang01 | open | 2026-11-19 | 2026-12-09 |
| [#3977](https://github.com/ROCm/ATOM/pull/3977) | fix(openai): abort a stream whose client leaves while it wai... | @PerryZhang01 | open | 2026-11-30 | 2026-12-09 |
| [#3200](https://github.com/ROCm/ATOM/pull/3200) | fix(models): the Qwen3.5 MTP drafter loads on a dense target | @PerryZhang01 | open | 2026-11-11 | 2026-12-09 |
| [#3541](https://github.com/ROCm/ATOM/pull/3541) | fix(pd): a producer's staged state-slot gather waits only fo... | @PerryZhang01 | open | 2026-11-19 | 2026-12-09 |
| [#3546](https://github.com/ROCm/ATOM/pull/3546) | fix(config): DeepSeek-V4 refuses pipeline parallelism by nam... | @PerryZhang01 | open | 2026-11-19 | 2026-12-09 |
| [#3548](https://github.com/ROCm/ATOM/pull/3548) | fix(rapidserve): a request receives the token prefill sample... | @PerryZhang01 | open | 2026-11-19 | 2026-12-09 |
| [#3691](https://github.com/ROCm/ATOM/pull/3691) | fix(offload): an early-load take-back gives back the tier hi... | @PerryZhang01 | open | 2026-11-22 | 2026-12-09 |
| [#3743](https://github.com/ROCm/ATOM/pull/3743) | fix(tbo): a released UBatchWrapper's workers stop and join | @PerryZhang01 | open | 2026-11-23 | 2026-12-09 |
| [#3745](https://github.com/ROCm/ATOM/pull/3745) | perf(gdn): an MTP verify lays its metadata out from the prev... | @PerryZhang01 | open | 2026-11-23 | 2026-12-09 |
| [#3749](https://github.com/ROCm/ATOM/pull/3749) | fix(engine): ATOM_WARMUP_PREFILL_BUCKETS=1 builds every pref... | @PerryZhang01 | open | 2026-11-23 | 2026-12-09 |
| [#3751](https://github.com/ROCm/ATOM/pull/3751) | fix(models): each PP stage builds only the embedding, norm a... | @PerryZhang01 | open | 2026-11-23 | 2026-12-09 |
| [#4325](https://github.com/ROCm/ATOM/pull/4325) | fix(pp): keep a dynamic chunk whose root rounds a few ulp of... | @PerryZhang01 | open | 2026-12-08 | 2026-12-09 |
| [#3770](https://github.com/ROCm/ATOM/pull/3770) | fix(eplb): bring up the migration communicator at the first ... | @JiaoliangYu | draft | 2026-11-24 | 2026-12-08 |
| [#3978](https://github.com/ROCm/ATOM/pull/3978) | recipes: the M3.1 P/D Store recipe runs in an image without ... | @PerryZhang01 | open | 2026-11-30 | 2026-12-08 |
| [#4317](https://github.com/ROCm/ATOM/pull/4317) | [Muse Spark] gfx1250 TP+EP: run the real top-8 routes with A... | @JiaoliangYu | draft | 2026-12-08 | 2026-12-08 |
| [#2203](https://github.com/ROCm/ATOM/pull/2203) | [KV-events] match vLLM/SGLang ZMQ framing and per-DP-rank po... | @vMaroon | draft | 2026-09-11 | 2026-12-07 |
| [#2701](https://github.com/ROCm/ATOM/pull/2701) | fix(kimi-k3): load a checkpoint with statically FP8-quantize... | @rbrugaro-amd | open | 2026-10-25 | 2026-12-07 |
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
| [#2814](https://github.com/ROCm/ATOM/pull/2814) | kimi-k3: route gfx1250 attention residual through AITER Gluo... | @yanxuer-999 | open | 2026-10-29 | 2026-12-03 |
| [#2988](https://github.com/ROCm/ATOM/pull/2988) | perf(minimax-m3): reduce split-K QKV and gate/up partials in... | @lirui927 | draft | 2026-11-04 | 2026-12-02 |
| [#3630](https://github.com/ROCm/ATOM/pull/3630) | [MiniMax-M3] Shared expert input from the routed MoE quant (... | @lirui927 | draft | 2026-11-20 | 2026-12-02 |
| [#2953](https://github.com/ROCm/ATOM/pull/2953) | perf(kimi-k3): one aiter launch for the DSpark GQA draft's q... | @chelnnexy | open | 2026-11-03 | 2026-12-02 |
| [#3908](https://github.com/ROCm/ATOM/pull/3908) | [3/N atomesh rust runtime] feat(mesh): msgspec EngineCore pr... | @Yuechguo | open | 2026-11-26 | 2026-12-02 |
| [#3911](https://github.com/ROCm/ATOM/pull/3911) | [4/N atomesh rust runtime] feat(engine): EngineCore and Core... | @Yuechguo | open | 2026-11-26 | 2026-12-02 |
| [#3912](https://github.com/ROCm/ATOM/pull/3912) | [5/N atomesh rust runtime] feat(atomesh): --engine-dispatch ... | @Yuechguo | open | 2026-11-26 | 2026-12-02 |
| [#4039](https://github.com/ROCm/ATOM/pull/4039) | [fix] Releasing only the KV pool holds the engine until it i... | @demonsan | draft | 2026-12-01 | 2026-12-02 |
| [#4038](https://github.com/ROCm/ATOM/pull/4038) | [fix] Sleep / wake on DeepSeek-V4.1: a KV pool the attention... | @demonsan | draft | 2026-12-01 | 2026-12-02 |
| [#4027](https://github.com/ROCm/ATOM/pull/4027) | feat(metrics): report early producer lifecycle through conne... | @ZhangLirong-amd | draft | 2026-12-01 | 2026-12-02 |
| [#3682](https://github.com/ROCm/ATOM/pull/3682) | perf(moe): route from the router weight; MiniMax-M3 router G... | @XiaobingSuper | draft | 2026-11-21 | 2026-12-02 |
| [#4043](https://github.com/ROCm/ATOM/pull/4043) | perf(qwen38): QSA decode preprocessing and sparse-attention ... | @minmengdie | open | 2026-12-01 | 2026-12-02 |
| [#2604](https://github.com/ROCm/ATOM/pull/2604) | fix(cudagraph): run the model runner on a High-priority stre... | @nehmathe2 | open | 2026-10-16 | 2026-12-02 |
| [#4073](https://github.com/ROCm/ATOM/pull/4073) | perf(minimax-m3): routed-first also on the gate GEMM path (E... | @lirui927 | draft | 2026-12-02 | 2026-12-02 |
| [#3949](https://github.com/ROCm/ATOM/pull/3949) | [PP][Kimi-K3] PP mailbox: stage handoff without NCCL send/re... | @zejunchen-zejun | open | 2026-11-27 | 2026-12-02 |
| [#3405](https://github.com/ROCm/ATOM/pull/3405) | perf(mha): Gemma q/k norm + RoPE + KV write through aiter fu... | @lirui927 | draft | 2026-11-16 | 2026-12-01 |
| [#2922](https://github.com/ROCm/ATOM/pull/2922) | [ATOMesh] Add Kimi-K2.6-MXFP4 1P1D TP8 + 2P1D TP8 Mooncake d... | @itej89 | open | 2026-11-02 | 2026-12-01 |
| [#3757](https://github.com/ROCm/ATOM/pull/3757) | [Feature] IQ2R glm53_moe: load IQ2R-v2 checkpoints (glm53-pa... | @ssharma4-amd | open | 2026-11-23 | 2026-12-01 |
| [#4053](https://github.com/ROCm/ATOM/pull/4053) | feat(models): add GLM-OCR and WeMM-Video (image, audio, vide... | @chuanbowang2026 | draft | 2026-12-01 | 2026-12-02 |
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
| [#3835](https://github.com/ROCm/ATOM/pull/3835) | moriio: incremental push and held-prefix verify on the fabri... | @lirui927 | draft | 2026-11-25 | 2026-11-30 |
| [#3041](https://github.com/ROCm/ATOM/pull/3041) | [Bugfix][Qwen3.5] Give image prompts embedding spans so pref... | @syang-genai | open | 2026-11-05 | 2026-11-30 |
| [#3975](https://github.com/ROCm/ATOM/pull/3975) | [Draft][Feat] ATOMesh + vllm moriio WRITE mode | @tjtanaa | draft | 2026-11-30 | 2026-11-30 |
| [#3833](https://github.com/ROCm/ATOM/pull/3833) | Default ATOM_MORI_V2 to on for gfx1250 | @lirui927 | draft | 2026-11-25 | 2026-11-30 |
| [#2959](https://github.com/ROCm/ATOM/pull/2959) | [Kimi-K3] Midstep KDA state checkpoints from the FlashKDA re... | @davzhuAMD | open | 2026-11-03 | 2026-11-27 |
| [#3761](https://github.com/ROCm/ATOM/pull/3761) | Atom plugin poc | @demonsan | draft | 2026-11-24 | 2026-11-27 |
| [#3931](https://github.com/ROCm/ATOM/pull/3931) | perf(minimax-m3): opt-in FlyDSL decode indexer on the NVFP4 ... | @lirui927 | draft | 2026-11-27 | 2026-11-27 |
| [#3923](https://github.com/ROCm/ATOM/pull/3923) | [PP] Draft K3 same-host IPC transport with CPU completion me... | @ZLkanyo009 | draft | 2026-11-27 | 2026-11-27 |
| [#3905](https://github.com/ROCm/ATOM/pull/3905) | [PP] Opt in to receiving stage tensors on a separate stream | @ZLkanyo009 | draft | 2026-11-26 | 2026-11-26 |
| [#3897](https://github.com/ROCm/ATOM/pull/3897) | [MiniMax-M3] TP 1 norms write the native MXFP8 linear's inpu... | @lirui927 | draft | 2026-11-26 | 2026-11-26 |
| [#1926](https://github.com/ROCm/ATOM/pull/1926) | perf(eplb): remove shared-expert cold-start and decode overh... | @JiaoliangYu | open | 2026-08-17 | 2026-11-26 |
| [#3540](https://github.com/ROCm/ATOM/pull/3540) | fix(tests): the freeze, load-counter and Mooncake-port tests... | @PerryZhang01 | open | 2026-11-19 | 2026-11-26 |
| [#3845](https://github.com/ROCm/ATOM/pull/3845) | feat(eplb): gate-permute EPLB with a swap policy, no redunda... | @zhiding512 | draft | 2026-11-25 | 2026-11-26 |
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
| [#3555](https://github.com/ROCm/ATOM/pull/3555) | fix(sglang): support R-Fork (remote_instance) loading for Qw... | @yicyang | open | 2026-11-19 | 2026-11-25 |
| [#3645](https://github.com/ROCm/ATOM/pull/3645) | perf(dsv41): DEP8 kernel/model integration and BF16 guards (... | @xytpai | draft | 2026-11-20 | 2026-11-24 |
| [#3639](https://github.com/ROCm/ATOM/pull/3639) | perf(dsv41): fuse draft embedding gather, indices and block ... | @xytpai | draft | 2026-11-20 | 2026-11-24 |
| [#3779](https://github.com/ROCm/ATOM/pull/3779) | docs(recipes): GLM-5.3-Flash serves with fp8 KV, since bf16 ... | @PerryZhang01 | draft | 2026-11-24 | 2026-11-24 |
| [#3780](https://github.com/ROCm/ATOM/pull/3780) | feat(eplb): gate-permute swap-policy options for a high deco... | @xytpai | draft | 2026-11-24 | 2026-11-24 |
| [#3151](https://github.com/ROCm/ATOM/pull/3151) | [Config] Resolve parallel mapping before worker initializati... | @JiaoliangYu | open | 2026-11-10 | 2026-11-24 |
| [#2499](https://github.com/ROCm/ATOM/pull/2499) | [MoonEP] Balance MegaMoE prefill with MoonEP | @JiaoliangYu | open | 2026-10-08 | 2026-11-24 |
| [#2760](https://github.com/ROCm/ATOM/pull/2760) | [DSpark][DCP] Allow speculative decode with DCP on gfx1250's... | @gbyu-amd | open | 2026-10-27 | 2026-11-24 |
| [#3771](https://github.com/ROCm/ATOM/pull/3771) | [gfx1250] Route FP16/BF16 ReplaySSM checkpoints to AITER | @gbyu-amd | draft | 2026-11-24 | 2026-11-24 |
| [#3766](https://github.com/ROCm/ATOM/pull/3766) | feat(offload): lazy LMCache save policy that stores what HBM... | @lirui927 | draft | 2026-11-24 | 2026-11-24 |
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
| [#3594](https://github.com/ROCm/ATOM/pull/3594) | [PP] Run one pipeline's stages on several nodes (multi-node ... | @zejunchen-zejun | draft | 2026-11-19 | 2026-11-22 |
| [#3648](https://github.com/ROCm/ATOM/pull/3648) | profiler: clear inherited ROCPROFILER_REGISTER_LIBRARY befor... | @vecheruk-amd | open | 2026-11-20 | 2026-11-21 |
| [#3362](https://github.com/ROCm/ATOM/pull/3362) | [gfx1250] KDA Decode with AITER fused gating on GFX1250 | @Liang-jianhao97 | open | 2026-11-15 | 2026-11-21 |
| [#3336](https://github.com/ROCm/ATOM/pull/3336) | fix(dspark): keep the GQA draft's per-tensor KV scale out of... | @rbrugaro-amd | open | 2026-11-14 | 2026-11-21 |
| [#2112](https://github.com/ROCm/ATOM/pull/2112) | Adding support to define profiler window  | @devalshahamd | open | 2026-09-02 | 2026-11-20 |
| [#3529](https://github.com/ROCm/ATOM/pull/3529) | feat(plugins): capture and replay all ATOM plugin seams | @demonsan | draft | 2026-11-18 | 2026-11-20 |
| [#3581](https://github.com/ROCm/ATOM/pull/3581) | [MiniMax-M3] NVFP4 sparse KV and FP4 index on gfx1250 (stack... | @lirui927 | draft | 2026-11-19 | 2026-11-20 |
| [#3532](https://github.com/ROCm/ATOM/pull/3532) | ci(agentic): add the DSv4.1 DEP8 c256 cell (8192-token prefi... | @xytpai | open | 2026-11-19 | 2026-11-20 |
| [#3604](https://github.com/ROCm/ATOM/pull/3604) | feat(pd): Mooncake receives only the suffix past the decode'... | @rbrugaro-amd | draft | 2026-11-19 | 2026-11-19 |
| [#3527](https://github.com/ROCm/ATOM/pull/3527) | fix(dsv41): launch the router GEMV through its compiled func... | @zhiding512 | draft | 2026-11-18 | 2026-11-19 |
| [#3520](https://github.com/ROCm/ATOM/pull/3520) | feat(plugins): v41.block.ffn capability carries the FFN modu... | @zhiding512 | draft | 2026-11-18 | 2026-11-18 |
| [#2656](https://github.com/ROCm/ATOM/pull/2656) | feat(qwen3.5): Qwen3.5-397B mono decode | @amd-weisun | open | 2026-10-20 | 2026-11-18 |
| [#1933](https://github.com/ROCm/ATOM/pull/1933) | ci: prefer commit-specific Aiter S3 manifest | @gyohuangxin | open | 2026-08-17 | 2026-11-18 |
| [#1601](https://github.com/ROCm/ATOM/pull/1601) | Fix(mxfp4): align activation quant rounding with Quark offli... | @thpereir | open | 2026-07-14 | 2026-11-18 |
| [#1890](https://github.com/ROCm/ATOM/pull/1890) | Fuse block-banking cat into attn_res kernel | @yanxuer-999 | open | 2026-08-13 | 2026-11-18 |
| [#2981](https://github.com/ROCm/ATOM/pull/2981) | Codex/deepinfer dp scheduler | @jiayyu | draft | 2026-11-04 | 2026-11-18 |
| [#3483](https://github.com/ROCm/ATOM/pull/3483) | fix(dsv41 hi): sgpr_spill_ok resolves an explicit RESIDUAL | @xytpai | open | 2026-11-17 | 2026-11-18 |
| [#3082](https://github.com/ROCm/ATOM/pull/3082) | Share the DeepSeek-V4 target with SGLang's DSpark draft | @vbayanag | draft | 2026-11-06 | 2026-11-17 |
| [#2620](https://github.com/ROCm/ATOM/pull/2620) | [GFX-1250][DP][Kimi-K3 DSpark] Pad the draft's block decode ... | @zejunchen-zejun | open | 2026-10-17 | 2026-11-17 |
| [#1908](https://github.com/ROCm/ATOM/pull/1908) | Enable Cohere Command-R (CohereForCausalLM / Cohere2ForCausa... | @jatseng-ai | open | 2026-08-15 | 2026-11-17 |
| [#2301](https://github.com/ROCm/ATOM/pull/2301) | [Spec Decode] Add opt-in synthetic forward for forced accept... | @gbyu-amd | open | 2026-09-20 | 2026-11-17 |
| [#2152](https://github.com/ROCm/ATOM/pull/2152) | [CI] Add opt-in paired performance check for pull requests (... | @zufayu | draft | 2026-09-07 | 2026-11-17 |
| [#3049](https://github.com/ROCm/ATOM/pull/3049) | perf(minimax-m3): quantize the dense MLP activation in the S... | @lirui927 | draft | 2026-11-06 | 2026-11-17 |
| [#3399](https://github.com/ROCm/ATOM/pull/3399) | feat(plugins): boot-only v41.mono.install seam for a plugin ... | @zhiding512 | draft | 2026-11-16 | 2026-11-17 |
| [#2355](https://github.com/ROCm/ATOM/pull/2355) | CI: allow overriding ATOM inference watchdog threshold | @gyohuangxin | open | 2026-09-22 | 2026-11-17 |
| [#3193](https://github.com/ROCm/ATOM/pull/3193) | perf(dcp): merge decode partials with aiter's fused DCP merg... | @zejunchen-zejun | open | 2026-11-11 | 2026-11-16 |
| [#3401](https://github.com/ROCm/ATOM/pull/3401) | Yzhou103/dsv41 planar followup 20261116 | @yzhou103 | draft | 2026-11-16 | 2026-11-16 |
| [#3398](https://github.com/ROCm/ATOM/pull/3398) | Kimi-K3: fold the KDA f_a gather into the block-FP8 activati... | @gbyu-amd | draft | 2026-11-16 | 2026-11-16 |
| [#3373](https://github.com/ROCm/ATOM/pull/3373) | [gfx1250] Integrate AITER ReplaySSM KDA backend | @Liang-jianhao97 | open | 2026-11-15 | 2026-11-16 |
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
| [#2557](https://github.com/ROCm/ATOM/pull/2557) | fix(mla): plan persistent decode over the rows q/o have | @gbyu-amd | open | 2026-10-13 | 2026-11-12 |
| [#2947](https://github.com/ROCm/ATOM/pull/2947) | Qsa index scorer/stage2 | @demonsan | draft | 2026-11-03 | 2026-11-12 |
| [#2990](https://github.com/ROCm/ATOM/pull/2990) | [Kimi-K3] Video inputs with chunked prefill and bounded visi... | @IvanShan177 | open | 2026-11-04 | 2026-11-12 |
| [#2511](https://github.com/ROCm/ATOM/pull/2511) | feat(attention): add BLASST block skipping to the Triton pre... | @amd-sonsingh | open | 2026-10-10 | 2026-11-12 |
| [#3220](https://github.com/ROCm/ATOM/pull/3220) | feat(mla): packed FP4 KV cache (MXFP4 / NVFP4) for the gfx12... | @ppalanga | draft | 2026-11-11 | 2026-11-11 |
| [#3219](https://github.com/ROCm/ATOM/pull/3219) | fix(mla): pass the Triton decode only the sequences that own... | @ppalanga | draft | 2026-11-11 | 2026-11-11 |
| [#2679](https://github.com/ROCm/ATOM/pull/2679) | refactor(qsa): use aiter QSA kernels instead of vendored cop... | @mengfei-jiang | open | 2026-10-23 | 2026-11-11 |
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
| [#2673](https://github.com/ROCm/ATOM/pull/2673) | feat(eplb): add step_peak placement policy | @HaonanWang98 | open | 2026-10-22 | 2026-11-03 |
| [#2887](https://github.com/ROCm/ATOM/pull/2887) | optimize dsv4 flash opt | @binding7012 | draft | 2026-11-01 | 2026-11-03 |
| [#2806](https://github.com/ROCm/ATOM/pull/2806) | [GDN] Fix the KV cache writes of the Gemma Q/K norm + RoPE p... | @Boss2002n | draft | 2026-10-29 | 2026-11-02 |
| [#2860](https://github.com/ROCm/ATOM/pull/2860) | feat(v41): replay the decoder graph on over-band prefills (o... | @carlushuang | draft | 2026-10-30 | 2026-11-02 |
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
| [#2597](https://github.com/ROCm/ATOM/pull/2597) | add asm mla qh64 kvsf  | @feifei14119 | open | 2026-10-15 | 2026-10-16 |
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
| [#1888](https://github.com/ROCm/ATOM/pull/1888) | [fix](vllm): remove vllm patch | @PerryZhang01 | open | 2026-08-13 | 2026-08-14 |
| [#1892](https://github.com/ROCm/ATOM/pull/1892) | [Feat] Allow passing token ids to /v1/completions  | @simondanielsson | draft | 2026-08-13 | 2026-08-13 |
| [#1808](https://github.com/ROCm/ATOM/pull/1808) | feat: add reliable DP/TP collective RPC support for ATOM wor... | @JiaoliangYu | draft | 2026-08-06 | 2026-08-13 |
| [#1871](https://github.com/ROCm/ATOM/pull/1871) | [ATOM SGL] k3 dspark perf | @ZhiweiYan-96 | draft | 2026-08-12 | 2026-08-12 |
| [#837](https://github.com/ROCm/ATOM/pull/837) | [Triton] remove MOE activation downcast | @k50112113 | draft | 2026-05-19 | 2026-07-03 |
| [#5014](https://github.com/ROCm/ATOM/pull/5014) | fix(compile): key the compile cache on the PP stage layer sp... | @whx-sjtu | merged | 2026-12-30 | 2027-01-02 |
| [#4960](https://github.com/ROCm/ATOM/pull/4960) | fix(offload): a Store load leaves whole and, after a wait, r... | @Jasen2201 | merged | 2026-12-29 | 2027-01-02 |
| [#4826](https://github.com/ROCm/ATOM/pull/4826) | GDN spec decode: the metadata tail in one launch | @whx-sjtu | merged | 2026-12-25 | 2027-01-02 |
| [#5017](https://github.com/ROCm/ATOM/pull/5017) | feat(minimax-m3): NVFP4 KV and index caches over MoRIIO P/D | @Jasen2201 | merged | 2026-12-30 | 2027-01-02 |
| [#5027](https://github.com/ROCm/ATOM/pull/5027) | perf(moriio): hand a fabric push's segments to MoRI without ... | @Jasen2201 | merged | 2026-12-30 | 2027-01-02 |
| [#5021](https://github.com/ROCm/ATOM/pull/5021) | [Scheduler] Take an admission's fresh KV blocks from the poo... | @Jasen2201 | merged | 2026-12-30 | 2027-01-02 |
| [#5036](https://github.com/ROCm/ATOM/pull/5036) | docs(offload): every rank answers an LMCache lookup by defau... | @yitingw1 | merged | 2026-12-30 | 2027-01-01 |
| [#5065](https://github.com/ROCm/ATOM/pull/5065) | [Offload] Muse Spark: wait for the tail loads before the Sto... | @yitingw1 | merged | 2026-12-31 | 2027-01-01 |
| [#4538](https://github.com/ROCm/ATOM/pull/4538) | feat(moe): dump per-forward EP expert loads and correlate th... | @amd-ruitang3 | merged | 2026-12-16 | 2027-01-01 |
| [#4700](https://github.com/ROCm/ATOM/pull/4700) | [gfx1250] MXFP4 MoE: IOD-placed FlyDSL experts with EPLB | @yhl-amd | merged | 2026-12-21 | 2027-01-01 |
| [#4579](https://github.com/ROCm/ATOM/pull/4579) | Kimi-K3.1: the remaining ATOM perf changes from the optimiza... | @whx-sjtu | merged | 2026-12-17 | 2026-12-31 |
| [#4842](https://github.com/ROCm/ATOM/pull/4842) | test(gpu): count only side-stream trials that staged the rac... | @MeiFei-May | merged | 2026-12-25 | 2026-12-31 |
| [#5069](https://github.com/ROCm/ATOM/pull/5069) | tests: the sampled-MTP proposer stub takes positions_out (ma... | @yitingw1 | merged | 2026-12-31 | 2026-12-31 |
| [#5024](https://github.com/ROCm/ATOM/pull/5024) | fix(engram): issue the private TP all-gather on the compute ... | @ZhangLirong-amd | merged | 2026-12-30 | 2026-12-31 |
| [#4927](https://github.com/ROCm/ATOM/pull/4927) | fix(v4): an idle DP rank's dummy prefill no longer writes ov... | @yitingw1 | merged | 2026-12-29 | 2026-12-31 |
| [#4928](https://github.com/ROCm/ATOM/pull/4928) | [MTP] Sample the drafts of sampled requests, verify them by ... | @yitingw1 | merged | 2026-12-29 | 2026-12-31 |
| [#4998](https://github.com/ROCm/ATOM/pull/4998) | fix(api): drop DeepSeek-V4.1-Flash's fixed 393216 output-tok... | @junyyang-amd | merged | 2026-12-30 | 2026-12-31 |
| [#5040](https://github.com/ROCm/ATOM/pull/5040) | [455-CI] 2026-12-30 session (GSM8K only): 8/8 pass on the 20... | @qichu-yun | merged | 2026-12-30 | 2026-12-30 |
| [#4955](https://github.com/ROCm/ATOM/pull/4955) | [P/D] pd_admission on a MoRIIO decode | @Jasen2201 | merged | 2026-12-29 | 2026-12-30 |
| [#5012](https://github.com/ROCm/ATOM/pull/5012) | Engine: schedule the next pass late, with the requests that ... | @ZLkanyo009 | merged | 2026-12-30 | 2026-12-30 |
| [#4929](https://github.com/ROCm/ATOM/pull/4929) | [Offload] A transfer whose submit raised never runs later | @yitingw1 | merged | 2026-12-29 | 2026-12-30 |
| [#5016](https://github.com/ROCm/ATOM/pull/5016) | MiniMax-M3.1: a prefill does not build batch_id_per_k_token,... | @ZLkanyo009 | merged | 2026-12-30 | 2026-12-30 |
| [#4987](https://github.com/ROCm/ATOM/pull/4987) | [Offload] Keep a Store save over TCP from waiting for slots ... | @Jasen2201 | merged | 2026-12-29 | 2026-12-30 |
| [#3551](https://github.com/ROCm/ATOM/pull/3551) | feat(moriio): move ReplaySSM records and cursor with the lin... | @Jasen2201 | merged | 2026-11-19 | 2026-12-30 |
| [#4933](https://github.com/ROCm/ATOM/pull/4933) | scheduler: log a preemption | @Jasen2201 | merged | 2026-12-29 | 2026-12-30 |
| [#3572](https://github.com/ROCm/ATOM/pull/3572) | feat(moriio): push only the blocks past the prefix the decod... | @Jasen2201 | merged | 2026-11-19 | 2026-12-30 |
| [#5005](https://github.com/ROCm/ATOM/pull/5005) | MiniMax-M3: the one-wave block selection scans each row's ow... | @ZLkanyo009 | merged | 2026-12-30 | 2026-12-30 |
| [#4936](https://github.com/ROCm/ATOM/pull/4936) | metrics: one log line per target forward (ATOM_FORWARD_LAUNC... | @Jasen2201 | merged | 2026-12-29 | 2026-12-30 |
| [#4972](https://github.com/ROCm/ATOM/pull/4972) | fix(dspark): one-dimensional draft positions pass through as... | @Jasen2201 | merged | 2026-12-29 | 2026-12-30 |
| [#4956](https://github.com/ROCm/ATOM/pull/4956) | [Mooncake Store] Opt-in HTTP metrics of every worker's Store... | @Jasen2201 | merged | 2026-12-29 | 2026-12-30 |
| [#5004](https://github.com/ROCm/ATOM/pull/5004) | MiniMax-M3: a prefill's last layer on the rows its draft's r... | @ZLkanyo009 | merged | 2026-12-30 | 2026-12-30 |
| [#4761](https://github.com/ROCm/ATOM/pull/4761) | [API server] Keep prompt ids out of the GC | @ganyi1996ppo | merged | 2026-12-23 | 2026-12-30 |
| [#4793](https://github.com/ROCm/ATOM/pull/4793) | EAGLE/MTP draft, LM head TP pick: fewer launches around the ... | @ZhiweiYan-96 | merged | 2026-12-24 | 2026-12-30 |
| [#4914](https://github.com/ROCm/ATOM/pull/4914) | MegaMoE: run SiTUv2 experts (Kimi-K3) on --moe-backend mega | @yitingw1 | merged | 2026-12-29 | 2026-12-30 |
| [#4924](https://github.com/ROCm/ATOM/pull/4924) | feat(muse_spark): support lossless probabilistic DFlash2 sam... | @yhl-amd | merged | 2026-12-29 | 2026-12-30 |
| [#4969](https://github.com/ROCm/ATOM/pull/4969) | [AtomRL] Protect the last committed Ray checkpoint from prun... | @ZhangDanyang-AMD | merged | 2026-12-29 | 2026-12-30 |
| [#5001](https://github.com/ROCm/ATOM/pull/5001) | MiniMax-M3: the one-wave block selection for contexts up to ... | @ZLkanyo009 | merged | 2026-12-30 | 2026-12-30 |
| [#5000](https://github.com/ROCm/ATOM/pull/5000) | MiniMax-M3.1 DSpark: a prefill's context K/V on the rows the... | @ZLkanyo009 | merged | 2026-12-30 | 2026-12-30 |
| [#4999](https://github.com/ROCm/ATOM/pull/4999) | MiniMax-M3: a prefill's last layer on the rows the LM head r... | @ZLkanyo009 | merged | 2026-12-30 | 2026-12-30 |
| [#4984](https://github.com/ROCm/ATOM/pull/4984) | fix(sglang): a new DeepSeek-V4 request no longer zeroes a KV... | @yitingw1 | merged | 2026-12-29 | 2026-12-30 |
| [#4996](https://github.com/ROCm/ATOM/pull/4996) | fix(moriio): give an old request no KV after a prefill resta... | @Jasen2201 | merged | 2026-12-30 | 2026-12-30 |
| [#4690](https://github.com/ROCm/ATOM/pull/4690) | docs(weight_cache): document weight sharing and checkpoint c... | @HaonanWang98 | merged | 2026-12-21 | 2026-12-30 |
| [#4705](https://github.com/ROCm/ATOM/pull/4705) | [Mono] AOT-preload the mono runners' kernels (V4.1, Kimi-K3,... | @coderfeli | merged | 2026-12-21 | 2026-12-30 |
| [#4405](https://github.com/ROCm/ATOM/pull/4405) | fix(pd): a Mooncake producer reclaims a finished request dec... | @ZhangLirong-amd | merged | 2026-12-10 | 2026-12-29 |
| [#4906](https://github.com/ROCm/ATOM/pull/4906) | fix(dwdp): keep the expert pulls on their own SDMA engines a... | @yitingw1 | merged | 2026-12-28 | 2026-12-29 |
| [#4327](https://github.com/ROCm/ATOM/pull/4327) | fix(sglang): load Qwen4Exp checkpoints into the Native model | @zovonoir | merged | 2026-12-08 | 2026-12-29 |
| [#4982](https://github.com/ROCm/ATOM/pull/4982) | MiniMax-M3: the q/k/index insert stores whole heads and the ... | @ZLkanyo009 | merged | 2026-12-29 | 2026-12-29 |
| [#4788](https://github.com/ROCm/ATOM/pull/4788) | feat(eplb): slot_order remote_first, a GPU's slot order for ... | @ZhangLirong-amd | merged | 2026-12-24 | 2026-12-29 |
| [#4905](https://github.com/ROCm/ATOM/pull/4905) | [Offload] DSV4: do not save a prompt-end SLOT after decode w... | @yitingw1 | merged | 2026-12-28 | 2026-12-29 |
| [#4852](https://github.com/ROCm/ATOM/pull/4852) | [Mooncake Store] Drop superseded state images once the Store... | @yitingw1 | merged | 2026-12-26 | 2026-12-29 |
| [#4983](https://github.com/ROCm/ATOM/pull/4983) | MiniMax-M3: a norm's MX scales leave a row in one store inst... | @ZLkanyo009 | merged | 2026-12-29 | 2026-12-29 |

## mori (Active Development)
Repo: `ROCm/mori` | Last collected: 2027-01-02T14:55:40Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#1362](https://github.com/ROCm/mori/pull/1362) | fix(shmem): split puts and gets longer than one RDMA message | @000z5a | open | 2027-01-02 | 2027-01-02 |
| [#1132](https://github.com/ROCm/mori/pull/1132) | feat(umbp): a lookup leases keys held by other nodes, and in... | @isytwu | open | 2026-12-01 | 2027-01-02 |
| [#1129](https://github.com/ROCm/mori/pull/1129) | docs(umbp): RFC for KV cache retention (P1-1) | @ChongHu1123 | open | 2026-12-01 | 2027-01-02 |
| [#850](https://github.com/ROCm/mori/pull/850) | [UMBP] Add async prefetch requests for Router integration | @wuyl1 | open | 2026-10-27 | 2027-01-02 |
| [#1350](https://github.com/ROCm/mori/pull/1350) | feat(metrics): IO / EP traffic metrics with Prometheus expor... | @QizhouZhang97 | open | 2026-12-30 | 2027-01-02 |
| [#1342](https://github.com/ROCm/mori/pull/1342) | fix(umbp): a second master on the same port is refused | @isytwu | draft | 2026-12-30 | 2027-01-01 |
| [#1341](https://github.com/ROCm/mori/pull/1341) | feat(umbp): what cannot be read is left out of lookups for a... | @isytwu | draft | 2026-12-30 | 2027-01-01 |
| [#1340](https://github.com/ROCm/mori/pull/1340) | fix(io,umbp): a transfer that cannot start is one that faile... | @isytwu | draft | 2026-12-30 | 2027-01-01 |
| [#1339](https://github.com/ROCm/mori/pull/1339) | feat(umbp): external KV registrations outlive the master and... | @isytwu | draft | 2026-12-30 | 2027-01-01 |
| [#1338](https://github.com/ROCm/mori/pull/1338) | fix(umbp): an L1 pool goes with the engine that attached it | @isytwu | draft | 2026-12-30 | 2027-01-01 |
| [#1336](https://github.com/ROCm/mori/pull/1336) | fix(umbp): one RDMA READ in flight per QP on AINIC firmware ... | @isytwu | draft | 2026-12-30 | 2027-01-01 |
| [#1337](https://github.com/ROCm/mori/pull/1337) | fix(umbp): no more of a memory region is used than an AINIC ... | @isytwu | draft | 2026-12-30 | 2027-01-01 |
| [#1314](https://github.com/ROCm/mori/pull/1314) | fix(umbp): engines keep running when the master or the stand... | @isytwu | open | 2026-12-27 | 2027-01-01 |
| [#1301](https://github.com/ROCm/mori/pull/1301) | feat(io): XGMI transfers can run on the SDMA engines, posted... | @jhchouuu | open | 2026-12-24 | 2027-01-01 |
| [#1357](https://github.com/ROCm/mori/pull/1357) | feat(group): mori.group, cco ops that share a communicator a... | @jhchouuu | draft | 2026-12-31 | 2026-12-31 |
| [#1360](https://github.com/ROCm/mori/pull/1360) | feat(benchmark): measure one-way latency between two GPUs | @jhchouuu | open | 2026-12-31 | 2026-12-31 |
| [#1358](https://github.com/ROCm/mori/pull/1358) | perf(umbp): a pool no longer stands still after a clear | @isytwu | draft | 2026-12-31 | 2026-12-31 |
| [#1344](https://github.com/ROCm/mori/pull/1344) | feat(mega_moe): 1-launch defer route, eplb rename, orthogona... | @kawhil-amd | open | 2026-12-30 | 2026-12-31 |
| [#1346](https://github.com/ROCm/mori/pull/1346) | feat(umbp): expose tier-transition queue depth | @Flink-ddd | open | 2026-12-30 | 2026-12-31 |
| [#1093](https://github.com/ROCm/mori/pull/1093) | perf(umbp): enable fused paged gather for striped restores [... | @BadrBasowid | open | 2026-11-25 | 2026-12-31 |
| [#1348](https://github.com/ROCm/mori/pull/1348) | feat(sim): transfers of MORI-IO and UMBP can share links | @jhchouuu | open | 2026-12-30 | 2026-12-31 |
| [#1163](https://github.com/ROCm/mori/pull/1163) | fix(io): wait for CQ events instead of spinning in EVENT pol... | @Arist12 | open | 2026-12-03 | 2026-12-31 |
| [#1306](https://github.com/ROCm/mori/pull/1306) | test(umbp): order the memset before the copy in HostRegistra... | @isytwu | draft | 2026-12-24 | 2026-12-30 |
| [#1310](https://github.com/ROCm/mori/pull/1310) | feat(umbp): split tier transition delay by stage | @Flink-ddd | open | 2026-12-25 | 2026-12-30 |
| [#1297](https://github.com/ROCm/mori/pull/1297) | perf(umbp): skip the gap between range clusters in SSD range... | @amd-weisun | draft | 2026-12-23 | 2026-12-30 |
| [#1313](https://github.com/ROCm/mori/pull/1313) | feat(io): fence same-node XGMI peers so their KV buffers can... | @tjtanaa | open | 2026-12-27 | 2026-12-30 |
| [#1140](https://github.com/ROCm/mori/pull/1140) | feat(umbp): restore ranges to multiple GPU destinations [3/N... | @BadrBasowid | draft | 2026-12-02 | 2026-12-30 |
| [#1175](https://github.com/ROCm/mori/pull/1175) | fix(umbp): measure transfer time from Submit, not Wait | @Flink-ddd | open | 2026-12-07 | 2026-12-30 |
| [#1323](https://github.com/ROCm/mori/pull/1323) | perf(umbp): write an SSD record's whole blocks straight from... | @haoshan98 | open | 2026-12-28 | 2026-12-30 |
| [#1335](https://github.com/ROCm/mori/pull/1335) | perf(umbp): a read stage for cross-node reads, parallel demo... | @wuyl1 | draft | 2026-12-29 | 2026-12-29 |
| [#911](https://github.com/ROCm/mori/pull/911) | feat(ras): host NIC inventory, topology, and labels in the i... | @i-chaochen | open | 2026-11-04 | 2026-12-29 |
| [#1332](https://github.com/ROCm/mori/pull/1332) | fix(io): drain failed XGMI copies before reporting them, dro... | @maning00 | open | 2026-12-29 | 2026-12-29 |
| [#1220](https://github.com/ROCm/mori/pull/1220) | fix(umbp): let the master take a full sync in several heartb... | @ZeXi0308 | open | 2026-12-14 | 2026-12-29 |
| [#1305](https://github.com/ROCm/mori/pull/1305) | feat(umbp): take the DRAM pool from hipHostMalloc where huge... | @isytwu | draft | 2026-12-24 | 2026-12-29 |
| [#1327](https://github.com/ROCm/mori/pull/1327) | perf(umbp): a local read builds one item per run of pages | @isytwu | draft | 2026-12-29 | 2026-12-29 |
| [#1326](https://github.com/ROCm/mori/pull/1326) | fix(io): memory the NIC refuses fails the transfer, not the ... | @isytwu | draft | 2026-12-28 | 2026-12-28 |
| [#1142](https://github.com/ROCm/mori/pull/1142) | perf(umbp): batch promotions with deep-queue reads, parallel... | @Duyi-Wang | open | 2026-12-02 | 2026-12-28 |
| [#1143](https://github.com/ROCm/mori/pull/1143) | perf(umbp): asynchronous BatchPrefetch with a read-aware bud... | @Duyi-Wang | open | 2026-12-02 | 2026-12-28 |
| [#1217](https://github.com/ROCm/mori/pull/1217) | feat(umbp): lock each SSD directory | @Hoipang | open | 2026-12-14 | 2026-12-28 |
| [#1319](https://github.com/ROCm/mori/pull/1319) | feat(umbp): add a replayable KV traffic dashboard with nativ... | @TianDi101 | open | 2026-12-28 | 2026-12-28 |
| [#1320](https://github.com/ROCm/mori/pull/1320) | feat(umbp-l1): transfer KV writeback ownership to decode aft... | @TianDi101 | draft | 2026-12-28 | 2026-12-28 |
| [#1144](https://github.com/ROCm/mori/pull/1144) | docs(umbp): RFC for SSD tier recovery across a process resta... | @Hoipang | open | 2026-12-02 | 2026-12-28 |
| [#1206](https://github.com/ROCm/mori/pull/1206) | Umbp/integrity checksum | @amirakb89 | open | 2026-12-13 | 2026-12-27 |
| [#1193](https://github.com/ROCm/mori/pull/1193) | feat(umbp-l1): UMBP_L1_DRAM_WRITE=off for pools that never w... | @TianDi101 | open | 2026-12-09 | 2026-12-26 |
| [#1307](https://github.com/ROCm/mori/pull/1307) | feat(umbp): give reused SSD keys a bounded eviction preferen... | @TianDi101 | open | 2026-12-25 | 2026-12-26 |
| [#1304](https://github.com/ROCm/mori/pull/1304) | perf(umbp): objects of one tensor per layer take the SDMA ba... | @isytwu | draft | 2026-12-24 | 2026-12-24 |
| [#1187](https://github.com/ROCm/mori/pull/1187) | UMBP: add HiSparse refill, sealed KV and ROCm graph windows | @ChongHu1123 | open | 2026-12-09 | 2026-12-24 |
| [#1190](https://github.com/ROCm/mori/pull/1190) | feat(ep/v2): KIWI as an EPv2 internode kernel family (#935 s... | @charlifu | draft | 2026-12-09 | 2026-12-24 |
| [#1260](https://github.com/ROCm/mori/pull/1260) | feat(umbp_tuning): the settings document tells a weight's lo... | @lixiufei-leo | open | 2026-12-18 | 2026-12-24 |
| [#1134](https://github.com/ROCm/mori/pull/1134) | feat(ep): peer-wait timeout, fault mask and recovery for the... | @Rohan138 | open | 2026-12-01 | 2026-12-23 |
| [#1184](https://github.com/ROCm/mori/pull/1184) | fix(ep/v2): launch the FlyDSL intranode kernels through Pinn... | @Rohan138 | open | 2026-12-08 | 2026-12-23 |
| [#1216](https://github.com/ROCm/mori/pull/1216) | fix(umbp): CRC fixes in the SSD tier | @Hoipang | open | 2026-12-14 | 2026-12-23 |
| [#1234](https://github.com/ROCm/mori/pull/1234) | feat(umbp): read-only admin HTTP API and mori umbp CLI | @amd-weisun | open | 2026-12-15 | 2026-12-22 |
| [#816](https://github.com/ROCm/mori/pull/816) | Draft collectives develop | @pemeliya | draft | 2026-10-20 | 2026-12-22 |
| [#1194](https://github.com/ROCm/mori/pull/1194) | feat(umbp-l1): refresh a deduplicated write and recheck a st... | @TianDi101 | open | 2026-12-09 | 2026-12-22 |
| [#1275](https://github.com/ROCm/mori/pull/1275) | fix(umbp): R1 short grant + R6 HBM→DRAM async copy | @TianDi101 | draft | 2026-12-20 | 2026-12-22 |
| [#797](https://github.com/ROCm/mori/pull/797) | Fall back to scoped 64-bit atomics when b128 global builtins... | @aokblast | open | 2026-10-18 | 2026-12-21 |
| [#1235](https://github.com/ROCm/mori/pull/1235) | feat(umbp): master/server container images, CI smoke test an... | @amd-weisun | open | 2026-12-15 | 2026-12-21 |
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
| [#997](https://github.com/ROCm/mori/pull/997) | feat(sdma): plan gfx942/gfx950 SDMA engines per link and ski... | @jhchouuu | open | 2026-11-13 | 2026-12-10 |
| [#1173](https://github.com/ROCm/mori/pull/1173) | perf(umbp): relay the SDMA batch copy over other GPUs' copy ... | @kawhil-amd | draft | 2026-12-06 | 2026-12-10 |
| [#1186](https://github.com/ROCm/mori/pull/1186) | fix(umbp): map a standalone client's GPU to the server's ord... | @ChengYM5685 | draft | 2026-12-09 | 2026-12-09 |
| [#1161](https://github.com/ROCm/mori/pull/1161) | feat(m2n): executor within and across nodes, and the torch f... | @yangyuhuiling | draft | 2026-12-03 | 2026-12-09 |
| [#1181](https://github.com/ROCm/mori/pull/1181) | feat(opt): one process topology, group views agreed at M2N a... | @i-chaochen | draft | 2026-12-08 | 2026-12-08 |
| [#1180](https://github.com/ROCm/mori/pull/1180) | feat(opt): libmori_opt boundaries, M2N region maps and the s... | @i-chaochen | draft | 2026-12-08 | 2026-12-08 |
| [#1033](https://github.com/ROCm/mori/pull/1033) | feat(cco): per-comm config with cpuAffinity and an lsaOnly g... | @jhchouuu | draft | 2026-11-17 | 2026-12-04 |
| [#1035](https://github.com/ROCm/mori/pull/1035) | feat(allocator): contract-complete torch.symm_mem backend, d... | @jhchouuu | draft | 2026-11-17 | 2026-12-04 |
| [#1034](https://github.com/ROCm/mori/pull/1034) | feat(cco): versioned host C ABI (cco_c.h 1.1) and libmori_cc... | @jhchouuu | draft | 2026-11-17 | 2026-12-04 |
| [#1056](https://github.com/ROCm/mori/pull/1056) | docs(umbp): RFC for agent context retention | @GL-AMD | draft | 2026-11-20 | 2026-12-04 |
| [#1162](https://github.com/ROCm/mori/pull/1162) | ci: /ci-rerun falls back to a re-run when the merge would re... | @jhchouuu | open | 2026-12-03 | 2026-12-03 |
| [#1153](https://github.com/ROCm/mori/pull/1153) | test(cco): add the M2N P0 substrate test over LSA, SDMA and ... | @i-chaochen | draft | 2026-12-02 | 2026-12-02 |
| [#1127](https://github.com/ROCm/mori/pull/1127) | feat(umbp): BatchRemove drops copies under a master too | @isytwu | open | 2026-12-01 | 2026-12-01 |
| [#1083](https://github.com/ROCm/mori/pull/1083) | perf(cco): write SDMA packets back to back, without NOP padd... | @dsidler | open | 2026-11-24 | 2026-12-01 |
| [#1110](https://github.com/ROCm/mori/pull/1110) | fix(umbp): a lookup changes nothing; a client touches what i... | @isytwu | draft | 2026-11-27 | 2026-12-01 |
| [#1112](https://github.com/ROCm/mori/pull/1112) | feat(umbp/l1): one copy - a load takes the store's copy with... | @TianDi101 | draft | 2026-11-29 | 2026-12-01 |
| [#1004](https://github.com/ROCm/mori/pull/1004) | feat(ep/v2): internode dispatch can write aiter's moe_sortin... | @jhchouuu | open | 2026-11-13 | 2026-11-30 |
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
| [#1361](https://github.com/ROCm/mori/pull/1361) | perf(EPv2): half cards on gfx1250 align in the dispatch, not... | @zhangfei829 | merged | 2027-01-01 | 2027-01-01 |
| [#1355](https://github.com/ROCm/mori/pull/1355) | fix(io): a stuck completion queue and a deregistration no lo... | @isytwu | merged | 2026-12-31 | 2027-01-01 |
| [#1359](https://github.com/ROCm/mori/pull/1359) | fix(EPv2): an 8-rank gfx1250 dispatch waits until every rank... | @zhangfei829 | merged | 2026-12-31 | 2026-12-31 |
| [#1353](https://github.com/ROCm/mori/pull/1353) | fix(bootstrap): a full listen queue no longer hangs start-up | @jhchouuu | merged | 2026-12-31 | 2026-12-31 |
| [#1321](https://github.com/ROCm/mori/pull/1321) | feat(fused): kernel-initiated async SDMA EPLB and in-kernel ... | @kawhil-amd | merged | 2026-12-28 | 2026-12-31 |
| [#1356](https://github.com/ROCm/mori/pull/1356) | perf(EPv2): general wide grids for the EP8 peak profile, fp4... | @zhangfei829 | merged | 2026-12-31 | 2026-12-31 |
| [#1300](https://github.com/ROCm/mori/pull/1300) | feat(EPv2/gfx1250): pair combine returns a TP pair's rows to... | @EricKing626 | merged | 2026-12-24 | 2026-12-31 |
| [#1354](https://github.com/ROCm/mori/pull/1354) | perf(EPv2): general wide grids for the EP4 peak profile, no ... | @zhangfei829 | merged | 2026-12-31 | 2026-12-31 |
| [#1352](https://github.com/ROCm/mori/pull/1352) | perf(EPv2): take the EP8 general rows from a run on two tray... | @zhangfei829 | merged | 2026-12-30 | 2026-12-30 |
| [#1351](https://github.com/ROCm/mori/pull/1351) | perf(umbp): the standalone server copies to and from host me... | @isytwu | merged | 2026-12-30 | 2026-12-30 |
| [#1347](https://github.com/ROCm/mori/pull/1347) | fix(fabric): keep the copy kernel for fabric copies when HSA... | @isytwu | merged | 2026-12-30 | 2026-12-30 |
| [#1324](https://github.com/ROCm/mori/pull/1324) | perf(umbp): the standalone server copies over the fabric on ... | @isytwu | merged | 2026-12-28 | 2026-12-30 |
| [#1333](https://github.com/ROCm/mori/pull/1333) | fix(umbp-l1): a copy that has not landed does not stand in f... | @isytwu | merged | 2026-12-29 | 2026-12-30 |
| [#1322](https://github.com/ROCm/mori/pull/1322) | feat(tools): agent-native mori check, record and setup, and ... | @QizhouZhang97 | merged | 2026-12-28 | 2026-12-30 |
| [#1295](https://github.com/ROCm/mori/pull/1295) | perf(cco): gfx950 ptpc tile for the fused ops' Triton GEMMs | @yangyuhuiling | merged | 2026-12-23 | 2026-12-30 |
| [#1349](https://github.com/ROCm/mori/pull/1349) | perf(EPv2): run the tuned gfx1250 paths on every topk and hi... | @zhangfei829 | merged | 2026-12-30 | 2026-12-30 |
| [#1325](https://github.com/ROCm/mori/pull/1325) | feat(umbp): let ranged reads take their pointers, sizes and ... | @kliuae | merged | 2026-12-28 | 2026-12-30 |
| [#1331](https://github.com/ROCm/mori/pull/1331) | perf(umbp): read a peer's pool in one grant per 1,024 blocks... | @isytwu | merged | 2026-12-29 | 2026-12-29 |
| [#1317](https://github.com/ROCm/mori/pull/1317) | fix(umbp-l1): load and remove waits for a copy that has land... | @isytwu | merged | 2026-12-27 | 2026-12-29 |
| [#1330](https://github.com/ROCm/mori/pull/1330) | perf(umbp): move L1 blocks across trays without a lock, a lo... | @isytwu | merged | 2026-12-29 | 2026-12-29 |
| [#1329](https://github.com/ROCm/mori/pull/1329) | perf(umbp): the L1 master over a store with an SSD below its... | @isytwu | merged | 2026-12-29 | 2026-12-29 |
| [#1246](https://github.com/ROCm/mori/pull/1246) | fix(umbp): let the standalone server's Flush run alongside r... | @kliuae | merged | 2026-12-16 | 2026-12-29 |
| [#1311](https://github.com/ROCm/mori/pull/1311) | feat(ops): UlyssesA2AOp, the all-to-alls around Ulysses atte... | @AMD-yanfeiwang | merged | 2026-12-25 | 2026-12-29 |
| [#1136](https://github.com/ROCm/mori/pull/1136) | feat(umbp): opt-in madvise THP for prefaulted anonymous host... | @seungrokj | merged | 2026-12-02 | 2026-12-29 |
| [#1328](https://github.com/ROCm/mori/pull/1328) | feat(io/sim, umbp/sim): transfer times by the two ends of a ... | @jhchouuu | merged | 2026-12-29 | 2026-12-29 |
| [#966](https://github.com/ROCm/mori/pull/966) | feat(ep): GPU-free dispatch/combine simulation (MORI_EP_SIM_... | @TianDi101 | merged | 2026-11-10 | 2026-12-29 |
| [#1191](https://github.com/ROCm/mori/pull/1191) | feat(io/xgmi): strided batch reads as 2D copy batches | @sudhu2k | merged | 2026-12-09 | 2026-12-29 |
| [#1318](https://github.com/ROCm/mori/pull/1318) | feat(umbp): a read asks the L1 master where a block is | @isytwu | merged | 2026-12-27 | 2026-12-29 |
| [#1316](https://github.com/ROCm/mori/pull/1316) | perf(umbp): keep up with full stores under the L1 master | @isytwu | merged | 2026-12-27 | 2026-12-29 |
| [#1287](https://github.com/ROCm/mori/pull/1287) | feat(umbp): a directory of the L1 pools in the master (UMBP_... | @isytwu | merged | 2026-12-22 | 2026-12-29 |
| [#1315](https://github.com/ROCm/mori/pull/1315) | fix(EPv2): stale data after the FlyDSL intranode dispatch on... | @AMD-yanfeiwang | merged | 2026-12-27 | 2026-12-29 |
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

## flydsl (Active Development)
Repo: `ROCm/FlyDSL` | Last collected: 2027-01-02T14:55:45Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#1725](https://github.com/ROCm/FlyDSL/pull/1725) | [DSL][Bugfix] Make `@fx.struct` work with `from __future__ i... | @menglcai-amd | open | 2027-01-01 | 2027-01-02 |
| [#1703](https://github.com/ROCm/FlyDSL/pull/1703) | [Bugfix] Declare ~{scc} clobber on inline M0 increment in fp... | @abhiksark | open | 2026-12-31 | 2027-01-02 |
| [#1701](https://github.com/ROCm/FlyDSL/pull/1701) | [Bugfix] Declare ~{scc} clobber on gfx950 FlashAttention sta... | @abhiksark | open | 2026-12-31 | 2027-01-02 |
| [#1700](https://github.com/ROCm/FlyDSL/pull/1700) | [Bugfix] Fix gfx950 s_waitcnt encoding and prologue DMA orde... | @abhiksark | open | 2026-12-31 | 2027-01-02 |
| [#1699](https://github.com/ROCm/FlyDSL/pull/1699) | [Bugfix] Allocate custom all-reduce CUDA-graph pointer array... | @abhiksark | open | 2026-12-31 | 2027-01-02 |
| [#1704](https://github.com/ROCm/FlyDSL/pull/1704) | [Kernel] Add input_layout/output_layout support to FP8 impli... | @abhiksark | open | 2026-12-31 | 2027-01-02 |
| [#1705](https://github.com/ROCm/FlyDSL/pull/1705) | [Kernel] Add multi-GPU fused AllReduce + Residual + RMSNorm ... | @abhiksark | open | 2026-12-31 | 2027-01-02 |
| [#1724](https://github.com/ROCm/FlyDSL/pull/1724) | [Kernel] Add channels-last and channels-first GroupNorm (+ f... | @abhiksark | open | 2027-01-01 | 2027-01-02 |
| [#1718](https://github.com/ROCm/FlyDSL/pull/1718) | [Test][Bugfix] Dispatch genuine FP8 FlashAttention path on s... | @jhinpan | open | 2027-01-01 | 2027-01-01 |
| [#1723](https://github.com/ROCm/FlyDSL/pull/1723) | [LLVM][Perf] Unpack v_pk_*_f32 in gfx940/gfx950 MFMA schedul... | @jhinpan | open | 2027-01-01 | 2027-01-01 |
| [#1722](https://github.com/ROCm/FlyDSL/pull/1722) | [Kernel][Perf] Add CDNA4 async DMA, zero-conflict Q LDS, AGP... | @jhinpan | open | 2027-01-01 | 2027-01-01 |
| [#1721](https://github.com/ROCm/FlyDSL/pull/1721) | [Kernel][Perf] Add 2D XCD swizzle, sc0/sc1 async DMAs, and t... | @jhinpan | open | 2027-01-01 | 2027-01-01 |
| [#1720](https://github.com/ROCm/FlyDSL/pull/1720) | [Kernel][Perf] Add L2 weight reuse, 2xM-block AGPR32 pairing... | @jhinpan | open | 2027-01-01 | 2027-01-01 |
| [#1719](https://github.com/ROCm/FlyDSL/pull/1719) | [Kernel][Perf] Roll K-loop, add 2D XCD swizzle, and coalesce... | @jhinpan | open | 2027-01-01 | 2027-01-01 |
| [#1717](https://github.com/ROCm/FlyDSL/pull/1717) | [Kernel][Perf] Add non-temporal KV loads, peeled V-load pipe... | @jhinpan | open | 2027-01-01 | 2027-01-01 |
| [#1716](https://github.com/ROCm/FlyDSL/pull/1716) | [Kernel][Perf] Fix waitcnt bitfield bug, eliminate scratch s... | @jhinpan | open | 2027-01-01 | 2027-01-01 |
| [#1715](https://github.com/ROCm/FlyDSL/pull/1715) | [Kernel][Perf] Add per-wave out-of-band tile skipping and co... | @jhinpan | open | 2027-01-01 | 2027-01-01 |
| [#1714](https://github.com/ROCm/FlyDSL/pull/1714) | [Kernel][Perf] Use packed dot2 accumulation, 512-thread regi... | @jhinpan | open | 2027-01-01 | 2027-01-01 |
| [#1713](https://github.com/ROCm/FlyDSL/pull/1713) | [ROCDL][Bugfix] Unwrap constant Numeric aux or raise TypeErr... | @jhinpan | open | 2027-01-01 | 2027-01-01 |
| [#1708](https://github.com/ROCm/FlyDSL/pull/1708) | [Kernel][Perf] Add CDNA4 conflict-free LDS, async DMA, super... | @jhinpan | open | 2026-12-31 | 2026-12-31 |
| [#1707](https://github.com/ROCm/FlyDSL/pull/1707) | [Kernel][Perf] Add CDNA4 async DMA, AGPR placement, and fuse... | @jhinpan | open | 2026-12-31 | 2026-12-31 |
| [#1702](https://github.com/ROCm/FlyDSL/pull/1702) | [Bugfix] Reject LLVM option type mismatches instead of crash... | @Peter9606 | open | 2026-12-31 | 2026-12-31 |
| [#1698](https://github.com/ROCm/FlyDSL/pull/1698) | [DSL] Add disable_insert to ScheduleRegion for selective con... | @Phil-amd | draft | 2026-12-31 | 2026-12-31 |
| [#1697](https://github.com/ROCm/FlyDSL/pull/1697) | [Bugfix][Dialect] Harden fly-int-swizzle-simplify matcher | @Peter9606 | open | 2026-12-30 | 2026-12-30 |
| [#1675](https://github.com/ROCm/FlyDSL/pull/1675) | [DSL] Expose assembly-level control in experimental.inst | @sjfeng1999 | open | 2026-12-25 | 2026-12-30 |
| [#1696](https://github.com/ROCm/FlyDSL/pull/1696) | [Kernel][Perf] Use CDNA4 MFMA128, rolled ping-pong, and two-... | @jhinpan | open | 2026-12-30 | 2026-12-30 |
| [#1695](https://github.com/ROCm/FlyDSL/pull/1695) | [Kernel][Perf] Use CDNA4 MFMA128, conflict-free swizzle, and... | @jhinpan | open | 2026-12-30 | 2026-12-30 |
| [#1694](https://github.com/ROCm/FlyDSL/pull/1694) | [Dialect][DSL] Allow register-file-only placement (start_idx... | @jhinpan | open | 2026-12-30 | 2026-12-30 |
| [#1557](https://github.com/ROCm/FlyDSL/pull/1557) | [Runtime] Reuse a live ROCm torch context for arch detection | @Shan2L | open | 2026-12-02 | 2026-12-29 |
| [#1689](https://github.com/ROCm/FlyDSL/pull/1689) | [DSL] Unify instruction scheduling modes in ScheduleRegion | @Phil-amd | open | 2026-12-28 | 2026-12-29 |
| [#1687](https://github.com/ROCm/FlyDSL/pull/1687) | [Kernel][Bugfix] Reject bf16/f16 rows with a stride or anoth... | @johnodin99 | open | 2026-12-27 | 2026-12-28 |
| [#1681](https://github.com/ROCm/FlyDSL/pull/1681) | [Dialect][DSL] Add GFX1250 SWMMAC 2:4 sparse MMA atom | @dimitri91209 | draft | 2026-12-26 | 2026-12-28 |
| [#1680](https://github.com/ROCm/FlyDSL/pull/1680) | [Dialect][DSL] Add CDNA3/CDNA4 SMFMAC 2:4 sparse MMA atom | @dimitri91209 | draft | 2026-12-26 | 2026-12-28 |
| [#1679](https://github.com/ROCm/FlyDSL/pull/1679) | [Dialect][DSL] Add GFX120X SWMMAC 2:4 sparse MMA atom | @dimitri91209 | draft | 2026-12-26 | 2026-12-28 |
| [#1678](https://github.com/ROCm/FlyDSL/pull/1678) | [Dialect][DSL] Add CuTe-style sparsity abstraction (SparseEl... | @dimitri91209 | draft | 2026-12-26 | 2026-12-28 |
| [#1673](https://github.com/ROCm/FlyDSL/pull/1673) | [Bugfix][Dialect] Preserve alignment in UniversalCopy SSA lo... | @Peter9606 | open | 2026-12-25 | 2026-12-28 |
| [#1608](https://github.com/ROCm/FlyDSL/pull/1608) | [DSL][LLT] Enable explicit AMDGPU instruction selection in F... | @Phil-amd | open | 2026-12-09 | 2026-12-28 |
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
| [#1690](https://github.com/ROCm/FlyDSL/pull/1690) | [DSL] Select the machine form when a call uses a force-only ... | @sjfeng1999 | merged | 2026-12-28 | 2026-12-30 |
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

## transformer_engine (Active Development)
Repo: `ROCm/TransformerEngine` | Last collected: 2027-01-02T14:55:48Z

| # | Title | Author | Status | Created | Updated |
|---|-------|--------|--------|---------|---------|
| [#837](https://github.com/ROCm/TransformerEngine/pull/837) | Bump the github-actions group across 1 directory with 10 upd... | @dependabot[bot] | open | 2026-12-11 | 2027-01-01 |
| [#836](https://github.com/ROCm/TransformerEngine/pull/836) | Bump ROCm/rocm-security-gh/.github/workflows/security-baseli... | @dependabot[bot] | open | 2026-12-11 | 2027-01-01 |
| [#855](https://github.com/ROCm/TransformerEngine/pull/855) | [WIP] MI450: te-mi450-attn-kernels Stage 1 (c81f0d0b) and me... | @wangye805 | draft | 2026-12-31 | 2026-12-31 |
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
