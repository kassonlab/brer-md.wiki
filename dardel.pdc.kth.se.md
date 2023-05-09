[Dardel](https://www.pdc.kth.se/hpc-services/computing-systems/dardel-1.1043529) is a [Cray environment](https://www.pdc.kth.se/support/documents/basics/quickstartdardel.html#the-cray-programming-environment) at PDC, Sweden.

## Quick start installation notes (Work In Progress)

For convenience and reproducibility, we will install what we can into the shared project directory: `/cfs/klemming/projects/snic/membrane-infection/`

Once this is done, we can set up and use venvs for different gromacs configurations as follows.

First:

```shell
export PROJECT=/cfs/klemming/projects/snic/membrane-infection
export SOURCES=/cfs/klemming/home/e/ervi/sources
export GROMACS_SRC=$SOURCES/gromacs-v2023.1
export GMXAPI_SRC=$SOURCES/gmxapi-0.4.1rc2
export BRER_SRC=$SOURCES/brer-md-2.0.0b10
```

#### tMPI GROMACS without GPU

First time environment creation:
```shell
export PREFIX=$PROJECT/install
export GROMACS_DIR=$PREFIX/gromacs23-tmpi/
# module commands
. $PREFIX/modules.sh
# first time environment setup
python -m venv --system-site-packages ~/py39tmpi23
. ~/py39tmpi23/bin/activate
python -m ensurepip
python -m pip install --upgrade pip
pip install --upgrade setuptools wheel
pip install --upgrade pybind11 pytest
pip install --no-build-isolation $GROMACS_DIR/share/gmxapi-0.4.1rc2-cp39-cp39-linux_x86_64.whl
pip install --no-build-isolation $GROMACS_DIR/share/brer_md-2.0.0b10-cp39-cp39-linux_x86_64.whl
```

Subsequent usage (include the following in job scripts):
```shell
# generic
export PROJECT=/cfs/klemming/projects/snic/membrane-infection
export SOURCES=/cfs/klemming/home/e/ervi/sources
export GROMACS_SRC=$SOURCES/gromacs-v2023.1
export GMXAPI_SRC=$SOURCES/gmxapi-0.4.1rc2
export BRER_SRC=$SOURCES/brer-md-2.0.0b10
# config specific
export PREFIX=$PROJECT/install
. $PREFIX/modules.sh
. ~/py39tmpi23/bin/activate
```

Sample test job: 1 proc, 4 cores
```shell
#SBATCH --ntasks 1
#SBATCH --cpus-per-task 4
#SBATCH -A snic2022-3-22
#SBATCH -p shared
export PROJECT=/cfs/klemming/projects/snic/membrane-infection
export SOURCES=/cfs/klemming/home/e/ervi/sources
export GMXAPI_SRC=$SOURCES/gmxapi-0.4.1rc2
export BRER_SRC=$SOURCES/brer-md-2.0.0b10
export PREFIX=$PROJECT/install
. $PREFIX/modules.sh
. ~/py39tmpi23/bin/activate

# gmxapi test
srun -n 1 -c 4 `which python` -m pytest -x -rA -l --log-cli-level debug $GMXAPI_SRC/test
# brer test
srun -n 1 -c 4 `which python` -m pytest -x -rA -l --log-cli-level debug $BRER_SRC/tests
```

Sample test job: 2 procs, 8 cores
```shell
#SBATCH --ntasks 1
#SBATCH --cpus-per-task 4
#SBATCH -A snic2022-3-22
#SBATCH -p shared
export PROJECT=/cfs/klemming/projects/snic/membrane-infection
export SOURCES=/cfs/klemming/home/e/ervi/sources
export GMXAPI_SRC=$SOURCES/gmxapi-0.4.1rc2
export BRER_SRC=$SOURCES/brer-md-2.0.0b10
export PREFIX=$PROJECT/install
. $PREFIX/modules.sh
. ~/py39tmpi23/bin/activate

# gmxapi test
srun -n 2 -c 4 `which python` -m mpi4py -m pytest -x -rA -l $GMXAPI_SRC/test
# brer-md needs more testing wrt MPI ensembles.
```


#### tMPI GROMACS with GPU
/cfs/klemming/projects/snic/membrane-infection/install-tmpi-gpu/
#### MPI GROMACS without GPU
/cfs/klemming/projects/snic/membrane-infection/install-mpi/
#### MPI GROMACS with GPU
/cfs/klemming/projects/snic/membrane-infection/install-mpi-gpu/

##

The following notes describe how the quick start resources are prepared.

## Tool chains

Reference PDC docs on the [cray programming environment](https://www.pdc.kth.se/support/documents/basics/quickstartdardel.html#the-cray-programming-environment)

Normally, we would probably want:
* PrgEnv-cray (default)
* cray-libsci
* cray-fftw
* cray-mpich

All of the above are supposedly associated with `module load PDC`, but do not seem to be loaded automatically.

The [provided GROMACS module](https://www.pdc.kth.se/software/software/GROMACS/cpe22.06/2023-cpeGNU-22.06/index_using.html)
(`module load PDC/22.06` and then either `gromacs/2023-cpeGNU-22.06` or `gromacs/2023-cpeGNU-22.06-gpu`) **does not** provide the gmxapi support library or legacy headers (needed for pluggable restraints).
This module provides multiple gromacs installations, though, and would [confuse CMake](https://gitlab.com/gromacs/gromacs/-/issues/4334), anyway.

We may make reference to the [easybuild recipe](https://www.pdc.kth.se/software/software/GROMACS/cpe22.06/2023-cpeGNU-22.06/index_building.html)
It indicates a preference for a non-default (cpeGNU) toolchain. (*TBD:* I have sent an email to ask why this seemed appropriate to the admins.)

Also note that the provided installation was built with `craype-hugepages8M` loaded.

The [GPU build recipe](https://github.com/PDC-support/PDC-SoftwareStack/blob/master/easybuild/easyconfigs/g/gromacs-2023-cpeGNU-22.06-gpu.eb) has even more interesting stuff to consider.

Or we might prefer to try to [extend their Spack environment](https://www.pdc.kth.se/support/documents/software_development/spack.html).

### MPI

Note: On Cray systems, it can be a problem to try to build software (including auto-detecting hardware) on a login node instead of during a compute job. Tests will fail with srun errors. Importing compiled Python modules will probably fail with something like
```
$ . $HOME/install/gromacs23-mpi/bin/GMXRC
$ pip install --no-build-isolation gmxapi
$ python
>>> import gmxapi._gmxapi
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ImportError: /opt/cray/pe/lib64/libsci_cray_mp.so.5: cannot allocate memory in static TLS block
```
This error can be avoided by setting `LD_PRELOAD=/opt/cray/pe/lib64/cce/libcraymp.so.1`, but it is not clear to me why this should be necessary (why it isn't set by default, for instance, and what its actual affect is).

## Allocation

Eric (ervi) has access under project SNIC 2021/3-26. This translates to `-A snic2022-3-22` for job submission, according to `projinfo`.

The GPU nodes are [not well documented](https://www.pdc.kth.se/support/documents/run_jobs/job_scheduling.html#dardel-partitions) but [Building for AMD GPUs](https://www.pdc.kth.se/support/documents/software_development/development_gpu.html#build-and-run-examples) indicates there is a `gpu` partition accessible with `-p gpu`

### Interactive jobs

Interactive jobs aren't really interactive. You don't get an interactive shell on a compute node. Rather, you can get a job allocation with `salloc` and you drop into a subshell on the same node with a bunch of environment variable updates. Then you can run `srun ...` until your allocation times out or you `exit`.

## Get the sources

**Provisional: we hit a maximum number of files, so I'm currently sharing `SOURCES=/cfs/klemming/home/e/ervi/sources` instead.**

```shell
umask 0002
mkdir -p /cfs/klemming/projects/snic/membrane-infection/sources
export SOURCES=/cfs/klemming/projects/snic/membrane-infection/sources
```

```shell
cd $SOURCES
wget https://gitlab.com/gromacs/gromacs/-/archive/v2023.1/gromacs-v2023.1.tar.bz2
tar xvf gromacs-v2023.1.tar.bz2
export GROMACS_SRC=$PWD/gromacs-v2023.1
```

```shell
cd $SOURCES
wget https://test-files.pythonhosted.org/packages/f9/40/9bc480c86ea1dc12736d740e50a0c4007196e598d57bd4644f1a3ca45e51/gmxapi-0.4.1rc2.tar.gz
tar xvf gmxapi-0.4.1rc2.tar.gz
export GMXAPI_SRC=$PWD/gmxapi-0.4.1rc2
```

```shell
cd $SOURCES
wget https://files.pythonhosted.org/packages/9e/27/522faac1c632c4ef826470a8d7774ef138f77050553abb08a5a980167adc/brer-md-2.0.0b10.tar.gz
tar xvf brer-md-2.0.0b10.tar.gz
export BRER_SRC=$PWD/brer-md-2.0.0b10
```

## tmpi-GROMACS 2023, gmxapi 0.4.1rc2, brer-md, Python 3.9

### Prepare the environment

Make sure to get the mpi4py provided by the sysadmins! Use `--system-site-packages`.

```shell
module load PDC/22.06
module load cpeGNU/22.06
module load craype-hugepages8M cmake/3.23.0 cray-fftw/3.3.10.1 cray-python/3.9.12.1 
python -m venv --system-site-packages ~/py39tmpi23
. ~/py39tmpi23/bin/activate
python -m ensurepip
python -m pip install --upgrade pip
pip install -r $GROMACS_SRC/python_packaging/gmxapi/requirements.txt
```

Warning: if you do additional `module` load/unload commands, your Python virtual environment will probably get confused, and you may have to `deactivate; . ~/py39mpi23/bin/activate` again. However, that might also break other module environments, requiring `module unload cmake; module load cmake/3.23.0` again.

```shell
pip install --upgrade pip setuptools wheel
pip install --upgrade pybind11 pytest
```

The Cray MPICH version with this tool chain seems to be mpich 8.1.17. The system-provided mpi4py seems to be built with a slightly older version, but I expect it will be compatible.

### Build and test the software

#### GROMACS

```shell
cd
mkdir build-tmpi
cd build-tmpi
cmake $GROMACS_SRC -DCMAKE_INSTALL_PREFIX=$GROMACS_DIR -DGMX_MPI=OFF -DCMAKE_BUILD_TYPE=Release -DGMX_BUILD_OWN_FFTW=OFF -DGMX_SIMD=AVX2_256 -DGMX_OPENMP=ON -DGMXAPI=ON -DGMX_INSTALL_LEGACY_API=ON
cmake --build . --target install -- -j10
cd
```

#### gmxapi

```shell
. $GROMACS_DIR/bin/GMXRC
# Building from local sources ignores the build cache.
#pip cache remove gmxapi
pip install --no-build-isolation $GMXAPI_SRC
# Alternatively, build a wheel for future reuse.
pip install build
python -m build --wheel -n $GMXAPI_SRC
cp dist/*whl $GROMACS_DIR/share
```

```shell
salloc -n 1 -A snic2022-3-22 -p shared
srun -n 1 `which python` -m pytest -x -rA -l --log-cli-level debug $GMXAPI_SRC/test
exit
```

```shell=
salloc -n 2 -A snic2022-3-22 -p shared
srun -n 2 `which python` -m mpi4py -m pytest -x -rA -l ~/software/gmxapi-0.4.1rc2/test/
exit
```

#### brer-md

```shell
pip install --no-build-isolation $BRER_SRC
# Alternatively, build a wheel for future reuse.
pip install -r $BRER_SRC/requirements.txt
pip install build
python -m build --wheel -n $BRER_SRC
cp $BRER_SRC/dist/*whl $GROMACS_DIR/share
```

This ran in 2 minutes for me.

```shell
salloc -n 1 -A snic2022-3-22 -p shared
cd $BRER_SRC/tests
srun -n 1 `which python` -m pytest .
exit
```

This isn't as much faster as we hope for various reasons, including run time parameter defaults in the test suite. (They mostly use from 1 to 4 cores.) It ran in 80 seconds for me, which isn't bad, really.

```shell
salloc -n 1 -c 64 -A snic2022-3-22 -p shared
cd $BRER_SRC/tests
srun -n 1 -c 64 `which python` -m pytest .
exit
```

# Tested up to HERE

## GPU tmpi-GROMACS 2023, gmxapi 0.4.1rc2, brer-md, Python 3.9

### Prepare the environment

Make sure to get the mpi4py provided by the sysadmins! Use `--system-site-packages`.

```shell
module load PDC/22.06
module load cpeGNU/22.06
module load craype-hugepages8M cmake/3.23.0 craype-accel-amd-gfx90a cray-fftw/3.3.10.1 rocm/5.3.3 hipsycl/0.9.4-cpeGNU-22.06-rocm-5.3.3-llvm cray-python/3.9.12.1
python -m venv --system-site-packages ~/py39tmpi23gpu
. ~/py39tmpi23gpu/bin/activate
python -m ensurepip
python -m pip install --upgrade pip
```

```shell
pip install --upgrade pip setuptools wheel
pip install --upgrade pybind11
```

### Build and test the software

```shell
mkdir software
cd software

wget ftp://ftp.gromacs.org/gromacs/gromacs-2023.1.tar.gz
tar xvf gromacs-2023.1.tar.gz
cd gromacs-2023.1
mkdir build-tmpi-gpu
cd build-tmpi-gpu
cmake $GROMACS_SRC -DCMAKE_INSTALL_PREFIX=$GROMACS_DIR \
    -DGMX_MPI=OFF -DGMX_INSTALL_LEGACY_API=ON -DCMAKE_BUILD_TYPE=Release -DGMX_BUILD_OWN_FFTW=OFF \
    -DGMX_SIMD=AVX2_256 -DGMX_OPENMP=ON -DGMXAPI=ON \
    -DCMAKE_C_COMPILER=${ROCM_PATH}/llvm/bin/clang \
    -DCMAKE_CXX_COMPILER=${ROCM_PATH}/llvm/bin/clang++ \
    -DGMX_GPU=SYCL -DGMX_SYCL_HIPSYCL=ON -DHIPSYCL_TARGETS='hip:gfx90a' 
# TODO: Why no GMX_HWLOC=ON?
cmake --build . --target install -- -j10
cd ..; cd ..

. $GROMACS_DIR/bin/GMXRC
pip cache purge
pip install -r $GROMACS_SRC/python_packaging/gmxapi/requirements.txt
pip install --no-build-isolation gmxapi
srun -n 1 `which python` -m pytest -x -rA -l $GMXAPI_SRC/test
```

Note that full MPI testing looks something more like
`${MPIEXEC_EXECUTABLE} -n 4 ${PYTHON_EXECUTABLE} -m mpi4py -m pytest -x -rA -l --log-cli-level ERROR ${CMAKE_CURRENT_SOURCE_DIR}`

There may be a handful of commits in the main brer repo that aren't yet on test.pypi.org, so go ahead and get the source archive (which conveniently includes all the test stuff, too).

```
wget https://github.com/kassonlab/brer-md/archive/refs/heads/main.tar.gz
tar xvf main.tar.gz
pip cache remove brer_md
pip install ./brer-md-main
cd brer-md-main/tests
pytest .
```

## MPI-GROMACS 2023, gmxapi 0.4.1rc2, brer-md, Python 3.9

### Prepare the environment

Make sure to get the mpi4py provided by the sysadmins! Use `--system-site-packages`.

```shell
module load cray-python/3.9.12.1 PDC/22.06 cmake/3.23.0 cray-fftw/3.3.10.1
python -m venv --system-site-packages ~/py39mpi23
. ~/py39mpi23/bin/activate
python -m ensurepip
python -m pip install --upgrade pip
```

Warning: if you do additional `module` load/unload commands, your Python virtual environment will probably get confused, and you may have to `deactivate; . ~/py39mpi23/bin/activate` again. However, that might also break other module environments, requiring `module unload cmake; module load cmake/3.23.0` again.

```shell
pip install --upgrade pip setuptools wheel
pip install --upgrade pybind11
```

The Cray MPICH version with this tool chain seems to be mpich 8.1.17. The system-provided mpi4py seems to be built with a slightly older version, but I expect it will be compatible.

### Build and test the software

```shell
mkdir software
cd software

wget ftp://ftp.gromacs.org/gromacs/gromacs-2023.1.tar.gz
tar xvf gromacs-2023.1.tar.gz
cd gromacs-2023.1
mkdir build
cd build
cmake .. -DCMAKE_INSTALL_PREFIX=$HOME/install/gromacs23-mpi -DGMX_MPI=ON -DGMX_HWLOC=ON -DGMX_INSTALL_LEGACY_API=ON
cmake --build . --target install -- -j10
cd ..; cd ..

. $HOME/install/gromacs23-mpi/bin/GMXRC
pip cache remove gmxapi
pip install --no-build-isolation gmxapi
pytest gromacs-2023/python_packaging/gmxapi/test
```

Note that full MPI testing looks something more like
`${MPIEXEC_EXECUTABLE} -n 4 ${PYTHON_EXECUTABLE} -m mpi4py -m pytest -x -rA -l --log-cli-level ERROR ${CMAKE_CURRENT_SOURCE_DIR}`

There may be a handful of commits in the main brer repo that aren't yet on test.pypi.org, so go ahead and get the source archive (which conveniently includes all the test stuff, too).

```
wget https://github.com/kassonlab/brer-md/archive/refs/heads/main.tar.gz
tar xvf main.tar.gz
pip cache remove brer_md
pip install ./brer-md-main
cd brer-md-main/tests
pytest .
```
