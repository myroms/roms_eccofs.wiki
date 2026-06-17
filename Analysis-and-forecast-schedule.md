## Timing and duration of cycle 

Presently, an ECCOFS 4D-Var analysis is conducted every day using observations aggregated for the proceeding 3 days, and this provides the basis of a new 5-day ocean forecast.  

The control variables of the assimilation are the initial conditions (at day 0 minus 3) and time varying boundary conditions (over 3 days) on the coarse 6-km ECCOFS grid. As noted in the DA configuration description, the 6-km analysis increments are interpolated to the 3-km grid and the nonlinear model is re-run to complete the analysis step. The model state at the end of the analysis interval (notionally at day 0) become the initial conditions for a 5-day forecast on the 3-km grid. This forecast, decimated to the 6-km grid, becomes the background for the next analysis cycle the following day.  

## Forecast and Analysis Outputs

### Browse products at Fathom Science

The web service https://eccofs.fathomscience.com presents a rolling display of the latest data assimilative analysis and 5-day forecast.  

### Outputs in AWS Registry of Open Data

Outputs from the data assimilative real-time system operated by the ECCOFS group are archived by NOAA's Open Data Dissemination (NODD) program in the AWS Registry of Open Data at https://registry.opendata.aws/noaa-nos-eccofs. The outputs are organized in three collections: 

* **AVG**: Daily averages, centered on 12:00 UTC, of all ocean state variables (sea level and 3-D velocity, temperature and salinity), plus net air-sea fluxes of heat and momentum (i.e., wind stress), on the ROMS native horizontal grid at all vertical s-levels. 
* **HIS**: Once daily snapshots (ROMS "History" files) at 00:00 UTC of the ocean state variables (sea level and 3-D velocity, temperature and salinity) and fluxes on the ROMS native horizontal grid at all vertical s-levels. 
* **QCK**: 2-hourly snapshots (ROMS "Quicksave" files) of 2-D variables sea level, depth-averaged velocity (ROMS ubar, vbar), sea surface temperature and sea surface salinity on the ROMS native horizontal grid, plus additional 2-D fields of velocity, temperature and salinity at depths of 2 m, 50 m, and 100 m.

Within the **AVG** and **HIS** collections, the date string encoded in the file name is the start date of the 3-day data assimilation analysis. Filename suffices 0001, 0002 and 0003 denote the 3 days of assimilation _analysis_, whereas suffices 0004 through 0008 denote the 5 days of _forecast_ initialized from the end state of the named analysis cycle. Each file has one day of output. 

For example, on June 15, 2026, observations for the preceding 3 days **June 12**, 13 and 14, will be assimilated and files for this cycle will be denoted eccofs_avg_20260612_000[1,2,3].nc. File eccofs_avg_20260612_0004.nc will be the forecast for June 15, while the subsequent files eccofs_avg_**20260612**_000[5,6,7,8].nc will be the forecasts for June 16, 17, 18 and 19, respectively. In all cases, the **_ocean_time_** variable in each file can be interrogated to determine the correct time coordinate the foe the data in that file. 


### Results

### Derived products

### Skill assessment

### Comparisons to other modeling systems