# About

Dsmrd is a daemon to read out the P1 port of dutch smart meter systems. It is compliant to the DSMR Companion standard v5.1 and earlier versions of the protocol. Dsmrd also incorporates a small web server that can be used to watch the meter from remote PC and/or smartphone and tablet.

Currently dsmr runs on Linux (including Raspberry PI w/ Raspbian) and FreeBSD.

Warning: as this is a very new project, it has not been tried on a wide variety of smart meters yet! Should you encounter any problems during building, running or receive errors or warnings in the log, please mail me (mailto:info@dsmrd.org) and I will take a look at it. My goal is of course to support as many meters as possible!

# Download

Dsmrd is currently only available as source download.

Grab the latest source download here:
* [v0.1.0](https://github.com/dsmrd/dsmrd/releases/download/v0.1.0/dsmrd-0.1.0.tar.gz)

# Build from source

dsmrd build process is similar to other GNU style packages:
* unpack the sources and cd into the directory
* run './configure'
* run 'make' to build the package
* run 'make install' to install the package into the default location

You can now start the daemon by running 'dsmrd'.