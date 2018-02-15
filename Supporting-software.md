### Installing needed software

These steps are board-independent. Note that a working internet connection is needed.

Open a terminal, then:

* Install git and cmake with the command `sudo apt-get install git cmake`.
* Install docker with the command `curl -sSL https://get.docker.com | sh`. This will download and execute an official Docker script that will install the latest docker version of the correct hardware architecture.
  * Remember to add the current user to the docker group with `sudo usermod -aG docker $USER`, so there will be no need for super user privileges when running docker commands in the future (log out and log in again to take effect).
* Check the correct installation by running the docker "hello world" container with `docker run --rm armhf/hello-world`.
* Install docker-compose with the commands `sudo apt-get install python-pip` and `sudo pip install docker-compose`.
