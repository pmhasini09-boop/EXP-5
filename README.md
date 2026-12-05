# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name: Hasini P** | | **Reg. No.: 26018235** | |
|---|---|---|---|
| **Date: 05/12/2026** | | **Batch / Section: 260DJ084** | |

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation

<img width="1280" height="459" alt="ex5d1" src="https://github.com/user-attachments/assets/22da5416-3017-45fb-bb3d-0d0026aa667b" />

**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="1600" height="698" alt="ex5d2" src="https://github.com/user-attachments/assets/c4ba87b5-0c8a-446b-bb6f-741f3a50de8f" />

**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="867" height="355" alt="ex5d3" src="https://github.com/user-attachments/assets/b506cfc0-e5d6-4120-8fcc-25014ae7c004" />

<img width="796" height="306" alt="ex5d4" src="https://github.com/user-attachments/assets/e16f2cad-5626-4d99-8923-f8fffadfd11d" />

**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="820" height="570" alt="ex5d5" src="https://github.com/user-attachments/assets/5c468790-1627-48aa-90b9-17ec24af3db5" />

**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation 

<img width="1280" height="664" alt="ex5d6" src="https://github.com/user-attachments/assets/f239f52b-024d-4618-98ca-4b9f2a549e9c" />

### B. Load regulation

<img width="1280" height="724" alt="ex5d7" src="https://github.com/user-attachments/assets/caf69189-ea84-4056-af92-9c98d347a8bd" />

## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1600" height="993" alt="ex5d8" src="https://github.com/user-attachments/assets/327c943a-88be-45e7-bd7b-a7c5bbc89bd6" />

**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="1600" height="970" alt="ex5d9" src="https://github.com/user-attachments/assets/fe88ae87-93e3-42d6-aa0b-a9215f87b783" />

**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
