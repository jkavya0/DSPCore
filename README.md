# DSPCore

My implementations of the basic concepts of digital signal processing in Python. I wrote these
while revising DSP for my Master's, to understand each topic by coding it and looking at the
result, rather than only reading the theory. Each script is small, covers one idea and produces
plots that show the effect.

Where it helps understanding, I implemented the algorithm myself and compared it with the
library version, for example the DFT against NumPy's FFT and my convolution against
`np.convolve`. For IIR filter design I used SciPy, because the focus there was on comparing
the filter types.

## Contents

### Signals (`signals/`)

- **Basic signals:** unit impulse, unit step, ramp, triangular, sine, cosine and rectangular
  sequences.
- **Sampling:** a continuous-time sine wave sampled above the Nyquist rate.
- **Sampling theorem:** a signal must be sampled at more than twice its highest frequency to
  be reconstructed.
- **Aliasing:** an 8 Hz sine sampled at 10 Hz. The samples fit a much lower frequency, so the
  original signal can't be recovered.
- **Quantization:** a sine quantized with 2 bits (4 levels), with the quantization error
  shown separately.

![Aliasing](docs/images/aliasing.png)

### Systems (`systems/`)

- **LTI systems:** the system y[n] = x[n] + 2x[n-1], with numerical tests for linearity and
  time invariance.
- **Convolution:** my own implementation of discrete convolution, checked against
  `np.convolve`.

### Transforms (`transforms/`)

- **DFT:** implemented directly from its definition and compared with NumPy's FFT.
- **DTFT:** evaluated on a dense frequency grid for a rectangular sequence, which shows the
  sinc-shaped magnitude and the linear phase.
- **FFT:** the spectrum of a test signal with NumPy's FFT, with the frequency axis in Hz.
- **STFT:** my own STFT with a Hann window and hop size, shown as a spectrogram of a signal
  where a second tone at 15 Hz starts halfway through.
- **Frequency analysis:** spectral leakage when a tone doesn't fall exactly on a DFT bin
  (5.5 Hz), how a Hann window reduces it, what zero-padding does and doesn't change, and a
  tone in noise.
- **Windowing:** the same tone analysed with rectangular, Hann and Hamming windows.

![Spectral leakage with and without a Hann window](docs/images/leakage_hann.png)

### Filters (`filters/`)

- **Window functions:** rectangular, Hann, Hamming and Blackman windows in time, and their
  spectra. The spectra show the trade-off between main-lobe width and side-lobe level that
  decides how a window performs in filter design and spectral analysis.
- **FIR design:** a 51-tap lowpass designed with the windowed-sinc method and a Hamming
  window, with its impulse response and frequency response.
- **Butterworth and Chebyshev:** lowpass, highpass and bandpass filters applied to a signal
  with components at 5, 50 and 120 Hz. Butterworth has a flat passband, Chebyshev Type I has
  ripple in the passband and a steeper transition, and Chebyshev Type II has its ripple in
  the stopband. The scripts plot the filtered signals, their spectra and the magnitude and
  phase responses.

![Window spectra](docs/images/window_spectra.png)

![FIR lowpass frequency response](docs/images/fir_lowpass_response.png)

## Running the scripts

```bash
pip install -r requirements.txt
python -m signals.aliasing
python -m transforms.frequency_analysis
python -m filters.chebyshev
```

Run them from the repository root with `python -m`, because some scripts import from other
folders.
