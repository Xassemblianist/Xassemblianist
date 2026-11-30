### Hi, I'm Ömer Kaan Yılmaz

I build GPU ports of weather models whose results are **bit-identical** to the original Fortran models: every
variable, every output time, tolerance 0.

- **[CPPWRF](https://github.com/Xassemblianist/CPPWRF)**: C++20/CUDA port of WRF-ARW 4.8.0. FP64 matches WRF real\*8 and
  the FP32 identity build matches WRF's default real\*4 build, on the CPU and on NVIDIA GPUs. Site:
  [cppwrf.org](https://cppwrf.org).
- **[CPPMPAS](https://github.com/Xassemblianist/CPPMPAS)**: the same approach for MPAS-Atmosphere 8.4.2.
- **[devlibm](https://github.com/Xassemblianist/devlibm)**: glibc 2.41 libm/libmvec results, bit for bit, on CUDA GPUs.

The comparison against the original models has also found bugs in WRF itself, submitted upstream with fixes.
Developed with help from AI coding assistants.

If this work is useful to you, you can [sponsor it](https://github.com/sponsors/Xassemblianist).
