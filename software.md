# Software setup

## SD card

* minimal SD card size cca 2GB.
* Download OS disk image (TODO link)
* Copy the image on the SD card

## Install

* Prerequisites:

    $ sudo apt-get install git

* Clone this repository

    $ git clone https://github.com/simonfojtu/power-meter.git

* Run installation script that installs the rest of the prerequisites

    $ ./install_prerequisites.sh

## Calibrate the meter

by following the [[Calibration guide]]

## Run the power monitoring script on RPi startup

Add the following line to /etc/rc.local before the exit 0 command

    /home/pi/power-meter.git/software/run.sh

## Pushing web pages to a ftp server for public display (optional)

Setup a cron job to push the web page and images to a remote public web server.

e.g. every 5 minutes

    */5 * * * * for f in path/to/www/*; do curl -T $f ftp://remote.server/subdirectory/ --user username:password > /dev/null; done

## Example of 1 day worth of measured real power on 3 phases

![Example of 1 day worth of 3 phase measured real power](./img/graph_1day.png)