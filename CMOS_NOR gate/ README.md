# 2-Input CMOS NOR Gate (180 nm)

Schematic design with DC and transient simulation of a static CMOS NOR gate, Y = (A + B)'.

![Schematic](SCHEMATIC/nor_gate(cmos).png)


## Design

| Parameter | Value |
|---|---|
| Supply (VDD) | 1.8 V |
| Channel length | 180 nm |
| PMOS (2, series) | W = 13.6 µm, m = 1 |
| NMOS (2, parallel) | W = 1 µm, m = 1 |
| Load capacitance | 80 fF |

## Results

### DC transfer characteristic
Input A was swept from 0 to 1.8 V. At A = 0.9 V, Vout = 885.2 mV,
so the switching threshold is about 0.9 V (VDD/2).

![View DC response (PDF)](Simulation/dcprint.pdf)


### Transient response

| Time (approx.) | A | B | Vout |
|---|---|---|---|
| 0-10 ns | 0 | 0 | 1 |
| 10-20 ns | 0 | 1 | 0 |
| 20-30 ns | 1 | 0 | 0 |
| 30-66 ns | 1 | 1 | 0 |

All four input combinations match the NOR truth table. A small glitch
(about 0.2 V, read from the plot) appears near 20 ns, where A rises as B falls.

![View Transient response (PDF)](Simulation/trans_nor.pdf)


## Limitations and next steps
- Propagation delay and power were not measured.
- The output never switches low to high, so tPLH needs a new stimulus.
- The threshold was checked for input A only.
- Smaller PMOS widths should be compared to save area and input capacitance.

## Repository layout
- `images/` schematic and waveforms
- `reports/` original simulation PDFs
- `netlist/` hand-written reference netlist (not simulated)
