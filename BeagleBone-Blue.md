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

* By default, the board will provide a Wi-Fi access point called `BeagleBone-XXXX` when powered on (“XXXX” varies between boards).
* The default password is `BeagleBone`.
* The clients will be assigned an IP address in the range 192.168.8.X. The DHCP configuration file is found at the path `/etc/dnsmasq.d/SoftAp0`.

### Browse to the board using web browsers or SSH.

* According to the default Wi-Fi configuration, the board should be running a DHCP server that will provide your computer with an IP address in the `192.168.8.x` range and reserve `192.168.8.1` for itself.
* “Do not use Internet Explorer” according to the official guide. Use another browser instead.
* Default username and password for SSH: `debian` / `temppwd`.

A specification document provided by element14 community is available [here](https://www.element14.com/community/servlet/JiveServlet/previewBody/84333-102-1-361908/BBBlue_Launch_Specpages.pdf).

### Connect to a WiFi network via terminal

To connect to a WiFi network once logged via SSH use the command `sudo connmanctl` and follow the steps provided [here](https://github.com/beagleboard/beaglebone-blue/wiki/Frequently-Asked-Questions-(FAQ)#How_do_I_connect_BeagleBone_Blue_to_my_own_WiFi_network).

Note that you can run these commands and connect to a WiFi network while being already connected to the default BeagleBone's access point.

### Browse to the Raspberry Pi board using SSH.

Once you are logged in, use a terminal to SSH into the Raspberry Pi board with the command `ssh pi@192.168.7.1`. 
The connection will use the interface "usb0", details of which can be checked with the command `ip a`. 
