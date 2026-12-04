# Wireless-and-Signals-Learning

A learning journal in code: I'm learning wireless signal processing, and building a small interactive tool for every concept along the way.
---

## Modules

| # | Module | What it shows | Key idea | Status |
|---|---|---|---|---|
| 01 | **Phasor explorer** | A complex-number arrow spinning at frequency *f*, drawing its sine and cosine shadows in real time. Type a frequency to change the spin. | $z(t) = e^{j2\pi f t}$: a sine wave is the shadow of a spinning arrow | Done |
| 02 | **Sampling explorer** | A real 5 Hz wave and the snapshots a computer takes of it. Type a sample rate and watch the samples follow the wave, vanish, or turn into a fake wave. | $x[n] = \sin(2\pi f\, n\, T_s)$, $T_s = 1/f_s$ | Done |
| 03 | **Aliasing map** | Every frequency at once: which ones a given sample rate captures correctly, and which fold back as fake frequencies. | Nyquist: $f_s > 2f$; aliases fold at $f_s/2$ | Done |
| 04 | **FFT explorer** | Three sine waves mixed into one messy signal, then separated again with the FFT. | $X[k] = \sum_n x[n]\,e^{-j2\pi kn/N}$ | Spectrum done, filtering in progress |


## Running it

```bash
pip install numpy matplotlib ipympl jupyterlab
jupyter lab
```

The interactive modules (text boxes and animation) use the live `%matplotlib widget` backend from `ipympl`. On GitHub the notebooks display as static pages, so the interactive parts only work when run locally.

---

## Roadmap

The modules follow a structured syllabus, from foundations to my target area:

| Stage | Planned modules |
|---|---|
| **1. Foundations** | phasors ✓, sampling ✓, aliasing ✓, FFT ✓, decibels |
| **2. Signals to radio** | filters, convolution and multipath echoes, modulation (BPSK/QPSK/QAM) with BER curves, pulse shaping, OFDM |
| **3. The wireless channel** | Rayleigh fading and Doppler, channel estimation, CSI |
| **4. Physical-layer security** | channel-based key generation, impostor (spoofing) detection, jamming detection, ML-based detectors |
| **5. Hardware** | real CSI from ESP32 boards, keys from a real channel, an on-device (TinyML) detector |

---

## Main references

- [PySDR: A Guide to SDR and DSP using Python](https://pysdr.org)
- S. W. Smith, [*The Scientist and Engineer's Guide to Digital Signal Processing*](https://www.dspguide.com)
- A. Downey, [*Think DSP*](https://greenteapress.com/wp/think-dsp/)
- D. Tse and P. Viswanath, [*Fundamentals of Wireless Communication*](https://web.stanford.edu/~dntse/wireless_book.html)
- BetterExplained, [A Visual, Intuitive Guide to Imaginary Numbers](https://betterexplained.com/articles/a-visual-intuitive-guide-to-imaginary-numbers/)

---
