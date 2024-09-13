1) Instala Ros2 [Probado en [Humble](https://docs.ros.org/en/humble/Installation/Alternatives/Ubuntu-Development-Setup.html)]
2) Install cyclone as rmw_dds
```shell
sudo apt install ros-humble-rmw-cyclonedds-cpp*
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
```
3) Clona este repo, el del [Lidar](https://github.com/AdrianCobo/rslidar_sdk) y el de la [construcción de mapas 3D](colcon build --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release) y sigue las instrucciones de instalacion
4) Compila
5) Instala los paquetes de la camara
```shell
sudo apt install ros-humble-librealsense2-*
sudo apt install ros-humble-realsense2-*
rosdep update
rosdep install --from-paths src --ignore-src -y --skip-keys "fastcdr rti-connext-dds-5.3.1 urdfdom_headers"
```