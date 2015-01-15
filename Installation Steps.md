The pipeline was tested on a Debian wheezy 64 bits, gcc version 4.6.3.
To check your version of linux:

```bash
$ uname -a
Linux bobby 3.2.0-4-amd64 #1 SMP Debian 3.2.54-2 x86_64 GNU/Linux
```

#### Python

NumPy and MatPlotLib are required, and easily installed on Debian like systems with 

`sudo apt-get install python-numpy python-matplotlib`

For any other case, it may be easier to install Continuum's [Miniconda](http://conda.pydata.org/miniconda.html), and setup and activate an environment with the command 

```bash
$ conda create -n scripts numpy matplotlib
...
$ source activate scripts
...
```

If the follow runs without error, you're good to go

`python -c "import numpy, matplotlib"`

#### Freesurfer

[Download freesurfer Stable 5.3 for Linux x64:](http://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
You will have to register and get a license key. 

[Install freesurfer](http://surfer.nmr.mgh.harvard.edu/fswiki/LinuxInstall)

    cd /usr/local/freesurfer

Add your license key:

    vim .license


Set the FREESURFER_HOME variable in .bashrc:

    export FREESURFER_HOME="/usr/local/freesurfer"


Configure freesurfer:

    paula@prometheus:~$ source $FREESURFER_HOME/SetUpFreeSurfer.sh
    -------- freesurfer-Linux-centos6_x86_64-stable-pub-v5.3.0 --------
    Setting up environment for FreeSurfer/FS-FAST (and FSL)
    FREESURFER_HOME   /usr/local/freesurfer
    FSFAST_HOME       /usr/local/freesurfer/fsfast
    FSF_OUTPUT_FORMAT nii.gz
    SUBJECTS_DIR      /usr/local/freesurfer/subjects
    INFO: /home/paula/matlab/startup.m does not exist ... creating
    MNI_DIR           /usr/local/freesurfer/mni


Change SUBJECTS_DIR and add to .bashrc
Create the subjects dir

#### MATLAB or MATLAB Compiler Runtime (MCR)

A few MATLAB scripts are required, which you can run with your copy
of MATLAB or with pre-compiled scripts which require installing the
(free) MCR (v8.1 corresponding to MATLAB 2013a), which can be done
with the following:

```bash
mkdir mcrinstaller && cd mcrinstaller &&\
wget http://www.mathworks.fr/supportfiles/MCR_Runtime/R2013a/MCR_R2013a_glnxa64_installer.zip &&\
unzip MCR_R2013a_glnxa64_installer.zip &&\
sudo ./install -mode silent -agreeToLicense yes
```

The `./install` command requires `sudo` to install to `/usr/local`. If you cannot `sudo` or don't wish to install to `/usr/local`, run `./install` without arguments to use the GUI to choose an appropriate installation path.

####MRtrix 3


##### Installation

You will need the following libraries:

    sudo apt-get install g++ libgsl0-dev zlib1g-dev libqt4-dev libgl1-mesa-dev

Clone mrtrix 3 git repository: 

    git clone https://github.com/jdtournier/mrtrix3.git

Configure the mrtrix install

    cd mrtrix3
    ./configure

Build the binaries

    ./build


##### Set up MRtrix3:

Create an MRtrix configuration file:

    echo "NumberOfThreads: #" > ~/.mrtrix.conf

Replace the '#' with the number of threads your CPU supports.

Set your PATH in the shell startup file:

    echo export PATH=$(pwd)/bin:\$PATH >> ~/.bashrc

Close the terminal and start another one to ensure the startup file is read (or just type 'bash')

Type `mrview` to check that everything works

Additional informations can be found on [mrtrix3 github page](https://github.com/jdtournier/mrtrix3/wiki/Installing-on-Linux)


####FSL

You can download FSL on the [neurodebian repository](http://neuro.debian.net/pkgs/fsl-5.0-core.html?highlight=fsl). For the most recent Ubuntu release, 14.10, this package is
already available, skip to step 2.

1. Add the NeuroDebian repositories to your source list

   ```bash
   $ wget -O- http://neuro.debian.net/lists/wheezy.de-m.full | sudo tee /etc/apt/sources.list.d   /neurodebian.sources.list
   ```

   ```bash
   $ sudo apt-key adv --recv-keys --keyserver pgp.mit.edu 2649A5A9
   ```

   ```bash
   $ sudo apt-get update
   ```

   Then update your package list

2. Install the FSL 5.0 core package

   ```bash
   $ sudo apt-get install fsl-5.0-core
   ```

   If you skipped step 1 you'll need to `sudo ln -s /usr/bin/fsl5.0-fslreorient2std /usr/bin/fslreorient2std`.