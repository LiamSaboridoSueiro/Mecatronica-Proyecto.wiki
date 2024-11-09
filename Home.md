En esta página de la Wiki estaremos escribiendo el progreso de nuestro proyecto!

# Índice del Proyecto de Robot Kantam

1. [Introducción](#introducción)
2. [Primeros pasos](#primeros-pasos)
3. [Consiguiendo los componentes](#consiguiendo-los-componentes)
4. [Preparando el entorno de desarrollo](#preparando-el-entorno-de-desarrollo)
5. [Probando componentes](#probando-componentes)
6. [Control del robot](#control-del-robot)
7. [Investigación sobre ruedas](#investigación-sobre-ruedas)
7. [Servos para control del robot](#servos-para-control-del-robot)
8. [Avances con el modelado 3D](#avances-con-el-modelado-3d)
9. [Ideas sobre las ruedas](#ideas-sobre-las-ruedas)
10. [Avances sobre modelado 3D](#avances-sobre-modelado-3d)

# Introducción

Nuestra idea es recrear el robot Kantam de la serie de Shin Chan, aquí dejamos un ejemplo

<p align="center">
    <img src="https://github.com/user-attachments/assets/7bf0731e-1f0b-4644-b036-f476386f6a01" alt="Boceto" width="800">
</p>

Queremos que nuestro robot dispare sus puños, pueda desplazarse y se le iluminen los ojos, probablemente añadamos más cosas, pero de momento esta es la idea principal.

Encontramos el [modelo 3d](https://www.thingiverse.com/thing:4394364) que adaptaremos para poder meterle todos los componentes que creamos necesarios.

# Primeros pasos

Queríamos pensar el mecanismo para poder expulsar los puños y mover el robot, teniendo en cuenta el espacio con el que contamos dentro del robot. Se crearon unos bocetos pensando en lo factible hacerlo. Tomamos como referencia las pistolas de ventosas.

<p align="center">
    <img src="https://github.com/user-attachments/assets/9d7d454e-19ca-42f0-b50d-80947207843d" alt="Boceto" width="400">
</p>

También quisimos ver [videos de referencia](https://www.youtube.com/watch?v=ZgezG_WKf_0) y hasta se ha llegado a comprar una para estudiar el mecanismo más de cerca:

<div style="display: flex; justify-content: center; gap: 10px;">
    <img src="https://github.com/user-attachments/assets/c4e001f2-ffd6-474a-a2b2-5857b53859d7" alt="Imagen 1" width="450">
    <img src="https://github.com/user-attachments/assets/a0f29740-05d9-4ab2-8317-509d41ea4eba" alt="Imagen 2" width="450">
</div>

Con estas cosas miradas llegamos a una idea final que será la que probemos próximamente:

<div style="display: flex; justify-content: center; gap: 10px;">
    <img src="https://github.com/user-attachments/assets/2156acd7-03e2-45ad-a68d-be6859bdf76b" alt="Imagen 1" width="400">
    <img src="https://github.com/user-attachments/assets/b321b277-1ffb-4e3d-b20c-eccf355a4802" alt="Imagen 2" width="400">
</div>

# Consiguiendo los componentes

Para poder tener todos los materiales para nuestra idea, hemos bajado al laboratorio a por dos kits de arduino plus, battery shields y por amazon se han pedido unas esp32. También contamos con más componentes cada uno. En cuanto tengamos todos los materiales iremos probando el funcionamiento de todo.

<p align="center">
    <img src="https://github.com/user-attachments/assets/38f62a53-42a2-4430-b214-ca35336158fd" alt="Boceto" width="500">
</p>

<p align="center">
    <img src="https://github.com/user-attachments/assets/5a52d069-71f4-463c-b408-916bef6d7459" alt="Boceto" width="500">
</p>

# Preparando el entorno de desarrollo

Estuvimos investigando en distintos páginas y vídeos para averiguar si era posible programar la esp32 desde Visual Studio Code, encontramos que la extensión [PlataformIO IDE](https://docs.platformio.org/en/latest/integration/ide/vscode.html?utm_source=vscode&utm_medium=walkthrough&utm_campaign=get-started) nos dejaba hacer esto. Se nos complicó un poquito (unos más que a otros) la instalación del mismo porque tiene muchas dependencias. Algunos enlaces que hemos consultado y que pueden resultar de utilidad son:

1. [Getting Started with ESP32 - Step-By-Step Tutorial](https://www.youtube.com/watch?v=tc3Qnf79Ny8&t=457s)
2. [Standard Toolchain Setup for Linux and macOS](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/linux-macos-setup.html#standard-toolchain-setup-for-linux-and-macos)
3. [Adding User to dialout or uucp on Linux](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/establish-serial-connection.html#adding-user-to-dialout-or-uucp-on-linux)
4. [Install Python Interpreter](https://docs.platformio.org/en/latest/faq/install-python.html#install-python-interpreter)
5. [Programming an ESP32 using VS Code](https://www.reddit.com/r/esp32/comments/1arkw26/programming_an_esp32_using_vs_code/)
6. [PlatformIO IDE for VSCode](https://docs.platformio.org/en/latest/integration/ide/vscode.html?utm_source=vscode&utm_medium=walkthrough&utm_campaign=get-started)
7. [platform-espressif32](https://github.com/platformio/platform-espressif32)

También nos ayudó reiniciar Visual Studio.

Hemos usado [este código de prueba](https://github.com/LiamSaboridoSueiro/Mecatronica-Proyecto/tree/main/Test_code_esp32/Esp32-Hello-World), que está subido al repo, para comprobar su funcionamiento.

# Probando componentes

Estos días hemos estado investigando cómo poner en funcionamiento los servos y el motor (que nos vienen en un kit de arduino que nos dieron en el laboratorio) para comprobar la compatibilidad de los componentes. A parte de esto queríamos ver cuál era el mínimo número de elementos necesarios para que funcionara el robot sin tener que ocupar mucho espacio.

Aquí tenemos el circuito que hemos usado para un motor:

<p align="center">
    <img src="https://github.com/user-attachments/assets/9640abe4-b203-43eb-b641-7b7c71706144" alt="Boceto" width="800">
</p>

Más adelante subiremos videos de las pruebas que estuvimos haciendo.

Como apunte extra las librerías necesarias para el funcionamiento de estos componentes usando PlataformIO IDE se descargan a través de la propia extensión

# Control del robot

Estuvimos pensando en cómo controlar el robot porque hay varias opciones para hacerlo. Barajamos entre una aplicación móvil (bluetooth o wifi) o manejarlo con un mando bluetooth. Buscando código por internet se nos hizo más fácil controlarlo con un mando porque podemos añadir más funcionalidades de manera intuitiva, a parte de que quedaría más como un robot de juguete.

Para conectar el mando de PS4 (o cualquiera de los que acepte la librería que uses) a la ESP32 mediante Bluetooth, usamos la librería [BluePad32](https://github.com/ricardoquesada/bluepad32).

Pasos para realizar la configuración

1. **Instalación de librerías y configuración**:
    - Instalar los gestores de placas para **ESP32** y **BluePad32** en el **Arduino IDE**.
    - Agregar las URLs en las preferencias del IDE para tener acceso a estas librerías.
    - Instalar las placas: **ESP32 de Expressive Systems** y **BluePad32**.

2. **Elegir la placa**:
    - Seleccionar la placa correcta desde el menú de la ESP32, como la **DOIT ESP32 Devkit V1**.

3. **Subir el código de ejemplo**:
    - Utilizar un sketch de ejemplo de **BluePad32** para conectar el controlador.
    - El código tiene tres secciones clave:
        - **dump gamepad**: Muestra en el monitor serie los botones del controlador y sus valores.
        - **process gamepad**: Aquí es donde se puede agregar el código para activar componentes, como motores o LEDs.
        - **setup**: Definir los pines del ESP32 y conectar elementos como servos o LEDs.

4. **Probar y mapear los botones**:
    - Conectar el controlador y abrir el monitor serie para ver los valores que se generan al presionar los botones.
    - Anotar los valores específicos de los botones, joysticks, etc., para asignarlos a las funciones de tu proyecto.

5. **Control de componentes**:
    - Asignar cada botón o joystick del controlador a una acción en el ESP32, como encender un LED o mover un servo.
    - Hacer pruebas para verificar que el controlador y la ESP32 interactúan correctamente.

Nos costó un poco poder controlar los dos motores a la vez porque el cableado es mucho y te puedes perder fácilmente. Después de rehacerlo 5 veces, por lo menos, conseguimos que fueran los dos motores a la vez. Lo hicimos con el controlador L2930D porque era el controlador más pequeño del que disponíamos (tenemos que ahorrar todo el espacio que podamos).

Al final estuvimos unos cuantos días entre motores y mando, pero consiguimos que funionase. Aquí dejamos su funcioanmiento:

https://github.com/user-attachments/assets/70397a37-ff6c-4f93-afae-401b5983fd17

Le añadimos una pila de 9v para que tuviera más potencia el circuito, aunque todavía tenemos que ver cómo vamos a gestionar las baterías dentro del robot. Queremos que se parezca lo máximo posible a la serie, pero que funcione bien y entre todo. Esta es la disposición de las baterías en la serie:

<p align="center">
    <img src="https://github.com/user-attachments/assets/88a39aa0-2c75-4b72-8473-7becf2b2cd09" alt="shinchan_kantam_pila1" width="800">
</p>

<p align="center">
    <img src="https://github.com/user-attachments/assets/00deb407-57b5-4b34-b04e-56c68830f632" alt="shinchan_kantam_pila2" width="800">
</p>

# Investigación sobre ruedas

Los últimos días estuvimos mirando cómo incorporaríamos las ruedas al robot Kantam, ya que tenemos un espacio reducido. Siempre tuvimos en mente que fueran unas rudas de oruga (tipo tanque) que son las más estables siendo ruedas pequeñas. No sabíamos si queríamos impirmir también la base de las ruedas o comprar la goma, estuvimos mirando estos diseños en thingverse:
* [PrintBot Rhino de bq](https://www.thingiverse.com/thing:288663)
* [MR6 - Mini Prototyping Tank Robot de timmiclark](https://www.thingiverse.com/thing:2753227) este fue el primero que vimos con cadenas impresas
* [Rover platform de nahueltaibo](https://www.thingiverse.com/thing:2527319) con solo dos ejes con lado y con cadenas para imprimir
* [Modular Rover Tracks de nahueltaibo](https://www.thingiverse.com/thing:2804287) con un solo motor

Nos quedan estas cosas por hacer:
* adaptar diseño 3d a nuestro robot
* empezar a modificar diseño 3d
* buscar piezas
* comprar piezas
* comprobar voltaje para esp, motores y servos

# Servos para control del robot

La última vez que estuvimos haciendo el sistema de movimiento del robot solo añadimos los motores con control del mando, pero ahora hemos probado los servos.

Nuestra idea con los servos era que sirvieran para el sistema de gatillo del brazo, por lo que solo necesitamos que se mueva un cacho por un botón.

Adjuntataré videos próximamente que se nos olvidó grabarlo.

# Avances con el modelado 3D

Como queríamos empezar a imrpirmir y comprobar los tamaños, cómo encajarían las cosas, etc. Nos metimos de lleno a modificarlo los modelados. Intentamos pasar los modelos a FreeCAD, pero se nos hizo más dificil trabajar con ellos en blender, que al haber tenido una asinatura entera con blender estábamos más familiarizados.

El primer paso fue vaciarlos, que también fue una pelea para hacerlo con la forma del modelo. Al final pudimos vaciar exitósamente todas las piezas. Todavía estamos trabajando en cómo implimentar el mecanismo del gatillo disparador para el puño, tenemos que imprimir y hacer pruebas a ver qué funciona.

Con las piernas igual, tenemos varias ideas ya que queremos mantenernos lo más fiel posible al modelo original, teniendo en cuanta que tiene que ser mucho más grande porque no podemos hacer piezas a medida.

# Ideas sobre las ruedas

Una de las ideas consiste en incorporar dos orugas en cada pierna, posicionadas debajo del zapato sobre una plataforma que tenga una superficie ligeramente mayor que la del zapato. Esto ayudará a mantener el equilibrio y mejorar la estabilidad, compensando el centro de gravedad.

Aquí se muestra un primer boceto del diseño del zapato con la oruga debajo:

<p align="center">
    <img src="https://github.com/user-attachments/assets/2fb8124d-4d48-4a20-a518-8074b2d0a276" alt="foto1" width="500">
</p>

Para simplificar el sistema y reducir el número de componentes, planeamos usar un solo motor por pierna. La transmisión de movimiento se logra mediante un eje compartido entre las orugas de cada lado, lo cual permite que ambas se muevan en sincronía sin necesidad de motores adicionales.

A continuación, un esquema de la disposición de las orugas y el motor:

<p align="center">
    <img src="https://github.com/user-attachments/assets/4e299e62-0bee-4126-8cc8-251f5d378536" alt="foto2" width="500">
</p>

Otra idea es usar el zapato como cubierta, aunque quede más grande el pie, pero que no se vea el sistema de dentro.

# Avances sobre modelado 3D

Links de consulta de modelados 3d:
https://grabcad.com/library/esp32-38pin-development-board-wifi-bluetooth-ultra-low-power-consumption-dual-core-1
https://grabcad.com/library/protoboard-400-pts-1

Para el mecanismo del brazo usar el mecanismo de boli de click:
https://www.cgtrader.com/3d-print-models/hobby-diy/mechanical-parts/click-pen-mechanism-10-mm-diameter
https://www.printables.com/model/71100-mechanical-switch-fidget-click?lang=en
https://www.printables.com/model/695673-ballpoint-pens-click-mechanism-latch-mechanism-v3?lang=en
https://www.youtube.com/watch?app=desktop&v=VA7UGVCpcFk&ab_channel=Coffreedom
https://www.youtube.com/watch?v=4wRKmcWXEkw&ab_channel=Slant3D
https://www.thingiverse.com/thing:4737545/files
https://www.thingiverse.com/thing:2815343/files
https://cults3d.com/en/3d-model/tool/latching-lock-for-micro-servo-sg90-9g
https://www.printables.com/model/273742-push-latch-mechanism
https://www.printables.com/model/567323-push-push-latch-actuator-aka-strike?lang=en
https://cults3d.com/es/modelo-3d/herramientas/payload-release-system?srsltid=AfmBOorPBW1EGLwreJojFDi3BMSgk-mSJnxIo5zzoF-84ucnOPiiYChf
https://cults3d.com/es/modelo-3d/variado/ratchet-and-pawl-compliant-mechanism