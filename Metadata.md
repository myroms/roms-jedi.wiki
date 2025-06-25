<img width="824" alt="image" src="https://github.com/user-attachments/assets/004cfe4b-103b-4269-826c-9779b3408cb0" />

## State and Control Variables

The following table shows the **ROMS-JEDI** interface variables:
- **`short_name`:** Internal compact variable names used in debugging reports to avoid verbosity.
- **`io_name`:** Input/Output **NetCDF** variable names.
- **`standard_name`:** Interface variable names used in the code, **GeoVaLs**, **YAML**, and reference files. It provides variable granularity and portability in required nonlinear and linear variable changes. They are defined in **`test/fields_metadata.yaml`**.


|  `short_name` |  `io_name`           |  `standard_name`     |
|---------------|----------------------|----------------------|
| **ssh**       | **zeta**             | **sea_surface_height_above_geoid** |
| **u2docn**    | **ubar**             | **barotropic_sea_water_x_velocity**  _(C-grid)_ |
| **v2docn**    | **vbar**             | **barotropic_sea_water_y_velocity**  _(C-grid)_ |
| **uocn**      | **u**                | **sea_water_x_velocity**  _(C-grid)_ |
|               | **u_sur**            | **sea_water_surface_x_velocity**  _(C-grid)_ |
| **vocn**      | **v**                | **sea_water_y_velocity**  _(C-grid)_ |
|               | **v_sur**            | **surface_sea_water_y_velocity** _(C-grid)_ |
| **uaocn**     | **u_eastward**       | **eastward_sea_water_velocity**  _(A-grid)_ |
|               | **u_sur_eastward**   | **surface_eastward_sea_water_velocity**  _(A-grid)_ |
| **vaocn**     | **v_northward**      | **northward_sea_water_velocity**  _(A-grid)_ |
|               | **v_sur_northward**  | **surface_northward_sea_water_velocity**  _(A-grid)_ |
| **tocn**      | **temp**             | **sea_water_temperature** | 
|               | **temp_sur**         | **sea_surface_temperature** |             
| **socn**      | **salt**             | **sea_water_salinity** |
|               | **salt_sur**         | **sea_surface_salinity** |
|   |
| **DU_avg1**   | **DU_avg1**          | **sea_water_time_average_of_barotropic_x_velocity_flux** |
| **DV_avg1**   | **DV_avg1**          | **sea_water_time_average_of_barotropic_y_velocity_flux** |
| **DU_avg2**   | **DU_avg2**          | **sea_water_correct_barotropic_x_velocity_flux_for_coupling** |
| **DV_avg2**   | **DV_avg2**          | **sea_water_correct_barotropic_y_velocity_flux_for_coupling** |
| **Ktocn**     | **AKt**              | **vertical_diffusion_coefficient_of_temperature_in_sea_water** |
| **Ksocn**     | **AKs**              | **vertical_diffusion_coefficient_of_salinity_in_sea_water** |
| **Kvocn**     | **AKv**              | **vertical_viscosity_coefficient_of_sea_water** |
| **z0ocn_r**   | **z_rho**            | **unvarying_model_level_depth_at_cell_center**  ($\zeta=0$) |
| **zocn_r**    | **z_rho**            | **model_level_depth_at_cell_center**  ($\zeta\neq 0$)|
| **Hzocn**     | **Hz**               | **model_level_thickness_at_cell_center** |

- The **ROMS** kernel uses potential temperature ($\degree\hbox{C}$) and practical salinity scale (unitless) located at the center of the grid cell volume (Arakawa C-grid).