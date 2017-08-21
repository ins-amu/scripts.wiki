The pipeline was tested on a Debian wheezy 64 bits, gcc version 4.6.3.
The pipeline will **not** work on Windows or Mac OS.
To check your version of linux:

```bash
uname -a
```
```bash
Linux bobby 3.2.0-4-amd64 #1 SMP Debian 3.2.54-2 x86_64 GNU/Linux
```

#### Python

NumPy and MatPlotLib are required, and easily installed on Debian like systems with 

`sudo apt-get install python-numpy python-matplotlib`

It may be easier to download Continuum's [Anaconda](http://continuum.io/downloads), 
you can install it by doing:

```bash
wget https://repo.continuum.io/archive/Anaconda3-4.4.0-Linux-x86_64.sh
bash Anaconda-4.4.0-Linux-x86.sh
```
#### FSL

You can download FSL on the [neurodebian repository](http://neuro.debian.net/pkgs/fsl-5.0-core.html?highlight=fsl). For the most recent Ubuntu release, 14.10, this package is
already available, skip to step 2.

1. Add the NeuroDebian repositories to your source list

   ```bash
   wget -O- http://neuro.debian.net/lists/jessie.us-nh.full | sudo tee /etc/apt/sources.list.d/neurodebian.sources.list
   ```

   ```bash
   sudo apt-key adv --recv-keys --keyserver hkp://pool.sks-keyservers.net:80 0xA5D32F012649A5A9
   ```

   ```bash
   sudo apt-get update
   ```

   Then update your package list

2. Install the FSL 5.0 core package and fsl-first-data package

   ```bash
   sudo apt-get install fsl-5.0-core fsl-first-data
   ```
3. Add FSL to your bashrc
```bash
printf  "\nFSLDIR=/usr/share/fsl/5.0/\n. ${FSLDIR}/etc/fslconf/fsl.sh\nPATH=${FSLDIR}/bin:${PATH}\nexport FSLDIR PATH\n" >> ~/.bashrc
```

#### Freesurfer

[Download freesurfer Stable 6.0 for Linux x64:](http://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
```bash
$ wget ftp://surfer.nmr.mgh.harvard.edu/pub/dist/freesurfer/6.0.0/freesurfer-Linux-centos6_x86_64-stable-pub-v6.0.0.tar.gz
$ sudo mv freesurfer-Linux-centos6_x86_64-stable-pub-v6.0.0.tar.gz /usr/local
$ cd /usr/local
$ sudo tar xzvf freesurfer-Linux-centos6_x86_64-stable-pub-v6.0.0.tar.gz
$ sudo touch freesurfer/license.txt
```
You will have to [register](https://surfer.nmr.mgh.harvard.edu/registration.html), you will get a license key by mail. You have to copy this license key in the license.txt file created above.

Then configure your paths, replace the `path_to_subjects_dir` by the one you want:

```bash
SUBJECTS_DIR=/path_to_subjects_dir/
mkdir -p "$SUBJECTS_DIR"
echo export SUBJECTS_DIR=$SUBJECTS_DIR":\$PATH >> ~/.bashrc
echo export FREESURFER_HOME=/usr/local/freesurfer:\$PATH >> ~/.bashrc
ehco source $FREESURFER_HOME/SetUpFreeSurfer.sh >> ~/.bashrc

```

Finally check that everything is configured correctly : 
```bash
. ~/.bashrc
```

    -------- freesurfer-Linux-centos4_x86_64-stable-pub-v5.3.0 --------
    Setting up environment for FreeSurfer/FS-FAST (and FSL)
    FREESURFER_HOME   /usr/local/freesurfer
    FSFAST_HOME       /usr/local/freesurfer/fsfast
    FSF_OUTPUT_FORMAT nii.gz
    SUBJECTS_DIR      /Work/Processed_data/freesurfer
    MNI_DIR           /usr/local/freesurfer/mni
    FSL_DIR           /usr/share/fsl/5.0


More info about [freesurfer installation](http://surfer.nmr.mgh.harvard.edu/fswiki/LinuxInstall)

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

#### MRtrix 3


1. Installation

   You will need the following libraries:
    ```bash
    sudo apt-get install g++ libgsl0-dev zlib1g-dev libqt4-dev libgl1-mesa-dev
    ```
   Clone mrtrix 3 git repository: 
    ```bash
    git clone https://github.com/jdtournier/mrtrix3.git
    ```
   Configure the mrtrix install
    ```bash
    cd mrtrix3
    ./configure
    ```
   Build the binaries
    ```bash
    ./build
    ```

2. Set up MRtrix3:

   Create an MRtrix configuration file:
    ```bash
    echo "NumberOfThreads: #" > ~/.mrtrix.conf
    ```
   Replace the '#' with the number of threads your CPU supports.

   Set your PATH in the shell startup file and the path to the scripts of MRtrix3:
    ```bash
    echo export PATH=$(pwd)/scripts:$(pwd)/bin:\$PATH >> ~/.bashrc
    ```
   Close the terminal and start another one to ensure the startup file is read (or just type 'bash')

   Type `mrview` to check that everything works

    Additional informations can be found on [mrtrix3 github page](https://github.com/jdtournier/mrtrix3/wiki/Installing-on-Linux)

#### MNE

You need first to register in [MNE website](http://www.nmr.mgh.harvard.edu/martinos/userInfo/data/MNE_register/index.php), then download the package.

```bash
tar xzvf MNE-2.7.0-3106-Linux-x86_64.tar.gz
mv MNE-2.7.0-3106-Linux-x86_64 ~
echo export MNE_ROOT=~/MNE-2.7.0-3106-Linux-x86_64 >> ~/.bashrc
echo source $MNE_ROOT/bin/mne_setup_sh >> ~/.bashrc
. ~/.bashrc
```

#### SCRIPTS

Download SCRIPTS and go into it

```bash
git clone https://github.com/timpx/scripts
cd scripts
```
You are now good to go!
