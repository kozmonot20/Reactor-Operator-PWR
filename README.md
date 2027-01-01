# ⚛️ Reactor-Operator-PWR

An interactive browser-based **3D Pressurized Water Reactor (PWR)** nuclear power plant simulation built on realistic thermodynamics, nuclear physics, and authentic plant operating procedures.

[![License: MIT](https://shields.io)](LICENSE)
![HTML5](https://shields.io)

---

## 🧪 Sürümler

| Sürüm | Dosya | Açıklama |
| :--- | :--- | :--- |
| **V1 (Orijinal)** | [`pwr-santral-optimize.html`](pwr-santral-optimize.html) | Optimize edilmiş temel PWR simülasyonu; fizik motoru, 3D kontrol odası ve kaza raporu orijinal olarak korunur. |
| **V2 Pro / Eğitim** | [`pwr-santral-v2.html`](pwr-santral-v2.html) | V1’in mevcut fizik motoru ve 3D ortamını temel alan gelişmiş sürüm; AFW, LPSI, containment spray, steam dump/bypass ve türbin overspeed koruması ekler. |
| **PS4 Pro** | [`pwr-santral-ps4.html`](pwr-santral-ps4.html) | V1 tabanlı, PS4 Pro web tarayıcısı ve DualShock 4 için uyarlanmış sürüm. |

V2, kontrol odası panellerine AFW pompası/vanası, LPSI, containment spray pompası/valfi ve steam bypass kontrolleri ile Türkçe hover açıklamaları; güncellenmiş `P` operasyon prosedürü; türbin aşırı devri ve muhafaza/hidrojen durumu göstergeleri ekler.

---

## 🚀 How to Run

Since the entire simulation is packaged into a standalone HTML file (`pwr-santral-optimize.html`), no build tools or dependencies are required:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/kozmonot20/Reactor-Operator-PWR
   ```
2. **Launch the simulation:**
   Open `pwr-santral-optimize.html` directly in any modern web browser (Chrome, Edge, Firefox, Safari).

---

## 🎮 Controls

| Key / Input | Action |
| :--- | :--- |
| **Mouse Click** | Lock pointer (click & drag to look around if unsupported) |
| **W, A, S, D** | Walk around the control room & facility |
| **Space** | Jump |
| **Left Click / E** | Press button or open valve |
| **Right Click / Q** | Throttle / close valve |
| **P** | Toggle operational procedure overlay |
| **DualShock 4 Left Stick** | Walk around the control room |
| **DualShock 4 Right Stick** | Look around |
| **Cross (X)** | Jump |
| **Square / R1** | Press a button or open a valve |
| **Circle / L1** | Throttle / close a valve |
| **Options** | Toggle operational procedure overlay |

---

## 📋 Step-by-Step Startup Procedure

1. **Primary Loop & Pressure Control**
   * **START** `RCP 1` and `RCP 2`.
   * Maintain primary system pressure at **155 bar** using the pressurizer heaters and sprays.
2. **Secondary Loop & Vacuum**
   * Start `MFW 1` and `MFW 2`.
   * Adjust the feedwater valve to maintain Steam Generator (`SG`) water level around **50%**.
   * Engage condenser vacuum.
3. **Achieving Criticality**
   * Withdraw safety banks `SA` and `SB`, followed by control banks `A`, `B`, and `C` to **100% (OUT)**.
   * Slowly withdraw Bank `D` while keeping **SUR below 1 DPM** *(Criticality is typically achieved around Bank D at 65%)*.
4. **Power Ascension**
   * Raise reactor power to **5% – 10%** by withdrawing Bank `D` slightly further or using `DILUTE` to reduce boron concentration.
5. **Turbine & Grid Synchronization**
   * Set `Governor` to **25%** to bring turbine speed to approximately **3000 RPM**.
   * When the synchroscope needle reaches the top (12 o'clock position), close the `MAIN BREAKER` to synchronize with the grid.
6. **Full Power & Steady Operation**
   * Switch Bank `D` to **AUTO**.
   * Gradually increase the `Governor`.
   * As **Xenon** builds up in the core over time, use `DILUTE` to reduce boron and maintain reactivity. At full power, the `Governor` should be around **90%**.

---

## 🚨 Accident & Emergency Recovery Scenario (LOCA)

Test your emergency response reflexes and core cooling systems under extreme failure conditions:

1. **Trigger the Accident:** While the reactor is generating power (**above 5% power**), engage `RPS BYPASS` to disable automatic emergency shutdown (SCRAM).
2. **Induce Coolant Loss:** Stop both main coolant pumps (`RCP 1` and `RCP 2`). Without forced circulation, a **LOCA** (Loss of Coolant Accident) will occur.
3. **Core Recovery:** Immediately after the **LOCA** occurs, activate the **HPSI** (High Pressure Safety Injection) system to restore emergency core cooling and stabilize the reactor.

---

## 📖 Nuclear Engineering Glossary

* **PWR (Pressurized Water Reactor):** A nuclear reactor design where primary coolant water is kept under high pressure to prevent boiling, transferring heat to a secondary steam loop.
* **RCP (Reactor Coolant Pump):** Main circulation pumps that transfer thermal energy from the reactor core to the steam generators.
* **SG (Steam Generator):** Heat exchangers that convert secondary water into steam using heat from the primary loop to drive the turbine.
* **MFW (Main Feedwater):** The pump and valve system responsible for supplying water into the steam generators.
* **Control Rod Banks (SA, SB, A, B, C, D):** Neutron-absorbing rod groups used to regulate or shut down the fission chain reaction (`SA` & `SB` are shutdown/safety banks; `A–D` are control banks).
* **SUR (Startup Rate):** The rate of reactor power increase measured in Decades Per Minute (DPM).
* **Criticality:** The balanced state where the nuclear fission chain reaction becomes self-sustaining at a steady rate.
* **DILUTE:** Reducing neutron-absorbing boric acid concentration in the primary coolant to increase reactivity or counteract fission product poisoning.
* **Xenon Buildup:** Accumulation of Xenon-135, a fission byproduct that absorbs neutrons and suppresses reactor power over time.
* **Governor:** The control mechanism that regulates steam flow into the turbine to maintain target rotational speed (RPM).
* **Synchroscope & Main Breaker:** The instrument indicating phase alignment between the generator and the power grid, and the breaker connecting the plant to the grid.
* **RPS (Reactor Protection System):** The automated safety system that trips the reactor if unsafe parameters are detected.
* **LOCA (Loss of Coolant Accident):** A critical failure mode where coolant flow or inventory is lost, risking severe core overheating.
* **HPSI (High Pressure Safety Injection):** An emergency core cooling system that injects borated water into the reactor vessel under high pressure during an accident.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
