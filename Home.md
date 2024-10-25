Welcome to the perception_system wiki!

# Bitácora

## 01-07-2024

Hoy hemos empezado con el proyecto testeando el sensor LIDAR y la cámara que íbamos a emplear para el sistema. También he creado un launcher de ROS para lanzar la cámara con la IMU activada y el LIDAR correctamente, aunque falta crear ficheros de configuración para optimizar la configuración de los sensores. Además, he empezado con el diseño del soporte que vamos a usar para acoplar los sensores y el procesador correctamente.

- Sensores funcionando:

![Screenshot from 2024-07-01 14-05-27](https://github.com/AdrianCobo/perception_system/assets/98641977/9de68360-94ee-4675-b30b-a0400712f9c2)

- Diseño del soporte:

![Screenshot from 2024-07-02 11-31-32](https://github.com/AdrianCobo/perception_system/assets/98641977/3f65753d-c79c-4dbd-a624-3d9f304d4933)

## 02-07-2024

Hoy he estado trabajando con la Nvidia Jetson Nano (actualizándola y configurándola para que funcione correctamente con ROS2 Humble) para ver si podemos emplearla como procesador del sistema que estamos desarrollando. Intenté actualizar de Ubuntu 20 a 22 directamente y no funcionó. Mañana volveré a intentarlo siguiendo otros pasos. Tampoco parece funcionar intentar instalar Ubuntu Desktop desde un USB booteable directamente, ya que no lo reconoce. Hay que usar el SDK de Nvidia.

## 03-07-2024

Hoy he probado con otra Jetson para actualizar de ubuntu 20 a 22 siguiendo los pasos [aquí](https://stackdata.es/nvidia-jetson-xavier-agx-pasa-de-bionic-ubuntu-beaver-a-focal-fossa/) Indicados. Es verdad que el tutorial es para pasar de Ubuntu 18 a 20, pero he estado preguntando y parece buena idea probar los mismos pasos para intentar actualizar de 20 a 22. Igualmente, si esto no funcionase, el siguiente paso sería probar con el último SDK de Nvidia, que sí contiene Ubuntu 22, pero no está garantizado que sea compatible con este modelo exacto de Jetson. Y si no funcionase, pues ya no tendría idea de qué hacer.

También he tenido un problema a la hora de tratar de actualizar la Jetson: no me cargaba el internet por cable Ethernet. Lo he solucionado eliminando el perfil que había en Settings (Ubuntu) / Network / Wired (clic en la tuerca de configuración) / Eliminar perfil de conexión. Creo que estaba configurado mal o que estaba configurado para interactuar con un robot.

También tengo el problema de que no me deja ejecutar ni Firefox, ni Epiphany, ni Chromium, por lo que he tenido que seguir probando hasta darme por vencido en el uso de un navegador web. He estado investigando y suele pasar esto cuando actualizas de Ubuntu 20 a 22.

## 04-07-2024

Hoy he probado a instalar ROS Humble y ha funcionado. También he instalado otro navegador web llamado Falkon. Mañana tendría que ver si funcionan el láser y la cámara conectados a la Jetson. También he instalado los paquetes de la Realsense en la Jetson, aunque los del LIDAR me han dado errores a la hora de compilar. Mañana intentaré solucionarlos.

## 05-07-2024

Hoy he conseguido solucionar los errores al compilar los paquetes del LIDAR. Los problemas venían porque me encontraba el paquete roscpp (condición que había en el CMakeLists.txt del paquete rslidar_sdk) y me estaba compilando el paquete para ROS1 y ROS2. Para solucionar esto, como no entendía por qué me encontraba roscpp cuando solo tengo instalado ROS2 (creo que es un problema del SDK de la Jetson), simplemente he modificado el CMakeLists.txt para que ya no me lo compile para ROS1. En la siguiente imagen se pueden ver todas las líneas que he borrado del fichero.

![Screenshot from 2024-07-05 13-22-17](https://github.com/AdrianCobo/perception_system/assets/98641977/84949267-9308-4487-8f5d-879aa85ff718)

## 07-07-2024

Hoy he probado a lanzar los nodos del lidar en la Jetson con el lidar conectado y ha funcionado.También he probado a lanzar los nodos sin tener el lidar conectado y ha crasheado por lo que hay que tener cuidado.

Este ha sido el resultado:

![WhatsApp Image 2024-07-07 at 09 31 58](https://github.com/AdrianCobo/perception_system/assets/98641977/87782b89-2f7b-4e63-b9f4-c84ffac85d42)

También he hecho un [nodo](https://github.com/AdrianCobo/perception_system/blob/main/src/fps_calculator_node.cpp) para calcular los FPS de la cámara. Esto nos va a ser util para saber si la Jetson puede funcionar correctamente cuando se están usando el lidar y la cámara a la vez.

## 08-07-2024

Hoy he probado a lanzar al mismo tiempo la cámara con pointcloud e imagen a color como salida y el LIDAR, y he realizado un test de rendimiento para ver los FPS de la cámara de color mientras tenía todos los nodos ejecutándose en la Jetson. El resultado ha sido una obtención de entre 10 y 15 FPS. También tengo que tener en cuenta que el USB que usaba era 2.1, por lo que puede (seguramente) que esto afecte al rendimiento de la cámara. El próximo día haré el mismo test con otro cable.

En esta gráfica se representa en el eje vertical los FPS obtenidos y en el horizontal el número de iteración en el que esperaba hasta obtener 30 imágenes de la cámara y calcular el tiempo que he tardado en obtenerlas.

![Screenshot from 2024-07-08 12-48-19](https://github.com/AdrianCobo/perception_system/assets/98641977/a1d47785-8a46-4020-8539-7d79ea6682ab)

## 09-07-2024

Hoy he seguido probando con la cámara y me he dado cuenta de que no funciona correctamente, ya que las imágenes dejan de publicarse. Tendré que esperar para probar con una nueva. Mientras tanto, he decidido avanzar con el diseño del soporte que va a usar el sistema.

## 10-07-2024

Hoy he avanzado un poco con el diseño del soporte:

![update_wiki](https://github.com/AdrianCobo/perception_system/assets/98641977/6f7d108d-624e-4807-af40-594167718e09)

## 10-07-2024

Hoy he continuado con el diseño del soporte:

![Screenshot from 2024-07-11 11-37-44](https://github.com/AdrianCobo/perception_system/assets/98641977/b20535ac-58a6-43b8-9c6c-5d53a798b105)

![Screenshot from 2024-07-11 11-38-12](https://github.com/AdrianCobo/perception_system/assets/98641977/a6c75116-12d7-4a78-a31f-fbe75447565c)

Faltaría tener en cuenta la batería, comprobar dónde van los tornillos del lidar y si los cables se conectarían correctamente.

## 12-07-2024

Hoy he continuado con el diseño del soporte para los sensores:

![Screenshot from 2024-07-14 10-10-47](https://github.com/user-attachments/assets/dcacd76d-a880-4924-982b-cc4ec6121ccd)

## 17-07-2024

Hoy he continuado mejorando el soporte:

![Screenshot from 2024-07-17 11-29-28](https://github.com/user-attachments/assets/9b1927a7-0d7e-4df7-85d7-f0decc353c92)

## 27-08-2024

Hoy he medido los FPS de los nodos de la cámara para ver si el rendimiento baja cuando se ejecutan al mismo tiempo que el sensor LiDAR. Los resultados han sido:

- FPS de las imágenes a color funcionando la camara sola: 25 Hz.
- FPS de las imágenes a color funcionando con el LiDAR: 5 Hz.
- FPS  de las imágenes de profundidad funcionando con el LiDAR: 15 Hz.
- FPS del LiDAR funcionando con la cámara: 10 Hz.

*También nos hemos dado cuenta de que la Jetson no parece ser capaz de procesar el point cloud, IMU, imágenes a color e imagen de disparidad junto con la nube de puntos del LiDAR a la vez, lo que provoca que se detenga el point cloud generado por la cámara. Esto no es importante para este proyecto ya que la cámara genera dicha nube de puntos a partir de la imagen de color y de disparidad, y podemos crear nuestros propios nodos de ROS que realicen esta tarea.

##  

Hoy he impreso en 3D el modelo del soporte que diseñé los días anteriores usando FreeCAD. Todo parece acoplarse adecuadamente, excepto por la ubicación de los tornillos del LiDAR, que no parece tener las medidas correctas, y porque es algo complicado atornillar estos tornillos a la base debido al diseño. Para una versión siguiente, tengo que corregir estos fallos, pero de momento me sirve.

Resultado de la primera versión del soporte:
 
![SOPORTEV1 0 0](https://github.com/user-attachments/assets/bf25ac64-7388-4a85-9424-4546549fc4ff)

También he hecho el URDF del sistema de percepción:

![Screenshot from 2024-08-28 14-33-07](https://github.com/user-attachments/assets/e4698956-be0a-4728-aa15-e4c580c81812)

## 30-08-2024

Hoy he terminado de pulir el URDF y he testeado el rendimiento de los sensores conectados a mi ordenador, en lugar de a la Jetson, para evaluar si es mejor o peor.

Resultados obtenidos:

- FPS de las imágenes a color funcionando con el LiDAR: 30 Hz.
- FPS de las imágenes de profundidad con el LiDAR: 30 Hz.
- FPS del pointcloud publicado por la cámara funcionando con el LiDAR: 30 Hz.
- FPS del LiDAR funcionando con la cámara: 10 Hz.

Vemos cómo el rendimiento de la cámara es mucho mejor cuando está conectada a mi ordenador que a la Jetson, pudiendo incluso publicar pointclouds, cosa que no podía hacer cuando la cámara estaba conectada directamente a la Jetson.

Resultado del sistema de percepción tras haber terminado el URDF:

![Screenshot from 2024-08-30 13-48-15](https://github.com/user-attachments/assets/bd6b0d10-0912-4286-8289-8b6267be7bf2)

## 03-09-2024

Hoy he intentado publicar una transformada desde el frame odom obtenido por el paquete 'imu_filter_madgwick' a la base del robot. El problema es que la transformada que publica es solo para visualización y no usa la información de los sensores de la cámara para obtener la traslación, solo la rotación. Esto tiene sentido, ya que la IMU solo debe usarse para corregir la orientación del robot; la traslación enseguida divergiría debido al ruido. Es por ello que, si quiero obtener el movimiento traslacional del robot, necesito información de otros sensores que me den datos usando feedback, como encoders, la nube de puntos del LIDAR o la cámara (SLAM) o las imágenes de la cámara (VSLAM).

[RosAnswer](https://robotics.stackexchange.com/questions/96841/convert-imu-to-odom#:~:text=For%20the%20latter,%20you) sobre el tema y [respuesta](https://github.com/CCNYRoboticsLab/imu_tools/issues/194) dada por los desarroladores del paquete ImuTools:
As for the former, it is a state estimation problem. You can use standard AHRS algorithms like Mahony/Madgwick filters ([link](https://x-io.co.uk/open-source-imu-and-ahrs-algorithms/)) to convert the sensor readings to estimate the orientation (quaternion). Note, IMU (accelerometer) readings alone will not suffice to estimate the position info accurately, you would need some kind of external feedback like encoders, images (for VIO) etc. But naively, you can integrate the (accelerometer readings - bias) to compute the velocity and position, but these values will drift very quickly no matter what.

También he probado a usar la power bank proporcionada por la universidad para alimentar la jetson y fundiona correctamente ya que la salida de alimentación de esta es de 20v y la salida del cargador de la jetson es de 19V y puede usar un voltaje de entre 9 y 20 voltios para que funcione. El resultado de la prueba ha sido exitoso funcionando incluso los nodos de la camara (los de las imagenes de color y profundidad) de forma correcta. Para conectar la bateria a la jetosn necesito un adaptador de dc a 5.5x2.5mm

También tengo que ser capaz de alimentar con la batería el lidar, para ello necesito un convertidor de usb a dc 5.5x2.1

Finalmente, he probado a lanzar todo en la Jetson con el launcher y el URDF actualizados, y todo parece funcionar correctamente, aunque persisten los problemas de la cámara:

- No se genera la pointcloud de la cámara.
- La imagen de color tiene un FPS muy bajo o se congela.

Aunque no todo va mal, ya que la IMU, la imagen de profundidad y el LIDAR parecen funcionar correctamente con la Jetson, y eso es todo lo que necesitamos por el momento.

09-09-2024 (Instalando Jetpack)

Hoy he probado a usar la batería portátil para alimentar todo el sistema de percepción, y funciona. Para solucionar el problema de la cámara, hemos decidido probar Ubuntu 20 en lugar de 22, con los drivers de NVIDIA, por si fuera un problema de controladores. Para ello, y aunque me ha llevado tiempo, he encontrado la forma de instalar correctamente JetPack en la Jetson. Los pasos a seguir están abajo.

Instalar JetPack en Jetson AGX Xavier:
1) Ve a la [página para instalar](https://developer.nvidia.com/sdk-manager) el SDK y [revisa esta](https://developer.nvidia.com/sdk-manager) por si acaso.
2) Descarga el docker disponible para el ubuntu más bajo (no el que tu tengas en tu pc host)
3) Ejectuta antes de instalar el docker:
```shell
sudo apt install qemu-user-static binfmt-support
sudo update-binfmts --enable
sudo killall adb
```
4) instala el docker:
```shell
docker load -i ./sdkmanager-[version].[build#]-[base_OS]_docker.tar.gz (último argumento = archivo_descargado)
docker tag sdkmanager:[version].[build#] sdkmanager:latest
```
Ejemplo real:
```shell
sudo docker load -i ./sdkmanager-2.1.0.11698-Ubuntu_20.04_docker.tar.gz
sudo docker tag sdkmanager:2.1.0.11698-Ubuntu_20.04 sdkmanager:latest
```
5) Instala Jetpack en la Jetson (modifica solo los argumentos --version (Jetpack version) o --targer (jetson model))
```shell
sudo docker run -it --privileged -v /dev/bus/usb:/dev/bus/usb/ -v /dev:/dev -v /media/$USER:/media/nvidia:slave --name JetPack_NX_Devkit72 --network host sdkmanager --cli --action install --login-type devzone --product Jetson --target-os Linux --version 5.1.4 --host --target JETSON_AGX_XAVIER_TARGETS --flash --license accept --stay-logged-in true  --collect-usage-data enable --exit-on-finish
```
6) Pon la Jetson en modo recovery para flashear e instalar todo. Haz esto antes de que termine de descargarse todo en el paso anterior: Conecta el USB a tu ordenador y el USB-C a la Jetson, pero no el que está debajo de la entrada de alimentación DC, sino el tipo C que está junto a los botones. Después, presiona el botón central durante 5 segundos y, sin soltarlo, presiona el botón de encendido.

Truco: puedes usar el SDK Manager de NVIDIA para verificar que tu ordenador detecta correctamente la Jetson (el SDK Manager no sirve si estás usando una versión de Ubuntu distinta de la que deseas usar en la Jetson).
7) Limpia toda la guarrería que te han dejado los dockers:
```shell
sudo docker container ls -a
sudo docker container rm [container] (pej: 0c367eb634d1)
```

## 10-09-2024
Hoy he probado a ejecutar el sistema de percepción en otra Jetson, pero esta vez con Ubuntu 20.04, ROS-Foxy y los drivers instalados de JetPack de NVIDIA, para ver si los nodos de la imagen a color y el pointcloud dejaban de fallar con los drivers correctamente instalados. Sin embargo, no ha sido el caso.

Al parecer, esto es un problema conocido tanto por Intel RealSense como por NVIDIA. Además, los JetPacks con Ubuntu 20.04 también presentan problemas al iniciar sesión en el sistema, ya que la mayoría de las veces no es posible hacerlo; simplemente aparece un aviso de error.

- Jetson y Realsense [Github Isssue](https://github.com/IntelRealSense/realsense-ros/issues/2396):
- Jetpack no arranca flag problem ubuntu 20.04 [caso 1](https://forums.developer.nvidia.com/t/warning-test-key-is-used/261245)
- Jetpack no arranca flag problem ubuntu 20.04 [caso 2](https://forums.developer.nvidia.com/t/test-key-is-used-can-be-removed/225666)
- Jetpack no arranca flag problem ubuntu 20.04 [caso 3](https://forums.developer.nvidia.com/t/jetson-agx-orin-shows-test-key-warning-when-booting/228466/29)

Mañana continuaré probando a ver si puedo mejorar el funcionamiento de la cámara, y también intentaré construir un mapa 3D con el sistema de percepción usando el paquete de [lidarslam_ros2](https://github.com/rsasaki0109/lidarslam_ros2)

## 11-09-2024

Hoy he probado a construir un mapa 3D usando mi sistema de percepción y el paquete de [lidarslam_ros2](https://github.com/rsasaki0109/lidarslam_ros2) y ha funcionado:

![Screenshot from 2024-09-11 10-48-35](https://github.com/user-attachments/assets/652f9e3e-ba2c-489a-92c1-6361f4bc2da6)

También he intentado mejorar el problema de rendimiento que tengo con la cámara, pero por el momento no he tenido éxito. Finalmente, continué con el diseño 3D de mi sistema de percepción, de manera que el compartimento recoja la batería portátil que vamos a emplear para el proyecto y todos los cables necesarios para su correcto funcionamiento.

![Screenshot from 2024-09-12 11-21-00](https://github.com/user-attachments/assets/69178d02-1a99-4c9b-a6a6-1e700b1dac33)
![Screenshot from 2024-09-12 11-21-51](https://github.com/user-attachments/assets/165bdb5d-aa91-4579-a28d-75637876daa5)

## 12-09-2024

Hoy he continuado con el diseño del nuevo compartimento para el sistema de percepción, que será empleado para guardar la batería portátil y los cables del sistema. Para ello, añadí unas ranuras para facilitar la ventilación en la Jetson y diseñé unas agarraderas para que el usuario pueda manejar el sistema de percepción con mayor facilidad cuando desee mapear distintos entornos.

![Screenshot from 2024-09-12 11-49-09](https://github.com/user-attachments/assets/e5f76794-f656-4ff1-b6dd-4deb2837114d)
![Screenshot from 2024-09-12 11-49-25](https://github.com/user-attachments/assets/af76b145-3831-4808-9a17-a6cbf2cfd38a)
![Screenshot from 2024-09-12 11-49-42](https://github.com/user-attachments/assets/0a454e55-ac49-4e03-9ade-057ab3efb0d9)

## 13-09-2024

Hoy he terminado de imprimir las agarraderas y el compartimento para la batería portátil y los cables. El resultado ha sido óptimo, y el diseño es capaz de almacenar todos los cables y soportar el peso del sistema, sujetándolo solo por las agarraderas, las cuales son bastante cómodas. Solo falta terminar el diseño de la parte superior que asegura la Jetson, la cámara y el LIDAR, y el diseño estaría listo. Esa será la tarea de hoy. Dejo un par de enlaces a videos que podrían ser de interés, así como el resultado del diseño.

- [Impresión 3D de la Caja](https://drive.google.com/file/d/1hx_OeEtcdHTVOvXs2r1qqwKHjAaJEpiT/view?usp=sharing)
- [Impresión 3D de los soportes](https://drive.google.com/file/d/1BuMdVAgIKpnu0-b6P5RJd47K78O9UiWA/view?usp=sharing)

Resultado:

![WhatsApp Image 2024-09-13 at 10 43 19 (1)](https://github.com/user-attachments/assets/1cf75e04-3e88-44a2-bb80-24e9152845d3)

![WhatsApp Image 2024-09-13 at 10 43 19](https://github.com/user-attachments/assets/896c9f8c-306a-4790-8280-ecac9ec50bcb)

## 14-09-2024

Hoy he terminado el diseño de la parte superior del sistema de percepción, corrigiendo la ubicación de los tornillos del LIDAR, que presentaban un ligero error, y aumentando la altura de los soportes donde irá apoyado el LIDAR para facilitar al usuario el atornillado correcto. Este es el resultado:

![Screenshot from 2024-09-14 11-31-13](https://github.com/user-attachments/assets/ead71f00-c41f-4928-b6d3-d2e03b647ea4)

![Screenshot from 2024-09-13 11-08-30](https://github.com/user-attachments/assets/e499bdbd-0c32-4d33-954a-63e11cda2467)

![Screenshot from 2024-09-13 11-08-48](https://github.com/user-attachments/assets/20811e37-79c1-41aa-8dba-968456a43e22)

También he terminado el URDF del sistema de percepción:

![Screenshot from 2024-09-13 19-26-51](https://github.com/user-attachments/assets/9fcc0558-d1cd-4034-8ce7-4172d8160620)

![Screenshot from 2024-09-13 19-26-35](https://github.com/user-attachments/assets/1d5c26db-e56d-41dd-8bcd-1ecc6fa6747b)

## 15-09-2024

Hoy he simplificado los modelos 3D, ya que tardaban mucho en cargar en RVIZ2 debido al gran tamaño de los modelos. Para ello, he creado copias de los modelos que tenía, pero usando solo formas geométricas simples, obteniendo como resultado:

DAE de la base donde se apoya el LIDAR: 70.3 MB -> 174.2 kB
DAE de la base donde se apoya la Jetson y la cámara: 84.2 MB -> 174.3 kB
DAE del compartimento de los cables y de las agarraderas: 805.3 MB -> 46.3 kB 

También he mejorado un poco el URDF ajustando los links y creo que podría simplificar más los modelos 3D, pero no lo considero necesario.

## 16-09-2024

Hoy he terminado de montar el sistema de percepción con las últimas piezas que me faltaban por imprimir (las de la parte superior), y este es el resultado:

![WhatsApp Image 2024-09-17 at 13 29 25](https://github.com/user-attachments/assets/5862f907-e5a1-46cb-a1fd-c758c52a8618)
![WhatsApp Image 2024-09-17 at 13 29 26](https://github.com/user-attachments/assets/600956c6-30e2-460a-aea8-40e1ef80f9a1)

Finalmente, intenté actualizar los drivers de Nvidia para compilar desde fuentes las librerías de la cámara, habilitando el uso de la GPU de la Jetson, para ver si así por fin funcionaba el pointcloud. Sin embargo, el sistema operativo se estropeó, por lo que tuve que volver a instalar Ubuntu 22 y ROS2 Humble en la Jetson.

## 17-09-2024 

Hoy he terminado de configurar el sistema operativo tras el problema de ayer, y he probado, en lugar de actualizar los drivers, a borrarlos y reinstalarlos, por si acaso se tratara de algún problema de compatibilidad o de paquetes dañados que provocaron el fallo en el sistema. Sin embargo, tras haber completado la actualización, el sistema operativo volvió a estropearse. Por el momento, no voy a volver a actualizar los drivers y continuaré con el sistema sin el pointcloud, ya que no es algo necesario para su correcto funcionamiento.

Ahora toca volver a instalar Ubuntu 22 y ROS2...

## 18-09-2024

Hoy he terminado de instalar y configurar la Jetson y los paquetes de ROS para poder realizar las primeras pruebas de construcción de mapas 3D, ¡y el resultado ha sido exitoso!

[![Resultado del Experimento](https://moresales.ca/wp-content/uploads/2022/06/Click-Me-2.png)](https://drive.google.com/file/d/1VGTcvLKiD8vrUgkvgi9_q75DOobXr2hW/view?usp=sharing)

En este primer experimento, solo utilizo la nube de puntos del LiDAR (sin la IMU, aunque también estaba activada) para generar el mapa.
Al mismo tiempo que realizaba el experimento, guardé los mensajes de ROS de los sensores usando rosbag, tanto del LiDAR como de la IMU, para poder replicar el experimento en cualquier momento sin tener que usar el sistema de percepción.

Los siguientes experimentos a realizar serán comparar la precisión del mapa usando solo el LiDAR frente a usar también la IMU, y observar qué sucede al utilizar el sistema de percepción para mapear entornos que no sean exclusivamente un edificio de una sola planta.
 
## 23-09-2024

Hoy he vuelto a intentar actualizar los drivers manualmente para ver si mejoraba el comportamiento de la cámara. Esta vez probé la versión de drivers de CUDA 11.8 y terminé dañando el sistema operativo nuevamente. Hemos decidido probar a usar una NUC para ver si el rendimiento es mejor, ya que no estamos utilizando la gráfica de la Jetson, que era para lo que la queríamos, debido a estos problemas de compatibilidad. Esa será la tarea de mañana.

## 24-09-2024
Hoy he instalado Ubuntu 22 en la NUC para ver si, por fin, se solucionaban los problemas con la cámara (que no mostraba imagen a color y nube de puntos al mismo tiempo). Finalmente, ha funcionado correctamente, así que nos vamos a quedar con la NUC y descartaremos la Jetson. También he actualizado los launchers.

Resultado final:

![Screenshot from 2024-09-24 12-40-28](https://github.com/user-attachments/assets/4b07d971-e86d-4f48-82ba-9b1ccb7ae04b)

Finalmente, he aprovechado el tiempo mientras se cargaba la batería portátil para actualizar el modelo 3D del compartimento que va a guardar los cables del sistema de percepción y la NUC. Solo falta ajustar la altura de los soportes laterales y su posición, así como reducir el tamaño de la caja, ya que la NUC es más pequeña que la Jetson. También he añadido unas rejillas en la parte posterior para poder revisar fácilmente el nivel de la batería portátil, además de desconectar y conectar los cables del sistema sin problemas.

Resultado:

![Screenshot from 2024-09-24 15-38-33](https://github.com/user-attachments/assets/cddb844e-377f-4a42-8164-16211c39795d)

![Screenshot from 2024-09-24 15-38-47](https://github.com/user-attachments/assets/bf7a363e-3138-4caa-b294-f51c81aebe67)

Y también hemos probado a usar Ubuntu 24 con ros Jazzy y también ha funcionado correctamente aunque he tenido que configurar las reglas udev ya que no detectaba bien el usb de la cámara.

Resultado:

![Screenshot from 2024-09-24 15-51-20](https://github.com/user-attachments/assets/756d2fc9-0cc8-4437-96cc-35f96e12da4e)

## 26-09-2024

Hoy he grabado los últimos rosbags usando la NUC para el mapa del laboratorio y la Jetson para el mapa de la primera planta, ya que la NUC dejó de funcionar por motivos desconocidos (no daba salida HDMI). También descubrimos que el paquete lidarslam_ros no tiene soporte en ROS2 Jazzy, por lo que decidimos utilizar el paquete de MOLA, el cual nos arrojó resultados más precisos y mejores, siendo capaz de distinguir entre distintas plantas en el mapa.

## 26-09-2024
Se hicieron los experimentos de construccion de mapa de la zona exterior al laboratorio 3 y de la planta 1 del laboratorio 3 y aulario 3 con el sistema de percepción en el tiago. También se probó la ultima versión del chasis del sistema de percepción.
