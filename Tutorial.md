<img width="824" height="163" alt="image" src="https://github.com/user-attachments/assets/35e1897b-2663-4003-a53e-755e79b6c88d" />

The following instructions provide a step-by-step guide for installing, configuring, compiling, and running the **ROMS-JEDI** generic data assimilation interface. By default, **ROMS-JEDI** is configured for the coarse U.S. West Coast **WC13** application, which is also used in **native ROMS 4D-Var** drivers and adjoint-based algorithms. This guide is intended for advanced users familiar with **ROMS** and data assimilation.

While following these instructions may seem straightforward, like preparing a favorite dish, it's important to note that the algorithms involved are highly complex. A strong understanding and expertise are required to apply them effectively to your **ROMS** application.

The **ROMS-JEDI** interface utilizes the public Joint Effort for Data Assimilation Integration (**JEDI**) framework, a set of model-agnostic building blocks hosted in the Joint Center for Satellite Data Assimilation (**JCSDA**) GitHub repositories. The **JEDI** repositories need not be downloaded since they are cloned during configuration. For more information about **JEDI**, please visit https://www.jcsda.org/jedi-academies.

>[!CAUTION]
> - Before you begin, please ensure that the **Spack-Stack** libraries for either **Intel** or **GNU** compilers are installed on your
> computer. Installing **Spack-Stack** can be complex and requires technical expertise and administrative privileges on your system. It is
> recommended to use a **Linux** workstation, **Linux** cluster, or High-Performance Computing (**HPC**) systems. Installing **Spack-Stack**
> on **macOS** or Windows computers is challenging. For more information on how to build **Spack-Stack**, please visit
> [ROMS-JEDI wiki page](https://github.com/myroms/roms-jedi/wiki/Building-Spack%E2%80%90Stack).
>
> - In our computers at Rutgers University, the **Spack-Stack** can be loaded by executing either (**GNU** or **Intel** compilers):
>
>   - **`% module purge;  module load stack-gnu;    module list`**
>   - **`% module purge;  module load stack-intel;  module list`**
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

## Instructions: Default Configuration

1. Download the public **ROMS-JEDI** interface from its GitHub repository (https://github.com/myroms) and place it in your desired root directory, **MyRootDir**.
   ``` d
   % cd MyRootDir
   % git clone https://github.com/myroms/roms-jedi.git               (it creates the roms-jedi subdirectory)
   % cd roms-jedi
   % ls
   bundle/  cmake/  CMakeLists.txt  docs/	LICENSE  src/  test/  tools/
   ```
2. Configure the **ROMS-JEDI** default application (WC13) using the provided **`jedi_config.csh`** or **`jedi_config.sh`** scripts, which provide the appropriate **ecbuild** command to execute. Please check [jedi_config documentation](https://github.com/myroms/roms-jedi/tree/develop/tools/workflow) for more details. Creating symbolic links (**ln -s**) to the scripts in the subdirectory **`roms-jedi/tools/workflow`** is advisable so it can be executed from anywhere in your computer account.

   ``` d
   % tools/workflow/jedi_config.sh wc13

   Current directory: /home/arango/Work/roms-jedi

   Created sub-diretory: Bundle_wc13
   Created sub-diretory: build_wc13

   'bundle/.gitignore' -> 'Bundle_wc13/.gitignore'
   'bundle/CMakeLists.txt' -> 'Bundle_wc13/CMakeLists.txt'

   <><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>
   To configure 'ecbuild' with 'Release' build, you need to type:

   cd build_wc13;
   ecbuild -DMPIEXEC_EXECUTABLE=$MPIRUN -DMPIEXEC_NUMPROC_FLAG="-n" -DPython3_EXECUTABLE="`which python3`" -DCMAKE_BUILD_TYPE=Release ../. Bundle_wc13
   <><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>
   ```
   As you can see, the **ecbuild** command is too long to type or remember from memory, which makes this script valuable because we can **copy** and **paste** to configure. Notice that it created the subdirectories **build_wc13** and **Bundle_wc13**. All **JEDI** repositories (software components) and **ROMS** regular code are cloned from their respective repositories (**develop** branch) and placed in the **Bundle_wc13** directory. The compilation and execution take place in the **build_wc13** directory.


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