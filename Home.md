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