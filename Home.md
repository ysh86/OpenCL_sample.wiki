Welcome to the OpenCL_sample wiki!

# Benchmark

* GFLOPS mad(): 1000 / x[msec] * 4[float] * 2[flops] * (64 * 16)[mad num] * 1024[width] * (1024 * 2)[height]
* bandwidth: 1000 / x[msec] * 4[bytes/uint] * 1024[width] * (1024 * 2)[height] * 3[planes]

# Result

## OpenCL 1.2/3.0
| dGPU | OS | OCL (driver) | mad()[GFLOPS] (msec) | VRAM [GB/s] | PCIe [GB/s] | GFLOPS% (boost) | VRAM% |
|---------|----|--------------|----------------------|-------------|-------------|-----------------|-------|
| NVIDIA GeForce RTX 2060 Super | Win 11 24H2 | 3.0 (CUDA 576.52) | 6316 (2.72) | 364 | ? | 99 (88) | 81 |
| NVIDIA GeForce RTX 2060 Super | Win 10 | 1.2 (456.55) | 6339 (2.71) | 364 | ? | 99 (88) | 81 |
| NVIDIA GeForce GTX 1060 6GB | Win 10 | 1.2 (399.24) | 3506 (N/A) | 150 | ? | 88 (77) | 78 |
| NVIDIA GeForce GT 1030 | Win 10 | 1.2 (399.24) | 1073(16.0), 1000:1210(14.2) | 40 | 1.5 | 110 (92) | 83 |
| NVIDIA GeForce GT 710 | Win 10 | 1.2 (399.24) | 254(67.6) | 10 | ? | 69 | 78 |
| AMD Radeon RX 550 640SP | Win 11 24H2 | 2.1 (3444.0) | 1370 (12.5) | 86 | ? | 97 (90) | 89 |
| AMD Radeon RX 550 640SP | Win 10 | 2.0 (2841.19) | 1363 (12.6) | 84 | ? | 97 (89) | 88 |

| iGPU | OS | OCL (driver) | mad()[GFLOPS] (msec) | VRAM [GB/s] | pinned [GB/s] | GFLOPS% | VRAM% |
|---------|----|--------------|----------------------|-------------|-------------|-----------------|-------|
| Intel UHD Graphics 730 (Rocket Lake Gen12) | Win 11 24H2 | 3.0 (NEO 31.0.101.5334) | 393 (43.7) | 47 | - | 79 | 92 |
| Intel UHD Graphics 730 (Rocket Lake Gen12) | Win 11 | 3.0 (NEO 30.0.100.9805) | 393 (43.7) | 43 | - | 79 | 84 |
| Intel UHD Graphics 610 (Comet Lake Gen9.5) | Win 11 | 3.0 (NEO 30.0.100.9922) | 197 (87.0) | 25 | - | 98 | 49 |
| Intel Iris Plus Graphics 645 (Coffee Lake Gen9.5)| macOS | 1.2 (Jul  6 2020 11:56:19) | 744 (23.1) | 30 | - | 92 | 88 |
| Intel HD Graphics 530 (Skylake Gen9) | Win 10 | 3.0 (NEO 27.20.100.8935) | 374 (45.9) | 22 | - | 93 | 86 |
| Intel Iris Graphics 6100 (Broadwell Gen8) | macOS | 1.2 (Nov 13 2017 23:30:00) | 636 (N/A) | 12 | - | 75 | 47 |
| Intel Iris Graphics 5100 (Haswell Gen7.5) | macOS | 1.2 (Nov  9 2017 18:56:36) | 680 (N/A) | 18-19 | - | 97 | 72 |

| CPU | OS | OCL (driver) | mad()[GFLOPS] (msec) | VRAM [GB/s] | pinned [GB/s] | GFLOPS% (boost) | VRAM% |
|---------|----|--------------|----------------------|-------------|-------------|-----------------|-------|
| Intel Core i5-6500 (Skylake) | Win 10 | 2.0 (7.6.0.716) | 199 (86.3) no FMA | 19 | - | 49 (43) | 74 |

## OpenCL 1.2 (experimental)
| CPU/GPU | OS | OCL (driver) | mad()[GFLOPS] (msec) | VRAM [GB/s] | pinned [GB/s] | GFLOPS% (boost) | VRAM% |
|---------|----|--------------|----------------------|-------------|-------------|-----------------|-------|
| Intel HD Graphics 4000 (Ivy Bridge Gen7) | Win 10 | 1.2 (10.18.10.4358) | float4:158(109), float:233(18.4) | 17.7, 100:21-25 | - | 87 (79) | 90 |
| Intel Core i7-3770T (Ivy Bridge) | Win 10 | 1.2 (3.0.1.10891) | 82 (210) no FMA | 14, 100:15.7 | - | 41 (35) | 61 |
| QUALCOMM Adreno 530 | Android 10 | 2.0 (Date: 04/09/19) | 166 (103) | 16.8 | - | 64 (50) | 56 |


# GPU specs

| dGPU | GFLOPS (boost) | VRAM GB/s | Shared GB/s | [flops/fetch] | TDP [W]| memo |
|-----|----------------|-----------|-------------|---------------|------|-----|
| NVIDIA GeForce RTX 2060 Super             | 6397 (7181) | 448 | -    | 57   |175 | PCIe 3.0 x16: 15.75[GB/s]  |
| NVIDIA GeForce GTX 1060 6GB               | 3983 (4534) | 192 | 1992 | 83   |120 | PCIe 3.0 x16: 15.75[GB/s] |
| NVIDIA GeForce GT 1030                    | 972 (1166)  | 48  | -    | 81   |30 | PCIe 3.0 x4: 3.94[GB/s] |
| NVIDIA GeForce GT 710                     | 366.3       | 12.8| -    | 114  |19 | |
| AMD Radeon RX 550 640SP                   | 1408 (1523) | 96  | -    | 59   |50? | PCIe 3.0 x8: 7.88[GB/s] |

| iGPU | GFLOPS (boost) | VRAM GB/s | Shared GB/s | [flops/fetch] | TDP [W]| memo |
|-----|----------------|-----------|-------------|---------------|------|-----|
| Intel UHD Graphics 730 (Rocket Lake Gen12)  | 499.2       | 51.2| -    | 39 |65 | DDR4-3200 |
| Intel UHD Graphics 610 (Comet Lake Gen9.5)  | 201.6       | 51.2| -    | 15.75|58 | DDR4-3200 (実効帯域は半分かもしれない) |
| Intel Iris Plus Graphics 645 (Coffee Lake Gen9.5) | 806.4 | 34.1| -    | 94.6 |15 | |
| Intel HD Graphics 530 (Skylake Gen9)      | 403.2       | 25.6| -    | 63   |65 | DDR3 25.6[GB/s], DDR4 34.1[GB/s] |
| Intel Iris Graphics 6100 (Broadwell Gen8) | 844.8       | 25.6| -    | 132  |28 | |
| Intel Iris Graphics 5100 (Haswell Gen7.5) | 704         | 25.6| -    | 110  |28 | |

| CPU | GFLOPS (boost) | VRAM GB/s | Shared GB/s | [flops/fetch] | TDP [W]| memo |
|-----|----------------|-----------|-------------|---------------|------|-----|
| Intel Core i5-6500 (Skylake)              | 409.6 (460.8) | 25.6 | - | 64   |65 | DDR3 25.6[GB/s], DDR4 34.1[GB/s] |
| AMD Ryzen 5 5600X (Zen 3)                 | 710.4 (883.2) | 51.2 | - | 55.5 |65 | |
| Intel Core i5-11400 (Rocket Lake-S)       | 499.2 (806.4) | 51.2 | - | 39.0 |65 | |

ELSA GeForce RTX 2060 Super S.A.C
------------------------------------
Turing CC7.5

### GFLOPS
* 2176[cores] * 1.470[GHz] * 2[flops/clock] = 6.397[TFLOPS]
* 2176[cores] * 1.650[GHz(Boost)] * 2[flops/clock] = 7.181[TFLOPS]
### memory
* Global 256[bit] * 7[GHz] * 2[DDR] = 448[GB/s]
### ratio = flops:bandwidth
* Global 6397[GFLOPS] : 448/4[Gfloat/s] = 57[flops/float fetch]

ZOTAC 1060 AMP
------------------------------------
Pascal CC6.1

### GFLOPS
* 1280[cores] * 1.556[GHz] * 2[flops/clock] = 3.983[TFLOPS]
* 1280[cores] * 1.771[GHz(Boost)] * 2[flops/clock] = 4.534[TFLOPS]
### memory
* Global 192[bit] * 4[GHz] * 2[DDR] = 192[GB/s]
* Shared 1.556[Gfloat/s] * 32[banks] * 10[SMs] * 4[bytes/float] = 1992[GB/s]
### ratio = flops:bandwidth
* Global 3983[GFLOPS] : 192/4[Gfloat/s] = 83[flops/float fetch]
* Shared 3983[GFLOPS] : 1992/4[Gfloat/s] = 8[flops/float fetch]

MSI GT 1030 2G LP OC (just 1/4)
----------------------------
Pascal CC6.1 (GP108-300)

### GFLOPS
* 384[cores] * 1.265[GHz] * 2[flops/clock] = 0.972[TFLOPS]
* 384[cores] * 1.518[GHz(Boost)] * 2[flops/clock] = 1.166[TFLOPS]
### memory
* Global 64[bit] * 3.003[GHz] * 2[DDR] = 48[GB/s]
### ratio = flops:bandwidth
* Global 972[GFLOPS] : 48/4[Gfloat/s] = 81[flops/float fetch]

MSI GT 710 2GD3H LP (about 1/12)
------------------------------
Kepler CC3.5 (GK208)

### GFLOPS
* 192[cores] * 0.954[GHz] * 2[flops/clock] = 0.3663[TFLOPS]
### memory
* Global 64[bit] * 0.800[GHz] * 2[DDR] = 12.8[GB/s]
### ratio = flops:bandwidth
* 366.3[GFLOPS] / (12.8[GB/s] / sizeof(float)) = 114[flops/float]

RD-RX550-E2GB/OC
----------------------------
Baffin LE (Polaris 12, GCN 1.3 4th gen)

### GFLOPS
* 640[cores] * 1.100[GHz] * 2[flops/clock] = 1.408[TFLOPS]
* 640[cores] * 1.190[GHz(Boost)] * 2[flops/clock] = 1.523[TFLOPS]
### memory
* Global 128[bit] * 3.000[GHz] * 2[DDR] = 96[GB/s]
### ratio = flops:bandwidth
* Global 1408[GFLOPS] : 96/4[Gfloat/s] = 59[flops/float fetch]

MacBook Pro (13-inch, 2019, Two Thunderbolt 3 ports)
------------------------------------------------
* CPU: Coffee Lake i5-8257U 4C8T @ 1.4GHz(3.9GHz), 34.1[GB/s]
* GPU: Iris Plus Graphics 645 gen9.5
    * 48[EU] * 2[FPU/EU] * 4[SIMD/FPU] * 2[OPs(MAD)/clock] * 1.05 GHz = 806.4[GFLOPS]
    * 806.4[GFLOPS] / (34.1[GB/s] / sizeof(float)) = 94.6 [flops/float]

MacBook Pro (Retina, 13-inch, Early 2015)
------------------------------------------------
* CPU: Broadwell i5-5287U 2C4T @ 2.9GHz(3.3GHz), 25.6[GB/s]
* GPU: Iris Graphics 6100 gen8
    * 48[EU] * 2[FPU/EU] * 4[SIMD/FPU] * 2[OPs(MAD)/clock] * 1.10 GHz = 844.8[GFLOPS]
    * 844.8[GFLOPS] / (25.6[GB/s] / sizeof(float)) = 132 [flops/float]

MacBook Pro (Retina, 13-inch, Late 2013)
-----------------------------------------------
* CPU: Haswell i5-4258U 2C4T @ 2.4GHz(2.9GHz), 25.6[GB/s]
* GPU: Iris Graphics 5100 gen7.5
    * 40[EU] * 2[FPU/EU] * 4[SIMD/FPU] * 2[OPs(MAD)/clock] * 1.10GHz = 704[GFLOPS]
    * 704[GFLOPS] / (25.6[GB/s] / sizeof(float)) = 110 [flops/float]

Desktop (2022/10)
---------------------------------------------------
* CPU: Rocket Lake-S i5-11400 6C12T @ 2.60GHz(4.20-4.40GHz), 51.2[GB/s]
    * 6[cores] * 2[ports] * (256 / 32)[AVX2] * 2[OPs(FMA)/clock] * 2.6 GHz = 499.2[GFLOPS]
    * 6[cores] * 2[ports] * (256 / 32)[AVX2] * 2[OPs(FMA)/clock] * 4.2 GHz = 806.4[GFLOPS]
    * 499.2[GFLOPS] / (51.2[GB/s] / sizeof(float)) = 39.0[flops/float]
* GPU: UHD Graphics 730 gen12 (Xe SIMT scalar)
    * 24[EU] * 2[FPU/EU] * 4[SIMD/FPU] (=192) * 2[OPs(MAD)/clock] * 1.30 GHz = 499.2[GFLOPS]
    * 499.2[GFLOPS] / (51.2[GB/s] / sizeof(float)) = 39.0[flops/float]

Desktop (2021/1)
---------------------------------------------------
* CPU: Zen3 Ryzen 5 5600X 6C12T @ 3.7GHz(4.6GHz), 51.2[GB/s]
    * 6[cores] * 2[ports] * (256 / 32)[AVX2] * 2[OPs(FMA)/clock] * 3.7 GHz = 710.4[GFLOPS]
    * 6[cores] * 2[ports] * (256 / 32)[AVX2] * 2[OPs(FMA)/clock] * 4.6 GHz = 883.2[GFLOPS]
    * 710.4[GFLOPS] / (51.2[GB/s] / sizeof(float)) = 55.5[flops/float]

Desktop (2021/10)
---------------------------------------------------
* CPU: Comet Lake Celeron G5905 2C2T @ 3.50GHz, 51.2[GB/s]
    * 2[cores] * 2[ports] * (128 / 32)[SSE2] * 1[OPs/clock] * 3.5 GHz = 56.0[GFLOPS]
* GPU: UHD Graphics 610 gen9.5 (SIMT scalar)
    * 12[EU] * 2[FPU/EU] * 4[SIMD/FPU] (=96) * 2[OPs(MAD)/clock] * 1.05 GHz = 201.6[GFLOPS]
    * 201.6[GFLOPS] / (51.2[GB/s] / sizeof(float)) = 15.75[flops/float]

Desktop (2017/1)
---------------------------------------------------
* CPU: Skylake i5-6500 4C4T @ 3.20GHz(3.60GHz), 25.6[GB/s](Max 34.1[GB/s])
    * 4[cores] * 2[ports] * (256 / 32)[AVX2] * 2[OPs(FMA)/clock] * 3.2 GHz = 409.6[GFLOPS]
    * 4[cores] * 2[ports] * (256 / 32)[AVX2] * 2[OPs(FMA)/clock] * 3.6 GHz = 460.8[GFLOPS]
    * 409.6[GFLOPS] / (25.6[GB/s] / sizeof(float)) = 64.0[flops/float]
* GPU: HD Graphics 530 gen9 (SIMT scalar)
    * 24[EU] * 2[FPU/EU] * 4[SIMD/FPU] (=192) * 2[OPs(MAD)/clock] * 1.05 GHz = 403.2[GFLOPS]
    * 403.2[GFLOPS] / (25.6[GB/s] / sizeof(float)) = 63.0[flops/float]

------------------------------------------------------------
(experimental)

Desktop Sub (2013)
---------------------------------------------------
* CPU: Ivy Bridge i3-3225 2C4T @ 3.30GHz, i7-3770T 4C8T @ 2.50-3.70GHz, 25.6[GB/s]
    * 2[cores] * 2[ports] * (256 / 32)[AVX] * 1[OPs(Mul or Add)/clock] * 3.3 GHz = 105.6[GFLOPS]
    * 105.6[GFLOPS] / (25.6[GB/s] / sizeof(float)) = 16.5[flops/float]
    * 4[cores] * 2[ports] * (256 / 32)[AVX] * 1[OPs(Mul or Add)/clock] * 2.5 GHz = 160.0[GFLOPS]
    * 4[cores] * 2[ports] * (256 / 32)[AVX] * 1[OPs(Mul or Add)/clock] * 3.09 GHz = 197.8[GFLOPS]
    * 4[cores] * 2[ports] * (256 / 32)[AVX] * 1[OPs(Mul or Add)/clock] * 3.7 GHz = 236.8[GFLOPS]
    * 236.8[GFLOPS] / (25.6[GB/s] / sizeof(float)) = 37.0[flops/float]
* GPU: HD Graphics 4000 gen7 (vector)
    * 16[EU] * 2[FPU/EU] * 4[SIMD/FPU] (=128) * 2[OPs(MAD)/clock] * 1.05 GHz = 268.8[GFLOPS]
    * 268.8[GFLOPS] / (25.6[GB/s] / sizeof(float)) = 42.0[flops/float]
    * 16[EU] * 2[FPU/EU] * 4[SIMD/FPU] (=128) * 2[OPs(MAD)/clock] * 1.15 GHz = 294.4[GFLOPS]
    * 294.4[GFLOPS] / (25.6[GB/s] / sizeof(float)) = 46.0[flops/float]

Google Pixel (2016)
---------------------------------------------------
Qualcomm Snapdragon 821
* CPU: Kryo 2×2.15[GHz] + 2×1.6[GHz], LPDDR4 64bit 1866[MHz] = 29.8[GB/s]
* GPU: Adreno 530
    * 256[ALUs] * 2[OPs(MAD)/clock] * 0.51[GHz] = 261.1[GFLOPS]
    * 256[ALUs] * 2[OPs(MAD)/clock] * 0.65[GHz] = 332.8[GFLOPS]
    * 332.8[GFLOPS] / (29.8[GB/s] / sizeof(float)) = 45[flops/float]
