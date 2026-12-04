# Student CSV files

Copy the students' CSV files (from `ur3e_traj_tools`' `bag_to_csv`) into this folder.
They are not committed to git: only this README is.

Inside the container, play one in Gazebo first, then on the real robot:

```bash
cd ~/enpm662_ws
ros2 run ur3e_traj_tools play_trajectory --ros-args -p use_sim_time:=true -p file:=src/student_csv/NAME.csv
ros2 run ur3e_traj_tools play_trajectory --ros-args -p file:=src/student_csv/NAME.csv -p speed:=0.5 -p min_tool_z:=0.12
```
