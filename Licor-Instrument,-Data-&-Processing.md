# Carbon Node LI-720 Carbon Flux Sensor

## Variables
- Carbon Dioxide Flux (FCO2)
- Latent Heat Flux (LE)
- Sensible Heat Flux (H)
- Evapotranspiration (ET)
- 3D Wind (U, V, W)
- Air Temperature (Tair)
- Relative Humidity (RH)
- Barometric Pressure (P)
- Photosynthetically Active Radiation (PAR)

![image](https://github.com/user-attachments/assets/dd926d68-362c-44e7-ac09-73fb82f7426e)

![image](https://github.com/user-attachments/assets/4d79b758-f209-4459-acb4-f7b7ad85e925)

![image](https://github.com/user-attachments/assets/4642e385-1fa0-4a6e-8763-5649594f2348)

## Flux processing step for LI-720 data
- **Raw Data:** U, V, W, Tsonic, TsonicH, CO2, H2O, Tair, Pressure, RH, PAR
- **Remove implausible values:** Large spikes are removed
- **De-spiking:** (Mauder et al, 2013) using Median Absolute Deviation
- **Time align U and V with W:** Using cross covariance between Tsonic and TsonicH
- **Two-Dimensional Rotation:** For tilt correction
- **Compute fast air temperature:** Correct sonic temperature iteratively using mean air temperature
- **Compute fast air molar volume:** Compute Fast H20 mole fraction iteratively using mean RH and analyzer H2O
- **Compute fast mixing ratios:** Using fast molar volume and CO2 and H20 mole fractions
- **Compute covariances:** Covariance between W and H20 and CO2 mixing ratios are computed
- **Frequency response correction:** Massman, 2000, 2001 methodology is implemented
- **Compute turbulence parameters:** Friction velocity, stability parameters and others are computed
- **QA/QC Flags:** Based on Mauder and Foken 2004 (0, 1, 2)

Source: [Li-Cor](https://licor.wistia.com/medias/yt9337zpti?mkt_tok=NjIwLVlGWS01NzUAAAGY4eRMi13qsuYMMjgW48VLRSfqFG2fMau2ZXoRRss5kZOYcfqMK4G8Ko6qT9848la1mUFlczs6WXpezIHTUXKGTgRs-hoGrt0NjMFifJM9TtckuA)

# EddyPro

## Important Tips!🔥
- Process the data seasonally, in case the changes of canopy
- The instrument height is from the ground (not roof)
- The north off-set is with the clock direction
- Tube length just the length of level tube of close path gas analyzer