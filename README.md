# A Polynomial Curve Fitting of Bioimpedance Data for Parameter Estimation of the Cole-Impedance Model

MATLAB and Arduino code for estimating the Cole-impedance model parameters R∞, R1 and α by
fitting a second-order polynomial to bioimpedance data in the Nyquist plane. No initial
values and no iterative optimization are needed.

The code accompanies the paper:

> M. Simić, T. J. Freeborn, F. Seoane, and O. Kanoun, "A Polynomial Curve Fitting of
> Bioimpedance Data for Parameter Estimation of the Cole-Impedance Model," *2024 International
> Workshop on Impedance Spectroscopy (IWIS)*, Chemnitz, Germany, 2024, pp. 22-27.
> https://doi.org/10.1109/IWIS63047.2024.10847084

## Method

1. A parabola is fitted by least squares to the measured data, with X = −Im{Z} > 0:
   `X = p1*R^2 + p2*R + p3`.
2. The roots of the parabola are its intersections with the R axis. The smaller root gives
   R∞, and the difference between the roots gives R1.
3. The vertex (Rc, Xc) of the parabola gives α:
   `alpha = (4/pi)*atan(2*Xc/R1)`.

The capacitance C is not estimated in this code.

## Repository structure

| File | Content |
|---|---|
| `matlab_main.m` | Synthetic dataset, polynomial fit, parameter estimation and plot |
| `arduino_main.ino` | Microcontroller implementation with the same dataset stored in the sketch |
| `CITATION.cff` | Citation metadata |
| `LICENSE` | MIT License |

## Dataset

Both programs use the same synthetic dataset: R∞ = 84.4 Ω, R1 = 39.2 Ω, C = 2.31 µF,
α = 0.747, with 256 logarithmically spaced points from 3 kHz to 1 MHz and uniform random
noise of ±0.25 % (fixed seed).

## Usage

**MATLAB:** run `matlab_main.m`; no toolboxes are used.

**Arduino:** open `arduino_main.ino` (the Arduino IDE offers to create a folder for it;
accept), upload it and open the Serial Monitor at 115200 baud. No external libraries are
required. The arrays take about 16 kB of RAM on boards with a 64-bit `double` and about 8 kB
on boards with a 32-bit `double`, so boards such as the Arduino Uno cannot run the sketch.

In the Arduino output, `Rs` is R∞ and `Rp` is R1. The printed execution time includes the
time needed for serial printing.

## Expected output

| Parameter | Set | Estimated |
|---|---|---|
| R∞ (Ω) | 84.40 | 82.84 |
| R1 (Ω) | 39.20 | 42.52 |
| α | 0.747 | 0.71 |

On boards with a 32-bit `double`, the Arduino estimates differ slightly
(R∞ = 82.80 Ω, R1 = 42.61 Ω).

## Using your own data

In the Arduino sketch, replace the arrays `R` and `X` (Ω) and set `N` to the number of points.
`X` is entered as Im{Z}, i.e. with negative values; the sketch changes the sign.

## Citation

If you use this code, please cite the paper:

```bibtex
@inproceedings{Simic2024Polynomial,
  author    = {Simi{\'c}, Mitar and Freeborn, Todd J. and Seoane, Fernando and Kanoun, Olfa},
  title     = {A Polynomial Curve Fitting of Bioimpedance Data for Parameter Estimation of the Cole-Impedance Model},
  booktitle = {2024 International Workshop on Impedance Spectroscopy (IWIS)},
  address   = {Chemnitz, Germany},
  year      = {2024},
  pages     = {22--27},
  isbn      = {979-8-3315-0762-6},
  doi       = {10.1109/IWIS63047.2024.10847084}
}
```

## License

The code is released under the MIT License, see [LICENSE](LICENSE).
