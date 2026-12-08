# Homework 1 Notes

## Toolchain
I used the standard Ubuntu toolchain, `aarch64-linux-gnu-gcc` (version 15.2.0). So I didn't use the Bootlin one, just what installs via apt.

## Build instructions
To build I just run `make` in the folder.
If I want to clean it before building I use `make clean`.

## Why $ORIGIN?
I went with `$ORIGIN` instead of `LD_LIBRARY_PATH`. In the Makefile I put `-Wl,-rpath,'$$ORIGIN'`. 
The reason is it just felt cleaner. This way the `hello` program always looks for `libmessage.so` in the same folder where it is currently located. I don't have to worry about where I'm running it from and I don't hardcode absolute paths from my host machine, which would break if I copy files to RPi.

## Problems I had
The biggest headache was the Makefile. At first it kept throwing `missing separator` error becouse I was using spaces instead of TAB. Once I fixed that, everything compiled from the first try.
