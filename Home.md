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

Hoy he probado a lanzar a la vez la camara con pointcloud e imagen a color como salida y el lidar a la vez y he realizado un test de rendimiento para ver los fps de la camara de color mientras tenia todos los nodos ejecutandose en la Jetson. El resultado ha sido de una obtencion de entre 10 y 15 FPS. También tengo que tener en cuenta que el usb que usaba era 2.1 por lo que puede/seguramente que esto afecte al rendimiento de la cámara. El proximo día haré el mismo test con otro cable. 

En esta grafica se representa en el eje vertical los fps obtenidos y en el horizontal el numero de iteracion en el que esperaba hasta obtener 30 imagenes de la camara y calcular el tiempo que he tardado en obtenerlos.

![Screenshot from 2024-07-08 12-48-19](https://github.com/AdrianCobo/perception_system/assets/98641977/a1d47785-8a46-4020-8539-7d79ea6682ab)
