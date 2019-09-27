必要なものをインストールします

```
cd ~/catkin_ws/src
git clone https://github.com/ryugirou/robot.git --recursive 
cd ~/catkin_ws
rosdep install --from-paths src --ignore-src
```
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
rostopic type /can_tx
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

launchファイル
```xml:launch/debug.launch
<?xml version="1.0"?>
<launch>
  <arg name="manager_name" default="nodelet_manager" />
  <arg name="nodelet_mode" default="standalone" /><!-- set to standalone if you want to use as node-->
   
  <group if="$(eval nodelet_mode=='load')">
    <node pkg="nodelet" type="nodelet" name="$(arg manager_name)" args="manager" output="screen"/>
  </group>

  <!-- CAN -->
  <node pkg="nodelet" type="nodelet" name="usb_can_node" args="$(arg nodelet_mode) can_plugins/UsbCanNode $(arg manager_name)" output="screen">
    <param name="port" value="/dev/ttyUSB0"/>
  </node>    

  <node pkg="nodelet" type="nodelet" name="can_handler" args="$(arg nodelet_mode) can_plugins/CanHandler $(arg manager_name)" output="screen">
    <param name="beta0" value="$(eval 0x4e0)"/>
    <param name="beta1" value="$(eval 0x4b8)"/>
    <param name="beta2" value="$(eval 0x4d4)"/>
    <param name="beta3" value="$(eval 0x4d0)"/>
    <remap from="beta/motor0_cmd_vel" to="base/motor0_cmd_vel"/>
    <remap from="beta/motor1_cmd_vel" to="base/motor1_cmd_vel"/>
    <remap from="beta/motor2_cmd_vel" to="base/motor2_cmd_vel"/>
    <remap from="beta/motor3_cmd_vel" to="base/motor3_cmd_vel"/>
  </node>

  <!-- convert x-y velocity to each motor velocity -->
  <node pkg="nodelet" type="nodelet" name="base_controller" args="$(arg nodelet_mode) base_controller_plugins/Omni4 $(arg manager_name)" output="screen">
    <param name="motor_max_acc" value="50" />
    <param name="motor_max_vel" value="80" />
    <param name="invert_x" value="false" />
    <param name="invert_y" value="true" />
    <param name="invert_z" value="true" />
    <param name="robot_radius" value="0.25" />
    <param name="wheel_radius" value="0.1" />
    <remap from="motor0_cmd_vel" to="base/motor0_cmd_vel" />
    <remap from="motor1_cmd_vel" to="base/motor1_cmd_vel" />
    <remap from="motor2_cmd_vel" to="base/motor2_cmd_vel" />
    <remap from="motor3_cmd_vel" to="base/motor3_cmd_vel" />
  </node>    

  <node name="joy_node" pkg="joy" type="joy_node" />    

  <!-- joy teleop -->
  <node pkg="robot_control" type="base_teleop_joy" name="base_teleop_joy" output="screen">
    <rosparam file="$(find robot_control)/config/joy/ds4.yaml" command="load" />
    <param name="max_lin" value="10" />
    <param name="max_ang" value="3" />
    <param name="publish_vel" value="true" />
    <remap from="cmd" to="beta/cmd" />
  </node>

</launch>
```
順番に見ていきます

```xml
  <arg name="manager_name" default="nodelet_manager" />
  <arg name="nodelet_mode" default="standalone" /><!-- set to standalone if you want to use as node-->
```

[nodelet](http://wiki.ros.org/nodelet)に関する設定
nodelet_modeを普段はloadにしてrqt_graphなどをみてデバックするときはstandaloneに設定してください

```xml
  <!-- CAN -->
  <node pkg="nodelet" type="nodelet" name="usb_can_node" args="$(arg nodelet_mode) can_plugins/UsbCanNode $(arg manager_name)" output="screen">
    <param name="port" value="/dev/ttyUSB0"/>
  </node>
```

usb_can_nodeを起動しています
failed to open serial portって怒られるとき大体portの名前が違うか権限がないかのどっちかです

```xml
  <node pkg="nodelet" type="nodelet" name="can_handler" args="$(arg nodelet_mode) can_plugins/CanHandler $(arg manager_name)" output="screen">
    <param name="beta0" value="$(eval 0x4e0)"/>
    <param name="beta1" value="$(eval 0x4b8)"/>
    <param name="beta2" value="$(eval 0x4d4)"/>
    <param name="beta3" value="$(eval 0x4d0)"/>
    <remap from="beta/motor0_cmd_vel" to="base/motor0_cmd_vel"/>
    <remap from="beta/motor1_cmd_vel" to="base/motor1_cmd_vel"/>
    <remap from="beta/motor2_cmd_vel" to="base/motor2_cmd_vel"/>
    <remap from="beta/motor3_cmd_vel" to="base/motor3_cmd_vel"/>
  </node>
```

can_handlerを起動しています

betaxのパラメータのところにidをいれて下さい

モーター４つ分しか設定してませんが同様にパラメータを設定すれば10個まで使えます

```xml
  <!-- convert x-y velocity to each motor velocity -->
  <node pkg="nodelet" type="nodelet" name="base_controller" args="$(arg nodelet_mode) base_controller_plugins/Omni4 $(arg manager_name)" output="screen">
    <param name="motor_max_acc" value="50" />
    <param name="motor_max_vel" value="80" />
    <param name="invert_x" value="false" />
    <param name="invert_y" value="true" />
    <param name="invert_z" value="true" />
    <param name="robot_radius" value="0.25" />
    <param name="wheel_radius" value="0.1" />
    <remap from="motor0_cmd_vel" to="base/motor0_cmd_vel" />
    <remap from="motor1_cmd_vel" to="base/motor1_cmd_vel" />
    <remap from="motor2_cmd_vel" to="base/motor2_cmd_vel" />
    <remap from="motor3_cmd_vel" to="base/motor3_cmd_vel" />
  </node> 
```

base_controllerを起動しています

motor_max_acc:モーターに送る速度指令の変化量の最大値[rad/s^2]

motor_max_vel:モーターに送る速度指令の最大値[rad/s]

invert_x:Vxの反転、x方向の速度指令を送っているのに機体が-x方向に動くときにtrueにする

robot_radius:機体中心から車輪まで[m]

wheel_radius:車輪半径[m]

```xml
  <node name="joy_node" pkg="joy" type="joy_node" />    

  <!-- joy teleop -->
  <node pkg="robot_control" type="base_teleop_joy" name="base_teleop_joy" output="screen">
    <rosparam file="$(find robot_control)/config/joy/ds4.yaml" command="load" />
    <param name="max_lin" value="10" />
    <param name="max_ang" value="3" />
    <param name="publish_vel" value="true" />
    <remap from="cmd" to="beta/cmd" />
  </node>
```

joy_nodeとbase_teleop_joyを起動しています

```xml
<rosparam file="$(find robot_control)/config/joy/ds4.yaml" command="load" />
```

ここはint32[],float32[]のインデックスとボタンの対応が書いてあるファイルを読み込んでます

max_lig: Vx(Vy)の最大値[m/s]

max_ang: Vthetaの最大値[rad/s]

速度を制限しても加速度制限してないからあんま意味ないかも

**不具合を見つけたらissueに書くか、修正してプルリクエストをお願いします**



