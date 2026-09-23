# Gestión de plantillas

El módulo de plantillas administra los mensajes preconfigurados que se envían a través de EmailJS. 

## Estructura de una Plantilla
Al crear o editar una plantilla, se deben completar los siguientes campos:
* **ID interno:** El identificador exacto configurado en el dashboard de EmailJS (ej. `template_xyz123`). *Nota: Los selectores operativos del sistema solo mostrarán este ID interno.*
* **Asunto:** El título del correo electrónico.
* **Cuerpo:** El texto del mensaje.
* **Módulo:** El área del sistema donde esta plantilla debe estar disponible.
* **Estado:** El estado operativo que dispara automáticamente la sugerencia de esta plantilla.
* **Activa:** Un interruptor (switch) para habilitar o deshabilitar la plantilla sin tener que borrarla.

## Reglas de Visibilidad
Para mantener la interfaz limpia, las plantillas se filtran automáticamente:
* Una plantilla **solo es visible** en los selectores si su *Módulo* coincide con la pantalla actual del operador.
* Los módulos válidos son: `arrepentimiento`, `envios`, `pedidos` o `todos` (visible en cualquier parte del sistema).
* Solo las plantillas marcadas como **Activas** aparecerán en los menús operativos. Las inactivas permanecerán en el panel de administración para futuras reactivaciones.

## Variables Dinámicas Disponibles
Al redactar el cuerpo de la plantilla en EmailJS, puedes utilizar las siguientes variables para que el sistema inyecte los datos reales del pedido:

| Variable | Descripción |
| :--- | :--- |
| `{{cliente_nombre}}` | Nombre y apellido del cliente. |
| `{{cliente_dni}}` | Documento del cliente. |
| `{{cliente_telefono}}` | Teléfono de contacto. |
| `{{cliente_email}}` | Correo electrónico del cliente. |
| `{{numero_orden}}` | Número identificador del pedido. |
| `{{motivo}}` | Razón principal de la gestión. |
| `{{otro}}` | Detalle adicional especificado. |
| `{{comentario}}` | Observaciones internas del operador. |
| `{{monto_devolver}}` | Importe a reembolsar (exclusivo para Caja). |
| `{{canal}}` | Canal de venta (Web, Mercado Libre, etc.). |
| `{{estado}}` | Estado actual de la solicitud. |
| `{{sucursal}}` | Sucursal asignada para la devolución. |