[![Firmware: GPL-3.0](https://img.shields.io/badge/firmware-GPL--3.0-blue.svg)](LICENSE)
[![Hardware: CC BY-SA 4.0](https://img.shields.io/badge/hardware-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
![Release](https://img.shields.io/github/v/release/cryologger/glacier-velocity-tracker)
![Issues](https://img.shields.io/github/issues/cryologger/glacier-velocity-tracker)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.10522852.svg)](https://doi.org/10.5281/zenodo.10522852)

# Cryologger - Glacier Velocity Tracker (GVT)

The Cryologger Glacier Velocity Tracker (GVT) is a low-cost, open-source GNSS system for autonomous monitoring of glacier velocity in remote environments. This repository contains the hardware designs, firmware, and documentation for the system described in the publication:

[Garbo A, Copland L, Van Wychen W, Dow C and Dubé J (2026) The Cryologger Glacier Velocity Tracker: an open-source GNSS system for autonomous glacier dynamics monitoring. <em>Journal of Glaciology</em> <strong>72</strong>, eXX. https://doi.org/10.1017/jog.2026.10238](https://doi.org/10.1017/jog.2026.10238)

<p align="center"><img src="Images/gvt-banner.webp" width="100%" alt="Cryologger GVT on a debris-covered glacier, with a field camp and mountains behind"></p>

<p align="center"><a href="#motivation">Motivation</a> | <a href="#specifications">Specifications</a> | <a href="#how-does-it-work">How does it work?</a> | <a href="#deployments">Deployments</a> | <a href="#documentation">Documentation</a> | <a href="#citation">Citation</a> | <a href="#license">License</a></p>

## Motivation

Reliance on expensive and proprietary commercial data acquisition and telemetry systems can present a barrier to monitoring remote polar environments. The development of low-cost, open-source instrumentation can greatly reduce the cost of research in remote locations, improve the spatiotemporal resolution of collected data, and provide new ways to observe and monitor the cryosphere.

The Cryologger GVT is a [Cryologger](https://github.com/cryologger) design configuration that collects high temporal resolution velocity measurements to assess glacier dynamics on daily timescales. The system is based on the Arduino electronics platform and harnesses the u-blox ZED-F9P multi-frequency Global Navigation Satellite System (GNSS) receiver.

- Year-round, multi-year operation with minimal maintenance
- Proven through polar night, seasonal snow burial, and extreme cold
- Off-the-shelf components that do not require specialized tools or training
- Precise point positioning (PPP) processing with no base station required
- Open-source hardware, firmware, and documentation

## Specifications

| Specification     | Details |
|:------------------|:--------|
| GNSS receiver     | u-blox ZED-F9P multi-band (L1/L2) |
| GNSS antenna      | SparkFun SPK6618H multi-band surveying antenna |
| Logging modes     | Daily, rolling, continuous, and seasonal |
| Power consumption | ~0.61 W logging, ~5 mW sleeping |
| Power system      | 12 V 48 Ah battery and 20 W solar panel |
| Weight            | ~35 kg including battery, tripod, and solar panel |

## How does it work?

<p align="center"><img src="Images/gvt-station.webp" width="500" alt="A Cryologger GVT on Dän Zhùr (Donjek Glacier), showing the GNSS antenna, solar panel, enclosure, and tripod"></p>
<p align="center"><b>Figure 1.</b> A Cryologger GVT installed on Dän Zhùr (Donjek Glacier), Yukon, with the GNSS antenna and solar panel mounted on the mast above the electronics enclosure.</p>

### Data logging

1. The Cryologger GVT wakes from deep sleep on a user-defined schedule, synchronizes its real-time clock using GNSS time, and logs raw multi-frequency GNSS observations (UBX RXM-RAWX and RXM-SFRBX messages) to a microSD card.
2. Logging schedules, measurement rate, and constellations are set with a `config.json` file on the microSD card, with daily, rolling, continuous, and seasonal modes available (see [OPERATION.md](Documentation/OPERATION.md)).
3. Between logging sessions, the system returns to deep sleep, allowing it to run year-round on a 12 V battery and 20 W solar panel.

### Data processing

1. Raw UBX files are converted to RINEX format using [RTKLIB](https://github.com/rtklibexplorer/RTKLIB).
2. RINEX files are processed in kinematic mode with Natural Resources Canada's free [CSRS-PPP](https://webapp.csrs-scrs.nrcan-rncan.gc.ca/geod/tools-outils/ppp.php) service.
3. Daily positions are calculated as the median of each logging session, and daily velocities from the change in position between consecutive days (see [PROCESSING.md](Documentation/PROCESSING.md)).

## Deployments

Cryologger Glacier Velocity Trackers (GVTs) have been deployed across a wide range of Arctic, sub-Arctic, and high mountain environments — including the Canadian Arctic, Svalbard, western Greenland, Alaska, the Yukon, the Andes, and Central Asia.

The first five Cryologger GVTs were field-tested over multi-year deployments on glaciers in the Yukon and Nunavut, as described in the <em>Journal of Glaciology</em> ([Garbo et al., 2026](#citation)). The Devon Island deployment shows the system at work in the High Arctic.

### Devon Island, Nunavut

<p align="center"><img src="Images/study-site-devon.webp" width="600" alt="Satellite map of Devon Ice Cap showing Cryologger GVT sites on Belcher and Southeast 2 glaciers"></p>
<p align="center"><b>Figure 2.</b> Cryologger GVT sites on Devon Ice Cap: (a) overview, (b) Belcher Glacier, and (c) Southeast 2 Glacier. Basemap: Sentinel-2 imagery acquired 23 August 2021.</p>

<p align="center">
<img src="Images/devon-helicopter.webp" width="49%" alt="Two people installing a Cryologger GVT on bare glacier ice beside a Canadian Coast Guard helicopter">
<img src="Images/devon-belcher-buried.webp" width="49%" alt="A Cryologger GVT on Belcher Glacier almost completely buried by snow in May 2022">
</p>
<p align="center"><b>Figure 3.</b> Left: Installing a Cryologger GVT on Southeast 2 Glacier by helicopter, September 2021 (photo: A. Desmarais, Amundsen Science). Right: A Cryologger GVT on Belcher Glacier buried by snow during servicing, May 2022 (photo: B. Main).</p>

In late summer 2021, three Cryologger GVTs were flown by helicopter from the Canadian Coast Guard research icebreaker CCGS <em>Amundsen</em> onto two tidewater outlets of Devon Ice Cap: two on Belcher Glacier, which accounts for more than half of the ice cap's calving losses, and one on Southeast 2 Glacier.

Left on their own, the systems logged three hours of GNSS data every day through about three months of polar night and daily mean temperatures as low as −40 °C, while drifting snow buried them up to their antennas. In spring 2022, the team returned by snowmobile to dig out and service the Belcher Glacier stations, then left them running for a second year.

Both Belcher Glacier stations recorded for the full two-year deployment, a total of 740 days, until they were recovered in September 2023. Their records capture the glacier's seasonal rhythm in detail. Steady winter flow of up to 0.45 m per day at the lower station gave way to a sharp summer speed-up, peaking in mid-July 2022 at more than 1.1 m per day, two to four times winter flow, before returning to winter values by late August. The same pattern repeated in 2023.

<p align="center"><img src="Images/velocity-belcher.webp" width="600" alt="Daily surface velocity at two Cryologger GVT stations on Belcher Glacier and daily mean air temperature, September 2021 to September 2023"></p>
<p align="center"><b>Figure 4.</b> (a) Daily surface velocity of Belcher Glacier and (b) daily mean air temperature, September 2021 to September 2023.</p>

## Repository Contents

* **/Documentation** - Guides for assembling, programming, and deploying the Cryologger GVT, including the bill of materials.
* **/Hardware** - KiCad PCB design files and 3D-printable parts.
* **/Software** - Arduino firmware and example configuration file.

## Documentation

* **[ASSEMBLY.md](Documentation/ASSEMBLY.md)** - Bill of materials and assembly of the Cryologger PCB and electronics.
* **[INSTALLATION.md](Documentation/INSTALLATION.md)** - Installing the Arduino IDE, board definitions, and libraries, uploading the firmware, and upgrading the u-blox ZED-F9P firmware.
* **[OPERATION.md](Documentation/OPERATION.md)** - Logging modes and configuration using `config.json` or the firmware.
* **[DEPLOYMENT.md](Documentation/DEPLOYMENT.md)** - Field installation, servicing, and recovery.
* **[PROCESSING.md](Documentation/PROCESSING.md)** - Raw data processing steps.

## Citation

If you use the Cryologger GVT in your research, please cite the <em>Journal of Glaciology</em> paper:

- Garbo A, Copland L, Van Wychen W, Dow C and Dubé J (2026) The Cryologger Glacier Velocity Tracker: an open-source GNSS system for autonomous glacier dynamics monitoring. *Journal of Glaciology* **72**, eXX. https://doi.org/10.1017/jog.2026.10238

```bibtex
@article{garbo_2026_cryologger_gvt,
  title     = {The Cryologger Glacier Velocity Tracker: An open-source GNSS system for autonomous glacier dynamics monitoring},
  author    = {Garbo, Adam and Copland, Luke and Van Wychen, Wesley and Dow, Christine and Dub{\'e}, Jaime},
  journal   = {Journal of Glaciology},
  publisher = {Cambridge University Press},
  year      = {2026},
  volume    = {72},
  pages     = {eXX},
  doi       = {10.1017/jog.2026.10238}
}
```

## Support

Questions, bug reports, and suggestions are welcome via [GitHub Issues](https://github.com/cryologger/glacier-velocity-tracker/issues). Contributions to the firmware, hardware, and documentation are also welcome.

## License

Cryologger firmware is licensed under the [GNU General Public License v3.0](LICENSE), and hardware and documentation under [Creative Commons Attribution-ShareAlike 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Copyright © Adam Garbo

## Acknowledgements

This project would not have been possible without the designs, software, and tutorials provided by the open-source community. A special thanks to the team at SparkFun for their technical guidance and continued support.

Cheers,

**Adam Garbo**
