This repository is a fork of the FFTW repo; it was created to perform speed optimization experiments for a specific ARM platform: Cavium Thunder X2.
It is supposed that the changes in this fork may also improve performance for other ARM platforms, especially if the CNTVCT_EL0 cycle counter is supported.

Below are charts, illustrating the measured speed of the FFTW library in two variants - before and after optimization, for 1d and 2d transforms of different sizes in the "in-place" mode.
The benchmarks were performed by the benchFFT framework (www.fftw.org/benchfft).

Hardware/software configuration:
* FFTW baseline verion: 3.3.8
* Cavium Thunder X2, 128 GB RAM (the tests where launched in single-thread mode)
* gcc 7.2.0, Linux ubuntu 4.11.3.15.cavium-dirty, FFTW 3.7.2rc2


![](https://github.com/aur-ml/fftw3/blob/aur_ml_specific/doc/benchfft_results/01_double-precision_real_1d_transforms_powers_of_2.png)

![](https://github.com/aur-ml/fftw3/blob/aur_ml_specific/doc/benchfft_results/02_double-precision_real_1d_transforms_non-powers_of_2.png)

![](https://github.com/aur-ml/fftw3/blob/aur_ml_specific/doc/benchfft_results/03_double-precision_real_2d_transforms_powers_of_2.png)

![](https://github.com/aur-ml/fftw3/blob/aur_ml_specific/doc/benchfft_results/04_double-precision_real_2d_transforms_non-powers_of_2.png)