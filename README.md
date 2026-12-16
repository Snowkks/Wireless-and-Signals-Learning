# Wireless-and-Signals-Learning

I'm learning wireless signal processing, and building a small visualized for concept along the way.
---

![Project Screenshot](Assets/phasor.gif)

## Modules

This project follows my learning journey in wireless signal processing. New modules will be added as I progress.

| # | Section | What it covers | Status |
|---|---|---|---|
| 1 | Signals and systems | Sampling, aliasing, the frequency domain and the Fourier transform, decibels, convolution and filters | Finished |
| 2 | Digital signal processing | Window functions, spectrograms, power spectral density, filter analysis, noise reduction, resampling, quantization, correlation and matched filters | in Progress |

## Running it

```bash
pip install numpy matplotlib ipympl jupyterlab
jupyter lab
```

Some interactive modules (text boxes and animation) use the live `%matplotlib widget` backend from `ipympl`. On GitHub the notebooks display as static pages, so the interactive parts only work when run locally.

---

## Main references

- [PySDR: A Guide to SDR and DSP using Python](https://pysdr.org)
- S. W. Smith, [*The Scientist and Engineer's Guide to Digital Signal Processing*](https://www.dspguide.com)
- A. Downey, [*Think DSP*](https://greenteapress.com/wp/think-dsp/)
- D. Tse and P. Viswanath, [*Fundamentals of Wireless Communication*](https://web.stanford.edu/~dntse/wireless_book.html)
- BetterExplained, [A Visual, Intuitive Guide to Imaginary Numbers](https://betterexplained.com/articles/a-visual-intuitive-guide-to-imaginary-numbers/)

---
