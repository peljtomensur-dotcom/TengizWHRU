# WHRU B (Train B) — Deviation Report

Comparison of Control & Interlock Description, Cause & Effect Diagram, and P&ID for
**WHRU B — 091-1840-PU-003-B** (KMG PetroChem Gas Separation Unit, project O-1850-026-19).

## Source Documents

| # | Document | Number | Rev |
|---|----------|--------|-----|
| 1 | Control & Interlock Description | 4510-FB-VD-BO611001PU0030002 | U02 |
| 2 | Cause & Effect Diagram | 4510-FB-VD-BO611001PU0030003 | U01 |
| 3 | P&ID — WHRU B | 4510-FB-VD-BD611001PU0030002 | U02 |

Tag convention: control functions `1840-I-nnnn`, safety functions `1840-SI-mmmm`.

## Files

| File | Contents |
|------|----------|
| `WHRU_B_Deviation_Report.xlsx` | Full report workbook, 5 sheets: Cover, Interlock Summary, Instrument Index, Deviation Register, P&ID Verification |
| `WHRU_B_Interlock_Summary.csv` | 5 interlocks (4× safety `1840-SI`, 1× control `1840-I`) with initiators, actions, resets, alarms, and deviations |
| `WHRU_B_Instrument_Index.csv` | 59 instrument / command / status / alarm tags with presence in each document and associated interlock |
| `WHRU_B_Deviation_Register.csv` | 12 deviations ranked by severity (2 CRITICAL, 4 HIGH, 3 MEDIUM, 3 LOW) with recommended actions |
| `WHRU_B_PID_Verification.csv` | Check of whether interlock tags are shown on the P&ID next to each instrument/signal |

## Key Findings

- **2 interlocks missing from the C&E diagram:** `1840-SI-3117` (GTG Unit 2 trip) and `1840-I-1301` (seal air fan auto changeover).
- **Interlock numbering mismatch:** C&E uses `1840-03-21xx`; Control Narrative uses `1840-SI-31xx`.
- **Tag suffix mismatches** on reset/alarm tags for `1840-SI-3105` and `1840-SI-3113` (`-S` vs `-3`/`-5`), and `ZIC` vs `ZSC` prefix on guillotine closed switch `1847806-4B`.
- **P&ID verification inconclusive** from extracted images — manual check on the full-resolution P&ID is required to confirm interlock tags are printed next to instruments.
