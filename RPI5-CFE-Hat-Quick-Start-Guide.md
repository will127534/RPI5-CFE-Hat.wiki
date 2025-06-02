# Quickstart guide for CFE Hat

## Connecting the FPC to RPI5
**It is important to connect the FPC cable in the correct orientation! Please double check the connection before you boot up.**
1. Orientate the FPC cable with the arrow pointing to RPI. 
![](https://github.com/will127534/RPI5-CFE-Hat/blob/images/_DSC4409.jpg) 
2. insert the FPC cable to RPI5 PCIe FPC connector. 
![](https://github.com/will127534/RPI5-CFE-Hat/blob/images/_DSC4411.jpg) 

## Connecting the FPC cable to CFE Hat
1. lift the FPC connector latch. 
![](https://github.com/will127534/RPI5-CFE-Hat/blob/images/_DSC4404.jpg) 

2. Insert the FPC. 
![](https://github.com/will127534/RPI5-CFE-Hat/blob/images/_DSC4405.jpg) 

3. Press down the FPC latch to lock the cable. 
![](https://github.com/will127534/RPI5-CFE-Hat/blob/images/_DSC4406.jpg) 

## Connect I2C 
If you want to use the automount feature, you will need to either: 1. connect the Qwiic to RPI 2. Solder the 2x3 pin on to the board and mount it to the top. 

For Qwiic:  
![](https://github.com/will127534/RPI5-CFE-Hat/blob/images/_DSC4418.jpg) 

For 2x3 pin connector:  
![](https://github.com/will127534/RPI5-CFE-Hat/blob/images/_DSC4179.jpg) 

## Install software
1. Download automount script:  
`wget https://github.com/will127534/RPI5-CFE-Hat/raw/main/Software/automount.py`  
2. Enable I2C port by `sudo raspi-config` and Interface Options -> I2C -> Enable
3. By default the script is using I2C port 1, if you need to change it to port other then the default I2C port on the RPI GPIO, do `nano ./automount.py` and change the line `i2c_ch = 1` to match the port  
4. Install python library
```
sudo apt install python3-smbus python3-psutil
```
4. Run the script on startup with crontab by `crontab -e`, select nano and write the following line on the bottom
```
@reboot python3 /home/pi/automount.py
``` 
5. reboot


## Usage
1. Insert CFexpress card and you should see the drive shows up in `/media/RAW`
2. If the mount is successful, you will see the Mounted LED light up on the CFE Hat. 
3. Press Eject button on the hat to unmount the drive.  
4. Once the mount led turned off, it is safe to un-plug the drive. 

Note:
1. If this is a fresh NVMe without any filesystem, you will see the device under `/dev` while the mount led won't light up, you can use `dmesg` to check if the PCIe device has successfully loaded.  
2. Once RPI5 shutdown, the PWR OFF led will light up showing the Enable pin on the RPI5's PCIe FPC connector is not active, and the NVMe 3.3V power will shutdown too.
3. Button LED is connected to MCU indicate the button state.

