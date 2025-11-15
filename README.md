# Morse Code Live Audio Detection and Translation System

A real-time, offline Morse code detection and translation system designed to process live audio input with robust handling of real-world signal conditions including noise, interference, variable speed, tone, and volume levels.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technical Architecture](#technical-architecture)
- [Challenges Addressed](#challenges-addressed)
- [Technology Stack](#technology-stack)
- [System Requirements](#system-requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Performance Considerations](#performance-considerations)
- [Development Roadmap](#development-roadmap)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

This system provides real-time Morse code detection and translation from live audio streams. It is designed for workplace implementation where reliable, offline operation is critical. The system automatically adapts to varying signal conditions including:

- **Signal-to-Noise Ratio (SNR)** variations
- **Spectral interference** from other signals
- **Variable tone frequencies** (typically 600-1000 Hz)
- **Speed variations** (5-50+ WPM)
- **Volume fluctuations** (automatic gain control)

The system processes audio in real-time, making it suitable for live monitoring applications where immediate translation is required.

## ✨ Features

### Core Capabilities
- **Real-time Audio Processing**: Continuous monitoring of audio input with low-latency processing
- **Automatic Detection**: No manual configuration required - system adapts to signal characteristics
- **Robust Noise Handling**: Advanced filtering and noise reduction algorithms
- **Adaptive Speed Detection**: Automatically detects and adjusts to Morse code transmission speed
- **Frequency Analysis**: Detects and tracks carrier frequency even with interference
- **Volume Normalization**: Automatic gain control for consistent processing
- **Error Correction**: Intelligent character and word boundary detection with confidence scoring

### Technical Features
- **Offline Operation**: No internet connection required
- **Cross-platform Support**: Works on Windows, Linux, and macOS
- **Configurable Parameters**: Adjustable thresholds and processing parameters
- **Visual Feedback**: Real-time waveform and detection visualization (optional)
- **Logging**: Comprehensive logging of detected signals and translations

## 🏗️ Technical Architecture

### System Pipeline

```
┌─────────────────────────────────────────────────────────────┐
│                    Audio Input Layer                         │
│  • Microphone Input (Real-time)                              │
│  • File Input (Batch Processing)                            │
│  • Stream Input (Network Audio)                              │
└──────────────────────┬──────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│              Pre-processing Pipeline                         │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ 1. Noise Reduction                                    │   │
│  │    • Spectral Subtraction                            │   │
│  │    • Wiener Filtering                                │   │
│  │    • Adaptive Noise Gate                             │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ 2. Bandpass Filtering                                │   │
│  │    • Butterworth/Chebyshev Filter                   │   │
│  │    • Typical Range: 400-1200 Hz                       │   │
│  │    • Adaptive Frequency Tracking                     │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ 3. Normalization                                      │   │
│  │    • RMS-based Automatic Gain Control (AGC)          │   │
│  │    • Peak Detection and Limiting                     │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ 4. Spectral Interference Removal                     │   │
│  │    • FFT-based Frequency Analysis                    │   │
│  │    • Notch Filtering for Interfering Tones           │   │
│  │    • Frequency Domain Masking                        │   │
│  └──────────────────────────────────────────────────────┘   │
└──────────────────────┬──────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│           Morse Code Detection Engine                        │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ 1. Tone Detection                                     │   │
│  │    • Short-Time Fourier Transform (STFT)             │   │
│  │    • Peak Frequency Detection                        │   │
│  │    • Frequency Tracking (Kalman Filter)              │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ 2. Timing Analysis                                    │   │
│  │    • Envelope Detection (Hilbert Transform)          │   │
│  │    • Onset Detection                                 │   │
│  │    • Duration Measurement                            │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ 3. Speed Detection                                    │   │
│  │    • Statistical Analysis of Dot/Dash Durations      │   │
│  │    • Adaptive Threshold Calculation                  │   │
│  │    • WPM (Words Per Minute) Estimation               │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ 4. Signal Quality Assessment                          │   │
│  │    • SNR Estimation                                  │   │
│  │    • Confidence Scoring                              │   │
│  │    • Quality Metrics                                 │   │
│  └──────────────────────────────────────────────────────┘   │
└──────────────────────┬──────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│              Decoding Engine                                  │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ 1. Symbol Classification                              │   │
│  │    • Dit (Dot) vs Dah (Dash) Classification          │   │
│  │    • Adaptive Timing Thresholds                       │   │
│  │    • Machine Learning (Optional)                      │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ 2. Character Boundary Detection                       │   │
│  │    • Inter-symbol Gap Analysis                       │   │
│  │    • Character Pattern Matching                      │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ 3. Word Boundary Detection                            │   │
│  │    • Inter-character Gap Analysis                    │   │
│  │    • Word Pattern Recognition                        │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ 4. Error Correction                                   │   │
│  │    • Dictionary Lookup                               │   │
│  │    • Pattern Matching                                │   │
│  │    • Confidence-based Filtering                      │   │
│  └──────────────────────────────────────────────────────┘   │
└──────────────────────┬──────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│           Translation & Output Layer                        │
│  • Morse Code to Text Conversion                            │
│  • Confidence Scoring per Character/Word                    │
│  • Real-time Display/Streaming                              │
│  • Logging and Storage                                      │
│  • API/Interface for Integration                            │
└─────────────────────────────────────────────────────────────┘
```

### Key Algorithms

#### 1. **Frequency Detection (Tone Analysis)**
- **STFT (Short-Time Fourier Transform)**: Sliding window FFT to track frequency over time
- **Peak Detection**: Identify dominant frequency in each time window
- **Frequency Tracking**: Kalman filter or moving average to smooth frequency estimates
- **Adaptive Bandwidth**: Adjust filter bandwidth based on detected frequency

#### 2. **Timing Analysis (Speed Detection)**
- **Envelope Detection**: Extract amplitude envelope using Hilbert transform or RMS
- **Onset Detection**: Identify start/stop times of Morse elements
- **Duration Histogram**: Build statistical model of dot/dash durations
- **Adaptive Thresholds**: Calculate dot/dash thresholds from observed durations
  - Typical ratio: Dash = 3× Dot duration
  - Inter-symbol gap = 1× Dot duration
  - Inter-character gap = 3× Dot duration
  - Inter-word gap = 7× Dot duration

#### 3. **Noise Reduction**
- **Spectral Subtraction**: Estimate noise spectrum and subtract from signal
- **Wiener Filtering**: Optimal filtering based on SNR estimation
- **Adaptive Noise Gate**: Suppress signal below noise floor threshold

#### 4. **Interference Removal**
- **FFT Analysis**: Identify interfering frequencies
- **Notch Filtering**: Remove specific interfering tones
- **Frequency Masking**: Zero out interfering frequency bins in FFT domain

## 🎯 Challenges Addressed

### 1. Signal-to-Noise Ratio (SNR)
**Problem**: Low SNR makes it difficult to distinguish Morse code from background noise.

**Solutions**:
- **Spectral Subtraction**: Estimate noise during quiet periods and subtract from signal
- **Wiener Filtering**: Optimal filter design based on estimated SNR
- **Adaptive Thresholding**: Adjust detection thresholds based on measured SNR
- **Noise Gating**: Suppress signal below adaptive noise floor

**Implementation Notes**:
- Continuously estimate noise floor during gaps
- Use median filtering to robustly estimate noise statistics
- Apply frequency-dependent SNR estimation for better performance

### 2. Spectral Interference
**Problem**: Other signals in the same frequency band can interfere with Morse code detection.

**Solutions**:
- **FFT-based Analysis**: Identify interfering frequencies using spectral analysis
- **Notch Filtering**: Apply narrow-band notch filters to remove interfering tones
- **Frequency Domain Masking**: Zero out interfering frequency bins
- **Adaptive Frequency Tracking**: Lock onto strongest Morse code frequency

**Implementation Notes**:
- Use high-resolution FFT (4096+ points) for frequency analysis
- Implement frequency tracking to follow Morse code carrier even with interference
- Consider multi-tone detection if multiple Morse signals present

### 3. Variable Tone Frequency
**Problem**: Morse code can be transmitted at different carrier frequencies (typically 600-1000 Hz).

**Solutions**:
- **Wide Bandpass Filter**: Initial filter covering typical range (400-1200 Hz)
- **Frequency Detection**: Use STFT to detect actual carrier frequency
- **Adaptive Filtering**: Adjust bandpass filter to detected frequency
- **Multi-band Processing**: Process multiple frequency bands in parallel (optional)

**Implementation Notes**:
- Start with wide filter, then narrow based on detection
- Use peak detection in frequency domain to identify carrier
- Smooth frequency estimates to avoid jitter

### 4. Speed Variations
**Problem**: Morse code speed can vary significantly (5-50+ WPM), affecting timing thresholds.

**Solutions**:
- **Dynamic Timing Analysis**: Continuously analyze dot/dash durations
- **Adaptive Threshold Calculation**: Recalculate thresholds from recent observations
- **Statistical Modeling**: Use histogram or clustering to identify dot/dash durations
- **Speed Estimation**: Calculate WPM from observed timing patterns

**Implementation Notes**:
- Maintain rolling window of recent symbol durations
- Use median or mode for robust threshold estimation
- Handle speed changes gracefully with adaptive algorithms

### 5. Volume Variations
**Problem**: Signal amplitude can vary significantly, affecting detection reliability.

**Solutions**:
- **Automatic Gain Control (AGC)**: Normalize signal amplitude
- **RMS-based Normalization**: Use RMS energy for consistent scaling
- **Peak Limiting**: Prevent clipping while maintaining dynamic range
- **Adaptive Thresholding**: Scale detection thresholds with signal level

**Implementation Notes**:
- Use sliding window RMS for AGC
- Apply gentle attack/release times to avoid artifacts
- Maintain headroom to prevent clipping

## 💻 Technology Stack

### Recommended: Python

**Core Libraries**:
- **`librosa`** (v0.10+): Audio analysis, feature extraction, STFT
- **`scipy`** (v1.10+): Signal processing (filters, FFT, Hilbert transform)
- **`numpy`** (v1.24+): Numerical computations, array operations
- **`sounddevice`** or **`pyaudio`**: Real-time audio I/O
- **`matplotlib`** (optional): Visualization for debugging

**Optional/Advanced**:
- **`scikit-learn`**: Machine learning for adaptive classification
- **`TensorFlow`/`PyTorch`**: Deep learning for robust symbol classification
- **`pandas`**: Data analysis and logging
- **`pyqt5`/`tkinter`**: GUI development (if needed)

### Alternative: C++

**Libraries**:
- **PortAudio**: Cross-platform audio I/O
- **FFTW**: Fast FFT implementation
- **Eigen**: Linear algebra
- **Boost**: General utilities

**Pros**: Lower latency, better real-time performance
**Cons**: Longer development time, more complex

### Hybrid Approach
- **Python**: Main application, rapid development
- **C++**: Performance-critical components (FFT, filtering) via Python bindings

## 📦 System Requirements

### Minimum Requirements
- **CPU**: Dual-core processor (2.0 GHz+)
- **RAM**: 2 GB
- **Audio**: Microphone or audio input device
- **OS**: Windows 10+, Linux (Ubuntu 18.04+), macOS 10.14+

### Recommended Requirements
- **CPU**: Quad-core processor (3.0 GHz+)
- **RAM**: 4 GB+
- **Audio**: High-quality microphone with good SNR
- **OS**: Latest stable version

### Audio Requirements
- **Sample Rate**: 8000 Hz minimum, 44100 Hz recommended
- **Bit Depth**: 16-bit minimum
- **Channels**: Mono (stereo will be converted to mono)

## 🚀 Installation

### Python Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/morse_2_ai.git
cd morse_2_ai

# Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Dependencies (requirements.txt)

```
librosa>=0.10.0
scipy>=1.10.0
numpy>=1.24.0
sounddevice>=0.4.6
matplotlib>=3.7.0
```

### System Audio Libraries

**Linux**:
```bash
sudo apt-get install portaudio19-dev python3-pyaudio
```

**macOS**:
```bash
brew install portaudio
```

**Windows**: Usually handled automatically by pip

## 📖 Usage

### Basic Usage

```python
from morse_detector import MorseDetector

# Initialize detector
detector = MorseDetector(
    sample_rate=44100,
    frequency_range=(600, 1000),  # Hz
    min_wpm=5,
    max_wpm=50
)

# Start real-time detection
detector.start_live_detection(
    device=None,  # Use default microphone
    callback=print  # Print translated text
)
```

### File Processing

```python
# Process audio file
result = detector.process_file("morse_audio.wav")
print(f"Translated: {result.text}")
print(f"Confidence: {result.confidence}")
print(f"Detected Speed: {result.wpm} WPM")
```

### Advanced Configuration

```python
detector = MorseDetector(
    sample_rate=44100,
    frequency_range=(400, 1200),
    min_wpm=5,
    max_wpm=50,
    snr_threshold=10,  # dB
    noise_gate_threshold=0.1,
    agc_enabled=True,
    interference_rejection=True
)
```

## ⚙️ Configuration

### Key Parameters

| Parameter | Description | Default | Range |
|-----------|-------------|---------|-------|
| `sample_rate` | Audio sample rate | 44100 | 8000-48000 |
| `frequency_range` | Expected Morse frequency range | (600, 1000) | (400, 1200) |
| `min_wpm` | Minimum words per minute | 5 | 1-20 |
| `max_wpm` | Maximum words per minute | 50 | 20-100 |
| `snr_threshold` | Minimum SNR for detection (dB) | 10 | 0-30 |
| `noise_gate_threshold` | Noise gate level | 0.1 | 0.0-1.0 |
| `agc_enabled` | Automatic gain control | True | True/False |
| `interference_rejection` | Enable interference removal | True | True/False |

### Configuration File

Create `config.yaml`:

```yaml
audio:
  sample_rate: 44100
  channels: 1
  device: null  # null = default

processing:
  frequency_range: [600, 1000]
  bandpass_order: 4
  agc_enabled: true
  noise_reduction: true
  
detection:
  min_wpm: 5
  max_wpm: 50
  snr_threshold: 10
  noise_gate: 0.1
  adaptive_threshold: true
  
output:
  confidence_threshold: 0.7
  log_file: "morse_translations.log"
  real_time_display: true
```

## ⚡ Performance Considerations

### Real-time Processing
- **Buffer Size**: Balance between latency and processing efficiency (typically 1024-4096 samples)
- **Overlap**: Use 50% overlap in STFT for smooth frequency tracking
- **Threading**: Separate audio capture and processing threads
- **Optimization**: Use NumPy vectorization, avoid Python loops in hot paths

### Latency Targets
- **Audio Input**: < 50 ms
- **Processing**: < 100 ms
- **Total Latency**: < 150 ms (acceptable for real-time)

### Memory Management
- **Streaming Processing**: Process audio in chunks, avoid loading entire file
- **Circular Buffers**: Use ring buffers for continuous processing
- **Garbage Collection**: Minimize allocations in processing loop

## 🗺️ Development Roadmap

### Phase 1: Core Detection (MVP)
- [ ] Basic audio input/output
- [ ] Bandpass filtering
- [ ] Simple tone detection
- [ ] Basic dot/dash classification
- [ ] Morse code dictionary lookup
- [ ] Text output

### Phase 2: Robustness
- [ ] Noise reduction (spectral subtraction)
- [ ] Automatic gain control
- [ ] Adaptive speed detection
- [ ] Frequency tracking
- [ ] Error correction

### Phase 3: Advanced Features
- [ ] Spectral interference removal
- [ ] Machine learning for symbol classification
- [ ] Confidence scoring
- [ ] Multi-frequency detection
- [ ] GUI interface

### Phase 4: Optimization
- [ ] Performance profiling and optimization
- [ ] C++ bindings for critical paths
- [ ] Real-time visualization
- [ ] Comprehensive testing
- [ ] Documentation

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Setup

```bash
# Install development dependencies
pip install -r requirements-dev.txt

# Run tests
pytest tests/

# Run linter
flake8 morse_detector/
```

## 📄 License

[Specify your license here - e.g., MIT, Apache 2.0, Proprietary]

## 🙏 Acknowledgments

- Morse code standards and timing specifications
- Audio processing community and libraries
- Signal processing research and algorithms

---

## 📚 Additional Resources

### Morse Code Standards
- **Timing**: Standard ratio of 1:3:7 (dot:inter-symbol:inter-word)
- **Frequency**: Typically 600-1000 Hz, but can vary
- **Speed**: Measured in WPM (Words Per Minute)
  - 5 WPM = ~60 ms dot duration
  - 20 WPM = ~15 ms dot duration
  - 50 WPM = ~6 ms dot duration

### Signal Processing References
- Digital Signal Processing fundamentals
- Short-Time Fourier Transform (STFT)
- Adaptive filtering techniques
- Spectral analysis methods

### Testing and Validation
- Test with known Morse code recordings
- Validate against standard test messages
- Performance benchmarking with various SNR levels
- Speed variation testing

---

**Note**: This system is designed for workplace implementation. Ensure compliance with your organization's policies regarding audio monitoring and data handling.
