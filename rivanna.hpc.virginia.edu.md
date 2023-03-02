# rivanna.hpc.virginia.edu

One of the main HPC environments used for development and testing of the [brer](https://github.com/kassonlab/brer_plugin) and [run_brer](https://github.com/kassonlab/run_brer) packages is [rivanna](https://www.rc.virginia.edu/userinfo/rivanna/overview/) at the University of Virginia.

# Recipes for software stacks

There does not seem to be a self-consistent Python installation and compiler toolchain for CUDA-enabled GROMACS 2019 and mpi4py+gmxapi. Sorry.

## GROMACS 2023

**TODO: document the GPU-enabled path that rivanna users are more likely to want**

**TODO: try to determine whether thread-MPI or MPI GROMACS is preferable on rivanna with/without GPU**

### `modules-rivanna`

I put this file in my home directory and "source"

```shell
module load gcc/9.2.0 cuda/11.0.228 openmpi/3.1.6 python/3.8.8 cmake/3.23.3 openblas/0.3.7 scalapack/2.1.0 fftw/3.3.8
```
### `build-gromacs2023.sh`

wget ftp://ftp.gromacs.org/gromacs/gromacs-2023.tar.gz

```shell
. $HOME/modules-rivanna
module load ninja
mkdir gromacs
cd gromacs
wget ftp://ftp.gromacs.org/gromacs/gromacs-2023.tar.gz
tar zxvf gromacs-2023.tar.gz
cd gromacs-2023
mkdir build
cd build
cmake .. -DCMAKE_INSTALL_PREFIX=$HOME/install/gromacs2023-mpi \
    -DGMX_INSTALL_LEGACY_API=ON \
    -DGMX_MPI=ON \
    -G Ninja
cmake --build . --target install
```

### virtual environment

I already loaded the python 3.8 environment module.

```shell
python -m venv gmx23_mpi
. gmx23_mpi/bin/activate
python -m pip install --upgrade pip setuptools wheel
```

### gmxapi
with the above venv active,

```shell
. $HOME/install/gromacs2023-mpi/bin/GMXRC
pip cache remove gmxapi
pip install gmxapi
```

### brer

With the above venv active, and the GMXRC sourced,

```shell
pip cache remove brer-md
pip install --pre brer-md
```

## WARNING (out of date)

The following page was borrowed from the run_brer repo and probably needs some updates. (Please contribute!)

## GROMACS 2022

### `modules-rivanna`

I put this file in my home directory and "source"

```shell
module load gcc/9.2.0 cuda/11.0.228 openmpi/3.1.6 python/3.8.8
```

### `build-gromacs2022.sh`

Normally, I would suggest to configure and build in a job running on the intended compute node architecture to make the best use of automatic hardware detection features in the GROMACS build system. E.g. `ijob --nodes=1 --ntasks=1 --time=1:00:00 -A kas_dev --partition=gpu --gres=gpu:v100 --cpus-per-task=10`. However, for some reason, the CPU detection stuff doesn't seem to work right on the GPU compute nodes. CMake seems to find a reasonable configuration when the `AVX2_256` instruction set is specified explicitly.

The following uses a source distribution for the GROMACS release. If local development will be necessary, clone the repository instead.

```shell
. $HOME/modules-rivanna
module load ninja
export INSTALL=$HOME/install/gromacs2022-threadmpi-gpu
mkdir gromacs
cd gromacs
wget ftp://ftp.gromacs.org/gromacs/gromacs-2022.tar.gz
tar zxvf gromacs-2022.tar.gz
cd gromacs-2022
mkdir build
cd build
cmake .. -DCMAKE_INSTALL_PREFIX=$INSTALL \
    -DGMX_INSTALL_LEGACY_API=ON \
    -DGMX_MPI=OFF \
    -DGMX_GPU=CUDA \
    -DGMX_SIMD=AVX2_256 \
    -G Ninja
cmake --build . --target install
```

Then, don't forget to exit the interactive job!

### `setup-python.sh`

After loading the `ninja` module, I find I have to reload the python module.

Also (**warning**), the system `pip` installation may not be hidden by the virtual environment `pip` until you upgrade it.
Moreover, every time you `module load` python, your virtual environment paths get superseded. Make sure to load the required
rivanna modules *before* activating the virtual environment.
Forgetting to do so will result in packages being installed to your non-venv "user" directory (`~/.local`) instead of
to *e.g.* `/home/mei2n/venv/gmxapi-tmpi-gpu/lib/python3.8/site-packages`, and inability to find `libpython`, which is **very confusing**.

```
module unload python
module load gcc/9.2.0 cuda/11.0.228 openmpi/3.1.6 python/3.8.8

. ~/install/gromacs2022-mpi-gpu/bin/GMXRC

python -m venv --system-site-packages ~/venv/gmxapi-tmpi-gpu
. ~/venv/gmxapi-tmpi-gpu/bin/activate
python -m pip install --upgrade pip setuptools

pip install gmxapi
```

### `install-brer.sh`

```shell
git clone https://github.com/kassonlab/brer_plugin.git
pushd brer_plugin
 mkdir build
 pushd build
  cmake ..
  make
  make install
 popd
popd

git clone https://github.com/kassonlab/run_brer.git
pushd run_brer
 pip install .
popd
```

## TODO

I have not actually run test jobs with the resulting installation.