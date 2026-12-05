# VitaSensor system structure (requirement level)

This page describes how the third-generation **laboratory prototype** is organized. It is a requirement-level description: it names the functional blocks and what each is required to do. Circuit designs, firmware and application source code are not published. No performance figure is attached to the prototype hardware.

The quantitative results referred to elsewhere in this repository come from bench experiments on glucose solutions with laboratory GeSe photodetectors, published in [Kopp 2025](https://doi.org/10.1016/j.biosx.2025.100725). They were not measured with the prototype hardware described below. See [evidence-status.md](evidence-status.md).

## Two layers of the project

| Layer | What it is | Status |
|---|---|---|
| **Sensing concept** | Polarized light passes through a glucose solution; the optical rotation changes the polarization angle; an anisotropic GeSe photodetector converts that angle into a photocurrent whose phase is tracked; a regression model maps the phase to concentration | Published, in vitro, laboratory bench |
| **Prototype hardware** | A standing enclosure with a fingertip aperture, a charging base, optical sensing electronics, a microcontroller with Bluetooth Low Energy, and a desktop application | Third-generation laboratory prototype; five units built; no performance claims |

## Prototype functional blocks (V1 desktop / finger unit)

```mermaid
flowchart LR
    Sensor["Optical sensor"] --> AFE["Multi-channel optical AFE"]
    AFE --> MCU["Microcontroller"]
    MCU --> BLE["Bluetooth LE"]
    BLE --> App["Desktop application"]
    Battery["Rechargeable battery"] --> Gauge["Fuel gauge"]
    Gauge --> MCU
    GeSe["Reserved GeSe expansion channel"] -.-> MCU
```

| Block | Requirement |
|---|---|
| Optical sensing | Optical photoplethysmography (PPG) path, read through a multi-channel optical analog front end |
| GeSe expansion | One channel reserved so the in-house GeSe sensor can be connected to the same electronics |
| Microcontroller and wireless | Sample the front end and stream data over Bluetooth Low Energy |
| Desktop application | Capture and review of the streamed signals in the lab |
| Power | Rechargeable battery; fuel gauge so state of charge is visible; USB-C charging |
| User interface | One button (power and pairing) and a status LED |
| Light shielding | Illumination must not leak to the photodetector: a baffle, a matte interior and a diffused LED |
| Enclosure | Standing enclosure with a fingertip aperture and a charging base |

A later V2 is intended as a flexible upper-arm wearable. That form factor is not part of the current lab build.

## Signal path for the GeSe polarimetric sensing concept

The published concept, independent of the enclosure:

```
laser → polarizer → half-wave plate → glucose solution → GeSe photodetector → source-measure unit → phase of cos 2θ fit → regression → concentration
```

The three analysis steps after the detector (fit the phase, regress phase on concentration, validate) are reproduced in the [GeSe analysis repository](https://github.com/maximilian-kopp/gese-glucose-biosensor): `src/phase_fit.py` fits the angular photocurrent, and `src/loco_validation.py` compares calibration models on the published values.

## Not in this document

Component part numbers, schematics, board layouts, firmware, application source code and test reports are intentionally excluded.
