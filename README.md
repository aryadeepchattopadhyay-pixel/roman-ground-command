# Roman Ground Command (v3.1 First Light)

![Roman Ground Command First Light Workstation](preview3.png)

A lightweight Python telemetry workstation, multi-band Lupton RGB composite engine, and Plain-English Science Translator built for the **Nancy Grace Roman Space Telescope** and its December 2026 First Light data release.

**Roman Ground Command** lets anyone query NASA's MAST archive and official Roman First Light releases on a standard laptop, inspect specific detector coordinates across the `4088 × 4088` Wide Field Instrument (WFI) grid, and read plain-English translations of the underlying astrophysics.

## Official Roman First Light & Live JWST Calibration

### 1. Roman First Light: Carina Nebula Complex (`v3.1`)
While STScI restricts public unauthenticated downloads of raw Level-2 `.asdf` exposures during commissioning, **v3.1** executes a fast 5-second MAST L2 check and automatically ingests NASA/STScI's official Level-4 First Light mosaic (`F062 / F087 / F106 / F129 / F158 / F184`) to run dual-pixel reticle tracking, RGB brightness spread analysis, and local sky ephemeris calculations.

### 2. Live MAST Science Calibration (`HH 901` / JWST `F444W`)

![Live JWST HH 901 Telemetry Output](ROMAN_V3_RGB_HH_901.png)

*Live MAST pipeline run on calibrated JWST NIRCam `F444W` `.fits` science data (`HH 901` in the Carina Nebula), demonstrating detector reticle targeting and WFI-style photon count distribution histograms.*

## Key Features (v3.1 First Light)
- **Automated First Light Mosaic Downlink & Fast MAST L2 Probe:** Queries STScI's MAST REST API with a non-hanging 5-second timeout for public Roman `.asdf` exposures and automatically fetches NASA/STScI's official First Light Level-4 mosaics when commissioning access is restricted.
- **Dual ASDF / FITS / RGB Ingestion & Lupton Compositor:** Loads Roman `.asdf`, JWST/HST `.fits`, and multi-band RGB mosaics, sorting infrared filters by wavelength and blending them with `astropy.visualization.make_lupton_rgb`.
- **Dual-Pixel Reticle Targeter:** Tracks two independent `(X, Y)` coordinates simultaneously across the `4088 × 4088` detector grid to compare target sources against dark interstellar sky baselines.
- **Plain-English Science Translator:** Converts raw signal-to-noise ratios, infrared filter wavelengths, local horizon elevation, and pixel brightness values into human-readable summaries directly inside the GUI.
- **Optional Automated Email Briefings:** Dispatches formatted telemetry reports with attached RGB composites and brightness histograms via SMTP when configured.

## Installation

1. Clone the repository:
   ```bash
   git clone [https://github.com/aryadeepchattopadhyay-pixel/roman-ground-command.git](https://github.com/aryadeepchattopadhyay-pixel/roman-ground-command.git)
   cd roman-ground-command
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

Run the workstation directly with default settings (reports save locally to `reports_live/`):
```bash
python drn_master3.py
```

### Optional Environment Configuration
Customize your observer coordinates, default tracked pixels, or email alerts without modifying the source code:

| Variable | Description | Default |
| :--- | :--- | :--- |
| `ROMAN_STATION_NAME` | Custom header label for your ground station | `ROMAN GROUND COMMAND // GROUND STATION` |
| `ROMAN_STATION_LAT` | Observer latitude in degrees | `0.0` |
| `ROMAN_STATION_LON` | Observer longitude in degrees | `0.0` |
| `ROMAN_STATION_ELEV` | Observer elevation in meters | `0.0` |
| `ROMAN_PX1_X` / `ROMAN_PX1_Y` | Default coordinates for Cyan Reticle (`PX1`) | `2044` / `2044` |
| `ROMAN_PX2_X` / `ROMAN_PX2_Y` | Default coordinates for Gold Reticle (`PX2`) | `1024` / `1024` |
| `ROMAN_PX2_ID` | Optional label or adopted pixel ID tag for `PX2` | *(empty)* |
| `ROMAN_SENDER_EMAIL` | Gmail address for automated telemetry briefings | *(disabled if unset)* |
| `ROMAN_RECIPIENT_EMAIL` | Destination email address for reports | `ROMAN_SENDER_EMAIL` |
| `ROMAN_APP_PASS` | Gmail App Password (or store in `roman_secret.txt`) | *(disabled if unset)* |

## Repository Structure
- `drn_master3.py` — Main Tkinter ground station application, MAST L2 probe, automated NASA First Light mosaic fetcher, RGB compositor, and science translator (`v3.1 First Light`).
- `drn_master2.py` — Previous v2 telemetry release.
- `preview3.png` — v3.1 First Light workstation GUI preview showing the Carina Nebula Complex mosaic, dual-pixel reticles, and RGB brightness histogram.
- `preview2.png` — Previous v3 Beta 2 GUI preview.
- `ROMAN_V3_RGB_HH_901.png` — Live MAST JWST `F444W` calibration render and photon count histogram.
- `requirements.txt` — Required Python packages (`astropy`, `astroquery`, `roman_datamodels`, `matplotlib`, `Pillow`, `numpy`).
