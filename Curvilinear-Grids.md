# Description

We are having a lot of trouble computing **H(x)** for non-aligned, non-plaid (lon, lat) curvilinear grids in regional **ROMS-JEDI** applications, as illustrated below:

| USEC 3km                         | ECCOFS 3km                   |               
:--------------------------:|:-------------------------:
|<a href="https://github.com/user-attachments/assets/d1015a57-159c-4517-91c9-360143519f62"><img width="400" alt="USEC" src="https://github.com/user-attachments/assets/d1015a57-159c-4517-91c9-360143519f62"></a> | <a href="https://github.com/user-attachments/assets/4a02d52f-c9f3-49c3-bb7f-eec937f6eacf"><img width="400" alt="ECCOFS" src="https://github.com/user-attachments/assets/4a02d52f-c9f3-49c3-bb7f-eec937f6eacf"></a> |

The **H(x)** 3D and 4D operators die suddenly at different places during time-stepping. The error message lacks any information, even when turning on compiler debug flags:

**`mpirun noticed that process rank 0 with PID 0 on node pontus exited on signal 9 (Killed).`**

After a couple of days of debugging, I found why. It is all related to how the **ATLAS**-based **UnstructuredInterpolator** struggles to find the application grid-cell containing the observation due to the non-aligned (lon, lat) grid-cell corners:

<a href="https://github.com/user-attachments/assets/8b627248-d03d-4cdf-8ace-96082ec7bcbd"><img width="800" alt="USEC zoom" src="https://github.com/user-attachments/assets/8b627248-d03d-4cdf-8ace-96082ec7bcbd" /></a>
  
Without an analytical equation for rotated and stretched curvilinear coordinate projections, there is no way for **ATLAS** to identify the grid cell containing the observation for spatial and temporal interpolations needed for the **H(x)** operators. See ATLAS-supported grids:

https://www.myroms.org/atlas-docs/design/grid/

This is one of the most difficult and costly problems in grid geometry, as Constansa Reid (1969) discusses in her book _A Long Way from Euclid_ in her chapter `Where is in and where is out?` Given an observation, **O**, at (lon, lat) locations and a discrete closed polygon, we need to find if **O** is in or outside the closed polygon. It is a binary search where the application grid is successively halved into closed grid segments to speed up the inpolygon function. We could use the **`inpolygon`** function in MATLAB or its equivalent, **`inpoly`**, in Python. We coded such capability in Fortran, but it is inefficient.

https://github.com/myroms/roms/blob/ba5d0701fa9d592f9b36e45154339a9453f08331/ROMS/Utility/interpolate.F#L1013

# What to do?

Since the **ROMS** application grid is a conformal mapping into ($\xi$, $\eta$) coordinates with unit grid spacing, we decided that the input observation data files will contain additional (**x_grid**, **y_grid**, **z_grid**) fractional coordinates of the ($\xi$, $\eta$) rectangle. Their integer values automatically identify the lower-left corner of the (**i**, **j**, **k**) discrete grid cell containing the observation. Thus, the **H(x)** spatial interpolation is trivial and efficient in this type of grid topology. In this conformal system, we also have the curvilinear grid metrics (**dx**, **dy**, **dz**) of the transformation.

Those new coordinates are available in the input **IODA** NetCDF-4 Group **`MetaData`**:
``` nc
group: MetaData {
  variables:
  	int64 dateTime(Location) ;
  		dateTime:long_name = "elapsed observation time since reference" ;
  		dateTime:units = "seconds since 2019-08-27T00:00:00Z" ;
  		dateTime:_FillValue = -2147483643LL ;
  	float depth(Location) ;
  		depth:long_name = "observation depth below sea level" ;
  		depth:units = "meter" ;
  		depth:negative = "downwards" ;
  		depth:_FillValue = 1.e+37f ;
  	float latitude(Location) ;
  		latitude:long_name = "observation latitude" ;
  		latitude:units = "degrees_north" ;
  		latitude:_FillValue = 1.e+37f ;
  	float longitude(Location) ;
  		longitude:long_name = "observation longitude" ;
  		longitude:units = "degrees_east" ;
  		longitude:_FillValue = 1.e+37f ;
 ...
  	float x_grid(Location) ;
  		x_grid:long_name = "observation fractional x-grid location" ;
  		x_grid:valid_min = 0.5 ;
  		x_grid:valid_max = 559.5 ;
  		x_grid:_FillValue = 1.e+37f ;
  	float y_grid(Location) ;
  		y_grid:long_name = "observation fractional y-grid location" ;
  		y_grid:valid_min = 0.5 ;
  		y_grid:valid_max = 241.5 ;
  		y_grid:_FillValue = 1.e+37f ;
  	float z_grid(Location) ;
  		z_grid:long_name = "observation fractional z-grid location" ;
  		z_grid:valid_min = 1.f ;
  		z_grid:valid_max = 50.f ;
  		z_grid:_FillValue = 1.e+37f ;
  } // group MetaData
```

# What new capability needs to be added?

Is there a way to enhance the **IODA/UFO** operators to use the coordinates (**x_grid**, **y_grid**) instead of the (**longitude**, **latitude**) locations?  We could specify such an option in the **`obs space`** block of the YAML file.

The **ATLAS `FunctionSpace`** mesh can be configured with the fractional conformal map coordinates instead of the actual application grid (lon, lat) coordinates. The resulting **ATLAS** grid is regular and plaid. The curvilinear metrics remain the same, with the actual area of the grid cells.   **ROMS-JEDI** configuration uses the **`NodeColums`** ATLAS **`FunctionSpace`**.

Any suggestions and guidelines to solve this issue are greatly appreciated.

> [!NOTE]  
> To test the problem reported here, we modified the grid for the **USEC** 3km application to a **RegularLonLatGrid** (plaid grid), and **H(x)** and single-observation 4D-Var worked. So I am sure the problem stems from what we discussed above.