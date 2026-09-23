# Gestión de plantillas

## Campos de la plantilla
Cada plantilla de correo debe configurarse con los siguientes parámetros:
* **ID interno:** Identificador único[cite: 1].
* **Asunto:** Título del correo a enviar[cite: 1].
* **Cuerpo:** Contenido del mensaje[cite: 1].
* **Módulo:** Área operativa donde estará disponible la plantilla[cite: 1].
* **Estado:** Estado del proceso con el que se relaciona la plantilla[cite: 1].
* **Activa:** Control para habilitar o deshabilitar su uso[cite: 1].

## Visibilidad y asignación
1. En los menús desplegables del sistema, los selectores muestran únicamente el ID interno de la plantilla[cite: 1].
2. Una plantilla solo se visualiza si su módulo coincide con el módulo en el que se encuentra el usuario, o si su módulo está definido como `todos`[cite: 1].
3. Los módulos válidos son exclusivamente: `arrepentimiento`, `envios`, `pedidos` y `todos`[cite: 1].

## Variables dinámicas
Las siguientes variables están disponibles para personalizar automáticamente los correos:
| Variable | Descripción |
| :--- | :--- |
| `{{cliente_nombre}}` | Nombre del cliente[cite: 1]. |
| `{{cliente_dni}}` | Documento del cliente[cite: 1]. |
| `{{cliente_telefono}}` | Teléfono de contacto[cite: 1]. |
| `{{cliente_email}}` | Correo electrónico del cliente[cite: 1]. |
| `{{numero_orden}}` | Número del pedido[cite: 1]. |
| `{{motivo}}` | Razón de la gestión[cite: 1]. |
| `{{otro}}` | Detalle secundario[cite: 1]. |
| `{{comentario}}` | Observaciones internas[cite: 1]. |
| `{{monto_devolver}}` | Dinero a reembolsar[cite: 1]. |
| `{{canal}}` | Vía de compra[cite: 1]. |
| `{{estado}}` | Estado actual de la gestión[cite: 1]. |
| `{{sucursal}}` | Tienda asignada[cite: 1]. |