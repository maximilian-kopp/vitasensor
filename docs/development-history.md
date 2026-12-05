# Development history

Three generations of the design, as described on [thevitasensor.com/technology](https://thevitasensor.com/technology/). The concept renders on that page are design iterations, not measured devices; the photographs are of built enclosures.

## Generation 1 (2023–2024): bench work and clip-on concept

Flexible GeSe photodetectors, polarized light and machine-learning calibration were developed on the laboratory bench. That work led to:

- the 2024 S.-T. Yau High School Science Award research report (Bronze Medal, Physics), and
- the 2024 paper in *Applied and Computational Engineering* ([doi:10.54254/2755-2721/72/20240981](https://doi.org/10.54254/2755-2721/72/20240981)).

The form factor considered at this stage was a clip-on fingertip device.

## Generation 2 (2024): boxed form, polarizer-free sensing

The sensor was packaged into a compact boxed form with a fingertip aperture. The sensing architecture changed so that the anisotropic GeSe detector itself reads the polarization, without an external polarizer. This is the architecture reported in the 2025 paper in *Biosensors and Bioelectronics: X* ([doi:10.1016/j.biosx.2025.100725](https://doi.org/10.1016/j.biosx.2025.100725)).

## Generation 3 (2025–present): standing prototype

A standing enclosure with a fingertip aperture and a charging base. Five units have been built (photograph in the [README](../README.md#figures)). Requirement-level description: [architecture.md](architecture.md). The generation-3 hardware has not been characterized in a published study.

## How the pieces relate

| Item | Generation | Where documented |
|---|---|---|
| Yau report, GeSe photodetector, 36–180 mg/dL (extended to 1080 mg/dL) | 1 | [GeSe repository](https://github.com/maximilian-kopp/gese-glucose-biosensor) |
| *Applied and Computational Engineering* paper | 1 | [GeSe repository](https://github.com/maximilian-kopp/gese-glucose-biosensor), `docs/publications.md` |
| *Biosensors and Bioelectronics: X* paper | 2 | [GeSe repository](https://github.com/maximilian-kopp/gese-glucose-biosensor) |
| Five laboratory prototypes | 3 | this repository |
