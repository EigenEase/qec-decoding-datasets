# QEC Decoding Datasets

Public experimental data for benchmarking quantum error correction (QEC) decoders. Each entry links to the original data release and its paper. Code distance is denoted by *d*.

## Quantum memory

| Processor | Code and distance | Data | Paper |
| --- | --- | --- | --- |
| Google Willow | Surface code, *d* = 3, 5, 7 | [Zenodo](https://zenodo.org/records/13273331) · Use the 105-qubit archive for Willow. The 72-qubit archives include surface-code and repetition-code experiments. | [Google Quantum AI, 2024](https://arxiv.org/abs/2408.13687) |
| Google Willow | Color code, *d* = 3, 5 | [Zenodo](https://zenodo.org/records/14238944) · X- and Z-basis memory experiments with superdense syndrome extraction, Stim circuits, detection events and logical flips. | [Google Quantum AI, 2024](https://arxiv.org/abs/2412.14256) |
| Zuchongzhi 3.2 | Surface code, *d* = 3, 5, 7 | [Code Ocean, v1](https://codeocean.com/capsule/5618732/tree/v1) · Stim circuits, measurements, detection events and calibrated detector error models. | [Zhang et al., 2026](https://arxiv.org/abs/2601.09921) |

## Logical operations and lattice surgery

| Processor | Experiment | Data | Paper |
| --- | --- | --- | --- |
| Zuchongzhi 3.2 | Surface-code memory, logical movement, CNOT, Hadamard and phase gates | [Dryad](https://doi.org/10.5061/dryad.j0zpc86z3) · Noisy Stim circuits and experimental measurement records in `b8` format. | [Lin et al., 2026](https://arxiv.org/abs/2607.01473) |
| IBM `ibm_berlin` | Memory at *d* = 3 and 5, plus X-type stability and a ZZ lattice-surgery merge at *d* = 3 | [Zenodo](https://zenodo.org/records/23335425) · `ibm_berlin.zip` contains detection events, logical flips, calibrated detector error models and raw IBM Runtime results. | [Lange et al., 2026](https://arxiv.org/abs/2610.03869) |

## Experiments combining color and surface codes

| Processor | Experiment | Data | Paper |
| --- | --- | --- | --- |
| IBM Nighthawk | Magic state cultivation in the Steane code and transfer to a distance-5 rotated surface code | [Zenodo](https://zenodo.org/records/24098457) · Measurement counts, executed circuits in Qiskit QPY format and device calibrations. | [Liao et al., 2026](https://arxiv.org/abs/2611.22035) |
| IQM Emerald | Distance-3 quantum memory and logical state teleportation from a color code to a surface code | [Zenodo, v0.1](https://zenodo.org/records/25439905) · `on_device_memory` and `on_device_c2s` contain Stim circuits and aggregate decoding statistics. The release also includes simulations. | [Hohenfeld et al., 2026](https://arxiv.org/abs/2612.33759) |

## Shot-level benchmarks

In the Willow color-code and Zuchongzhi memory releases, pair each row of `detection_events.b8` with the corresponding label in `obs_flips_actual.b8`. The Willow files named `obs_flips_predicted.b8` contain reference decoder predictions. Keep the original shot order when comparing decoders.

The IQM release reports aggregate results for the hardware runs. Those statistics support comparisons with published results but do not contain individual measurement records.
