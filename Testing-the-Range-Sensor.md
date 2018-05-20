Install the `minicom`tool using

    $ sudo apt-get install minicom

Enable the serial interface using `raspi-config`

    $ sudo raspi-config

Select `Interfacing Options / Serial`. Specify whether you want a Serial console (probably no). Finally, activate the Serial Port hardware. Then use `/dev/serial0` in any code which accesses the Serial Port.