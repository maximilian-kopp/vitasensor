# VitaSensor

**Lab-stage development of a needle-free, wearable glucose sensor**

[![Website](https://img.shields.io/badge/Website-thevitasensor.com-blue)](https://www.thevitasensor.com)
[![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.biosx.2025.100725-blue)](https://doi.org/10.1016/j.biosx.2025.100725)

VitaSensor is a biomedical startup developing a needle-free, wearable glucose sensor. The work is currently at the laboratory stage, on its **third-generation lab prototype**.

## Technology

The platform uses **flexible GeSe-based nanomaterial biosensors** combined with optical polarimetry and machine learning calibration.

### Key Technical Achievements

- **Accuracy (lab benchmark):** in vitro R² = 0.96, detection limit ≈ 12 mg/dL, MAE ≈ 8.6 mg/dL (Biosensors and Bioelectronics: X, 2025)
- **Architecture:** Polarizer-free chiroptical biosensing using in-plane anisotropy of 2D GeSe
- **ML Pipeline:** Custom calibration model for glucose prediction from optical signals
- **Form Factor:** Flexible, wearable design (lab prototype)
- **Current stage:** Third-generation lab prototype

## Figures

Photographs and the optical-train schematic below are from [maxkopptech.com/glucose-monitoring](https://maxkopptech.com/glucose-monitoring/) and the site's [Glucose Monitoring gallery](https://maxkopptech.com/pgc_simply_gallery/glucose-monitoring/). They document the laboratory-stage GeSe / polarimetry prototype. Concept renderings that showed a mock 110 mg/dL reading were not included.

![Laboratory optical train schematic](figures/optical-train-632nm-gese-photodetector.png)

*Schematic of the laboratory optical train, labeled on the figure: 632 nm laser, polarizer, half-wave plate, glucose solution, and GeSe photodetector.*

![GeSe device and cross-finger electrodes](figures/gese-device-flexible-electrodes.jpg)

*Laboratory photographs labeled (a) a flexible gold electrode array, (b) a film on a substrate, and (c) a microscope view marked "GeSe crystal" and "Cross-finger electrodes."*

![Labeled laboratory optical setup](figures/lab-optical-setup-labeled.jpg)

*Labeled laboratory bench: sourcemeter, GeSe detector, a beaker marked "Glucose solution," half-wave plate, polarizer, and laser.*

![Portable prototype being assembled](figures/portable-prototype-assembly.jpg)

*Three-panel photograph of a portable enclosure being assembled, with optical mounts and a small circuit board inside a black box.*

## Patent Applications

Three U.S. patent applications cover a non-invasive optical health-monitoring device and inkjet-printed ultrasonic sensors for structural health monitoring.

## Limitations

- Laboratory-stage research. All quantitative results are from in vitro glucose solutions on the bench.
- This is not a medical device. It has not been evaluated in any clinical study and must not be used for diagnosis or treatment decisions.
- Values in this repository are as stated in the cited publications or report. Plots were not digitized.

## Publications

1. M. B. Kopp, "Flexible nanomaterial sensors for non-invasive health monitoring," *Applied and Computational Engineering*, vol. 72, pp. 45–58, 2024. [doi:10.54254/2755-2721/72/20240981](https://doi.org/10.54254/2755-2721/72/20240981)
2. M. B. Kopp, "Next-generation polarimetric biosensors: machine learning–driven GeSe photodetectors for noninvasive glucose monitoring," *Biosensors and Bioelectronics: X*, vol. 28, art. 100725, 2025 (sole author). [doi:10.1016/j.biosx.2025.100725](https://doi.org/10.1016/j.biosx.2025.100725)

## Recognition

- Conrad Challenge National Finalist (2025)
- MIT Solve Global Health Challenge Semifinalist (2025)
- Global Youth Entrepreneurship Challenge Most Innovative Project (2024)

## Repository Structure

```
vitasensor/
├── figures/            # Laboratory photographs, prototype photos, and optical-train schematic
├── docs/               # Technical documentation and architecture
├── README.md
└── LICENSE
```

> **Note:** Core algorithms and hardware designs are proprietary and protected under U.S. patent applications. This repository contains project documentation and public-facing materials.

## Contact

- **Website:** [thevitasensor.com](https://www.thevitasensor.com)
- **Founder:** Maximilian Kopp — [maxkopp2007@gmail.com](mailto:maxkopp2007@gmail.com) | [maxkopptech.com](https://www.maxkopptech.com) | [LinkedIn](https://www.linkedin.com/in/maxkopp)
