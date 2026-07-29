# Two-Stage Miller-Compensated OTA (TSMC 0.18µm)

A two-stage operational transconductance amplifier (OTA) designed and simulated in LTspice using the TSMC 0.18µm process library. The design uses a folded/simple 5-transistor differential input stage followed by a common-source second stage, with Miller compensation for stability.

<img width="950" height="460" alt="Screenshot 2026-07-29 144044" src="https://github.com/user-attachments/assets/3b5c4546-217a-4036-a74f-057335f59ff7" />

## Circuit Overview

| Block | Devices | Function |
|---|---|---|
| Bias / current mirror | M8, M5 | Sets tail current for the input pair via mirroring from `I1` |
| Differential input stage | M1, M2, M3, M4 | 5T OTA first stage — differential-to-single-ended conversion |
| Output stage | M6, M7 | Common-source second gain stage |
| Compensation | Cc | Miller capacitor, pole-splitting for stability |
| Load | CL | Output load capacitance |

## Device Sizing

| Device | Type | L | W | Role |
|---|---|---|---|---|
| M1, M2 | CMOSN | 0.5µm | 3µm | Input differential pair |
| M3, M4 | CMOSP | 0.5µm | 7µm | Input stage current mirror load |
| M5 | CMOSN | 0.5µm | 6µm | Tail current source |
| M8 | CMOSN | 0.5µm | 6µm | Bias diode-connected mirror reference |
| M6 | CMOSP | 0.5µm | 87µm | Output stage PMOS |
| M7 | CMOSN | 0.5µm | 37.5µm | Output stage NMOS |

## Key Parameters

- **Supply voltage (VDD):** 1.8 V
- **Bias current (I1):** 20 µA
- **Compensation capacitor (Cc):** 0.6 pF
- **Load capacitor (CL):** 2 pF
- **Process:** TSMC 0.18µm (`tsmc018.lib`)

## Simulated DC Operating Point

With both inputs biased at the self-consistent operating point (unity-gain feedback for bias-point extraction):

| Node | Voltage |
|---|---|
| V(in) | 1.2 V |
| V(v_out) | ≈1.2 V (tracks input under DC feedback) |
| V(n001)/V(n002) | ≈1.256 V / 1.242 V |
| V(n003)/V(n004) | ≈1.664 V |
| Id(M1), Id(M2) | ≈9.9 µA each |
| Id(M5) | ≈19.9 µA |
| Id(M6), Id(M7) | ≈148 µA (matched) |

## AC / Stability Analysis

Open-loop gain and phase were extracted by biasing the inverting input (`V-`) at its self-consistent DC operating point plus an AC test signal, with the non-inverting input held at a fixed DC bias.

Plotted trace: `V(v_out)/V-`

<img width="959" height="479" alt="Screenshot 2026-07-29 144250" src="https://github.com/user-attachments/assets/1fc02819-ca76-4400-93e9-a07be7892f87" />

**Results:**
- DC open-loop gain: ~65–68 dB
- A gain-peaking bump appears in the 100 Hz–1 kHz range, consistent with the right-half-plane (RHP) zero inherent to simple single-capacitor Miller compensation (no nulling resistor in series with Cc)

