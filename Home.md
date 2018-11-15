This repository is a fork of the FFTW repo; it was created to perform speed optimization experiments for a specific ARM platform: Cavium/Marvell Thunder X2.
It is supposed that the changes in this fork may also improve performance for other ARM platforms, especially if the CNTVCT_EL0 cycle counter is supported.

Performance comparison tests:

* [BenchFFT tests](https://github.com/aur-ml/fftw3/wiki/BenchFFT-performance-comparison-tests)
* [gearshifft tests](https://github.com/aur-ml/fftw3/wiki/gearshifft-performance-comparison-tests)