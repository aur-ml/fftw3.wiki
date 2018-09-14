Below are charts, illustrating the measured speed of the FFTW library in two versions - before and after optimization, for 1d and 2d transforms of different sizes in the "in-place" mode.
The benchmarks were performed by the benchFFT framework (www.fftw.org/benchfft).

Hardware/software configuration:
* Cavium Thunder X2 T99, 112 cores, 128 GB RAM (the tests where launched in single-thread mode)
* gcc 7.2.0, Linux ubuntu 4.11.3.15.cavium-dirty, FFTW 3.7.2rc2

![](https://drive.google.com/open?id=1g9_BHkG98RJB0EUvmS8ALky-QRfa6HsL)
![](https://drive.google.com/open?id=1XOa_J0d8z0hh1NQ6x6az_Z4PHyh4H8RZ)