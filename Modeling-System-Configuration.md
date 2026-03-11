## Forward Model and Forcing

### Domain and Bathymetry

The ECCOFS model domain is shown in Figure 1. The forecast model grid has uniform resolution of 3 km in a Lambert Conformal Projection. The bathymetry is adapted from GEBCO (2023), with selected edits to achieve stability of the ROMS model in regions of complex or steep topography, and at the perimeter to match the bathymetry of the Copernicus ocean forecast system that sets the open boundary conditions. ROMS uses a bathymetry-following, vertically stretched coordinate system that in ECCOFS is configured with 50 levels, giving near-surface vertical resolution of 0.1 m, 1.5 m and 5 m in water depths of 5 m, 100 m, 5000 m, respectively. 

<img width="341" height="288" alt="image" src="https://github.com/user-attachments/assets/5e28977a-8f5e-4aa4-96f1-0772c52a1488" />




<figure>
  <img width="341" height="288" alt="image" src="https://github.com/user-attachments/assets/5e28977a-8f5e-4aa4-96f1-0772c52a1488" /><br>
  <figcaption><b>Figure 1:</b> ECCOFS model domain</figcaption>
</figure>

### Meteorological forcing

The meteorological forcing data are marine boundary layer conditions (air temperature, humidity, pressure), net shortwave radiation, and downward longwave radiation at 1-hourly intervals from the NWS High Resolution Rapid Refresh (HRRR) 4-km, 48-hour forecast for the northwest Atlantic Ocean, Gulf of Mexico and western Caribbean Sea. In regions beyond the HRRR domain, and in forecast days 3 to 5, the NWS GFS forecast is adopted (Figure 2). The data are accessed daily from the AWS Open Data Registry. ROMS computes air-sea fluxes of heat and momentum from the marine boundary data and ocean temperature using the COARE3.5 bulk fluxes algorithm (Edson et al. 2013).

### Boundary conditions

Sub-tidal frequency open boundary conditions are drawn from the Copernicus Marine Service Global Ocean Physics Analysis and Forecast (Figure 3) (version GLOBAL_ANALYSISFORECAST_PHY_001_024) that assimilates, via a reduced order Kalman filter, temperature and salinity (from profiling floats), satellite sea surface temperature (the ODYSSEA L3S analysis), satellite sea level (AVISO gridded anomalies plus CNES MDT), and World Ocean Atlas (WOA) climatology (below 2000 m). A 10-day forecast is available at 1/12<sup>o</sup> longitude/latitude resolution and 50 vertical layers, updated weekly. The Copernicus model does not include tides, so the data are augmented by boundary harmonic barotropic tidal forcing from the Oregon State University TPXO analysis that supports the NOAA/NASA altimeter missions (Egbert and Erofeeva, 2002). Twelve harmonic constituents are used, adjusted for the 18.6-year nodal cycle. Luni-solar gravitational tide generating forces for 7 constituents are imposed in the ECCOFS domain interior.

### Rivers
Daily average forecast river discharge data from the Global Flood Awareness System (GloFAS) (Harrigan et al. 2020) is applied at some 100 coastal points (Figure 4) where annual mean discharge in GloFAS exceeds 50 m<sup>3</sup> s<sup>-1</sup>.

## Data assimilation methodology

### Mixed resolution 4DVAR

The objective for forecast model horizontal resolution was that it should be at least submesoscale admitting, which can be achieved with an approximately 3-km grid spacing because the first baroclinic Rossby radius is some 30 km or more throughout most of the model domain. A 3-km mesh is adequate for representing key topographic features of the ECCOFS coastal ocean principal islands and passages.

However, experience with WCOFS Ð whose domain is only one fourth the size of ECCOFS Ð is that 3-km resolution is not feasible for real-time operational 4D-Var DA. Recognizing that oceanic conditions that can be meaningfully constrained by existing observing networks have length scales much greater than 3 km, we developed a Mixed Resolution assimilation approach wherein the ocean forecast is computed on the 3-km grid, but the iterations of the Tangent Linear (TL) and Adjoint (AD) model inner loops of 4D-Var are computed on a lower resolution (6-km) grid that demands much less time for execution. The fine-to-coarse grid mapping is by simple decimation. Upon convergence of TL/AD iterations, the anomaly increments in ocean model state on the 6-km grid are smoothed on the scale of the background error covariance are interpolated to the 3-km grid (with extrapolation at the coast) to initialize the new nonlinear model forecast. Resolved ocean submesoscale features in the prior analysis are carried forward to the new forecast.

### Background error covariance

ROMS presently models the Background (BG) error covariance (the approximate assumed error in the prior analysis) via a mono-variate explicit pseudo-heat diffusion operator following Weaver and Courtier (2001). This effectively smooths the implicit flow-dependent covariance between state variables embodied in the TL/AD model inner loops. However, no single length scale is appropriate throughout the full model domain. Assuming that the BG covariance scale is proportional to the first baroclinic Rossby radius, Figure 5 shows how much this scale varies within the ECCOFS domain from some 90 km in the low latitude Caribbean Sea to 10 km or less on broad continental shelves.

We have developed an implicit solver for the diffusion operator that allows for a spatially dependent length scale, and are experimenting with scaling the BG error smoothing in proportion to the local Rossby radius.

### Background error Quality Control

We use the ROMS background error quality control (BGQC) method to screen out errant observations that have not been flagged by the observing systems directly. Where the difference between a new observation and the prior forecast is more than a few standard deviations of the climatological mesoscale variance, the observation is flagged


