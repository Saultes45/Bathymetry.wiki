# RPi as Access Point (AP)
Creating a wifi for downloading the configuration file from BS to the USV when the distance is short
Matlab files to **generate config files** and **download them** will be uploaded.

### Links
good:
* https://howtoraspberrypi.com/create-a-wi-fi-hotspot-in-less-than-10-minutes-with-pi-raspberry/
* https://github.com/billz/raspap-webgui#manual-installation

can help:
* https://cdn-learn.adafruit.com/downloads/pdf/setting-up-a-raspberry-pi-as-a-wifi-access-point.pdf
* https://www.raspberrypi.org/documentation/configuration/wireless/access-point.md

### Commands
`sudo cp /etc/wpa_supplicant/wpa_supplicant.conf /etc/wpa_supplicant/wpa_supplicant.conf.sav`

`sudo cp /dev/null /etc/wpa_supplicant/wpa_supplicant.conf`

`wget -q https://git.io/voEUQ -O /tmp/raspap && bash /tmp/raspap`

### Config
* IP address: 10.3.141.1
* Username: admin
* Password: same password as black laptop
* DHCP range: 10.3.141.50 to 10.3.141.255
* SSID: raspi-USV-letter
* Password: same password as black laptop

# IMU
## URL

**NO LIBRARY TO INSTALL**

Make sure **I2C is enabled** (`sudo raspi-config`)

Running on 3.3v

* http://ozzmaker.com/python-code-for-berryimu-accelerometer-gyroscope-magnetometer-pressure-sensor/
* https://github.com/mwilliams03/BerryIMU
## Dropbox
\RFUSV\USV
* IMU.y
* LSM9DS0.py
* LSM9DS1.py

# Datalog @ boot (sonar and GNSS receiver)
## URL
Look at solution 1 (on 3): every time you log in
https://raspberrypi.stackexchange.com/questions/8734/execute-script-on-start-up

commands (this is not mine, I just pasted it from the forum):
*  cd ~
*  sudo nano superscript
*  sudo nano .bashrc
* ./superscript (add @ the end , append)
* touch /home/pi/Desktop/EnableSuperScript.txt

## Dropbox
\RFUSV\USV
* killScreenAfter5s.sh
* LogGNSSData.sh
* LogSonarData.sh

\Data from sonar test\combined\
* superscript

# 

# 3G module Huawei (E303h-2)
### Tuto
http://www.instructables.com/id/Raspberry-Pi-as-a-3g-Huawei-E303-wireless-Edima/
http://alexanderhoughton.co.uk/blog/guide-sending-an-sms-with-raspberry-pilinux-huawei-e303-mobile-dongle/
http://alexanderhoughton.co.uk/blog/guide-sending-an-sms-with-raspberry-pilinux-huawei-e303-mobile-dongle/
### Spark
https://www.spark.co.nz/help/mobile/set-up/set-up-mobile/
### Not sure but can help
https://shkspr.mobi/blog/2012/07/3g-internet-on-raspberry-pi-success/
http://www.draisberghof.de/usb_modeswitch/bb/viewtopic.php?f=4&t=1734&start=15
https://www.raspberrypi.org/forums/viewtopic.php?t=80925
## usb-switchmode
## ppp
## Sakis3g interactive
https://github.com/Trixarian/sakis3g-source
## Option 4. Office (oa.)