# Cómo crear un contenedor de archivos cifrados con Veracrypt
 
## 📄Índice
* [Instalación](#1-instalación)
* [Tipos de cifrado](#2-tipos-de-cifrado)
* [Pasos a seguir](#3-pasos-a-seguir)

---

# 1. Instalación  💾

*VeraCrypt* es una aplicación informática gratuita, que sirve para realizar cifrado de disco, empleando para ello diferentes algoritmos de cifrado como: AES, Serpent y Twofish, o una combinación de los mismos.
 * ### ¿Dónde descargar?
    - [Windows](https://github.com/veracrypt/VeraCrypt/releases/download/VeraCrypt_1.26.30/VeraCrypt.Setup.1.26.30.exe)
    - [MacOS](https://github.com/veracrypt/VeraCrypt/releases/download/VeraCrypt_1.26.30/VeraCrypt_1.26.30.dmg)
    - [Linux](https://github.com/veracrypt/VeraCrypt/releases/download/VeraCrypt_1.26.30/VeraCrypt-1.26.30-x86_64.AppImage)

La instalación es muy sencilla, tan sólo debemos ejecutar el archivo y seguir el proceso predeterminado del programa. 

> *Si eres usuario de Windows y tienes dudas de si tu sistema de 32 o 64 bits, puedes utilizar el siguiente comando en el cmd: **systeminfo***

*Ejemplo:*

![Imagen](Cap.png)

# 2. Tipos de cifrado 💻

A la hora de iniciar la aplicación una vez instalada le daremos a ***"Crear volumen"***:

![Imagen](Cap2.png)

> Como se puede observar, disponemos de 3 opciones:

1. **Crear un contenedor de archivos cifrado**: Genera un archivo individual dentro de tu disco que actúa como un disco virtual seguro.

2. **Cifrar una partición o unidad que no sea del sistema**: Cifra por completo memorias USB, discos duros externos o particiones secundarias.

3. **Cifrar la partición o unidad del sistema**: Cifra la unidad donde está instalado el sistema operativo para proteger todo el equipo.



| Tipo de Cifrado | Descripción| ¿Para qué casos es bueno? |
| ----------|---------| ---------- |
| Contenedor de archivos cifrado |  Crea un único archivo dentro de tu disco que funciona como un disco virtual protegido por contraseña. | Crear una "*caja fuerte*" digital sin necesidad de formatear particiones ni modificar tu disco. Además, puedes transportar archivos confidenciales de forma segura en un USB o en la nube.|
| Cifrar partición o unidad que no sea del sistema |  Cifra por completo un disco duro externo, una memoria USB o una partición secundaria de tu equipo.   | Proteger discos internos, externos o pendrives por si los pierdes o te los roban. |
| Cifrar la partición o unidad del sistema  |  Cifra todo el disco donde está instalado el sistema operativo (Windows) y los archivos de arranque.   | Obtener la máxima seguridad física del equipo completo frente a robos o accesos no autorizados. | 

# 3. Pasos a seguir 📌

En esta guía aprenderemos a como crear un contenedor de archivos cifrado común para guardar información privada en él. 

- ### Seleccionamos "Contenedor de archivos cifrado". Si quisiésemos el *"oculto"* tan solo seleccionaríamos la otra opción. 

![imagen](Cap3.png)

- ### Escogeremos una ubicación para guardar el archivo (contenedor) cifrado y lo nombraremos.

![imagen](Cap4.png)

- ### Algoritmo de cifrado y tipo:

    Para obtener el cifrado más óptimo y estandarizado escogeremos el algoritmo AES y el tipo SHA512. *Nos pedirá elegir el tamaño posteriormente.*

![imagen](Cap5.png)

## ¿Qué otros tipos de cifrado existen?

- **AES** (*Advanced Encryption Standard*): Es el más popular, rápido y utilizado a nivel mundial (estándar gubernamental y comercial). En procesadores modernos cuenta con aceleración por hardware (AES-NI), lo que hace que vaya extremely rápido. Utiliza claves de 256 bits.   
- **Serpent**: Conocido por ser extremadamente robusto y conservador en su diseño (fue uno de los finalistas del concurso AES). Tiene un margen de seguridad teórica muy alto, aunque es un poco más lento que AES.   
- **Twofish**: Otro de los grandes finalistas del concurso AES. Diseñado por Bruce Schneier, es rápido, muy seguro y destaca por usar claves dependientes en su estructura interna.
- **Camellia**: Un algoritmo desarrollado en Japón (por Mitsubishi y NTT) de nivel internacional, aprobado por estándares ISO/IEC, con un rendimiento y seguridad comparables a AES.
- **Kuznyechik** (GOST R 34.12-2015): Es el algoritmo de cifrado estándar oficial de la Federación Rusa. Se añadió para cumplir con normativas de alta seguridad específicas de esa región. 

- ### Escoger espacio del contenedor:

    Ahora nos preguntarán cuanto espacio deseamos asignar de nuestro disco dedicado al contenedor.

    > Atención: Tened en cuenta que sistema nos mostrará el espacio del disco disponible **RESTANDO** el tamaño de nuestro contenedor. Aunque el contenedor esté vacío, **nuestro PC lo detectará como espacio reservado.**

![imagen](Cap7.png)

- ### Elegid contraseña para el archivo.

![imagen](Cap8.png)

- ### Escoged el formato y moved el ratón muchas veces hasta que la barra de **"Aleatoridad de movimientos"** se ponga en verde.

>  **Yo he escogido FAT porque es menor a 4GB. Podéis usar FAT32 o NTFS si lo véis conveniente.**

![imagen](Cap9.png)

### *¿Sabías qué?*
>Una de las curiosidades más alucinantes sobre el cifrado moderno  es el tiempo que llevaría descifrarlo mediante un ataque de fuerza bruta (es decir, probando combinaciones de contraseñas al azar). Se calcula que, incluso utilizando el superordenador más potente del mundo actual, tardaría billones de años en probar todas las claves posibles... ¡mucho más tiempo del que le queda de vida al universo entero! Por esta razón, los sistemas de cifrado actuales se consideran matemáticamente indescifrables por la fuerza bruta, y la única forma real que tienen los atacantes de robar tus datos es si descubren tu contraseña o si la obtienen cuando el contenedor ya está abierto y descifrado en tu ordenador.

- ### Una vez finalizado podéis ir al menú de Veracrypt y darle clic a *"montar"* para poder **desencriptar temporalmente** el contenedor y poder introducir archivos dentro. Os pedirá que elijáis una ubicación de las muchas disponibles. 


![imagen](Cap10.png)

![imagen](Cap11.png)

 ### **Para finalizar podéis darle clic a "desmontar" y el archivo volverá a encriptarse.**

Nota: El siguiente comando os permite conocer el tipo de encriptado que usan vuestros discos y si están o no encriptados. : 
```
manage-bde -status 
````
## Información del proyecto
Esta documentación se ha elaborado utilizando Markdown.
## Próximas mejoras

- Añadir más ejemplos prácticos a la documentación.
- Incorporar capturas de pantalla explicativas.
- Ampliar la información de los diferentes apartados.
---
## Recomendaciones de seguridad 🔐

1. **Utilizar contraseñas robustas:** Al crear un contenedor cifrado con VeraCrypt, es recomendable utilizar una contraseña larga, única y difícil de adivinar para evitar accesos no autorizados.

2. **Desmontar los volúmenes cifrados:** Cuando terminemos de utilizar un contenedor, debemos desmontarlo desde VeraCrypt para evitar que otras personas puedan acceder a los archivos mientras el volumen está abierto.

3. **Realizar copias de seguridad:** Es importante conservar copias de seguridad del contenedor cifrado y de los archivos importantes, ya que el cifrado no evita pérdidas de información por fallos del disco o eliminación accidental.

# *Autor*: Noé García Noal 🎅
