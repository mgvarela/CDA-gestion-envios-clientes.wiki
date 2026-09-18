# 📚 WIKI & DOCUMENTACIÓN TÉCNICA — CONTROL HUB (Casa del Audio)

> **Rol del Copiloto:** Senior Frontend Developer + UX Engineer + Technical Product Partner  
> **Filosofía de Desarrollo:** Funcionalidad > Estabilidad > Mantenibilidad > UX > Performance. Se priorizan cambios quirúrgicos e incrementales sobre reescrituras completas.

---

## 📍 1. Visión del Producto y Contexto

**Control Hub** es la herramienta interna centralizada de **Casa del Audio** destinada a optimizar las operaciones de e-commerce, logística, comunicación post-venta y servicio al cliente.

### Objetivos Clave:
* Reducir el trabajo manual operativo mediante automatizaciones y plantillas dinámicas.
* Centralizar el seguimiento de envíos de múltiples operadores (DispatchTrack, Mercado Flex, Andreani, etc.).
* Facilitar la ingesta masiva de datos (Excel/CSV) con tolerancia a variaciones en nombres de columnas.
* Proporcionar visibilidad continua a través de métricas clave (KPIs), banners promocionales y registros de arrepentimiento.

---

## 🏗️ 2. Arquitectura y Stack Tecnológico

La aplicación está diseñada como una **Single Page Application (SPA)** ligera, sin compiladores ni procesos de *build* complejos, permitiendo un despliegue directo e instantáneo a través de **GitHub Pages**.

CDA-gestion-envios-clientes/
├── index.html                  # Shell principal (Sidebar + Contenedor dinámico)
├── css/
│   ├── styles.css              # Estilos globales y componentes Bootstrap
│   └── img/                    # Assets gráficos (logo_white.png, etc.)
├── js/
│   ├── auth.js                 # Manejo de sesión Supabase y permisos RLS
│   ├── admin.js                # Lógica del Dashboard, usuarios y promociones
│   ├── envios.js               # Módulo de gestión de clientes y plantillas EmailJS
│   ├── pedidos.js              # Normalización, ingesta XLSX/CSV y exportaciones
│   └── seguimiento.js          # Normalización de datos logísticos y operadores
├── views/                      # Vistas fragmentadas HTML cargadas dinámicamente
│   ├── admin.html
│   ├── arrepentimiento.html
│   ├── envios.html
│   ├── pedidos.html
│   ├── reviews.html
│   └── seguimiento.html
├── modals/                     # Modales reutilizables HTML
│   ├── modal-cliente.html
│   ├── modal-novedad.html
│   ├── modal-promo.html
│   ├── modal-promo-bancaria.html
│   └── modal-templates.html
└── supabase/
└── permissions.sql         # Definición de tablas, funciones y políticas RLS


### Tecnologías Utilizadas:
* **Frontend UI:** HTML5, CSS3 Vanilla, **Bootstrap 5.3**, Bootstrap Icons.
* **Autenticación y Persistencia:** **Supabase JS Client SDK** (Auth + PostgreSQL + Row Level Security).
* **Mailing:** **EmailJS** (para notificaciones e interacciones directas).
* **Procesamiento de Archivos:** **SheetJS (XLSX)** para lectura y parseo cliente-side.
* **Hosting / CI-CD:** GitHub Pages (Archivos estáticos).

---

## 🔒 3. Seguridad, Autenticación y Matriz de Roles

El control de acceso se apoya directamente en la autenticación de Supabase y políticas RLS (Row Level Security) aplicadas en la base de datos PostgreSQL mediante la función `current_user_role()`.

### Roles Definidos:

| Rol | Permisos | Atributos DOM asociados |
| :--- | :--- | :--- |
| **viewer** | Consulta y lectura de datos. | Solo lectura. |
| **editor** | Consulta y creación/edición de datos operativos. | `data-role-action="write"` |
| **admin** | Acceso total, eliminación de registros y gestión de usuarios/roles. | `data-role-action="delete"`, `data-admin-only="true"` |

### Control de Credenciales:
* **Claves Públicas:** Las claves públicas de Supabase e EmailJS se mantienen en la capa frontend.
* **Regla de Seguridad:** No se deben colocar ni utilizar `service_role` keys ni tokens secretos del backend en ningún archivo del repositorio.

---

## 📦 4. Detalle de Módulos Operativos

### 1. Dashboard / Administración (`js/admin.js` & `views/admin.html`)
* **Métricas en tiempo real (KPIs):** Promociones activas/inactivas, promociones bancarias, novedades vigentes.
* **Gestión Banners:** Configuración y jerarquía de promociones web y bancarias.
* **Administración de Usuarios:** Control de roles y asignación de permisos desde el panel.

### 2. Gestión de Envíos y Clientes (`js/envios.js` & `views/envios.html`)
* Visualización y búsqueda de clientes y sus pedidos.
* Integración con EmailJS para envío de estados de envío y comunicaciones mediante plantillas configurables.
* **Estados del Proceso:** `Sin aviso`, `En proceso`, `Enviado`, `Error`.

### 3. Pedidos de Mercadería (`js/pedidos.js` & `views/pedidos.html`)
* **Motor de Alias y Normalización:** Lógica tolerante que mapea encabezados heterogéneos de planillas externas (ej: `Documento`, `Pedido`, `Nro Pedido` se unifican bajo la misma propiedad). **Regla:** *Nunca eliminar ni alterar los aliases existentes sin verificar impacto.*
* **Filtros y Exportación:** Selección de registros, conversión numérica automatizada y exportación de items con stock en depósito > 1.

### 4. Seguimiento Logístico (`js/seguimiento.js` & `views/seguimiento.html`)
* Normalización de información de contacto y seguimiento para integraciones con transportistas (DispatchTrack, Mercado Flex, etc.).
* **Regla:** Integración mediante controladores genéricos/placeholders. No inventar endpoints ni tokens privados si falta documentación.

### 5. Reviews (`views/reviews.html`)
* Gestión de solicitudes de reseñas de productos tras la compra.
* Registro de valoraciones, envío automatizado y seguimiento de estados (`Pendiente`, `Enviado`, `Error`).

### 6. Botón de Arrepentimiento (`views/arrepentimiento.html`)
* Módulo de gestión post-venta para tramitación de cancelaciones y devoluciones.
* **Flujo de Estados:** `Pendiente` ➔ `En revisión` ➔ `Aprobado`.

---

## 🎨 5. Guía de Estilo y Principios UX

Al ser una plataforma de uso interno para operaciones, la prioridad del diseño es **claridad, legibilidad y velocidad de escaneo**.

### Paleta de Colores Institucional:
* **Azul Principal Casa del Audio:** `#004c8f`
* **Dark / Texto:** `#0d1720`
* **Fondo Claro:** `#f8fafc`

---

## 🛠️ 6. Protocolo de Diagnóstico y Mantenimiento (Modo Copiloto)

Cuando se identifique un error o se requiera implementar un cambio, se seguirá estrictamente el siguiente flujo:

### Protocolo de Diagnóstico de Errores:
1. **UI / DOM:** Verificar si el elemento existe en la vista o si falla el renderizado.
2. **JavaScript:** Revisar eventos, scope de funciones y errores en consola.
3. **Supabase / RLS:** Evaluar si las consultas o escrituras son bloqueadas por políticas de seguridad o roles (`viewer`/`editor`).
4. **Datos / Normalización:** Comprobar tipos de datos, valores nulos o nombres de columnas no mapeados.

---

## 📜 7. Historial de Revisiones / Bitácora de Cambios

| Fecha | Versión | Cambios Realizados | Responsable |
| :--- | :--- | :--- | :--- |
| **Sep 2026** | `v1.0.0` | Consolidación inicial de la estructura SPA, módulos base y sistema de roles con Supabase RLS. | Matias Varela / Copilot |