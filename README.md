# MG4 EVSE Reverse Engineering

Reverse engineering of the Shanghai Chargedot portable EVSE (granny charger) supplied with the MG4 in Australia.

This project aims to document the hardware, firmware, communication protocols and internal operation of the EVSE.

## Device Information

| Specification | Value |
|---|---|
| Manufacturer | Shanghai Chargedot New Energy Technology Co., Ltd. |
| Model | AS-EVAP23008-26-AUS(C)-CPD |
| Part number | 7911600110002 |
| Hardware version | V1.2 |
| Input voltage | 230V AC ±15% |
| Rated current | 8A |
| Connector | Type 2 |
| Protection rating | IP67 |

## Hardware

| Component | Part number / description |
|---|---|
| Microcontroller | STM32F030C8T6 |
| Power supply | Mornsun LDE05-20B12 |
| Power relays | 2 × Hongfa HF161F-W |
| Voltage sensor | Miniature voltage transformer |
| Current sensor | Current transformer |
| Leakage detection | Residual-current sensing module (likely) |
| Debug interface | SWD |
| Debug connector | P6 |
| Logic voltage | 3.3V |

Some component identities and functions remain unconfirmed.

## Photos

<table>
  <tr>
    <td width="20%">
      <img width="100%" alt="Photo 1" src="https://github.com/user-attachments/assets/47f238fd-aecb-4b21-81ed-bdd1b6289b2f" />
    </td>
    <td width="20%">
      <img width="100%" alt="Photo 2" src="https://github.com/user-attachments/assets/8a2b332d-3181-4162-9e43-f35ea5a0b2eb" />
    </td>
    <td width="20%">
      <img width="100%" alt="Photo 3" src="https://github.com/user-attachments/assets/b98100e7-37eb-4348-baa1-c19e3bee14e4" />
    </td>
    <td width="20%">
      <img width="100%" alt="Photo 4" src="https://github.com/user-attachments/assets/8e665359-1bed-463f-ac9b-2c66bfcfb791" />
    </td>
    <td width="20%">
      <img width="100%" alt="Photo 5" src="https://github.com/user-attachments/assets/dc9a85c1-de71-4a8f-8db8-50f75eabb967" />
    </td>
  </tr>
</table>

### Microcontroller

The EVSE uses an STM32F030C8T6 microcontroller.

- ARM Cortex-M0
- 48 MHz clock speed
- 64 KB flash memory
- 8 KB SRAM
- LQFP-48 package
- Serial Wire Debug (SWD)

## Debug Port

The five-pin P6 header provides access to the STM32 SWD interface.

Pinout from left to right, viewed with the STM32 below the header:

```
                                  
 ┌───────────────────────────────┐
 │  1     2     3     4     5    │ P6
 └───────────────────────────────┘
   RST   GND   CLK   DIO   3V3
```

| Pin | Signal |
|---|---|
| 1 | NRST |
| 2 | GND |
| 3 | SWCLK |
| 4 | SWDIO |
| 5 | VDD (3.3V) |

The SWD interface has been tested using a ST-Link V2 and OpenOCD.

**Do not connect a debugger while the EVSE is connected to mains power.**

## Firmware Extraction

### Required software

- OpenOCD
- ST-Link USB drivers
- Ghidra (optional, for disassembly)

### Connect to the STM32

```powershell
.\bin\openocd.exe -f interface/stlink-hla.cfg -c "transport select hla_swd" -f target/stm32f0x.cfg -c "adapter speed 100; init; shutdown"
```

### Dump the original firmware

```powershell
.\bin\openocd.exe -f interface/stlink-hla.cfg -c "transport select hla_swd" -f target/stm32f0x.cfg -c "adapter speed 100; init; dump_image MG4_EVSE_original.bin 0x08000000 0x10000; shutdown"
```

### Firmware information

| Property | Value |
|---|---|
| Architecture | ARM Thumb / Cortex-M0 |
| Flash base address | `0x08000000` |
| Flash size | 65,536 bytes |
| SRAM base address | `0x20000000` |
| Readout protection | Original flash successfully read |

Original firmware SHA-256:

```
B59A6169D7A7B6ED33C6172B839E0C9BFBBA237694BB82E8178D0B79EF96135E
```

Verify the backup using PowerShell:

```powershell
Get-FileHash .\MG_EVSE_original.bin -Algorithm SHA256
```

## Firmware Analysis

The firmware contains STM32 HAL library references and several named application tasks.

| Task | Apparent purpose |
|---|---|
| `TASK_CP_NAME` | Control pilot processing |
| `TASK_BUSINESS_LOGIC_NAME` | Main charging state machine |
| `TASK_TEM_GKOSON_NAME` | Temperature monitoring |
| `APP_TASK_START_NAME` | Application initialization |

Additional findings include:

- Hardware timer-based PWM generation.
- ADC-based analogue measurements.
- Independent watchdog.
- USART1-based metering communication.
- A 24-byte measurement packet parser.
- An apparently unused USART2 interrupt handler.
- Multiple control pilot current profiles.

## Control Pilot

The EVSE uses a 1 kHz PWM control pilot signal to communicate the maximum available charging current to the vehicle.

For the standard 6–51A signalling range:

```
Current (A) = Duty cycle (%) × 0.6
Duty cycle (%) = Current (A) / 0.6
```

### Reference PWM values

| Current | Duty cycle |
|---:|---:|
| 6A | 10.00% |
| 8A | 13.33% |
| 10A | 16.67% |
| 11A | 18.33% |
| 12A | 20.00% |
| 13A | 21.67% |
| 15A | 25.00% |
| 16A | 26.67% |

### Observed firmware profiles

Preliminary disassembly indicates that the original firmware contains three current profiles corresponding approximately to 8A, 10A and 13A.

The Australian version initializes the 8A profile during startup. The existence of additional software profiles does not establish that the Australian hardware is rated for those currents.

## References

- [STM32F030 documentation](https://www.st.com/en/microcontrollers-microprocessors/stm32f030c8.html)
- [OpenOCD](https://openocd.org/)
- [Ghidra](https://github.com/NationalSecurityAgency/ghidra)
- [OpenEVSE](https://github.com/OpenEVSE/open_evse)
- IEC 61851
- IEC 62752

## Disclaimer

This project is intended for research, documentation and educational purposes.

The EVSE contains hazardous mains voltages and safety-critical charging circuitry. Firmware modifications may invalidate electrical safety certification, warranty and regulatory compliance.

The original Australian unit is rated for 8A. Higher-current operation has not been validated.

This project is not affiliated with MG, SAIC Motor or Shanghai Chargedot. Original manufacturer firmware remains the property of its respective copyright holders.
