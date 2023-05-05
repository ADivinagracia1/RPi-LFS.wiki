Welcome to the RPi-LFS wiki!

# Setting Up the Pi

Download the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) and flash the Raspberry Pi OS Lite (32-bit). Install on a 32GB SSD minimum (64GB+ preferred) 

## SSH + Wifi
On the SSD, enable ssh by adding the following below

```
touch ssh
```

```
cat > wpa_supplicant.conf << EOF
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=<CA>
network={
 ssid="TELUS0248"
 psk="r9v2nJd3HP2R"
}
EOF
```
