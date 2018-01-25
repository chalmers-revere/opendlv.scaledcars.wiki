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
* Default username and password for SSH: pi / raspberry.


## BeagleBone Blue board

Official site: https://beagleboard.org/blue

Getting started Page: https://beagleboard.org/getting-started

Main steps:

### Download the latest Debian image for the BeagleBone Blue board and flash it to the SD card.

* The official list of BeagleBone Blue OS images can be found [here](https://beagleboard.org/latest-images).
* BeagleBone recommends using [Etcher](https://etcher.io/) to write images to SD cards, while the manual procedure for flashing OS images on SD cards can be found in the [Raspberry documentation](https://www.raspberrypi.org/documentation/installation/installing-images/).
* The recommended OS is "Stretch IoT (non-GUI) for BeagleBone" ([Debian 9.2 2017-10-10 4GB SD IoT](https://debian.beagleboard.org/images/bone-debian-9.2-iot-armhf-2017-10-10-4gb.img.xz)).

### Insert the SD card into the board and turn it on, either by 1) plugging the 12V adapter into the barrel power jack, or 2) connecting the battery cable.

* Either way, **make sure the board is powered off before inserting the SD card**.
* The 12V power jack is the designated way for recharging the battery and no other external battery charger will be provided: to recharge the battery connect it to the board and connect the board to the wall socket using the provided power adapter; the board will automatically start the battery charging procedure.
* The wires connecting the board to the battery have fragile connectors. **Handle with care and do not force-pull either the connectors or the wires, they will easily break**.

### Connect your PC to the board via Wi-Fi connection.

* By default, the board will provide a Wi-Fi access point called “BeagleBone-XXXX” when powered on (“XXXX” varies between boards).
* The default password is “BeagleBone”.

### Browse to the board using web browsers or SSH.

* According to the default Wi-Fi configuration, the board should be running a DHCP server that will provide your computer with an IP address in the 192.168.8.x range and reserve 192.168.8.1 for itself.
* “Do not use Internet Explorer” according to the official guide. Use another browser instead.
* Default username and password for SSH: debian / temppwd.

A specification document provided by element14 community is available [here](https://www.element14.com/community/servlet/JiveServlet/previewBody/84333-102-1-361908/BBBlue_Launch_Specpages.pdf).