<p align="center">
  <img src="assets/terminal.svg" alt="daniel@kodahub:~$ whoami - Héctor Daniel Montenegro" />
</p>
<p align="center">
  <strong>Backend Developer · Laravel · Filament · PostgreSQL · Docker · Facturación electrónica SRI</strong>
</p>
<p align="center">
  Construyo sistemas de gestión a medida para empresas y las herramientas para levantarlos en minutos, con <b>KodaHub</b>.
</p>

<img src="assets/divider.svg" alt="" width="100%" />

Soy **Héctor Daniel Montenegro**, desarrollador backend. Me dedico a convertir procesos reales de empresas (asistencia y nómina, inventario, reciclaje, proformas, servicios técnicos) en paneles administrativos robustos sobre **Laravel + Filament**, desplegados con **Docker** y **PostgreSQL**.

Bajo **KodaHub** agrupo los productos que nacen de ese trabajo: una CLI open source para arrancar proyectos Laravel, una API central de facturación electrónica para el **SRI de Ecuador** y su SDK, y plantillas reutilizables para que cada proyecto nuevo empiece ya resuelto.

Me importa el software que aguanta el uso diario: reglas de negocio claras, permisos bien definidos, reportes que la gente realmente exporta y entornos reproducibles.

<img src="assets/divider.svg" alt="" width="100%" />

## 🚀 Open source

- **[Koda Init](https://github.com/SoltDown99/kodainit)**: CLI que crea en un solo comando un proyecto **Laravel 12** listo para desarrollar, con Docker, PHP 8.4, PostgreSQL 17, Nginx y un panel **Filament 4** con su administrador ya creado. Asistente interactivo, detección de puertos libres para correr varios proyectos a la vez, rollback automático si algo falla (o con Ctrl+C), permisos alineados con el host en Linux/WSL2, y se distribuye como **PHAR** de un solo archivo para usarla sin instalar nada. Licencia MIT.
- **[PlantillaWP](https://github.com/SoltDown99/PlantillaWP)**: KodaHub WordPress Starter. Entorno local reproducible para sitios WordPress con Docker Compose, PHP 8.4, Apache, MariaDB 11.4 y phpMyAdmin opcional; cada proyecto con sus propios contenedores, puertos y volúmenes.

## 🧾 Facturación electrónica: Valix

- **Valix** <sub>🔒 privado</sub>: API central de comprobantes electrónicos del **SRI (Ecuador)**: facturas, notas de crédito y débito, liquidaciones de compra y retenciones. Genera el XML tributario y la clave de acceso, gestiona emisores, establecimientos, puntos de emisión y secuenciales, habla con el SRI y notifica el estado por **webhook**. Creación idempotente con `Idempotency-Key`, RIDE en PDF y despliegue en producción con Docker detrás de TLS.
- **Valix Invoicing** <sub>🔒 privado</sub>: SDK Laravel para emitir a través de Valix. El certificado `.p12` **nunca sale de la aplicación**: el SDK firma el XML localmente (**XAdES-BES**) y solo envía el XML firmado. Reintentos seguros, instalación y desinstalación limpias, y plugin opcional para **Filament 4 y 5**.

```text
Aplicación (SDK) ──JSON──▶ Valix ──XML sin firmar──▶ firma local .p12 ──▶ Valix ──▶ SRI
        ◀──────────────────── webhook: autorizado / no_autorizado / anulado ─────────┘
```

## 🏢 Sistemas de gestión para empresas

Proyectos a medida para clientes, en repositorios privados:

| Proyecto | Qué resuelve | Stack |
|:--|:--|:--|
| **Storix** | Inventario: productos, movimientos de entrada y salida, stock y reportes. Generado con Koda Init y preparado para facturar con Valix. *En desarrollo activo.* | Laravel 12 · Filament 4 · PostgreSQL 17 |
| **HumanRecord** | Asistencia y nómina: clasificación de horas diurnas, nocturnas, suplementarias y extraordinarias, feriados con recargos, vacaciones, control de visitas y recepción de paquetes con **firma digital** y comprobantes en PDF. | Laravel 12 · Filament · Excel · Shield |
| **Cela** | Red de sedes de servicios: clientes, visitas, precios por sede con vigencia, programa de cortesías, especialistas, nómina por producción, colas y dashboard. | Laravel 12 · Filament 3 · Docker |
| **Ankor** | Reciclaje y trazabilidad ambiental: desechos, tratamientos, actas de recepción firmadas y **certificados ambientales**. | Laravel · Filament · Shield · DomPDF |
| **ProductLab** | Proformas para un medio de comunicación: anuncios, cupones de descuento, cálculos automáticos y exportación a PDF. | Laravel 12 · Filament · PostgreSQL |
| **Koda** | Ciclo comercial: clientes, catálogo de productos y servicios, cotizaciones reactivas en tiempo real y PDF con términos legales. | Laravel 12 · Filament 3 · PostgreSQL |
| **Nexus** | Outsourcing informático: clientes con varias sedes, inventario de equipos e historial de mantenimientos preventivos y correctivos. | Laravel 12 · Filament |
| **Cobo → Cobo2** | Migración de un sistema interno en **PHP MVC nativo** (FPDF, Bootstrap) a Laravel 12 + Filament 4, con roles, Excel y PDF. | PHP · Laravel · Filament 4 |

<img src="assets/divider.svg" alt="" width="100%" />

## 🛠️ Stack

<p><b>Backend y datos</b></p>
<p>
  <img src="https://skillicons.dev/icons?i=php,laravel,postgres,mysql,mariadb&theme=dark" alt="php, laravel, postgres, mysql, mariadb" />
</p>
<p>
  <img src="https://img.shields.io/badge/Filament-121212?style=flat-square&logoColor=FDAE4B" alt="Filament" />
  <img src="https://img.shields.io/badge/Eloquent-121212?style=flat-square" alt="Eloquent" />
  <img src="https://img.shields.io/badge/PHPUnit-121212?style=flat-square" alt="PHPUnit" />
  <img src="https://img.shields.io/badge/REST_API-121212?style=flat-square" alt="REST API" />
  <img src="https://img.shields.io/badge/Webhooks-121212?style=flat-square" alt="Webhooks" />
  <img src="https://img.shields.io/badge/XAdES--BES-121212?style=flat-square" alt="XAdES-BES" />
  <img src="https://img.shields.io/badge/DomPDF_·_FPDF-121212?style=flat-square" alt="DomPDF, FPDF" />
  <img src="https://img.shields.io/badge/Laravel_Excel-121212?style=flat-square" alt="Laravel Excel" />
  <img src="https://img.shields.io/badge/Spatie_Permission-121212?style=flat-square" alt="Spatie Permission" />
</p>

<p><b>Frontend</b></p>
<p>
  <img src="https://skillicons.dev/icons?i=tailwind,js,html,css,bootstrap,angular,ts,wordpress&theme=dark" alt="tailwind, js, html, css, bootstrap, angular, ts, wordpress" />
</p>

<p><b>Infraestructura y herramientas</b></p>
<p>
  <img src="https://skillicons.dev/icons?i=docker,nginx,linux,ubuntu,bash,git,github,vite&theme=dark" alt="docker, nginx, linux, ubuntu, bash, git, github, vite" />
</p>

<img src="assets/divider.svg" alt="" width="100%" />

## 📊 Actividad

<p align="center">
  <img height="165" src="https://stats-koda-hub.vercel.app/api?username=SoltDown99&show_icons=true&include_all_commits=true&count_private=true&hide=stars,prs,issues,contribs&locale=es&hide_border=true&bg_color=0d1117&title_color=22c55e&icon_color=38bdf8&text_color=d4d4d4&ring_color=22c55e" alt="Estadísticas de GitHub" />
  <img height="165" src="https://stats-koda-hub.vercel.app/api/top-langs/?username=SoltDown99&layout=donut&langs_count=6&hide=javascript,css,hack&locale=es&hide_border=true&bg_color=0d1117&title_color=22c55e&text_color=d4d4d4" alt="Lenguajes más usados" />
</p>

<img src="assets/divider.svg" alt="" width="100%" />

<h2 align="center">📫 Contacto</h2>

<p align="center">
  <a href="https://github.com/SoltDown99"><img src="https://img.shields.io/badge/GitHub-121212?style=for-the-badge&logo=github&logoColor=A3A3A3&labelColor=121212" alt="GitHub" /></a>
  <!-- Descomenta y completa los que quieras mostrar:
  <a href="https://kodahub.dev"><img src="https://img.shields.io/badge/KodaHub-121212?style=for-the-badge&logo=firefoxbrowser&logoColor=A3A3A3&labelColor=121212" alt="KodaHub" /></a>
  <a href="https://www.linkedin.com/in/TU-USUARIO/"><img src="https://img.shields.io/badge/LinkedIn-121212?style=for-the-badge&logo=linkedin&logoColor=A3A3A3&labelColor=121212" alt="LinkedIn" /></a>
  <a href="mailto:TU-CORREO"><img src="https://img.shields.io/badge/Email-121212?style=for-the-badge&logo=gmail&logoColor=A3A3A3&labelColor=121212" alt="Email" /></a>
  -->
</p>

<p align="center">
  <img src="assets/footer.svg" alt="exit - logout" />
</p>
