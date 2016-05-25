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

### Installing [cuDNN](https://developer.nvidia.com/cudnn)

* Extract file

`tar xf cudnn-7.0-linux-x64-v3.0-prod.tar`

* Copy the library files into CUDA's include and lib folders

`sudo cp cuda/include/cudnn.h /usr/local/cuda-7.5/include`

`sudo cp cuda/lib64/libcudnn* /usr/local/cuda-7.5/lib64`

***

### Installing [Caffe](https://github.com/BVLC/caffe)

`git clone https://github.com/BVLC/caffe`

`sudo apt-get install libprotobuf-dev libleveldb-dev 
  libsnappy-dev libopencv-dev libboost-all-dev libhdf5-serial-dev 
  libgflags-dev libgoogle-glog-dev liblmdb-dev protobuf-compiler 
  libatlas-base-dev`

`cd ~/caffe/python`

`for req in $(cat requirements.txt); do sudo pip install $req; done`

`cd ~/caffe`

`cp Makefile.config.example Makefile.config`
 

`make all`

`make py`