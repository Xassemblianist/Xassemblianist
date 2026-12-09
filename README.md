### Ömer Kaan Yılmaz

I work on C++ ports of weather models for CPUs and NVIDIA GPUs.

- **[CPPWRF](https://github.com/Xassemblianist/CPPWRF)** ports WRF-ARW 4.8.0. On verified configurations, CPU and CUDA FP64 are bit-identical to WRF real*8, and the FP32 identity builds are bit-identical to WRF real*4. The [verification page](https://cppwrf.org/verification.html) documents the reference builds and cases.
- **[CPPMPAS](https://github.com/Xassemblianist/CPPMPAS)** ports MPAS-Atmosphere 8.4.2 in FP64 only. Its CPU and CUDA results are bit-identical to the single-rank Fortran reference on verified configurations.
- **[devlibm](https://github.com/Xassemblianist/devlibm)** reproduces selected glibc 2.41 libm and libmvec results on the host and on CUDA.

Comparing against the original models also turned up bugs in WRF and MPAS themselves, submitted upstream with fixes.
Developed with help from AI coding assistants.

[Contact](mailto:omer@cppwrf.org) · [Sponsor](https://github.com/sponsors/Xassemblianist)
