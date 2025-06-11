https://dvrk.readthedocs.io/2.3.0/index.html

*** Generate config

시리얼 넘버 매칭 확인 필요
rosrun saw_intuitive_research_kit_applications dvrk-config-generator.py -a PSM1 -g Si -H dRA1 -s 593673
rosrun saw_intuitive_research_kit_applications dvrk-config-generator.py -a PSM2 -g Si -H dRA1 -s 640216
rosrun saw_intuitive_research_kit_applications dvrk-config-generator.py -a PSM3 -g Si -H dRA1 -s 432789
rosrun saw_intuitive_research_kit_applications dvrk-config-generator.py -a ECM -g Si -H dRA1 -s 593672



*** IO Check

rosrun saw_robot_io_1394_ros robot_io_console -c src/dvrk_config_dgist/dgist-daVinci-Si/sawRobotIO1394-ECM-438610.xml


*** Console


