# Assembly

This guide covers the assembly of a Cryologger GVT, from the bill of materials to soldering and testing the Cryologger PCB.

The Cryologger electronics are built from modular, off-the-shelf components mounted on a custom PCB (Figures 1 and 2). A SparkFun MicroMod Artemis Processor on a MicroMod Data Logging Carrier Board controls the system and logs data to a microSD card, a SparkFun u-blox ZED-F9P breakout records the raw GNSS observations, and a Qwiic OLED display shows the system status. A Pololu step-down regulator supplies 5 V from the 12 V battery, and a resistor divider on the PCB measures the battery voltage.

Once assembled, see [INSTALLATION.md](INSTALLATION.md) to upload the firmware and [DEPLOYMENT.md](DEPLOYMENT.md) for field installation.

<div align="center">

<img src="../Images/block-diagram.webp" width="600">

**Figure 1.** Block diagram of the principal components of the Cryologger GVT.

</div>

<div align="center">

<img src="../Images/gvt-electronics.webp" width="400">

**Figure 2.** Cryologger GVT modular data-logging and GNSS electronics.

</div>

## Contents

- [Bill of Materials](#bill-of-materials)
- [3D-Printed Parts](#3d-printed-parts)
- [PCB Assembly](#pcb-assembly)
- [I2C Jumpers](#i2c-jumpers)


## Bill of Materials
The components required to assemble a Cryologger GVT system are split into two groups: 
1) Components required for the assembly of the Cryologger (e.g., PCB, GNSS receiver, microcontroller, etc.)
2) Components required for the mounting, power, and deployment of the complete system (e.g., tripod, solar panel, battery, etc.).

This guide is focused on the assembly of the Cryologger (i.e., group 1), however a bill of materials for the components pertaining to the mounting and power (i.e., group 2) is also provided.

**Table 1.** Recommended tools required for the assembly of a Cryologger GVT v2.21.
| Tool | Recommended Product |
| --- | --- | 
| Soldering iron | [Hakko FX-888D Digital Soldering Station](https://hakkousa.com/fx-888d-digital-soldering-station.html) |
| Solder | [SparkFun Solder - 1/4lb Spool (0.020") Special Blend](https://www.sparkfun.com/products/10242) |
| Side cutter | [Hakko CHP-170 Micro Cutter](https://hakkousa.com/chp-170-micro-cutter.html) |
| Pliers | [Hakko CHP PN-2001 Pointed Nose Pliers](https://hakkousa.com/products/chp-tools/chp-hand-tools/chp-pn-2001-pointed-nose-pliers.html) |
| Hot-air rework station | [Quick 957DW+](https://www.adafruit.com/product/1869) |
| Screwdriver | Phillips head screwdriver |
| PCB cleaning brush | [ESD-Safe PCB Cleaning Brush](https://www.adafruit.com/product/1209) |
| PCB cleaning solution | Deionized (DI) water |

**Table 2.** Components required for assembly of Cryologger GVT v2.21 system. <sup>1</sup>Denotes optional component.
| Component | Product | Quantity |
| --- | --- | :---: |
| PCB | [Cryologger Printed Circuit Board (PCB) Gerber files](../Hardware/KiCad/Cryologger%20GVT/Gerber/cryologger_gvt_v2.21.zip) | 1 |
| Processor | [SparkFun MicroMod Artemis Processor](https://www.sparkfun.com/products/16401) | 1 |
| Carrier Board | [SparkFun MicroMod Data Logging Carrier Board](https://www.sparkfun.com/products/16829) | 1 |
| GNSS Receiver | [SparkFun GPS-RTK-SMA Breakout - ZED-F9P](https://www.sparkfun.com/products/16481) | 1 |
| Display | [SparkFun Qwiic OLED Display](https://www.sparkfun.com/products/17153) | 1 |
| Qwiic Cable | [Flexible Qwiic Cable - 50mm](https://www.sparkfun.com/products/17260) | 1 |
| Voltage Regulator | [Pololu 5V, 600mA Step-Down Voltage Regulator D36V6F5](https://www.pololu.com/product/3792) | 1 |
| microSD Card| [SanDisk MAX Endurance 32 GB microSD](https://www.amazon.com/SanDisk-Endurance-microSDXC-Adapter-Security/dp/B084CJ96GT) | 1 |
| Resistor | [1 Mohms 1% MBB02070C1004FRP00](https://octopart.com/mbb02070c1004frp00-vishay-42819429?r=sp) | 1 |
| Resistor | [10Mohm 1% 50ppm MBB02070C1005FRP00](https://octopart.com/mbb02070c1005frp00-vishay-42881138?r=sp) | 1 |
| Capacitor | [0.1 uF K104K15X7RF53L2](https://octopart.com/k104k15x7rf53l2-vishay-39696446?r=sp) | 1 |
| Power Connector	| [PCB terminal block - MKDS 1,5/ 2-5,08 1715721](https://octopart.com/1715721-phoenix+contact-12533?r=sp) | 1 |
| Male Header | [SparkFun Break Away Headers - Straight](https://www.sparkfun.com/products/116) | 2 |
| Female Header | [Pololu 0.100" (2.54 mm) Female Header: 1x2-Pin, Straight<sup>1</sup>](https://www.pololu.com/product/1012) | 1 |
| Female Header | [Pololu 0.100" (2.54 mm) Female Header: 1x4-Pin, Straight<sup>1</sup>](https://www.pololu.com/product/1014) | 1 |
| Female Header | [Pololu 0.100" (2.54 mm) Female Header: 1x6-Pin, Straight<sup>1</sup>](https://www.pololu.com/product/1016) | 1 |
| Female Header | [Pololu 0.100" (2.54 mm) Female Header: 1x9-Pin, Straight<sup>1</sup>](https://www.pololu.com/product/1019) | 2 |
| Female Header | [Pololu 0.100" (2.54 mm) Female Header: 1x10-Pin, Straight<sup>1</sup>](https://www.pololu.com/product/1020) | 1 |
| Female Header | [Pololu 0.100" (2.54 mm) Female Header: 1x12-Pin, Straight<sup>1</sup>](https://www.pololu.com/product/1030) | 1 |
| Standoff | [SparkFun Standoff - Nylon (4-40; 3/4"; 10 pack)](https://www.sparkfun.com/products/11796) | 4 |
| Screw | [SparkFun Screw - Phillips Head (1/4", 4-40, 10 pack)](https://www.sparkfun.com/products/10453) | 8 |
| GNSS Antenna | [SparkFun GNSS Multi-Band L1/L2/L5 Surveying Antenna (TNC) - SPK6618H](https://www.sparkfun.com/gnss-multi-band-l1-l2-l5-surveying-antenna-tnc-spk6618h.html) | 1 |
| GNSS Antenna Cable | [SparkFun Interface Cable - SMA Female to SMA Male (25cm)](https://www.sparkfun.com/products/12861) | 1 |
| GNSS Antenna Cable | [SparkFun Reinforced Interface Cable - SMA Male to TNC Male (300mm)](https://www.sparkfun.com/reinforced-interface-cable-sma-male-to-tnc-male-300mm.html) | 1 |
| Enclosure | [Hammond Manufacturing 1554Q2GYCL](https://octopart.com/1554q2gycl-hammond-99088964?r=sp) | 1 |
| Enclosure Inner Panel | [Hammond Manufacturing 1554QPL](https://octopart.com/1554qpl-hammond-97562074?r=sp) | 1 |
| Power Panel Mount Connector | Bulgin<sup>1</sup> | 1 |
| Power Cable Connector | Bulgin<sup>1</sup> | 1 |

**Table 3.** Components making up the enclosure, mounting, and power systems for Cryologger GVT v2.21. <sup>1</sup>Denotes optional component.
| Component | Product | Quantity |
| --- | --- | :---: |
| Solar Panel | [Ameresco Solar 20 Watt Solar Panel 20J](https://www.amerescosolar.com/20j-ameresco-solar-20-watt-solar-panel) | 1 |
| Solar Panel Bracket | [Ameresco Solar HPM18-30 Solar Panel Pole Mount<sup>1</sup>](https://www.amerescosolar.com/hpm18-30solar-panel-pole-mount) | 1 |
| Solar Charge Controller | [Genasun GV-5 5A MPPT Solar Charge Controller](https://sunforgellc.com/product/gv-5/?attribute_pa_battery_voltage=12v-lead-acid&attribute_pa_battery-type=lead-acid) | 1 |
| Solar Panel Power Cable | [Polarwire Arctic Ultraflex Blue Twin Trailer Cable AUF-TC162](https://store.polarwire.com/arctic-trailer-cable-16-2-gray-16ga-2-conductors/) | Variable |
| Solar Panel Cable Gland | [Heyco M4340 M20 Cable Gland](https://octopart.com/m4340-heyco-2298364?r=sp) | 2 |
| Battery Ring Terminal | [Molex Perma-Seal Ring Terminal 14-16 AWG Wire 1/4" (M6) 19164-0026](https://octopart.com/19164-0026-molex-99569?r=sp) | 2 |
| Battery | Deka SOLAR Gel 48 Ah 8G40C | 1 |
| Antenna Bulkhead Adapter | [Amphenol TNC Jk to TNC Jk 50 Ohm Str Bkhd IP67 AD-TNCJTNCJ-1](https://octopart.com/ad-tncjtncj-1-amphenol+rf-108109770?r=sp) | 1 |
| Antenna Cable | [GPAC GPS Antenna Cable TNC to TNC (3 m)](https://www.gpac-llc.com/product/Antenna-cables-and-cable-adapters/TNC-to-TNC-Premium-Antenna-cable) | 1 |
| Enclosure | [L-Com 14x12x7 Inch Weatherproof NEMA Enclosure](https://www.l-com.com/nema-enclosures-14x12x7-inch-weatherproof-nema-enclosure-only) | 1 |
| Enclosure Panel | [L-Com Blank Aluminum Mounting Plate](https://www.l-com.com/nema-enclosures-blank-aluminum-mounting-plate-for-1412xx-series-enclosures) | 1 |
| Pole Mount | [L-Com Enclosure Pole Mounting Kit](https://www.l-com.com/nema-enclosures-enclosure-pole-mounting-kit-pole-diameters-1-1-4-to-2-inches) | 1 |
| Tripod | [Onset HOBO Weather Station m 3m Tripod M-TPA](https://www.onsetcomp.com/products/mounting/m-tpa/) | 1 |

### 3D-Printed Parts

The following parts can be 3D printed from the STL files in [/Hardware/3D Printing](../Hardware/3D%20Printing) (Table 4).

**Table 4.** 3D-printed parts for the Cryologger GVT enclosure.
| Part | File | Purpose |
| --- | --- | --- |
| Battery bracket | `battery-bracket.stl` | Secures the battery inside the enclosure to prevent it from moving |
| Genasun drill guide | `genasun-drill-guide.stl` | Drill guide for mounting the Genasun GV-5 solar charge controller |
| Solar panel drill guide | `solar-panel-drill-guide.stl` | Drill guide for mounting the solar panel |

## PCB Assembly
### Step 1: Collect All Required Components
- It is suggested to first gather all of the components listed in the bill of materials (Table 2), required for the assembly of the Cryologger. Remove the components from their packaging and inspect them for any signs of damage.

<!-- Photo: replace this comment with the block below once the photo is added.
<div align="center">

<img src="../Images/assembly-components.webp" width="600">

**Figure X.** Components required for the assembly of the Cryologger.

</div>
-->

### Step 2: Solder Through-Hole Resistors and Capacitor
- The first components recommended to be soldered to the Cryologger PCB are the through-hole resistors and capacitor (Figure 3). 
- Both the capacitor and resistors can be inserted into the PCB in any orientation.
- It is important to pay attention to the placement of the resistors, as they differ in resistance. 
  - R1 = 10 MOhm. Colour code: Brown Black Black Green Brown
  - R2 = 1 MOhm. Colour code: Brown Black Black Yellow Brown
- For more information on resistance colour codes, please see: https://www.digikey.com/en/resources/conversion-calculators/conversion-calculator-resistor-color-code

<div align="center">

<img width="720" alt="image" src="../Images/pcb-resistors.webp">

**Figure 3.** Location of through-hole resistors and capacitor to be soldered to the PCB.

</div>

### Step 3: Solder Female Headers to the PCB
- A tip when soldering the female headers is to do two at a time and use a couple of uncut rows of male headers to keep them in their position. The PCB can then be turned upside down and the contacts easily soldered. 

<div align="center">

<img width="720" alt="image" src="../Images/pcb-headers.webp">

**Figure 4.** Locations of female headers to be soldered to the PCB.

</div>

### Step 4: Solder Screw Terminal
- Once the female headers are soldered, insert the screw terminal into the PCB, which can then be turned upside down for easy access to soldering the contacts.

<div align="center">

<img width="720" alt="image" src="../Images/pcb-screw-terminal.webp">

**Figure 5.** Location of screw terminal to be soldered to the PCB.

</div>

### Step 5: Solder Voltage Regulator
- Solder the Pololu step-down voltage regulator to the PCB.
<!-- To do: regulator location, orientation and soldering tips. -->

<!-- Photo: replace this comment with the block below once the photo is added.
<div align="center">

<img src="../Images/assembly-regulator.webp" width="600">

**Figure X.** Pololu step-down voltage regulator soldered to the PCB.

</div>
-->

### Step 6: Solder Male Headers to the Boards
- Insert male headers into the female headers shown in Figure 4.
- Place the SparkFun MicroMod Data Logging Carrier Board and SparkFun GPS-RTK-SMA Breakout onto the male header pins and solder the contacts.

<!-- Photo: replace this comment with the block below once the photo is added.
<div align="center">

<img src="../Images/assembly-boards-soldered.webp" width="600">

**Figure X.** MicroMod Data Logging Carrier Board and GPS-RTK-SMA Breakout with male headers soldered.

</div>
-->

### Step 7: Clean Solder Flux Residue
- It is important that all solder flux residue is properly cleaned, as it can change the resistance of pins and cause issues with the normal operation of the system.
- Pour a small amount of deionized water into a clean container. 
- Dip the PCB cleaning brush into the water and then gently scrub all of the soldered connections on the bottom of the PCB and on the top components.
- If available, compressed air can be used to blow off the water.
- Otherwise, use the hot-air rework station at 300°C and with a medium sized tip to evaporate the remaining water. 
  - Do not leave the tip blowing on any one spot for longer than 3 seconds.
  - Be careful around the microSD card on the MicroMod Data Logging Carrier Board.
  
### Step 8: Cut I2C Jumpers

See [I2C Jumpers](#i2c-jumpers) below for instructions on cutting the I2C jumpers and verifying the resistance values of the system.

### Step 9: Install the MicroMod Artemis Processor
- Insert the MicroMod Artemis Processor into the M.2 connector on the MicroMod Data Logging Carrier Board and secure it with the screw.

<!-- Photo: replace this comment with the block below once the photo is added.
<div align="center">

<img src="../Images/assembly-processor.webp" width="600">

**Figure X.** MicroMod Artemis Processor installed in the MicroMod Data Logging Carrier Board.

</div>
-->

### Step 10: Mount the Boards on the PCB
- Press the MicroMod Data Logging Carrier Board and SparkFun GPS-RTK-SMA Breakout into the female headers on the PCB (Figure 4).

<!-- Photo: replace this comment with the block below once the photo is added.
<div align="center">

<img src="../Images/assembly-boards-mounted.webp" width="600">

**Figure X.** MicroMod Data Logging Carrier Board and GPS-RTK-SMA Breakout mounted on the PCB.

</div>
-->

### Step 11: Connect SparkFun Qwiic OLED Display
- Attach two 3/4" nylon standoffs to the PCB with 1/4" 4-40 Phillips Head screws. 
- Connect 50 mm Qwiic cable.
<!-- To do: which Qwiic connector the cable plugs into. -->

<!-- Photo: replace this comment with the block below once the photo is added.
<div align="center">

<img src="../Images/assembly-oled.webp" width="600">

**Figure X.** SparkFun Qwiic OLED Display mounted on standoffs and connected with the Qwiic cable.

</div>
-->

### Step 12: Connect GNSS Antenna Cable
- Connect the GNSS antenna cable to the SMA connector on the SparkFun GPS-RTK-SMA Breakout.

<!-- Photo: replace this comment with the block below once the photo is added.
<div align="center">

<img src="../Images/assembly-antenna.webp" width="600">

**Figure X.** GNSS antenna cable connected to the GPS-RTK-SMA Breakout.

</div>
-->

### Step 13: Connect Power
- Connect the power leads to the 2-pin screw terminal, observing the correct polarity.

<!-- Photo: replace this comment with the block below once the photo is added.
<div align="center">

<img src="../Images/assembly-power.webp" width="600">

**Figure X.** Power leads connected to the 2-pin screw terminal.

</div>
-->

### Step 14: Inspect the Completed Assembly
- Check that all boards are fully seated and all cables are secure before powering the system.

<!-- Photo: replace this comment with the block below once the photo is added.
<div align="center">

<img src="../Images/assembly-complete.webp" width="600">

**Figure X.** Completed Cryologger GVT electronics.

</div>
-->

### Step 15: Upload Firmware and Test System
- Please see [INSTALLATION.md](INSTALLATION.md).

## I2C Jumpers

When working with the Artemis Processor, I2C jumpers must be cut for all components in the system (i.e., MicroMod Data Logging Carrier Board, u-blox ZED-F9P, and OLED display). The u-blox ZED-F9P is sensitive to the resistance on the I2C bus and excessive resistance can result in erratic behaviour of the system (e.g., initialization failures, intermittent logging, degraded data quality).

All I2C connections are part of the same bus, so each jumper will affect resistance of all connected components. 

For additional background information on this I2C pull-up resistor problem, see the following GitHub issue:
https://github.com/sparkfun/SparkFun_Ublox_Arduino_Library/issues/40

### Step 1: Measure I2C Bus Resistance
- Measure the resistance of the following connections listed below in Table 5 before cutting the I2C jumpers. The values of the expected resistance measurements are also included.

**Table 5.** Connections to measure resistance and expected resistance values.
| Component | Connection 1| Connection 2 | Resistance (Jumpers Uncut) | Resistance (Jumpers Cut) |
| --- | :---: | :---: | :---: | :---: | 
| MicroMod Data Logging Carrier Board | G2-3V3 | SDA | ~2.2 kΩ | ~600 kΩ |
| MicroMod Data Logging Carrier Board | G2-3V3 | SCL | ~2.2 kΩ | ~600 kΩ |
| u-blox ZED-F9P | 3V3 | SDA | ~2.2 kΩ | ~250 kΩ |
| u-blox ZED-F9P | 3V3 | SCL | ~2.2 kΩ | ~250 kΩ |

### Step 2: Cut I2C Jumpers
- Using a sharp utility knife, carefully cut each of the I2C jumpers (Figures 6–8).
- A good strategy is to make two cuts, along each of the pads so that the middle thin part of the PCB trace is removed entirely.
- A digital multimeter can be used to confirm the jumper is "open" by measuring each side of the pads.

<div align="center">

<img src="../Images/jumper-mmdlcb.webp" width="400">

**Figure 6.** I2C jumpers to cut on the MicroMod Data Logging Carrier Board.

</div>

<div align="center">

<img src="../Images/jumper-gnss.webp" width="400">

**Figure 7.** I2C jumpers to cut on the SparkFun GPS-RTK-SMA Breakout.

</div>

<div align="center">

<img src="../Images/jumper-oled.webp" width="400">

**Figure 8.** I2C jumpers to cut on the SparkFun Qwiic OLED Display.

</div>

### Step 3: Measure I2C Bus Resistance (Again)

After the I2C jumpers are cut, very high resistance values should be measured (see Table 5). Please note the resistance values may differ slightly depending on the quality of the digital multimeter (DMM) that is used. 

If the resistance measurement is lower than expected, it likely means there's still a jumper that has a connection. This can be troubleshot by removing each component and measuring the I2C jumpers directly.


