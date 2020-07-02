# Installing the Basics
##
## Python
Since, a specific version of Python is required for PyGAMMA as well as the MATLAB Python Engine, installing Python via pyenv is recommended. Download pyenv from <a href="https://github.com/pyenv/pyenv">here</a>. There are installation instructions on that link, but a summary is provided here.

1. Install with <a href="https://brew.sh/">homebrew</a>.
```sh
brew update
brew install pyenv
```
2. For the latest MacOS operating systems, the Terminal app is running a Zsh shell. Open the file ``~/.zshrc`` in a text editor and ensure the following lines are at the bottom if the file:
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
4. Download and install Python 3.7.7 by running the following command in Terminal:
```sh
pyenv install -v 3.7.7
```

## Install IDL
1. From the <a href="https://harrisgeospatial.flexnetoperations.com/control/xlsv/home">L3Harris Geospatial Download and License Center</a>, download the command line installer for MacOS (IDL 8.7.3 for macOS (command line installer)).
2. In a Terminal window, navigate to the IDL folder, extract the archive, and run the installation script and follow the prompts.
```sh
tar -xzvf idl873-mac.tar.gz
sudo zsh install.sh
```
<b>Notes:</b>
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
1. To keep all the software in one place, it is suggested that you install MAGIQ within an easily locatable folder.
2. Navigate to that folder in a Terminal window (`cd <Software Folder>`) and clone the MAGIQ repository:
```sh
git clone https://github.com/dwong263/MAGIQ
```
3. Set the local python environment to version 3.7.7.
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
4. Install <b>NiBabel</b>.
```sh
pip install nibabel
```
5. Install <b>future</b>.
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
<b>Note that an import error may occur. It seems that PyGAMMA built under Python 3.7.7 cannot be imported from an *.egg file. To fix this:</b>
```sh
mkdir $PYENV_ROOT/versions/3.7.7/lib/python3.7/site-packages/pygamma/
cp -r <Software Folder>/gamma/pygamma/dist_staging/* $PYENV_ROOT/versions/3.7.7/lib/python3.7/site-packages/pygamma/
```
<b>Test the pygamma installation again to ensure it works.</b>

### FSL


