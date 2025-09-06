Informe: Proceso de subida de un archivo a GitHub
Introducción

GitHub es una plataforma que permite almacenar proyectos de manera remota utilizando el sistema de control de versiones Git. El objetivo de este ejercicio fue subir un archivo en formato PDF a un repositorio personal, utilizando los comandos básicos de Git. A continuación, se describe el procedimiento realizado.

Desarrollo

Para llevar a cabo la subida del archivo al repositorio de GitHub, primero se contó con un repositorio creado en la plataforma. Posteriormente, se realizaron los siguientes pasos en la terminal:

Ubicación en la carpeta del proyecto
Se accedió a la carpeta donde se encontraba el archivo PDF mediante el comando:

cd nombre-de-la-carpeta


Agregar el archivo al área de preparación (staging area)
Con el siguiente comando se indicó a Git que subiremos todos los archivos, como yo solo tengo el pdf solo subira el pdf:

git add .


Confirmar los cambios en el repositorio local
Después, se registró el cambio en el historial local con un mensaje descriptivo:

git commit -m "Subida del archivo PDF al repositorio"


Enviar los cambios al repositorio remoto en GitHub
Finalmente, los cambios se enviaron al repositorio remoto con el comando:

git push origin main


Aquí, origin hace referencia al repositorio remoto en GitHub y main a la rama principal del proyecto.

Con estos pasos, el archivo PDF quedó almacenado en el repositorio de GitHub, disponible para su consulta en línea.

Conclusión

El proceso de subir un archivo a GitHub mediante Git permite mantener un control de versiones organizado y respaldar la información en la nube. El uso de los comandos git add, git commit y git push garantiza que los archivos locales puedan integrarse de forma ordenada al repositorio remoto, facilitando la gestión del proyecto y su disponibilidad en cualquier momento.
