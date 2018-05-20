**This is not currently working as the resulting binary causes a segmenation fault when run on the Raspberry Pi Zero.**

Compiling open-cisterna on the Raspberry Pi Zero can be time-consuming. To shorten turnaround times you can setup cross-compilation on a more capable developer machine.

First install the armv6 toolchain using

    $ sudo apt-get install -qq gcc-arm-linux-gnueabihf libc6-armhf-cross libc6-dev-armhf-cross

Note that this is for ARMv6 devices (aka, the Raspberry Pi 1 and zero). For Raspberry Pi 2/3 use `armv7-unknown-linux-gnueabihf`.

Next you have to tell rust which linker to use. This is done by adding the following to `~/.cargo/config`

    [target.arm-unknown-linux-gnueabihf]
    linker = "arm-linux-gnueabihf-gcc"

After telling rust to target the ARMv6 architecture

    $ rustup target add arm-unknown-linux-gnueabihf

you can build Open Cisterna using

    cargo build --target=arm-unknown-linux-gnueabihf