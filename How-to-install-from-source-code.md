# UNDER CONSTRUCTION

Before you decides to install Yandasoft from source code, please make sure that you have already installed it the easy way, that is, using Docker container, as outlined in this page: [How to install using container](https://github.com/ATNF/yandasoft/wiki/How-to-install-using-container).

Installing from source code is a much more involved process, and at this point we are still working out the details so that the procedure can be carried out by external users.

Note that the information below is for Ubuntu 18.04. Other OS will follow later.

# Prerequisites
* Ubuntu 18.04, with its upgrades
* cmake
* flex 
* bison
* gfortran 
* git 
* g++ 
* libboost-dev 
* libboost-filesystem-dev 
* libboost-program-options-dev 
* libboost-signals-dev 
* libboost-system-dev 
* libboost-thread-dev 
* libcfitsio-dev 
* libfftw3-dev 
* libgsl-dev 
* liblog4cxx-dev 
* libopenblas-dev 
* libopenmpi-dev 
* libpython-dev 
* make 
* patch 
* python-pip 
* subversion 
* wcslib-dev 

# Steps
## 1. Change Git branch to `develop`
```
git checkout develop
```

## 2. Go to directory `/deploy/general`

## 3. Execute `build_all.sh`
```
sudo ./build_all.sh -c -a -y -r -s ubuntu -d
```
The `sudo` is to install this in the default location `/usr/local`.
This is the full usage of the command:
```
Usage: ./build_all.sh [options]

Options:
 -s <system>   Target system, supported values are osx (default), centos, ubuntu
 -x <compiler> Compiler suite to use, supported values are gcc (default) and clang
 -m <cmake>    Cmake binary to use, must be >= 3.1, defaults to cmake
 -j <jobs>     Number of parallel compilation jobs, defaults to 1
 -p <prefix>   Prefix for installation, defaults to /usr/local
 -w <workdir>  Working directory, defaults to .
 -S 	       Install system dependencies. 
 -W            Remove the working directory at the end of the build
 -C <opts      Install Casacore + cmake options
 -A <opts>     Install ASKAP dependencies + cmake options
 -R <opts>     Install casarest + cmake options
 -Y <opts>     Install YandaSoft + cmake options
 -U 	       Clean and uninstall yandasoft and dependencies (except casacore/casarest)
 -P            Use Python 3 
```