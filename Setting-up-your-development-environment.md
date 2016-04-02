# Using your own computer

These instructions are written assuming you start with a clean installation of Ubuntu, and can be lightly modified for other Linux distros or OS X.

## Installing Python

We will compile and install Python from source, rather than depending on the version shipped with Ubuntu. Why? 
* Installing our own packages should not interfere with the OS installation.
* We can install the latest version of Python (2.7.11 as of this writing) without waiting for Ubuntu to package it with the stable release.
* It's good practice for isolating your dependencies - beyond the source installation, we will also be using Virtualenv to manage installed packages on a per-project basis.

Make sure these packages are installed:
* wget
* git
* build-essential (includes make, gcc, and g++)
* libz-dev
* libreadline-dev
* libssl-dev
* libncursesw5-dev
* libgdbm-dev
* libsqlite3-dev
* libbz2-dev
* libc6-dev

Download the latest version of Python:
https://www.python.org/ftp/python/2.7.11/Python-2.7.11.tgz

Extract the tarball:
```
tar zxf Python-2.7.11.tgz
cd Python-2.7.11
```
Configure and compile the binary:
```
./configure --enable-shared --enable-unicode=ucs4 LDFLAGS="-Wl,-rpath /usr/local/lib"
make > out.txt
```
Python has now been compiled, but not installed. Before you do that, check the output and make sure that all essential modules were compiled. At the end of `out.txt`, you may see something like this:
```
Python build finished, but the necessary bits to build these modules were not found:
_bsddb             _tkinter           bsddb185        
dl                 imageop            sunaudiodev     
```
This is fine, all of those modules are deprecated or unnecessary. Make sure everything works:
```
make test
```
Assuming everything is fine, install this compilation system-wide:
```
sudo make install
```

## Install and create a virtualenv

This virtual environment is where you will keep all your project dependencies. By isolating dependencies on a per-project basis, then different projects can have different sets of dependencies (potentially multiple versions of the same dependency) without breaking each other. In this case, there's only one project, but it's a good practice to have.

Install pip and virtualenv:
```
wget https://bootstrap.pypa.io/get-pip.py
sudo python get-pip.py
sudo pip install virtualenv
```
Pip and virtualenv are now installed system wide. To create a virtualenv:
```
mkdir ~/virtualenvs && cd ~/virtualenvs
virtualenv ruddweb
```
To start using this environment, run:
```
source ~/virtualenvs/ruddweb/bin/activate
```
After activating the virtualenv, the Python binary and packages you run/install are all contained in this environment (use pip to install any Python packages you require). You may also want to add this to your `.bashrc`:
```
alias source-ruddweb="source $HOME/virtualenvs/ruddweb/bin/activate"
```
