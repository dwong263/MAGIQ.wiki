# Overview
MAGIQ was written in Python 2.7 on a Ubuntu 16.04 system and was intended for use with Linux systems (i.e. Linux or Windows Subsystem for Linux). Installation instructions were tested on a Ubuntu 18.04 system as well as a Ubuntu 16.04 Windows Subsystem for Linux system. Installation instructions for MacOS have not been tested, but should work. Please contact me if you run into any problems, and I will update the installation instructions accordingly. Also, I am aware that Python 2.7 is no longer officially supported; there are plans to update the code base to Python 3.

You can find the installation instructions for each operating system below:
* [Installation Instructions: Windows 10](https://github.com/dwong263/MAGIQ/wiki/Installation:-Windows-10)
* [Installation Instructions: Ubuntu](Installation Instructions: Ubuntu)
* [Installation Instructions: MacOS](Installation Instructions: MacOS)

The installation instructions below are for a Windows 10 machine running Ubuntu 16.04 using the Windows Subsystem for Linux. Ubuntu commands will also work on a native Ubuntu system. It is assumed that you have a basic understanding of how to use and navigate a UNIX terminal.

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