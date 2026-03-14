## Password Protection using PIC Microcontroller

This project implements a **simple password-protected door/lock system** using a PIC microcontroller, a 4×4 keypad and a character LCD.  
The user enters a password on the keypad; if the code matches the stored value in EEPROM, the system grants access and activates the output (e.g. relay / door lock / buzzer). After three failed attempts, the alarm is latched.

### Project structure

- **`Code/Password Protection.c`** – Main firmware source code for the PIC microcontroller (written for MikroC‑style toolchains).
- **`Working Simulation/Password Protection.c`** – Simulation version of the code (if you need to tweak or test in Proteus / similar).
- **`Working Simulation/Password Protection.hex`** – Compiled HEX file for direct programming.
- **`Working Simulation/README.txt`** – Note about differences between simulation and real hardware.
- **`Circuit Diagram/`** – Schematic and design resources for the hardware implementation.
- **`LICENSE`** – License for this repository.

### Features

- **Password check with EEPROM storage** – Default password is set on first boot if no code is stored.
- **Change password with master code** – Master sequence on the keypad allows the user to change the stored password.
- **Access granted / denied messages** – Feedback shown on the LCD.
- **Alarm after 3 failed attempts** – Buzzer output is latched after too many wrong tries.

### Requirements

- A PIC microcontroller supported by your chosen IDE / compiler (the code is written in a MikroC‑style dialect and uses `Keypad_` and `Lcd_` libraries).
- A 4×4 matrix keypad.
- A 16×2 character LCD.
- Buzzer/relay or similar output on the configured PORTA pins.

### Building and flashing

1. **Open the project code**
   - Open `Code/Password Protection.c` in MikroC or your preferred PIC C compiler that supports the same peripheral libraries.
2. **Configure the MCU**
   - Select the correct PIC device and clock settings.
   - Make sure the keypad and LCD library connections match your physical wiring.
3. **Build**
   - Compile the project to generate a HEX file.
4. **Program the microcontroller**
   - Use your PIC programmer to flash the generated HEX (you can also use `Working Simulation/Password Protection.hex` if it matches your setup).

### Using the system

- On first power‑up, if no password is stored in EEPROM, the firmware writes a default code (see `Code/Password Protection.c`).
- Press `*` on the keypad to start password entry.
- Enter the current code followed by `#` to attempt access.
- Use the defined master code sequence (see code comments around the master code check) followed by `#` to enter **change‑password** mode.

### Getting it ready for GitHub

To create the Git repository and make the first commit from this folder:

```bash
git init
git add .
git commit -m "Initial commit: password protection using PIC"
```

Then create a new empty repository on GitHub and follow its instructions, which will typically look like:

```bash
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

After that, your project will be live on GitHub.

