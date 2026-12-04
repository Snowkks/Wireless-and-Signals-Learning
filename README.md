# Wireless-and-Signals-Learning

A learning journal in code: I'm learning wireless signal processing, and building a small interactive tool for every concept along the way.
---

## Modules

The modules follow my learning syllabus of 13 sections and 82 topics, from math foundations to wireless security.

| # | Section | What it covers | Status |
|---|---|---|---|
| 1 | Signals and systems | Sampling, aliasing, the frequency domain and the Fourier transform, decibels, convolution and filters | In progress |
| 2 | Digital signal processing | Practical signal tools: spectrograms, smoothing, resampling, quantization and matched filters | Not started |
| 3 | Communication basics | How a link works end to end: transmitter, channel and receiver, bandwidth, noise, error rates and capacity | Not started |
| 4 | Digital modulation | How bits become radio waves: PSK and QAM, pulse shaping, synchronization, OFDM, spread spectrum and LoRa | Not started |
| 5 | Wireless channel | What the air does to a signal: path loss, multipath fading, Doppler, and measuring the channel (CSI) | Not started |
| 6 | Receiver techniques | How receivers recover data: detection, equalization, diversity and error-correcting codes | Not started |
| 7 | Multiple antennas and access | How many devices and antennas share the air: TDMA, CDMA and OFDMA, Wi-Fi's CSMA/CA, MIMO and beamforming | Not started |
| 8 | Standards and IoT radios | Real systems: Wi-Fi, Bluetooth, Zigbee, LoRa, cellular, and radio regulation in Japan | Not started |
| 9 | Wireless networking | The layers above the radio: MAC protocols, throughput and latency, mesh networks, MQTT and CoAP | Not started |
| 10 | Wireless security | Wi-Fi security and common attacks, then physical-layer security: channel-based keys and impostor detection | Not started |
| 11 | Tools and skills | Python, MATLAB, Wireshark, software-defined radio, ESP32 CSI capture and Sionna | In progress |
| 12 | Machine learning for wireless | Signal classification, channel prediction and TinyML on microcontrollers | Not started |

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
