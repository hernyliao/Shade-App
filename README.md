# Shade Map

A Python desktop prototype that visualizes buildings, streets, and estimated building shadows for a selected location, date, and time.

I built this project to explore how real-world geographic data and the sun's position could be combined to visualize shade in a neighborhood. It turns building footprints and height measurements stored in JSON into a map rendered with Pygame.

## Features

- Load building footprints, building heights, and street geometry from local geographic JSON files.
- Calculate solar altitude and azimuth with Pysolar for a specified date, time, and location.
- Estimate shadow offsets from building height and solar position.
- Display buildings, shadow polygons, and streets in an interactive map with keyboard panning and zooming.
- Highlight two randomly chosen buildings and their associated nearest streets, based on distance to street vertices.
- Filter larger building and street datasets to a neighborhood bounding box using separate preprocessing scripts.

## How it works

1. **Load geographic data:** `data.py` and `streets.py` read local JSON files and organize their features into pandas DataFrames.
2. **Calculate solar position:** `sun.py` uses Pysolar to calculate solar altitude and azimuth for the configured timestamp and a location derived from the building dataset.
3. **Estimate shadows:** Building heights and solar altitude determine an approximate offset magnitude using `height / tan(altitude)`. The code translates footprint vertices using a direction derived from solar azimuth.
4. **Render the map:** `main.py` scales geographic coordinates to an 800 × 800 Pygame window and draws the building, shadow, and street layers.

This is an exploratory visualization. Shadow geometry and geographic distance conversions are simplified; the output has not been validated as an accurate physical simulation.

## Project files

| File | Role |
| --- | --- |
| `main.py` | Application setup, rendering, keyboard controls, and configuration |
| `sun.py` | Solar-position calculations and estimated shadow geometry |
| `data.py` | Building-data loading and normalization |
| `streets.py` | Street-data loading and normalization |
| `get_closest_street.py` | Building center estimates and nearest-street-vertex matching |
| `filter.py` | Building-data filtering by geographic bounding box |
| `street_filter.py` | Street-data filtering by geographic bounding box |

## Setup

Use Python 3 in an environment with desktop display support. Install the packages imported by the application:

```bash
python -m pip install pygame numpy pandas pytz pysolar shapely
```

These dependencies are inferred from the source imports. Exact versions from the original working environment have not been recorded, and the setup has not been verified in a fresh environment.

### Required data

Create a `data` folder beside the Python scripts. The default configuration expects:

- `data/Westwood Village_Building_List.json`
- `data/Westwood Village_Street_List.json`

The seven Python source files do not include these datasets. Supply them before running the app. Dataset source links and attribution should be added when the data is published.

Building files must contain a top-level `features` array with these fields:

| Field | Expected content |
| --- | --- |
| `geometry.type` | `Polygon` or `MultiPolygon` |
| `geometry.coordinates` | Longitude/latitude coordinate arrays nested for the geometry type |
| `properties.HEIGHT` | Numeric building height; the shadow calculation assumes feet |
| `properties.ELEV` | Elevation value loaded by the app; currently unused in shadow calculations |

Street files must contain a top-level `features` array. The current filtering and rendering paths expect `MultiLineString`-style coordinates, with `geometry.coordinates`, `properties.stname`, and `properties.zip_r` available for each feature.

### Run

From the project folder:

```bash
python main.py
```

The default view is **Westwood Village at noon on December 23, 2023**, using the `America/Los_Angeles` timezone.

## Configuration

Edit these values in `main.py` to change the location or timestamp:

```python
name = 'Westwood Village'
time = (12, 0)
```

The date and timezone are configured separately:

```python
time_zone = pytz.timezone('America/Los_Angeles')
manual_time = time_zone.localize(
    datetime(2023, 12, 23, time[0], time[1])
)
```

The location name must match both data filenames: `<name>_Building_List.json` and `<name>_Street_List.json`.

Shadows are calculated once at startup. Although the main loop updates an internal time counter, it does not recalculate the shadows. Restart the application after changing the configured timestamp.

## Controls and colors

| Control | Action |
| --- | --- |
| Arrow keys or W/A/S/D | Pan the map |
| `=` / `+` key | Zoom in |
| `-` key | Zoom out |
| Close window | Exit |

Buildings appear light gray, shadows red, and streets green. Selected buildings and associated streets appear blue.

## Preparing neighborhood data

If using the preprocessing scripts, place the full source datasets in:

- `data/Full_Building_List_Compact.json`
- `data/Street Centerline.json`

Set the same neighborhood name and latitude/longitude bounds in `filter.py` and `street_filter.py`, then run:

```bash
python filter.py
python street_filter.py
```

The supplied scripts currently use different names and bounding boxes: `filter.py` uses `Westwood`, while `street_filter.py` uses `Westwood Village`. Align them before generating matching files for the app.

Filtering retains an entire feature when any of its vertices falls inside the bounding box. It does not clip geometry to the boundary or perform a full intersection test.

## Current limitations

- Shadows are translated footprint polygons rather than full projected building silhouettes.
- The conversion from height in feet to latitude/longitude degrees uses a single approximate factor. It does not account for longitude scaling with latitude or terrain.
- The solar-azimuth-to-map-axis conversion needs validation before treating shadow direction as physically accurate.
- Solar position is calculated once using the last processed building location, rather than separately for every building.
- Sunrise, sunset, and nighttime inputs need explicit handling because the shadow-length formula becomes unstable or physically inappropriate near or below the horizon.
- Support for multipart buildings, courtyard holes, and multiple street segments is incomplete. Some multipart inputs may fail in rendering or nearest-street matching.
- Nearest-street matching uses street vertices rather than distance to the complete line geometry. The app does not calculate walking routes or optimize shaded routes.

## What I explored

This project gave me practice working with nested geographic JSON, transforming real-world coordinates for display, combining scientific calculations with an interactive interface, and organizing a Python application across multiple modules.

## Future improvements

- Use a projected coordinate system and validate shadow direction and extent against observed shadows.
- Recalculate shadows when users change the date or time interactively.
- Improve support for complex geometry and malformed or missing input data.
- Add a documented sample dataset, a screenshot, and a reproducible dependency specification.
