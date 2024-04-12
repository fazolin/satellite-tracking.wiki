## Prepare the Raspberry Pi

Download Pi Imager and install last Raspbian:

[Pi Imager](https://www.raspberrypi.com/software/)

Enable SSH on PI Image and configure network.
Update Raspbian
```
sudo apt update
sudo apt upgrade
sudo reboot
```

## Install the Necessary Software

The first thing we need is the USB drivers for the RTL dongle:
```
sudo apt-get install libusb-1.0
```
Since we need to build the latest version of rtl-sdr to actually make use of the RTL dongle, we'll need to install **cmake**:
```
sudo apt-get install cmake
```
We need to make sure the Raspberry Pi doesn't load any SDR kernel modules that will interfere with the rtl-sdr sofware.

Using your favorite text editor, create a new file named /etc/modprobe.d/no-rtl.conf and put the following text in the file. You need to run that text editor as sudo (i.e. 'sudo vi' or 'sudo nano' etc) to write to the modprobe.d directory:
```
blacklist dvb_usb_rtl28xxu
blacklist rtl2832
blacklist rtl2830
```
Install the most recent build of **rtl-sdr**:

