How to update the [HDMI2USB-litex-firmware](https://github.com/timvideos/HDMI2USB-litex-firmware) from the [HDMI2USB prebuilt repository](https://github.com/timvideos/HDMI2USB-firmware-prebuilt) onto your Numato Opsis or Digilent Atlys board.

Currently this is only supported under Linux.

Below is a mix of the following, you will need to ignore the irrelevant parts.
* hardware: Opsis/Atlys
* distro: Debian/Ubuntu
* firmware version: Stable (ask about testing or custom rev)

Required: 
* openocd   0.10.0 
* fxload
* hdmi2usb-mode-switch

# 1. Setup: Install hdmi2usb-mode-switch and its dependencies.  

## Numato Opsis

#### Debian Buster
```
sudo apt install hdmi2usb-mode-switch
```
#### Ubuntu Xenial
```
sudo apt --assume-yes install software-properties-common
sudo add-apt-repository --yes --update ppa:timvideos/fpga-support
sudo apt install hdmi2usb-mode-switch  
```
## Digilent Atlys
```
# Stretch: 
wget https://launchpad.net/~timvideos/+archive/ubuntu/fpga-support/+files/vizzini-dkms_1.0.0-5~ppa3~ubuntu14.04_all.deb
sudo dpkg -i vizzini-dkms_1.0.0-5~ppa3~ubuntu14.04_all.deb

## Trusty:
sudo apt install vizzini-dkms

blacklist xr_usb_serial_common
```

# 2. Get the stable version:
```
wget https://raw.githubusercontent.com/timvideos/HDMI2USB-mode-switch/master/bin/download-prebuilt-firmware.py
python3 download-prebuilt-firmware.py --platform opsis --tag stable --output opsis.hdmi2usb.lm32.bin
```


# 3. Flash the board:

```
hdmi2usb-mode-switch -v --flash-image opsis.hdmi2usb.lm32.bin
```

# 4.  After flashing

Power cycle the board, so it boots the new firmware.

# Notes

## Atlys
needs fx2 blob
```
wget https://raw.githubusercontent.com/timvideos/HDMI2USB-firmware-prebuilt/master/archive/master/v0.0.2-81-gd0d3aea/atlys/hdmi2usb/hdmi2usb.hex
hdmi2usb-mode-switch -v --by-type atlys --load-fx2-firmware hdmi2usb.hex
```

## Solutions to common problems

If you see this (which seems to happen 100% of the time now, so it gets listed here)
```
DNA = 110000001100000011000000110000001100000011000000110000001 (0x181818181818181)
```
Do this, then retry the --flash-image.
```
# Opsis
sudo hdmi2usb-mode-switch -v --mode serial 
```
```
# Atlys (you may need to guess about 006)
fxload -t fx2lp -D /dev/bus/usb/001/006 -I /lib/firmware/hdmi2usb.hex 
```
Otherwise, here are some links to other known problems and solutions.

[common-errors](https://github.com/timvideos/litex-buildenv/wiki/Common-Errors)

[notes about version versions](https://docs.google.com/spreadsheets/d/14BENNLHrGddCI5ZVyB87Tmwt3fnEcA19S776xIYSpVo)

List of revs created by CI
https://code.timvideos.us/HDMI2USB-firmware-prebuilt/revs.txt