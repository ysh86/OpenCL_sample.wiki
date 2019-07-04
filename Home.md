Welcome to the OpenCL_sample wiki!

# Result

## OpenCL 1.2
| CPU/GPU | OS | OCL (driver) | mad()[GFLOPS] | VRAM [GB/s] | PCIe [GB/s] |
|---------|----|--------------|---------------|-------------|-------------|
| NVIDIA GeForce GTX 1060 6GB | Win 10 | 1.2 (399.24) | 3506 | 150 | ? |
| NVIDIA GeForce GT 1030 | Win 10 | 1.2 (???.??) | 1200 | 40 | 1.5 |
| AMD Radeon RX 550 640SP | Win 10 | 2.0 (2841.19) | 1367 | 84 | ? |
| Intel Iris Graphics 5100 (Haswell Gen7.5) | macOS | 1.2 (Nov  9 2017 18:56:36) | 680 | 18-19 | - |
| Intel Iris Graphics 6100 (Broadwell Gen8) | macOS | 1.2 (Nov 13 2017 23:30:00) | 636 | 12 | - |
| Intel HD Graphics 530 (Skylake Gen9) | Win 10 | 2.0 (NEO 25.20.100.6373) | 375 | 20 | - |
| Intel Core i5-6500 (Skylake) | Win 10 | 2.0 (7.6.0.716) | 198??? | 16 | - |

# details

* GFLOPS mad(): 1000 / x[msec] * 4[float] * 2[flops] * (64 * 16)[mad num] * 1024[width] * (1024 * 2)[height]
* bandwidth: 1000 / x[msec] * 4[bytes/uint] * 1024[width] * (1024 * 2)[height] * 3[planes]