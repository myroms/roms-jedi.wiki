<img width="824" alt="image" src="https://github.com/user-attachments/assets/aae41a4c-94b4-4007-bddc-06ad94d28337">

The following diagram shows the observations used to test the **ROMS-JEDI** interface with the default **WC13** application:

<img width="915" alt="image" src="https://github.com/user-attachments/assets/762badd9-d905-4cdc-a130-2188f45cb0ba">

## IODA Observation Files:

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

## Native to IODA Conversion:

The following Matlab [scripts](https://github.com/myroms/roms-jedi/tree/develop/tools/matlab)
**`create_ioda_obs.m`** and **`roms2ioda.m`** can be used to convert **ROMS** native **4D-Var** observations
into **`IODA`-2** NetCDF-4 files. For example:
``` matlab
ObsData = 'WC13/data/wc13_obs_20040103.nc';
HisName = 'WC13/Forward/r06/wc13_roms_his_20040103.nc';

roms2ioda(ObsData, HisName, 'wc13', '20040103');

*** Creating observations file:  wc13_adt_20040103.nc4
*** Writing  observations file:  wc13_adt_20040103.nc4
 
*** Creating observations file:  wc13_sst_20040103.nc4
*** Writing  observations file:  wc13_sst_20040103.nc4
 
*** Creating observations file:  wc13_temp_20040103.nc4
*** Writing  observations file:  wc13_temp_20040103.nc4
 
*** Creating observations file:  wc13_ptemp_20040103.nc4
*** Writing  observations file:  wc13_ptemp_20040103.nc4
```
> [!NOTE]
> The script roms2ioda.m splits the native observation into multiple **NetCDF-4** files per 
observation type as required by **JEDI** building blocks.

The **IODA** file for temperature has the following **NetCDF-4** schema:

``` c
% ncdump -h wc13_temp_20040103.nc4
netcdf wc13_temp_20040103 {
dimensions:
	Location = 168 ;
	nvars = 1 ;
variables:
	int Location(Location) ;
		Location:suggested_chunck_dim = 168 ;
	int nvars(nvars) ;
		nvars:suggested_chunck_dim = 100 ;

// global attributes:
		:_ioda_layout = "ObsGroup" ;
		:_ioda_layout_version = 3 ;
		:odb_version = 1 ;
		:date_time = 2004010300. ;
		:datetimeReference = "2004-01-03T00:00:00Z" ;
		:description = "Native ROMS 4D-Var observations file converted to IODA" ;
		:sourceFiles = "WC13/Data/wc13_obs_20040103.nc" ;
		:history = "Created from Matlab script: create_ioda_obs on Tuesday - February 14, 2023 - 12:10:5.781 PM" ;

group: MetaData {
  variables:
  	int64 dateTime(Location) ;
  		dateTime:long_name = "elapsed observation time since reference" ;
  		dateTime:units = "seconds since 2004-01-03T00:00:00Z" ;
  	float depth(Location) ;
  		depth:long_name = "observation depth below sea level" ;
  		depth:units = "meter" ;
  		depth:negative = "downwards" ;
  	float latitude(Location) ;
  		latitude:long_name = "observation latitude" ;
  		latitude:units = "degrees_north" ;
  	float longitude(Location) ;
  		longitude:long_name = "observation longitude" ;
  		longitude:units = "degrees_east" ;
  	int provenance(Location) ;
  		provenance:long_name = "observation origin identifier" ;
  		provenance:flag_values = 3, 4, 6 ;
  		provenance:flag_meanings = "XBT_Met_Office CTD_temperature_Met_Office ARGO_temperature_Met_Office" ;
  	int sequenceNumber(Location) ;
  		sequenceNumber:long_name = "observations sequence number" ;
  	string variables_name(nvars) ;
  		variables_name:long_name = "observation UFO/IODA standard name" ;
  		string variables_name:_FillValue = "" ;
  } // group MetaData

group: ObsError {
  variables:
  	float waterTemperature(Location) ;
  		waterTemperature:long_name = "observation error standard deviation" ;
  		waterTemperature:units = "C" ;
  		waterTemperature:coordinates = "longitude, latitude, depth, dateTime" ;
  } // group ObsError

group: ObsValue {
  variables:
  	float waterTemperature(Location) ;
  		waterTemperature:long_name = "observation value" ;
  		waterTemperature:units = "C" ;
  		waterTemperature:coordinates = "longitude, latitude, depth, dateTime" ;
  } // group ObsValue

group: PreQC {
  variables:
  	int waterTemperature(Location) ;
  		waterTemperature:long_name = "observation preset quality control filter identifier" ;
  		waterTemperature:coordinates = "longitude, latitude, depth, dateTime" ;
  } // group PreQC
}
```