# EXPERIMENT NO. 4 – HALF WAVE AND FULL WAVE BRIDGE RECTIFIERS

| **Name: Harijothi R** | | **Reg. No.: 26018293** | |
|---|---|---|---|
| **Date:25.11.2026** | | **Batch / Section:26ODJ121** | |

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
<img width="1600" height="821" alt="image" src="https://github.com/user-attachments/assets/b04e2c6a-c3f5-4c4c-9d24-37f26e0f1cc1" />


**Figure 1:** Half wave rectifier without filter

### Half wave rectifier with filter
<img width="1490" height="674" alt="image" src="https://github.com/user-attachments/assets/c5544558-b1db-4164-bce7-152b618c9e48" />
TABULATION:
<img width="1600" height="561" alt="image" src="https://github.com/user-attachments/assets/770fbba4-67ab-4171-a164-93275e117be7" />


**Figure 2:** Half wave rectifier with filter

### Full wave bridge rectifier without filter
<img width="1600" height="639" alt="image" src="https://github.com/user-attachments/assets/030e64cf-f47e-4138-9a29-5ab7f7f1a610" />

**Figure 3:** Full wave bridge rectifier without filter

### Full wave bridge rectifier with filter
<img width="1560" height="576" alt="image" src="https://github.com/user-attachments/assets/7f30a6bc-8bc3-42de-be50-2a00e5114144" />
TABULATION:
<img width="1600" height="607" alt="image" src="https://github.com/user-attachments/assets/c7530f65-1fee-4574-ac64-309099c87d25" />


**Figure 4:** Full wave bridge rectifier with filter

## SIMULATION AND WAVEFORMS USING PROTEUS

Build each rectifier in Proteus, with and without the capacitor filter. Use the virtual oscilloscope to display the input (secondary) and output waveforms together, and paste the screenshots below.

### Half wave rectifier without filter – waveform
<img width="1057" height="512" alt="image" src="https://github.com/user-attachments/assets/2df5c604-2638-4db3-9cc1-5d63d8cf8120" />
<img width="1600" height="781" alt="image" src="https://github.com/user-attachments/assets/37a10dbd-3d68-4ba4-9e8e-9df2b41c12ab" />

**Figure 5:** Proteus waveform – half wave rectifier without filter

### Half wave rectifier with filter – waveform
<img width="868" height="488" alt="image" src="https://github.com/user-attachments/assets/313c0cf5-96aa-4ac9-bf34-ada66d988ab1" />
<img width="1592" height="760" alt="image" src="https://github.com/user-attachments/assets/c98ce466-029f-4ae2-8004-ad6626ed17f5" />
<img width="1600" height="911" alt="image" src="https://github.com/user-attachments/assets/6869264c-6f27-4525-b050-02df12b5695e" />


**Figure 6:** Proteus waveform – half wave rectifier with filter

### Full wave bridge rectifier without filter – waveform
<img width="906" height="498" alt="image" src="https://github.com/user-attachments/assets/aa8487b5-da00-4503-9f44-154160fe83ba" />
<img width="750" height="396" alt="image" src="https://github.com/user-attachments/assets/939276ee-d3be-4e7e-98cd-0b0c81b55763" />


**Figure 7:** Proteus waveform – full wave bridge rectifier without filter

### Full wave bridge rectifier with filter – waveform
<img width="905" height="530" alt="image" src="https://github.com/user-attachments/assets/7edc6bb9-600c-4f30-955b-2e9dbafbd552" />

<img width="757" height="406" alt="image" src="https://github.com/user-attachments/assets/b1bc602c-cb75-4764-8ca5-456a112793e8" />
<img width="1600" height="927" alt="image" src="https://github.com/user-attachments/assets/b59abebc-f153-4aa4-8e10-17a6cce5a58c" />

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
