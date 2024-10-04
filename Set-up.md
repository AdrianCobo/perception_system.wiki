1) Instala Ros2 [Probado en [Humble](https://docs.ros.org/en/humble/Installation/Alternatives/Ubuntu-Development-Setup.html)] y Jazzy
2) Instala cyclone as rmw_dds (optional)
```shell
sudo apt install ros-humble-rmw-cyclonedds-cpp*
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
```
3) Clona este repo, el del [Lidar](https://github.com/AdrianCobo/rslidar_sdk) y el de la [construcción de mapas 3D](https://github.com/rsasaki0109/lidarslam_ros2) y sigue las instrucciones de instalacion (Si usas Jazzy ejecuta también en tu terminal: $ sudo apt install libg2o-dev)  
4) Compila
5) Instala los paquetes de la camara
```shell
sudo apt install ros-humble-librealsense2-* ros-humble-xacro ros-humble-realsense2-description ros-humble-imu-filter-madgwick-* ros-humble-realsense2-*
rosdep update
rosdep install --from-paths src --ignore-src -y --skip-keys "fastcdr rti-connext-dds-5.3.1 urdfdom_headers"
```

## Prueba el sistema con mola:
```shell
sudo apt install  ros-$ROS_DISTRO-mola  ros-$ROS_DISTRO-mola-lidar-odometry
ros2 launch perception_system simulated_system.launch.py
ros2 launch mola_lidar_odometry ros2-lidar-odometry.launch.py lidar_topic_name:=/rslidar_points
ros2 bag play rosbag2_2024_09_18-16_48_39
```

## Problemas conocidos:
Si tienes problemas con la imu de la camara prueba a configurar las reglas udev:  
Posible mensaje de error: [realsense2_camera_node-1]  24/09 12:16:19,876 ERROR [138762487072320] (backend-v4l2.cpp:2970) xioctl(VIDIOC_QBUF) failed when requesting new frame! fd: 31 error: No such device  

[Solución](https://dev.intelrealsense.com/docs/compiling-librealsense-for-linux-ubuntu-guide?_ga=2.136179505.1802472520.1727172753-1313938100.1727172753)
*Sigue el tutorial solo hasta ejecutar el script: ./scripts/setup_udev_rules.sh  

## Lanzar simulación:
```shell
ros2 launch perception_system simulated_system.launch.py
ros2 launch perception_system lidarslam.launch.py
ros2 bag play rosbag2_2000_01_01-02_08_14_0-001.db3
```
¡¡¡ No olvides cambiar los ficheros de /config y los topics de los launchers segun tus necesidades!!!
