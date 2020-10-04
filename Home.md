Welcome to the OpenCL_sample wiki!

# Result

## OpenCL 1.2
| CPU/GPU | OS | OCL (driver) | mad()[GFLOPS] (msec) | VRAM [GB/s] | PCIe [GB/s] |
|---------|----|--------------|---------------|-------------|-------------|
| NVIDIA GeForce GTX 1060 6GB | Win 10 | 1.2 (399.24) | 3506 (N/A) | 150 | ? |
| NVIDIA GeForce GT 1030 | Win 10 | 1.2 (399.24) | 1073(16.0), 1000:1210(14.2) | 40 | 1.5 |
| NVIDIA GeForce GT 710 | Win 10 | 1.2 (399.24) | 254(67.6) | 10 | ? |
| AMD Radeon RX 550 640SP | Win 10 | 2.0 (2841.19) | 1363 (12.6) | 84 | ? |
| Intel Iris Plus Graphics 645 (Coffee Lake Gen9) | macOS | 1.2(Dec  1 2019 20:38:37) | 744 (23.1) | 30 | - |
| Intel Iris Graphics 5100 (Haswell Gen7.5) | macOS | 1.2 (Nov  9 2017 18:56:36) | 680 (N/A) | 18-19 | - |
| Intel Iris Graphics 6100 (Broadwell Gen8) | macOS | 1.2 (Nov 13 2017 23:30:00) | 636 (N/A) | 12 | - |
| Intel HD Graphics 530 (Skylake Gen9) | Win 10 | 2.1 (NEO 27.20.100.7989) | 370 (46.4) | 22 | - |
| Intel Core i5-6500 (Skylake) | Win 10 | 2.0 (7.6.0.716) | 199 (86.3) no FMA | 19 | - |
| Intel HD Graphics 4000 (Ivy Bridge Gen7) | Win 10 | 1.2 (10.18.10.4358) | float4:158(109), float:233(18.4) | 17.7, 100:21-25 | - |
| Intel Core i7-3770T (Ivy Bridge) | Win 10 | 1.2 (3.0.1.10891) | 82 (210) no FMA | 14, 100:15.7 | - |
| QUALCOMM Adreno 530 | Android 10 | 2.0 (Date: 04/09/19) | 166 (103) | 16.8 | - |

# details

* GFLOPS mad(): 1000 / x[msec] * 4[float] * 2[flops] * (64 * 16)[mad num] * 1024[width] * (1024 * 2)[height]
* bandwidth: 1000 / x[msec] * 4[bytes/uint] * 1024[width] * (1024 * 2)[height] * 3[planes]