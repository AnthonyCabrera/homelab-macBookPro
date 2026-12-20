## Configuraciones sanitizadas

Estos archivos permiten estudiar el despliegue. Los nombre de los achivos indican ejemplos y los marcadores requieres valores propios. Las rutas de */srv*, los modos de systemd y las direcciones de loopback reproducen la arquitectura documentada


| Archivo                             | Contenido                                                                                  |
| ----------------------------------- | ------------------------------------------------------------------------------------------ |
| `copyparty.conf.example`            | Volumen único, acceso web local y valores de Argon2 sustituidos por marcadores.            |
| `copyparty.service.example`         | Unidad nativa, aislamiento, límites de recursos y dependencia de `srv.mount`.              |
| `comprobar-aislamiento.py.example`  | Comprobación que la unidad ejecuta con la identidad y el espacio de montajes del servicio. |
| `30-nube-persistencia.conf.example` | Ajuste de systemd con reinicio limitado en caso de fallo.                                  |
| `rclone-remotes.example.ini`        | Nombres, tipos y alcances OAuth sin valores de credenciales.                               |

Para comparar con el host, usa `systemctl show copyparty.service -p User -p Restart -p MemoryMax` y `stat -c 'modo=%a' "$HOME/.config/rclone/rclone.conf"`. Documenta el resultado agregado. Si necesitas una captura de la configuración, usa este ejemplo y conserva los marcadores. [Modelo de seguridad](../../docs/private-cloud/security-model.md)