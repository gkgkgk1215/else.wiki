# MTM is not able to home

* Open file and modify homing tolerance to 4 deg or more:
```
gedit ~/catkin_ws/src/cisst-saw/sawIntuitiveResearchKit/core/components/code/mtsIntuitiveResearchKitMTM.cpp

m_trajectory_j.goal_tolerance.SetAll(3.0 * cmnPI_180); // hard coded to 3 degrees
m_trajectory_j.goal_tolerance.at(JNT_WRIST_ROLL) = 6.0 * cmnPI_180; // roll has low encoder resolution
m_trajectory_j.goal_tolerance.at(4) = 4.0 * cmnPI_180; // roll has low encoder resolution
```
* Recompile ``catkin build`` to reflect the change.