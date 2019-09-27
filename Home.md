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
次が返ってきます
```
sensor_msgs/Joy
```
[ググると簡単にドキュメントが見つかります](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/Joy.html)

これによるとfloat32とint32の配列が中身に入っていてることがわかる

配列のインデックスとそれぞれのボタン（ジョイスティック）が対応している
```
rostopic echo /joy
```
で実際のメッセージを確認してみてください（コントローラを操作すると値が変わっていくのがわかる）
* base_teleop_joy

float32,int32の配列だと扱いづらいのでこのnodeでtwist型に変えます

先ほど同様にして
```
rostopic type /cmd_vel
```
```
geometry_msgs/Twist
```
[twist型のドキュメントはこれ](http://docs.ros.org/melodic/api/geometry_msgs/html/msg/Twist.html)

geometry_msgs/Vector3型のlinearという変数とangularという変数があるらしい

[geometry_msgs/Vector3のドキュメントはこれで](http://docs.ros.org/melodic/api/geometry_msgs/html/msg/Vector3.html)

float64のx,y,zという変数がある

twist型のドキュメントに
>　# This expresses velocity in free space broken into its linear and angular parts.

コメントしてあるようにこれらは速度と角速度のx,y,z軸成分を表している
```
rostopic echo /cmd_vel
```
で実際のメッセージを確認してみてください
* base_controller

Vx(linear.x),Vy(linear.y),Vtheta(angular.z)が与えられるとそれぞれのタイヤにおくるべき速度指令が決まる

[４輪オムニの場合](https://www.jstage.jst.go.jp/article/jacc/53/0/53_0_323/_pdf)

メッセージの型は

```
rostopic type /base/motor0_cmd_vel
```

```
std_msgs/Float64
```

float64みたいです

```
rostopic echo /base/motor0_cmd_vel
```

で実際のメッセージを確認してみてください（MDの仕様でrad/sを表す）
* can_handler

データをcanに適した型に直す（もしくはその逆）

```
rostopic type /can_rx
```
```
can_msgs/CanFrame
```

これはググッて出てこないと思います

```
cat ~/catkin_ws/src/robot/can_msgs/msg/CanFrame.msg
```

```
Header header
uint32 id
bool is_rtr
bool is_extended
bool is_error
uint8 dlc
uint8[8] data
```

* usb_can_node

/can_txにきたデータをusbserialで基盤に送り、基盤から送られてきたデータを/can_rxにpublishする

