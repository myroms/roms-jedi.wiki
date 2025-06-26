<img width="824" alt="image" src="https://github.com/user-attachments/assets/7b6ff6e5-bc8d-4b97-a49e-46d5472456bd">

I need to investigate whether qt5 is still necessary. I have a feeling it might not be needed anymore.

If you have the permissions necessary to install software with your operating system's package manager, we recommend installing the following packages to reduce then number of packages spack-stack needs to build:

qt5-devel
git-lfs
bash-completion
bzip2-devel
patch
xorg-x11-xauth
xterm
texlive
hwloc-devel
sqlite-devel
expat-devel
ncview
perl-open
perl-FindBin
perl-File-Compare
curl-devel

Most Linux distributions also have a group of software development packages that can be installed with a single command. For Red Hat style systems, the command below can be used but other distributions have similar commands:

dnf group install "Development Tools"

# Load your compiler environment we have modules set up but will be different other systems
module load intel

Download and extract the latest spack-stack from https://github.com/JCSDA/spack-stack/releases
wget https://github.com/JCSDA/spack-stack/archive/refs/tags/spack-stack-1.9.1.tar.gz
tar zxf spack-stack-1.9.1.tar.gz
cd spack-stack

I use prefx, stamp, and comp so I can copy and paste the commands no matter the version but for this wiki maybe we should pick a specific case like the second block below

source setup.sh
export prefx='<devel|tags>'
export stamp='<date of git pull or tag version>'
export comp='<compiler (i.e. intel or gcc or oneapi)'
export SPACK_DISABLE_LOCAL_CONFIG=true

source setup.sh
export prefx='tag'
export stamp='1.9.1'
export comp='intel'
export SPACK_DISABLE_LOCAL_CONFIG=true

# Edit configs/sites/tier2/linux.default/modules.yaml and replace the 2 tcl with lmod
vim configs/sites/tier2/linux.default/modules.yaml

# Create the environment, make directory, and activate it
spack stack create env --compiler ${comp} --site linux.default --name ${prefx}${stamp}_${comp} --prefix /opt/spack-stack

sudo mkdir /opt/spack-stack && sudo chown robertson:admin /opt/spack-stack

spack env activate -p envs/${prefx}${stamp}_${comp}

# Edit envs/${prefx}${stamp}_${comp}/site/modules.yaml adding the block below:
vim envs/${prefx}${stamp}_${comp}/site/modules.yaml

      openmpi:
        environment:
          set:
            MPIRUN: '{prefix}/bin/mpirun'
      netcdf-c:
        environment:
          set:
            NETCDF_C: '{prefix}'
            NC_CONFIG: '{prefix}/bin/nc-config'
      netcdf-fortran:
        environment:
          set:
            NETCDF: '{prefix}'
            NF_CONFIG: '{prefix}/bin/nf-config'

# Tell spack which environment to setup
unset SPACK_DISABLE_LOCAL_CONFIG
export SPACK_SYSTEM_CONFIG_PATH="/opt/src/spack-stack/envs/${prefx}${stamp}_${comp}/site"

# Search for installed system packages and compilers. curl is found with the
# first command the curl find is unnecessary
spack external find --scope system --exclude cmake --exclude curl --exclude openssh --exclude openssl --exclude perl --exclude python
spack external find --scope system mysql
spack external find --scope system bzip2
spack external find --scope system xz
spack external find --scope system sqlite
spack external find --scope system wget

# Again this might be an unessary step
PATH=/usr/lib64/qt5/bin:${PATH} spack external find --scope system qt

# Let spack find your compiler
spack compiler find --scope system

# Documentation insists you not forget to unset the SPACK_SYSTEM_CONFIG_PATH environment variable
unset SPACK_SYSTEM_CONFIG_PATH
export SPACK_DISABLE_LOCAL_CONFIG=true

# Intel Only if your system uses modules to load the compiler
vim envs/${prefx}${stamp}_${comp}/site/compilers.yaml

# Specify module to load intel compiler.

  modules: [intel/2021.8.0]

# intel@2021.8.0 section change flags: {} and environment: {} to the blocks below

    flags:
      cflags: -diag-disable=10441
      cxxflags: -diag-disable=10441
      fflags: -diag-disable=10441

    environment:
      prepend_path:
        LD_LIBRARY_PATH: /opt/sw/apps/intel/oneapi/compiler/2023.0.0/linux/compiler/lib/intel64_lin

# Set default compiler and MPI library (require line: https://github.com/spack/spack/issues/30730)
spack config add "packages:all:providers:mpi:[openmpi@4.1.6]"
spack config add "packages:all:compiler:[intel@2021.8.0]"
spack config add "packages:all:require:'%intel'"

or:

spack config add "packages:all:providers:mpi:[openmpi@4.1.7]"
spack config add "packages:all:compiler:[oneapi@2025.0.4]"
spack config add "packages:all:require:'%oneapi'"

or:

spack config add "packages:all:providers:mpi:[intel-oneapi-mpi@2021.14]"
spack config add "packages:all:compiler:[oneapi@2025.0.4]"
spack config add "packages:all:require:'%oneapi'"

or:

spack config add "packages:all:providers:mpi:[openmpi@4.1.6]"
spack config add "packages:all:compiler:[gcc@11.4.1]"
spack config add "packages:all:require:'%gcc'"

# If using the Intel OneAPI MPI, add the mpi details to spack.yaml
vim envs/${prefx}${stamp}_${comp}/spac.yaml

    mpi:
      buildable: False
    intel-oneapi-mpi:
      externals:
      - spec: intel-oneapi-mpi@2021.14%oneapi@2025.0.4
        prefix: /opt/sw/apps/intel/oneapi
        modules:
        - intel/2025.0
        - impi/2021.14
    intel-oneapi-mkl:
      externals:
      - spec: intel-oneapi-mkl@2025.0%oneapi@2025.0.4
        prefix: /opt/sw/apps/intel/oneapi
        modules:
        - intel/2025.0

# Tell spack to use Open MPI 4.1.x so we can debug with TotalView (This we might remove and just have users build with the latest Open MPI)
# Edit packages.yaml adding ncview and openmpi
vim envs/${prefx}${stamp}_${comp}/site/packages.yaml

  openmpi:
    version: ['4.1.6']
  ncview:
    externals:
    - spec: ncview@2.1.8
      prefix: /usr

# Make directory to store logs
mkdir envs/${prefx}${stamp}_${comp}/logs

# Add the jedi-ufs-env and nco specs. If you add nco to the jedi-ufs-env, skip this.
spack add jedi-ufs-env%intel nco%intel

or:

spack add jedi-ufs-env%gcc nco%gcc

# Concretize -f is only needed if concretize has been run before. The --fresh is used so spack doesn't
# try to re-use dependencies built by other compilers. It doesn't appear to be smart enough to know that
# all dependencies that include Fortran modules have to be rebuilt every time. 
spack concretize --fresh -f 2>&1 | tee envs/${prefx}${stamp}_${comp}/logs/concretize.log01

# Build and install
spack install --verbose --fail-fast 2>&1 | tee envs/${prefx}${stamp}_${comp}/logs/install.log01

# Create the LMOD modulefiles and 
spack module lmod refresh
spack stack setup-meta-modules

# Edit /opt/spack-stack/modulefiles/Core/stack-intel/2021.8.0.lua to auto load the stack