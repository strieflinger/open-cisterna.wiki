Open Cisterna is an open source software for monitoring the fluid level in a cistern.

It is designed to run on a SBC-based [[sensor hardware|Reference Hardware]].

# Design Decisions

* Since a fluid-level sensor will be used for years or even decades, the system must be based on HW/SW components with long-time support with a degree of abstraction. Hence, the [[reference hardware|Reference Hardware]] is based on a widely used Single Board Computer that is able to run a Linux.
* The sensor will be operated in a rough environment, hence the reference hardware is ready for underground installation in a high moisture environment.
* The system must be easily installable. Hence, the only external connection is Ethernet for communication and power supply (POE).
* The system must integrate well into existing Smart Homes. Hence, we will provide a [OpenHAB 2 binding for Open Cisterna](https://github.com/slotbaer/open-cisterna-openhab). Contributions of other integrations are welcome.
* The effort to implement and maintain the code should be as small as possible. Hence, Open Cisterna makes heavy use of OSS. To give something back to the world it is itself OSS with a permissive license.