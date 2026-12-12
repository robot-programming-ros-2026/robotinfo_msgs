# robotinfo_msgs (ROS1 Noetic) - custom message and services

| File | Content |
|------|---------|
| `msg/GameUserMsg.msg` | `string name`, `string username`, `int64 age` |
| `srv/GetUserScore.srv` | request `string username` / response `int64 score` (percentage, -1 if unknown) |
| `srv/SetGameDifficulty.srv` | request `string change_difficulty` (`easy`, `medium`, `hard`) / response `bool success` |

## Build
```bash
cd ~/catkin_ws/src
git clone -b ROS https://github.com/robot-programming-ros-2026/robotinfo_msgs.git
cd ~/catkin_ws && source /opt/ros/noetic/setup.bash && catkin_make && source devel/setup.bash
rosmsg show robotinfo_msgs/GameUserMsg
rossrv show robotinfo_msgs/GetUserScore
rossrv show robotinfo_msgs/SetGameDifficulty
```
Used by the package `robot_info`.

## Team
| Name | GitHub | Main responsibility |
|------|--------|---------------------|
| Luis Ros | @ByRussX | game_node, services, parameters |
| Leandro Bernal | @leannnbm | info_user_node, control_node, result_game_node, launcher, robotinfo_msgs |
| Nicolás Hernández | @nicohsaurbier | ROS2 package, ros1_bridge, rosbag, GitHub, documentation |
