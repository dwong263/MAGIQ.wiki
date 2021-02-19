**<u>Note:</u> As I do not have a MacOS machine personally, I have yet to test these results fully. Please proceed with caution.**

# Installing the Basics
## Python
Since, a specific version of Python is required for PyGAMMA as well as the MATLAB Python Engine, installing Python via pyenv is recommended. Download pyenv from <a href="https://github.com/pyenv/pyenv">here</a>. There are installation instructions on that link, but a summary is provided here.

1. Install with <a href="https://brew.sh/">homebrew</a>.
```sh
brew update
brew install pyenv
```
2. Open your shell configuration file (should be `~/.bash_profile` on older versions of MacOS and `~/.zshrc` on newer versions of MacOS) in a text editor and ensure the following lines are at the bottom if the file:
```sh
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
if command -v pyenv 1>/dev/null 2>&1; then
  eval "$(pyenv init -)"
fi
```
3. Open a Terminal window and install the python build dependencies before attempting to install a new Python version. You will need to sintall Xcode Command Line Tools (`xcode-select --install`) and the following packages:
```sh
brew install openssl readline sqlite3 xz zlib
```
4. Download and install Python 3.7.7 (and Python 2.7.18, which is needed for the FSL installer) by running the following commands in Terminal:
```sh
pyenv install -v 3.7.7
pyenv install -v 2.7.18
```
5. Configure pyenv to use one of these Python versions by default. For example, if you want to use Python 3.7.7 as the default Python version for your system, run the command:
```sh
pyenv global 3.7.7
```

## Install IDL
1. From the <a href="https://harrisgeospatial.flexnetoperations.com/control/xlsv/home">L3Harris Geospatial Download and License Center</a>, download the command line installer for MacOS (IDL 8.7.3 for macOS (command line installer)).
2. In a Terminal window, navigate to the IDL folder, extract the archive, and run the installation script and follow the prompts.
```sh
tar -xzvf idl873-mac.tar.gz
sudo zsh install.sh
```
<b>Notes:</b>
* If you are using a `bash` terminal, use the command `sudo bash install.sh` instead. Z-shell (`zsh`) is the default shell for newer versions of MacOS.
* When it asks you for an installation path, simply hit enter to install in the default location.
* Answer 'n' when you are asked to install ENVI, ENVI Classic help files, ENVI Help files, DICOM Network Services, or when you are asked to run the License Manager. Answer 'y' for all other queries.
3. Test the IDL installation by running:
```sh
idl -vm
```
A splash screen should pop up after running this command. Hit "Ok" on the splash screen and another dialog box should pop up asking you to select an IDL save file. If this happens, the IDL virtual machine was installed correctly. You can close the dialog box. 

## Install Git
To download code from GitHub, you will need `git`. Install `git` using the following command:
```sh
brew install git
```

# Obtaining the Software
## Downloading a Specific Version
You can download a specific version of the software via the "Releases" page (<https://github.com/dwong263/MAGIQ/releases>). Place this source code into an easily locatable folder and and extract it. This folder will be referred to as the `<Software Folder>` in subsequent instructions.

## Using Git
You can use git to clone the GitHub repository and obtain the software. This allows you to contribute to the code development and easily pull the latest changes onto your computer.
1. To keep all the software in one place, it is suggested that you install MAGIQ within an easily locatable folder. This folder will be referred to as the `<Software Folder>` in subsequent instructions.
2. Navigate to that folder in a Terminal window (`cd <Software Folder>`) and clone the MAGIQ repository:
```sh
git clone https://github.com/dwong263/MAGIQ
```

## Setting the Local Environment
Set the local python environment to version 3.7.7.
```sh
cd <Software Folder>/MAGIQ
pyenv local 3.7.7
```

# Install MAGIQ Dependencies
## The Simple Stuff
1. Install <b>PyQt5</b>.
```sh
pip install PyQt5
```
2. Install <b>scipy</b> and <b>numpy</b>.
```sh
pip install scipy
```
3. Install <b>matplotlib</b>.
```sh
pip install matplotlib
```
4. Install <b>pyfftw</b>.
```sh
pip install pyfftw
```
5. Install <b>NiBabel</b>.
```sh
pip install nibabel
```
6. Install <b>future</b>.
```sh
pip install future
```

## The More Complicated Stuff
### PyGAMMA
PyGAMMA build and install instructions are provided <a href="https://scion.duhs.duke.edu/vespa/gamma/wiki/PyGammaBuildingLibrary">here</a>
1. PyGAMMA is hosted on a subversion (SVN) repository. Install SVN by running `brew install svn` in a Terminal window. Navigate to your `<Software Folder>` and download PyGAMMA.
```sh
svn co http://scion.duhs.duke.edu/guest_svn/gamma/trunk gamma
```
2. PyGAMMA wraps the GAMMA library using <b>swig</b>. Install swig by running `brew install swig`.
3. Navigate to the platform specific folder.
```sh
cd gamma/platforms/OSX
make pysgdist
```
4. Navigate to the pygamma folder.
```sh
cd gamma/pygamma
python setup.py install
```
5. Test the pygamma installation.
```sh
cd gamma/platforms/OSX
make pytest
```
<b>Note that an import error may occur which will cause the tests to fail. This seems to be related to an issue where PyGAMMA built under Python 3.7.7 packages itself as an \*.egg file that cannot be properly imported. To fix this, run the following commands</b>
```sh
mkdir $PYENV_ROOT/versions/3.7.7/lib/python3.7/site-packages/pygamma/
cp -r <Software Folder>/gamma/pygamma/dist_staging/* $PYENV_ROOT/versions/3.7.7/lib/python3.7/site-packages/pygamma/
```
<b>Test the pygamma installation again with `make pytest` to ensure it works.</b>

### FSL
<b>Prerequisites</b>

The FSL software suite requires the X11 windowing system. Please install <a href="https://www.xquartz.org/">XQuartz</a> before continuing with the FSL installation.

<b>Installing FSL</b>

A "custom" version of this installation script is provided with MAGIQ. This is because the default FSL installation script does not detect the operating system correctly. Use the following instructions to run the script:

1. Set the local python environment to version 2.7.18. This is necessary as the FSL installation script requires Python 2.7 to run properly.
```sh
pyenv local 2.7.18
```
2. Install `distro` so the operating system is detected correctly.
```sh
pip install distro
```
3. Run the installer. `sudo` or administrative priveleges may be required for this operation.
```sh
python fslinstaller.py
```
4. Configure your shell by editing the shell configuration file (should be `~/.bash_profile` on MacOS) and adding these lines:
```sh
FSLDIR=/usr/local/fsl
. ${FSLDIR}/etc/fslconf/fsl.sh
PATH=${FSLDIR}/bin:${PATH}
export FSLDIR PATH
```

<b>Checking the Installation</b>
1. Open a new Terminal window and check that your environment is correct by typing `echo $FSLDIR`.
2. Check that your path is correct by running an FSL command such as `flirt --version`.
3. Check that the FSL GUI applications launch normally by running a command such as `fsleyes` or `fsl`.

# Launch MAGIQ
Your installation is now complete! Close your Terminal window and open a new one. Navigate to the folder containing the MAGIQ files (`<Software Folder>/MAGIQ`) and launch the program with the following commands:
```sh
python main.py
```

You can launch the individual programs of the MAGIQ Software Suite using:
```sh
python pints.py
python apps.py
python fitman.py
python spices.py
python barstool.py
```

# Special Instructions for the Rodent Version of BARSTOOL
The "Rodent Version" of BARSTOOL (BARSTOOL-RV) requires MATLAB with the MATLAB Engine API for Python installed, as it relies on a pulse-coupled neural network (<a href="https://ieeexplore.ieee.org/document/5729822">PCNN-3D</a>) implemented in MATLAB for rodent brain extraction.
1. Download and install <a href="https://www.mathworks.com/products/matlab.html">MATLAB</a>.
2. In a Terminal window, execute the following commands. You may need `sudo` or administrative privileges to do this.
```sh
cd <MATLAB Root Folder>/extern/engines/python
pyenv local 3.7.7
python setup.py install
```
3. Ensure you have the <a href="https://www.mathworks.com/matlabcentral/fileexchange/8797-tools-for-nifti-and-analyze-image">MATLAB NIFTI tools</a> downloaded and on your MATLAB path.