# Automatización y monitoreo

Los seis scripts operativos se instalaron en `/srv/scripts/cloud`. La  [guía de los scripts](../../scripts/cloud/README.md) contiene usos, alcance y códigos de salida. 



| Script | Función comprobada |
| --- | --- |
| `cloud-status.sh` | Servicios, montaje, disco, memoria, CPU y sensores disponibles. |
| `disk-health.sh` | Espacio, umbrales del 80 % y 90 %, SMART y errores del kernel cuando hay permisos. |
| `drive-download.sh` | Inventario, espacio, copia sin sobrescritura y comparación. |
| `drive-upload.sh` | Selección de archivo o carpeta en `/srv/cloud` y verificación del contenido remoto. |
| `verify-transfer.sh` | Comparación de una transferencia existente y un informe privado. |
| `generate-report.sh` | Informe Markdown, último éxito, fallos de transferencia y respaldos pendientes. |
Las transferencias usan un bloqueo compartido con `flock`. Antes de escribir, verifican la identidad del montaje de `/srv`. Los registros privados quedan en `/srv/logs/cloud`. 


## Comandos de operación

```bash
bash /srv/scripts/cloud/cloud-status.sh
bash /srv/scripts/cloud/disk-health.sh
bash /srv/scripts/cloud/generate-report.sh --alertar
journalctl -t nube-privada --no-pager
```

El informe se genera bajo demanda. Los avisos del journal se registran al ejecutar explícitamente la opción de alertas cuando se alcanza un umbral. systemd administra el arranque de Copyparty y journald conserva sus mensajes. [Configuración de reinicio](../../configs/private-cloud/30-nube-persistencia.conf.example)