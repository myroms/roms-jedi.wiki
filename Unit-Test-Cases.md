<img width="824" alt="image" src="https://github.com/user-attachments/assets/aae41a4c-94b4-4007-bddc-06ad94d28337">

There are several ways to run the **ROMS-JEDI** **`Unit Test Cases`**:

- Run all the available Unit Tests using **ctest**:
  ``` d
  cd build_wc13/roms-jedi                                    !> sub-directory of interface root location
  ctest -N                                                   !> lists all the Unit Tests available
  ctest -E -V get_                                           !> runs all the Unit Tests
  ```
- Run specific Unit Test using **ctest**:
  ``` d
  cd build_wc13/roms-jedi                                    !> sub-directory of interface root location
  ctest -VV -R test_romsjedi_geometry                        !> run geometry Unit Test
  ```
- Run specific Unit Test using **mpirun** to facilitate TotalView debugging:
  ``` d
  cd build_wc13/roms-jedi/test
  mpirun -n 2     ../../bin/romsjedi_hofx.x testinput/hofx_4d.yaml > & log &
  mpirun -n 2 -tv ../../bin/romsjedi_hofx.x testinput/hofx_4d.yaml &
  ```

Currently, the **ROMS-JEDI** has the following **Unit Test Cases**:

| ctest -VV -R | NCPUS       | Executable Command: `mpirun -n NCPUS` |
|--------------|-------------|-------------------------------------|
| **romsjedi_coding_norms** | 2 | NA |
| **test_romsjedi_geometry** | 2 | **`test_romsjedi_geometry`**  _testinput/geometry.yaml_ |
| **test_romsjedi_geometryiterator** | 2 | **`test_romsjedi_geometryiterator`**  _testinput/geometryiterator.yaml_ |
| **test_romsjedi_state** | 2 | **`test_romsjedi_state`** _testinput/state.yaml_ |
| **test_romsjedi_increment** | 2 | **`test_romsjedi_increment`** _testinput/increment.yaml_ |
| **test_romsjedi_model** | 2 | **`test_romsjedi_model`** _testinput/model.yaml_ |
| **test_romsjedi_linearmodel** | 2 | **`test_romsjedi_linearmodel`** _testinput/linearmodel.yaml_ |
| **test_romsjedi_hofx_3d** | 2 | **`../../bin/romsjedi_hofx3d.x`** _testinput/hofx_3d.yaml_ |
| **test_romsjedi_hofx_4d** | 2 | **`../../bin/romsjedi_hofx4d.x`** _testinput/hofx_4d.yaml_ |
| **test_romsjedi_makeobs** | 2 | **`../../bin/romsjedi_hofx4d.x`** _testinput/makeobs.yaml_ |
| **test_romsjedi_makeobs_perturbed** | 2 | **`../../bin/romsjedi_hofx4d.x`** _testinput/makeobs_perturbed.yaml_ |
| **test_romsjedi_diffstates** | 2 | **`../../bin/romsjedi_diffstates.x`** _testinput/diffstates.yaml_ |
| **test_romsjedi_forecast_roms** | 12 | ✅ **`../../bin/romsjedi_forecast.x`** _testinput/forecast_roms.yaml_ |
| **test_romsjedi_bump_parameters_cor_nicas** | 2 | ✅ **`../../bin/romsjedi_error_covariance_toolbox.x`** _testinput/parameters_bump_cor_nicas.yaml_ |
| **test_romsjedi_bump_parameters_cor_nicas_max** | 12 | ✅ **`../../bin/romsjedi_error_covariance_toolbox.x`** _testinput/parameters_bump_cor_nicas_max.yaml_ |
| **test_romsjedi_parameters_diffusion** | 2 | ✅ **`../../bin/romsjedi_error_covariance_toolbox.x`** _testinput/parameters_diffusion.yaml_ |
| **test_romsjedi_bump_loc_parameters_cor_nicas** | 2 | ✅ **`../../bin/romsjedi_error_covariance_toolbox.x`** _testinput/parameters_bump_loc_cor_nicas.yaml_ |
| **test_romsjedi_bump_loc_parameters_cor_nicas_max** | 12 | ✅ **`../../bin/romsjedi_error_covariance_toolbox.x`** _testinput/parameters_bump_loc_cor_nicas_max.yaml_ |
| **test_romsjedi_dirac_cov_nicas** | 2 | **`../../bin/romsjedi_error_covariance_toolbox.x`** _testinput/dirac_cov_nicas.yaml_ |
| **test_romsjedi_ens_perturbations** | 12 | ✅ **`../../bin/romsjedi_ens_pert.x`** _testinput/ens_perturbation.yaml_ |
| **test_romsjedi_ens_mean_variance** | 2 | **`../../bin/romsjedi_ens_mean_variance.x`** _testinput/ens_mean_variance.yaml_ |
| **test_romsjedi_ens_recenter** | 2 | **`../../bin/romsjedi_ens_recenter.x`** _testinput/ens_recenter.yaml_ |
| **test_romsjedi_ens_hofx** | 6 | **`../../bin/romsjedi_ens_hofx.x`** _testinput/ens_hofx.yaml_|
| **test_romsjedi_dirac_ens_cov_nicas** | 2 | **`../../bin/romsjedi_error_covariance_toolbox.x`** _testinput/dirac_ens_cov_nicas.yaml_ |
| **test_romsjedi_3dvar_zeroObs** | 2 | 🌎 **`../../bin/romsjedi_var.x`** _testinput/3dvar_zeroObs.yaml_ |
| **test_romsjedi_3dvar_singleObs** | 2 | 🌎 **`../../bin/romsjedi_var.x`** _testinput/3dvar_singleObs.yaml_ |
| **test_romsjedi_3dfgat_singleObs** | 2 | 🌎 **`../../bin/romsjedi_var.x`** _testinput/3dfgat_singleObs.yaml_ |
| **test_romsjedi_4dfgat_singleObs** | 2 | 🌎 **`../../bin/romsjedi_var.x`** _testinput/4dfgat_singleObs.yaml_ |
| **test_romsjedi_3dvar_primal** | 2 | 🌎 **`../../bin/romsjedi_var.x`** _testinput/3dvar_primal.yaml_ |
| **test_romsjedi_3dvar_dual** | 2 | 🌎 **`../../bin/romsjedi_var.x`** _testinput/3dvar_dual.yaml_ |
| **test_romsjedi_3dfgat_primal** | 2 | 🌎 **`../../bin/romsjedi_var.x`** _testinput/3dfgat_primal.yaml_ |
| **test_romsjedi_3dfgat_dual** | 2 | 🌎 **`../../bin/romsjedi_var.x`** _testinput/3dfgat_dual.yaml_ |
| **test_romsjedi_4dfgat_primal** | 2 | 🌎 **`../../bin/romsjedi_var.x`** _testinput/4dfgat_primal.yaml_ |
| **test_romsjedi_4dfgat_dual** | 2 | 🌎 **`../../bin/romsjedi_var.x`** _testinput/4dfgat_dual.yaml_ |
| **test_romsjedi_3denvar_nofgat_primal** | 2 | 🌎 **`../../bin/romsjedi_var.x`** _testinput/3denvar_nofgat_primal.yaml_ |
| **test_romsjedi_3denvar_nofgat_dual** | 2 | 🌎 **`../../bin/romsjedi_var.x`** _testinput/3denvar_nofgat_dual.yaml_ |
| **test_romsjedi_3denvar_4dfgat_primal** | 2 | 🌎 **`../../bin/romsjedi_var.x`** _testinput/3denvar_4dfgat_primal.yaml_ |
| **test_romsjedi_3denvar_4dfgat_dual** | 2 | 🌎 **`../../bin/romsjedi_var.x`** _testinput/3denvar_4dfgat_dual.yaml_ |
| **test_romsjedi_3dhyb_nofgat_primal** | 2 | 🌎 **`../../bin/romsjedi_var.x`** _testinput/3dhyb_nofgat_primal.yaml_ |
| **test_romsjedi_3dhyb_nofgat_dual** | 2 | 🌎 **`../../bin/romsjedi_var.x`** _testinput/3dhyb_nofgat_dual.yaml_ |
| **test_romsjedi_3dhyb_4dfgat_primal** | 2 | 🌎 **`../../bin/romsjedi_var.x`** _testinput/3dhyb_4dfgat_primal.yaml_ |
| **test_romsjedi_3dhyb_4dfgat_dual** | 2 | 🌎 **`../../bin/romsjedi_var.x`** _testinput/3dhyb_4dfgat_dual.yaml_ |
| **test_romsjedi_4dvar_singleObs_bump** | 12 | 🌎 **`../../bin/romsjedi_var.x`** _testinput/4dvar_singleObs_bump.yaml_ |
| **test_romsjedi_4dvar_singleObs_diffusion** | 12 | 🌎 **`../../bin/romsjedi_var.x`** _testinput/4dvar_singleObs_difussion.yaml_ |
| **test_romsjedi_4dvar_bump** | 12 | 🌎 **`../../bin/romsjedi_var.x`** _testinput/4dvar_bump.yaml_ |
| **test_romsjedi_4dvar_diffusion** | 12 | 🌎 **`../../bin/romsjedi_var.x`** _testinput/4dvar_diffusion.yaml_ |
| **test_romsjedi_letkf_solver** | 2 | 🌎 **`../../bin/romsjedi_letkf.x`** _testinput/letkf_solver.yaml_ |
| **test_romsjedi_letkf_splitObserver** | 2 | 🌎 **`../../bin/romsjedi_letkf.x`** _testinput/letkf_splitObserver.yaml_ |
| **test_romsjedi_letkf_splitSolver** | 2 | 🌎 **`../../bin/romsjedi_letkf.x`** _testinput/letkf_splitSolver.yaml_ |
| **test_romsjedi_letkf_3dhyb** | 2 | 🌎 **`../../bin/romsjedi_var.x`** _testinput/letkf_3dhyb.yaml_ |

The **Unit Tests** marked with ✅ are the minimum set of algorithms needed to execute any of the 🌎 data assimilation cases individually.