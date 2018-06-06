# Compilation Problems

## `libudev` missing

If `libudev` is not available on your machine you will see an error message similar to the following during compilation:

```bash
error: failed to run custom build command for `libudev-sys v0.1.4`
process didn't exit successfully: `/home/pi/open-cisterna/target/debug/build/libudev-sys-056affd842fb04bb/build-script-build` (exit code: 101)
--- stderr
thread 'main' panicked at 'called `Result::unwrap()` on an `Err` value: "`\"pkg-config\" \"--libs\" \"--cflags\" \"libudev\"` did not exit successfully: exit code: 1\n--- stderr\nPackage libudev was not found in the pkg-config search path.\nPerhaps you should add the directory containing `libudev.pc\'\nto the PKG_CONFIG_PATH environment variable\nNo package \'libudev\' found\n"', libcore/result.rs:945:5
note: Run with `RUST_BACKTRACE=1` for a backtrace.
```
To get rid of this install 'libudev' using

    $ sudo apt-get install libudev# Compilation Problems

## `libudev` missing

If `libudev` is not available on your machine you will see an error message similar to the following during compilation:

```bash
error: failed to run custom build command for `libudev-sys v0.1.4`
process didn't exit successfully: `/home/pi/open-cisterna/target/debug/build/libudev-sys-056affd842fb04bb/build-script-build` (exit code: 101)
--- stderr
thread 'main' panicked at 'called `Result::unwrap()` on an `Err` value: "`\"pkg-config\" \"--libs\" \"--cflags\" \"libudev\"` did not exit successfully: exit code: 1\n--- stderr\nPackage libudev was not found in the pkg-config search path.\nPerhaps you should add the directory containing `libudev.pc\'\nto the PKG_CONFIG_PATH environment variable\nNo package \'libudev\' found\n"', libcore/result.rs:945:5
note: Run with `RUST_BACKTRACE=1` for a backtrace.
```
To get rid of this install 'libudev' using

    $ sudo apt-get install libudev