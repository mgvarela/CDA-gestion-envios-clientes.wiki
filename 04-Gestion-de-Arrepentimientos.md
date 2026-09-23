# Gestión de arrepentimientos

Este módulo centraliza las cancelaciones de compra, devoluciones físicas en tienda y derivaciones al sector de facturación (Caja).

## Ingreso de Solicitudes
1. **Alta Manual:** Desde el botón "Nuevo Ingreso" completando el formulario.
2. **Importación Masiva:** Subiendo un archivo CSV/Excel para cargar múltiples solicitudes a la vez.

## Flujos Operativos y Estados

### 1. Estados Iniciales
Al registrar un arrepentimiento, el operador debe asignarle un Estado Inicial:
* `Devuelve Sucursal`
* `Aviso Transferencia`
* `Reembolso / anulacion Automatica`
* `Retiro en domicilio`
* `Enviado a Caja` *(Nota: este estado usa obligatoriamente el template fijo `arrepentimiento_caja`)*.

### 2. Flujo de Devolución en Sucursal
1. El estado es **`Devuelve Sucursal`**. Se envía un correo únicamente al cliente indicando los pasos y se habilita el selector de sucursales.
2. El operador cambia el estado a **`Avisar a Sucursal`**. Se envía el correo interno a la tienda elegida (solo a sucursales con email válido).
3. El sistema cambia automáticamente el estado a **`En espera de respuesta`** hasta que la sucursal confirme la recepción.

### 3. Flujo de Reembolsos Directos
Para los casos iniciados como **`Aviso Transferencia`** o **`Reembolso / anulacion Automatica`**, el sistema transiciona automáticamente a **`En espera de respuesta`** inmediatamente después de enviar el correo de aviso al cliente.

### 4. Estados de Notificación (Intermedios)
Son estados informativos donde el sistema asume que la comunicación ya se realizó. **No disparan correos automáticos:**
* `Notificado cliente`
* `Notificada Sucursal`
* `Pendiente de Caja`

> ⚠️ **Control de Plantillas:** Si el operador intenta enviar correos sobre un "Estado Pedido" que no tiene una plantilla específica activa asociada, el sistema bloqueará la acción y mostrará una advertencia.

## Acciones Finales
* **Cierre:** El estado `Cerrado` debe seleccionarse manualmente. La solicitud se archiva, se elimina de la lista activa y se envía a Google Sheets. No envía correos adicionales.
* **Exportación y Logs:** Los administradores pueden exportar los registros seleccionados y acceder a un log de errores detallado (Auditoría de fallos de EmailJS o base de datos).