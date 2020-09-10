**Reference:** http://manual.gromacs.org/current/install-guide/index.html

**Note: All the installation tutorials in this page are for Gromacs 2020.3 and Ubuntu 18.04**

## Download Package
Download Gromacs 2020.3 from http://manual.gromacs.org/documentation/2020.3/download.html using `wget`.

## Install Gromacs with GPU and CUDA enabled
Follow the steps in `Quick and dirty installation` on official documentation. For the `cmake` step, add CUDA related arguments such as
```
cmake .. -DGMX_BUILD_OWN_FFTW=ON -DREGRESSIONTEST_DOWNLOAD=ON -DGMX_GPU=ON -DCUDA_TOOLKIT_ROOT_DIR=/usr/local/cuda
```
Differences may exist depending on your CUDA toolkit path.