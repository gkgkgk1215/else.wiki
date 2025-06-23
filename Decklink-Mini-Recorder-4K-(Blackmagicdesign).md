* Official Webpage:  https://www.blackmagicdesign.com/

# Install Driver

* Support--Capture and Playback--Type model(DeckLink Mini Recorder 4K, S/N=13179157, 13178882)
* Download the driver and extract (Blackmagic_Desktop_Video_Linux_12.4.tar)
```
sudo apt update
sudo apt install dkms linux-headers-$(uname -r) build-essential
cd ~/Downloads/Blackmagic_Desktop_Video_Linux_12.4/deb/x86_64
sudo dpkg -i *
```

# Install SDK

* (IMPORTANT) "SDK Version" should be same as "Driver Version"
* Developer--Desktop--SDK and Software--SDK--Download
* Download the driver and extract (Blackmagic_DeckLink_SDK_12.4.2.zip)
* Compile and check the list of device:
```
cd ~/Downloads/Blackmagic_DeckLink_SDK_12.4.2/Blackmagic\ DeckLink\ SDK\ 12.4.2/Linux/Samples/
make
```
* Test Device
```
cd ~/Downloads/Blackmagic_DeckLink_SDK_12.4.2/Blackmagic\ DeckLink\ SDK\ 12.4.2/Linux/Samples/bin/x86_64
./DeviceList
./Capture -d 0 -m -1
./CaptureStills -d 0 -m -1 -n 10 -i 60 ~/Pictures/
```

