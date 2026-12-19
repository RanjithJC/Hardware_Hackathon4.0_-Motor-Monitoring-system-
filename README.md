# Hardware_Hackathon4.0_-Motor-Monitoring-system-
# Predictive Maintenance for Industrial Machinery

**Team Biorockers** | Hardware Hackathon 4.0 | Problem Statement 03

A low-cost, retrofit condition-monitoring node for PCB manufacturing equipment and CNC machines. It senses **vibration, temperature, motor current and sound**, learns what normal operation looks like, and is designed to give early maintenance alerts as the machine degrades, without significant modification to the machine.


## 1. Project details

### Problem statement
PCB manufacturing equipment and CNC machines suffer unexpected breakdowns from motor degradation, bearing wear, mechanical misalignment, overheating and transmission failures. Many existing machines have no built-in condition monitoring, so manufacturers rely on scheduled maintenance or repair after failure.

The task is a low-cost, retrofit predictive maintenance system that monitors vibration, temperature, electrical current and acoustic signatures, establishes normal operating behaviour, identifies progressive degradation and gives early maintenance alerts without significant modification to existing machinery.

### Target users
- Small and mid-size manufacturers running PCB manufacturing equipment or CNC machines
- Maintenance engineers who need condition data from older machines that have no built-in monitoring

### Approach
| Step | What happens |
|---|---|
| **Sense** | MPU-6050 (vibration), DS18B20 (temperature), ACS712 (motor current), ICS-43434 I2S microphone (acoustic) |
| **Learn** | Record normal behaviour during healthy operation as a baseline |
| **Alert** | Track drift from the baseline, show a health score on the OLED, sound the buzzer, and report to a dashboard |

Planned processing: windowed features (RMS, peak, kurtosis, FFT peak, mean current, temperature trend), an anomaly score against the learned baseline, and a trend measure for progressive degradation, combined into a 0-100 health score.

### Demo plan (simulated faults on a BO motor)
| Fault | How | Sensor expected to respond |
|---|---|---|
| Imbalance | Tape or clay on the shaft | MPU-6050, microphone |
| Friction / jam | Gently pinch the shaft | ACS712 (current) |
| Overheating | Warm the DS18B20 probe against the motor | DS18B20 |
| Bearing-like noise | Grit or a loose washer near the shaft | Microphone, MPU-6050 |

These are expected responses and still need to be confirmed in testing.

---

## 2. Wiring

The controller is the **GD001 Glyph C3** (ESP32-C3). Pins below are as drawn in our schematic.

| Signal | Glyph C3 pin | Notes |
|---|---|---|
| I2C SDA / SCL | SDA, SCL | MPU-6050 and OLED share the bus |
| Mic WS | GPIO10 | ICS-43434, I2S |
| Mic SCK | GPIO6 | ICS-43434, I2S |
| Mic SD | GPIO7 | ICS-43434, I2S |
| DS18B20 DQ | GPIO3 | 10K pull-up to supply |
| ACS712 OUT | A1 | 10K / 20K divider (see below) |
| Buzzer | A2 | Q1 transistor driver, 1K base resistor |

**Module pin order (checked on our boards):**
- OLED: GND, VDD, SCK, SDA
- MPU-6050 (HW-123E): VCC, GND, SCL, SDA, XDA, XCL, ADO, INT (XDA, XCL, INT unused, ADO to GND)
- ACS712-05B header: GND, OUT, VCC; the two screw terminals are the current path (IP+, IP-)

**ACS712 output protection:** the ACS712 runs from 5 V, so its output can exceed what the ESP32-C3 ADC tolerates. A 10K / 20K divider (R3 / R4) scales it by 20 / 30. In firmware, multiply the ADC voltage by 1.5 to recover the sensor voltage. Record the zero-current reading at startup and subtract it. A small BO motor draws little current, so average many ADC samples.

**Motor current path:** 18650 cell (+) to ACS712 IP+, ACS712 IP- to motor, motor (-) and cell (-) to ground. The motor supply is kept separate from the logic supply, with only ground shared.

### Bill of materials

| Component | Qty | Role |
|---|---|---|
| GLYPH C3 (GD001, ESP32-C3) dev board | 1 | Controller, WiFi |
| MPU-6050 sensor (HW-123E) | 1 | Vibration |
| G-SENSE ICS-43434 MEMS I2S microphone | 1 | Acoustic |
| Waterproof DS18B20 temperature probe | 1 | Temperature |
| Current sensor (ACS712-05B) | 1 | Motor current |
| 0.96-inch OLED display module | 1 | Health score display |
| Single-cell battery holder | 1 | Holds the cell |
| FR4 zero board (perfboard), 4.5 x 5 cm | 2 | Prototype board |

### Build instructions
1. Solder headers to the Glyph C3 and the microphone board, which ship without headers.
2. Connect the sensors as in the wiring table. Mount the MPU-6050 rigidly on the motor body (tape, zip tie or glue).
3. Wire the ACS712 divider (10K / 20K) between its OUT pin and A1. Put the ACS712 in series with the motor supply.
4. Add the 10K pull-up on the DS18B20 data line, and the Q1 + 1K driver for the buzzer.
5. Install the ESP32-C3 board support in your toolchain and flash the firmware from `firmware/`. 
6. Run the motor healthy to record the baseline, then introduce the demo faults.


## 3. CAD and PCB

| Item | Link |
|---|---|
| Schematic (image) | <img width="2203" height="1518" alt="SCH_lion_circuits_temp_1-lion_circuits_temp_2026-12-17" src="https://github.com/user-attachments/assets/46f1c422-b4ea-4f05-b275-74dcdc0174b3" />
|
| EasyEDA project | 
The Glyph C3 symbol comes from the PCB Cupid hardware library (`pcbcupid_symbol_lib.kicad_sym`).

---

## 4. Demo video

| Item | Link |
|---|---|
| Demo video | https://drive.google.com/file/d/1PQnYc3M0u0gk3MiYMk11kppALkp1vide/view?usp=drivesdk
---

## 5. FirmGen task list screenshots

Screenshots of FirmGen's generated plan and iteration history:

<img width="1544" height="937" alt="image" src="https://github.com/user-attachments/assets/ababf345-262d-457c-83c3-ed4b4dd18903" />
<img width="1224" height="951" alt="image" src="https://github.com/user-attachments/assets/3afd3910-2a9a-4581-848c-8c2e37ce96fd" />
---

## Current limitations
- Firmware and the analytics pipeline are in progress; **no measured performance, accuracy or detection results are claimed**.
- Fault responses listed in the demo plan are expected behaviours that are not yet verified.
- Alert thresholds will be set during testing.
- The ACS712-05B has low sensitivity for a small BO motor, so current readings are noisy and need averaging and zero-offset calibration.
- Demonstrated on a small BO motor, not on a real PCB or CNC machine.
- The first schematic revision is being finalised, in particular the separation of the 3.3 V and 5 V supply rails and the motor current path.

---

**Team Biorockers**
