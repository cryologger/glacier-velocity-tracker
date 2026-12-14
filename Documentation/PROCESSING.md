# Processing

This guide describes how to convert raw Cryologger GVT data to RINEX using RTKLIB and process it with the Canadian Spatial Reference System Precise Point Positioning (CSRS-PPP) service from Natural Resources Canada (NRCan).

## Overview

1. Convert the raw u-blox binary (.ubx) files to RINEX using RTKLIB.
2. Process the RINEX files in kinematic mode with CSRS-PPP.
3. Calculate daily positions and velocities from the CSRS-PPP solutions.

## Converting to RINEX

The Cryologger GVT logs raw GNSS observations (UBX RXM-RAWX and RXM-SFRBX messages) to the microSD card in .ubx format. These files can be converted to RINEX using the `convbin` program from [RTKLIB-EX](https://github.com/rtklibexplorer/RTKLIB), a maintained version of RTKLIB with improved support for u-blox receivers.

### Installing RTKLIB-EX

Windows executables are available from the [RTKLIB-EX releases](https://github.com/rtklibexplorer/RTKLIB/releases). On macOS and Linux, `convbin` can be built from source:

```
git clone https://github.com/rtklibexplorer/RTKLIB.git
cd RTKLIB/app/consapp/convbin/gcc
make
sudo make install
```

### Running convbin

A typical call of the `convbin` program:

```
convbin -r ubx -v 3.04 -f 2 -od -os -oi -ot -ha "0/SFESPK6618H     NONE" -d RINEX GVT_26_TST_20261214_170000.ubx
```

| Option | Description |
|:-------|:------------|
| `-r ubx` | Input format (u-blox binary) |
| `-v 3.04` | RINEX version |
| `-f 2` | Number of frequencies (L1 and L2) |
| `-od -os -oi -ot` | Include Doppler, signal strength, ionosphere, and time correction parameters |
| `-ha "0/SFESPK6618H     NONE"` | Antenna type written to the RINEX header, allowing phase-centre corrections to be applied. For the SparkFun TOP106 antenna, use `-ha "0/SFETOP106       NONE"`. |
| `-d RINEX` | Output directory |

### Batch conversion

Python script to automate RINEX conversion of all .ubx files in a folder:

```python
import glob
from subprocess import call
from pathlib import Path

# Input folder containing .ubx files
input_path = "/path/to/ubx"
output_path = input_path + "/RINEX"

# Create output folder if required
Path(output_path).mkdir(parents=True, exist_ok=True)

# Loop through each .ubx file
for file in sorted(glob.glob(input_path + "/*.ubx")):
    convbin_cmd = 'convbin -r ubx -v 3.04 -f 2 -od -os -oi -ot -ha "0/SFESPK6618H     NONE" -d {} {}'.format(output_path, file)
    call([convbin_cmd], shell=True)
```

## Processing with CSRS-PPP

[CSRS-PPP](https://webapp.csrs-scrs.nrcan-rncan.gc.ca/geod/tools-outils/ppp.php) is a free online service that computes precise positions from a single GNSS receiver without the need for a base station. A free account is required.

1. Upload the RINEX observation file (.obs). Compressed files (.zip or .gz) are accepted.
2. Select **Kinematic** processing mode.
3. Select the reference frame, such as NAD83(CSRS) or ITRF.
4. Submit the file. Results are returned by email.

For best results, process data once NRCan Final orbit and clock products are available, approximately two weeks after the observations were recorded.

Each solution includes a position file (.pos) with the position and uncertainty of every epoch, and a summary report.

## Daily Positions and Velocities

1. Project the epoch positions from each .pos file to a local map projection, such as Universal Transverse Mercator (UTM).
2. Calculate a representative daily position as the median of all epochs within each logging session.
3. Calculate daily horizontal velocity as the horizontal displacement between consecutive daily positions divided by the elapsed time.
4. Screen the daily solutions for sessions with few epochs or elevated scatter, and exclude any that are degraded.
