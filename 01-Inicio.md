# Inicio

## Propósito del sistema
Control Hub es una Single Page Application (SPA) interna desarrollada para Casa del Audio. Su objetivo principal es centralizar y agilizar la gestión operativa, logística y post-venta de los clientes, unificando el seguimiento de envíos, devoluciones y comunicaciones en una sola herramienta.

## Módulos disponibles
El sistema se divide en las siguientes áreas de trabajo:
* **Gestión de envíos:** Control de estados logísticos y comunicación con clientes.
* **Pedidos de mercadería:** Procesamiento de planillas operativas y stock.
* **Arrepentimientos:** Gestión de solicitudes de cancelación, devoluciones físicas y derivaciones a Caja.
* **Plantillas (Templates):** Administración de los correos automatizados mediante EmailJS.

## Roles y Permisos
El acceso a las funciones del sistema está restringido según el nivel de autorización del usuario:

| Rol | Nivel de Acceso | Capacidad Operativa |
| :--- | :--- | :--- |
| **Viewer** | Lectura | Solo puede visualizar y consultar información en los distintos módulos. No puede modificar estados ni enviar correos. |
| **Editor** | Lectura y Escritura | Puede consultar datos, procesar solicitudes, cambiar estados y ejecutar el envío de comunicaciones. |
| **Admin** | Control Total | Posee los mismos permisos que el editor, sumado a la capacidad de eliminar registros, ver logs de errores y administrar perfiles de usuario. |