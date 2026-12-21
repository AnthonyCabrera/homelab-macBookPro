# Arquitectura

El servidor mantiene los archivos en /srv/cloud sobre un sistema de archivos ext4. Copyparty presenta ese árbol en el navegador y conserva su estado de aplicación en /srv/apps/copyparty. Tailscale Serve termina HTTPS y reenvúa solicitudes a 127.0.0.1:3923 . 
Open SSH proporciona administración y transferencias SFTP. Los diagramas muestran el flujo de datos y las fronteras de acceso  [Diagramas Mermaid](../../diagrams/private-cloud.md)

Rclone usa un remoto de solo lectura para los archivos existentes en Drive y un remoto con alcance por archivo para subir y verificar cargas del cliente. El proceso web usa una cuenta separada con acceso a los datos mediante el grupo `cloudfiles`. Systemd mantiene el servicio ligado a la unidad de montaje `/srv`.

.

| Decisión | Justificación |
| --- | --- |
| Servicio nativo de systemd | Reutiliza Python disponible y permite aplicar límites de memoria y aislamiento en el proceso. |
| Proxy privado de Tailscale | Ofrece HTTPS dentro de la red privada, con autenticación adicional propia del gestor web. |
| Un disco interno dedicado por partición | Separa los datos de la raíz de Debian. La protección contra fallos del HDD requiere un segundo dispositivo físico. |
| Restic sobre destino externo | Permite restauraciones de una copia cifrada. Permanece pendiente de instalar y probar. |
