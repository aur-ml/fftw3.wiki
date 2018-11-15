Below are charts, illustrating the measured speed of the FFTW library in two variants - before and after optimization, for 1d and 2d transforms of different sizes in the "in-place" mode.
The benchmarks were performed by the gearshifft framework (https://arxiv.org/abs/1702.00629).

Hardware/software configuration:
* FFTW baseline verion: 3.3.8
* Cavium Thunder X2, 128 GB RAM (the tests where launched in single-thread mode)
* gcc 7.2.0, Linux ubuntu 4.11.3.15.cavium-dirty, FFTW 3.7.2rc2


![](https://github.com/aur-ml/fftw3/blob/aur_ml_specific/doc/gearshifft_results/01_gs_double-precision_real_1d_transforms_powers_of_2.png)

![](https://github.com/aur-ml/fftw3/blob/aur_ml_specific/doc/gearshifft_results/02_gs_double-precision_real_1d_transforms_non-powers_of_2.png)

![](https://github.com/aur-ml/fftw3/blob/aur_ml_specific/doc/gearshifft_results/03_gs_double-precision_real_2d_transforms_powers_of_2.png)

![](https://github.com/aur-ml/fftw3/blob/aur_ml_specific/doc/gearshifft_results/04_gs_double-precision_real_2d_transforms_non-powers_of_2.png)