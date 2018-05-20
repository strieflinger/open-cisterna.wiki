Make sure that you have setup the hardware as described [here](https://github.com/slotbaer/open-cisterna/wiki/Setting-up-the-Range-Sensor).

# Activate Serial Interface

Enable the serial interface using `raspi-config`

    $ sudo raspi-config

Select `Interfacing Options / Serial`. Specify whether you want a Serial console (probably no). Finally, activate the Serial Port hardware. Then use `/dev/serial0` in any code which accesses the Serial Port.

# Install the `minicom`tool using

    $ sudo apt-get install minicom

# Start Reading Ranges

Fetch range data over the serial interface `/dev/serial0` by invoking

    $ minicom -b 9600 -o -D /dev/serial0