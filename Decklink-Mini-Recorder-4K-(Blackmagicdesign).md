* Official Webpage:  https://www.blackmagicdesign.com/

# Install Linux Driver

* Support--Capture and Playback--Type model(DeckLink Mini Recorder 4K, S/N=13179157, 13178882)
* Download the driver and extract (Blackmagic_Desktop_Video_Linux_12.4.tar)
```
sudo apt update
sudo apt install dkms linux-headers-$(uname -r) build-essential
cd ~/Downloads/Blackmagic_Desktop_Video_Linux_12.4/deb/x86_64
sudo dpkg -i *
```

# Install SDK (just for simple tests)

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

or

dmesg | grep -i black
ls /dev/blackmagic
```

* You can quickly test the frame grabber using `MediaExpress` which should be installed along the drivers. You can also select the video input using `BlackmagicDesktopVideoSetup` (also installed along drivers).

* Check in the "MediaExpress" that you see the image streaming. Change the source and check the images are properly showing.
* If only one source is working, debug using ffmpeg. In my case, the issue was fixed while installing 'nasm' and the following dependencies:  (debugging with GPT was really helpful)
```
sudo apt update
sudo apt install nasm

and

sudo apt install yasm pkg-config libavdevice-dev libavfilter-dev libavformat-dev \
libswscale-dev libavcodec-dev libavutil-dev libfreetype6-dev
```


# Install ROS package for streaming (gstreamer, gscam)
* 


