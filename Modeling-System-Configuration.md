## Forward Model and Forcing

### Domain and Bathymetry
<table align="right" border-width="0px !important">
  <tr border-width="0px !important">
    <td border-width="0px !important">
      <img align="right" width="341" height="288" alt="image" src="https://github.com/user-attachments/assets/5e28977a-8f5e-4aa4-96f1-0772c52a1488" />
      <br>
      <p align="center"> <b>Figure 1:</b> ECCOFS model domain </p>
    </td>
  </tr>
</table>

The ECCOFS model domain is shown in Figure 1. The forecast model grid has uniform resolution of 3 km in a Lambert Conformal Projection. The bathymetry is adapted from GEBCO (2023), with selected edits to achieve stability of the ROMS model in regions of complex or steep topography, and at the perimeter to match the bathymetry of the Copernicus ocean forecast system that sets the open boundary conditions. ROMS uses a bathymetry-following, vertically stretched coordinate system that in ECCOFS is configured with 50 levels, giving near-surface vertical resolution of 0.1 m, 1.5 m and 5 m in water depths of 5 m, 100 m, 5000 m, respectively. 

### Meteorological forcing

The meteorological forcing data are marine boundary layer conditions (air temperature, humidity, pressure), net shortwave radiation, and downward longwave radiation at 1-hourly intervals from the NWS High Resolution Rapid Refresh (HRRR) 4-km, 48-hour forecast for the northwest Atlantic Ocean, Gulf of Mexico and western Caribbean Sea. The HRRR domain is indicated by the green grid outline in Figure 2. In regions beyond the HRRR domain, and in forecast days 3 to 5, the NWS GFS (Global Forecast System) forecast is adopted. The data are accessed daily from the AWS Open Data Registry. ROMS computes air-sea fluxes of heat and momentum from the marine boundary data and ocean temperature using the COARE3.5 bulk fluxes algorithm (Edson et al. 2013).

<img width="354" height="288" alt="image" src="https://github.com/user-attachments/assets/d38ccae7-d331-49fd-948e-3485207fa79b" />
<br><figcaption><b>Figure 2:</b> National Weather Service operational meteorological model domains</figcaption>

### Solar radiation absorption and Jerlov water type

The ROMS Wtype parameter selects amongst a set of coefficients that define the double exponential profile for shortwave radiation absorption calculated by Paulson and Simpson's (1977) fit to the data of Jerlov (1976). (See https://www.myroms.org/wiki/Jwtype.)

We have adopted a spatially varying classification of water type based on the diffuse attention coefficient at 490 nm (Kd490) computed from 10 years (2008-2017) of monthly mean VIIRS satellite imagery computed by Melin et al. (2026). The classification follows the approach of Mirabal et al. (2025), with two adjustments in shallow coastal regions:

* ECCOFS team experience with inner shelf modeling finds that Jerlov III turbid coastal waters (ROMS Wtype = 5) are better treated as Jerlov II (ROMS Wtype 4) in models of the resolution used here. Accordingly, where the conversion of Kd490 to Jerlov water type (Mirabel's Table S2) indicates Jerlov III (ROMS Wtype 5) these regions are set to Jerlov II coastal ocean transition waters (ROMS wtype 4). This principally affects the estuaries of the northeast and the Texas-Louisiana shelf.
* In tropical island reef environments adjacent to very clear oligotrophic waters, standard blue-green ratio algorithms for Kd490 are upset by seafloor reflection from bright carbonate sediments that is misinterpretted as water column scattering by suspended matter (Reichstetter et al. 2015). Accordingly, in coastal Bahamas, Cuba, Jamaica, Hispaniola and Puerto Rico, Kd490 derived Jerlov III and II (ROMS Wtype 5 and 4) are set Jerlov IB offshore waters (Wtype 3), and Jerlov IB is set to Jerlov IA open ocean, low productivity waters (ROMS Wtype 2). The resulting map of ROMS water type classification is shown below. 

<img width="341" height="282" alt="image" src="https://github.com/user-attachments/assets/f89c49d8-0fac-4bfe-a0f7-edec820e928b" />
<br><figcaption><b>Figure 2:</b> 
Jerlov WTYPE based on decade 2008-2017 mean VIIRS Kd490 from Melin, F., 2026, doi: 10.2905/JRC.0JEA4HR, matched to water type classification validated for Gulf of Mexico by Mirabel et al., 2025, https://doi.org/10.1016/j.rsase.2025.101695, with coastal modifications.
</figcaption>

### Boundary conditions

Sub-tidal frequency open boundary conditions are drawn from the Copernicus Marine Service Global Ocean Physics Analysis and Forecast (Figure 3) (version GLOBAL_ANALYSISFORECAST_PHY_001_024) that assimilates, via a reduced order Kalman filter, temperature and salinity (from profiling floats), satellite sea surface temperature (the ODYSSEA L3S analysis), satellite sea level (AVISO gridded anomalies plus CNES MDT), and World Ocean Atlas (WOA) climatology (below 2000 m). A 10-day forecast is available at 1/12<sup>o</sup> longitude/latitude resolution and 50 vertical layers, updated weekly. The Copernicus model does not include tides, so the data are augmented by boundary harmonic barotropic tidal forcing from the Oregon State University TPXO analysis that supports the NOAA/NASA altimeter missions (Egbert and Erofeeva, 2002). Twelve harmonic constituents are used, adjusted for the 18.6-year nodal cycle. Luni-solar gravitational tide generating forces for 7 constituents are imposed in the ECCOFS domain interior.

<img width="460" height="288" alt="image" src="https://github.com/user-attachments/assets/ed62ff95-d66d-4924-96a2-5a8abce02c78" />
<br><figcaption><b>Figure 3:</b> Copernicus Marine Service Global Ocean Physics Analysis and Forecast</figcaption>

### Rivers
Daily average forecast river discharge data are provided by the Global Flood Awareness System (GloFAS) river routing model applied to ECMWF global precipitation (Harrigan et al. 2020). GloFAS points with annual mean discharge exceeding 50 m<sup>3</sup> s<sup>-1</sup> were configured as river point sources for ECCOFS (Figure 4).

<img width="306" height="288" alt="image" src="https://github.com/user-attachments/assets/83ce7f54-b25c-4dff-aaa2-17fc40e2bc66" />
<br><figcaption><b>Figure 4:</b> River point sources in ECCOFS selected from the GloFAS </figcaption>

## Data assimilation methodology

### Mixed resolution 4DVAR

The objective for forecast model horizontal resolution was that it should be at least submesoscale admitting, which can be achieved with an approximately 3-km grid spacing because the first baroclinic Rossby radius is some 30 km or more throughout most of the model domain. A 3-km mesh is adequate for representing key topographic features of the ECCOFS coastal ocean principal islands and passages.

However, experience with WCOFS Ð whose domain is only one fourth the size of ECCOFS Ð is that 3-km resolution is not feasible for real-time operational 4D-Var DA. Recognizing that oceanic conditions that can be meaningfully constrained by existing observing networks have length scales much greater than 3 km, we developed a Mixed Resolution assimilation approach wherein the ocean forecast is computed on the 3-km grid, but the iterations of the Tangent Linear (TL) and Adjoint (AD) model inner loops of 4D-Var are computed on a lower resolution (6-km) grid that demands much less time for execution. The resolutions of the respective grids in the region of The Bahamas islands are illustrated in Figure 5. The fine-to-coarse grid mapping is by simple decimation. Upon convergence of TL/AD iterations, the anomaly increments in ocean model state on the 6-km grid are smoothed on the scale of the background error covariance are interpolated to the 3-km grid (with extrapolation at the coast) to initialize the new nonlinear model forecast. Resolved ocean submesoscale features in the prior analysis are carried forward to the new forecast.

<img width="684" height="288" alt="image" src="https://github.com/user-attachments/assets/85745a6f-f17c-4a3c-909e-e35f8b8b511d" />
<br><figcaption><b>Figure 5:</b> Bathymetry and land-sea mask in The Bahamas region of the ECCOFS domain for, left: 6-km coarse grid used for 4D-Var inner loop iterations of the Tangent Linear and Adjoint Models, and right: 3-km fine resolution grid on which the nonlinear model forecast is computed. </figcaption>

### Background error covariance

The background-error covariance matrix **B**, associated with the control vector in data assimilation, is computationally prohibitive to calculate and store. However, direct access to the entire matrix is unnecessary, as its spreading and smoothing effects can be effectively simulated using spatial convolution operators. In **ROMS**, the **B** matrix is factorized according to Weaver and Courtier (2001) as follows:

$$ \boldsymbol{B = K_{b} \Sigma C \Sigma{^T} {K_{b}}^{T}} $$

Here, $\boldsymbol{K_b}$ represents the balanced components of the background error, $\boldsymbol{\Sigma}$ denotes the diagonal matrix of standard deviations, and $\boldsymbol{C}$ is the correlation matrix.

Spreading is commonly modeled using pseudo-diffusion operators in the spatial correlation space, as outlined by Weaver and Coutier (2001), Weaver and Mirouze (2013), and Weaver et al. (2016, 2018). In these models, the diffusion coefficient, $\kappa$, is proportional to the square of the correlation length scale, $L^2$, as follows:

$$ {\delta\eta\over\delta{s}} - \nabla(\kappa\nabla\eta) = 0$$

In this equation, $s$ denotes a dimensionless pseudo-time and $\kappa > 0$ is a diffusion coefficient with units of length squared (Daley, 1992). According to Weaver and Mirouze (2013), **explicit** solutions approximate Gaussian correlation functions, whereas **implicit** solutions encompass a wider class of Matérn correlation functions, described by: 

$$ C_{d}(r) = {{2^{1-\nu}}\over{\Gamma(\nu)}} {\left({{r}\over{L}}\right)^{\nu}} {K_{\nu}} \left({{r}\over{L}}\right) $$

where $L$ is a length scale parameter, $\Gamma(\nu)$ is a gamma function, $K_{\nu}$ is the modified Bessel function of the
2nd kind of order $\nu$, and $r$ is the distance between two points.  The discretized two-dimensional, **implicit** diffusion equation after $M$ iterations is expressed as:

$$ {\eta(x,y,0)} = {{\left( 1 - \nabla\kappa\nabla\right)}^{M}} {\eta(x,y,M)} $$

The solutions are related to the Matérn function by $M = \nu + d/2$, where $d$ denotes the spatial dimension, with $d=2$ in the two-dimensional case and $\kappa = {L^2}$.  The Daley (1992) length scale, $D = {\left( -d /{\nabla^2} {C_d} {|_{r=0}}\right) ^{1/2}}$, is commonly used to characterize the scale of the correlation function. For **isotropic** correlation functions (where $\kappa$ is constant), ${D^2} = (2M-d-2)\kappa$ establishes the relationship between the Daley length scale and the scale factor $L = {\kappa^{1/2}}$.  For **anisotropic** correlations, $\boldsymbol{\kappa}$ is a diffusion tensor, and a Daley tensor $\boldsymbol{D}$ is defined as $\boldsymbol{D} = (2M-d-2) \boldsymbol{\kappa}$, with the elements of $\boldsymbol{D}$ representing squared length scales.

A square root factorization of the correlation matrix $\boldsymbol{C}$ is employed to maintain symmetry despite rounding errors,

$$ \boldsymbol{ C = \Lambda {\mathcal{L}^{1/2}} {W^{-1}} {\mathcal{L}^{T/2}} \Lambda } $$

In this context, $\boldsymbol{\Lambda}$ is a diagonal matrix of the normalization factors ensuring that $\boldsymbol{C}$ ranges $\pm 1$, $\boldsymbol{\mathcal{L}}$ represents the matrix obtained by solving the linearized diffusion operator, and $\boldsymbol{W}$ is a diagonal matrix corresponding to the grid cell area or volume. For two-dimensional correlation functions in **ROMS**, $M$ must be **even** and **greater** than two, due to square-root convolutions that iterate for only **half** $M$ steps in the tangent linear $\boldsymbol{\mathcal{L}^{1/2}}$ and adjoint $\boldsymbol{\mathcal{L}^{T/2}}$ diffusion operators. For $M\geq 10$, the correlation function approaches a Gaussian (asymptotic limit) and matches the **explicit** solution of the diffusion equation, which is the current default model for **B** in **ROMS**.

Within **ROMS**, **B** can be represented using either a multi-scale or a mono-scale approach. The multi-scale formulation expresses **B** as a linear combination of distinct spatial scales, enabling the representation of both broad structures and fine-scale features, and reducing scale aliasing in the data assimilation cost function (Weaver et al., 2016). In contrast, the mono-scale formulation employs a single scale. The multi-scale approach employs an **implicit** horizontal pseudo-diffusion operator, implemented via a Lanczos formulation of the Conjugate Gradient (**CG**) and Chebyshev Iterations (**CI**) solvers, whereas the mono-scale default method employs an **explicit** horizontal algorithm. The **CG** solver computes the Ritz extrema eigenvalues required by the **CI** algorithm, which remain invariant for a fixed application grid and a given value of $\kappa$. Consequently, estimates can be precomputed and stored. The **CG** algorithm is initialized with random vectors when computing the computationally intensive normalization factors, $\boldsymbol{\Lambda}$. Error correlations are treated as separable in the horizontal and vertical directions. The vertical diffusion operator remains **implicit** in both approaches. The multi-scale algorithm is activated using the **MULTI_SCALE_B** option.

The multi-scale concept, represented as $\boldsymbol{B = \sum_{i}^{ns} {W_i} {B_i}}$, involves a weighted sum of $\boldsymbol{B_i}$ values across multiple $\boldsymbol{ns}$ scales. In practice, two or more different scales are combined. The weight coefficients are required to sum to unity, $\boldsymbol{\sum_{i}^{ns} {W_i}= 1}$.

An advantage of the implicit, horizontal multi-scale operator is its ability to accommodate spatially varying correlation length scales for the $\kappa$-diffusion coefficient tensor. A horizontal map of isotropic or anisotropic correlations can be specified and imported from an input NetCDF file when the **NONUNIFORM_SCALES** option is activated.

For ECCOFS, we are experimenting with scaling the **B** spreading and smoothing in proportion to the local Rossby radius.

<img width="389" height="288" alt="image" src="https://github.com/user-attachments/assets/752d6811-7b80-433d-8a04-2a16f2095f70" />
<br><figcaption><b>Figure 6:</b> First baroclinic Rossby radius (km) </figcaption>

### Background error Quality Control

We use the ROMS background error quality control (BGQC) method to screen out errant observations that have not been flagged by the observing systems directly. Where the difference between a new observation and the prior forecast is more than a few standard deviations of the climatological mesoscale variance, the observation is flagged and excluded from assimilation. 


