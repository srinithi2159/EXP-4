# EXPERIMENT NO. 4 – HALF WAVE AND FULL WAVE BRIDGE RECTIFIERS

| **Name:** |Srinithi C  | **Reg. No.:** |26015616 |
|---|---|---|---|
| **Date:** | 4-12-2026| **Batch / Section:** |26ODJ153 |

---

## AIM

To study the half wave and full wave bridge rectifiers with and without filter and to observe their input and output waveforms using Proteus.

## COMPONENTS AND EQUIPMENT REQUIRED

| S. No. | Components / Equipment |
|:---:|:---|
| 1 | Diodes |
| 2 | Resistor (load) |
| 3 | Capacitors (filter) |
| 4 | Step-down transformer |
| 5 | Voltmeter |
| 6 | Ammeter |
| 7 | Breadboard |
| 8 | CRO |
| 9 | Connecting wires |
| 10 | Simulation software – Proteus Design Suite |

## THEORY

A rectifier changes AC to DC and is an essential part of a power supply. The unique property of a diode, permitting current to flow in only one direction, is utilised in rectifiers.

### Half wave rectifier

Mains supply is applied to the primary of the step-down transformer. All the positive half cycles of the stepped-down AC supply pass through the diode and all the negative half cycles are eliminated. The peak value of the output voltage is less than the peak value of the input voltage by about 0.6 V because of the voltage drop across the diode. For a half wave rectifier, **Vrms = Vm/2** and **Vdc = Vm/π**, where Vrms is the RMS value of the output, Vdc is the average value of the output and Vm is the peak value of the output.

### Full wave bridge rectifier

During the positive half cycle of the secondary voltage, diodes D1 and D3 are forward biased and D2 and D4 are reverse biased, so current flows through the secondary winding, D1, the load resistor and D3. During the negative half cycle, D2 and D4 are forward biased and D1 and D3 are reverse biased, so current flows through the secondary winding, D2, the load resistor and D4. In both half cycles the current through the load resistor is in the same direction. The peak output voltage is less than the peak input voltage by about 1.2 V due to the drop across two diodes. For a full wave bridge rectifier, **Vrms = Vm/√2** and **Vdc = 2Vm/π**.

### Filters

All rectifier outputs contain a considerable amount of ripple in addition to the DC component. To remove the AC components, a filter is connected at the output of the rectifier. Capacitor input, choke input, RC, CRC, LC and CLC filters are commonly used; the capacitor input filter is the simplest and cheapest. A high-value capacitor C is connected in shunt with the load resistor RL. The capacitor charges to the peak voltage when a half cycle appears at the output. After the peak, the capacitor discharges slowly through RL, since the diode is reverse biased by the capacitor voltage. Before the capacitor voltage drops substantially, the next output cycle arrives and the capacitor recharges to the peak.

## PROCEDURE

1. Wire up the half wave rectifier circuit without capacitor after testing all the components.
2. Switch on the mains supply. Observe the transformer secondary voltage waveform and the output voltage waveform across the load resistor simultaneously on the CRO.
3. Connect the capacitor filter across the load and observe the waveforms. Repeat for different capacitor values.
4. Repeat the above steps for the full wave bridge rectifier.
5. Simulate both rectifiers, with and without filter, in Proteus and capture the input and output waveforms on the virtual oscilloscope.

## CIRCUIT DIAGRAMS

### Half wave rectifier without filter
<img width="1280" height="568" alt="WhatsApp Image 2026-12-05 at 10 54 17 PM" src="https://github.com/user-attachments/assets/8dcdd46d-c7be-4e20-ae5d-c84966cd2006" />

<img width="866" height="644" alt="WhatsApp Image 2026-12-05 at 10 38 53 PM" src="https://github.com/user-attachments/assets/b09abce6-149f-467c-8cbc-539de3e21510" />


**Figure 1:** Half wave rectifier without filter

### Half wave rectifier with filter
<img width="1280" height="630" alt="WhatsApp Image 2026-12-05 at 10 55 24 PM" src="https://github.com/user-attachments/assets/ba4f0684-1936-4a54-9560-9a608449e3b5" />

<img width="787" height="757" alt="WhatsApp Image 2026-12-05 at 11 02 41 PM" src="https://github.com/user-attachments/assets/57aaa516-411e-40ac-9b5f-17a103a6094e" />



**Figure 2:** Half wave rectifier with filter

### Full wave bridge rectifier without filter
<img width="1280" height="428" alt="WO FILTER" src="https://github.com/user-attachments/assets/a94d00bf-8ee1-4421-9cc7-414b298e9dd0" />

<img width="597" height="355" alt="WhatsApp Image 2026-12-05 at 10 46 18 PM" src="https://github.com/user-attachments/assets/1c167e08-c65c-4bcf-9973-4fa3cec2afb9" />



**Figure 3:** Full wave bridge rectifier without filter

### Full wave bridge rectifier with filter
<img width="575" height="666" alt="WhatsApp Image 2026-12-05 at 10 43 49 PM" src="https://github.com/user-attachments/assets/5ec14248-14cc-42b5-ae14-02a81dda8f06" />


<img width="1280" height="530" alt="WITH FIL" src="https://github.com/user-attachments/assets/6ade9e1c-7561-488d-ac2a-b70fe627a6a9" />




**Figure 4:** Full wave bridge rectifier with filter

## SIMULATION AND WAVEFORMS USING PROTEUS

Build each rectifier in Proteus, with and without the capacitor filter. Use the virtual oscilloscope to display the input (secondary) and output waveforms together, and paste the screenshots below.

### Half wave rectifier without filter – waveform

<img width="773" height="261" alt="WhatsApp Image 2026-12-05 at 10 41 58 PM" src="https://github.com/user-attachments/assets/ab6dfaa2-8318-45a4-a77e-463f57a034cb" />


**Figure 5:** Proteus waveform – half wave rectifier without filter

### Half wave rectifier with filter – waveform

<img width="773" height="261" alt="WITH FILTER HALF" src="https://github.com/user-attachments/assets/0b63e345-f9d4-4c37-b17d-83907dfba380" />

**Figure 6:** Proteus waveform – half wave rectifier with filter

### Full wave bridge rectifier without filter – waveform

<img width="569" height="333" alt="WhatsApp Image 2026-12-05 at 10 51 47 PM" src="https://github.com/user-attachments/assets/5a09fd9c-3a38-407c-af4c-0dfdef0abaac" />


**Figure 7:** Proteus waveform – full wave bridge rectifier without filter

### Full wave bridge rectifier with filter – waveform

<img width="754" height="266" alt="WITH FILTER FULL" src="https://github.com/user-attachments/assets/c4f032e4-da3e-4db0-a2dc-1bb6946e4002" />


**Figure 8:** Proteus waveform – full wave bridge rectifier with filter

## FORMULAE

### A. Half wave rectifier

- Average (DC) voltage: **Vdc = Vm / π**
- Average (DC) current: **Idc = Im / π**
- RMS voltage: **Vrms = Vm / 2**
- RMS current: **Irms = Im / 2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 1.21**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 40.6 %**
- Form factor: **FF = Vrms / Vdc = 1.57**
- Peak factor: **PF = Vm / Vrms = 2**
- Peak inverse voltage: **PIV = Vm**

### B. Full wave bridge rectifier

- Average (DC) voltage: **Vdc = 2Vm / π**
- Average (DC) current: **Idc = 2Im / π**
- RMS voltage: **Vrms = Vm / √2**
- RMS current: **Irms = Im / √2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 0.482**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 81.2 %**
- Form factor: **FF = Vrms / Vdc = 1.11**
- Peak factor: **PF = Vm / Vrms = √2 = 1.414**
- Peak inverse voltage: **PIV = Vm**

### C. With capacitor filter

- Half wave: **γ = 1 / (2√3 f C RL)**
- Full wave bridge: **γ = 1 / (4√3 f C RL)**

### D. Regulation

- **% Regulation = (VNL − VFL) / VFL × 100**

Vm – peak output voltage; Im – peak load current (Im = Vm / RL); RL – load resistance; f – supply frequency (50 Hz); C – filter capacitance; VNL – no-load voltage; VFL – full-load voltage.

## RESULT

Thus, the input and output waveforms of the half wave and full wave bridge rectifiers with and without filter were observed using Proteus.
