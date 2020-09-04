Before you begin, ensure your Ubuntu packages are up-to-date by running:
```sh
sudo apt update
sudo apt upgrade
```

# Installing the Basics
## pyenv
Since a specific version of Python is required for PyGAMMA as well as the MATLAB Python Engine, installing and managing different versions of Python via `pyenv` is recommended. Download pyenv from <a href="https://github.com/pyenv/pyenv">here</a>. There are installation instructions on that link, but a summary is provided here for **installing `pyenv` into a shared location.**

1. First install required dependencies for compiling and installing Python.
```sh
sudo apt-get install -y build-essential libssl-dev zlib1g-dev libbz2-dev \
libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev \
xz-utils tk-dev libffi-dev liblzma-dev python-openssl git
```
2. Install `pyenv` into a shared location.
```sh
cd /opt/pyenv/
sudo git clone git://github.com/yyuu/pyenv.git pyenv
```
3. Add the following lines to the end of `~/.profile`.
```sh
export PYENV_ROOT=/opt/pyenv/
export PATH="$PYENV_ROOT/bin:$PATH"
if command -v pyenv 1>/dev/null 2>&1; then
        eval "$(pyenv init - --no-rehash)"
fi
```
4. Add the following lines to the end of `/root/.profile`. _You may need administrative priveleges to complete this action._
```sh
export PYENV_ROOT=/opt/pyenv/
export PATH="$PYENV_ROOT/bin:$PATH"
if command -v pyenv 1>/dev/null 2>&1; then
        eval "$(pyenv init -)"
fi
```
5. Add `/opt/pyenv/shims` and `/opt/pyenv/bin` to the `secure_path` variable in the `/etc/sudoers` file. _You may need administrative priveleges to complete this action._
```sh
secure_path = /opt/pyenv/shims:/sbin:/bin:/usr/sbin:/usr/bin:/opt/pyenv/bin
```
## Python
Python 3.7.7 is required as PyGAMMA does not yet support Python 3.8. Python 2.7.18 is also required as the installation script for FSL does not yet support Python 3. To install both these versions of python on your Ubuntu machine, use the following commands:
```sh
sudo -i pyenv install -v 3.7.7
sudo -i pyenv install -v 2.7.18
```
To set the default version of Python to be 3.7.7 on your machine, type:
```sh
sudo -i pyenv global 3.7.7
```


# Obtaining the Software
## Downloading a Specific Version
You can download a specific version of the software via the "Releases" page (<https://github.com/dwong263/MAGIQ/releases>). Place this source code into an easily locatable folder and and extract it. This folder will be referred to as the <Software Folder> in subsequent instructions.

## Using Git
You can use git to clone the GitHub repository and obtain the software. This allows you to contribute to the code development and easily pull the latest changes onto your computer.

1. To keep all the software in one place, it is suggested that you install MAGIQ within an easily locatable folder. This folder will be referred to as the <Software Folder> in subsequent instructions.
2. Navigate to that folder in a Terminal window (cd <Software Folder>) and clone the MAGIQ repository:
```sh
git clone https://github.com/dwong263/MAGIQ
```

## Setting the Environment
Set the local python environment to version 3.7.7.
```sh
cd <Software Folder>/MAGIQ
pyenv local 3.7.7
```











## Installing IDL
1. From the <a href="https://harrisgeospatial.flexnetoperations.com/control/xlsv/home">L3Harris Geospatial Download and License Center</a>, download the command line installer for Linux (IDL 8.7.3 for Linux (command line installer)).
2. In a terminal window, navigate to the download folder, extract the archive, and run the installation script.
```sh
tar -xzvf idl873-mac.tar.gz
sudo bash install.sh
```
3. Follow the prompts to install IDL.

**Notes:**

* When it asks you for an installation path, simply hit enter to install in the default location.
* Answer 'n' when you are asked to install ENVI, ENVI Classic help files, ENVI Help files, DICOM Network Services, or when you are asked to run the License Manager. Answer 'y' for all other queries.

4. Test the IDL installation by running:
```sh
idl -vm
```

A splash screen should pop up after running this command. Hit "Ok" on the splash screen and another dialog box should pop up asking you to select an IDL save file. If this happens, the IDL virtual machine was installed correctly. You can close the dialog box.


# 2. Obtaining the Software
## Make a Folder for Your Software
To keep all the software in one place, it is suggested that you install MAGIQ (and associated dependencies) within an easily locatable folder. One suggestion is to create a "Software" folder in your home directory in Windows:
```
cd ~
mkdir Software
cd Software
```

## Clone the Repository
You can obtain all the software by cloning this repository:
```
git clone https://github.com/dwong263/MAGIQ
```

# 3. Quick and Dirty Install
You can either follow the rest of the instructions or below, or use the install script provided. Run the script by typing:
```
sudo bash ./install.sh
```
Then skip ahead to the ["Post Installation"](#5-post-installation) section.

# 4. Detailed Installation Instructions
## IDL
### Download IDL
1. You can obtain the latest version of IDL and the IDL Virtual Machine from <a href="https://www.harrisgeospatial.com/Software-Technology/IDL">Harris Geospatial Solutions</a>. You can also download an older version of IDL from <a href="https://uwoca-my.sharepoint.com/:u:/g/personal/dwong263_uwo_ca/ETljG6xM4A5Nui3ZgvaHBrcBEDmW7yrJUeQmxiYk6eha2Q?e=I2pfWi">here</a>.
2. Create a folder within "Software" to store your IDL installation files.
```
mkdir IDL
```
3. Place the zip file into your "IDL" folder.
4. Navigate to the "IDL" folder and unzip using the following commands.
```
cd IDL
tar -xzvf idl85envi53sp1linux.x86_64.tar.gz
```

### Install IDL
1. Type the following command to start the installation:
```
sudo bash install.sh
```
2. Press and hold the Enter key to scroll through the license agreement.
3. When prompted, type the following answers to the questions:
```
Do you accept all of the terms of the preceding license agreement? (y/n): y
```
```
Please enter the directory to install in
  (e.g. "/usr/local/exelis ")

[Just hit the Enter key for this.]
```
```
Please select the products for installation.
IDL (y/n): y
ENVI? (y/n): y
```
```
Please select the optional features for installation.
IDL Help files? (y/n): y
ENVI Classic help files? (y/n): y
ENVI Help files? (y/n): y
DICOM Network Services? (y/n): n
```
```
Install the above configuration? (y/n): y
```
```
Do you want to create the symbolic links in /usr/local/bin? (y/n): y
```
```
Do you want to run the License Wizard? (y/n): n
```
4. Download the `libXp6` dependency into the IDL folder. You can download the file from <a href="https://uwoca-my.sharepoint.com/:u:/g/personal/dwong263_uwo_ca/ERDHwAVnXCZFsJYMP9JVzMkBl1MgfRqhdvPxz5vCZ9iRiw?e=tN2qp1">here</a>.
5. Install the `libXp6` dependency using the following command:
```
sudo apt install ./libxp6_1.0.2-1ubuntu1_amd64.deb
```
6. Test the IDL installation by running:
```
idl -vm
```
A splash screen should pop up after running this command. Hit "Ok" on the splash screen and another dialog box should pop up asking you to select an IDL save file. If this happens, the IDL virtual machine was installed correctly. You can close the dialog box.

## Installing PyQt5
### Installing the Qt5 Libraries
PyQt5 is a Python wrapper for the Qt5 libraries. The Qt5 libraries are used to build MAGIQ's graphical user interface. Install the Qt5 libraries with the following command:
```
sudo apt install qt5-default
```
### Install PyQt5
PyQt5 may be installed by simply running the command:
```
sudo apt install python-pyqt5
```

## Installing scipy and numpy
`scipy` and `numpy` are libraries for manipulating scientific data. Install using the command:
```
sudo pip install scipy
```

## Installing pyfftw
`pyfftw` is a library for performing the fast Fourier transform. Install using the command:
```
sudo apt install libfftw3-dev
sudo pip install pyfftw
```

## Installing matplotlib
`matplotlib` is a library for plotting graphs. Install using the command:
```
sudo pip install matplotlib
```

## Installing PyGAMMA
PyGAMMA is a library for simulating spectra. Install using the command:
```
sudo pip install pygamma
```

## Installing NiBabel
NiBabel is a library for working with images. Install using the command:
```
sudo pip install nibabel
```

## Installing FSL
### Using the FSL Installer Script
1. First, download `fslinstaller.py` into your Software folder from the <a href="https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FslInstallation">FSL website</a>.
2. Run the installer using:
```
sudo python fslinstaller.py
```
3. Answer the following prompt by just simply hitting the Enter button on your keyboard.
```
Where would you like the FSL install to be (including the FSL folder name? [/usr/local/fsl]
```
### Setup Your Shell
After installation, FSL needs to be properly configured in your terminal.
1. Change to your home directory and open the `.bashrc` file using VIM.
```
cd ~
vim .profile
```
2. Hit "i" on your keyboard to enter insert mode.
3. Add the following to the end of the file:
```
FSLDIR=/usr/local/fsl 
. ${FSLDIR}/etc/fslconf/fsl.sh 
PATH=${FSLDIR}/bin:${PATH} 
export FSLDIR PATH
```
4. Save the file by hitting the "Esc" key on your keyboard. Then type `:x` and hit "Enter".
5. Then, navigate to the folder containing the FSL binaries and create a symbolic link to the depreacted `fslview`, which is still used by MAGIQ.
```
cd /usr/local/fsl/bin/
sudo mv fslview fslview.bak
sudo ln -s fslview_deprecated fslview
```

### Install Dependencies
Dependencies are needed for `fslview` and `fsleyes`. Install the `fsleyes` dependencies with the following commands.
```
sudo apt install libgtk3-dev libgtk2.0-dev libasound2 libcaca0
sudo pip install pathlib2
sudo pip -vvv install wxPython
```

Install the `fslview` dependencies with the following commands.
```
sudo apt install libmng-dev
sudo ln -s /usr/lib/x86_64-linux-gnu/libmng.so.2 /usr/lib/x86_64-linux-gnu/libmng.so.1
sudo apt install libjpeg62
```

### Test the FSL Installation
Close your current terminal and open a new one. To open `fslview`, simply enter the command:
```
fslview
```
Close `fslview` and test `fsleyes`. To open `fsleyes`, simply enter the command:
```
fsleyes
```

# 5. Post Installation
Ensure the following lines are present in your `.profile` file.
```
FSLDIR=/usr/local/fsl 
. ${FSLDIR}/etc/fslconf/fsl.sh 
PATH=${FSLDIR}/bin:${PATH} 
export FSLDIR PATH
```

# 6. Launch MAGIQ
Your installation is now complete! Close your terminal and open a new one. Navigate to the folder containing the MAGIQ files and launch the program with the following commands:
```
cd /mnt/c/Users/<username>/Software/MAGIQ
python main.py
```
You can launch the individual programs of the MAGIQ Software Suite using:
```
python pints.py
python apps.py
python fitman.py
python spices.py
python barstool.py
```
You can also run the "Rodent Version" of BARSTOOL using the command:
```
python barstoolrv.py
```
Note that the "Rodent Version" of Barstool requires MATLAB with the MATLAB Engine API for Python installed, as it relies on a MATLAB script for rodent brain extraction.