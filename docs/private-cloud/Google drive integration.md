# Google drive y migración

En el proyecto creé un cliente 0Auth de escritorio en Google Auth Platform para la API de Google Drive. `gdrive` solicita `drive.readonly` y `gdrive-upload` solicita `drive.file`. La primera conexión permite listar y descargar los archivos existentes. La segunda permite crear y gestionar los archivos a los que el cliente tiene acceso. Una carpeta creada en la web puede quedar fuera del alcance de `drive.file`.

Esto con el objetivo de poder compartir mis archivos de un lugar a otro, ya sea que quiera tenerlos en la nube o si quisiera tenerlos dentro del almacenamiento en la MacBook

