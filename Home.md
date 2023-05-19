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

### SSH problems
#### Problem with the Pi: 
One possible cause of this issue is that the SSH server is not running on the Raspberry Pi, or is not running on the default port (port 22). You can try restarting the SSH server on the Raspberry Pi to see if that resolves the issue. To do so, you can run the following command **on the Raspberry Pi**: (note that you need to connect a keyboard onto the Pi and type in the login info first)

```
sudo service ssh restart
```
Run this every time you see an error that looks like:
```
ssh: connect to host 192.168.1.XX port 22: Connection refused
```

#### Problem with the client machine
The ip that the Pi is returning might have been in used by this machine before. That is saved in ssh-keygen. Run the following command (editing the ip address number itself) to remove the ssh keys of those unused ip numbers from your system
```
ssh-keygen -R 192.168.1.XX
```
Another problem is that you might get an error that looks like a man-in-the-middle attack (i dont know why, pin) that looks like 
```
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
```
To fix this perform the following:
1. run the command `nano ~/.ssh/known_hosts`
2. Find the ip address that corressponds to your current pi `(192.168.1.XX ssh-ed24419 AAAAA....)`
3. Delete that line
You may now SSH into the pi from here
From here, you may begin [Chapter 2.2](https://www.linuxfromscratch.org/lfs/view/stable/chapter02/hostreqs.html) of Linux from scratch

