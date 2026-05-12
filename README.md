# Synthetic Acoustic Emission Dataset for Eisenia fetida Activity Detection in Vermicompost Substrates

![Static Badge](https://img.shields.io/badge/LICENSE-CC_BY_NC_4.0-green?style=for-the-badge)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)
![Dizzgo](https://img.shields.io/badge/DIZZGO-121212?style=for-the-badge
)

## Abstract
This repository contains a dataset synthetically generated from acoustic emission (AE) signals for the detection of biological activity of Eisenia fetida (red worm) in vermicomposting substrates. The dataset was developed as part of a proof-of-concept study.
All signal parameters are physically grounded in peer-reviewed scientific literature. No real sensor records were used; the synthesis methodology is documented and fully reproducible.

---

## Research Context
### Why synthetic data?
Real AE recordings from earthworms in soil are not publicly available. As documented by Stroud et al. (2025), the absence of acoustic libraries for soil organisms remains the primary barrier to automated classification systems in soil ecoacoustics. This dataset is the first documented attempt to synthesize AE signals for Eisenia fetida using physically justified parameters.
### Application
Monitoring earthworm activity in vermicomposting systems currently requires manual, invasive inspection. This dataset enables the training of 1D Convolutional Neural Network (CNN) models capable of detecting biological activity from passive acoustic sensors (piezoelectric or geophone), enabling non-invasive, automated monitoring.

---

##  Repository Structure
```sh
EiseniaFetida-AE-Dataset/
│
├── raw/
│   ├── A_sustrato/              # Class 0 — Substrate only (no earthworm)
│   │   └── A_sustrato_XXXXX_hYY.Y_snrNone.npy
│   ├── B_lombriz/               # Class 1 — Earthworm only (Eisenia fetida)
│   │   └── B_lombriz_XXXXX_hYY.Y_snrZ.ZZ.npy
│   └── C_lombriz_sustrato/      # Class 2 — Earthworm in substrate (real scenario)
│       └── C_lombriz_sustrato_XXXXX_hYY.Y_snrZ.ZZ.npy
│
├── splits/
│   ├── X_train.npy              # Training set (80%) — shape (9600, 16000)
│   ├── X_test.npy               # Test set (20%)     — shape (2400, 16000)
│   ├── y_train.npy              # Training labels
│   └── y_test.npy               # Test labels
│
├── metadata/
│   ├── dataset_info.json        # Full dataset parameters and references
│   └── sample_params.csv        # Per-sample physical parameters
│
└── viz/
│   └── sample_signals.png       # Example signals per class
```
## Dataset Specifications

| Parameter | Value |
|-----------|-------|
| Total samples | 12,000 (4,000 × 3 classes) |
| Sampling frequency (Fs) | 16,000 Hz |
| Duration per sample | 1.0 second |
| Points per sample | 16,000 |
| Effective AE band | 2,000 – 6,000 Hz |
| Data type | float32 |
| Normalization | Z-score per sample (μ = 0, σ = 1) |
| File format | NumPy `.npy` |
| SNR range (Class C) | −20 to 0 dB |
| Substrate humidity range | 65 – 80 % |
| Dataset split | 80% train / 20% test (stratified) |

---

## Classes
### Class 0 — A_sustrato (Substrate only)
Represents vermicompost substrate with no earthworm activity. Modeled as stationary bandlimited Gaussian noise (mixed white + pink noise) filtered to the effective AE band, with frequency cutoff dependent on substrate humidity.

- Signal type: stationary, no transient events
- Kurtosis ≈ 3.0 (Gaussian distribution)
- Humidity range: 65–80%

### Class 1 — B_lombriz (Earthworm only)
Represents the AE signal produced by an active Eisenia fetida individual, with minimal background noise (high SNR). Models peristaltic movement as damped sinusoidal pulses ("hits") at 2–6 kHz.

- Signal type: non-stationary, transient hits
- Kurtosis >> 3 (impulsive)
- Hit rate: 5–40 events/s (derived from excavation speed 100–500 µm/s)
- SNR: 0 to +10 dB

### Class 2 — C_lombriz_sustrato (Earthworm in substrate — real scenario)
The real-world vermicomposting scenario: AE signal from active earthworm propagated through the attenuating substrate and mixed with geophonic noise at low SNR. Hardest class for the classifier.

- Signal type: non-stationary hits buried in noise
- SNR: −20 to 0 dB (signal buried under noise)
- Biot attenuation applied: 0.12–0.96 dB·cm⁻¹·kHz⁻¹

---

## ⚙️ Physical Model: Source – Channel – Noise
The dataset is generated following a Source–Channel–Noise physical model, where each component is parameterized from peer-reviewed literature:
```sh
┌─────────────────┐    ┌──────────────────────┐     ┌─────────────────┐
│   SOURCE        │    │   CHANNEL            │     │   NOISE         │
│  Eisenia fetida │───▶│  Soil (Biot Theory) │───▶│  Geophony       │
│  AE pulses      │    │  Attenuation filter  │     │  White + Pink   │
│  2–6 kHz        │    │  0.12–0.96 dB/cm/kHz │     │  100–10,000 Hz  │
└─────────────────┘    └──────────────────────┘     └─────────────────┘
```

---

## Scientific References
All parameters used to generate this dataset are derived from the following peer-reviewed sources:



<details>
<summary><strong>[1] Acoustic Emission Signatures of <i>Eisenia fetida</i></strong></summary>

**Rilling, G., Moebius, F., Frey, B., & Or, D. (2018).**  
*Listening to earthworms burrowing and roots growing – Acoustic signatures of soil biological activity.*  
Scientific Reports, 8, 10584.  
DOI: https://doi.org/10.1038/s41598-018-28582-9  
PMC: PMC6035217

### Extracted Parameters

| Parameter | Value |
|-----------|-------|
| AE frequency range | 1–100 kHz |
| Reliable non-surface band | 2–6 kHz |
| Minimum amplitude threshold | 30.6 dB |
| Sensor reference | VS45-H piezoelectric |
| Pulse shape | Damped sinusoidal transient |

</details>

---

<details>
<summary><strong>[2] Burrowing Biomechanics of <i>Eisenia fetida</i></strong></summary>

**Ruiz, S. A., & Or, D. (2018).**  
*Biomechanical limits to soil penetration by earthworms: direct measurements of hydroskeletal pressures and peristaltic motions.*  
Journal of the Royal Society Interface, 15(144), 20180127.  
DOI: https://doi.org/10.1098/rsif.2018.0127  
PMC: PMC6073656

### Extracted Parameters

| Parameter | Value |
|-----------|-------|
| Peristaltic cycle period | 16–50 s |
| Maximum radial pressure | 130–195 kPa |
| Peristaltic wave speed | 2–3 cm/s |
| Derived acoustic event rate | 5–40 events/s |

</details>

---

<details>
<summary><strong>[3] Soil Acoustic Propagation Channel</strong></summary>

**Oelze, M. L., O'Brien, W. D., & Darmody, R. G. (2002).**  
*Measurement of attenuation and speed of sound in soils.*  
Soil Science Society of America Journal, 66(3), 788–796.  
DOI: https://doi.org/10.2136/sssaj2002.7880

### Extracted Parameters

| Parameter | Value |
|-----------|-------|
| Acoustic velocity in soil | 86–260 m/s |
| Attenuation coefficient α | 0.12–0.96 dB·cm⁻¹·kHz⁻¹ |
| 65–80% humidity attenuation | 0.4–0.6 dB·cm⁻¹·kHz⁻¹ |
| Reliable frequency channel | 2–6 kHz |

</details>

---

<details>
<summary><strong>[4] Soil Ecoacoustic Monitoring Validation</strong></summary>

**Robinson, J. M., et al. (2024).**  
*Monitoring soil fauna with ecoacoustics.*  
Proceedings of the Royal Society B, 291(2030), 20241595.  
DOI: https://doi.org/10.1098/rspb.2024.1595  
PMC: PMC11371423

### Extracted Parameters

| Parameter | Value |
|-----------|-------|
| Acoustic velocity confirmation | 86–260 m/s |
| Attenuation confirmation | 0.12–0.96 dB·cm⁻¹·kHz⁻¹ |
| Scientific field status | Emerging biodiversity monitoring channel |

</details>

---

<details>
<summary><strong>[5] Background Soil Noise and Geophony</strong></summary>

**Maeder, M., Guo, X., Neff, F., Schneider Mathis, D., & Gossner, M. M. (2022).**  
*Temporal and spatial dynamics in soil acoustics and their relation to soil animal diversity.*  
PLoS ONE, 17(3), e0263618.  
DOI: https://doi.org/10.1371/journal.pone.0263618

### Extracted Parameters

| Parameter | Value |
|-----------|-------|
| Background noise band | 100–10,000 Hz |
| Bare soil baseline | Stationary / low amplitude |
| Soil fauna acoustic activity | 100 Hz – 10 kHz |
| Bare soil kurtosis | ≈ 3.0 |

</details>

---

<details>
<summary><strong>[6–7] Moisture Operating Habitat of <i>Eisenia fetida</i></strong></summary>

**Butt, K. R. (1993).**  
*Moisture preferences, growth and reproduction of the compost worm Eisenia fetida.*

**Domínguez, J., Bohlen, P. J., & Parmelee, R. W. (2003).**  
*Influence of moisture levels on the growth, fecundity and survival of Eisenia fetida.*

### Extracted Parameters

| Parameter | Value |
|-----------|-------|
| Optimal humidity preference | 65–70 % |
| Maximum biological activity | 70–85 % |
| Selected simulation substrate range | 65–80 % |

</details>

---

<details>
<summary><strong>[8–9] Scientific Justification for Synthetic Data Generation</strong></summary>

**Stroud, J. L., et al. (2025).**  
*The use of ecoacoustics to monitor soil ecology: a critical review with reference to earthworms.*

**Cantarini, M., et al. (2024).**  
*Synthetic data generation techniques for training deep acoustic identification networks.*

### Key Scientific Conclusions

- No public acoustic benchmark libraries currently exist for soil organisms.
- Synthetic signal generation is a validated methodology when empirical labeled data are scarce.
- Physics-informed transient synthesis over real geophonic backgrounds is therefore scientifically justified.

</details>

---

## Quick Start
```python
import numpy as np

# Load ready-to-use splits
X_train = np.load('splits/X_train.npy')   # (9600, 16000) float32
X_test  = np.load('splits/X_test.npy')    # (2400, 16000) float32
y_train = np.load('splits/y_train.npy')
y_test  = np.load('splits/y_test.npy')

# Add channel dimension for CNN 1D
X_train = X_train[..., np.newaxis]   # (9600, 16000, 1)
X_test  = X_test[..., np.newaxis]    # (2400, 16000, 1)

# Class mapping
classes = {0: 'Substrate only', 1: 'Earthworm only', 2: 'Earthworm in substrate'}
```

---

## Citation
If you use this dataset in your research, please cite:

```sh
@dataset{pumaylle2026eisenia,
  author    = {Pumaylle Ramirez, Keytel},
  title     = {EiseniaFetida-AE-Dataset: Synthetic Acoustic Emission Dataset for Eisenia fetida Activity Detection},
  year      = {2026},
  publisher = {GitHub},
  url       = {https://www.kaggle.com/datasets/keytelpumaylle/ae-dataset-for-eisenia-fetida-vermicompost},
  note = {Scientific dataset developed under academic research with technological collaboration from Dizzgo}
}
```

---

## Author
Pumaylle Ramirez Keytel, Computer and Systems Engineering, Micaela Bastidas National University of Apurímac (UNAMBA). Abancay, Apurímac, Peru | 2026

--- 

## 📜 License
This dataset is released under the Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0).

You are free to share and adapt this dataset for academic and research purposes, as long as you give appropriate credit and do not use it for commercial purposes.
