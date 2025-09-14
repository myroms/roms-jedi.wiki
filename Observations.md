<img width="824" alt="image" src="https://github.com/user-attachments/assets/aae41a4c-94b4-4007-bddc-06ad94d28337">

The following diagram shows the observations used to test the **ROMS-JEDI** interface with the default **WC13** application:

<img width="915" alt="image" src="https://github.com/user-attachments/assets/762badd9-d905-4cdc-a130-2188f45cb0ba">

## IODA Observation Files

|  Observation Type   |   NetCDF-4/HDF5 File |
|---------------------|----------------------|
| Absolute Dynamic Topography  | wc13_adt_20040103.nc4 |
| ADT single datum             | wc13_adt_single_obs_20040105.nc4 |
| Potential Temperature        | wc13_ptemp_20040103.nc4 |
| Salinity                     | wc13_salt_20040103.nc4 |  
| Sea Surface Temperature      | wc13_sst_20040103.nc4 |	
| SST single datum             | wc13_sst_single_obs_20040105.nc4 |
| _Insitu_ Temperature           | wc13_temp_20040103.nc4 |
| Temperature-Salinity Profile | wc13_TS_20040103.nc4 |
| Surface U-velocity           | wc13_usur_20040103.nc4 |
| Surface V-velocity           | wc13_vsur_20040103.nc4 |
| Surface Currents             | wc13_uv_sur_20040103.nc4  |

## Native to IODA Conversion

Please review the [documentation](https://github.com/myroms/roms-jedi/blob/develop/tools/obs/Readme.md) regarding the **IODA-type** enhanced **NetCDF-4** observation files
and converting a **native ROMS** classic **NetCDF** file into multiple **IODA-type NetCDF-4** files.