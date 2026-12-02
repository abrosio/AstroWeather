# AstroWeather

### Universal ASCOM weather and sky conditions driver

**Version 3.0 · Windows x86 / x64 · ASCOM ObservingConditions V1**

[Download AstroWeather](https://github.com/abrosio/AstroWeather/releases) · [ASCOM Initiative](https://ascom-standards.org/)

## Overview
AstroWeather connects weather stations, online meteorological services and sky monitoring instruments to astronomical software through a single ASCOM ObservingConditions driver. It was developed for astronomical observatories and astrophotographers using applications such as Voyager and N.I.N.A.

The optional STARS4ALL TESS integration can run alongside the selected weather source, adding sky quality, infrared sky temperature and an estimate of cloud cover. Weather and TESS data have independent polling intervals, and the configuration window provides a live preview and customizable display units.

![AstroWeather ASCOM configuration window](images/AstroWeather.png)

## Main Features
- ASCOM ObservingConditions interface.
- Support for multiple meteorological services and weather stations.
- STARS4ALL TESS photometer integration.
- Real-time weather and sky conditions monitoring.
- Configurable data acquisition intervals.
- Independent weather station and TESS polling.
- Regional measurement unit presets.
- Fully customizable display units.
- Local time observation timestamps.
- Persistent configuration settings.
- Encrypted API credentials.
- Automatic installation of Microsoft .NET 8 Runtime when required.
- Separate 32-bit and 64-bit Windows installers.
- In-place updates by running the installer again; no prior uninstallation required.

## Supported Weather Sources
| Weather source | Connection method |
|---|---|
| Meteobridge | HTTP/HTTPS realtime.txt |
| Weather Underground | Personal Weather Station API |
| WeatherLink – Davis Instruments | WeatherLink API v2 |
| Ecowitt | Ecowitt Cloud API v3 |
| AAG CloudWatcher | Lunatico ASCOM driver |
| AAG SOLO | Lunatico ASCOM driver |
| Cumulus MX | Local, network or remote realtime.txt |
| OpenWeatherMap | One Call API 4.0 |
| TESS Photometer – STARS4ALL | Grafana / InfluxDB API |

TESS can operate simultaneously with the selected primary weather source.

## Installation

### System Requirements
- Microsoft Windows.
- ASCOM Platform 7.
- Microsoft .NET 8 Runtime.
- Internet connection for cloud-based weather services and TESS.

The required Microsoft .NET 8 Runtime is automatically installed by the AstroWeather installer if it is not already available.

### Download and Installation
Download the appropriate installer from [GitHub Releases](https://github.com/abrosio/AstroWeather/releases).

- `AstroWeather_ASCOM_Setup_3.0.0_x86.exe`
- `AstroWeather_ASCOM_Setup_3.0.0_x64.exe`

Select the installer according to the architecture of your astronomical software, rather than only the architecture of your operating system.
The driver is automatically registered with the ASCOM Platform and installed in the appropriate directory:

**32-bit:**
`C:\Program Files (x86)\Common Files\ASCOM\AstroWeather`

**64-bit:**
`C:\Program Files\Common Files\ASCOM\AstroWeather`

AstroWeather is installed as an ASCOM driver and does not require a separate Start menu application.
Existing installations can be updated by running the installer of the same architecture. Personal settings and API credentials are preserved.

## Driver Configuration
Open your astronomical software and select AstroWeather from the ASCOM ObservingConditions device list.
Click **Properties** or the corresponding configuration button to open the AstroWeather configuration window.
The configuration interface is divided into four main sections:

- Data source
- Source configuration
- TESS photometer
- Live Data

Select your weather source, enter the required information and click **Test connection** to verify data acquisition.
Click **Save all settings** to store the configuration.
Disconnect and reconnect the ASCOM driver after changing its settings.

## Weather Source Configuration

### 1. Meteobridge
AstroWeather retrieves meteorological measurements from the realtime.txt file generated and published by Meteobridge.

Required settings:

| Parameter | Description |
|---|---|
| Realtime file URL | Complete HTTP or HTTPS address of the published file |
| Station time zone | Time zone of the weather station |
| Station elevation (m) | Elevation in metres, when using Strict ASCOM mode |
| Update interval | Weather data polling interval |

Example:
`https://yoursite.com/real.txt`

Select **Meteobridge realtime.txt**, enter the URL and click **Test connection**.

AstroWeather supports the standard Cumulus-compatible realtime file structure, including the corresponding date, time and measurement unit fields.

For additional information about Meteobridge templates and data publishing:

- [Meteobridge Templates](https://www.meteobridge.com/wiki/index.php/Templates)
- [Meteobridge Push Services](https://www.meteobridge.com/wiki/index.php?title=Push_Services)

### 2. Weather Underground
Weather Underground allows AstroWeather to retrieve measurements from Personal Weather Stations (PWS) registered with the service.

Required settings:

| Parameter | Description |
|---|---|
| Station ID | Weather Underground Personal Weather Station identifier, e.g. `IYOURCITY123` |
| API Key | Personal Weather Underground API key |
| Update interval | Weather data polling interval |

Enter the Station ID and API Key associated with your Weather Underground account, then click **Test connection**.

The API key is stored using Windows data protection mechanisms.

Website: [Weather Underground](https://www.wunderground.com/)

### 3. WeatherLink – Davis Instruments
WeatherLink integration allows AstroWeather to retrieve meteorological measurements from compatible Davis weather stations through the WeatherLink API v2.

Select **WeatherLink v2** and click **Configure source…**.

Required settings:

| Parameter | Description |
|---|---|
| Station ID / UUID | WeatherLink station identifier |
| API Key | WeatherLink API key |
| API Secret | WeatherLink API secret |
| Outdoor LSID | Optional outdoor transmitter identifier |

The Outdoor LSID is required when multiple compatible outdoor transmitters are present and a specific transmitter must be selected.

Click **Test connection** to retrieve available weather measurements, then save the configuration.

The current implementation supports WeatherLink Live ISS and barometer data structures. Other sensor structures may require additional support.

Official documentation: [WeatherLink API v2](https://weatherlink.github.io/v2-api/tutorial)

### 4. Ecowitt
AstroWeather supports compatible Ecowitt weather stations through the Ecowitt Cloud API v3.

Select **Ecowitt Cloud** and click **Configure source…**.

Required settings:

| Parameter | Description |
|---|---|
| Device MAC | MAC address of the registered weather station or gateway, e.g. `AA:BB:CC:DD:EE:FF` |
| API Key | Ecowitt API key |
| Application Key | Ecowitt application key |

The driver retrieves available outdoor temperature, humidity, dew point, atmospheric pressure, wind and rainfall measurements.

Click **Test connection** to verify the credentials and the availability of meteorological data.

Official documentation: [Ecowitt API v3](https://doc.ecowitt.net/web/#/apiv3en?page_id=17)

Website: [Ecowitt](https://www.ecowitt.net/)

### 5. AAG CloudWatcher
AstroWeather supports the AAG CloudWatcher developed by Lunatico Astronomía through its installed ASCOM ObservingConditions driver.

Before configuring AstroWeather, install and configure the original Lunatico driver.

Select **AAG CloudWatcher** and enter the registered ASCOM ProgID of the Lunatico ObservingConditions driver.

Click **Test connection** to retrieve the measurements exposed by the device.

Depending on the hardware and sensor configuration, available measurements may include:

- Cloud conditions.
- Infrared sky temperature.
- Ambient temperature.
- Wind conditions.
- Additional environmental measurements exposed by the original driver.

AstroWeather operates as a read-only interface and does not interfere directly with serial communication or observatory roof control.

Website: [Lunatico Astronomía](https://lunaticoastro.com/)

### 6. AAG SOLO
AAG SOLO integration uses the same ASCOM-based acquisition method.

Install and configure the compatible Lunatico ObservingConditions driver for your SOLO device before configuring AstroWeather.

Required setting:

| Parameter | Description |
|---|---|
| Lunatico ASCOM ProgID | Registered identifier of the configured Lunatico driver |

The original Lunatico software manages communication with the device. AstroWeather retrieves the available measurements through the ASCOM interface.

Direct communication with the SOLO IP address is not currently implemented.

### 7. Cumulus MX
AstroWeather supports the standard realtime.txt file generated by the Cumulus MX meteorological software.

The file can be accessed from a local directory, a shared network directory or a remote web server.

Required settings:

| Parameter | Description |
|---|---|
| File path or HTTP(S) URL | Location of the realtime.txt file |
| Station time zone | Time zone used by the weather station |

Examples:

`C:\CumulusMX\web\realtime.txt`

`\\WeatherServer\Meteo\realtime.txt`

`https://example.com/weather/realtime.txt`

Click **Test connection** to verify that the file can be accessed and interpreted correctly.

Documentation: [Cumulus Wiki](https://cumuluswiki.org/)

### 8. OpenWeatherMap
AstroWeather supports OpenWeatherMap through the One Call API 4.0.

This integration allows users to retrieve meteorological conditions for a geographical location without necessarily owning a personal weather station.

Required settings:

| Parameter | Description |
|---|---|
| Latitude | Geographical latitude in decimal degrees, e.g. `38.50` |
| Longitude | Geographical longitude in decimal degrees, e.g. `16.00` |
| API Key | OpenWeatherMap API key |

An active subscription compatible with One Call API 4.0 is required.

A polling interval of at least 120 seconds is recommended to reduce API usage. Multiple connected applications and the configuration preview may generate additional requests.

OpenWeatherMap provides location-based meteorological data and should not be considered a substitute for dedicated local observatory safety sensors.

Official documentation: [OpenWeatherMap One Call API 4.0](https://openweathermap.org/api/one-call-4?collection=one_call_api)

## TESS Photometer – STARS4ALL
AstroWeather integrates the TESS photometer network developed within the STARS4ALL project.

TESS photometers measure night sky brightness and provide infrared temperature measurements that can be used to estimate cloud conditions.

The integration operates independently of the selected weather station, allowing meteorological and astronomical sky measurements to be combined within a single ASCOM driver.

### Configuration
1. Enable **TESS photometer**.
2. Enter the identification number of your photometer.
3. Select the desired update interval.
4. Click **Test TESS**.
5. Verify the measurements in the Live Data table.
6. Click **Save all settings**.

The photometer identifier can be entered using either its complete name or its numeric identifier.

Example: `stars635` or `635`.

No personal API key is currently required for the public TESS dashboard endpoint.

### Available TESS Measurements
| Parameter | Unit |
|---|---|
| Sky Quality (SQM) | mag/arcsec² |
| Cloud Cover | % |
| Sky Temperature | °C |

Sky Quality represents the measured surface brightness of the sky.
Sky Temperature represents the infrared temperature measured by the photometer.
Cloud Cover is an empirical estimate derived from the difference between ambient temperature and infrared sky temperature, following the algorithm used by the STARS4ALL dashboard. It is not a direct measurement of the percentage of the entire sky covered by clouds.
The default TESS polling interval is 60 seconds.

Supported intervals:
15, 30, 60, 90, 120 and 300 seconds.
If the photometer is offline or does not provide a valid measurement, the corresponding values are reported as unavailable. Historical maximum values are not substituted for current measurements.

TESS dashboard: [STARS4ALL Photometer Network](https://tess.dashboards.stars4all.eu/)

Example photometer: [STARS635 – ABObservatory](https://tess.dashboards.stars4all.eu/d/tess_raw/s4a-photometer-network-raw?orgId=1&var-Tess=stars635)

## Measurement Units
AstroWeather supports several regional measurement unit presets:
- Europe (Metric)
- United States
- United Kingdom
- Australia
- Scientific (SI)
- Custom

The **Customize units** button allows individual measurement units to be selected.

| Parameter | Available display units |
|---|---|
| Temperature | °C, °F |
| Wind speed and gust | km/h, m/s, mph, kt |
| Atmospheric pressure | hPa, mb, inHg, kPa |
| Rain rate | mm/h, in/h |

These settings affect the AstroWeather configuration interface only.

Data transmitted to astronomical applications use the measurement units required by the ASCOM ObservingConditions interface. For example, wind speed and gusts are transmitted in metres per second even when AstroWeather displays kilometres per hour.

## Pressure and Wind Gust Modes
AstroWeather provides two reporting modes.

### Source values
This mode reports the pressure and wind gust measurements supplied by the selected weather source, applying measurement unit conversions where necessary.
This is the default compatibility mode. It may report sea-level pressure or gust measurements calculated over a different sampling period from that specified by ASCOM. It does not guarantee compliance with those ASCOM measurement definitions.

### Strict ASCOM
This mode applies stricter checks to pressure and wind gust measurements according to the available source information.
Measurements that cannot satisfy the required definitions may be reported as unavailable. For Meteobridge, enter the station elevation when required for pressure correction. Reconnect the ASCOM client after changing the reporting mode.

## Data Update Intervals
The meteorological data acquisition interval can be configured independently of the TESS photometer.
Available weather station intervals:
15, 30, 60, 90 and 120 seconds.
The default weather station update interval is 30 seconds.
All observation timestamps displayed in AstroWeather are converted to the local time of the Windows system.
Data acquisition continues while the driver is connected to astronomical software, even when the configuration window is closed.

## ASCOM ObservingConditions Properties
Depending on the selected weather source and installed sensors, AstroWeather can provide the following properties:

| ASCOM property | Unit |
|---|---|
| Temperature | °C |
| Humidity | % |
| DewPoint | °C |
| Pressure | hPa |
| WindSpeed | m/s |
| WindGust | m/s |
| WindDirection | degrees |
| RainRate | mm/h |
| CloudCover | % |
| SkyQuality | mag/arcsec² |
| SkyTemperature | °C |

Unsupported or unavailable measurements are not replaced with artificial values.
SkyBrightness is not implemented. Seeing (StarFWHM) is only available if supplied by a compatible underlying ASCOM device.
The availability of individual properties depends on the selected source, sensor configuration and freshness of the measurements.

## Compatible Astronomical Software
AstroWeather is designed to work with astronomical applications supporting the ASCOM ObservingConditions interface.
The driver has been tested with Voyager and N.I.N.A.

### Voyager
AstroWeather provides meteorological and sky conditions measurements directly to the Voyager Observing Conditions panel.
These measurements can be monitored alongside the other observatory parameters during astronomical imaging sessions.

![AstroWeather ASCOM connected to Voyager](images/Voyager.png)

Configuration:
1. Open Voyager Setup.
2. Select Observing Conditions.
3. Select ASCOM Observing Conditions.
4. Choose AstroWeather.
5. Configure the driver and connect.
Website: [Voyager Astrophotography Automation](https://software.starkeeper.it/)

### N.I.N.A. – Nighttime Imaging 'N' Astronomy
AstroWeather can be selected as an ASCOM weather device within N.I.N.A.
The application displays the meteorological measurements and supported astronomical sky conditions provided by the driver.

![AstroWeather ASCOM connected to NINA](images/NINA.png)

Configuration:
1. Open the Equipment section.
2. Select Weather.
3. Choose AstroWeather (ASCOM).
4. Open the driver configuration.
5. Save the settings and connect.
Website: [N.I.N.A.](https://nighttime-imaging.eu/)

### Other ASCOM Applications
Other astronomical applications supporting ASCOM ObservingConditions may also be compatible with AstroWeather.

## ASCOM Validation

AstroWeather 2.9 successfully passed the automated ASCOM Conform Universal (ConformU) tests on Windows 11 x64 on December 2, 2026. Version 3.0 is based on that implementation.

| Test | Driver version | Result |
|---|---|---|
| Conform Universal 4.5.3.56334 | 2.9 | PASS — 0 errors, warnings or issues |
| Conform Universal 4.6.0.56430 | 2.9 | PASS — 0 errors, warnings or issues |
| Response time checks | 2.9 | PASS |
| Stress test | 2.9 | PASS (developer-reported) |

**Interface:** Native COM ASCOM ObservingConditions V1  
**ProgID:** `ASCOM.AstroWeather.ObservingConditions`

Validation reports (version 2.9):

- [Conform Universal 4.5.3 — x64](validation/ASCOM-ConformU-4.5.3-AstroWeather-2.9-x64.txt)
- [Conform Universal 4.6.0 — x64](validation/ASCOM-ConformU-4.6.0-AstroWeather-2.9-x64.txt)

The automated results apply to the tested version, architecture and configuration. They do not establish full compliance with every ASCOM measurement definition. Version 3.0 validation is pending documentation. The Source values mode and empirical TESS cloud estimate have the limitations described above.

## Important Safety Information
AstroWeather is a meteorological and astronomical monitoring driver.
It is not a certified observatory safety system and does not implement the ASCOM SafetyMonitor interface.
Online weather services, remote photometers and weather station measurements may be delayed, interrupted or unavailable.
Estimated cloud conditions should not be used as the sole criterion for unattended observatory operations.
Dedicated rain sensors, safety monitors and independent observatory protection systems are strongly recommended.

## License
AstroWeather ASCOM is distributed as freeware under the terms of its accompanying Software License Agreement.
The software is provided free of charge for personal, educational, research and observatory use.
Third-party services and components remain subject to their respective licenses and terms of use.
AstroWeather is an independent project and is not officially endorsed by ASCOM or the supported weather service providers.

## Support

For bug reports, questions or suggestions, use [GitHub Issues](https://github.com/abrosio/AstroWeather/issues). Please include the AstroWeather version, Windows version, selected weather source and a description of the problem. Remove API keys and other private credentials from screenshots or logs before sharing them.

## Developer

Designed and developed by **Antonino Brosio – ABObservatory**.

Thanks to the ASCOM Initiative, the STARS4ALL TESS project and the developers of the supported weather services and astronomical applications.

Copyright © 2026 Antonino Brosio. All rights reserved.
