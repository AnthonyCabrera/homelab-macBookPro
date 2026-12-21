# MacBook Homelab 🛡️

  

### Nube privada, administración Linux y laboratorios de ciberseguridad en hardware reutilizado

  

![Debian 13](https://img.shields.io/badge/Debian-13-A81D33?logo=debian&logoColor=white)

![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

![Tailscale](https://img.shields.io/badge/Tailscale-Red%20privada-242424?logo=tailscale&logoColor=white)

![Suricata](https://img.shields.io/badge/Suricata-8.0.8-EE6A24)

![Estado](https://img.shields.io/badge/Estado-En%20desarrollo-0A7E8C)

  

**[English](README.en.md)** · **[Arquitectura](diagrams/private-cloud.md)** · **[Laboratorios](security-labs/README.md)** · **[Documentación](docs/COMO_USAR.md)** · **[Roadmap](ROADMAP.md)**

  

## Sobre el proyecto

  

Transformé un **MacBook Pro 2011** en un servidor personal con **Debian 13** para aprender, construir y documentar soluciones de infraestructura y seguridad informática. El proyecto reúne una nube privada con acceso remoto restringido, sincronización controlada de archivos, automatización Bash y laboratorios reproducibles de análisis de tráfico.

  

Mi objetivo es demostrar **cómo diseño, configuro, verifico y mantengo** un entorno Linux real, incluyendo las decisiones de seguridad, problemas encontrados y limitaciones del hardware.

  

> **Estado de la evidencia:** la documentación de la nube privada recoge pruebas del **27 al 29 de noviembre de 2026**; no representa una auditoría en tiempo real. Suricata está **instalado según mi registro**, pero su ejecución y la generación de alertas siguen **pendientes de validación documentada desde SSH**. No se presentan los siguientes laboratorios como terminados.

  

## Infraestructura y tecnologías

  

| Capa | Tecnologías y función |

| --- | --- |

| **Hardware / SO** | MacBook Pro 2011 · Intel x86-64 · ~4 GB RAM · HDD 500 GB · Debian 13 |

| **Almacenamiento** | Partición ext4 montada en `/srv`; archivos organizados en `/srv/cloud` |

| **Acceso remoto** | OpenSSH / SFTP y Tailscale |

| **Nube privada** | Copyparty administrado por `systemd`; interfaz web publicada mediante Tailscale Serve (HTTPS privado) |

| **Transferencias** | Rclone con remotos de Google Drive de permisos diferenciados y comprobaciones de integridad |

| **Automatización** | Seis scripts Bash de monitoreo, transferencia, verificación y reportes |

| **Laboratorios** | Docker Engine / Compose; Suricata IDS con reglas y PCAP sintéticos |

  

## Arquitectura general

  

```mermaid

flowchart LR

    U["Dispositivos autorizados<br/>Teléfono y computadora"] --> TS["Tailscale Serve<br/>HTTPS privado"]

    U --> SSH["OpenSSH / SFTP"]

    TS --> CP["Copyparty<br/>127.0.0.1:3923"]

    CP --> DATA["/srv/cloud<br/>ext4"]

    SSH --> DATA

    DATA <-->|"Rclone"| GD["Google Drive"]

  

    subgraph LAB["Laboratorio aislado en el mismo Debian"]

        PCAP["PCAP sintéticos + reglas IDS"] --> SUR["Suricata 8.0.8<br/>Docker Compose"]

    end

  

    DATA -. "Respaldo externo: pendiente" .-> BACKUP["Restic + segundo disco"]

```

  

La aplicación de archivos se mantiene en **loopback** y el acceso web se ofrece únicamente a dispositivos autorizados dentro de la red privada. El laboratorio de Suricata analiza **capturas sintéticas**, sin inspeccionar continuamente la red doméstica ni activar funciones IPS. Consulta las [decisiones de arquitectura](docs/private-cloud/architecture.md) y el [modelo de seguridad](docs/private-cloud/security-model.md).

  

## Proyectos y avances

  

| Proyecto | Qué construí / preparé | Estado documentado |

| --- | --- | --- |

| ☁️ **Nube privada** | Copyparty, almacenamiento ext4, Tailscale Serve y Rclone | **Implementada; pruebas funcionales registradas** |

| 🛠️ **Operación y automatización** | Seis scripts Bash, servicio `systemd`, comprobaciones de archivos y reportes | **Implementado; pruebas documentadas** |

| 🔎 **Suricata IDS** | Docker Compose, 3 reglas, 3 PCAP sintéticos, scripts y 4 prácticas | **Instalación reportada; alertas reales pendientes de verificar** |

| 🧭 **Wazuh, AD, Greenbone, Cowrie, Azure, forense y Juice Shop** | Carpetas y alcance para futuras etapas | **Planificados; sin despliegue acreditado aquí** |

| 💾 **Respaldo y recuperación** | Estrategia con Restic en un disco independiente | **Pendiente de implementación y prueba de restauración** |

  

### 01 · Nube privada y acceso seguro

  

Implementé una interfaz de archivos con autenticación, aislamiento de la escucha web a `127.0.0.1` y acceso HTTPS mediante Tailscale Serve. La documentación registra pruebas de subida, descarga, rechazo de acceso anónimo y transferencias controladas con Google Drive.

  

**Explorar:** [Documentación técnica](docs/private-cloud/README.md) · [Configuraciones de ejemplo](configs/private-cloud/README.md) · [Scripts Bash](scripts/cloud/README.md) · [Matriz de evidencias](evidence/private-cloud/README.md)

  

### 02 · Suricata IDS con Docker

  

Preparé un laboratorio reproducible para estudiar **reglas de detección**, lectura de **PCAP** y análisis de eventos. Incluye archivos de tráfico sintético, firmas locales, un límite inicial de memoria de **512 MiB** y procedimientos de ejecución, verificación y limpieza.

  

**Verificación pendiente:** el informe de Codex validó la configuración y los archivos de prueba, pero **no pudo ejecutar el motor Suricata contra Docker**. Hasta registrar una ejecución real por SSH y sus alertas, no lo presento como detección operativa.

  

**Explorar:** [Laboratorio Suricata](security-labs/01-suricata-ids/README.md) · [Prácticas](security-labs/01-suricata-ids/practicas/01-introduccion.md) · [Estado de validación](security-labs/01-suricata-ids/ESTADO_PUBLICACION.md)

  

## Resultados y aprendizaje

  

- **Almacenamiento dedicado:** volumen ext4 de aproximadamente **307 GiB** para datos, según la revisión documentada de noviembre de 2026.

- **Acceso restringido:** interfaz web confinada a loopback y acceso privado con Tailscale Serve.

- **Transferencias verificadas:** pruebas de subida, descarga y comparación de contenido con Rclone.

- **Automatización:** **6 scripts Bash** documentados para tareas operativas y comprobaciones.

- **Laboratorio reproducible:** **3 firmas IDS y 3 PCAP sintéticos** para estudiar detecciones sin utilizar tráfico privado.

  

Los resultados detallados, fechas, comandos y aspectos pendientes se encuentran en [Estado y avances](docs/ESTADO_Y_AVANCES.md). Este proyecto prioriza **evidencia verificable sobre porcentajes o métricas inventadas**.

  

## Estructura del repositorio

  

```text

macbook-homelab/

├── README.md                  # Vista general

├── README.en.md               # Resumen en inglés

├── docs/                      # Arquitectura, instalación y decisiones

│   └── private-cloud/        # Guías de la nube privada

├── configs/private-cloud/    # Configuraciones de ejemplo (sin secretos)

├── scripts/cloud/            # Herramientas Bash

├── diagrams/                 # Diagramas de arquitectura

├── evidence/                 # Guías para evidencias censuradas

├── security-labs/

│   ├── 01-suricata-ids/       # Primer laboratorio

│   └── 02-wazuh-soc/ ...     # Etapas posteriores

├── ROADMAP.md

├── SEGURIDAD.md

└── GITHUB_UPLOAD.md

```

  

## Cómo explorar o reproducir

  

1. Revisa la [introducción y requisitos](docs/COMO_USAR.md).

2. Consulta la [arquitectura de la nube privada](docs/private-cloud/architecture.md) y sus [configuraciones sanitizadas](configs/private-cloud/README.md).

3. Para el laboratorio IDS, sigue [la guía de ejecución por SSH](security-labs/01-suricata-ids/PASO-A-PASO-SSH.md) y verifica primero los requisitos de Docker.

4. Utiliza [la guía de desmontaje](security-labs/01-suricata-ids/documentacion/desmontaje.md) para retirar solo recursos del laboratorio.

  

> **Atención:** no es un instalador automático de una sola instrucción. Algunos scripts dependen de rutas del servidor original y deben revisarse antes de ejecutarse en otro equipo.

  

## Próximos pasos

  

- [ ] Documentar una ejecución de Suricata con alertas reales y consumo observado.

- [ ] Añadir capturas censuradas de las pruebas de la nube privada.

- [ ] Implementar Restic en un segundo medio físico y verificar una restauración.

- [ ] Continuar con laboratorios aislados: Wazuh (arquitectura distribuida), Cowrie y análisis forense.

  

Consulta el [roadmap completo](ROADMAP.md).

  

## Seguridad y uso responsable

  

El repositorio contiene **configuraciones de ejemplo, scripts y tráfico sintético**. No debe incluir claves privadas, tokens OAuth, archivos personales, direcciones privadas, registros sensibles ni capturas de la red doméstica. Los laboratorios son para equipos y redes propios o autorizados.

  

[Política de publicación segura](SEGURIDAD.md) · [Guía para publicar en GitHub](GITHUB_UPLOAD.md)

  

---

  

**Homelab personal · Aprendizaje práctico de Linux, redes y ciberseguridad.**