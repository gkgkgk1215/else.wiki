Download the latest ver.
https://www.coppeliarobotics.com/downloads

Download previous of the sim
https://www.coppeliarobotics.com/previousVersions



3 lines in the bash file:
```bash
export COPPELIASIM_ROOT=/home/minho/CoppeliaSim_Edu_V4_1_0_Ubuntu20_04
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$COPPELIASIM_ROOT
export QT_QPA_PLATFORM_PLUGIN_PATH=$COPPELIASIM_ROOT
```

```
source ~/.bashrc
```



If you want to continue to use CoppeliaSim Edu V4.1.0 past July 2021, then simply add following in the system/usrset.txt file:
allowOldEduRelease=7501


If you want to continue to use CoppeliaSim Edu V4.2.0 past April 2022, then simply add following in the system/usrset.txt file:
allowOldEduRelease=7775

https://forum.coppeliarobotics.com/viewtopic.php?f=9&t=9334

