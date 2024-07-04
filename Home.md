Welcome to the perception_system wiki!

# Bitácora

## 01-07-2024

Hoy hemos empezado con el proyecto testeando el sensor lidar y la camara que ibamos a emplear para el sistema, tambien he creado un launcher de ros para lanzar la camara con la imu activada y el lidar correctamente aunque falta crear ficheros de configuracion para optimizar la configuracion de los sensores. También he empezado con el diseño del soporte que vamos a usar para acoplar los sensores y el procesador correctamente.

- Sensores funcionando:

![Screenshot from 2024-07-01 14-05-27](https://github.com/AdrianCobo/perception_system/assets/98641977/9de68360-94ee-4675-b30b-a0400712f9c2)

- Diseño del soporte:

![Screenshot from 2024-07-02 11-31-32](https://github.com/AdrianCobo/perception_system/assets/98641977/3f65753d-c79c-4dbd-a624-3d9f304d4933)

## 02-07-2024

Hoy he estado trabajando con la nvidia Jetson nano (actualizandola y configurandola para que funcione correctamente con ros2-humble) y ver si podemos emplearlo como procesador del sistema que estamos desarrollando. Intente actualizar de ubuntu 20 a 22 directamente y no funcionó. Mañana volvere a intentar siguiendo otros pasos. Tampoco parece funcionar intentar instalar ubuntu-desktop desde un usb booteable directamente ya que no lo reconoce. Hay que usar el SDK de Nvidia.

## 03-07-2024

Hoy he probado con otra Jetson para actualizar de ubuntu 20 a 22 siguiendo los pasos [aqui](https://stackdata.es/nvidia-jetson-xavier-agx-pasa-de-bionic-ubuntu-beaver-a-focal-fossa/) indicados. Si que es verdad que el tutorial es para pasar de 18 a 20 pero he estado preguntando y parece buena idea probar los mismos pasos para intentar de 20 a 22. Igualmente si esto no funcionase el siguiente paso seria probar con el ultimo sdk de Nvidia que si que contiene ubuntu 22 pero no esta garantizado que sea compatible con este modelo exacto de Jetson y si no funcionase pues ya ni idea. 

También he tenido un problema a la hora de tratar de actualizar la Jetson y es que no me cargaba el internet por cable ethernet. Lo he solucionando eliminando el perfil que habia en settings(ubuntu)/network/wired(click en la tuerca de configuracion)/eliminarperfildeconexion.
Creo que estaba configurado mal o que estaba configurado para interacutar con un robot.

Tambien tengo el problema de que no me deja ejecutar ni firefox ni epiphany ni chromium por lo que he tenido que seguir probando hasta darme por bencido para usar un webrowser. He estado investigando y suele pasar esto cuando actualizas de ubuntu 20 a 22.

## 04-07-2024

Hoy he probado a instalar Ros Humble y ha funcionado. Tambien he instaldo otro webroser llamado Falkon. Mañana tendria que ver si funciona el laser y la camara conectados a la Jetson. Tambien he instalado los paquetes de la realsense en la Jetson.