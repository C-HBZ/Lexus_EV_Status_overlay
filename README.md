## Acknowledgements

This project uses the excellent PyToyoda library to access Toyota and Lexus connected vehicle services.

PyToyoda:
https://github.com/zauberzeug/pytoyoda
`


# Lexus EV Status Overlay

A lightweight, always-on-top desktop overlay for a Raspberry Pi or Linux system. It displays the latest available status for a Lexus electric vehicle using the Toyota/Lexus connected-services API through `pytoyoda`.

The current script is configured for a Lexus vehicle using brand code `L`, and has been developed around a Lexus RZ 300e.

## Information displayed

The overlay shows:

- battery charge percentage;
- estimated driving range in miles;
- charging status;
- the local `HH:MM` time associated with the latest successful vehicle status reading.

The displayed range uses the API's air-conditioning-adjusted EV range when available. If that value is unavailable, the script falls back to the standard EV range.

## Status colours

The overlay changes colour according to the configured battery thresholds:

- **Normal:** battery level above the warning threshold;
- **Warning:** battery level at or below the warning threshold;
- **Critical:** battery level at or below the critical threshold.

The default thresholds are:

```python
LOW_BATTERY_ALERT_THRESHOLD = 30
CRITICAL_BATTERY_THRESHOLD = 25
WARNING_BATTERY_THRESHOLD = 35
```

## Refresh behaviour

The script distinguishes between two different operations:

1. **Reading Toyota's cached status**, which retrieves the most recent information already held by Toyota.
2. **Requesting a fresh vehicle status**, which asks Toyota to contact the car and may wake its telematics systems.

By default, the script:

- reads Toyota's cached status every 45 minutes;
- reads it every 30 minutes while charging, except on weekdays from 09:00 to 15:30, when reads are every two hours regardless of charging status;
- requests a vehicle refresh when the stored data is over two hours old or the car reports charging, subject to the configured cooldowns;
- waits 60 seconds after requesting a vehicle refresh before reading the status again;
- prevents repeat non-charging vehicle refreshes within the configured two-hour cooldown period.

These settings are intended to balance useful data freshness against unnecessary vehicle wake-ups and associated use of the car's 12-volt battery.

The reduced weekday polling window also limits when charging/stale-data refresh logic is evaluated; existing vehicle-refresh conditions and cooldowns remain in effect.

## API schedule

The script can be prevented from contacting either Toyota or the vehicle outside a configured active period.

The daily active period is 05:00 through 22:00 in the Raspberry Pi's local time:

```python
ACTIVE_START_TIME = "05:00"
ACTIVE_END_TIME = "22:00"
```

The first scheduled check is at 05:00, and the final check is scheduled at 22:00. The 22:00 minute is included to allow for timer wake-up jitter; no checks are scheduled after it. If the overlay starts or restarts during the active period, it performs an initial check immediately. Times use the Raspberry Pi's configured local timezone.

An overnight active period is also supported. For example:

```python
ACTIVE_START_TIME = "22:00"
ACTIVE_END_TIME = "07:00"
```

If the start and end times are identical, the script treats the service as active all day.

On weekdays, checks from 09:00 to 15:30 are every two hours, regardless of charging status. At other weekday times, and throughout the active period on weekends, the existing cadence applies: every 45 minutes when not charging and every 30 minutes while charging.

While outside the active period, the overlay remains open but the worker makes no Toyota API reads and sends no vehicle refresh requests.

## Audible low-battery alert

When the reported battery level is below `LOW_BATTERY_ALERT_THRESHOLD`, the script attempts to:

- set the Linux master audio volume to 80%;
- play a short 1 kHz tone through the configured headphone audio device.

The audible alert is suppressed whenever the vehicle reports that it is charging.

The current alert runs after each successful eligible status check while the battery remains below the threshold. It is not limited to a single alert when the threshold is crossed.

## Configuration

The intended user-editable settings are grouped in the configuration area of the script.

### Vehicle

Credentials are read from `~/.config/lexus-overlay/secrets.env`, outside the repository so script updates do not overwrite them. Create the private directory and file:

```bash
mkdir -p ~/.config/lexus-overlay
chmod 700 ~/.config/lexus-overlay
nano ~/.config/lexus-overlay/secrets.env
```

Add these entries, replacing the example values:

```text
LEXUS_USERNAME="your account email"
LEXUS_PASSWORD="your account password"
LEXUS_VIN="your vehicle VIN"
```

Save the file, then restrict access:

```bash
chmod 600 ~/.config/lexus-overlay/secrets.env
```

The script requires all three values and stops with a clear error if the file is missing, incomplete, or accessible by other users. `BRAND` remains configured as `L` in the script. Keep the secrets file private and never commit or share it.

### Refresh

```python
TOYOTA_POLL_INTERVAL_SECONDS = 45 * 60
CHARGING_REFRESH_INTERVAL_SECONDS = 30 * 60
MAX_DATA_AGE_SECONDS = 2 * 60 * 60
VEHICLE_REFRESH_COOLDOWN_SECONDS = 2 * 60 * 60
REFRESH_SETTLE_SECONDS = 60
API_TIMEOUT_SECONDS = 25
```

- `TOYOTA_POLL_INTERVAL_SECONDS`: interval between cached status reads while not charging.
- `CHARGING_REFRESH_INTERVAL_SECONDS`: charging refresh cooldown and normal polling interval while charging; weekday reduced polling overrides the polling interval during its window.
- `MAX_DATA_AGE_SECONDS`: maximum acceptable age of vehicle-supplied data before requesting a refresh.
- `VEHICLE_REFRESH_COOLDOWN_SECONDS`: minimum interval between non-charging vehicle refresh requests.
- `REFRESH_SETTLE_SECONDS`: delay after requesting a refresh before re-reading data.
- `API_TIMEOUT_SECONDS`: maximum time allowed for individual login and API operations.

### Battery thresholds

```python
LOW_BATTERY_ALERT_THRESHOLD = 30
CRITICAL_BATTERY_THRESHOLD = 25
WARNING_BATTERY_THRESHOLD = 35
```

The low-battery alert threshold controls the audible warning. The critical and warning thresholds control the visual colour scheme.

### Window

```python
WINDOW_WIDTH = 100
WINDOW_HEIGHT = 162
WINDOW_MARGIN_LEFT = 0
WINDOW_MARGIN_BOTTOM = 0
```

These values control the overlay's size and its position relative to the bottom-left corner of the primary screen.

### API schedule

```python
ACTIVE_START_TIME = "05:00"
ACTIVE_END_TIME = "22:00"
WEEKDAY_REDUCED_START_TIME = "09:00"
WEEKDAY_REDUCED_END_TIME = "15:30"
WEEKDAY_REDUCED_POLL_INTERVAL_SECONDS = 2 * 60 * 60
```

The reduced weekday interval applies regardless of charging status. Vehicle refresh requests still follow the existing charging and stale-data rules when a check runs.

## Vehicle timestamp

The small `HH:MM` indicator is derived from `last_update_timestamp` returned by the electric-status API. It represents the time of the latest status reading supplied by the vehicle, not merely the time at which the Raspberry Pi queried Toyota.

The timestamp is converted from the API's timezone to the Raspberry Pi's configured local timezone. The Pi should therefore have the correct timezone configured.

To check it:

```bash
timedatectl
```

On a UK-based Pi, the timezone would normally be:

```text
Europe/London
```

## Requirements

The script requires:

- Python 3;
- PyQt5;
- `pytoyoda`;
- `pydantic` and `eval-type-backport` for the Python 3.9 compatibility path;
- `hishel` and `httpx`;
- an X11 graphical desktop session;
- `amixer` and `speaker-test` if the audible warning is required.

The script includes compatibility workarounds for:

- Python 3.9 type annotations used by current `pytoyoda` models;
- versions of `hishel` that no longer expose `AsyncCacheClient` as expected by `pytoyoda`.

## Example dependency installation

Package names and installation methods can vary by Raspberry Pi OS version. A typical starting point is:

```bash
sudo apt update
sudo apt install -y python3-pyqt5 alsa-utils
python3 -m pip install --user pytoyoda pydantic eval-type-backport hishel httpx
```

If the script is already working on the Pi, do not reinstall or upgrade packages unnecessarily, as the compatibility shims reflect the versions currently installed.

## Running the overlay

From the directory containing the script:

```bash
python3 lexus_overlay.py
```

The script sets `DISPLAY=:0` if `DISPLAY` is not already present. It expects an active X11 graphical session on that display.

## Running automatically at sign-in

For a desktop overlay, it should normally be started after the graphical desktop session begins. The exact approach depends on the Raspberry Pi OS desktop and how the Pi is configured.

The process needs access to:

- the active X11 display;
- the configured user's Python packages;
- the audio device if audible alerts are enabled;
- network access to Toyota/Lexus connected services.

## Raspberry Pi maintenance automation

Deployment details and requirements for a future Pi-wide app/OS maintenance updater are recorded in [RASPBERRY_PI_MAINTENANCE.md](./RASPBERRY_PI_MAINTENANCE.md). No updater is installed or scheduled by this repository.

## Error handling

If an API operation fails, the overlay displays either:

```text
Err: Timeout
```

or:

```text
Err: API Error
```

The last successfully displayed battery, range and vehicle time remain visible. The worker waits until the next scheduled poll before trying again.

Detailed exception information is also printed to the process output.

## Important operational notes

### API logging

`pytoyoda` may emit detailed debug output containing sensitive information, potentially including:

- account details;
- VIN;
- request headers;
- authentication tokens;
- API response data.

Do not share unredacted logs. If credentials or live authentication tokens are exposed, change the account password and revoke sessions where possible.

## Key Dependencies

- PyToyoda - Python client library for Toyota and Lexus connected services
- PyQt5 - Desktop overlay user interface
- httpx - HTTP client
- hishel - HTTP caching support

### Vehicle wake-ups

The script deliberately limits requests for fresh vehicle data. Reducing refresh intervals may cause more frequent vehicle wake-ups and could increase demand on the vehicle's 12-volt electrical system.

## Current display layout

The default overlay is a small, frameless window positioned at the bottom-left of the primary display. It shows:

```text
LEXUS EV
100%
226 miles
Not Charging
09:13
```

The final line is the locally converted time of the latest vehicle-supplied status.

## File

The current script is:

```text
lexus_overlay.py
```

## Disclaimer

This project is an unofficial community project.

It is not affiliated with, endorsed by or supported by Toyota Motor Corporation, Toyota Connected Europe or Lexus.

Vehicle data access is provided through the PyToyoda project and Toyota/Lexus connected services APIs.



