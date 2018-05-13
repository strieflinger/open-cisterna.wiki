Open Cisterna is an open source software for monitoring the fluid level in a cistern.

It is designed to run on a SBC-based [[sensor hardware|Reference Hardware]].

# Design Decisions

* An Open Cisterna sensor will be used for years or even decades. Hence, the system is based on high-quality HW/SW components with long-time support. To ensure availability of components, the [[reference hardware|Reference Hardware]] is based on a widely used Single Board Computer. The preference for an SBC over a microcontroller was given to profit from the high abstration layer offered by Linux and the resulting portability to another SBC which makes the SW implementation more future-proof.
* The sensor will be operated in a rough environment, hence the reference hardware is ready for underground installation in a high humidity environment.
* The system must be easily installable. Hence, the only external connection is Ethernet for communication and power supply (POE).
* The system must integrate well into existing Smart Homes. Hence, we will provide an [OpenHAB 2 binding for Open Cisterna](https://github.com/slotbaer/open-cisterna-openhab). Contributions of other integrations are welcome.
* The effort to implement and maintain the code should be as small as possible. Open Cisterna makes heavy use of OSS. To give something back to the world it is itself OSS with a permissive license.