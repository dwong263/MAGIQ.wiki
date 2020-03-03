# Overview
MAGIQ is written in Python on a Ubuntu 16.04 system and is intended for use with Linux systems (i.e. Linux or Windows Subsystem for Linux). The installation instructions below are for a Windows 10 machine running Ubuntu 16.04 using the Windows Subsystem for Linux. Ubuntu commands will also work on a native Ubuntu system. It is assumed that you have a basic understanding of how to use and navigate a UNIX terminal.

# Dependencies
MAGIQ requires the following dependencies to run:
* IDL Virtual Machine (version 7 or above)
* Python 2.7.10
* PyQt5
* scipy 0.17.1 (or higher)
* numpy 1.10.4 (or higher)
* pyfftw 0.10.1 (or higher)
* matplotlib 1.5.1 (or higher)
* PyGAMMA (latest version)
* FSL 5.0.9
* fslview (**_not_** fsleyes)

# Installation Instructions
## Installing the Basics
### Xming
Xming is a Xwindows server that needs to be installed to display the graphical user interface of MAGIQ. It is also something that needs to be relaunched after every reboot. You can download and install Xming from: <a href="https://sourceforge.net/projects/xming/">here</a>.

### Windows Subsystem for Linux
In the Microsoft Store, search for Ubuntu 16.04 LTS and install the product. Ensure that the version of Ubuntu you are installing is 16.04 and not 18.04. _There are plans to update MAGIQ so it will be compatible with Ubuntu 18.04 in the near future._

After installation, Ubuntu 16.04 LTS will appear as an "App" in the start menu and you should be able to launch a terminal by clicking on its icon. On first launch, you will be asked for a username and a password. Make sure you remember the password, because it will be needed for any `sudo` commands.

### Python
Once you are in a Ubuntu terminal, you should be able to check your version of Python. Check by typing:
```
python -V
```
Python 2.7 should already be installed in Ubuntu 16.04 and should be the default version of python. _There are plans update MAGIQ to Python 3.x in the near future._

### pip
All python libraries will be installed using `pip`. Install and upgrade pip by typing the following commands in the terminal:
```
sudo apt install python-pip
sudo pip install --upgrade pip
```

## git
MAGIQ is hosted on CFMM's Gitlab server. You can access it using this <a href="https://git.cfmm.robarts.ca/bartha-lab/MAGIQ">link</a>. In order to download it, you will need to get access to the CFMM Gitlab servers, and you may need to get access to the MAGIQ repository. Some of MAGIQ's dependencies may also have code hosted on Github. 

To download code from both Gitlab and Github, you will need `git`. Install `git` using the following commands:
```
sudo apt install git
```

## Make a Folder for Your Software
To keep all the software in one place, it is suggested that you install MAGIQ (and associated dependencies) within an easily locatable folder. One suggestion is to create a "Software" folder in your home directory in Windows:
```
cd /mnt/c/Users/<user name>
mkdir Software
cd Software
```

## Clone the Repository
After you obtain access to the CFMM Gitlab server, you can obtain all the software by cloning the repository:
```
git clone https://git.cfmm.robarts.ca/bartha-lab/MAGIQ
```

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
1. Change to your home directory and open the `.profile` file using VIM.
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

## Launch MAGIQ
Your installation is now complete! Navigate to the folder containing the MAGIQ files and launch the program with the following commands:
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
Note that the "Rodent Version" of Barstool requires MATLAB with the MATLAB Engine API for Python installed, as it relies on a MATLAB script for rodent brain extraction. Currently BarstoolRV only works on a Linux machine with MATLAB and MATLAB Engine API installed.