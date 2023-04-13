a Cray environment at PDC, Sweden.

## GROMACS 2023, gmxapi 0.4.1, brer-md, Python 3.9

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

## Get an interactive job

eirrgang has not done this yet...

## Prepare the environment

```shell
module load cray-python/3.9.12.1 PDC/22.06 cmake/3.23.0 cray-fftw/3.3.10.1
python -m venv --system-site-packages py39mpi23
. py39mpi23/bin/activate
```

Warning: if you do additional `module` load/unload commands, your Python virtual environment will probably get confused, and you may have to `deactivate; . ~/py39mpi23/bin/activate` again. However, that might also break other module environments, requiring `module unload cmake; module load cmake/3.23.0` again.

```shell
pip install --upgrade pip setuptools wheel
pip install --upgrade pybind11
```

The Cray MPICH version with this tool chain seems to be mpich 8.1.17. The system-provided mpi4py seems to be built with a slightly older version, but I expect it will be compatible.

## Build and test the software

```shell
mkdir software
cd software

wget ftp://ftp.gromacs.org/gromacs/gromacs-2023.tar.gz
tar xvf gromacs-2023.tar.gz
cd gromacs-2023
mkdir build
cd build
cmake .. -DCMAKE_INSTALL_PREFIX=$HOME/install/gromacs23-mpi -DGMX_MPI=ON -DGMX_HWLOC=ON -DGMX_INSTALL_LEGACY_API=ON
cmake --build . --target install -- -j10
cd ..; cd ..

. $HOME/install/gromacs23-mpi/bin/GMXRC
pip install --no-build-isolation gmxapi
```

### GPU

wip