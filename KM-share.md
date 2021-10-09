# Barrier
It is a good option alternative to [Synergy](https://symless.com/synergy).
Official repo [webpage](https://github.com/debauchee/barrier)

Download [Windows version](https://github.com/debauchee/barrier/releases) and [Ubuntu version for 20.04](https://launchpad.net/ubuntu/+source/barrier/2.3.2+dfsg-1build1)

## Install on Ubuntu
Extract the downloaded tar.xz file and move it to the home folder
```bash
mv ~/Downloads/barrier_2.3.2 ~ -r && cd ~/barrier_2.3.2 
./clean_build.sh
cd build && sudo make install  # They installs to /usr/local/
```

To start automatically when booting,
Add barrier shell to the "Startup Applications Preferences".
The binary file is in the "/home/minho/barrier-2.3.2/build/bin/barrier"

For start-up as a client, you might want to use the following command:
```
barrierc -f --no-tray --debug INFO --name minho_linux [192.168.0.5]:24800
```
