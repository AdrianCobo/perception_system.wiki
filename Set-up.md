1) Instala Ros2 [Probado en [Humble](https://docs.ros.org/en/humble/Installation/Alternatives/Ubuntu-Development-Setup.html)]
2) Install cyclone as rmw_dds
```shell
sudo apt install ros-humble-rmw-cyclonedds-cpp*
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
```
3) Clona este repo, el del [Lidar](https://github.com/AdrianCobo/rslidar_sdk) y el de la [construcción de mapas 3D](https://github.com/rsasaki0109/lidarslam_ros2) y sigue las instrucciones de instalacion
4) Compila
5) Instala los paquetes de la camara
```shell
sudo apt install ros-humble-librealsense2-* ros-humble-imu-filter-madgwick-* ros-humble-realsense2-*
rosdep update
rosdep install --from-paths src --ignore-src -y --skip-keys "fastcdr rti-connext-dds-5.3.1 urdfdom_headers"
```

## Setting Cuda:
 ros2 launch perception_system perception_system.launch.py
 ros2 launch lidarslam  lidarslam.launch.py
 
 first update cuda:
 https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&Distribution=Ubuntu&target_version=20.04&target_type=deb_local
 https://github.com/IntelRealSense/librealsense/issues/12831
 
 realsense from source with cuda:
 apt list --installed | grep realsense
 apt remove realsense_pachages_you_have
 cd ros2_ws/src
 git clone https://github.com/IntelRealSense/librealsense.git
 mkdir build && cd build
 cmake ../ -DFORCE_RSUSB_BACKEND=ON -DBUILD_PYTHON_BINDINGS:bool=true -DPYTHON_EXECUTABLE=/usr/bin/python3 -DCMAKE_BUILD_TYPE=release -DBUILD_EXAMPLES=true -DBUILD_GRAPHICAL_EXAMPLES=true -DBUILD_WITH_CUDA:bool=true