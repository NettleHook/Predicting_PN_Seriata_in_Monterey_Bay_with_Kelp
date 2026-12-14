# Data Sources and Notes

## CUTI and BEUTI data

Time: daily

| Data Type | Download Date | Source | Download Link | License |
| ----- | ----- | ----- | ----- | ------ |
| CUTI | | [NOAA ERDDAP data selector for CUTI data](https://upwell.pfeg.noaa.gov/erddap/griddap/erdCUTIdaily.html) | [Link to download CUTI data csv](https://upwell.pfeg.noaa.gov/erddap/griddap/erdCUTIdaily.htmlTable?CUTI%5B(1988-01-01):1:(2026-09-27T00:00:00Z)%5D%5B(34):1:(39)%5D) | See License 1 |
| BEUTI | | [NOAA ERDDAP data selector for BEUTI data](https://upwell.pfeg.noaa.gov/erddap/griddap/erdBEUTIdaily.html) | [Link to download BEUTI data csv](https://upwell.pfeg.noaa.gov/erddap/griddap/erdBEUTIdaily.htmlTable?BEUTI%5B(1988-01-01):1:(2026-09-27T00:00:00Z)%5D%5B(34.0):1:(39)%5D) | See License 1 |

Preprocessing File: Preprocessing_Upwelling_Indices.ipynb

Downloaded data for latitudes 34-40, but ended up only using data for 37N. According to the white paper for the datasets, the 1 degree bins span +/- 0.5 the named degree. So, 37N actually covers an aggregate representing 36.5N-37.5N, which covers our Monterey and Santa Cruz stations.  
Jacox, M. G., Edwards, C. A., Hazen, E. L., & Bograd, S. J. (2018). Coastal upwelling revisited: Ekman, Bakun, and improved upwelling indices for the U.S. West Coast. Journal of Geophysical Research: Oceans, 123, 7332–7350. <https://doi.org/10.1029/2018JC014187/>

## SST and Salinity Data

Timeframe: Hourly
Obtained temperature data from MBARI's M1 mooring

| Time Range | Download Date | Source | Download Link | License |
| ----- | ----- | ----- | ----- | ------ |
| 1992-01-16 to 2024-06-27 | | [NOAA ERDDAP data selector for historic M1 Mooring Buoy](https://sensors.erddap.caloos.org/erddap/tabledap/m1-mooring-historic-data-montere.html?time%2Csea_water_temperature%2Csea_water_temperature_qc_agg%2Cz&time%3E%3D1992-01-16T19%3A40%3A00Z&time%3C%3D2024-06-27T19%3A30%3A00Z&z%3E%3D-300&z%3C%3D-1) | [Link to download historic M1 Mooring data](https://sensors.erddap.caloos.org/erddap/tabledap/m1-mooring-historic-data-montere.htmlTable?time%2Cz%2Csea_water_practical_salinity%2Csea_water_practical_salinity_qc_agg%2Csea_water_temperature%2Csea_water_temperature_qc_agg&time%3E=1992-01-16T19%3A40%3A00Z&time%3C=2024-06-27T19%3A30%3A00Z&z%3E=-300&z%3C=-1) | See License 2 |
| 2023-12-07 to 2026-11-11 | | [NOAA ERDDAP data selector for M1 Mooring Buoy](https://sensors.erddap.caloos.org/erddap/tabledap/org_mbari_m1.html?time%2Csea_water_temperature%2Csea_water_temperature_qc_agg%2Cz&time%3E%3D2026-11-01T03%3A00%3A00Z&time%3C%3D2026-11-11T03%3A00%3A00Z&z%3E%3D-300&z%3C%3D-1) | [Link to download M1 Mooring data](https://sensors.erddap.caloos.org/erddap/tabledap/org_mbari_m1.htmlTable?time%2Cz%2Csea_water_practical_salinity%2Csea_water_practical_salinity_qc_agg%2Csea_water_temperature%2Csea_water_temperature_qc_agg&time%3E=2023-12-07&time%3C=2026-11-11T03%3A00%3A00Z&z%3E=-300&z%3C=-1) | See License 2 |

Preprocessing File: Preprocessing_temp_salinity.ipynb

Downloaded SST and Salinity data from MBARI's M1 mooring station. Used the historical data for the time range indicated in the table, and the new M1 dataset for the remaining data. During the preprocessing step, defaulted to using the data from the historical dataset for the overlapping dates, so ultimately only data from 2025-06-27 to 2026-11-11 was used from the new M1 dataset.
Downloaded Columns:

- sea_water_practical_salinity (1e-3)
- sea_water_practical_salinity_qc_agg
- sea_water_temperature (degree_Celsius)
- sea_water_temperature_qc_agg

## Station Data

Timeframe: Weekly

| Station | Download Date | Source | Download Link | License |
| ----- | ----- | ----- | ----- | ------ |
| Monterey Wharf | | [NOAA ERDDAP data selector for Monterey Wharf Station](https://erddap.sccoos.org/erddap/tabledap/HABs-MontereyWharf.html) | [Link to download Monterey Wharf Station data](https://erddap.sccoos.org/erddap/tabledap/HABs-MontereyWharf.htmlTable?Location_Code%2Clatitude%2Clongitude%2Cdepth%2CSampleID%2Ctime%2CTemp%2CAir_Temp%2CSalinity%2CChl_Volume_Filtered%2CChl1%2CChl2%2CAvg_Chloro%2CPhaeo1%2CPhaeo2%2CAvg_Phaeo%2CPhosphate%2CSilicate%2CNitrite%2CNitrite_Nitrate%2CAmmonium%2CNitrate%2CDA_Volume_Filtered%2CpDA%2CtDA%2CdDA%2CVolume_Settled_for_Counting%2CAkashiwo_sanguinea%2CAlexandrium_spp%2CDinophysis_spp%2CLingulodinium_polyedra%2CProrocentrum_spp%2CPseudo_nitzschia_delicatissima_group%2CPseudo_nitzschia_seriata_group%2CCeratium_spp%2CCochlodinium_spp%2CGymnodinium_spp%2COther_Diatoms%2COther_Dinoflagellates%2CTotal_Phytoplankton&time%3E=2005-06-03T17%3A10%3A00Z&time%3C=2026-11-01) | See License 1 |
| Santa Cruz Wharf | | [NOAA ERDDAP data selector for Santa Cruz Wharf Station](https://erddap.sccoos.org/erddap/tabledap/HABs-SantaCruzWharf.html) | [Link to download Santa Cruz Wharf Station data](https://erddap.sccoos.org/erddap/tabledap/HABs-SantaCruzWharf.htmlTable?Location_Code%2Clatitude%2Clongitude%2Cdepth%2CSampleID%2Ctime%2CTemp%2CAir_Temp%2CSalinity%2CChl_Volume_Filtered%2CChl1%2CChl2%2CAvg_Chloro%2CPhaeo1%2CPhaeo2%2CAvg_Phaeo%2CPhosphate%2CSilicate%2CNitrite%2CNitrite_Nitrate%2CAmmonium%2CNitrate%2CDA_Volume_Filtered%2CpDA%2CtDA%2CdDA%2CVolume_Settled_for_Counting%2CAkashiwo_sanguinea%2CAlexandrium_spp%2CDinophysis_spp%2CLingulodinium_polyedra%2CProrocentrum_spp%2CPseudo_nitzschia_delicatissima_group%2CPseudo_nitzschia_seriata_group%2CCeratium_spp%2CCochlodinium_spp%2CGymnodinium_spp%2COther_Diatoms%2COther_Dinoflagellates%2CTotal_Phytoplankton&time%3E=2008-01-09T16%3A00%3A00Z&time%3C=2026-11-01) | See License 1 |

Pre-Processing File: Preprocessing_Station_Data.ipynb
Pre-requesites: Preprocessing_Upwelling_Indices.ipynb, Preprocessing_temp_salinity.ipynb

Downloaded Columns:

- Location_Code
- latitude (degrees_north)
- longitude (degrees_east)
- depth (m)
- SampleID
- time (UTC)
- Temp (Sea water temperature, degree_C)
- Air_Temp (Air temperature, degree_C)
- Salinity (Salinity (PSS))
- Chl_Volume_Filtered (mL)
- Chl1 (mg/m3)
- Chl2 (mg/m3)
- Avg_Chloro (mg/m3)
- Phaeo1 (mg/m3)
- Phaeo2 (mg/m3)
- Avg_Phaeo (Avg. Phaeo, mg/m3)
- Phosphate (uM)
- Silicate (uM)
- Nitrite (uM)
- Nitrite_Nitrate (uM)
- Ammonium (uM)
- Nitrate (uM)
- DA_Volume_Filtered (mL)
- pDA (Domoic Acid-pDA, ng/mL)
- tDA (Domoic Acid-tDA, ng/mL)
- dDA (Domoic Acid-dDA, ng/mL)
- Volume_Settled_for_Counting (mL)
- Akashiwo_sanguinea (cells/L)
- Alexandrium_spp (Alexandrium spp., cells/L)
- Dinophysis_spp (Dinophysis spp., cells/L)
- Lingulodinium_polyedra (cells/L)
- Prorocentrum_spp (Prorocentrum spp., cells/L)
- Pseudo_nitzschia_delicatissima_group (cells/L)
- Pseudo_nitzschia_seriata_group (cells/L)
- Ceratium_spp (Ceratium spp., cells/L)
- Cochlodinium_spp (Cochlodinium spp., cells/L)
- Gymnodinium_spp (Gymnodinium spp., cells/L)
- Other_Diatoms (cells/L)
- Other_Dinoflagellates (cells/L)
- Total_Phytoplankton (cells/L)

Kept Columns:

- Location_Code
- time
- latitude
- longitude
- SampleID
- Pseudo_nitzschia_seriata_group
- Temp
- Avg_Chloro
- Total_Phytoplankton
- pDA
- Silicate
- Phosphate

## Kelp Data

Time: quarterly aggregate

Source: [Kelpwatch LandSat Data](https://kelpwatch.org/map?zoom=5.65037&center=-125.01126%2C33.34283&startYear=1984&endYear=2026&timeFilter=all&currentStep=1984.2&kelpSource=landsat)

Download Date: 11/1/2026

Preprocessing File: Preprocessing_Landat.ipynb

Only ended up using landsat readings from 2010-2026, though more was initially downloaded. The preprocessing file Preprocessing_LandSat.ipynb handles the 2010-2026 reduction.

## Licenses

- License 1: The data may be used and redistributed for free but is not intended for legal use, since it may contain inaccuracies. Neither the data Contributor, ERD, NOAA, nor the United States Government, nor any of their employees or contractors, makes any warranty, express or implied, including warranties of merchantability and fitness for a particular purpose, or assumes any legal liability for the accuracy, completeness, or usefulness, of this information.
- License 2: These data may be used and redistributed for free but they are not intended for legal use, since they may contain inaccuracies. For use for publications please reference the Central and Northern California Ocean Observing System (CeNCOOS), the Southern California Coastal Ocean Observing System (SCCOOS), and/or NOAA. Neither the data provider, CeNCOOS, SCCOOS, NOAA, nor the United States Government, nor any of their employees or contractors, makes any warranty, express or implied, including warranties of merchantability and fitness for a particular purpose, or assumes any legal liability for the accuracy, completeness, or usefulness, or this information.
