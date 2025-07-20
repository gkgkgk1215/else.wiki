## Download files

* Reference:  https://docs.isaacsim.omniverse.nvidia.com/4.5.0/installation/download.html
* Download Isaac Sim 4.5.0  
* Download Isaac Sim Assets


## Install Sim

* https://docs.isaacsim.omniverse.nvidia.com/4.5.0/installation/install_workstation.html

* In cmd console,
```
mkdir C:\isaacsim
cd %USERPROFILE%/Downloads
tar -xvzf "isaac-sim-standalone@4.5.0-rc.36+release.19112.f59b3005.gl.windows-x86_64.release.zip" -C C:\isaacsim
cd C:\isaacsim
post_install.bat
isaac-sim.selector.bat
```

## Install Assets

* https://docs.isaacsim.omniverse.nvidia.com/4.5.0/installation/install_faq.html

* In cmd console,
```
mkdir C:\isaacsim_assets
cd %USERPROFILE%/Downloads
tar -xvzf "isaac-sim-assets-1@4.5.0-rc.36+release.19112.f59b3005.zip" -C C:\isaacsim_assets
tar -xvzf "isaac-sim-assets-2@4.5.0-rc.36+release.19112.f59b3005.zip" -C C:\isaacsim_assets
tar -xvzf "isaac-sim-assets-3@4.5.0-rc.36+release.19112.f59b3005.zip" -C C:\isaacsim_assets
```

## Isaac Lab 2.0

* Download Git and install: https://git-scm.com/downloads

* Download Miniconda and install:  https://www.anaconda.com/download

* While installing, it is required to select "Just Me" and "Add Miniconda3 to my PATH environment variable" option.

* Download Isaac Lab: https://github.com/isaac-sim/IsaacLab.git

* Move the files to C:\IsaacLab

* Install Isaac Lab: https://isaac-sim.github.io/IsaacLab/main/source/setup/installation/binaries_installation.html

* Create symbolic link (admin permission might be required):
```
cd IsaacLab
mklink /D _isaac_sim "C:\isaacsim"
```

* 


