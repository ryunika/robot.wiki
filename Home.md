このパッケージが直接依存するパッケージを見てみます
```
rospack depends1 robot_control
```
結果は次のようになります
```
gazebo_ros
roscpp
rospy
std_msgs
tf
control_msgs
controller_manager
robot_state_publisher
gmapping
effort_controllers
urg_node
move_base
amcl
map_server
gazebo_ros_control
dwa_local_planner
joy
dynamic_reconfigure
base_controller_plugins
can_plugins
odometry_source_plugins
```
このなかで
base_controller_plugins、
can_plugins、
odometry_source_plugins
は独自のパッケージなのでここで使い方を説明していきます（それ以外に関してはrosの公式を見るのがわかりやすい）
```
roslaunch robot_control debug.launch
```
別のターミナルを開いて
```
rqt_graph
```
下のような画像が表示されます
![画像の説明](wiki/images/rosgraph.png)
* [joy_node](http://wiki.ros.org/joy)

コントローラからの入力を/joyというトピックにpublishしています
```
rostopic type /joy
```
```
sensor_msgs/Joy
```
![](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/Joy.html)
* base_teleop_joy
* base_controller
* usb_can_node
* can_handler
