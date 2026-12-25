# ETAP Load Flow Analysis under Different Operating Conditions

This project presents a three-scenario load-flow analysis of an electrical power system developed and analyzed using **ETAP 19.0.1C**.

The study evaluates system performance under peak, normal, and minimum-load operating conditions by analyzing bus voltage profiles, transformer loading, active and reactive power losses, and ETAP operating-limit alerts.

## Operating Scenarios

| Scenario | Generation | Loading | Configuration |
|---|---|---|---|
| Peak LFC | Minimum Generation | Peak Load | Single Out |
| Normal LFC | Normal Generation | Normal Load | Normal |
| Min LFC | Maximum Generation | Minimum Load | Normal |

### Peak LFC

The Peak LFC case represents a stressed operating condition with **minimum generation, peak load, and a Single Out configuration**.

### Normal LFC

The Normal LFC case represents the normal operating condition with **normal generation, normal load, and normal network configuration**.

### Min LFC

The Min LFC case represents a light-load/high-generation condition with **maximum generation, minimum load, and normal network configuration**.

## Load Flow Method

The load-flow studies were performed using the **Adaptive Newton-Raphson method** at a system frequency of **50 Hz**.

The following parameters were evaluated:

- Bus voltage magnitude and voltage profile
- Transformer loading
- Active power losses
- Reactive power losses
- Source power factor
- ETAP critical and marginal alerts

## Key Results

| Parameter | Peak LFC | Normal LFC | Min LFC |
|---|---:|---:|---:|
| Minimum Bus Voltage | 95.0% | 99.93% | 100.19% |
| Maximum Bus Voltage | 101.26% | 105.08% | 113.45% |
| Maximum Transformer Loading | 116.1% | 43.5% | 12.6% |
| Active Power Loss | 0.174 MW | 0.052 MW | 0.004 MW |
| Reactive Power Loss | 3.277 Mvar | 0.981 Mvar | 0.077 Mvar |
| Source Power Factor | 79.74% lagging | 82.98% lagging | 84.46% lagging |

## Major Findings

- **Peak LFC:** Transformer T1 reached **116.1% loading**, exceeding its rated capacity.
- **Peak LFC:** Bus1 voltage reached **95.0%**, indicating an undervoltage condition.
- **Normal LFC:** Bus5 reached **105.08%**, indicating a critical overvoltage condition.
- **Min LFC:** Bus5 reached **113.45%**, representing the highest voltage in the study.
- **Min LFC:** Bus6 reached **109.06%** and Bus1 reached **105.0%**.
- **Peak LFC** produced the highest active and reactive power losses.
- ETAP alert assessment identified **undervoltage, overvoltage, and transformer-overloading conditions**.

## Engineering Interpretation

The results demonstrate the effect of generation-load balance on system operating performance.

Under **Peak LFC**, the combination of minimum generation and peak demand produces the highest transformer loading and system losses. The Single Out configuration further represents a stressed network condition.

Under **Normal LFC**, transformer loading remains within acceptable limits, but overvoltage appears at the low-voltage buses, particularly Bus5.

Under **Min LFC**, the combination of maximum generation and minimum demand produces significantly higher bus voltages. Therefore, voltage regulation becomes the primary operating concern in this condition.

## Project Contents

```text
ETAP-Load-Flow-Analysis/
│
├── ETAP_Model/
│   └── ETAP project/model file
│
├── Figures/
│   ├── Figure_1_Bus_Voltage_Profile.png
│   ├── Figure_2_Transformer_Loading.png
│   ├── Figure_3_Power_Losses.png
│   └── Figure_4_ETAP_Alerts.png
│
├── Report/
│   └── ETAP_Load_Flow_Analysis_Final_Report.pdf
│
└── README.md
```

## Figures

### Figure 1 — Bus Voltage Profile

Comparison of bus voltage magnitudes for Peak LFC, Normal LFC, and Min LFC conditions.

### Figure 2 — Transformer Loading

Comparison of transformer loading under the three operating conditions.

### Figure 3 — Power Losses

Comparison of active and reactive power losses for Peak, Normal, and Min LFC conditions.

### Figure 4 — ETAP Alerts

Summary of critical and marginal operating-limit conditions identified by ETAP.

## Software and Tools

- **ETAP 19.0.1C**
- Adaptive Newton-Raphson Load Flow
- Power System Analysis
- Bus Voltage Analysis
- Transformer Loading Analysis
- Power Loss Analysis
- ETAP Alert Assessment

## Skills Demonstrated

- ETAP Load Flow Analysis
- Electrical power-system modeling
- Operating-scenario development
- Bus voltage profile analysis
- Transformer loading assessment
- Active and reactive power-loss analysis
- Operating-limit and alert assessment
- Engineering interpretation of simulation results

## Report

The complete technical analysis, including the **ETAP system one-line diagram, methodology, numerical results, figures, alerts, engineering interpretation, and conclusions**, is available in:

`Report/ETAP_Load_Flow_Analysis_Final_Report.pdf`

## Author

**Md Amjad**  
M.Tech — Electrical Power System Management  
**Jamia Millia Islamia, India**
