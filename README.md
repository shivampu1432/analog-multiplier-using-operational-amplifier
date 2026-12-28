# Analog Multiplier Using Operational Amplifier

This ECE mini-project at Dayananda Sagar College of Engineering explores how to multiply two analog voltages using LM741 op-amps. The project materials identify LTspice XVII as the simulation tool.

**Course:** Mini Project-1 (22EC49), Phase 2 · **Batch:** MP068

## How the circuit works

The circuit forms the sum and difference of the input voltages, squares each signal, then subtracts the squared signals. The terms involving only one input cancel, leaving a scaled product.

```text
(Vx + Vy)² − (Vx − Vy)² = 4 Vx Vy
Vout = K₂ Vx Vy
```

K₂ represents the overall scale factor, including the gain of the circuit stages.

![Sum and difference paths feeding two squaring stages and a difference amplifier](diagrams/block_diagram_original.png)

[Design flowchart](diagrams/flowchart_original.jpg) · [Circuit illustration](diagrams/ltspice_circuit_diagram_from_presentation.png)

## Reading the plots

- [DC transfer](simulation_results/dc_transfer_characteristic_original.png) — The slope changes sign with Vy and increases in magnitude as the magnitude of Vy increases. The plot labels K₂ as approximately 0.75.
- [Transient response](simulation_results/transient_results_original.png) — The output envelope follows the changing magnitude of the ramp input.
- [Squaring mode](simulation_results/squaring_frequency_doubler_original.png) — With the same 1 kHz sinusoid applied to both inputs, the output has a DC offset and a 2 kHz component.

The project notes report approximately 0.8% worst-case linearity error and 1.6% maximum total harmonic distortion. These figures have not been independently verified.

## Reproducing the simulation

The diagrams and plots are presentation images. The original editable LTspice schematic, SPICE netlist, model files and raw simulation data are unavailable in this package. The images alone are insufficient to reproduce the reported measurements.
