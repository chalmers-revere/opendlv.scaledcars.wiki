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

### SSH into the BeagleBone Blue board.

Once logged into the Raspberry (either via SSH or using monitor and keyboard), it is possible to use the terminal to SSH into the BeagleBone Blue. 

* First, check whether the connection between the two is working. With the command `ip a` a network interface named "eth1" should be listed, which represent the USB connection among the two boards that is configured to be treated as a network interface. The "inet" field of the interface should have value "192.168.7.1/30". 
  * If the address is not in range of 192.168.7.X/30 (for example 169.254.192.176/16) it means that something is set wrongly. A simple attempt to fix the misconfiguration is to disable and re-enable the interface with the commands `sudo ip link set eth1 down` followed by `sudo ip link set eth1 up` which should take care of most -hopefully all- the problems of this kind. Check again the inet field to make sure that the interface received the correct IP address.
* The BeagleBone Blue's IP address will be 192.168.7.2, so all is ready to SSH with the command `ssh debian@192.168.7.2`.