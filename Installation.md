# Installation instructions

 [deutsche Version](https://github.com/gisogrimm/ovbox/wiki/Installation_de)

The installation instructions are probably incomplete, however, they may
give a rough idea of the steps involved. Any comments and improvements are
welcome!

To use the ovbox hardware or ov-client desktop application after
successful installation (e.g., for connecting with other users), you
will need an account on the configuration frontend
[https://box.orlandoviols.com/](https://box.orlandoviols.com/). We
recommend to create an account before device installation.

The ovbox exists as [hardware solution](https://github.com/gisogrimm/ovbox/wiki/Installation#download-pre-configured-raspios-image) or as desktop application for [Ubuntu Linux](https://github.com/gisogrimm/ovbox/wiki/Installation#installation-on-an-ubuntu-lts-and-raspios-desktop-pc) and [macOS](https://github.com/gisogrimm/ovbox/wiki/Installation#installation-on-macos).

## Download pre-configured raspios image

This is the recommended way of installing the ovbox.

Download the modified installer image from
[https://box.orlandoviols.com/2021-05-07-raspios-buster-armhf-lite-ovinstaller.zip](https://box.orlandoviols.com/2021-05-07-raspios-buster-armhf-lite-ovinstaller.zip) (444 MB).

The md5sum of the packed file is:
````
b247843bf0d181bf36e9f3f815925367  2021-05-07-raspios-buster-armhf-lite-ovinstaller.zip
````

Now with the Raspberry Pi imager (install from
[https://www.raspberrypi.org/downloads/](https://www.raspberrypi.org/downloads/)),
choose the image file by clicking "CHOOSE OS" and "Use custom". Select
the file
`2021-05-07-raspios-buster-armhf-lite-ovinstaller.zip`. Select
the SD card and write to the card.

![raspberry pi imager](imager_custom.png)

Before booting your Raspberry Pi, please make sure that

- it is connected to the internet with a cable
- a class compliant USB sound card is connected (Class compliant
  devices use the operating system built-in drivers. To find out if
  your USB audio interface is class compliant, you can - in most
  cases - visit the manufacturer's web page or start a google
  search. If the device connects automatically and it is not needed to
  install special drivers, it is probably class compliant.)
- headphones are connected to the USB sound card
- the new SD card is inserted properly

Now you can power on the Raspberry Pi. After approximately 5-10
minutes (sometimes it may take up to 30 minutes; 1.5 GByte of data
need to be downloaded), you should hear an announcement in the
headphones, and you can proceed with the registration of the device
[wiki](https://github.com/gisogrimm/ovbox/wiki#configuration-of-your-device).

Please claim your device as soon as possible, to avoid that others
claim your device accidentally.


## Installation on an Ubuntu LTS and RaspiOS desktop PC

If you plan to install the 'ov-client' application system on a x86 64
bit Ubuntu LTS system (other debian based systems may also work), it
is not recommended to use the installer described above.

In Ubuntu 22.04 (jammy jellyfish):

    sudo apt install software-properties-common
    wget -qO- http://apt.hoertech.de/openmha-packaging.pub | sudo tee /etc/apt/trusted.gpg.d/openmha-packaging.asc
    sudo apt-add-repository 'deb [arch=amd64] http://apt.hoertech.de jammy universe'

In Ubuntu 20.04:

    wget -qO- http://apt.hoertech.de/openmha-packaging.pub | sudo apt-key add -
    sudo apt-add-repository 'deb [arch=amd64] http://apt.hoertech.de focal universe'

In Ubuntu 18.04:

    wget -qO- http://apt.hoertech.de/openmha-packaging.pub | sudo apt-key add -
    sudo apt-add-repository 'deb [arch=amd64] http://apt.hoertech.de bionic universe'

In Debian Buster on ARM (Raspberry Pi):

    wget -qO- http://apt.hoertech.de/openmha-packaging.pub | sudo apt-key add -
    (echo "";echo "deb [arch=armhf] http://apt.hoertech.de bionic universe")|sudo tee -a /etc/apt/sources.list


Then install the ov-client and all dependendies with

````
sudo apt update
sudo apt install --assume-yes ov-client-gui
````

You will find the ovbox application in the "Sound & Video" application menu. To start the ovbox manually, open a terminal and type:

````
ovbox
````

You may now use the jack ports with your preferred audio
software. Please note that ports may disappear and re-appear after
remote configuration of your system or any of your peers. To ensure
persistent port connections you may use the 'extra ports' field in the
'expert settings' of the 'device settings' dialog.

## Installation on macOS

To run the ovbox under macOS, some additional tools are needed. These can be installed via homebrew, a package manager for macOS. To install them, first open a terminal (to do this, go to the launcher and enter "terminal" in the search field).

![search for terminal](macosterm.png)

Then copy this line into the terminal, followed by the Enter key:

````
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/gisogrimm/ov-client/development/packaging/Darwin/install_dependencies.sh)" 
````

It should look similar to this:

![enter installation command](macosinstdep.png)

You might be prompted to enter your login password (not the Apple ID). Also, you may have to confirm the installation several times. This process will take a few minutes.

Now go to the [ov-client release page on github](https://github.com/gisogrimm/ov-client/releases) and download the latest version of `ovbox_X.Y.Z-*_Darwin_x86_64.tgz`. Once downloaded, doubleclick to unpack.

![unpack downloaded file](macosdownloads.png)

You can start *ovbox* by clicking on the ovbox icon. Depending on your security settings you might need to press the command key when starting it for the first time.

![start ovbox](macosovbox.png)

Please keep in mind that the device identifier is different depending on whether you are on Wi-Fi or using a network cable.

### Update

To update ovbox under macOS, it is usually sufficient to download the latest published version from Github and unzip it.

### Compile yourself

If you plan to install the 'ov-client' application system on a macOS
system, it is not possible to use the installer described above,
however, it is possible to compile your own binary.

Due to a bug in the jackd audio server on arm64 (M1) architecture on
macOS 12.1 Monterey this combination may not work - see installation
of precompiled version below for a solution.

Instead install the required dependencies via brew and compile the
'ov-client' from sources:

Install [brew](https://brew.sh/) first:

````
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
````

Then install all dependencies:
````
brew install pkgconfig glibmm jack liblo libsndfile gtkmm3 eigen boost gsl fftw libsamplerate cpprestsdk nlohmann-json openssl coreutils libsoundio xerces-c cmake
````

For access to the web mixer you also need `node-js`:
````
brew install node
````

Afterwards checkout this project:
````
git clone https://github.com/gisogrimm/ov-client
cd ov-client
git submodule update --init --recursive
````
Now compile it:
````
make
````

To start the binaries, some environment variables need to be set in a
way that the plugins will be found. This is handled by the scripts
````
./start_ov-client.sh
````
for the command line version, and 
````
./start_ovbox.sh
````
for the GUI version.

Alternatively, you make create an application bundle with

````
make packaging
````

The compressed bundle can be found in the directory `packaging/Darwin/`.


## Compiling from sources on Linux

For compilation instructions on Fedora, Debian and Archlinux please
see Docker files on github:
[[https://github.com/gisogrimm/ov-client/tree/development/docker]]

### Archlinux

First, install the dependencies for compilation:

````
pacman --noconfirm -Syu git make gcc pkg-config libxml++2.6 jack2 liblo libsndfile fftw gsl eigen boost
````

Now, clone the repository, initialize submodules, fetch tags and compile:

````
git clone https://github.com/gisogrimm/ov-client
cd ov-client
git submodule init
git submodule update
git pull --tags
make
````

To run the `ov-client`, you will need also `zita-njbridge`, and tools
add realtime privileges for jack:

````
pacman --noconfirm -Syu zita-njbridge realtime-privileges
sudo usermod -a -G realtime $USER
````

Now after logging out and in again, you may start the `ov-client` with

````
cd ov-client
./start_ov-client.sh
````

Finally, proceed with claiming your device in the web frontend.

For the display of the web mixer, also the package `node-js` is required.


### Fedora

First, install the dependencies for compilation:

````
yum -y install git make gcc g++ pkg-config libxml++-devel jack-audio-connection-kit-devel liblo-devel libsndfile-devel fftw-devel gsl-devel eigen3-devel boost-devel libsamplerate-devel alsa-lib-devel libcurl-devel
````

Now, clone the repository, initialize submodules, fetch tags and compile:

````
git clone https://github.com/gisogrimm/ov-client
cd ov-client
git submodule init
git submodule update
git pull --tags
make
````

To run the `ov-client`, you will need also `zita-njbridge`, and tools
add realtime privileges for jack. The standard Fedora repositories do
not contain zita-njbridge, however, this can be found using the CCRMA
distribution, or it can be compiled from sources. Once zita-njbridge
is installed and real-time privileges are configured, you may start
the `ov-client` with

````
cd ov-client
./start_ov-client.sh
````

Finally, proceed with claiming your device in the web frontend.

For the display of the web mixer, also the package `node-js` is required.


----

Documentation and images [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
