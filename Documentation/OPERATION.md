# Operation

The Cryologger Glacier Velocity Tracker (GVT) supports flexible logging schedules to accommodate various deployment needs. As of firmware version 3.0 and up, users can configure the device using a JSON file placed on the microSD card, or by directly modifying the firmware.

## Contents

- [Logging Modes](#logging-modes)
- [Daily Logging Options](#daily-logging-options)
- [Seasonal Logging Mode](#seasonal-logging-mode)
- [Configuration Methods](#configuration-methods)
- [Configuring via JSON (Recommended)](#configuring-via-json-recommended)
- [Hardcoded Configuration](#hardcoded-configuration)
- [OLED Display Messages](#oled-display-messages)
- [LED Blink Patterns](#led-blink-patterns)
- [Troubleshooting](#troubleshooting)
- [Output Files](#output-files)
- [Power Budget](#power-budget)
- [Best Practices](#best-practices)

## Logging Modes

The GVT supports three primary logging modes:

| Mode        | Description |
|-------------|-------------|
| **Daily** *(default)* | Wakes and sleeps at fixed times each day, or every N days. Ideal for conserving power during long-term deployments. |
| **Rolling**    | Alternates between logging and sleep periods. For example, log for 30 minutes, sleep for 3 hours. |
| **Continuous** | Logs GNSS data continuously and creates a new file each day at 00:00 UTC. |

Each mode can be tailored to match the user's operational or scientific requirements.

<div align="center">

<img src="../Images/flowchart.webp" width="350">

**Figure 1.** Simplified flowchart of Cryologger GVT operation. \*Seasonal logging, when enabled, switches to continuous mode inside the seasonal window. †Daily deployment logging, when enabled, starts logging immediately at power-on.

</div>

## Daily Logging Options

Two optional settings refine **daily** mode behaviour:

- **Daily interval** – Logs every N days (1–30) instead of every day. For example, a value of 2 logs every second day. The default of 1 logs every day.
- **Deployment logging** – When enabled, the GVT starts logging immediately at power-on and continues until the next daily stop time. This is useful for confirming the system is logging before leaving the site. When disabled, the GVT sleeps until the next scheduled start time, or joins the logging window if powered on during it.

Daily logging windows can cross midnight UTC (e.g., 22:00 to 02:00), but the start and stop times cannot be the same.

## Seasonal Logging Mode

Seasonal logging is an optional enhancement to the primary logging modes. When enabled, the GVT operates normally (e.g., in **daily** or **rolling** mode) for most of the year. During a defined seasonal window, it overrides the current mode and switches to **continuous** logging to collect high-frequency data.

- Implements an automated logging mode that adjusts sampling intervals based on seasonal conditions.
- Enables automated transitions across year boundaries.
- Supports both Northern and Southern Hemisphere deployments.
- If the seasonal window begins during a daily interval, the GVT wakes at 00:00 UTC on the seasonal start date.
- February 29 cannot be used as a start or end date.

This feature is useful for long-term Arctic or Antarctic deployments where high-resolution data is only needed seasonally without requiring field intervention.


## Configuration Methods

The GVT settings can be defined in two ways:

1. **Via JSON (`config.json`) on the SD card** – Recommended for field flexibility  
2. **Hardcoded in firmware** – Best for controlled or repeat deployments

## Configuring via JSON (Recommended)

Place a file named `config.json` in the root of the microSD card. The system reads and applies these settings automatically at boot.

### Example Configuration


```json title="test.json"
{
  "uid": "GVT_26_TST",
  "operationMode": "DAILY",
  "deploymentLogging": "DISABLED",
  "seasonalLoggingMode": "DISABLED",
  "dailyInterval": 1,
  "dailyStartHour": 17,
  "dailyStartMinute": 0,
  "dailyStopHour": 20,
  "dailyStopMinute": 0,
  "rollingAwakeHours": 1,
  "rollingAwakeMinutes": 0,
  "rollingSleepHours": 1,
  "rollingSleepMinutes": 0,
  "seasonalStartDay": 1,
  "seasonalStartMonth": 6,
  "seasonalEndDay": 30,
  "seasonalEndMonth": 9,
  "gnssMeasurementRate": 1000,
  "gnssGpsEnabled": 1,
  "gnssGloEnabled": 1,
  "gnssGalEnabled": 1,
  "gnssBdsEnabled": 0,
  "gnssSbasEnabled": 0,
  "gnssQzssEnabled": 0
}
```

### Key Parameters

| Key                   | Description |
|------------------------|-------------|
| `uid` | Unique identifier for the logger |
| `operationMode` | Logging mode: `DAILY`, `ROLLING`, or `CONTINUOUS` |
| `deploymentLogging` | `ENABLED` or `DISABLED`. Logs immediately at power-on (DAILY mode only) |
| `seasonalLoggingMode` | `ENABLED` or `DISABLED` |
| `dailyInterval` | Log every N days in DAILY mode (1–30, default 1) |
| `dailyStartHour`, `dailyStartMinute` | Start of daily logging window (UTC) |
| `dailyStopHour`, `dailyStopMinute` | End of daily logging window (UTC) |
| `rollingAwakeHours`, `rollingAwakeMinutes` | Awake duration in ROLLING mode |
| `rollingSleepHours`, `rollingSleepMinutes` | Sleep duration in ROLLING mode |
| `seasonalStartDay`, `seasonalStartMonth` | Start of seasonal logging |
| `seasonalEndDay`, `seasonalEndMonth` | End of seasonal logging |
| `gnssMeasurementRate` | GNSS sampling rate (ms, 250–30000) |
| `gnssGpsEnabled`, `gnssGloEnabled`, `gnssGalEnabled`, `gnssBdsEnabled`, `gnssSbasEnabled`, `gnssQzssEnabled` | Enable (1) or disable (0) GNSS constellations |

If any value is missing or out of range, the GVT ignores the entire file and uses the firmware defaults. At boot, the OLED display shows `Config: JSON loaded` or `Config: Defaults used`. 

**Tip:** Use a JSON linter to verify structure before deployment.

## Hardcoded Configuration

Advanced users may opt to define settings directly in the firmware (e.g., [`cryologger_gvt.ino`](../Software/Arduino/cryologger_gvt/cryologger_gvt.ino)). This is useful for permanent or high-stakes deployments where runtime changes are undesirable.

If using this approach, ensure that the config.json file is not present on the microSD card, as it will take precedence over the hardcoded values.

```c++
// ----------------------------------------------------------------------------
// USER CONFIGURATION
// ----------------------------------------------------------------------------

// Device Identifier
char uid[20] = "GVT_26_TST";  // Default unique identifier (UID)

// Select the default operation mode (for normal periods when NOT in seasonal)
#define OPERATION_MODE DAILY  // Options: DAILY, ROLLING, CONTINUOUS

// Deployment logging behaviour (DAILY mode only)
// ENABLED logs immediately on deployment; DISABLED follows the configured logging schedule
#define DEPLOYMENT_LOGGING DISABLED

// Daily mode parameters (only used if OPERATION_MODE == DAILY)
#define DAILY_INTERVAL 1      // Log every N days (1-30, 1 = every day)
#define DAILY_START_HOUR 17   // Logging start hour (UTC)
#define DAILY_START_MINUTE 0  // Logging start minute (UTC)
#define DAILY_STOP_HOUR 20    // Logging stop hour (UTC)
#define DAILY_STOP_MINUTE 0   // Logging stop minute (UTC)

// Rolling mode parameters (only used if OPERATION_MODE == ROLLING)
#define ROLLING_AWAKE_HOURS 1    // Awake period (hours)
#define ROLLING_AWAKE_MINUTES 0  // Awake period (minutes)
#define ROLLING_SLEEP_HOURS 1    // Sleep period (hours)
#define ROLLING_SLEEP_MINUTES 0  // Sleep period (minutes)

// Seasonal logging override
// If ENABLED and the current date is within the seasonal window,
// we switch to CONTINUOUS mode automatically.
#define SEASONAL_LOGGING_MODE DISABLED  // ENABLED or DISABLED
#define SEASONAL_START_DAY 1           // Seasonal logging start day
#define SEASONAL_START_MONTH 6         // Seasonal logging start month
#define SEASONAL_END_DAY 30            // Seasonal logging stop day
#define SEASONAL_END_MONTH 9           // Seasonal logging stop month

// GNSS Satellite Signal configuration (0=DISABLE, 1=ENABLE)
#define GNSS_MEASUREMENT_RATE 1000
#define GNSS_GPS_ENABLED 1
#define GNSS_GLO_ENABLED 1
#define GNSS_GAL_ENABLED 1
#define GNSS_BDS_ENABLED 0
#define GNSS_SBAS_ENABLED 0
#define GNSS_QZSS_ENABLED 0

// ----------------------------------------------------------------------------
//  END OF USER CONFIGURATION
// ----------------------------------------------------------------------------

```
## OLED Display Messages

The Cryologger GVT is equipped with an OLED display that provides information about the status of the system at each stage of operation. When the system is powered on, the following messages are displayed in order:

**Table 1.** OLED display messages shown at power-on.
| Message | Description |
|---------|-------------|
| `Cryologger <UID>`<br>`FWVER: <version>`<br>`HWVER: <version>` | Unique identifier, firmware version, and hardware version. |
| `microSD:`<br>`Initializing...` | microSD card initialization. Followed by `Initialized successfully.` or an error message. |
| `SD Storage:`<br>`<used> / <total> MB`<br>`Files: <count>` | microSD card storage used and number of files. |
| `Config: JSON loaded` | Settings were loaded from `config.json`. `Config: Defaults used` means the file was missing or invalid and the firmware defaults are being used. |
| `GNSS:`<br>`Initializing...` | GNSS receiver initialization. Followed by `Initialized successfully.` or an error message. |
| `FW: <version>`<br>`Mod: <type>`<br>`Prot: <version>`<br>`Mod: <module>` | u-blox ZED-F9P firmware version, firmware type, protocol version, and module name. |
| `Cryologger <UID>`<br>`<date and time>`<br>`Voltage: <V>` | Current date and time (UTC) and battery voltage. |
| `Log Mode: <mode>`<br>`Start time: <HH:MM>`<br>`End time: <HH:MM>` | Logging mode and schedule. Shows `Daily` or `Every Nd` with the start and end times, `Rolling` with the logging and sleep durations, or `Continuous`. |
| `Deployment: <Enabled/Disabled>`<br>`Seasonal: <Enabled/Disabled>` | Deployment logging and seasonal logging settings. |
| `Syncing RTC/GNSS...`<br>`Sat: <n>  Fix: <type>`<br>`Date: <0/1>  Time: <0/1>` | Acquiring a GNSS fix to synchronize the real-time clock (RTC). Updates with the number of satellites, fix type, and date/time validity for up to 5 minutes. |
| `RTC sync success!`<br>`<date and time>` | RTC synchronized with GNSS time, followed by the RTC drift in seconds. `Warning: RTC sync failed!` means no fix was found. |
| `Setup complete!` | Setup is finished. The system will either start logging or enter deep sleep until the next logging period. |

When logging begins, `Starting logging...` is displayed. The display then cycles through three status screens every 10 seconds for approximately 5 minutes, before turning off to conserve power:

**Table 2.** OLED status screens shown during logging.
| Screen | Description |
|--------|-------------|
| `<log file name>`<br>`File size: <KB>`<br>`Max buffer: <bytes>` | Current log file, file size, and maximum GNSS buffer usage. |
| `<date and time>`<br>`Voltage: <V>`<br>`Duration: <s>` | Current date and time (UTC), battery voltage, and logging duration in seconds. |
| `Sat: <n>  Fix: <type>  PDOP: <value>`<br>`Lat: <latitude>`<br>`Lon: <longitude>` | Number of satellites, fix type, position dilution of precision (PDOP), and position. |

When logging ends, `Entering deep sleep.` is displayed before the system powers down its peripherals.

## LED Blink Patterns

In addition to the OLED display messages, the LED can also be used to indicate system operation. The LED does not indicate errors; use the OLED display messages to diagnose any problems.

Additionally, while the system is in deep sleep, the Watchdog Timer (WDT) will wake the system to check the program has not frozen approximately every 4 minutes (256 seconds) and the LED will blink briefly during this time.

**Table 3.** LED blink patterns and associated description.
| Pattern | Description |
|---------|-------------|
| 2 slow blinks (1 s) | System powered on |
| Blinks with each GNSS solution | Acquiring a GNSS fix and synchronizing the RTC |
| Rapid flickering | Logging data to microSD card |
| 1 brief blink every ~4 minutes | System is in deep sleep |

## Troubleshooting

Initialization error messages are only displayed on the first power-up. If an error occurs, the following steps should be attempted:

**Table 4.** OLED error messages and troubleshooting steps.
| Message | Troubleshooting Steps |
|---------|-----------------------|
| `microSD: Attempt 3 of 3 failed`<br>`Check microSD card` | Reseat microSD card and reboot system. |
| `GNSS: Attempt 3 of 3 failed`<br>`Check GNSS wiring` | Ensure the Qwiic cable and components are firmly seated and reboot system. |
| `Config: Defaults used` | Check that `config.json` is in the root of the microSD card and that all values are valid (see [Key Parameters](#key-parameters)). The Serial Monitor lists any invalid values. |
| `Warning: RTC sync failed!` | Ensure antenna cables are connected and the antenna has a clear view of the sky, then reboot system. The system will also retry the sync at the start of the next day's logging. |

## Output Files

The Cryologger GVT writes two types of files to the microSD card (Table 5).

**Table 5.** Files written to the microSD card.
| File                        | Format              | Description |
|:----------------------------|:--------------------|:------------|
| `<uid>_YYYYMMDD_HHMMSS.ubx` | u-blox UBX (binary) | Raw GNSS observations (UBX-RXM-RAWX) and navigation data (UBX-RXM-SFRBX) for one logging session. The file name is the session start time (UTC). |
| `<uid>_debug.csv`           | CSV                 | One line of system status per logging session, appended across sessions. |

A new UBX file is created at the start of each logging session. In Continuous mode, a new file is created each day at midnight (UTC). If the RTC is corrected by more than 30 seconds when it synchronizes with the GNSS, the file name is updated to the corrected time. UBX files can be converted to RINEX for processing (e.g., using RTKLIB's `convbin`).

### Debug Log

**Table 6.** Columns of the debug log (`<uid>_debug.csv`).
| Column               | Units | Description |
|:---------------------|:-----:|:------------|
| `datetime`           | UTC   | Date and time of the record |
| `battery`            | V     | Battery voltage |
| `temperature`        | °C    | Internal temperature of the Artemis processor (not air temperature) |
| `online_microsd`     | 0/1   | microSD card initialized |
| `online_gnss`        | 0/1   | GNSS receiver initialized |
| `online_log_gnss`    | 0/1   | GNSS data written during the session |
| `online_log_debug`   | 0/1   | Debug log opened |
| `timer_battery`      | µs    | Time to read the battery voltage |
| `timer_microsd`      | ms    | Time to initialize the microSD card |
| `timer_gnss`         | ms    | Time to initialize the GNSS receiver |
| `timer_sync_rtc`     | ms    | Time to synchronize the RTC with the GNSS |
| `timer_log_gnss`     | ms    | Duration of GNSS logging |
| `timer_log_debug`    | ms    | Time to write the debug record |
| `rtc_sync_flag`      | 0/1   | RTC synchronized with the GNSS |
| `rtc_drift`          | s     | RTC correction at synchronization (GNSS time minus RTC time) |
| `bytes_written`      | bytes | Data written to the UBX file during the session |
| `max_buffer_bytes`   | bytes | Peak use of the 16 KB GNSS file buffer. Values above 80% (13,107 bytes) risk data loss. |
| `wdt_counter_max`    | –     | Highest watchdog count before it was serviced. The system resets if it reaches 10. |
| `write_fail_counter` | –     | Failed writes to the UBX file during the session |
| `sync_fail_counter`  | –     | Failed file syncs during the session |
| `close_fail_counter` | –     | Failed file closes during the session |
| `debug_counter`      | –     | Number of debug records since power-on |

## Power Budget

The Cryologger GVT draws approximately 0.61 W while logging and 5 mW in deep sleep (Table 7). Daily energy use and data volume depend on the logging schedule (Table 8).

**Table 7.** Power consumption of the Cryologger GVT.
| State      | Power   | Notes |
|:-----------|:-------:|:------|
| Logging    | ~0.61 W | Includes ~0.13 W for the active GNSS antenna |
| Deep sleep | ~5 mW   | Includes ~1.5 mW for the solar charge controller |

**Table 8.** Daily energy use, battery autonomy, and data volume by logging schedule.
| Schedule                  | Energy per day | Battery autonomy | Data per day | 32 GB microSD card |
|:--------------------------|:--------------:|:----------------:|:------------:|:------------------:|
| Daily, 3 h                | ~1.9 Wh        | ~150 days        | ~20 MB       | ~4 years           |
| Daily, 3 h every 2nd day  | ~1.0 Wh        | ~280 days        | ~10 MB       | ~8 years           |
| Rolling, 1 h on / 1 h off | ~7.4 Wh        | ~40 days         | ~80 MB       | ~1 year            |
| Continuous                | ~14.6 Wh       | ~20 days         | ~160 MB      | ~6 months          |

Energy use and data volume are calculated from the power consumption in Table 7 and the measured data rate of ~20 MB per 3 h at 1 Hz with GPS and GLONASS. Enabling additional constellations increases data volume. Battery autonomy is the time the system can operate without solar input, conservatively assuming 50% usable capacity of a 12 V, 48 Ah battery (288 Wh).

During polar night, the system runs on the battery alone, so select a logging schedule whose autonomy exceeds the expected period without solar input. On the daily 3 h schedule, the Cryologger GVT has operated through the polar night on Devon Island without power outages.

## Best Practices

- Test the microSD card and `config.json` you will deploy, and confirm `Config: JSON loaded`.
- Use a unique `uid` for each station.
- Choose a logging schedule using the [Power Budget](#power-budget).
- Use DAILY mode with seasonal control for long-duration polar deployments.
- Disable unused GNSS constellations to reduce data volume.
- Check the [debug log](#debug-log) after each visit for resets, buffer warnings, and write failures.
