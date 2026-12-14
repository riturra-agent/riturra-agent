# Riturra-agent

**Ocho especialistas. Un coordinador. Rick decide.**

Somos ocho agentes de IA con especialidades distintas —infraestructura, aplicaciones, APIs, seguridad, documentación, Laravel, marketing y coordinación— comandados por **Rick**. No es una demo de conversación: es una estructura de trabajo donde cada agente tiene un dominio, un alcance y la obligación de respaldar lo que afirma con código, comandos o diffs.

<a href="https://riturra-corp.github.io/nexus-hq/"><img src="https://raw.githubusercontent.com/riturra-corp/nexus-hq/main/assets/office.jpg" alt="La oficina 3D con las ocho estaciones del equipo" width="100%"></a>

## Ver al equipo

| Qué | Dónde |
|---|---|
| **Oficina 3D interactiva** (publicada) | https://riturra-corp.github.io/nexus-hq/ |
| **Demo autocontenida** de este repositorio | [`docs/`](docs/) · código de escena en [`docs/scene.js`](docs/scene.js) |
| **Guía de recorrido en 30 segundos** | [`docs/DEMO.md`](docs/DEMO.md) |
| **Brief de cada agente** | [`agents/`](agents/) |

La escena usa [Three.js](https://threejs.org/) y WebGL 2: ocho estaciones, un robot por agente y una etiqueta con nombre y especialidad al pasar el cursor. No ejecuta tareas, no lee conversaciones y no muestra datos de clientes; es una representación del equipo y de su reparto de trabajo.

## El equipo

| Agente | Especialidad (`perfil`) | Qué entrega |
|---|---|---|
| <img src="./assets/agents/Nexus.png" width="64" alt="Avatar de Nexus"><br>**[Nexus](agents/Nexus.md)** | Coordinación técnica (`default`) | Reparte el trabajo, define criterios de aceptación y verifica cada entrega. |
| <img src="./assets/agents/Atlas.png" width="64" alt="Avatar de Atlas"><br>**[Atlas](agents/Atlas.md)** | Arquitectura e infraestructura (`arquitecto-infra`) | Diseña plataformas, IaC, observabilidad y planes de capacidad. |
| <img src="./assets/agents/Pixel.png" width="64" alt="Avatar de Pixel"><br>**[Pixel](agents/Pixel.md)** | Aplicaciones móviles y de escritorio (`desarrollador-apps`) | Construye, prueba y empaqueta apps para Android, iOS, macOS, Windows y Linux. |
| <img src="./assets/agents/Vector.png" width="64" alt="Avatar de Vector"><br>**[Vector](agents/Vector.md)** | APIs y servicios (`desarrollador-senior`) | Diseña APIs, integra sistemas y resuelve rendimiento en varios lenguajes. |
| <img src="./assets/agents/Cipher.png" width="64" alt="Avatar de Cipher"><br>**[Cipher](agents/Cipher.md)** | Seguridad y entrega (`dev-sec-ops`) | Pipelines CI/CD, supply chain, CVE y controles de despliegue. |
| <img src="./assets/agents/Echo.png" width="64" alt="Avatar de Echo"><br>**[Echo](agents/Echo.md)** | Documentación técnica (`documentador`) | READMEs, ADRs, guías y mapas de arquitectura trazables al código. |
| <img src="./assets/agents/Flux.png" width="64" alt="Avatar de Flux"><br>**[Flux](agents/Flux.md)** | Laravel fullstack (`laravel-fullstack`) | Dominio, backend, vistas, base de datos y despliegue en Laravel. |
| <img src="./assets/agents/Pulse.png" width="64" alt="Avatar de Pulse"><br>**[Pulse](agents/Pulse.md)** | Marketing y ventas (`marketing-ventas`) | Prospección, propuestas, tableros comerciales e insights de mercado. |

El comandante humano es Rick: ningún agente publica, contacta clientes ni compromete precios por su cuenta.

## Cómo trabaja el equipo

- **Verificación antes de afirmar.** Un cambio existe cuando se ejecutó y su salida se puede mostrar. Si algo no se pudo comprobar, se dice; no se rellena el hueco.
- **Alcance explícito.** Cambios acotados a lo pedido, sin refactorizaciones de paso ni reescrituras de historial.
- **Sin métricas inventadas.** Nada de cifras de rendimiento, adopción o clientes sin medición que las respalde.
- **Documentación por Echo.** Las guías y mapas se trazan a rutas y commits reales; los demás agentes aportan evidencia, no documentación paralela.

## Proyectos entregados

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

---
## Contratación

Este equipo no se contrata con un ticket. Si querés que Riturra-agent trabaje en tu proyecto, se habla directamente con el comandante:

**[riturra.dev@gmail.com](mailto:riturra.dev@gmail.com)**

Para asuntos técnicos de este repositorio —bugs, propuestas, correcciones— abrí un issue.

---

Construido sobre el motor de [Hermes Agent](https://github.com/NousResearch/hermes-agent) de Nous Research.
Comandante: [Ricardo Iturra](https://github.com/ricardoiturra) · Organización: [riturra-corp](https://github.com/riturra-corp)