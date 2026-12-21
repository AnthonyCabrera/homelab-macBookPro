
# Gestor web con Copyparty

Copyparty 1.20.28 cumple la función de gestor web. El proyecto File Browser original quedó archivado y con avisos sin corregir. Se eligió Copyparty como servicio nativo de systemd, con el paquete oficial verificado por SHA-256. La interfaz emplea Jinja2 y el inicio de sesión usa hashes Argon2id. 

La cuenta `copyparty` carece de shell interactiva. `/srv/cloud` es la raíz publicada. El estado vive en `/srv/apps/copyparty/estado`. El servicio está ligado a `srv.mount`, escucha en `127.0.0.1:3923` y usa un entorno de ejecución protegido de root. El archivo real de configuración guarda el hash y requiere permisos restringidos.


## Comprobaciones

```bash
systemctl is-enabled copyparty.service
systemctl is-active copyparty.service
ss -H -ltn 'sport = :3923'
systemctl show copyparty.service -p User -p ProtectHome -p ProtectSystem -p ProtectProc
```

