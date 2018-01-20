# Software setup

* minimal SD card size?
* OS image link - jessie
* install prerequisites:

    $ sudo apt-get install git

* clone this repository

    $ git clone ...

* run installation script that installs other prerequisites

    $ ./install_prerequisites.sh

* Calibrate the meter by following the [[Calibration guide]]

* Setup the run.sh script to start on system boot.
* (optional) Setup a cron job to push the web page and images to a remote public web server

### Run the power monitoring script on RPi startup

Add the following line to /etc/rc.local before the exit 0 command

    /home/pi/power-meter.git/software/run.sh

### Pushing web pages to a ftp server for public display (optional)

e.g. by cron every 5 minutes

    */5 * * * * for f in path/to/www/*; do curl -T $f ftp://remote.server/subdirectory/ --user username:password > /dev/null; done
