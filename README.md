# MailingPro — Sistema de Email Marketing, Cola Persistente y Analítica de Clics

Plataforma integral de **Email Marketing Masivo y Analítica de Campañas** desarrollada con **Node.js (Express)**, **PostgreSQL** y **React 19 (Vite)**. Diseñada para gestionar bases de contactos, ejecutar envíos masivos en segundo plano con protección anti-spam para cuentas SMTP (Gmail / Google Workspace), sincronizar rebotes reales vía IMAP y monitorear métricas de interacción en tiempo real con filtrado inteligente de bots corporativos.

---

## Tabla de Contenidos

1. [Características Principales](#-características-principales)
2. [Stack Tecnológico](#-stack-tecnológico)
3. [Arquitectura y Estructura del Proyecto](#-arquitectura-y-estructura-del-proyecto)
4. [Motor de Envío y Seguridad Anti-Spam](#-motor-de-envío-y-seguridad-anti-spam)
5. [Tracking de Clics, Anti-Bots y Desuscripciones](#-tracking-de-clics-anti-bots-y-desuscripciones)
6. [Sincronización y Diagnóstico de Rebotes (IMAP)](#-sincronización-y-diagnóstico-de-rebotes-imap)
7. [Esquema de Base de Datos (PostgreSQL)](#-esquema-de-base-de-datos-postgresql)
8. [Referencia de la API](#-referencia-de-la-api)
9. [Interfaz de Usuario y Modo Administrador](#-interfaz-de-usuario-y-modo-administrador)
10. [Variables de Entorno](#-variables-de-entorno)
11. [Instalación y Ejecución](#-instalación-y-ejecución)

---

## 🚀 Características Principales

- **Cola de Envío Persistente en PostgreSQL:** Las campañas se registran en base de datos antes de procesarse. Si el servidor o VPS se reinicia a mitad de una campaña, el worker retoma automáticamente el envío desde el último destinatario pendiente.
- **Protección de Cuenta SMTP (Rate Limiting & Jitter):** Control de cuota móvil de 24 horas (máx. 1,850 correos/24h), pausas aleatorias entre correos (*jitter*), enfriamiento automático por lotes cada 100 envíos y pausa de seguridad ante alertas de Google SMTP.
- **Tracking Automático de Enlaces:** Reescritura dinámica de todas las etiquetas `<a>` del HTML mediante **Cheerio**, asociando cada clic al destinatario, campaña y nombre del enlace/director.
- **Filtro Anti-Bots de Seguridad:** Detección de escáneres corporativos (*Microsoft SafeLinks, Mimecast, Proofpoint, Barracuda, Office365, etc.*) y bloqueo de peticiones `HEAD` o doble clic robótico (*debounce* de 3 segundos) para garantizar métricas 100% humanas.
- **Lectura Automática de Rebotes vía IMAP:** Conexión directa a la bandeja de entrada (`ImapFlow`) para detectar reportes de `mailer-daemon` / `postmaster` y traducir códigos técnicos SMTP (`5.1.1`, `5.2.2`, `5.7.1`, etc.) a diagnósticos claros en español.
- **Gestión de Bajas (RFC 8058 One-Click Unsubscribe):** Inclusión automática de pie de baja y cabeceras `List-Unsubscribe` y `List-Unsubscribe-Post`. Los usuarios dados de baja se excluyen automáticamente de futuros envíos.
- **Reportes Multi-Pestaña en Excel:** Exportación directa desde el navegador (`.xlsx`) tanto del historial de entregas/rebotes como de las estadísticas de clics, separando automáticamente cada campaña en su propia hoja de cálculo.
- **Modo Administrador Oculto:** Vistas públicas de analítica (*Dashboard Visual* y *Tablas de Datos*) separadas del módulo privado de gestión y lanzamiento de campañas, protegido por clave en cabecera (`x-admin-key`).

---

## 🛠 Stack Tecnológico

### Backend
- **Entorno:** Node.js (`>= 20.0.0`, ES Modules)
- **Framework Web:** Express `^4.21.1`
- **Base de Datos:** PostgreSQL (`pg` `^8.13.1`)
- **Transporte SMTP:** Nodemailer `^6.9.16` (Pool de conexiones habilitado)
- **Lectura de Rebotes:** ImapFlow `^1.0.162`
- **Manipulación HTML:** Cheerio `^1.2.0`

### Frontend
- **Librería UI:** React `^19.3.1` + Vite `^8.3.5`
- **Estilos:** SASS / SCSS Modules (`sass` `^1.107.1`) con diseño inspirado en Shadcn UI
- **Gráficos y Visualización:** Recharts `^3.10.1`
- **Procesamiento de Archivos Excel/CSV:** SheetJS (`xlsx` `^0.18.5`)
- **Iconografía y Notificaciones:** Lucide React + Sonner

---

## 📂 Arquitectura y Estructura del Proyecto

```text
SistemaMailing/
├── package.json                         # Scripts globales de instalación, build y despliegue
├── backend/
│   ├── package.json                     # Dependencias del servidor Node.js
│   ├── server.js                        # Punto de entrada Express, montaje de API y servidor estático SPA
│   └── src/
│       ├── config/
│       │   ├── db.js                    # Pool PostgreSQL, creación de tablas, índices y saneamiento inicial
│       │   └── mailer.js                # Configuración del pool SMTP de Nodemailer y variables de remitente
│       ├── controllers/
│       │   ├── campaign.controller.js   # Creación de campaña en cola, estado en vivo y cancelación
│       │   ├── contact.controller.js    # CRUD e importación masiva (UPSERT) de contactos
│       │   └── stats.controller.js      # Tracking de clics, filtro anti-bots, bajas y exportación CSV
│       ├── middlewares/
│       │   └── auth.middleware.js       # Validación de clave de administrador (header x-admin-key)
│       ├── routes/
│       │   ├── api.routes.js            # Endpoints bajo /api (públicos y protegidos)
│       │   └── public.routes.js         # Endpoints públicos (/track y /unsubscribe)
│       └── services/
│           ├── queueWorker.service.js   # Motor de envío en segundo plano, jitter, cuotas y reintentos
│           └── bounderReader.service.js # Sincronización IMAP de rebotes y clasificador de códigos SMTP
└── frontend/
    ├── package.json                     # Dependencias de React + Vite
    ├── vite.config.js                   # Configuración de Vite y proxy local (/api, /track -> :3000)
    ├── index.html                       # Plantilla raíz de la SPA
    └── src/
        ├── main.jsx                     # Montaje de React y proveedor de notificaciones (Sonner)
        ├── App.jsx                      # Layout principal, navegación, modal de acceso Admin y exportación general
        ├── App.module.scss              # Estilos de layout y barra lateral responsiva
        ├── index.scss                   # Variables CSS globales (tema claro/oscuro base) y clases utilitarias
        ├── utils/
        │   ├── auth.utils.js            # Gestión de clave Admin en localStorage y wrapper authFetch
        │   └── campaigns.utils.js       # Normalización de nombres de enlaces, filtros y sanitización de hojas Excel
        └── components/
            ├── Dashboard/               # Tarjetas KPI, ranking de enlaces (BarChart) y tráfico por campaña (PieChart)
            ├── CampaignForm/            # Editor de campaña con autoguardado, barra de progreso y consola en vivo
            ├── ContactManager/          # Importador Excel/CSV/Texto, selector por lotes y buscador de contactos
            └── StatsTable/              # Tablas paginadas de resumen por campaña y detalle por usuario
```

---

## ⚙️ Motor de Envío y Seguridad Anti-Spam

El servicio [`queueWorker.service.js`](backend/src/services/queueWorker.service.js) ejecuta el procesamiento asíncrono de las campañas siguiendo reglas estrictas de entregabilidad:

1. **Personalización y Plantilla:**
   - Permite combinar un mensaje de texto/introducción con código HTML personalizado.
   - Reemplaza dinámicamente la etiqueta `{{nombre}}` en el asunto, cuerpo HTML y texto plano usando el primer nombre del destinatario.
2. **Verificaciones Previas por Destinatario:**
   - **Lista de Bajas:** Si el correo figura en la tabla `bajas`, se marca como `OMITIDO` (`Usuario dado de baja`).
   - **Prevención de Duplicados:** Verifica en `historial_envios` si el destinatario ya recibió anteriormente una campaña con el mismo asunto (salvo que se active la casilla *"Reenviar a destinatarios aunque ya hayan recibido este mismo asunto"*).
3. **Control de Cuota Móvil (24 Horas):**
   - Antes de cada envío, cuenta cuántos correos con estado `ENVIADO` se registraron en las últimas 24 horas (`NOW() - INTERVAL '24 hours'`).
   - Si alcanza el límite seguro de **1,850 envíos**, el worker entra en espera activa de **15 minutos** hasta que se libere cuota.
4. **Cadencia Humana (Jitter) y Lotes:**
   - Entre cada correo enviado aplica una pausa aleatoria de **3.2 a 7.5 segundos**.
   - Cada **100 correos enviados** en la misma sesión, aplica una pausa de enfriamiento anti-spam de **4 a 7 minutos**.
5. **Manejo de Errores SMTP y Cortacircuitos:**
   - Si Google devuelve un error de límite o bloqueo temporal (`5.4.5`, `Daily user sending quota`, `Too many login attempts`, `454`), cierra la conexión del pool y pausa el motor durante **30 minutos**.
   - Si ocurren **5 errores consecutivos** no relacionados con cuota (`MAX_ERRORES_CONSECUTIVOS`), la campaña se detiene y pasa a estado `CANCELADA` automáticamente para proteger la reputación del dominio.

---

## 🎯 Tracking de Clics, Anti-Bots y Desuscripciones

### Reescritura de Enlaces
Antes de enviar cada correo, Cheerio inspecciona el HTML y transforma cada enlace `<a href="http...">` (excepto el de baja) en una ruta de seguimiento:
```text
GET /track?url=<URL_ORIGINAL>&email=<EMAIL>&campana=<ASUNTO>&nombre_enlace=<TEXTO_O_ALT>
```

### Escudo Anti-Bots Corporativos
Los sistemas de seguridad corporativos escanean los enlaces de los correos antes de entregarlos al usuario. Para evitar clics falsos, [`registrarClickYRedirigir`](backend/src/controllers/stats.controller.js) aplica tres filtros antes de insertar en la base de datos:
1. **Método HTTP:** Ignora cualquier petición que no sea `GET` (como peticiones `HEAD` de pre-escaneo).
2. **Firma de User-Agent:** Filtra cadenas vacías, menores a 15 caracteres o que coincidan con bots conocidos (`safelinks`, `mimecast`, `proofpoint`, `barracuda`, `ATP`, `office365`, `symantec`, `sophos`, `trendmicro`, `kaspersky`, `bitdefender`, `fortinet`, `urlscan`, `bot`, `spider`, `crawl`, `headless`, `curl`, `python`, `whatsapp`, etc.).
3. **Debounce de 3 Segundos:** Si el mismo correo registra un clic al mismo enlace dentro de una ventana de 3 segundos, se ignora el duplicado y solo se redirige al destino.

### Sistema de Baja Automática (`/unsubscribe`)
- **Enlace Web (`GET /unsubscribe`):** Registra al correo en la tabla `bajas`, lo elimina de `contactos` y renderiza una página de confirmación limpia con el nombre del remitente.
- **Baja en Un Clic (`POST /unsubscribe`):** Cumple con el estándar **RFC 8058** exigido por Gmail y Yahoo mediante las cabeceras `List-Unsubscribe` y `List-Unsubscribe-Post: List-Unsubscribe=One-Click`.

---

## 📬 Sincronización y Diagnóstico de Rebotes (IMAP)

Cuando un correo es aceptado inicialmente por el servidor SMTP pero luego rebota en el servidor destino (asíncronamente), el servicio [`bounderReader.service.js`](backend/src/services/bounderReader.service.js) se encarga de detectarlo:

1. Al solicitar la descarga del reporte de envíos (`GET /api/reporte-envios`), el servidor abre una conexión segura a `imap.gmail.com:993`.
2. Busca en `INBOX` los mensajes de los últimos 7 días provenientes de `mailer-daemon`, `postmaster` o con asuntos como `Delivery Status Notification`, `Undelivered Mail` o `No se ha podido entregar`.
3. Analiza el código fuente de los últimos 200 mensajes de rebote, identifica la campaña correspondiente (por coincidencia de asunto o por la cabecera interna `X-Entity-Ref-ID: fertil-...`) y extrae el correo fallido.
4. Clasifica el código técnico SMTP en un motivo legible en español y actualiza el registro en `historial_envios` al estado `REBOTADO`:
   - `5.1.1` / *User unknown* → **"El correo no existe: La cuenta fue eliminada o está mal escrita"**
   - `5.2.2` / *Quota exceeded* → **"Buzón lleno: El destinatario no tiene espacio disponible para recibir correos"**
   - `5.1.2` / *NXDOMAIN* → **"Dominio inexistente: El dominio de la empresa (@...) ya no existe o no tiene servidor de correo"**
   - `5.7.1` / *Blocked / Policy* → **"Rechazado por servidor destino: El firewall o filtro de seguridad de su empresa bloqueó el correo"**
   - `5.2.1` / *Disabled* → **"Cuenta inactiva: El buzón del destinatario está temporalmente deshabilitado"**
   - `4.4.x` / *Timeout* → **"Servidor destino no responde: El servidor de correo de la empresa estuvo caído o sin conexión"**

---

## 🗄 Esquema de Base de Datos (PostgreSQL)

El archivo [`db.js`](backend/src/config/db.js) inicializa automáticamente las siguientes tablas e índices al arrancar el servidor:

| Tabla | Descripción | Columnas Principales |
| :--- | :--- | :--- |
| **`contactos`** | Directorio activo de destinatarios. | `id`, `nombre`, `email` (`UNIQUE`), `fecha_registro` |
| **`cola_campanas`** | Cabecera de cada campaña creada. | `id`, `subject`, `base_html`, `mensaje`, `html_content`, `total`, `enviados`, `errores`, `estado` (`ACTIVA`, `COMPLETADA`, `CANCELADA`), `fecha_creacion` |
| **`cola_destinatarios`** | Cola individual de destinatarios por campaña. | `id`, `campana_id` (`FK -> cola_campanas`), `email`, `nombre`, `estado` (`PENDIENTE`, `ENVIADO`, `OMITIDO`, `ERROR`), `detalle`, `fecha_procesado` |
| **`historial_envios`** | Bitácora histórica de entregas y rebotes. | `id`, `campana`, `nombre`, `email`, `estado` (`ENVIADO`, `FALLÓ`, `REBOTADO`), `detalle`, `fecha` |
| **`clicks`** | Registro de interacciones reales en enlaces. | `id`, `email`, `original_url`, `campana`, `nombre_enlace`, `fecha` |
| **`bajas`** | Lista de exclusión por desuscripción. | `id`, `email` (`UNIQUE`), `campana`, `fecha` |

---

## 🔌 Referencia de la API

### Rutas Públicas
| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `GET` | `/track` | Registra el clic (si no es bot) y redirige a la URL original (`?url=&email=&campana=&nombre_enlace=`). |
| `GET` | `/unsubscribe` | Da de baja al correo (`?email=&campana=`) y muestra pantalla HTML de confirmación. |
| `POST` | `/unsubscribe` | Endpoint RFC 8058 One-Click Unsubscribe para clientes de correo. |
| `GET` | `/api/stats` | Devuelve el conteo de clics agrupado por campaña y URL original. |
| `GET` | `/api/clicks-detail` | Devuelve el listado detallado de cada clic con fecha, nombre del contacto, correo, campaña y enlace. |
| `POST` | `/api/verify-admin` | Valida si una clave coincide con `ADMIN_SECRET` (`{ "key": "..." }`). |

### Rutas Protegidas (Requieren header `x-admin-key`)
| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `GET` | `/api/contactos` | Lista todos los contactos ordenados alfabéticamente por nombre. |
| `POST` | `/api/contactos-bulk` | Importa o actualiza (`UPSERT`) un arreglo de contactos (`{ "contactos": [{ "nombre", "email" }] }`). |
| `DELETE` | `/api/contactos/:email` | Elimina un contacto específico por su dirección de correo. |
| `POST` | `/api/send-background` | Registra una nueva campaña y sus destinatarios en la cola e inicia el worker en segundo plano. |
| `GET` | `/api/status-envio` | Devuelve el estado en tiempo real de la campaña activa (`total`, `enviados`, `errores`, `log`). |
| `POST` | `/api/cancelar-envio` | Solicita la detención segura de la campaña activa tras finalizar el correo en curso. |
| `GET` | `/api/reporte-envios` | Sincroniza rebotes por IMAP y descarga un archivo CSV con los últimos 5,000 registros de envío. |

---

## 🖥️ Interfaz de Usuario y Modo Administrador

La aplicación cuenta con tres vistas principales accesibles desde la barra lateral:

1. **Dashboard Visual (Público):**
   - Selector de filtro global por campaña o vista histórica acumulada.
   - Tarjetas de resumen KPI: *Clics Totales*, *Campañas con Tráfico* y *Director / Enlace más visto*.
   - Gráfico de barras horizontal (*Top 7 enlaces más visitados*) y gráfico circular de distribución de tráfico por campaña.
2. **Tablas de Datos (Público):**
   - **Resumen por Campaña:** Tabla desplegable (acordeón) que muestra el total de clics por campaña y desglosa cuántos clics tuvo cada URL.
   - **Detalle por Usuario:** Registro cronológico con buscador en tiempo real por nombre, correo o enlace, incluyendo inferencia automática de nombre a partir del correo cuando el contacto no tiene nombre registrado.
   - Botón **Exportar Vista** que genera un archivo Excel (`.xlsx`) con pestañas individuales por campaña.
3. **Nueva Campaña (Modo Administrador Oculto):**
   - Para proteger la herramienta frente a visitantes externos, el módulo de envío permanece oculto por defecto.
   - **Cómo desbloquear el Modo Admin:**
     - Haciendo **5 clics rápidos consecutivos** sobre el logo **"MailingPro"** en la esquina superior izquierda, o
     - Presionando el atajo de teclado **`Ctrl + Shift + M`**.
   - Se abrirá un modal solicitando la clave configurada en `ADMIN_SECRET`. Una vez validada, se almacena en `localStorage` (`fertil_admin_key`) y habilita el formulario de campaña, el gestor de contactos y la exportación del reporte profesional de envíos y rebotes.

---

## 🔐 Variables de Entorno

Crea un archivo `.env` dentro de la carpeta `backend/` (`backend/.env`) con las siguientes variables:

```env
# Puerto del servidor Express (por defecto 3000)
PORT=3000

# Cadena de conexión a PostgreSQL
DATABASE_URL=postgresql://usuario:password@localhost:5432/mailing_db

# Credenciales SMTP / IMAP de Gmail o Google Workspace (Usar Contraseña de Aplicación de 16 caracteres)
EMAIL_USER=tu_correo@tudominio.com
EMAIL_PASS=xxxx xxxx xxxx xxxx

# Nombre visible del remitente en los correos y página de baja
SENDER_NAME=FERTIL

# URL pública base del servidor (usada para construir los enlaces de /track y /unsubscribe)
BASE_URL=https://tu-dominio-o-servidor.com

# Clave secreta para desbloquear el Modo Administrador en el Frontend (por defecto: fertil2026)
ADMIN_SECRET=tu_clave_secreta_admin
```

> **Nota para Gmail / Google Workspace:** `EMAIL_PASS` debe ser una **Contraseña de Aplicación** generada desde la configuración de seguridad de la cuenta de Google (requiere verificación en 2 pasos activa) y la cuenta debe tener habilitado el acceso **IMAP** para la lectura de rebotes.

---

## 💻 Instalación y Ejecución

### 1. Producción / Despliegue Unificado (VPS, Render, Railway)

Desde la raíz del repositorio, ejecuta:

```bash
# 1. Instalar dependencias de backend y frontend, y compilar el build de React en frontend/dist
npm run build

# 2. Iniciar el servidor Express (sirve tanto la API como el frontend compilado)
npm start
```

### 2. Entorno de Desarrollo Local

Si deseas trabajar con recarga en caliente (*Hot Module Replacement*) en el frontend:

```bash
# Terminal 1: Iniciar el Backend en el puerto 3000
cd backend
npm install
node server.js

# Terminal 2: Iniciar el servidor de desarrollo de Vite (con proxy a :3000)
cd frontend
npm install
npm run dev
```
