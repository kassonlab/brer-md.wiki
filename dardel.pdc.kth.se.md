[Dardel](https://www.pdc.kth.se/hpc-services/computing-systems/dardel-1.1043529) is a [Cray environment](https://www.pdc.kth.se/support/documents/basics/quickstartdardel.html#the-cray-programming-environment) at PDC, Sweden.

## Tool chains

Reference PDC docs on the [cray programming environment](https://www.pdc.kth.se/support/documents/basics/quickstartdardel.html#the-cray-programming-environment)

Normally, we would probably want:
* PrgEnv-cray (default)
* cray-libsci
* cray-fftw
* cray-mpich

All of the above are associated with `module load PDC`, but do not seem to be loaded automatically.

The [provided GROMACS module](https://www.pdc.kth.se/software/software/GROMACS/cpe22.06/2023-cpeGNU-22.06/index_using.html)
(`module load PDC/22.06` and then either `gromacs/2023-cpeGNU-22.06` or `gromacs/2023-cpeGNU-22.06-gpu`) **does not** provide the gmxapi support library or legacy headers (needed for pluggable restraints).
This module provides multiple gromacs installations, though, and would [confuse CMake](https://gitlab.com/gromacs/gromacs/-/issues/4334), anyway.

We may make reference to the [easybuild recipe](https://www.pdc.kth.se/software/software/GROMACS/cpe22.06/2023-cpeGNU-22.06/index_building.html)
It indicates a preference for a non-default (cpeGNU) toolchain. (*TBD:* I have sent an email to ask why this seemed appropriate to the admins.)

Also note that the provided installation was built with `craype-hugepages8M` loaded.

The [GPU build recipe](https://github.com/PDC-support/PDC-SoftwareStack/blob/master/easybuild/easyconfigs/g/gromacs-2023-cpeGNU-22.06-gpu.eb) has even more interesting stuff to consider.

Or we might prefer to try to [extend their Spack environment](https://www.pdc.kth.se/support/documents/software_development/spack.html).

## Allocation

Eric (ervi) has access under project SNIC 2021/3-26. I _think_ this translates to `-A snic2022-6-381` for job submission...

I have [not found documentation](https://www.pdc.kth.se/support/documents/run_jobs/job_scheduling.html#dardel-partitions) about GPU nodes. 

[Building for AMD GPUs](https://www.pdc.kth.se/support/documents/software_development/development_gpu.html#build-and-run-examples) indicates there is a `gpu` partition, but I don't know what the node resources are or how scheduling works.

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

### GPU

wip