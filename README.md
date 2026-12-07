# GSM Based Home Appliance Control System with Status Feedback Using LPC2129

## Project Overview

This project demonstrates SMS-based control of home-appliance prototypes using an **LPC2129 ARM7 microcontroller** and a GSM modem.

A user sends an SMS command to the SIM card installed in the GSM modem. The modem forwards the message to the LPC2129 through UART0. The controller checks the command and operates the corresponding output. The current output states are shown on a character LCD. A push button is provided as a manual override to switch the outputs OFF.

> **Prototype note:** The supplied source uses LCD addresses intended for a 20x4 character LCD. The project should first be tested with low-voltage demonstration loads (LEDs and a small DC motor). Do not connect household mains appliances directly to the microcontroller circuit.

## Features in the Supplied Source

- SMS command reception through a GSM modem.
- UART0 serial communication with the GSM modem.
- Control of two LED outputs representing lights.
- Control of a DC motor through an external motor-driver circuit, representing a fan.
- Buzzer output control.
- LCD display of the programmed ON/OFF states.
- Manual push-button interrupt intended to switch outputs OFF.
- Startup SMS and an invalid-command SMS attempt.

## Hardware Requirements

| Component | Purpose |
|---|---|
| LPC2129 ARM7 development board | Main controller |
| GSM modem board (for example, SIM800/SIM900-compatible board) | Receives SMS commands |
| SIM card and suitable cellular service | GSM communication |
| 20x4 character LCD | Displays output states used by the current source |
| Two LEDs with suitable series resistors | Light 1 and Light 2 indicators |
| DC motor / small DC fan | Fan demonstration load |
| Suitable motor-driver circuit (for example, L293D where electrically suitable) | Drives the motor; never drive a motor directly from a GPIO |
| Buzzer with a suitable driver if required | Audible indication |
| Push button and pull-up arrangement | Manual override input |
| Regulated power supplies, jumper wires and prototyping board | Power and connections |

The exact GSM power supply, logic-level interface, motor supply and driver must be selected from the datasheets for the modules actually used.

## Software Requirements

- Embedded C toolchain/IDE that supports the LPC2129.
- LPC21xx device header provided by the toolchain (the source includes `lpc21xx.h`).
- Programmer/debugger compatible with the LPC2129 development board.

## Repository Structure

```text
GSM-Based-Home-Appliance-Control-System/
├── Source_Code/
│   ├── project.c
│   ├── uart.h
│   ├── lcd_driver.h
│   └── delay.h
├── Documentation/
│   └── GSM_Based_Home_Appliance_Control_System_Documentation.docx
├── Images/
│   ├── block_diagram.png
│   ├── circuit_diagram.png
│   └── hardware_setup.jpg
├── README.md
└── .gitignore
```

Add the `Images` files only after creating or obtaining the actual diagrams/photos. Do not leave empty or misleading image placeholders in the final repository.

## Source Files

| File | Description |
|---|---|
| `project.c` | Main application. Configures GPIO, UART0, LCD and EINT0; sends GSM AT commands; receives SMS text; compares commands; controls outputs and updates the LCD. |
| `uart.h` | UART0 initialization and transmit/receive helper functions. |
| `lcd_driver.h` | Character LCD initialization and command/data/string helper functions. |
| `delay.h` | Timer0-based delay functions. |
| `gsm1.c` | Alternate/older main-program version supplied separately. It should not be compiled together with `project.c` because both files define `main()`. Keep it outside the active build or in an `Old_Versions/` folder if needed. |

## SMS Commands

The current `project.c` compares the following exact lowercase message strings:

| SMS message | Programmed action |
|---|---|
| `light1on` | Turns Light 1 indicator ON |
| `light1off` | Turns Light 1 indicator OFF |
| `light2on` | Turns Light 2 indicator ON |
| `light2off` | Turns Light 2 indicator OFF |
| `fanon` | Sets the motor-control outputs for fan ON |
| `fanoff` | Sets the motor-control outputs for fan OFF |
| `buzzeron` | Sets the buzzer output to its programmed ON state |
| `buzzeroff` | Sets the buzzer output to its programmed OFF state |

Send the command text exactly as shown. The source currently does **not** implement an SMS command that replies with the complete status of all appliances, and successful commands do not currently trigger a confirmation SMS.

## Pin Mapping Used by the Supplied Source

Verify the board's actual pinout before making connections.

| LPC2129 port pin / signal | Function in source |
|---|---|
| P0.0 / TXD0 | UART0 TX to GSM modem RX |
| P0.1 / RXD0 | UART0 RX from GSM modem TX |
| P0.4–P0.11 | LCD data bus D0–D7 |
| P0.12 | LCD RS |
| P0.13 | LCD Enable |
| P0.16 / EINT0 | Manual push-button interrupt input |
| P0.17 | LED 1 output |
| P0.18 | LED 2 output |
| P0.19 | Motor-driver control output m1 |
| P0.20 | Motor-driver control output m2 |
| P0.21 | Buzzer control output |

The LCD driver maps the data bus to `P0.4–P0.11` and uses `P0.12` for RS and `P0.13` for Enable. The display row addresses in `project.c` (`0x80`, `0xC0`, `0x94`, `0xD4`) correspond to the usual four-row layout of a 20x4 LCD.

## How the System Works

1. The LPC2129 initializes its GPIO pins, UART0, LCD and external interrupt.
2. The controller sends AT commands to configure the GSM modem for SMS text mode and incoming-message notifications.
3. A user sends one of the supported SMS commands to the SIM number in the GSM modem.
4. The GSM modem sends the SMS notification and message body to the LPC2129 over UART0.
5. The program reads the message and compares it with the supported command strings.
6. For a recognized command, the controller changes the relevant output and updates the LCD.
7. For an unrecognized command, the program attempts to send an invalid-command SMS.
8. The manual interrupt routine is intended to switch the programmed outputs OFF and update the LCD.

## Build and Programming

The exact build command depends on the compiler and board support package installed in your lab. Open `project.c` in an LPC2129-compatible Embedded C IDE/toolchain, ensure the LPC21xx device header is available, select the correct target/device settings, compile, and program the board using the compatible programmer.

Only `project.c` should be used as the active application source alongside its headers. Do not add `gsm1.c` to the same build unless you first merge the required code and remove the duplicate `main()`.

## Important Checks Before Hardware Testing

1. **Protect the phone number:** The supplied `project.c` contains a hard-coded recipient phone number in the startup and invalid-command SMS code. Replace it with the intended test number before testing. Do not publish a personal phone number in a public repository. Consider moving it to a private configuration file that is not committed.
2. **LCD size:** Use a 20x4 LCD with the current display addresses, or modify the LCD positioning code if using a 16x2 LCD.
3. **Buzzer polarity:** In the current source, `IOCLR0 = b` is used for buzzer ON and `IOSET0 = b` for OFF. This is active-low behavior. Verify the actual buzzer driver circuit; the source comments describing it as active-high are inconsistent.
4. **Motor driver:** Never connect the DC motor directly to an LPC2129 GPIO pin. Use a suitable motor driver and a separate motor supply as required.
5. **GSM supply and UART levels:** Check the exact GSM breakout-board power requirements and UART logic-level compatibility. A bare GSM module may require a supply capable of handling high current bursts.
6. **Interrupt routine:** The current EINT0 interrupt service routine performs LCD operations and delays. This is not recommended for a robust interrupt design; a safer implementation sets a flag in the ISR and performs display/output work in the main loop.
7. **SMS parsing:** The current receive logic assumes a particular modem notification format and does not provide robust timeout, malformed-message or buffer-error handling.
8. **Mains safety:** Test using low-voltage loads first. Any real AC appliance switching requires correctly rated isolated switching hardware, suitable protection and qualified supervision.

## Testing Checklist

- [ ] Confirm the LPC2129 board powers up correctly.
- [ ] Confirm the LCD initializes and displays the status lines.
- [ ] Confirm the GSM modem responds to AT commands and registers on the network.
- [ ] Test `light1on` and `light1off`.
- [ ] Test `light2on` and `light2off`.
- [ ] Test `fanon` and `fanoff` with the motor driver and low-voltage motor.
- [ ] Test `buzzeron` and `buzzeroff` after confirming driver polarity.
- [ ] Test the manual push button.
- [ ] Test an invalid SMS command.

## Current Limitations / Future Improvements

- Add an SMS reply after every successful command.
- Add a status-query command that reports all output states.
- Improve SMS parsing, timeout handling and input validation.
- Move LCD updates and long delays out of the interrupt service routine.
- Add authorized-number checking or command authentication.
- Add a properly isolated and protected relay interface only if real appliances must be controlled.

## Documentation

See the Word report in the `Documentation/` folder for the project title, abstract, objectives, hardware/software requirements, source-file descriptions, pin mapping, working principle, testing plan, limitations and conclusion.

## Disclaimer

This repository describes an educational prototype. Hardware connections must be checked against the exact module datasheets and LPC2129 board schematic. Do not connect mains-voltage appliances directly to the microcontroller or an unverified driver circuit.
