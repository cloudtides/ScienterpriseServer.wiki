## Install MPI Library
Either `OpenMPI` or `MPICH2` could be installed. Make sure the same version is installed on each machine of the cluster.

For `OpenMPI`, run
```
sudo apt-get install openmpi-bin openmpi-common libopenmpi2 libopenmpi-dev
```
Type `mpiexec --version` to check whether installed successfully.

For `MPICH2`, refer to https://mpitutorial.com/tutorials/installing-mpich2/

## Set Up Cluster
Follow the steps in https://mpitutorial.com/tutorials/running-an-mpi-cluster-within-a-lan/.

If passwordless `ssh` fails, try another method in https://stackoverflow.com/questions/7439563/how-to-ssh-to-localhost-without-password.