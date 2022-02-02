# Installation instructions

The installation instructions are probably incomplete, however, they may
give a rough idea of the steps involved. Any comments and improvements are
welcome!

To use the ovbox hardware or ov-client desktop application after
successful installation (e.g., for connecting with other users), you
will need an account on the configuration frontend
[https://box.orlandoviols.com/](https://box.orlandoviols.com/). We
recommend to create an account before device installation.

Unfortunately we experienced problems with the installation process
(invalid SSL certificates after first boot). If your installation
hangs, you might need to reboot the system as a workaround. We are
trying to fix this problem as soon as possible.


## Option 1: Download pre-configured raspios image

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


## Option 2: Install with installer script

We recommend using the installer image (option 1). However, if you
would like to install manually or troubleshoot individual steps, you
may install with the installer script.

### Download and install raspbian

Download the Raspberry Pi OS image. The 'Lite' version is sufficient, since the system will be headless:

[https://www.raspberrypi.org/downloads/raspberry-pi-os/](https://www.raspberrypi.org/downloads/raspberry-pi-os/)

If you use the 'Raspberry Pi Imager', choose 'Raspberry Pi OS (other)', 
then  'Raspberry Pi OS Lite (32-bit)'.

#### a) headless installation

To enable ssh access in a headless environment (no screen connected to the Pi), follow these instructions:
[https://www.raspberrypi.org/documentation/remote-access/ssh/](https://www.raspberrypi.org/documentation/remote-access/ssh/). Essentially you need to create a file `ssh` in the `/boot` partition, e.g. with
````
touch /your/path/to/boot/ssh
````
After writing the image to the disk, you may need to re-insert the SD-card before you can create that file.

The next step is to insert the SD-card into the Raspberry Pi and boot it. Your PC and the Raspberry Pi should be in the same network.
Now you should be able to login via ssh, with
````
ssh pi@raspberrypi
````
The default password is `raspberry`. This needs to be changed after first boot; to change the password, type `passwd`.

#### b) installation via screen

Connect a screen (you will need a micro-HDMI cable) and a keyboard. 
Login as user 'pi'. Please note that the audio device numbering may change
when connecting an HDMI screen.

### ovbox installer script

At this point you may try to use our installer script. If everything goes well, you will have a ready-to-use ovbox. It may take about one hour to run. To use the installer script, type these commands as user pi:
````
wget https://github.com/gisogrimm/ov-client/raw/master/installovclient.sh
. installovclient.sh
````

Please mind the space between the dot and `installovbox.sh`. This
script will install all required packages, install and compile the
virtual acoustic simulation toolbox TASCAR and the ovbox tools. After
installation it will activated the overlay file system to protected
the SD card from write errors when powering off the device. Finally,
the system will restart.

If everything went well and if the sound card is connected,
approximately 1 minute after powering on the device you should hear an
announcement via headphones. Now you can claim the device in the web
interface - see the
[wiki](https://github.com/gisogrimm/ovbox/wiki#configuration-of-your-device)
for details.  You may shutdown the device by simply unplugging the
power.

**Warning**: The installer script activates the overlay file system to
prevent a damage of the SD card when powering off the system. This
means that all changes you make after installation will be lost. The
overlay file system can be deactivated with:

````
sudo raspi-config nonint disable_overlayfs
sudo shutdown -r now
````

After applying changes it can be reactivated with:

````
sudo raspi-config nonint enable_overlayfs
sudo shutdown -r now
````

## Installation on an Ubuntu LTS and RaspiOS desktop PC

If you plan to install the 'ov-client' application system on a x86 64
bit Ubuntu LTS system (other debian based systems may also work), it
is not recommended to use the installer described above.

In Ubuntu 20.04:

    wget -qO- https://apt.hoertech.de/openmha-packaging.pub | sudo apt-key add -
    sudo apt-add-repository 'deb [arch=amd64] http://apt.hoertech.de focal universe'

In Ubuntu 18.04:

    wget -qO- https://apt.hoertech.de/openmha-packaging.pub | sudo apt-key add -
    sudo apt-add-repository 'deb [arch=amd64] http://apt.hoertech.de bionic universe'

In Ubuntu 16.04:

    wget -qO- https://apt.hoertech.de/openmha-packaging.pub | sudo apt-key add -
    sudo apt-add-repository 'deb [arch=amd64] http://apt.hoertech.de xenial universe'

In Debian Buster on ARM (Raspberry Pi):

    wget -qO- https://apt.hoertech.de/openmha-packaging.pub | sudo apt-key add -
    (echo "";echo "deb [arch=armhf] http://apt.hoertech.de bionic universe")|sudo tee -a /etc/apt/sources.list


Then install the ov-client and all dependendies with

````
sudo apt update
sudo apt install --assume-yes ov-client
````

To start the system, open a terminal and type:

````
ov-client
````

You may now use the jack ports with your preferred audio
software. Please note that ports may disappear and re-appear after
remote configuration of your system or any of your peers. To ensure
persistent port connections you may use the 'extra ports' field in the
'expert settings' of the 'device settings' dialog.

A graphical desktop client and installer for all commonly used
operating systems is planned as part of the digital stage project.


## Installation on macOS

### Compile yourself

If you plan to install the 'ov-client' application system on a macOS
system, it is not possible to use the installer described above,
however, it is possible to compile your own binary.

Due to a bug in the jackd audio server on arm64 (M1) architecture on
macOS 12.1 Monterey this combination will currently not work (see
installation of precompiled version below for a solution).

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

Afterwards checkout this project (for MacOS currently the development branch is needed):
````
git clone https://github.com/gisogrimm/ov-client
cd ov-client
git submodule update --init --recursive
````
Now compile it:
````
make
````

### Install pre-compiled version

Starting with version 0.13, a preliminary precompiled application is
available from
[github](https://github.com/gisogrimm/ov-client/releases). To install,
download the `ov-client_X.Y.Z-*_Darwin_x86_64.tgz`, unpack it by
double-clicking

To start, navigate to the folder `ov-client` and double-click on the
file `ovbox`.

Please install the jack audio server and node-js via `brew` or from
[jackaudio](https://jackaudio.org/downloads/):

````
brew install jack node
````


### Run

To start the self-compiled version, type
````
./start_ovbox.sh
````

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
