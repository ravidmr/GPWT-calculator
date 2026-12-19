# GPWT Wind Calculator

A lightweight web-based aviation calculator designed to interpolate wind direction and wind speed from Australian Bureau of Meteorology Grid Point Wind and Temperature (GPWT) forecasts.

## Features

- Wind direction and speed interpolation between forecast altitudes.
- Custom cruising altitudes.
- Single or dual GPWT grid point calculations.
- Adjustable weighting between grid points.
- Automatic handling of wind directions crossing 360°/000°.
- Linear and vector-based interpolation methods.
- Visual wind direction compass.
- Mobile-friendly interface.
- Copy calculated wind results.

## How to use

1. Enter the lower and upper GPWT forecast altitudes.
2. Enter your planned cruising altitude.
3. Enter the forecast wind direction and speed for each altitude.
4. Enable the second grid point if required.
5. Review the calculated wind direction and speed.

All wind directions are referenced to true north and wind speeds are expressed in knots.

## Calculation methodology

The calculator uses linear altitude interpolation:

Altitude proportion = (Cruising altitude − Lower altitude) / (Upper altitude − Lower altitude)

Interpolated value = Lower value + (Upper value − Lower value) × Altitude proportion

Wind direction calculations account for the circular nature of compass bearings. Vector-based interpolation is also available.

## Technical information

- HTML, CSS and JavaScript.
- No external dependencies.
- No API keys or account required.
- Compatible with GitHub Pages.
- All calculations are performed locally within the browser.

## Disclaimer

This calculator is an unofficial flight planning aid for educational and general aviation purposes. It is not certified aviation software.

Pilots must independently verify calculations against current official aviation weather forecasts and remain responsible for all flight planning and operational decisions.

## Version history

**v1.0 – December 2026**

Initial release.
