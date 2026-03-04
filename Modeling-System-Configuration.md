## Forward Model and Forcing

### Domain and Bathymetry

The ECCOFS model domain is shown in Figure 1. The forecast model grid has uniform resolution of 3 km in a Lambert Conformal Projection. The bathymetry is adapted from GEBCO (2023), with selected edits to achieve stability of the ROMS model in regions of complex or steep topography, and at the perimeter to match the bathymetry of the Copernicus ocean forecast system that sets the open boundary conditions. ROMS uses a bathymetry-following, vertically stretched coordinate system that in ECCOFS is configured with 50 levels, giving near-surface vertical resolution of 0.1 m, 1.5 m and 5 m in water depths of 5 m, 100 m, 5000 m, respectively. 

<img width="1024" alt="image" src="https://github.com/user-attachments/assets/e99d23af-bbf2-46ad-a143-f7096d9e792f" />
_Figure 1: ECCOFS model domain_

### Meteorological forcing

The meteorological forcing data are marine boundary layer conditions (air temperature, humidity, pressure), net shortwave radiation, and downward longwave radiation at 1-hourly intervals from the NWS High Resolution Rapid Refresh (HRRR) 4-km, 48-hour forecast for the northwest Atlantic Ocean, Gulf of Mexico and western Caribbean Sea. In regions beyond the HRRR domain, and in forecast days 3 to 5, the NWS GFS forecast is adopted (Figure 2). The data are accessed daily from the AWS Open Data Registry. ROMS computes air-sea fluxes of heat and momentum from the marine boundary data and ocean temperature using the COARE3.5 bulk fluxes algorithm (Edson et al. 2013).

### Boundary conditions

Sub-tidal frequency open boundary conditions are drawn from the Copernicus Marine Service Global Ocean Physics Analysis and Forecast (Figure 3) (version GLOBAL_ANALYSISFORECAST_PHY_001_024) that assimilates, via a reduced order Kalman filter, temperature and salinity (from profiling floats), satellite sea surface temperature (the ODYSSEA L3S analysis), satellite sea level (AVISO gridded anomalies plus CNES MDT), and World Ocean Atlas (WOA) climatology (below 2000 m). A 10-day forecast is available at 1/12<sup>o</sup> longitude/latitude resolution and 50 vertical layers, updated weekly. The Copernicus model does not include tides, so the data are augmented by boundary harmonic barotropic tidal forcing from the Oregon State University TPXO analysis that supports the NOAA/NASA altimeter missions (Egbert and Erofeeva, 2002). Twelve harmonic constituents are used, adjusted for the 18.6-year nodal cycle. Luni-solar gravitational tide generating forces for 7 constituents are imposed in the ECCOFS domain interior.

### Rivers
Daily average forecast river discharge data from the Global Flood Awareness System (GloFAS) (Harrigan et al. 2020) is applied at some 100 coastal points (Figure 4) where annual mean discharge in GloFAS exceeds 50 m<sup>3</sup> s<sup>-1</sup>.