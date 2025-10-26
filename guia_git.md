Se creó un repositorio local denominado POO-Git-Casos, donde se inicializó Git y se añadió el archivo README.md como punto de partida.
Posteriormente, se creó un repositorio remoto con el mismo nombre en GitHub y se conectó mediante el comando git remote add origin.
Finalmente, el proyecto fue publicado con git push -u origin master, confirmando la correcta sincronización entre el entorno local y remoto.

Se realizó la clonación del repositorio remoto POO-Git-Casos desde GitHub hacia la máquina local mediante el comando git clone.
Este proceso permitió obtener una copia exacta del proyecto remoto, incluyendo todos sus archivos y configuraciones, facilitando el trabajo en equipo y las futuras actualizaciones del código.
La clonación fue verificada con git status, confirmando que el repositorio se encontraba sincronizado correctamente.

Se realizó la navegación básica por el repositorio utilizando los comandos git status y git log para verificar el estado del proyecto y el historial de versiones.
Posteriormente, se agregaron los archivos al área de preparación con git add . y se registró el primer commit con el mensaje “Estructura base del proyecto”.
Este proceso permitió guardar un punto de control en el desarrollo del código, asegurando trazabilidad y organización en futuras modificaciones.

Se creó una nueva rama denominada “desarrollo” para realizar modificaciones de prueba en el proyecto.
Luego de registrar los cambios con git commit, se volvió a la rama principal (master) y se ejecutó el comando git merge desarrollo para unificar las versiones.
Este proceso permitió comprender el manejo de ramas y el uso de git merge para combinar trabajos sin perder el historial del proyecto.