# Write OS Image to SD card

To minimize power consumption install _Raspbian Stretch Lite_. The installation procedure is described [here](https://www.raspberrypi.org/documentation/installation/installing-images/README.md). It is recommended to verify that the image has been written correctly to the SD card. Open Cisterna has been tested with Rasbian 2018-04-18.

# Enable SSH (Optional)

After you have successfully written the OS image to the SD card, reinsert the SD card into the slot on your development machine. This will mount the card. To enable SSH create an empty file called `ssh` in the `boot` directory on the card using

    cd boot
    touch ssh

# Enable ENC28J60-based Ethernet 

In order to enable wired ethernet connections over a ENC28J60 board you have to enable SPI using `sudo raspi-config`. After that turning on the support for wired connections is as easy as append `dtoverlay=enc28j60` to `/boot/config.txt` and rebooting.

# Configure Wifi (Optional)

In case you have a Pi Zero W and you want to connect over Wifi configure WPA Supplicant by creating a configuration file in the `boot` folder

    nano wpa_supplicant.conf

The contents of that file should be

    ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
    network={
        ssid="YOUR_NETWORK_NAME"
        psk="YOUR_PASSWORD"
        key_mgmt=WPA-PSK
    }

# Disable Wifi completely (Optional)

In case you have a wired connection you may want to disable wifi (usually you anyway won't get a connection when the sensor is deployed in the cistern). To do that you should edit `/boot/config.txt` by appending `dtoverlay=pi3-disable-wifi`.

# Change the Hostname (Optional)

You might want to change the hostname of your Pi to avoid name collisions. To rename to `opencisterna` invoke 

    $ sudo raspi-config nonint do_change_hostname opencisterna

Feel free to use whatever name you want.

# Change the Password (Recommended)

You can change the password of the default user `pi` using

    $ passwd

# Setting the timezone

Localizing system time can be done easily using

    $ sudo dpkg-reconfigure tzdata