### Installing needed software

These steps are board-independent. Note that a working internet connection is needed.

Open a terminal, then:

* Install git with the command `sudo apt-get install git`.
* Install docker with the command `curl -sSL https://get.docker.com | sh`.
  * Remember to add your user to the docker group with `sudo usermod -aG docker $USER`, so you won't need super user privileges when running docker commands in the future (log out and log in again to take effect).
* Install docker-compose with the commands `sudo apt-get install python-pip` and `sudo pip install docker-compose`.
