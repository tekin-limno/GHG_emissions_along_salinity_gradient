# GHG_emissions_along_salinity_gradient
Dataset for: Contrasting Greenhouse Gas Emissions in Coastal and Inland Mediterranean Lakes Along a Broad Salinity Gradient

[AnatolianSalineLakes.csv](AnatolianSalineLakes.csv) contains diffusive CH4, CO2, and N2O fluxes from 33 inland and coastal lakes in Türkiye.

## Data dictionary

### Lake identifiers and location

| Column | Unit | Description |
| --- | --- | --- |
| `lakeNo` | — | Unique numeric lake identifier. |
| `lakeName`| — | Lake name as recorded in the CSV. |
| `siteType` | — | Flux sampling setting. All rows are `littoral`. |
| `Basin` | — | Geographic grouping. 
| `BasinType` | — | `Inland` or `Coastal`. |
| `Lat`, `Long` | Decimal degrees | Latitude north and longitude east. |
| `Altitude` | m | Elevation above sea level. |
| `lakeMaxDepth` | m | Maximum lake depth. |
| `sampleDepth` | m | Recorded sampling depth. |

### Field and laboratory measurements

| Column | Unit | Description |
| --- | --- | --- |
| `CH4`, `CO2`, `N2O` | mmol m⁻² d⁻¹ | Diffusive water–air fluxes of methane, carbon dioxide, and nitrous oxide, respectively. Positive values indicate emission to the atmosphere and negative values indicate uptake from the atmosphere. |
| `salinity` | ‰ | Water salinity. |
| `waterTemp` | °C | Water temperature. |
| `AirP` | hPa | Local atmospheric pressure. |
| `AirT` | °C | Air temperature. |
| `DOmg` | mg O₂ L⁻¹ | Dissolved oxygen concentration. |
| `NO3` | µg N L⁻¹ | Combined nitrate and nitrite concentration, expressed as nitrogen. |
| `SRP` | µg P L⁻¹ | Soluble reactive phosphorus concentration. |
| `TN` | µg N L⁻¹ | Total nitrogen concentration in the CSV. Divide by 1,000 to obtain mg N L⁻¹, the units used in the manuscript table. |
| `TP` | µg P L⁻¹ | Total phosphorus concentration. |
| `Chla` | µg L⁻¹ | Chlorophyll-a concentration. |
| `Kd` | m⁻¹ | Diffuse light attenuation coefficient. |
| `doc` | mg C L⁻¹ | Dissolved organic carbon concentration. |
| `Si` | µg L⁻¹ | Total dissolved silica concentration. |
| `Cov` | % | Submerged macrophyte cover. |
| `PVI` | % | Plant volume infested, the percentage of water volume occupied by submerged macrophytes. |
| `windspeed_ms` | m s⁻¹ | Wind speed measured from the boat approximately 1–2 m above the water surface. |

### Calculated gas exchange variables

| Column | Unit | Description |
| --- | --- | --- |
| `U10_ms` | m s⁻¹ | Wind speed standardized to 10 m above the water surface using a logarithmic wind profile and an assumed measurement height of 1.5 m. |
| `k600` | m d⁻¹ | Gas transfer velocity standardized to a Schmidt number of 600, estimated from `U10_ms` using Cole and Caraco (1998). |
| `k.CH4`, `k.CO2`, `k.N2O` | m d⁻¹ | Gas-specific transfer velocities calculated from `k600` using gas-specific Schmidt numbers and an exponent of −0.5. |
| `Ceq.CH4`, `Ceq.CO2`, `Ceq.N2O` | µmol L⁻¹ | Dissolved concentrations at equilibrium with the atmosphere, calculated from gas solubility at the measured water temperature and salinity and corrected for local air pressure and water-vapour pressure. The assumed dry-air mole fractions were 1.91 ppm CH4, 418 ppm CO2, and 335 ppb N2O. |
| `deltaC.CH4`, `deltaC.CO2`, `deltaC.N2O` | µmol L⁻¹ | Estimated dissolved concentration minus the atmospheric equilibrium concentration, calculated as chamber flux divided by gas-specific transfer velocity. |
| `Cwater.CH4`, `Cwater.CO2`, `Cwater.N2O` | µmol L⁻¹ | Reconstructed dissolved concentrations, calculated as `Ceq` plus `deltaC` for each gas. `Cwater.CO2` represents dissolved molecular CO2. |


## Citation

Please cite the associated manuscript when using this dataset.

Yılmaz, G., Ertürk Arı, P., Amorim, C. A., Korkmaz, M., Pacheco, J. P., Davidson, T. A., Audet, J., Karakaya, N., Zhou, Y., Zhou, L., Corman, J. R., Beklioğlu, M., Jeppesen, E., and Özkan, K. *Contrasting Greenhouse Gas Emissions in Coastal and Inland Mediterranean Lakes Along a Broad Salinity Gradient*.
