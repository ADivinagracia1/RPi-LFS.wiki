Welcome to the RPi-LFS wiki!

# Setting Up the Pi

Download the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) and flash the Raspberry Pi OS Lite (32-bit). Install on a 32GB SSD minimum (64GB+ preferred) 

## SSH + Wifi
https://www.youtube.com/watch?v=63yw7b0NuWc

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
 psk="<REDACTED>"
}
EOF
```

at this point, eject the SSD out of your computer and run it on the raspberry pi

Use the following commands to connect to the raspberry pi (without connecting anything to it)
```
ping raspberrypi.local
```

Use the default login to ssh into the Pi
```
ssh pi@192.168.X.XX
```