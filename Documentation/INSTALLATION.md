# Installation

This guide provides step-by-step instructions on installing the Arduino IDE and required board definitions and libraries, which are necessary for uploading the firmware to the Cryologger GVT. It also describes how to upgrade the firmware of the u-blox ZED-F9P GNSS receiver, if required.

## Installing the Cryologger Firmware

### Step 1: Download Arduino IDE
- Navigate to https://www.arduino.cc/en/software and download the latest version of the Arduino IDE (2.x)

### Step 2: Add Additional Boards Manager URL
- In the Arduino IDE navigate to: File > Preferences (on macOS: Arduino IDE > Settings)
- Add the following URL to "Additional boards manager URLs":
```
https://raw.githubusercontent.com/sparkfun/Arduino_Apollo3/main/package_sparkfun_apollo3_index.json
```
- Also during this step, check the "compile" and "upload" boxes for "Show verbose output during" and change "Compiler warnings" to "All"

<div align="center">

<img src="../Images/arduino-ide-preferences.webp" width="600">

</div>

### Step 3: Install Board Definition
- Navigate to: Tools > Board > Boards Manager, or click the Boards Manager icon in the left sidebar
- Search for: SparkFun Apollo3
- Select version 1.2.3 from the dropdown and click "Install"
  - Warning: Do *not* install any 2.x version, as they are incompatible with the firmware

<div align="center">

<img src="../Images/arduino-ide-boards.webp" width="500">

</div>

### Step 4: Install Libraries
The Cryologger GVT requires four external libraries. These can either be downloaded using the Arduino IDE's Library Manager (requires Internet connection), or directly from GitHub.

- Navigate to: Tools > Manage Libraries, or click the Library Manager icon in the left sidebar
- Search for and install the following libraries:

**Table 1.** Libraries required by Cryologger GVT. Last updated 2026-11-28.
| Library                              | Version | GitHub Repository                                               |
|--------------------------------------|:-------:|-----------------------------------------------------------------|
| SparkFun u-blox GNSS v3              |  3.1.15 | https://github.com/sparkfun/SparkFun_u-blox_GNSS_v3             |
| SdFat                                |  2.3.0  | https://github.com/greiman/SdFat                                |
| SparkFun Qwiic OLED Arduino Library  |  1.0.15 | https://github.com/sparkfun/SparkFun_Qwiic_OLED_Arduino_Library |
| ArduinoJson                          |  7.4.3  | https://github.com/bblanchon/ArduinoJson                        |

<div align="center">

<img src="../Images/arduino-ide-library.webp" width="500">

</div>

### Step 5: Download Firmware
The Cryologger GVT firmware is made available on the following GitHub repository:
- https://github.com/cryologger/glacier-velocity-tracker
- Click on "Releases" and download the "Source code (zip)" file of the latest release

### Step 6: Connect Hardware & Configure Port Settings
- Connect the MicroMod Artemis Data Logging Carrier board via a USB-C cable
- Install the [CH340 drivers](https://learn.sparkfun.com/tutorials/how-to-install-ch340-drivers/all#drivers-if-you-need-them), if necessary
- In the Arduino IDE navigate to: Tools > Board > SparkFun Apollo3 > SparkFun Artemis MicroMod
- Navigate to: Tools > Port and select the port of the connected board (on macOS: `/dev/cu.usbserial-…`; on Windows: `COMx`)
  - Note: If the u-blox ZED-F9P's USB-C port is also connected, it appears as a separate port (on macOS: `/dev/cu.usbmodem…`)
- Alternatively, click the board dropdown in the toolbar and choose "Select other board and port" to select both at once (shown below)

<div align="center">

<img src="../Images/arduino-ide-board-port.webp" width="600">

</div>

- Then click on "Tools", navigate to "SVL Baud Rate" and select 460800 baud

<div align="center">

<img src="../Images/arduino-ide-svl-baud.webp" width="600">

</div>

### Step 7: Verify Firmware
- In the Arduino IDE navigate to: File > Open, and open the `cryologger_gvt.ino` file in the /Software/Arduino/cryologger_gvt folder of the downloaded repository
- Click on the checkmark (Verify) in the upper left corner of the Arduino IDE window
- Watch the Output panel for any compilation errors

### Step 8: Upload Firmware
- Once the firmware has compiled successfully, click on the right-pointed arrow (Upload) to upload it
- Watch the Output panel for compilation errors and/or success messages
- If no errors are presented, the firmware has been successfully uploaded

<!-- Screenshot: Toolbar (Verify and Upload) and the Output panel after a successful upload. -->

### Step 9: Observe Serial Monitor
- After successfully uploading the firmware, click on the magnifying glass in the top right-hand corner to open the Serial Monitor
- Click on the baud dropdown in the Serial Monitor panel and select 115200 baud
- Ensure the data logging mode and settings are correct
  - If the microSD card does not contain a valid `config.json` file, the default settings are used (see [OPERATION.md](OPERATION.md#configuring-via-json-recommended))

<div align="center">

<img src="../Images/arduino-ide-serial-monitor.webp" width="600">

</div>

- At power-on, the system information is displayed, including the unique identifier (`Serial:`) and firmware version:
```
--------------------------------------------------------------------------------
System Information
--------------------------------------------------------------------------------
Serial:           GVT_26_TST
Firmware Version: 3.1.0
Hardware Version: 2.21
Datetime:         2026-12-31 12:30:45
Battery Voltage:  5.02
Storage:          34.4 / 31905.5 MB
File Count:       2
```

## Upgrading the u-blox ZED-F9P Firmware (Optional)
This section provides step-by-step instructions on how to check and upgrade the firmware of the u-blox ZED-F9P GNSS receiver used in the Cryologger GVT.

The current firmware version of the u-blox module is shown at power-on on the OLED display (`FW:`) and in the Serial Monitor output (`FWVER:`):
```
u-blox Configuration
--------------------------------------------------------------------------------
Firmware Settings
--------------------------------------------------------------------------------
FWVER: 1.51
Firmware: HPG
PROTVER: 27.50
MOD: ZED-F9P
```
- ***Record this information in your notes for each system***
- If the firmware version is less than 1.30, it is necessary to perform an upgrade

### Upgrade Firmware
Upgrading of the u-blox firmware will be accomplished using the SparkFun RTK u-blox Firmware Update Tool.
- Download the SparkFun RTK u-blox Firmware Update Tool:
  - https://github.com/sparkfun/SparkFun_RTK_Firmware_Binaries/raw/main/u-blox_Update_GUI/Windows_exe/RTK_u-blox_Update_GUI.exe
- Download the most recent u-blox ZED-F9P firmware (v1.51):
  - https://content.u-blox.com/sites/default/files/2024-11/UBX_F9_100_HPG151_ZED_F9P.6c43b30ccfed539322eccedfb96ad933.bin
- Connect a USB-C cable directly to the u-blox ZED-F9P's USB-C port
- Confirm the COM port in use (e.g., using Device Manager)
- Run the SparkFun RTK u-blox Firmware Update Tool
- Click the Firmware File "Browse" button and select the downloaded binary file for the firmware update (1)
- Select the appropriate COM port from the dropdown (click Refresh if necessary) (2)
- Click "Update Firmware" (3)
  - Once complete, the u-blox module will restart
- Additional documentation on how to use the SparkFun RTK u-blox Firmware Update Tool can be found on SparkFun's website:
  - https://docs.sparkfun.com/SparkFun_RTK_Firmware/firmware_update/#updating-u-blox-firmware

<div align="center">

<img src="../Images/sparkfun-rtk-update-tool.webp">

</div>

- Alternatively, the firmware can be upgraded using u-blox's u-center (Tools > Firmware Update):
  - https://www.u-blox.com/en/product/u-center
  - Use the original u-center, not u-center 2, which does not support the ZED-F9P
  - Additional documentation can be found on SparkFun's website: https://learn.sparkfun.com/tutorials/how-to-upgrade-firmware-of-a-u-blox-gnss-receiver/all
- Note: Both the SparkFun RTK u-blox Firmware Update Tool and u-center run on Windows only. On macOS, use a Windows computer or a Windows virtual machine with the ZED-F9P's USB port connected to it.

## Next Steps
- Next to be covered is the detailed operation of the Cryologger GVT, including customized logging schedules and interpreting the OLED display messages
- This information is made available in [OPERATION.md](OPERATION.md)
