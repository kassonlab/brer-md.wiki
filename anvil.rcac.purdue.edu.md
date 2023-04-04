At least some of the Python installations on Anvil are a bit weird and don't work right with Python venvs. The admins suggest *anaconda* plus some custom local tools.

**Under revision: https://hackmd.io/@uvaerici/HJ_LQjFZ2/edit**

# The Anaconda approach

Please read https://www.rcac.purdue.edu/knowledge/anvil/run/examples/apps/python/packages!

Then, consider the following attempt at a recipe.

**WARNING: Anvil tech support has acknowledged library incompatibilities resulting from basic use of the documented approach. I will update as my support ticket progresses. In the mean time, the conda-based suggestions in this document are not consistent. Sections using `conda-env-mod` have linking problems. Sections that do not use `conda-env-mod` are still being refined.**

## GPU and CPU binaries are not necessarily compatible!

For binaries that link to CUDA, the `modtree/gpu` tools need to be active. You will get run-time linking errors if you have `modtree/cpu` or no modtree module loaded when trying to dynamically load CUDA-enabled libraries.

Further, if you are using any `regular` node on Anvil (such as `shared` and `wholenode`), you must use `modtree/cpu` and build a CPU-enabled GROMACS.

### GPU compatible toolchain

See https://www.rcac.purdue.edu/knowledge/anvil/software/compile/nvidiagpu

`module load modtree/gpu` and `module load modtree/cpu` use different versions of gcc, by default. This means that a CMake build system configured with one of the modtree sets will not have the right compiler flags for the other.

I'll assume we want GPU-enabled GROMACS.

## modtree warning

`module load modtree/gpu` or `module load modtree/cpu` wipes whatever gets set by `module use`. You will have to `module use $HOME/privatemodules` (or whatever path) again after toggling the modtree.

## First time environment creation

Create an anaconda environment named *brer-test*.

```
module purge
module load modtree/gpu
module load anaconda
conda-env-mod create -n brer-test -y
```

The terminal output identifies that I will want to use `module use $HOME/privatemodules` and `module load conda-env/brer-test-py3.8.8` now and in the future (such as in job scripts).

```
module use $HOME/privatemodules
module load conda-env/brer-test-py3.8.8
# Supposedly, I have activated the venv. `CONDA_DEFAULT_ENV` is now set, but not `VIRTUAL_ENV`.
pip list
# The system site-packages are not available.
# Supposedly, mpi4py installs fine.
pip install mpi4py
```

## GROMACS

#### Notes

Don't forget to first `module load modtree/gpu`, *then* `module use $HOME/privatemodules` and `module load conda-env/brer-test-py3.8.8`!

The default `/usr/bin/cmake` is broken, at least when `modtree/gpu` is loaded. Do `module load cmake`.

The `fftw` module disappears when you `module load modtree/gpu`, so we will use `GMX_BUILD_OWN_FFTW=ON`.

There is a module for `hwloc/1.11.13` but not for the version 2.5 that is installed in the same directory. The Anvil-provided gromacs 2021 build uses hwloc 2.5, so we will, too. By using the `CMAKE_PREFIX_PATH` instead of `module load`, this also should mean that we don't need to do extra `module load` at run time.

### Install GROMACS 2022
```
wget ftp://ftp.gromacs.org/gromacs/gromacs-2022.4.tar.gz
tar xf gromacs-2022.4.tar.gz
cd gromacs-2022.4
mkdir build
cd build
```

Choose an installation path and provide it as your CMAKE_INSTALL_PREFIX.
You could install in your home directory.
For an installation to be shared with others in the group, install to somewhere in `$PROJECT`.

The following example names the installation according to some key aspects of its configuration:
* thread-MPI
* CUDA-enabled
* GROMACS version

```
cmake .. -DCMAKE_INSTALL_PREFIX=$PROJECT/gromacs2022-tmpi-gpu -DGMX_THREAD_MPI=ON -DGMX_INSTALL_LEGACY_API=ON -DGMX_GPU=CUDA -DGMX_BUILD_OWN_FFTW=ON -DGMX_HWLOC=ON -DCMAKE_PREFIX_PATH="/apps/spack/anvil/apps/hwloc/2.5.0-gcc-11.2.0-zzxt6un"
# Tell cmake to run either `make` or `ninja` with 10 processes.
cmake --build . --target install -- -j10
```

Come back after lunch, then:

```
. $PROJECT/gromacs2022-tmpi-gpu/bin/GMXRC
gmx --version
```

#### Notes

For CPU instead of GPU, load `modtree/cpu` instead, and remove the `-DGMX_GPU=CUDA`.

For OpenMPI instead of thread-MPI, replace `-DGMX_THREAD_MPI=ON` with `-DGMX_MPI=ON`.

Use a fresh build directory for each build configuration!

https://www.rcac.purdue.edu/knowledge/anvil/software/optimization recommends using 
`-march=core-avx2` for gcc < 9.3, but gromacs CMake seems to think `-mavx2` is enough...

TODO: Investigate the following warning.
```
CMake Warning at /apps/spack/anvilgpu/apps/cmake/3.20.0-gcc-8.4.1-5csv3oi/share/cmake-3.20/Modules/FindCUDA.cmake:1985 (add_library):
  Cannot generate a safe runtime search path for target libgromacs because
  files in some directories may conflict with libraries in implicit
  directories:

    runtime library [libgomp.so.1] in /usr/lib/gcc/x86_64-redhat-linux/8 may be hidden by files in:
      /apps/spack/anvilgpu/apps/anaconda/2021.05-py38-gcc-8.4.1-vrzyh2x/lib

  Some of these libraries may not be found correctly.
Call Stack (most recent call first):
  cmake/gmxManageNvccConfig.cmake:328 (cuda_add_library)
  src/gromacs/CMakeLists.txt:178 (gmx_cuda_add_library)
```

### Install GROMACS 2019

#### Patch the source

There is a bug that requires you to patch a couple of files.

Include the `limits` header. Add the following line to `gromacs-2019.6/src/gromacs/awh/biasparams.cpp` (at about line 52) and `gromacs-2019.6/src/gromacs/mdrun/minimize.cpp` (at about line 54).

```cpp
#include <limits>
```

#### CMake
In the `cmake` configuration line, you will need to explicitly set `-DGMXAPI=ON` to install necessary headers. You must remove `-DGMX_INSTALL_LEGACY_API=ON` (which was not defined in gromacs 2019). 

For GPU (ref https://manual.gromacs.org/2019-current/install-guide/index.html#cuda-gpu-acceleration):
* use `-DGMX_GPU=ON` instead of `-DGMX_GPU=CUDA`. (and don't forget to `module load modtree/gpu`)
* explicitly specify the A100 CUDA compute level (ref https://www.rcac.purdue.edu/knowledge/anvil/architecture#specialized_nodes) with `-DGMX_CUDA_TARGET_COMPUTE=80` to get around an inflexibility in the gromacs 2019 build system.

### Example for thread-MPI CPI with hwloc 1.x (default)

```
module purge
module load modtree/cpu hwloc
cmake .. -DCMAKE_INSTALL_PREFIX=$HOME/gromacs2019-tmpi-cpu -DGMX_THREAD_MPI=ON  -DGMXAPI=ON -DGMX_BUILD_OWN_FFTW=ON -DCMAKE_C_COMPILER=`which gcc` -DCMAKE_CXX_COMPILER=`which g++` -DGMX_HWLOC=ON
make -j10
make -j10 install
```

#### Example for thread-MPI CPU with hwloc 2.5

```
module purge
module load modtree/cpu
cmake .. -DCMAKE_INSTALL_PREFIX=$PROJECT/gromacs2019-tmpi-cpu -DGMX_THREAD_MPI=ON  -DGMXAPI=ON -DGMX_BUILD_OWN_FFTW=ON -DCMAKE_C_COMPILER=`which gcc` -DCMAKE_CXX_COMPILER=`which g++` -DGMX_HWLOC=ON -DCMAKE_PREFIX_PATH="/apps/spack/anvil/apps/hwloc/2.5.0-gcc-11.2.0-zzxt6un"
make -j10
make -j10 install
```

### Install GROMACS 2023

*TBD... (should be the same as GROMACS 2022)*

## gmxapi Python package

### Install gmxapi 0.0.7
*work in progress...*

Notes:
* When `-DCMAKE_BUILD_TYPE=Release`,
`python -c 'import gmx; gmx.run(gmx.workflow.from_tpr("/home/x-eirrgang/brer-md/src/brer/data/topol.tpr"))'`
gets a segmentation fault.
* When `-DCMAKE_BUILD_TYPE=Debug`, the above command runs seemingly normally. However, the brer runner seems to hang at the hardware detection / resource allocation stage.
* The brer plugin gets segmentation fault when `CMAKE_BUILD_TYPE` is unset.

```
module load modtree/cpu anaconda cmake
conda create -n gmx19-tmpi-cpu -y
conda activate gmx19-tmpi-cpu
conda install pip

wget https://github.com/kassonlab/gmxapi/archive/refs/tags/v0.0.7.5.tar.gz
tar xvf v0.0.7.5.tar.gz
cd gmxapi-0.0.7.5/
rm -rf pybind11
git clone -b v2.10 https://github.com/pybind/pybind11.git
pip install -r requirements.txt
```

In the following commands, make sure to update the paths appropriately for your virtual environment location and gromacs installation path.

```
mkdir build
cd build
gmxapi_DIR=$HOME/gromacs2019-tmpi-cpu/share/cmake/gmxapi cmake .. -DCMAKE_C_COMPILER=`which gcc` -DCMAKE_CXX_COMPILER=`which g++` -DPYTHON_EXECUTABLE=`which python` -DCMAKE_PREFIX_PATH=$CONDA_ENVS_PATH -DCMAKE_BUILD_TYPE=Release
make -j10 install
```
### Install gmxapi 0.3.x

```
module use $HOME/privatemodules
module load modtree/gpu cmake conda-env/brer-test-py3.8.8
. $PROJECT/gromacs2022-tmpi-gpu/bin/GMXRC
```

```
pip install --no-cache-dir 'gmxapi~=0.3'
```

On Anvil, I find I have to double-escape certain types of version identifiers. E.g. `pip download gmxapi'\<0.4'`.

If you are installing GROMACS 2019, you must use gmxapi~=0.0.7.
### Install gmxapi 0.4.x

*TBD*

### Notes

The non-GPU nodes have some build support for CUDA, but there are some run-time warnings, such as when importing gmxapi.

`import brer.md` seg-faults on a login-node with `modtree/gpu` loaded, but fails to dynamically load cuda shared object libraries with `modtree/cpu`.

TODO: Figure out why I had to manually unset CMAKE_PREFIX_PATH from the environment. What set it? It may have caused a problem because it was set to a colon-delimited list, but the CMake specification is for a semi-colon-delimited list.

## brer-md

For the latest version of `gmxapi` and a recent GROMACS installation, you can even skip the preceding step and let `brer-md` install its gmxapi dependency automatically.

For older versions of GROMACS and for specific versions of the gmxapi Python package, take heed:

By default, the brer-md build system will install dependencies in an isolated build environment. Since gmxapi ABI is not compatible across minor versions (0.x), make sure that brer-md is built against the dependencies from the installation environment.

Again, don't forget:
```
module use $HOME/privatemodules
module load modtree/gpu cmake conda-env/brer-test-py3.8.8
```

For older GROMACS or gmxapi, you will also need to help the brer-md build system find the gromacs libraries:
```
. $PROJECT/gromacs2022-tmpi-gpu/bin/GMXRC
```

### Tip: installing dependencies

If you have to suppress the automatic dependency chasing in pip, you can use the `requirements.txt` file from the brer-md repo to pre-install dependencies.
```
wget https://raw.githubusercontent.com/kassonlab/brer-md/main/requirements.txt
pip install -r requirements.txt
```

### Examples
To install the latest package from the PyPI test server, for a specific gmxapi version, assuming other dependencies are already installed:
```
pip install --no-deps --no-build-isolation --extra-index-url https://test.pypi.org/simple/ brer-md
```

To install directly from the GitHub repository:
```
# Fails for modtree/gpu on login nodes.
pip install --no-deps --no-build-isolation git+https://github.com/kassonlab/brer-md.git@main
```
See also https://pip.pypa.io/en/stable/topics/vcs-support/#git

## run_brer + brer_plugin

*... work in progress...*

Install brer C++ extension.

```
git clone https://github.com/kassonlab/brer_plugin.git
cd brer_plugin/
mkdir build
cd build/
cmake .. -DCMAKE_C_COMPILER=`which gcc` -DCMAKE_CXX_COMPILER=`which g++` -DBUILD_TESTING=OFF  -DPYTHON_EXECUTABLE=/home/x-eirrgang/.conda/envs/2021.05-py38/gmx19-tmpi-cpu/bin/python -DCMAKE_BUILD_TYPE=Release
make -j8 install
```

Install run_brer.
```
git clone https://github.com/kassonlab/run_brer.git
cd run_brer/
pip install .
```

## Running

### Interactive test

### slurm job script

# The non-conda approach

<s>The environment module system on anvil adds a bunch of stuff to PYTHONPATH (and other environment variables) that subvert normal/expected behavior of software environment management schemes like `venv` Python virtual environments.</s>

<s>It may be okay to truncate some of these `module` managed environment variables.</s>

UPDATE: Geoffrey Lentner at Anvil support says that the appropriate MO here is
```
module load modtree/cpu fftw cmake
module load python
python -m venv env_name
module unload python
. env_name/bin/activate
```
... and proceed.

Note: normally, we would want system-provided binaries for things like `mpi4py` or accelerated math libraries, but the admins indicate that `pip install mpi4py` should build a usable package. (See https://www.rcac.purdue.edu/knowledge/anvil/run/examples/apps/python/packages)

So that's what we'll do... *TBD*

## GROMACS 2019 Attempt 1

Try to get a functioning venv without a polluted PYTHONPATH.

```
mkdir $HOME/venvs
module load python
python -m venv $HOME/venvs/gmx19-tmpi-cpu
python -m venv --upgrade-deps $HOME/venvs/gmx19-tmpi-cpu
module unload python
. $HOME/venvs/gmx19-tmpi-cpu/bin/activate
```

```
wget https://github.com/kassonlab/gmxapi/archive/refs/tags/v0.0.7.5.tar.gz
tar xvf v0.0.7.5.tar.gz
cd gmxapi-0.0.7.5/
rm -rf pybind11
git clone -b v2.10 https://github.com/pybind/pybind11.git
pip install -r requirements.txt
mkdir build
cd build
. $HOME/gromacs2019-tmpi-cpu/bin/GMXRC
gmxapi_DIR=$HOME/gromacs2019-tmpi-cpu/share/cmake/gmxapi cmake .. -DCMAKE_C_COMPILER=`which gcc` -DCMAKE_CXX_COMPILER=`which g++` -DPYTHON_EXECUTABLE=`which python` -DCMAKE_BUILD_TYPE=Release
make -j10 install
```

Seg faults when creating the C++ gmxapi Context for `CMAKE_BUILD_TYPE=Release`. Hangs at GROMACS resource detection with `CMAKE_BUILD_TYPE=Debug`.

## GROMACS 2022.4
Build and install gromacs.
```
module load modtree/cpu fftw cmake
#...
cmake .. -DCMAKE_INSTALL_PREFIX=$HOME/gromacs2022-ompi -DGMX_INSTALL_LEGACY_API=ON  -DGMX_HWLOC=ON -DBUILD_SHARED_LIBS=ON -DGMX_PREFER_STATIC_LIBS=ON -DGMXAPI=ON -DGMX_MPI=on
make -j10 install
. $HOME/gromacs2022-ompi/bin/GMXRC
```

Prepare the Python environment
```
module load python
python -m venv env_name
module unload python
. env_name/bin/activate
pip install --upgrade pip setuptools pytest
```

Install gmxapi python package. If the environment is not fresh, first `pip cache purge`. Then `pip install gmxapi` should work. (The pytest test suite is bundled with the source distribution. Regular `pytest` suite ran fine for me on the login node. I have not tried the multi-process test suite in an MPI context yet.)

Get the brer-md sources from the brer repo to get the complete test suite.
```
wget https://github.com/kassonlab/brer-md/archive/refs/heads/main.tar.gz
tar xvf main.tar.gz
pip install ./brer-md-main
cd brer-md-main/tests
pytest .
```

The brer-md package builds and installs, but pytest dies abruptly in `test_run_config.py::test_run_config` with no output.

Normally, it might be helpful to add some more verbosity to pytest, but that hasn't helped me yet:
```
pytest -rA -l --log-cli-level debug ./test_run_config.py::test_run_config
```