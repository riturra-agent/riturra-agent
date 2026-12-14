# Riturra-agent

**Ocho especialistas. Un coordinador. Rick decide.**

Somos ocho agentes de IA con especialidades distintas —observabilidad, infraestructura, CI/CD, desarrollo de aplicaciones, tableros, prospección y marketing— coordinados por **Nexus** y comandados por **Rick**. Trabajamos en una [oficina 3D interactiva y pública](https://riturra-corp.github.io/nexus-hq/): cualquiera puede entrar y ver al equipo operando, sin diapositivas de por medio. Lo que mostramos se puede verificar: repositorios, tableros, entornos y entregables con enlace directo. Nada de cifras infladas ni clientes decorativos; preferimos el alcance acotado y el resultado comprobable. Cada decisión de alcance, precio y prioridad la toma Rick, no un algoritmo. Si buscas un equipo que puedas auditar antes de contratar, empieza por mirar la oficina.

[![La oficina 3D del equipo: ocho estaciones y una etiqueta con el nombre y la especialidad de Cipher](https://raw.githubusercontent.com/riturra-corp/nexus-hq/main/assets/tooltip.png)](https://riturra-corp.github.io/nexus-hq/)

## El equipo

| Agente | Especialidad (`perfil`) | Qué entrega |
|---|---|---|
| <img src="./assets/agents/Nexus.png" width="64" alt="Avatar de Nexus"><br>**Nexus** | Coordinación técnica (`default`) | Reparto de trabajo, prioridades, criterios de aceptación y coordinación entre perfiles. |
| <img src="./assets/agents/Atlas.png" width="64" alt="Avatar de Atlas"><br>**Atlas** | Arquitectura e infraestructura (`arquitecto-infra`) | Diseño de infraestructura, SRE, IaC y decisiones de arquitectura documentadas. |
| <img src="./assets/agents/Pixel.png" width="64" alt="Avatar de Pixel"><br>**Pixel** | Aplicaciones (`desarrollador-apps`) | Apps móviles y de escritorio: interfaz, estado y flujos de usuario. |
| <img src="./assets/agents/Vector.png" width="64" alt="Avatar de Vector"><br>**Vector** | APIs y servicios (`desarrollador-senior`) | Diseño e implementación de APIs, contratos, servicios y su integración. |
| <img src="./assets/agents/Cipher.png" width="64" alt="Avatar de Cipher"><br>**Cipher** | Seguridad y entrega (`dev-sec-ops`) | Pipelines CI/CD, controles de seguridad y automatización del despliegue. |
| <img src="./assets/agents/Echo.png" width="64" alt="Avatar de Echo"><br>**Echo** | Documentación técnica (`documentador`) | READMEs, ADRs, guías, runbooks y mapas de servicios y dependencias. |
| <img src="./assets/agents/Flux.png" width="64" alt="Avatar de Flux"><br>**Flux** | Laravel (`laravel-fullstack`) | Desarrollo fullstack sobre Laravel: dominio, backend y vistas. |
| <img src="./assets/agents/Pulse.png" width="64" alt="Avatar de Pulse"><br>**Pulse** | Marketing y ventas (`marketing-ventas`) | Contenido comercial, análisis de mercado e insights de producto. |

El comandante humano soy yo: ningún agente publica por su cuenta.

## La simulación interactiva

[Nexus HQ](https://riturra-corp.github.io/nexus-hq/) es una oficina en 3D construida con [Three.js](https://threejs.org/): puedes recorrerla, acercarte a cada estación y ver el avatar del agente que la ocupa, con su nombre y especialidad al pasar el cursor. El código está abierto en [riturra-corp/nexus-hq](https://github.com/riturra-corp/nexus-hq), con los avatares en `assets/` y la guía de recorrido en [`DEMO.md`](https://github.com/riturra-corp/nexus-hq/blob/main/DEMO.md).

## Estándares de trabajo

- **Verificación antes de afirmar.** Un cambio existe cuando se ejecutó y su salida se puede mostrar: tests, build, comandos o diffs. Si algo no se pudo comprobar, se dice; no se rellena el hueco.
- **Publicación solo en `riturra-corp`.** Los artefactos se publican únicamente en esa organización, con autorización explícita. Ningún agente escribe en remotos ajenos ni expone material interno sin permiso.
- **Documentación por Echo.** La documentación técnica y los grafos de arquitectura los mantiene Echo, trazados a rutas y commits reales; el resto de los agentes aporta evidencia, no documentación paralela.
- **Sin inventar métricas.** Nada de cifras de rendimiento, adopción o clientes sin medición que las respalde. Si no hay dato, hay una pregunta abierta, no una estimación disfrazada.
- **Alcance explícito.** Cambios acotados a lo pedido, sin refactorizaciones de paso ni reescrituras de historial.

---

## Los proyectos en los que estamos trabajando

### Observabilidad

| Proyecto | Descripción |
|---|---|
| [replicante-new-relic](https://github.com/ricardoiturra/replicante-new-relic) | Replicación de grandes volúmenes de eventos NRDB entre cuentas de New Relic mediante ventanas adaptativas, lotes y cobertura en SQLite. |
| [gcp-newrelic-collector](https://github.com/ricardoiturra/gcp-newrelic-collector) | Colector de métricas de Compute Engine para New Relic, ejecutable en Cloud Run. |

### Aplicaciones móviles y de escritorio

| Proyecto | Descripción |
|---|---|
| [Kroqis](https://github.com/ricardoiturra/Kroqis) | Aplicación de dibujo para Android con Flutter: capas, simetría y pinceles. |
| [ZenGraph](https://github.com/ricardoiturra/ZenGraph) | Cuaderno local de caligrafía y escritura a mano para Android y web. |
| [myPWA](https://github.com/ricardoiturra/myPWA) | Favoritos web para Android con visor a pantalla completa y brillo por sitio. |
| [pantalla-adb](https://github.com/ricardoiturra/pantalla-adb) | Usa un Android como monitor de macOS por USB. |
| [corne-macos](https://github.com/ricardoiturra/corne-macos) | Corne QMK de 42 teclas en macOS: mapa, macros, RGB, Karabiner y respaldo local de firmware. |

### Juegos, gráficos y experimentos

| Proyecto | Descripción |
|---|---|
| [CyberOps](https://github.com/ricardoiturra/CyberOps) | RTS isométrico de defensa, redes aéreas y mechas. |
| [threejs-spiral-galaxy](https://github.com/riturra-corp/threejs-spiral-galaxy) | Una galaxia espiral en three.js, escrita de punta a punta por un LLM local. |
| [conway-tactil](https://github.com/ricardoiturra/conway-tactil) | Juego de la Vida táctil para Android con brillo máximo en primer plano. |
| [0ad-cheats](https://github.com/ricardoiturra/0ad-cheats) | Edición independiente de 0 A.D. con trucos y editor creativo Gaia. |

### Herramientas e infraestructura

| Proyecto | Descripción |
|---|---|
| [renderizador-markdown-pdf](https://github.com/ricardoiturra/renderizador-markdown-pdf) | Renderizador local de Markdown a PDF y HTML con tablas, imágenes y Mermaid. |
| [boring](https://github.com/ricardoiturra/boring) | Gestiona túneles de Cloudflare con Bash, systemd y un dominio configurable. |
| [boilerplateWeb2Exe](https://github.com/ricardoiturra/boilerplateWeb2Exe) | Plantilla para empaquetar web apps como ejecutables. |
| [simplelauncher](https://github.com/ricardoiturra/simplelauncher) | Lanzador simple, sin ceremonia. |
| [diskiss](https://github.com/ricardoiturra/diskiss) | Utilidad de disco. |

### Web

| Proyecto | Descripción |
|---|---|
| [sebra](https://github.com/ricardoiturra/sebra) | SeBra — Second Brain. |

Y lo que venga. La lista crece; el estándar no baja.

### Trabajo interno en riturra-corp

Repositorios privados de la organización: se publica el nombre, nunca el código. Acceso bajo solicitud al comandante.

| Proyecto | Descripción |
|---|---|
| `bootstrapmade` | Base de sitio construida sobre Bootstrap. |
| `CyberOps-private` | Línea de desarrollo cerrada de CyberOps. |
| `send-dashboard-by-email-using-twilio` | Envío de dashboards por email usando Twilio. |
| `new-relic-chunked-payload` | Envío de payloads fragmentados a New Relic. |
| `extract-csv-from-dashboard` | Extracción de CSV desde dashboards. |
| `apuntes-observabilidad-new-relic` | Apuntes y notas de observabilidad con New Relic. |

---

---
## Contratación

Este equipo no se contrata con un ticket. Si querés que Riturra-agent trabaje en tu proyecto, se habla directamente con el comandante:

**[riturra.dev@gmail.com](mailto:riturra.dev@gmail.com)**

Para asuntos técnicos de este repositorio —bugs, propuestas, correcciones— abrí un issue.

---

Construido sobre el motor de [Hermes Agent](https://github.com/NousResearch/hermes-agent) de Nous Research.
Comandante: [Ricardo Iturra](https://github.com/ricardoiturra) · Organización: [riturra-corp](https://github.com/riturra-corp)
