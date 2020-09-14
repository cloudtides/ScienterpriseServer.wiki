**Reference:** http://manual.gromacs.org/current/install-guide/index.html

**Note: All the installation tutorials in this page are for Gromacs 2020.3 and Ubuntu 18.04**

## Download Package
Download Gromacs 2020.3 from http://manual.gromacs.org/documentation/2020.3/download.html using `wget`.

## Install Gromacs with GPU and CUDA support
Follow the steps in `Quick and dirty installation` on official documentation. For the `cmake` step, add CUDA related arguments such as
```
cmake .. -DGMX_BUILD_OWN_FFTW=ON -DREGRESSIONTEST_DOWNLOAD=ON -DGMX_GPU=ON -DCUDA_TOOLKIT_ROOT_DIR=/usr/local/cuda
```
Differences may exist depending on your CUDA toolkit path.

## Install Gromacs with MPI cluster support
Follow `Quick and dirty cluster installation` on official documentation:

> On a cluster where users are expected to be running across multiple nodes using MPI, make one installation similar to the above, and another using -DGMX_MPI=on and which is building only mdrun, because that is the only component of GROMACS that uses MPI. The latter will install a single simulation engine binary, i.e. mdrun_mpi when the default suffix is used. Hence it is safe and common practice to install this into the same location where the non-MPI build is installed.

So first install a quick and dirty version, then in the same build directory, build with
```
cmake .. -DGMX_MPI=on -DGMX_BUILD_MDRUN_ONLY=ON
make
make check
sudo make install
```
