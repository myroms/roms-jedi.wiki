<img width="824" height="163" alt="image" src="https://github.com/user-attachments/assets/35e1897b-2663-4003-a53e-755e79b6c88d" />

The following instructions provide a step-by-step guide for installing, configuring, compiling, and running the **ROMS-JEDI** generic data assimilation interface. By default, **ROMS-JEDI** is configured for the coarse U.S. West Coast **WC13** application, which is also used in **native ROMS 4D-Var** drivers and adjoint-based algorithms. This guide is intended for advanced users familiar with **ROMS** and data assimilation.

While following these instructions may seem straightforward, like preparing a favorite dish, it's important to note that the algorithms involved are highly complex. A strong understanding and expertise are required to apply them effectively to your **ROMS** application.

The **ROMS-JEDI** interface utilizes the public Joint Effort for Data Assimilation Integration (**JEDI**) framework, a set of model-agnostic building blocks hosted in the Joint Center for Satellite Data Assimilation (**JCSDA**) GitHub repositories. The **JEDI** repositories need not be downloaded since they are cloned during configuration. For more information about **JEDI**, please visit https://www.jcsda.org/jedi-academies.

>[!CAUTION]
> - Before you begin, please ensure that the **Spack-Stack** libraries for either **Intel** or **GNU** compilers are installed on your
> computer. Installing **Spack-Stack** can be complex and requires technical expertise and administrative privileges on your system. It is
> recommended to use a **Linux** workstation, **Linux** cluster, or High-Performance Computing (**HPC**) systems. Installing **Spack-Stack**
> on **macOS** or Windows computers, is challenging. For more information on how to build **Spack-Stack**, please visit
> [ROMS-JEDI Stack/Spack Wiki page](https://github.com/myroms/roms-jedi/wiki/Building-Spack%E2%80%90Stack).
>
> - In our Linux computers at Rutgers University, the **Spack-Stack** can be loaded by executing either (**GNU** or **Intel** compilers):
>
>   - **`% module purge;  module load stack-gcc;    module list`**
>   - **`% module purge;  module load stack-intel;  module list`**
>
>   In our Apple desktops, the command is:
>
>   - **`% module purge;  module load stack-apple-clang;  module list`**
>
> - We strongly encourage users to familiarize themselves with **Git** for source control management. A wealth of online
> information, resources, and instructional videos is available for beginners. We recommend checking out the following 
> [Git Cheat Sheet](https://github.com/myroms/roms-jedi/wiki/Useful-GIT-Commands), highlighting the most important and commonly used commands
> for managing **ROMS** software on **GitHub**.
>
> - Ensure the **MPIRUN** environmental variable is correctly set up in **Spack-Stack** to align with your computer's **MPI** Run-Time
> Environment. This setting is necessary for configuring **ROMS-JEDI** in the main **`CMakeLists.txt`** file.
>
>   - **`% printenv MPIRUN`**
>   - **`% which mpirun`**
>
> - Make sure your computer account is set up to handle **Git** Large File Storage (**LFS**) in your repositories. **Git** is primarily
> optimized for text-based files and can become inefficient with larger binary files, such as **NetCDF** files. Please ensure that your
> **~/.gitconfig** includes the appropriate **git-lfs** configuration for handling large binary files. If this configuration is missing,
> the **ROMS-JEDI** Unit Tests Cases that require input **NetCDF** files will fail due to improper cloning, fetching, or pulling.
> To download a valid version of the **Git LFS** files from the remote GitHub repository, you can run **`git lfs pull`** in the directory
> of this repository, but it will be cumbersome. Additionally, to automatically add the **LFS** filter to your existing **~/.gitconfig**,
> you can use the command **`git lfs install`** from any location on your computer. A sample of the configuration file looks like this:
> 
>    **`% more ~/.gitconf`**
``` d
   [User]
        name = GivenName MiddleName FamilyName
        email = your@email
   [credential]
        helper = cache --timeout=7200
        helper = store --file ~/.my-credentials
   [filter "lfs"]
        clean = git-lfs clean -- %f
        smudge = git-lfs smudge -- %f
        process = git-lfs filter-process
        required = true
```

---

## Instructions: Default Application

1. Download the public **ROMS-JEDI** interface from its GitHub repository (https://github.com/myroms) and place it in your desired root directory, **MyRootDir**.
   ``` d
   % cd MyRootDir                                              !> my MyRootDir is /home/arango/ocean/repository/git
   % git clone https://github.com/myroms/roms-jedi.git         !> it creates the roms-jedi subdirectory)
   % cd roms-jedi                                              !> <interface_dir> sub-directory = <MyRootDir>/roms-jedi
   % ls
   bundle/  cmake/  CMakeLists.txt  docs/	LICENSE  src/  test/  tools/
   ```
2. Configure the **ROMS-JEDI** default application (**WC13**) using the provided **`jedi_config.csh`** or **`jedi_config.sh`** scripts, which provide the appropriate **ecbuild** command to execute. Please check [jedi_config script documentation](https://github.com/myroms/roms-jedi/tree/develop/tools/workflow/Readme.md#jedi-configuration-script-jedi_config) for more details. Creating symbolic links (**ln -s**) to the scripts in the subdirectory **`roms-jedi/tools/workflow`** is advisable so that they can be executed from anywhere in your computer account.
Every time you need to configure and compile, you **must** start with a clean working **`build_*`** and **`Bundle_*`** subdirectories. You can have as **many** of those subdirectories as you like, provided their names are unique.
  >[!CAUTION]
  > If the desired **`build_*`** and **`Bundle_*`** subdirectories generated from the **`jedi_config`** script command exist,
  > it will remove such directories:
  > ``` d
  > % tools/workflow/jedi_config.sh wc13
  >
  > Current directory: /home/arango/ocean/repository/git/myroms-jedi
  >
  > Removing existing sub-directory: Bundle_wc13
  > Created sub-directory: Bundle_wc13
  > Removing existing sub-directory: build_wc13
  > Created sub-directory: build_usec3
  > ```

  >[!NOTE]
  > If you are compiling on one of the Macs, add **`-n 8`** to the **`jedi_config.sh`** command below to help prevent run-time errors (more on later).
   ``` d
   % tools/workflow/jedi_config.sh wc13

   Current directory: /home/arango/ocean/repository/git/roms-jedi

   Created sub-directory: Bundle_wc13
   Created sub-directory: build_wc13

   'bundle/.gitignore' -> 'Bundle_wc13/.gitignore'
   'bundle/CMakeLists.txt' -> 'Bundle_wc13/CMakeLists.txt'

   <><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>
   To configure 'ecbuild' with 'Release' build, you need to type:

   cd build_wc13;
   ecbuild -DMPIEXEC_EXECUTABLE=$MPIRUN -DMPIEXEC_NUMPROC_FLAG="-n" -DPython3_EXECUTABLE="`which python3`" -DCMAKE_BUILD_TYPE=Release ../Bundle_wc13
   <><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>
   ```
   As you can see, the **ecbuild** command is too long to type or remember from memory, which makes this script valuable because we can **copy** and **paste** to configure. Notice that it created the sub-directories **build_wc13** and **Bundle_wc13**. All **JEDI** repositories (framework components) and **ROMS** regular code are cloned from their respective repositories (**develop** branch) and placed in the **Bundle_wc13** directory. The compilation and execution take place in the **build_wc13** sub-directory.


   The **ecbuild** command will clone the required **JEDI** components specified in **`Bundle_wc13/CMakeList.txt`**. For example:

   ``` d
   # Required repositories

   ecbuild_bundle( PROJECT roms       GIT "https://github.com/myroms/roms.git"          BRANCH develop UPDATE )
   ecbuild_bundle( PROJECT oops       GIT "https://github.com/jcsda/oops.git"           BRANCH develop UPDATE )
   ecbuild_bundle( PROJECT vader      GIT "https://github.com/jcsda/vader.git"          BRANCH develop UPDATE )
   ecbuild_bundle( PROJECT saber      GIT "https://github.com/jcsda/saber.git"          BRANCH develop UPDATE )

   ecbuild_bundle( PROJECT gsw        GIT "https://github.com/jcsda/GSW-Fortran.git"    BRANCH develop UPDATE )
   ecbuild_bundle( PROJECT ioda       GIT "https://github.com/jcsda/ioda.git"           BRANCH develop UPDATE )
   ecbuild_bundle( PROJECT ufo        GIT "https://github.com/jcsda/ufo.git"            BRANCH develop UPDATE )

   ecbuild_bundle( PROJECT roms-jedi  SOURCE ../ )
   ```

   The **ecbuild** tool builds, by default, the **RelWithDebInfo** (**-O2 -g**) option for an optimized version with debugging information of **JEDI** and **ROMS-JEDI**, resulting in slower execution. However, for faster and optimized execution, we include the directive
**`-DCMAKE_BUILD_TYPE=Release`** to the **ecbuild** command. For debugging with TotalView, we include the directive instead
**`-DCMAKE_BUILD_TYPE=Debug`**, which is much slower.
   > [!NOTE]
   > If you are compiling on one of the Mac's you will need to replace two files and re-run **`ecbuild`** as shown below:
   ``` d
   cd ../Bundle_wc13
   wget -O oops/src/oops/util/ParallelFieldSetIO.cc https://myroms.org/jedi/mac_corrections/ParallelFieldSetIO.cc
   wget -O ioda/src/engines/ioda/CMakeLists.txt https://myroms.org/jedi/mac_corrections/CMakeLists.txt
   cd ../build_wc13
   ecbuild -DMPIEXEC_EXECUTABLE=$MPIRUN -DMPIEXEC_NUMPROC_FLAG="-n" -DMPIEXEC_NUMPROC=8 -DPython3_EXECUTABLE="`which python3`" -DCMAKE_BUILD_TYPE=Release ../Bundle_wc13
   ```
3. Compile and link with **CMake**. The compilations must be done from the **`roms-jedi/build_wc13`** sub-directory. Notice that we are already at that sub-directory after the configuration step (**2**). Compiling and linking on ten CPUs takes around 27-30 minutes.
   ``` d
   % make -j 10
   ```
  > [!NOTE]
  > If you are running on **`fedallah`** or **`tashtego`**, it is highly recommended that you move your build directory to **`/scratch`** after **`make`** completes, since there is a 60-second delay for **every file you write** if you write to your home directories. Remember to replace **`<username>`** below with your DMCS username.
  > ```
  > mkdir /scratch/<username>
  > mv build_wc13 /scratch/<username>
  > ln -s /scratch/<username>/build_wc13
  > ```
4. Execute **ROMS-JEDI `Unit Tests`**. By default, the **WC13** application is set to run on **2** MPI tasks, except for time-consuming algorithms, which utilize **12** tasks to speed up computations. It includes tests such as forecasts, ensembles, background error covariance training, and **4D-Var** algorithms. Please have a look at the following 
[ROMS-JEDI Wiki Page](https://github.com/myroms/roms-jedi/wiki/Unit-Test-Cases) for details. There are two ways to run the **Unit Tests**:
  > [!NOTE]
  > If you compiled on one of the Macs using the **`-n 8`** flag during configure, you will need to adjust **`NtileI`** and **`NtileJ`** in **`build_wc13/roms-jedi/test/Data/wc13/roms_wc13_20040103_max.in`** for **8** processors instead of **12**.
   ``` d
   % cd roms-jedi                                              !> sub-directory: <interface_dir>/build_wc13/roms-jedi
   % ctest -N                                                  !> lists all the Unit Tests available
   % ctest -E -V get_                                          !> runs all the Unit Test

   or

   % cd roms-jedi/test                                         !> sub-directory: <interface_dir>/build_wc13/roms-jedi/test
   % batch_tests.sh                                            !> execute the batch script, which can be modified (preferable)
   ```
   We recommend using execution scripts located in the **`<interface_dir>/build_wc13/roms-jedi/test`** sub-directory (**batch_tests.sh** or **slurm_tests.sh**) to gain better control over running the **Unit Tests**. 

   - Please note that several environmental variables can be enabled for detailed debugging of **JEDI** building blocks or **`ROMS-JEDI`** interface **CLASS** objects. Use **1** or **true** to enable this feature and **0** or **false** to turn it off. This feature is intended for developers, as it generates a significant amount of standard output.

     ``` d
     % setenv LdebugGeometry             1
     % setenv LdebugAnalyticInit         1
     % setenv LdebugField                1
     % setenv LdebugFields               1
     % setenv LdebugFieldsUtils          1
     % setenv LdebugGeometry             1
     % setenv LdebugLinearModel          1
     % setenv LdebugLinearModel2Geovals  1
     % setenv LdebugModel                1
     % setenv LdebugModel2Geovals        1
     % setenv LdebugTrajectory           1
     ```
   - Furthermore, it provides information on executing a specific **Unit Test** using **ctest** or the complete syntax for the **mpirun** command. This information can be difficult for the user to remember and may be unfamiliar.

   Currently, there are **51 Unit Tests**. Each test can be run separately. For the appropriate command, please check the [**Unit Tests** run table](https://github.com/myroms/roms-jedi/wiki/Unit-Test-Cases). The following report is sent to standard output:

   ``` d
   Test project /home/arango/ocean/repository/git/roms-jedi/build_wc13/roms-jedi
         Start  1: romsjedi_coding_norms
    1/51 Test  #1: romsjedi_coding_norms .............................   Passed    1.38 sec
         Start  2: test_romsjedi_geometry
    2/51 Test  #2: test_romsjedi_geometry ............................   Passed    0.99 sec
         Start  3: test_romsjedi_geometryiterator
    3/51 Test  #3: test_romsjedi_geometryiterator ....................   Passed    0.69 sec
         Start  4: test_romsjedi_state
    4/51 Test  #4: test_romsjedi_state ...............................   Passed    0.85 sec
         Start  5: test_romsjedi_increment
    5/51 Test  #5: test_romsjedi_increment ...........................   Passed    0.68 sec
         Start  6: test_romsjedi_linearmodel
    6/51 Test  #6: test_romsjedi_linearmodel .........................   Passed   18.42 sec
         Start  7: test_romsjedi_variableChange
    7/51 Test  #7: test_romsjedi_variableChange ......................   Passed    0.58 sec
         Start  8: test_romsjedi_hofx_3d
    8/51 Test  #8: test_romsjedi_hofx_3d .............................   Passed    1.04 sec
         Start  9: test_romsjedi_hofx_4d
    9/51 Test  #9: test_romsjedi_hofx_4d .............................   Passed   10.00 sec
         Start 10: test_romsjedi_makeobs
   10/51 Test #10: test_romsjedi_makeobs .............................   Passed   10.11 sec
         Start 11: test_romsjedi_makeobs_perturbed
   11/51 Test #11: test_romsjedi_makeobs_perturbed ...................   Passed    9.99 sec
         Start 12: test_romsjedi_diffstates
   12/51 Test #12: test_romsjedi_diffstates ..........................   Passed    0.65 sec
         Start 13: test_romsjedi_forecast_roms
   13/51 Test #13: test_romsjedi_forecast_roms .......................   Passed    4.61 sec
         Start 14: test_romsjedi_parameters_bump_cor_nicas
   14/51 Test #14: test_romsjedi_parameters_bump_cor_nicas ...........   Passed  209.60 sec
         Start 15: test_romsjedi_parameters_bump_cor_nicas_max
   15/51 Test #15: test_romsjedi_parameters_bump_cor_nicas_max .......   Passed   95.74 sec
         Start 16: test_romsjedi_parameters_diffusion
   16/51 Test #16: test_romsjedi_parameters_diffusion ................   Passed  176.03 sec
         Start 17: test_romsjedi_parameters_bump_loc_cor_nicas
   17/51 Test #17: test_romsjedi_parameters_bump_loc_cor_nicas .......   Passed   51.16 sec
         Start 18: test_romsjedi_parameters_bump_loc_cor_nicas_max
   18/51 Test #18: test_romsjedi_parameters_bump_loc_cor_nicas_max ...   Passed   17.08 sec
         Start 19: test_romsjedi_dirac_cov_nicas
   19/51 Test #19: test_romsjedi_dirac_cov_nicas .....................   Passed    1.25 sec
         Start 20: test_romsjedi_dirac_diffusion
   20/51 Test #20: test_romsjedi_dirac_diffusion .....................   Passed    0.92 sec
         Start 21: test_romsjedi_ens_perturbation
   21/51 Test #21: test_romsjedi_ens_perturbation ....................   Passed   35.66 sec
         Start 22: test_romsjedi_ens_meanandvariance
   22/51 Test #22: test_romsjedi_ens_meanandvariance .................   Passed    0.69 sec
         Start 23: test_romsjedi_ens_recenter
   23/51 Test #23: test_romsjedi_ens_recenter ........................   Passed    0.80 sec
         Start 24: test_romsjedi_ens_hofx
   24/51 Test #24: test_romsjedi_ens_hofx ............................   Passed   11.03 sec
         Start 25: test_romsjedi_dirac_ens_cov_nicas
   25/51 Test #25: test_romsjedi_dirac_ens_cov_nicas .................   Passed    1.85 sec
         Start 26: test_romsjedi_3dvar_zeroObs
   26/51 Test #26: test_romsjedi_3dvar_zeroObs .......................   Passed    1.38 sec
         Start 27: test_romsjedi_3dvar_singleObs
   27/51 Test #27: test_romsjedi_3dvar_singleObs .....................   Passed    2.09 sec
         Start 28: test_romsjedi_3dvar_primal
   28/51 Test #28: test_romsjedi_3dvar_primal ........................   Passed    2.57 sec
         Start 29: test_romsjedi_3dvar_dual
   29/51 Test #29: test_romsjedi_3dvar_dual ..........................   Passed    2.40 sec
         Start 30: test_romsjedi_3dfgat_singleObs
   30/51 Test #30: test_romsjedi_3dfgat_singleObs ....................   Passed   13.22 sec
         Start 31: test_romsjedi_3dfgat_primal
   31/51 Test #31: test_romsjedi_3dfgat_primal .......................   Passed   12.89 sec
         Start 32: test_romsjedi_3dfgat_dual
   32/51 Test #32: test_romsjedi_3dfgat_dual .........................   Passed   12.75 sec
         Start 33: test_romsjedi_4dfgat_singleObs
   33/51 Test #33: test_romsjedi_4dfgat_singleObs ....................   Passed   23.93 sec
         Start 34: test_romsjedi_4dfgat_primal
   34/51 Test #34: test_romsjedi_4dfgat_primal .......................   Passed   37.70 sec
         Start 35: test_romsjedi_4dfgat_dual
   35/51 Test #35: test_romsjedi_4dfgat_dual .........................   Passed   33.87 sec
         Start 36: test_romsjedi_4dvar_singleObs_bump
   36/51 Test #36: test_romsjedi_4dvar_singleObs_bump ................   Passed   47.54 sec
         Start 37: test_romsjedi_4dvar_singleObs_diffusion
   37/51 Test #37: test_romsjedi_4dvar_singleObs_diffusion ...........   Passed   47.41 sec
         Start 38: test_romsjedi_4dvar_bump
   38/51 Test #38: test_romsjedi_4dvar_bump ..........................   Passed  274.07 sec
         Start 39: test_romsjedi_4dvar_diffusion
   39/51 Test #39: test_romsjedi_4dvar_diffusion .....................   Passed  274.24 sec
         Start 40: test_romsjedi_3denvar_nofgat_primal
   40/51 Test #40: test_romsjedi_3denvar_nofgat_primal ...............   Passed    3.48 sec
         Start 41: test_romsjedi_3denvar_nofgat_dual
   41/51 Test #41: test_romsjedi_3denvar_nofgat_dual .................   Passed    3.59 sec
         Start 42: test_romsjedi_3denvar_4dfgat_primal
   42/51 Test #42: test_romsjedi_3denvar_4dfgat_primal ...............   Passed   38.80 sec
         Start 43: test_romsjedi_3denvar_4dfgat_dual
   43/51 Test #43: test_romsjedi_3denvar_4dfgat_dual .................   Passed   35.31 sec
         Start 44: test_romsjedi_3dhyb_nofgat_primal
   44/51 Test #44: test_romsjedi_3dhyb_nofgat_primal .................   Passed    4.33 sec
         Start 45: test_romsjedi_3dhyb_nofgat_dual
   45/51 Test #45: test_romsjedi_3dhyb_nofgat_dual ...................   Passed    4.22 sec
         Start 46: test_romsjedi_3dhyb_4dfgat_primal
   46/51 Test #46: test_romsjedi_3dhyb_4dfgat_primal .................   Passed   39.71 sec
         Start 47: test_romsjedi_3dhyb_4dfgat_dual
   47/51 Test #47: test_romsjedi_3dhyb_4dfgat_dual ...................   Passed   36.37 sec
         Start 48: test_romsjedi_letkf_solver
   48/51 Test #48: test_romsjedi_letkf_solver ........................   Passed    2.41 sec
         Start 49: test_romsjedi_letkf_splitObserver
   49/51 Test #49: test_romsjedi_letkf_splitObserver .................   Passed    1.20 sec
         Start 50: test_romsjedi_letkf_splitSolver
   50/51 Test #50: test_romsjedi_letkf_splitSolver ...................   Passed    1.40 sec
         Start 51: test_romsjedi_letkf_3dhyb
   51/51 Test #51: test_romsjedi_letkf_3dhyb .........................   Passed   36.30 sec

   100% tests passed, 0 tests failed out of 51

   Label Time Summary:
   executable    =  22.21 sec*proc (6 tests)
   mpi           = 1653.62 sec*proc (50 tests)
   roms-jedi     = 1655.00 sec*proc (51 tests)
   script        = 1632.79 sec*proc (45 tests)

   Total Test time (real) = 1655.22 sec
   ```
5. Check and analyze the **Unit Tests** solutions in the **`build_wc13/roms-jedi/test/Data`** sub-directory. Your **ROMS-JEDI** application is distributed over several sub-directories. You can build many distinct **`Bundle_***`** and **`build_***`** sub-directories when testing and changing parameters:
   ``` d
     roms-jedi/
              /Bundle_wc13
              /build_wc13
                         /roms-jedi
                                    /test
                                         /Data
                                              /wc13
                                                   /input
                                                   /obs
                                         /testinput
                                         /testoutput
                                         /testref
   ```

   The **Data** sub-directory will contain several sub-directories for storing the results. Please check the [WC13 data assimilation analysis](https://github.com/myroms/roms-jedi/wiki/Data-Assimilation-Tests) plots and diagnostics.

   ``` d
   Data/
        bump/
        bump_loc/
        difference/
        diffusion/
        dirac/
        ensembles/
        forecast/
        hofx/
        increment/
        letkf/
        makeobs/
        roms/
        trajectory/
        wc13 -> /home/arango/ocean/repository/git/myroms-jedi/test/Applications/wc13
        3dvar/
        3dfgat/
        3denvar/
        3dhyb/
        4dfgat/
        4dvar/
   ```

---

## Instructions: Generic Application

Any **ROMS** application can be executed in **ROMS-JEDI** by specifying the appropriate **CPP** option and **input** files. Currently, only the **WC13** default application is available in the interface, and all its input files are located in the **`<interface_dir>/test/Applications/wc13`** sub-directories:

| Directory or File              | Description                 |
|--------------------------------|-----------------------------|
| **input/**                     | **ROMS** application input NetCDF files sub-directory |
| **obs/**                       | **ROMS-JEDI** input observation **IODA-type** NetCDF-4 files sub-directory |
| **testinput/**                 | **ROMS-JEDI** Unit Tests input **YAML** configuration files sub-directory|
| **testref/**                   | **ROMS-JEDI** Unit Tests regression reference files sub-directory |
| **rbl4dvar.in**                | **ROMS 4D-Var** standard input file for comparison purposes |
| **roms_wc13_20040103.in**      | **ROMS** standard input for **WC13**, **1x2** tile partition |
| **roms_wc13_20040103_max.in**  | **ROMS** standard input for **WC13**, **3x4** tile partition for costly computations |
| **varinfo.yaml**               | **ROMS** input I/O metadata configuration file |
| **wc13.h**                     | **ROMS** header file, **WC13** application |
| **wc13_yaml_parameters.dat**   | **ROMS-JEDI** ASCII parameter data to generate **YAML** files from templates |

> [!CAUTION]
> You must define the **`JEDI`** CPP option in your generic application's **ROMS** header file, **`myapp.h`**.
> It will reconfigure **ROMS** to pass time-stepping control to **OOPS** in any **ROMS-JEDI** application.
>  ``` cpp
>  /* Activate ROMS-JEDI Configuration */
>
>  #define JEDI
>  ```
We aim to create a flexible design that enables the configuration of additional **ROMS** applications by specifying their **CPP** options and input files outside of the distributed **ROMS-JEDI** framework. The application parameter data (like [**`wc13_yaml_parameters.dat`**](https://github.com/myroms/roms-jedi/blob/ef85cd32a8fc2a6dedab5da3856a69cf7d07338b/test/Applications/wc13/wc13_yaml_parameters.dat#L1)) file for **ROMS-JEDI**, which generates input **YAML** files from templates, will be created through a web interface in the future, simplifying this complex process. The **Perl** script [**`template2yaml.pl`**](https://github.com/myroms/roms-jedi/blob/develop/tools/workflow/Readme.md#creating-roms-jedi-input-yaml-files-template2yaml) then uses this **ASCII** parameter file to produce all the necessary **YAML** configuration files from its templates. Automatically generating these **YAML** files is crucial to maintaining their strict indentation structure and data hierarchy, preventing any issues arising from manual creation or editing.

In the operational environment, it is essential to establish a clear and well-structured **workflow** that differentiates between continuous data assimilation cycles, includes standardized nomenclature, and utilizes unique filenames incorporating the date and time of the analysis. The strategy for **ROMS-JEDI** provides for using the suffix **`_YYYYMMDD_`** in relevant filenames to ensure clarity and distinction. Users and operators are encouraged to select a convenient **workflow system** that effectively automates, streamlines, and manages the sequence of **ROMS-JEDI** data assimilation cycles.

Before setting up a Generic **ROMS** application, users must create **IODA-type** enhanced **NetCDF-4** observation files for any **ROMS-JEDI** data assimilation algorithms. To ensure a smooth transition to the **JEDI** framework, it is strongly recommended to begin with a **native ROMS 4D-Var** application. We encourage this approach to help users understand the more abstract data assimilation objects in **JEDI**'s model-agnostic building blocks.

>[!TIP]
> Please check the following [**detailed information**](https://github.com/myroms/roms-jedi/blob/develop/tools/obs/Readme.md) on
> generating multiple **IODA-type** observation files from a single **native ROMS 4D-Var** file. It contains essential documentation
> about **IODA-type** observation files.

### Homework

To set up a generic **ROMS** application with the **ROMS-JEDI** interface, we will first configure **WC13** as a generic case. We should expect results identical to those in the default case mentioned earlier. This exercise shows the steps to successfully run your desired **ROMS** application.

1. Create a generic application root directory. We recommend that you stay independent of the **ROOT** directory location of the cloned source code for the **ROMS-JEDI** interface, **`<interface_dir>`**.

   ``` d
   % mkdir /home/arango/ROMS/JediApps/my_wc13                          !> generic ROMS application root directory, <roms_app_dir> 
   ```
2. Configure the input data by setting up subdirectories and configuration files. Please note that the **rsync** command below excludes the **`input`** and **`obs`** subdirectories because we will link them separately (using **`ln -s`**). This approach prevents the unnecessary writing of large files. The **rsync** command will create the **`testinput`** and **`testref`** subdirectories; however, the **`testinput`** directory will be intentionally left empty!

   ``` d
   % cd /home/arango/ROMS/JediApps/my_wc13
   % rsync -avp --exclude={'input','obs','testinput/*'} /home/arango/ocean/repository/git/roms-jedi/test/Applications/wc13/ .
   % ln -s /home/arango/ocean/repository/git/roms-jedi/test/Applications/wc13/input
   % ln -s /home/arango/ocean/repository/git/roms-jedi/test/Applications/wc13/obs
   ```
   Here, we use the configuration files, **`<interface_dir>/test/Applications/wc13`**, for the default **WC13** application distributed in **ROMS-JEDI**.

3. Generate input **YAML** files from templates using the [**`template2yaml.pl`**](https://github.com/myroms/roms-jedi/blob/develop/tools/workflow/Readme.md#creating-roms-jedi-input-yaml-files-template2yaml) **Perl** script. They are written in the **`testinput`** subdirectory.

   ``` d
   % ln -s /home/arango/ocean/repository/git/roms-jedi/tools/workflow/template2yaml.pl /home/arango/bin
   % rehash
   % template2yaml.pl wc13_yaml_parameters.dat /home/arango/ocean/repository/git/roms-jedi
   ```
   Notice that I am linking the [**`template2yaml.pl`**](https://github.com/myroms/roms-jedi/blob/develop/tools/workflow/Readme.md#creating-roms-jedi-input-yaml-files-template2yaml) **Perl** script to my **/home/arango/bin**, so I can execute it from everywhere.

4. Configure generic **ROMS-JEDI** application similarly to **Default Application** step **2** using **`jedi_config.sh`**. The configuration needs to be done from the **`<interface_dir>`**.

   ``` d
   % cd /home/arango/ocean/repository/git/roms-jedi
   % tools/workflow/jedi_config.sh my_wc13 -a WC13 /home/arango/ROMS/JediApps/my_wc13 -n 12 -n_min 2

   Current directory: /home/arango/ocean/repository/git/roms-jedi

   Created sub-diretory: Bundle_my_wc13
   Created sub-diretory: build_my_wc13

   'bundle/.gitignore' -> 'Bundle_my_wc13/.gitignore'
   'bundle/CMakeLists.txt' -> 'Bundle_my_wc13/CMakeLists.txt'

   <><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>
   To configure 'ecbuild' with 'Release' build, you need to type:

   cd build_my_wc13;
   ecbuild -DMPIEXEC_EXECUTABLE=$MPIRUN -DMPIEXEC_NUMPROC_FLAG="-n" -DMPIEXEC_NUMPROC_MIN=2 -DMPIEXEC_NUMPROC=12 -DPython3_EXECUTABLE="`which python3`" -DROMS_APP=WC13 -DROMS_APP_DIR=/home/arango/ROMS/JediApps/my_wc13 -DCMAKE_BUILD_TYPE=Release ../Bundle_my_wc13
   <><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>
   ```
   Then, configure by copying and pasting the above commands:
   ``` d
   cd build_my_wc13;
   ecbuild -DMPIEXEC_EXECUTABLE=$MPIRUN -DMPIEXEC_NUMPROC_FLAG="-n" -DMPIEXEC_NUMPROC_MIN=2 -DMPIEXEC_NUMPROC=12 -DPython3_EXECUTABLE="`which python3`" -DROMS_APP=WC13 -DROMS_APP_DIR=/home/arango/ROMS/JediApps/my_wc13 -DCMAKE_BUILD_TYPE=Release ../Bundle_my_wc13
    ```
    After configuration, compiling and linking will take 20-30 minutes:
    ``` d
    % make -j 10
    ```

5. Run the **ROMS-JEDI** interface **Unit Tests** for **WC13** as a generic application.

   ``` d
   % cd roms-jedi/test
   % batch_test.sh
   ```

### Summary: Generic Applications

The instructions for configuring, compiling, and running the **ROMS-JEDI** framework in a **Generic** Application are similar to those for the **Default** Application. This similarity is designed to reassure users that the process is not drastically different. The only notable difference is the configuration step (**2**).

1. Clone the **ROMS-JEDI** interface from its public repository at https://github.com/myroms. Please note that only the **develop** branch is accessible. The research branches are private and in the **JCSDA** internal repositories, restricted to **JEDI** developers and partners. You only need to download **ROMS-JEDI** once per computer, but it is essential to update it frequently by using the command **`git pull`**. It is necessary because the **JEDI** abstract building blocks and model interfaces continually evolve and improve. As a result, the private and public **develop** branches are often synchronized.

   ``` d
   % cd MyRootDir
   % git clone https://github.com/myroms/roms-jedi.git         !> it creates the roms-jedi subdirectory)
   % cd roms-jedi                                              !> ROMS-JEDI interface root directory
   ```
2. To configure your **ROMS** application (say, **MYAPP**) for **JEDI**, use the **`jedi_config.csh`** or **`jedi_config.sh`** scripts. In this context, **MYAPP** is the CPP option that identifies your specific **ROMS** application. The **JEDI** configuration script also requires additional arguments for the **`ecbuild`** command in general **ROMS** applications. For more details, please refer to the [**`jedi_config`** script documentation](https://github.com/myroms/roms-jedi/tree/develop/tools/workflow/Readme.md#jedi-configuration-script-jedi_config).
   ``` d
   % jedi_config.sh myapp -a MYAPP /home/arango/ROMS/JediApps/myapp -n 16 -n_min 4

   Current directory: /home/arango/ocean/repository/git/roms-jedi

   Created sub-diretory: Bundle_myapp
   Created sub-diretory: build_myapp

   'bundle/.gitignore' -> 'Bundle_myapp/.gitignore'
   'bundle/CMakeLists.txt' -> 'Bundle_myapp/CMakeLists.txt'

   <><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>
   To configure 'ecbuild' with 'Release' build, you need to type or copy and paste:

   cd build_myapp;
   ecbuild -DMPIEXEC_EXECUTABLE=$MPIRUN -DMPIEXEC_NUMPROC_FLAG="-n" -DMPIEXEC_NUMPROC=16 -DPython3_EXECUTABLE="`which python3`" -DROMS_APP=MYAPP -DROMS_APP_DIR=/home/arango/ROMS/JediApps/myapp -DCMAKE_BUILD_TYPE=Release ../Bundle_myapp
   <><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>
   ```
3. To compile and link your generic **ROMS-JEDI** application, use the following **CMake** command from **`<interface_dir>/build_myapp`** sub-directory:

   ``` d
   % make -j 10
   ```
   Compiling/linking the entire system will take around **30 minutes**. The code is primarily written in **C++** and **Fortran 2003**.

4. Run the **ROMS-JEDI** application. Using the **batch_tests.sh** or **slurm_tests.sh** script, as designed for the **Default Application**, you can run all the unit tests available for the interface. Optionally, you may run specific data assimilation algorithms individually in an operational data assimilation environment.

   ``` d
   % cd roms-jedi/test
   % batch_test.sh
   ```

---

## Operational Applications

Running **ROMS-JEDI** in an operational system requires special considerations:

- **Unit Tests**: Running all the unit tests in **ROMS-JEDI** is unnecessary, as fine-resolution operational grids can be computationally costly.

- **Data Assimilation Algorithm**: Choose the desired data assimilation algorithm and determine the modeling of the background error covariance, **B**. The options include climatological, ensemble-based, or hybrid methods.

- **Training of B**: Regardless of the modeling method for **B** selected in the **SABER** block, its training must be computed first. This process can be computationally intensive. Fortunately, if the horizontal and vertical correlation scales remain unchanged, the training must be conducted less frequently. **BUMP** in **SABER** must be run with the same number of processes as the data assimilation algorithm, since the training is written in a single NetCDF file per **MPI** task. The global NetCDF file option doesn't currently work. It has parallel partition bugs.

- **Minimum Set of Algorithms**: Before running any data assimilation algorithm, a minimum set of algorithms must be executed.

- **Adjoint-Based Variational Data Assimilation**: Adjoint-based variational data assimilation is resource-intensive, requiring multiple iterations of outer and inner loops using the tangent linear (**TLM**) and adjoint (**ADM**) kernels.

The following table shows the minimum set of algorithms that need to be executed from **`<interface_dir>/build_myapp/roms-jedi/test`** before running any of the data assimilation drivers:

| Executable Command: `mpirun -n NCPUS`               | Input YAML File                |
|-----------------------------------------------------|--------------------------------|
| **`../../bin/romsjedi_forecast.x`**                 | _testinput/forecast_roms.yaml_ |
|  |  |
| **`../../bin/romsjedi_error_covariance_toolbox.x`** | _testinput/parameters_bump_cor_nicas_max.yaml_ |
| **`../../bin/romsjedi_error_covariance_toolbox.x`** | _testinput/parameters_diffusion.yaml_ |
| **`../../bin/romsjedi_error_covariance_toolbox.x`** | _testinput/parameters_bump_loc_cor_nicas_max.yaml_ |
|  |  |
| **`../../bin/romsjedi_ens_pert.x`**                 | _testinput/ens_perturbation.yaml_ |

Then, to run the **ROMS-JEDI `4D-Var`** algorithm with **SABER/BUMP-NICAS** or **SABER/Diffusion** training, use:

``` d
% cd <interface_dir>/build_myapp/roms-jedi/test

% mpirun -n NCPUS ../../bin/romsjedi_var.x testinput/4dvar_bump.yaml

or

% mpirun -n NCPUS ../../bin/romsjedi_var.x testinput/4dvar_diffusion.yaml
```