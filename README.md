# ETAP Load Flow Analysis under Different Operating Conditions

This project presents a three-scenario load-flow analysis of an electrical power system using ETAP.

## Operating Scenarios

| Scenario | Generation | Loading | Configuration |
|---|---|---|---|
| Peak LFC | Minimum Generation | Peak Load | Single Out |
| Normal LFC | Normal Generation | Normal Load | Normal |
| Min LFC | Maximum Generation | Minimum Load | Normal |

### Key Results

| Parameter | Peak LFC | Normal LFC | Min LFC |
|---|---:|---:|---:|
| Minimum Bus Voltage | 95.0% | 99.93% | 100.19% |
| Maximum Bus Voltage | 101.26% | 105.08% | 113.45% |
| Maximum Transformer Loading | 116.1% | 43.5% | 12.6% |
| Active Power Loss | 0.174 MW | 0.052 MW | 0.004 MW |
| Reactive Power Loss | 3.277 Mvar | 0.981 Mvar | 0.077 Mvar |

## Major Findings

- T1 reached 116.1% loading under Peak LFC.
- Bus1 reached 95.0% voltage under Peak LFC.
- Bus5 reached 113.45% voltage under Min LFC.
- Peak LFC produced the highest active and reactive losses.
- ETAP alert assessment identified undervoltage, overvoltage, and transformer-overloading conditions.

## Project Contents

- `ETAP_Load_Flow_Analysis_Final_Report.pdf` — complete technical report
- `Figure_1_Bus_Voltage_Profile.png`
- `Figure_2_Transformer_Loading.png`
- `Figure_3_Power_Losses.png`
- `Figure_4_ETAP_Alerts.png`

## Software

- ETAP 19.0.1C
- Adaptive Newton-Raphson Load Flow Method
- System frequency: 50 Hz

## Skills Demonstrated

ETAP Load Flow Analysis, operating-scenario development, bus voltage analysis, transformer loading analysis, power-loss analysis, ETAP alert assessment, and engineering interpretation of power-system simulation results.
