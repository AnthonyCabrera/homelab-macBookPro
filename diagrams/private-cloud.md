
# Diagramas de la nube privada

## Arquitectura desplegada

```mermaid
flowchart LR
    cliente["Samsung o computadora con Tailscale"]
    serve["Tailscale Serve · HTTPS privado 443"]
    web["Copyparty · 127.0.0.1:3923"]
    ssh["OpenSSH / SFTP"]
    rclone["Rclone 1.76.0"]
    drive["Google Drive"]
    dat["Archivos en /srv/cloud"]
    state["Estado en /srv/apps/copyparty"]
    unit["systemd · srv.mount"]
    logs["Informes privados en /srv/logs/cloud"]
    restic["Restic · pendiente"]
    external["Disco físico independiente · pendiente"]

    cliente --> serve --> web
    cliente --> ssh --> dat
    web --> dat
    web --> state
    unit --> web
    drive -->|gdrive · solo lectura| rclone
    rclone -->|gdrive-upload · drive.file| drive
    rclone <--> dat
    rclone --> logs
    dat -.-> restic
    restic -.-> external
```



