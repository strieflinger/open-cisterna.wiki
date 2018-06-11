The ENC28J60 module does come with an EEPROM that is normally supposed to hold a permanent MAC address. Hence, the MAC address must be assigned during boot by the OS. This can be achieved as follows:

1. Create a file `/lib/systemd/system/setmac.service` with the following content

```bash
[Unit]
Description=Set the MAC address for the ENC28J60 ethernet adapter at eth0
Wants=network-pre.target
Before=network-pre.target
BindsTo=sys-subsystem-net-devices-eth0.device
After=sys-subsystem-net-devices-eth0.device

[Service]
Type=oneshot
ExecStart=/sbin/ip link set dev eth0 address 00:de:2a:a8:36:61
ExecStart=/sbin/ip link set dev eth0 up

[Install]
WantedBy=multi-user.target
```
Remember to replace the MAC address as needed.

2. Make the script executable using

`$ sudo chmod 644 /lib/systemd/system/setmac.service`

3. Enable the service and reboot using

```bash
$ sudo systemctl daemon-reload
$ sudo systemctl enable setmac.service
$ sudo reboot
```