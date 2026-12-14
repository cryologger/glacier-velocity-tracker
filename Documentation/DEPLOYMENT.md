# Deployment

This guide describes how to prepare, install, and service a Cryologger GVT in the field.

## Pre-Deployment
### Logging Configuration

Before heading into the field, configure the logging schedule using a `config.json` file on the microSD card or the hardcoded firmware settings. See [OPERATION.md](OPERATION.md) for the available logging modes and configuration options, and the [Power Budget](OPERATION.md#power-budget) to check that the battery and microSD card will last the deployment. The selected settings are shown on the OLED display at boot, so they can be confirmed on site.

### Preparation

- Fully charge the battery.
- Prepare the microSD card with the `config.json` file.
- Bench test the complete system and confirm the OLED display messages.

## Tools and Equipment

- Spare microSD card (prepared with the `config.json` file) to switch out the existing card
- Multimeter to check the voltage of the main battery
- Tools to assemble or disassemble the tripod and enclosure (Table 1)

**Table 1.** Tools required to assemble and disassemble the tripod and enclosure.
| Tool                       | Equipment                              |
|:---------------------------|:---------------------------------------|
| 1/2" socket/wrench         | Solar panel 1-3/4" u-bolt              |
| 1/2" socket/wrench         | Tripod 1-3/4" u-bolt                   |
| 7/16" socket/wrench        | Tripod 1-5/8" u-bolt                   |
| Phillips head screwdriver  | Cryologger electronics enclosure       |
| Flat head screwdriver      | Solar charge controller screw terminal |

## Field Deployment

<div align="center">

<img src="../Images/gvt-installation.webp" width="600">

**Figure 1.** Typical field installation of a Cryologger GVT.

</div>

### Site Selection and Installation

The Cryologger GVT consists of a tripod, enclosure, solar panel, and GNSS antenna (Figure 1). Two cables run externally to connect the GNSS receiver to the antenna and power from the solar panel to the solar charge controller. The enclosure holds a 48 Ah battery, solar charge controller, and the Cryologger electronics (Figure 2).

<div align="center">

<img src="../Images/gvt-enclosure.webp" width="400">

**Figure 2.** View inside the enclosure showing the Deka 48 Ah battery, Genasun solar charge controller, and Cryologger electronics.

</div>

<!-- To do: site selection, tripod, GNSS antenna and solar panel orientation. -->

### Confirming Operation

Before leaving the site, confirm the following messages appear on the OLED display (see [OPERATION.md](OPERATION.md#oled-display-messages)):

- [ ] `Config: JSON loaded`
- [ ] `Log Mode:` shows the correct logging mode and times
- [ ] `RTC sync success!`
- [ ] `Setup complete!`
- [ ] `Starting logging...` appears and `File size:` increases each time the log file screen is shown

In Daily mode, logging only starts at power-on when deployment logging is enabled (`"deploymentLogging": "ENABLED"`). Otherwise, the GVT enters deep sleep until the next scheduled start time. The logging status screens are shown for approximately 5 minutes (see [OPERATION.md](OPERATION.md#oled-display-messages)).

If an error message is displayed, see [Troubleshooting](OPERATION.md#troubleshooting).

### Metadata

Record the following information at each deployment, servicing visit, and recovery (Table 2):

**Table 2.** Metadata to record for each station.
| Item                       | What to record                                                                   | When                     |
|:---------------------------|:---------------------------------------------------------------------------------|:-------------------------|
| Station                    | Station ID and approximate coordinates                                     | Deployment               |
| Date                       | Date and time of the visit (UTC)                                                 | Every visit              |
| Receiver and antenna       | Make, model, and serial numbers                                                   | Deployment, if changed   |
| Installation               | Mounting arrangement, antenna height, and how the height was measured             | Deployment, if adjusted  |
| Firmware and configuration | Firmware version and `config.json` settings (logging schedule, measurement rate, and constellations enabled) | Deployment, if changed |
| Power system               | Battery, solar panel, and solar charge controller                                 | Deployment, if changed   |
| Battery voltage            | Measured battery voltage                                                         | Every visit              |
| Condition                  | Damage, water or corrosion, and LED behaviour                                    | Servicing, recovery      |
| Gaps and failures          | When the system stopped logging and the likely cause                             | Servicing, recovery      |
| Photos                     | Photos of the system as found and as left                                        | Every visit              |

## Servicing

Once the Cryologger GVT has been located, use the following checklist to service the system:

- [ ] Take several photos of the system as it was found.
- [ ] Inspect the general condition of the system, paying particular attention to the external cables (Arctic foxes enjoy chewing through cables).
- [ ] Open the enclosure and inspect the interior, noting the presence of any water or corrosion on metal surfaces (e.g., solar charge controller, battery terminals), and take several photos of the interior.
- [ ] Measure and record the voltage of the battery.
- [ ] Note the LED behaviour: rapid flickering while logging, or a brief blink approximately every 4 minutes while in deep sleep (see [LED Blink Patterns](OPERATION.md#led-blink-patterns)).
- [ ] Unscrew the 4 screws of the Cryologger electronics enclosure.
- [ ] Disconnect power by unplugging the 2-pin screw terminal connector.
- [ ] Remove the microSD card and replace it with the spare microSD card.
- [ ] Reconnect power by plugging in the 2-pin screw terminal.
- [ ] Confirm the OLED display messages (see [Confirming Operation](#confirming-operation)).
- [ ] If the system is operating normally, replace the electronics enclosure cover and tighten the screws.
- [ ] Close the large enclosure.
- [ ] Record the servicing metadata (see [Table 2](#metadata)).

### Recovery

If the system is determined to be non-functional, it can be recovered from the field using the tools listed in Table 1.

Record the recovery metadata, including when the system appears to have stopped logging and the likely cause (see [Table 2](#metadata)).

<!-- To do: recovering a station after snow burial. -->
