# exp_7_measurement_and_analysis_of_a_magic_tee

# Experiment 7 — Measurement and Analysis of a Magic Tee
---

## Aim

To measure the isolation between the E and H arms of a magic tee and study the characteristics of the magic tee.

## Apparatus Used

Klystron power supply, klystron mount, isolator, attenuator, frequency meter, VSWR meter, magic tee and matched terminations.

## Experimental Setup

<img width="863" height="215" alt="image" src="https://github.com/user-attachments/assets/ffa30dc6-d64e-4042-b5bd-a7d08833dc7c" />


---

## Theory

A four-port junction combining an E-plane and an H-plane tee is called a **hybrid tee**. When matching elements are introduced to reduce reflections it becomes a **magic tee**.

<img width="438" height="357" alt="image" src="https://github.com/user-attachments/assets/96c95d2e-d089-4a01-b7c8-d79df4788936" />


The arm forming an H-plane tee with the collinear arms is the **H-arm** (shunt arm); the arm forming an E-plane tee with them is the **E-arm** (series arm). The shunt and series arms are polarised — the voltage vectors in the two arms are perpendicular — so as long as nothing in the junction rotates the polarisation there can be no coupling between them. Posts and irises match the E and H arms to minimise reflections from these two ports.

The "magic" lies in how power divides among the arms:

* A signal fed into the shunt (H) arm divides equally and **in phase** into the two side arms, with no coupling to the E-arm.
* A signal fed into the series (E) arm also divides equally into the two side arms, but the halves are **180° out of phase**, with no coupling to the H-arm.
* Power fed into one side arm divides equally into the shunt and series arms with no coupling to the other side arm.

That is, **opposite arms of a magic tee are isolated**. The magic tee can also be used as a signal combiner: signals fed into both side arms combine in phase at the H-arm and 180° out of phase at the E-arm.

A magic tee is normally characterised by two quantities:

1. **Isolation between E and H arms** — with power P_E flowing into the E-arm and P_H flowing out of the H-arm (both collinear arms match-terminated):

   ```
   Isolation (dB) = −10 log₁₀ (P_H / P_E)
   ```

2. **Power division in the collinear arms** — the power fed into either the E or H arm should divide equally between the side arms when the opposite port is match-terminated. With P_C1 and P_C2 the side-arm powers:

   ```
   Coupling (dB) = −10 log₁₀ (P_C1 / P_H) = −10 log₁₀ (P_C2 / P_H)
   ```

---

## Procedure


1. Set up the equipment as shown in Figure.
2. Keep the control knobs of the klystron power supply as follows:

   | Control | Setting |
   |---|---|
   | Mode switch | AM |
   | Beam voltage knob | Fully anti-clockwise |
   | Repeller voltage knob | Fully clockwise |
   | Meter switch | Cathode voltage position |
3. Measure the values from the VSWR meter for E-Arm and H-Arm as input port.

## Observation (Measurement of isolation between E and H arms)

## Observation

 <img width="1600" height="1551" alt="image" src="https://github.com/user-attachments/assets/780223fa-3f11-40a7-b03c-f7dd9aa4834e" />

## Conclusion

1. The transmission and isolation properties of the **Magic (Hybrid) Tee** were characterized at an operating frequency of **9.45 GHz**.
2. High isolation of **34.5 dB** was obtained between the mutually perpendicular **E-arm (Port 4)** and **H-arm (Port 3)**, verifying that the cross-polarization prevents direct field coupling.
3. High cross-isolation of **31.8 dB** was measured between the two collinear arms (Port 1 and Port 2) when the E and H ports were terminated in matched loads.
4. Input signals fed to the H-arm divided into the two collinear ports with an equal split of approximately **3.1 dB to 3.2 dB** in-phase ($0^\circ$), whereas signals fed to the E-arm divided equally with a $180^\circ$ anti-phase difference, confirming the hybrid tee's simultaneous adder and differencer functions.

## Precautions

* Check the connections before switching on the kit.
* Make all connections properly.
* Take the observations carefully.

## Conclusion
thus the experiment is verified.
