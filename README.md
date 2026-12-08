# BJT multistage audio and RF transmitter

**EE/CE 208 Electronic Devices and Design Lab · Summer 2024 · American University of the Middle East (AUM), Kuwait**

## The problem

Design a transmitter from discrete bipolar junction transistors and understand how each amplifier stage shapes the signal.

## The idea

Three stages: a common-emitter audio amplifier, an LC resonant stage that generates the carrier and modulates the signal, and an RF power amplifier that drives the output.

## How it works

1. **Audio amplifier:** a common-emitter stage (input at the base, output at the collector) with a voltage gain of about 17.6
2. **LC oscillator / modulator:** a resonant LC tank picks the carrier frequency and passes the modulated signal on
3. **RF amplifier:** boosts the modulated signal for the antenna or speaker

All transistors were checked to be in the active region (V_C > V_B > V_E).

## Hardware

NPN BJTs, LC tank, resistors, capacitors (e.g. 2 × 100 pF in series for 50 pF; 1.5 µF ∥ 2.2 µF ≈ 891 nF in place of 820 nF).

## Circuits

Schematics and simulations from the report and slides, as separate image files in `circuits/`.

**The full three-stage transmitter (OrCAD)**

![The full three-stage transmitter (OrCAD)](circuits/full-transmitter.jpg)

**Stage 1: common-emitter audio amplifier**

![Stage 1: common-emitter audio amplifier](circuits/stage1-audio-amplifier.jpg)

**Stage 2: LC resonant stage**

![Stage 2: LC resonant stage](circuits/stage2-lc-oscillator.jpg)

**Stage 3: RF amplifier**

![Stage 3: RF amplifier](circuits/stage3-rf-amplifier.jpg)

## Software and tools

OrCAD PSpice.

## How to run it

The OrCAD block diagrams and input/output waveforms are in `docs/slides.pptx`.

## Results

All three stages amplify as designed in simulation. The hardest part was finding capacitor values close enough to the calculated ones: tolerance errors showed up as noise in the output, so values were built from series and parallel combinations.

## Figures

**Breadboard layout**

![Breadboard layout](images/breadboard-layout.jpg)

**Stage 1 input (green) and output (red)**

![Stage 1 input (green) and output (red)](images/stage1-waveforms.jpg)

**Stage 2 waveforms**

![Stage 2 waveforms](images/stage2-waveforms.jpg)

**Input/output over a higher frequency range**

![Input/output over a higher frequency range](images/high-frequency-waveforms.jpg)

**Output waveforms**

![Output waveforms](images/output-waveforms.jpg)

## Team

- Reemas Alsubaiei
- Joury
- Farah Alhayek

Instructor: Mr. Noor-Adin Al-shrah

Farah built and ran the OrCAD simulations of all three stages.

## What's in this repo

| Path | What it is |
|---|---|
| `docs/slides.pptx` | Presentation: BJT fundamentals, stages, OrCAD simulations, difficulties |
| `circuits/` | Schematic images |
| `images/` | Photos, plots, diagrams and screenshots |

## License

Reports, slides and figures are under [CC BY 4.0](LICENSE).

Student ID numbers have been removed from the published reports, slides and figures.

---
Part of [Farah AlHayek's portfolio](https://hayooka.github.io/#coursework).
