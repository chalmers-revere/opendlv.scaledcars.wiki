## Raspberry Pi 3 mod B board

Official site: https://raspberrypi.org/

Getting started Page: https://www.raspberrypi.org/forums/viewtopic.php?t=4751

Main steps:

### Download the latest Debian image for the Raspberry Pi board and flash it to the SD card.

* The official list of Raspberry Pi OS images can be found [here](https://www.raspberrypi.org/downloads/).
* Raspberry recommends using [Etcher](https://etcher.io/) to write images to SD cards, while the manual procedure for flashing OS images on SD cards can be found in the [Raspberry documentation](https://www.raspberrypi.org/documentation/installation/installing-images/).
* The recommended OS is "[Raspbian Stretch with desktop](https://downloads.raspberrypi.org/raspbian_latest)".

### Insert the SD card into the board and turn it on, either by 1) plugging it to a microUSB cable connected to a computer or a USB charger, or 2) powering on the ESC.

* Either way, **make sure the board is powered off before inserting the SD card**.

### Browse the board to enable SSH, following [this guide](https://www.raspberrypi.org/documentation/remote-access/ssh/).

* Using a monitor and keyboard, enable SSH following the instruction listed at the point "2. Enable SSH" of the guide.
* Alternatively and without the need for additional devices, SSH can be enabled following the steps at point "3. Enable SSH on a headless Raspberry Pi (add file to SD card on another machine)" of the guide.
* Default username and password for SSH: `pi` / `raspberry`.

### Installing needed software

Open a terminal or ssh into the board, then:

* Install git with the command `sudo apt-get install git`.
* Install docker with the command `curl -sSL https://get.docker.com | sh`.
  * Remember to add your user to the docker group with `sudo usermod -aG docker $USER`, so you won't need super user privileges when running docker commands in the future.
* Install docker-compose with the commands `sudo apt-get install python-pip` and `sudo pip install docker-compose`.