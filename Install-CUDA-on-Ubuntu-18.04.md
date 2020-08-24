Reference: https://askubuntu.com/questions/1028830/how-do-i-install-cuda-on-ubuntu-18-04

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
