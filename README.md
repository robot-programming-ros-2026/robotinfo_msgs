# robotinfo_msgs (ROS1 Noetic) - custom message and services

| File | Content |
|------|---------|
| `msg/GameUserMsg.msg` | `string name`, `string username`, `int64 age` |
| `srv/GetUserScore.srv` | request `string username` / response `int64 score` (percentage, -1 if unknown) |
| `srv/SetGameDifficulty.srv` | request `string change_difficulty` (`easy`, `medium`, `hard`) / response `bool success` |

## Build
```bash
cd ~/catkin_ws && source /opt/ros/noetic/setup.bash && catkin_make && source devel/setup.bash
rosmsg show robotinfo_msgs/GameUserMsg
rossrv show robotinfo_msgs/GetUserScore
rossrv show robotinfo_msgs/SetGameDifficulty
```
Used by the package `robot_info`.
