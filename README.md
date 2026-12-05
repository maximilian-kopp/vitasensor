# VitaSensor

**Lab-stage development of a needle-free, wearable glucose sensor**

[![Website](https://img.shields.io/badge/Website-thevitasensor.com-blue)](https://www.thevitasensor.com)
[![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.biosx.2025.100725-blue)](https://doi.org/10.1016/j.biosx.2025.100725)

VitaSensor is a biomedical startup developing a needle-free, wearable glucose sensor. The work is currently at the laboratory stage, on its **third-generation lab prototype**.

## Where to start

| If you want… | Go to |
|---|---|
| The published laboratory results behind the sensing concept | [Key Technical Achievements](#key-technical-achievements) and the [GeSe repository](https://github.com/maximilian-kopp/gese-glucose-biosensor) (analysis scripts, figure crosswalk) |
| How the third-generation prototype is organized, at requirement level | [Prototype Development](#prototype-development) and [docs/architecture.md](docs/architecture.md) |
| How the design changed from generation 1 to generation 3 | [docs/development-history.md](docs/development-history.md) |
| What is established, what is not, and where each statement comes from | [docs/evidence-status.md](docs/evidence-status.md) |
| What is planned next | [docs/roadmap.md](docs/roadmap.md) |

## Technology

The platform uses **flexible GeSe-based nanomaterial biosensors** combined with optical polarimetry and machine learning calibration.

### Key Technical Achievements

- **Accuracy (lab benchmark):** in vitro R² = 0.96, detection limit ≈ 12 mg/dL, MAE ≈ 8.6 mg/dL (Biosensors and Bioelectronics: X, 2025)
- **Architecture:** Polarizer-free chiroptical biosensing using in-plane anisotropy of 2D GeSe
- **ML Pipeline:** Custom calibration model for glucose prediction from optical signals
- **Form Factor:** Flexible, wearable design (lab prototype)
- **Current stage:** Third-generation lab prototype; five units built (see [Figures](#figures))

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

![Five third-generation VitaSensor laboratory prototypes](figures/gen3-five-laboratory-prototypes.jpg)

*Five third-generation laboratory prototypes, standing side by side: fingertip aperture, V monogram and USB-C port on each enclosure. Also shown on [thevitasensor.com/technology](https://thevitasensor.com/technology/).*

![Front view of a third-generation prototype](figures/gen3-prototype-front-view.jpg)

*Front view of one third-generation laboratory prototype (enclosure only).*

## Prototype Development

The third-generation work is a **laboratory prototype**. The platform is being developed in two form-factor stages: a **V1 desktop / finger unit** first, then a future **flexible upper-arm V2**. I lead requirements definition and milestone design reviews, and I manage the outside engineering support.

This section describes the intended system at a requirement level only. Circuit designs, firmware, and application source are not published here. The work remains laboratory-stage. It is not a clinical study and has not entered trials, FDA review, pilots, or patient use.

### System overview

The V1 lab prototype is specified as an optical photoplethysmography (PPG) path with a reserved expansion channel for the in-house GeSe sensor. A multi-channel optical analog front end conditions the detector signal. A microcontroller streams data over Bluetooth Low Energy (BLE) to a desktop application. A rechargeable battery with a fuel gauge supplies the unit.

```mermaid
flowchart LR
    Sensor["Optical sensor"] --> AFE["Multi-channel optical AFE"]
    AFE --> MCU["MCU"]
    MCU --> BLE["BLE"]
    BLE --> App["Desktop application"]
    Battery["Rechargeable battery"] --> Gauge["Fuel gauge"]
    Gauge --> MCU
    GeSe["Reserved GeSe expansion"] -.-> MCU
```

### Requirement-level design

- **Sensing:** Optical PPG, read out through a multi-channel optical analog front end, with a reserved expansion channel for the in-house GeSe sensor.
- **Wireless and software:** BLE streaming to a desktop application for capture and review in the lab.
- **Power:** Rechargeable battery with a fuel gauge for state-of-charge monitoring.
- **User interface:** A single button for power and pairing, with a status LED for device state.
- **Light shielding:** Optical isolation so illumination does not leak to the photodetector, including a baffle, a matte interior, and a diffused LED.
- **Form factor:** V1 is a desktop unit designed for finger measurement. A later V2 is intended as a flexible upper-arm wearable; that form factor is not the current lab build.

No performance metrics or test results are claimed for this prototype in this repository. Hardware and software implementation details are not published here. More detail on structure: [docs/architecture.md](docs/architecture.md).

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

- Conrad Challenge Finalist (2025)
- MIT Solve Global Health Challenge Semifinalist (2025)
- Global Youth Entrepreneurship Challenge Most Innovative Project (2024)

## Repository Structure

```
vitasensor/
├── figures/            # Laboratory photographs, prototype photos, and optical-train schematic
├── docs/
│   ├── architecture.md         # Requirement-level system structure
│   ├── development-history.md  # Generations 1–3
│   ├── evidence-status.md      # What is and is not established, with sources
│   └── roadmap.md              # Next steps
├── README.md
└── LICENSE
```

> **Note:** Core algorithms and hardware designs are proprietary and protected under U.S. patent applications. This repository contains project documentation and public-facing materials.

## Contact

- **Website:** [thevitasensor.com](https://www.thevitasensor.com)
- **Founder:** Maximilian Kopp — [maxkopp2030@gmail.com](mailto:maxkopp2030@gmail.com) | mbk6@rice.edu | [maxkopptech.com](https://www.maxkopptech.com) | [LinkedIn](https://www.linkedin.com/in/maxkopp)
