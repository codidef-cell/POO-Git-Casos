## 1️ Creación del repositorio
Se creó un repositorio local denominado POO-Git-Casos, donde se inicializó Git y se añadió el archivo README.md como punto de partida.
Posteriormente, se creó un repositorio remoto con el mismo nombre en GitHub y se conectó mediante el comando git remote add origin.
Finalmente, el proyecto fue publicado con git push -u origin master, confirmando la correcta sincronización entre el entorno local y remoto.

## 2️ Clonación desde GitHub
Se realizó la clonación del repositorio remoto POO-Git-Casos desde GitHub hacia la máquina local mediante el comando git clone.
Este proceso permitió obtener una copia exacta del proyecto remoto, incluyendo todos sus archivos y configuraciones, facilitando el trabajo en equipo y las futuras actualizaciones del código.
La clonación fue verificada con git status, confirmando que el repositorio se encontraba sincronizado correctamente.

## 3️ Primer commit y cambios
Se realizó la navegación básica por el repositorio utilizando los comandos git status y git log para verificar el estado del proyecto y el historial de versiones.
Posteriormente, se agregaron los archivos al área de preparación con git add . y se registró el primer commit con el mensaje “Estructura base del proyecto”.
Este proceso permitió guardar un punto de control en el desarrollo del código, asegurando trazabilidad y organización en futuras modificaciones.

## 4️ Ramas y fusiones
Se creó una nueva rama denominada “desarrollo” para realizar modificaciones de prueba en el proyecto.
Luego de registrar los cambios con git commit, se volvió a la rama principal (master) y se ejecutó el comando git merge desarrollo para unificar las versiones.
Este proceso permitió comprender el manejo de ramas y el uso de git merge para combinar trabajos sin perder el historial del proyecto.

## 5️ Resolución de conflictos
Se realizaron pruebas de modificación en ambas ramas del proyecto para simular posibles conflictos.
Sin embargo, al ejecutar git merge desarrollo, Git indicó “Already up to date”, lo cual confirma que ambas ramas estaban sincronizadas y no existían diferencias por resolver.
Este resultado demuestra que el proceso de control de versiones funciona correctamente y que el proyecto se mantiene consistente entre ramas.

## 6️ Casos en Java
CASO 01
En este primer caso se desarrolló un programa en Java que solicita al usuario sus datos personales (nombre, edad y ciudad) utilizando la clase Scanner.
La información ingresada se almacena en variables y luego se muestra por pantalla.
Este ejercicio permitió practicar la captura de datos desde teclado y la estructura básica de un programa Java orientado a objetos.

CASO 02
En este caso se implementó la clase Estudiante, aplicando los principios de encapsulación y orientación a objetos en Java.
El programa permite ingresar el nombre, edad y carrera del estudiante, crear un objeto con esos datos y mostrarlos en pantalla.
Este ejercicio refuerza el uso de constructores, métodos get y set, y la interacción mediante la clase Scanner.

CASO 03
En este caso se implementó una clase CuentaBancaria que permite realizar operaciones de depósito, retiro y consulta de saldo.
El programa incluye validaciones para evitar montos negativos o retiros mayores al saldo disponible.
Además, se desarrolló un menú interactivo que permite al usuario realizar las operaciones de forma continua, aplicando los principios de la Programación Orientada a Objetos y la validación de datos en Java.