Reference: https://askubuntu.com/questions/1028830/how-do-i-install-cuda-on-ubuntu-18-04

**Note: CUDA 9.1 does not support `gcc` version later than 6**

## Configure `gcc` on Ubuntu

First check `gcc` version on your Ubuntu `gcc -v`. If `gcc` version is later than 6, you should replace it with `gcc-6`.

In `/usr/bin`, run
```
sudo rm gcc, gcc-ar, gcc-nm, gcc-ranlib g++ 
sudo ln -s gcc-6 gcc 
sudo ln -s gcc-ar-6 gcc-ar 
sudo ln -s gcc-nm-6 gcc-nm 
sudo ln -s gcc-ranlib-6 gcc-ranlib 
sudo ln -s g++-6 g++
```

## Install CUDA Toolkit
In a terminal, type:
```
sudo add-apt-repository ppa:graphics-drivers/ppa

sudo apt update

sudo ubuntu-drivers autoinstall
```
Reboot,
```
sudo apt install nvidia-cuda-toolkit gcc-6

nvcc --version
```
