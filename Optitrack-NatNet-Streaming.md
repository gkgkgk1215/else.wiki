* Download Motive 2.3.3 here:
https://optitrack.com/support/downloads/

* Update or install Direct X to avoid errors when starting Motive on Windows.

* Open Streaming Pane and turn everything on.

* Set local IP address such as 192.168.100.30 (server on Windows) and 192.168.100.20 (client on Linux)

* On Linux PC, download NatNet SDK 4.0.0 here:

 https://optitrack.com/support/downloads/developer-tools.html

* Copy library file to /usr/lib/

* Run sample code:  ./SampleClient 192.168.100.30

* [Important] Turn off the firewall on Windows

* Modify setting: Application Setting -- Live Reconstruction -- Maximum Residual (the smaller the better)