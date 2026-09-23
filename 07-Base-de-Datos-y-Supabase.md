# Base de datos y Supabase

La persistencia de datos y la seguridad de Control Hub están delegadas íntegramente en el proyecto de Supabase.

## Tablas Principales
* `profiles`: Almacena los roles y accesos de los usuarios autenticados.
* `templates`: Guarda la configuración de las plantillas de EmailJS.
* `arrepentimientos`: Registros del módulo de cancelaciones y devoluciones.
* `pedidos_mercaderia`: Historial de operaciones de stock.
* `clientes`: Base de datos de contactos para envíos.

## Políticas de Seguridad (RLS)
El proyecto utiliza *Row Level Security* (RLS) para proteger los datos. Si se despliega el proyecto en una nueva base de datos, es obligatorio ejecutar el archivo `supabase/permissions.sql` provisto en el código fuente para generar las tablas y asegurar los permisos correctos (`viewer`, `editor`, `admin`).

## Estructura de Estados (Tipos de Dato)
Los estados operativos de la aplicación (como "Devuelve Sucursal" o "En espera de respuesta") **se almacenan como campos de texto libre (`text`)**. 
* **Importante:** No es necesario crear migraciones de columnas ni tablas foráneas nuevas en Supabase cada vez que se inventa un estado logístico nuevo.

## Migración Histórica de Estados
Si se está actualizando la aplicación desde una versión anterior al nuevo flujo de sucursales, es necesario normalizar los estados antiguos.

Ejecutar el siguiente bloque en el **SQL Editor** de Supabase para pasar los registros históricos de "Notificado" a "En espera de respuesta":

```sql
-- Actualizar registros en la tabla de arrepentimientos
update public.arrepentimientos
set estado = 'En espera de respuesta'
where estado = 'Notificado';

-- Actualizar estados asociados en las plantillas existentes
update public.templates
set estado = 'En espera de respuesta'
where estado = 'Notificado';