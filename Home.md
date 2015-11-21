Welcome to the caffe-install wiki!

## Pre-requirements
* [Ubuntu](http://www.ubuntu.com) 14.04.x OS
* GPU (Nvidia or AMD) card and Driver
* [CUDA](https://developer.nvidia.com/cuda-downloads) is required for GPU mode.
* OpenCL (Optional) for AMD card use [AMD APP SDK](http://developer.amd.com/tools-and-sdks/opencl-zone/amd-accelerated-parallel-processing-app-sdk/).

## Install Caffe with CUDA only ([BVLC](https://github.com/BVLC/caffe))

### Update and upgrade repository ubuntu

`sudo apt-get update -y`

`sudo apt-get upgrade -y`

### Installing CUDA 
* Installation of required tools

`sudo apt-get install -y gcc g++ gfortran build-essential git wget linux-image-generic libopenblas-dev python-dev python-pip python-nose python-numpy python-scipy`

* Downloading recent version of CUDA 7.5

`wget http://developer.download.nvidia.com/compute/cuda/7.5/Prod/local_installers/cuda-repo-ubuntu1404-7-5-local_7.5-18_amd64.deb`

* Installing CUDA

`sudo dpkg -i cuda-repo-ubuntu1404-7-5-local_7.5-18_amd64.deb`

`sudo apt-get update`

`sudo apt-get install cuda`
 
* Setting the environment variables so CUDA will be found

`echo -e "\nexport PATH=/usr/local/cuda/bin:$PATH" >> ~/.bashrc`

`echo -e "\nexport LD_LIBRARY_PATH=/usr/local/cuda/lib64" >> ~/.bashrc`

`sudo reboot`

* Installing cuDNN


***




`git clone https://github.com/BVLC/caffe`

## Install Caffe with CUDA and OpenCL ([naibaf7](https://github.com/naibaf7/caffe))

`git clone https://github.com/naibaf7/caffe`