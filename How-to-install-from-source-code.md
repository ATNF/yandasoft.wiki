# UNDER CONSTRUCTION

Before you decides to install Yandasoft from source code, please make sure that you have already installed it the easy way, that is, using Docker container, as outlined in this page: [How to install using container](https://github.com/ATNF/yandasoft/wiki/How-to-install-using-container).

Installing from source code is a much more involved process, and at this point we are still working out the details so that the procedure can be carried out by external users.

# Prerequisites
TODO: Fill in prerequisites

# Steps
1. Change Git branch to `develop`
```
git checkout develop
```

2. Go to directory `/deploy/general`

3. Execute `build_all.sh`
```
sudo ./build_all.sh -c -a -y -r -s ubuntu -d
```
The `sudo` is to install this in the default location `/usr/local`.
