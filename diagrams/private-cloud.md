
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


## Acceso web
```mermaid
sequenceDiagram
    participant U as Navegador autorizado
    participant T as Tailscale Serve
    participant C as Copyparty
    participant S as Datos en /srv/cloud
    U->>T: HTTPS a la dirección privada
    T->>C: HTTP por loopback
    C-->>T: Panel de autenticación
    T-->>U: Entrega por HTTPS
    U->>T: Solicitud autenticada de archivo
    T->>C: Reenvío dentro del host
    C->>S: Lee según permisos
    S-->>C: Contenido
    C-->>T: Respuesta del gestor
    T-->>U: Entrega por HTTPS
```

Las líneas punteadas representan componentes pendientes. Captura los diagramas renderizados con estos nombres genéricos para evitar publicar datos de red.