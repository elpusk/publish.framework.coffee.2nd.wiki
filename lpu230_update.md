firmware update program was created using FTXUI in C++ to work on both Windows and Linux. The program includes a user interface (UI) with several components.

# UI Components
The user interface is composed of several key elements:

## Main Dialog Box: This is the primary window for interaction.
- Title String Box: Located at the top, it displays the program name, version, and the absolute path of the selected ROM or BIN file. The program name is always "lpu230_update," and the version is in the format "v1.2," showing major and minor versions.
- Main Button: This button can display either "Update" or "Exit". Selecting "Update" starts the firmware update, while selecting "Exit" closes the program.
- Main Progress Bar: Shows the progress of the firmware update.
<img width="911" height="515" alt="image" src="https://github.com/user-attachments/assets/4ae92142-cf59-4e25-bb96-ef1d463f9449" />
<img width="900" height="507" alt="image" src="https://github.com/user-attachments/assets/d0ceb20c-af5d-4d27-a3ea-ebe26a567dbb" />
<img width="932" height="525" alt="image" src="https://github.com/user-attachments/assets/268fb2ba-d88a-4a76-8b90-743e1ff965df" />

## ROM Dialog Box: This dialog allows the user to select a file with a .rom or .bin extension.
<img width="932" height="525" alt="image" src="https://github.com/user-attachments/assets/f90f5370-6661-4e6d-9698-8d4387d86bf0" />

## Firmware Dialog Box: Appears after a .rom file is selected in the ROM dialog box, displaying all firmware files within the .rom file for the user to choose from.
<img width="884" height="496" alt="image" src="https://github.com/user-attachments/assets/70617a7c-634e-473a-8524-7fe840344848" />

# Command-Line Options
The program can be launched with several command-line options:

* --file or -f: Specifies the path to the ROM or BIN file to be used.
* --device or -d: Specifies the path of the device to be updated. If this option is omitted, the program targets the first device it finds connected to the PC.
* --help or -h: Displays the help message and ignores all other options.
* --quiet or -q: Activates a silent mode where no screen is displayed, and only a log file is created. This cannot be used with --quietabsolute.
* --quietabsolute or -qa: Activates a fully silent mode with no screen display and no log file creation. This cannot be used with --quiet.
* --mmd1100_iso_mode: Sets the MMD1100 device to ISO mode after the update. This cannot be used with --mmd1100_binary_mode.
* ~~--mmd1100_binary_mode: Sets the MMD1100 device to Binary mode after the update. This cannot be used with --mmd1100_iso_mode.~~

# Program States and Events
The program's behavior is defined by its states and the events that trigger transitions between them.

## States
* s-unini: Uninitialized state, before program start or after program exit.
* s-ini: Initialized state, where the "Main Button" in the "Main Dialog Box" displays "Update" and is selectable.
* s-selfile: File selection state, waiting for the user to choose a ROM or BIN file from the "ROM Dialog Box".
* s-selfirm: Firmware selection state, waiting for the user to select firmware from the "Firmware Dialog Box".
* s-sellast: Final confirmation state, waiting for the user to confirm the update execution.
* s-ing: In-progress state, where the firmware update is actively running and the "Main Button" is disabled.
* s-scom: Successful completion state, waiting for program exit after a successful update. The "Main Button" displays "Exit".
* s-ecom: Error completion state, waiting for program exit after an abnormal update termination. The "Main Button" displays "Exit".

## Events
* e-exe: Program start.
* e-exit: User clicks the "Exit Main Button".
* e-start: User clicks the "Update Main Button".
* e-sfile-or: User selects a ROM file and clicks OK in the "ROM Dialog Box".
* e-sfile-ob: User selects a BIN file and clicks OK in the "ROM Dialog Box".
* e-sfile-c: User clicks Cancel in the "ROM Dialog Box".
* e-sfirm-o: User clicks OK in the "Firmware Dialog Box".
* e-sfirm-c: User clicks Cancel in the "Firmware Dialog Box".
* e-slast-o: User clicks OK in the "Final Firmware Dialog Box".
* e-slast-c: User clicks Cancel in the "Final Firmware Dialog Box".
* e-ustep-s: A single step in a multi-step update is successful.
* e-ustep-e: A single step in a multi-step update fails.
* e-ulstep-s: The final step of the update is successful.
* e-ulstep-e: The final step of the update fails.

## State Transition Table
The following table shows the transitions between states based on events. "x" indicates an impossible transition.

| Current State / Event | s-unini | s-ini | s-selfile | s-selfirm | s-sellast | s-ing | s-scom | s-ecom |
| -- | -- | -- | -- | -- | -- | -- | -- | -- |
| e-exe | s-ini | x | x | x | x | x | x | x |
| e-start | x | s-selfile(none file) | x | x | x | x | x | x |
| " | x | s-selfirm(rom file) | x | x | x | x | x | x |
| " | x | s-sellast(bin file) | x | x | x | x | x | x |
| e-sfile-or | x | x | s-selfirm | x | x | x | x | x |
| e-sfile-ob | x | x | s-sellast | x | x | x | x | x |
| e-sfile-c | x | x | s-ini | x | x | x | x | x |
| e-sfirm-o | x | x | x | s-sellast | x | x | x | x |
| e-sfirm-c | x | x | x | s-selfile | x | x | x | x |
| e-slast-o | x | x | x | x | s-ing | x | x | x |
| "(auto mode) | x | s-ing | x | x | x | x | x | x |
| e-slast-c | x | x | x | x | s-selfirm | x | x | x |
| e-ustep-s | x | x | x | x | x | s-ing | x | x |
| e-ustep-e | x | x | x | x | x | s-ecom | x | x |
| e-ulstep-s | x | x | x | x | x | s-scom | x | x |
| e-ulstep-e | x | x | x | x | x | s-ecom | x | x |
| e-exit | x | s-unini | x | x | x | x | s-unini | s-unini |
