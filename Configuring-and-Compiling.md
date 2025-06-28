<img width="824" alt="image" src="https://github.com/user-attachments/assets/d15ec2a4-70e3-410f-a2ae-d09682a9f0f2">

## Configuring GIT

Before downloading the **ROMS-JEDI** repository, ensure that your **`~/.gitconfig`** has the appropriate **`git-lfs`** configuration for correctly downloading the default application (U.S. West Coast, **WC13** option) input and observation NetCDF files. Otherwise, the **Unit Test Cases** requiring input NetCDF files will fail. The **Git LFS** is a command-line extension and specification for managing large files with **Git**. A sample of the configuration file looks like this:
``` d
  % more ~/.gitconf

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

Alternatively, you may execute **`git lfs pull`** at your location of this repository to download a viable version of the **Git LFS** files from the remote repository in **GitHub**. Also, to automatically add the **LFS** filter to your existing **`~/.gitconfig`**, you could use **`git lfs install`** from anywhere in your computer directories.

## Downloading ROMS-JEDI

The **ROMS-JEDI** repository is now publicly available in the [ROMS GitHub Repository](https://github.com/myroms) and utilizes the Joint Effort for Data Assimilation Integration (**JEDI**) building blocks, which are part of the abstract layer infrastructure centered around the Object-Oriented Prediction System (**OOPS**). All the model-agnostic, generic components are available from the Joint Center for Satellite Data Assimilation (**JCSDA**) [public repository](https://github.com/jcsda).

Use the following command to download the **ROMS-JEDI** interface:
``` d
  % git clone https://github.com/myroms/roms-jedi.git
```

## Requirements

-  Make sure that you computer have installed the **`Spack-Stack`** libraries for either **gfortran** or **ifort** containing several packages need to compile and link the **`ROMS-JEDI`** interface. For more information, please check https://github.com/jcsda/jedi-stack.

   In our computers at Rutgers University, the **`Spack-Stack`** can be loaded by executing either:
   ``` d
   % module purge;  module load stack-gcc;    module list                     (gfortran compiler)
   % module purge;  module load stack-intel;  module list                     (ifort compiler)
   ```

   Installing the **`Spack-Stack`** is not trivial and requires expertise in computer software. We [provide](https://github.com/myroms/roms-jedi/wiki/Building-Spack%E2%80%90Stack) the steps in this **wiki** of what we do at Rutgers to install **`Spack-Stack`** in our Ocean Modeling Group computers.

-  We also like to define the **MPIRUN** environmental variable to specify the **MPI** executable in a particular computer (say, **srun**, **mpirun**, etc.). We need the full path for **ctest** to work. Notice that we specify this executable in the **ecbuild** command below.
   For example,
   ``` d
   % setenv MPIRUN /opt/slurm/bin/srun
   ```

-  Several environmental variables can be activated for **verbose debugging** of the building blocks for the **`ROMS-JEDI`** interface: (use **1** or **true** to activate and **0** or **false** to deactivate). It is for developers since it produces extensive standard output.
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

## Compiling ROMS-JEDI Default Application WC13

By default, **ROMS-JEDI** is configured with a coarse (**54**x**53**x**30** grid points) U.S. West Coast (**WC13**) application. Please check the following [WikiROMS link](https://www.myroms.org/wiki/4DVar_Tutorial_Introduction) for detailed information about the **WC13** configuration. However, any other **ROMS** application can be configured by including the directives:
``` d
 -DROMS_APP="MyAppCPP" -DROMS_APP_DIR="MyAppDirPath"
```
in the **ecbuild** command.

The strategy is to create a **Bundle** and a **build** subdirectory for each **ROMS-JEDI** application. For **WC13** (default), we create **Bundle_wc13** and **build_wc13** below. Please follow the following steps to configure **`ROMS-JEDI`** on your computer:

``` d
  % git clone https://github.com/myroms/roms-jedi.git         !> If it's the first time on your computer

  % cd roms-jedi                                              !> ROMS-JEDI interface directory, <interface_dir>
  % mkdir Bundle_wc13
  % cp bundle/.gitignore bundle/CMakeLists.txt Bundle_wc13
  % mkdir build_wc13
  % cd build_wc13

  % ecbuild -DMPIEXEC_EXECUTABLE=$MPIRUN -DMPIEXEC_NUMPROC_FLAG="-n" -DCMAKE_BUILD_TYPE=Release ../Bundle_wc13
  % make -j 10

  % cd roms-jedi                                              !> sub-directory: <interface_dir>/build_wc13/roms-jedi
  % ctest -N                                                  !> lists all the Unit Tests available
  % ctest -E -V get_                                          !> runs all the Unit Tests

  % cd test/Data                                              !> sub-directory: <interface_dir>/build_wc13/roms-jedi/test/Data
                                                              !> to check the results in various sub-directories
```
> [!TIP]
> Please check below for how to simplify all these commands by executing the script **`jedi_config.csh`** or **`jedi_config.sh`**.
>
> **`% jedi_config.sh wc13`**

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
**`-DCMAKE_BUILD_TYPE=Release`** to the **ecbuild** command. For debugging with TotalView, we include instead the directive
**`-DCMAKE_BUILD_TYPE=Debug`**, which is much slower.

## Compiling other ROMS-JEDI Applications

Any **ROMS** application can be run in **ROMS-JEDI** by specifying the appropriate **CPP** option and input files. Only **WC13** is provided with the interface. However, we would like to facilitate running other applications. Notice that the **WC13** configuration and input files are in **`roms-jedi/test/Applications/wc13`**. The template input **YAML** files are in **`roms-jedi/test/templates`**. We use a **Perl** script [template2yaml.pl](https://github.com/myroms/roms-jedi/blob/develop/tools/workflow/Readme.md) to create the application input **YAML** files from the templates. Please check in **`roms-jedi/test/Applications/wc13/testinput`**.

For example, if running the U.S. East Coast **DOPPIO** application (**240**x**104**x**40** grid points) or any other, please follow the following steps to configure **ROMS-JEDI**:

``` d
  % cd roms-jedi                                               !> ROMS-JEDI interface directory, <interface_dir>
  % mkdir Bundle_doppio
  % cp bundle/.gitignore bundle/CMakeLists.txt Bundle_doppio
  % mkdir build_doppio
  % cd build_doppio

  % ecbuild -DMPIEXEC_EXECUTABLE=$MPIRUN -DMPIEXEC_NUMPROC_FLAG="-n" -DROMS_APP="DOPPIO" -DROMS_APP_DIR="DOPPIOpath" -DCMAKE_BUILD_TYPE=Release ../Bundle_doppio
   
  % make -j 10

  % cd roms-jedi                                              !> sub-directory: <interface_dir>/build_doppio/roms-jedi
  % ctest -N                                                  !> lists all the Unit Tests available
  % ctest -E -V get_                                          !> runs all the Unit Test

  % cd test/Data                                              !> sub-directory: <interface_dir>/build_doppio/roms-doppio/test/Data
                                                              !> to check the results in various sub-directories
   ```
> [!TIP]
> However, this is too much to type correctly. We recommend using the **`jedi_config.csh`**
> or **`jedi_config.sh`**. We could do instead:
>
> **`% cd <interface-dir>/roms-jedi`**
``` d
% jedi_config.sh doppio -a DOPPIO /home/arango/ROMS/JediApps/doppio -n 16

Current directory: /home/arango/ocean/repository/git/roms-jedi

Created sub-diretory: Bundle_doppio
Created sub-diretory: build_doppio

'bundle/.gitignore' -> 'Bundle_doppio/.gitignore'
'bundle/CMakeLists.txt' -> 'Bundle_doppio/CMakeLists.txt'

<><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>
To configure 'ecbuild' with 'Release' build, you need to type or copy and paste:

cd build_doppio;
ecbuild -DMPIEXEC_EXECUTABLE=$MPIRUN -DMPIEXEC_NUMPROC_FLAG="-n" -DMPIEXEC_NUMPROC=16 -DPython3_EXECUTABLE="`which python3`" -DROMS_APP=DOPPIO -DROMS_APP_DIR=/home/arango/ROMS/JediApps/doppio -DCMAKE_BUILD_TYPE=Release ../Bundle_doppio
<><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>
```
Then, after the **ecbuild** configuration, we need to compile and link, type :
``` d
% make -j 10
```
I will take some time to compile the entire system and generate all the needed executables. To run, we may type the commands for running **ctest** as shown above, or execute another **BATCH** script:
``` d
% cd roms-jedi/test
% batch_tests.sh
```
> [!NOTE]  
> We could run one of the Unit Tests individually. Please check the following
> [table](https://github.com/myroms/roms-jedi/wiki/Unit-Test-Cases) to select the specific Unit Test command. For example,
> to run the **4D-Var** test case from **`<interface-dir>/roms-jedi/build_doppio/roms-jedi/test`** type:
>
> **`% mpirun -n 12 ../../bin/romsjedi_var.x testinput/4dvar_bump.yaml > & log & ; tail -f log`**
>
> All the paths in the **ROMS-JEDI** interface are relative to **`<interface-dir>/roms-jedi`**.

## JEDI Configuration Script: `jedi_config`

Alternatively, the **jedi_config.csh** or **jedi_config.sh** scripts located in
**`roms-jedi/tools/workflow`** create the application **`Bundle_suffix`**
and **`build_suffix`** working subdirectories, where **suffix** is a user identifier for the
application or solution. It also generates the appropriate **ecbuild** configuration command,
defining various macros for **CMake**.

``` c
jedi_config.sh suffix [options]

Options:

  suffix                   Bundle and build subdirectories identifier suffix
  
  -a app_name app_dir      Configure a user ROMS application
                              'app_name' is the ROMS application CPP option
                              'app_dir'  is the application data path

  -d                       Configure ecbuild with 'Debug' build type

  -n NP                    Number of MPI processes, if using the -a option
                              NP = 12 by default
  ```

The option **-a** adds the **`-DMPIEXEC_NUMPROC`=$(NP)**, **`-DROMS_APP`=$(app_name)**, and
**`-DROMS_APP_DIR`=$(app_dir)** to the **ecbuild** command, and it indicates that the
default **`WC13`** application for the **ROMS-JEDI** interface is not configured.

For example, to configure our Coupled Forecast Framework (**CFF**) configuration of the U.S. East Coast
([**USEC**](https://github.com/myroms/roms_test/blob/main/USEC/RBL4DVAR_mixres/Readme.md))
grids at 3km (**CFF-USEC3**), we get the following **ecbuild** command at the top directory
root where **ROMS-JEDI** was installed:

``` d
% cd roms-jedi
% jedi_config.sh usec3 -a USEC3 /home/arango/ROMS/JediApps/usec3 -n 16

Current directory: /home/arango/ocean/repository/git/roms-jedi

Created subdirectory: Bundle_usec3
Created subdirectory: build_usec3

'bundle/.gitignore' -> 'Bundle_usec3/.gitignore'
'bundle/CMakeLists.txt' -> 'Bundle_usec3/CMakeLists.txt'

<><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>
To configure 'ecbuild' with 'Release' build, you need to type:

cd build_usec3;
ecbuild -DMPIEXEC_EXECUTABLE=$MPIRUN -DMPIEXEC_NUMPROC_FLAG="-n" -DMPIEXEC_NUMPROC=16 -DPython3_EXECUTABLE="`which python3`" -DROMS_APP=USEC -DROMS_APP_DIR=/home/arango/ROMS/JediApps/usec -DCMAKE_BUILD_TYPE=Release ../Bundle_usec3
<><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>
```
As you can see, the **ecbuild** command is too long to type or remember from memory.
This script is valuable because we can copy and paste it to configure it.

> [!NOTE]  
> The copying and pasting of the above lines changes into the directory **build_usec3** first before executing
> the **ecbuild** command. If the configuration is successful, type **make -j 10** to compile
> and link all the **JEDI** building blocks. It will take around 10-15 minutes.

> [!IMPORTANT]
> The created **Bundle_usec3** directory contains the main **CMakeList.txt** and the downloaded source
> code for all the **JEDI** building blocks that will be compiled and linked in the **build_usec3**
> subdirectory. All the algorithms will be executed from the **build_usec3** subdirectory.

The following subdirectories are associated with the **ROMS-JEDI** interface:

``` d
  roms-jedi/
           /Bundle_usec
           /build_usec
                      /roms-jedi
                                 /test
                                      /Data
                                           /usec
                                                /input
                                                /obs
                                      /testinput
                                      /testoutput
                                      /testref
```

The **Data** subdirectory will contain several subdirectories for storing the results:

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
     usec -> /home/arango/ROMS/JediApps/usec/
     3dvar/
     3dfgat/
     3denvar/
     3dhyb/
     4dfgat/
     4dvar/
```