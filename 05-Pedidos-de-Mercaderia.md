# Pedidos de mercadería

Módulo enfocado en el procesamiento de planillas operativas para coordinar el movimiento físico de la mercadería.

## Flujo de Trabajo
1. **Importación de Datos:** Se cargan los registros arrastrando un archivo Excel o CSV al sistema.
2. **Gestión Masiva:** Permite seleccionar múltiples filas (o todas) para cambiarles el estado logístico o asignarles una plantilla de comunicación en bloque.
3. **Comunicación:** El disparo de los correos puede realizarse de a un pedido (individual) o de forma masiva (por selección).

## Exportación de Stock
El módulo cuenta con una función específica de filtrado y exportación. Al utilizarla, el sistema procesará los registros en pantalla y generará un archivo descargable que incluirá **únicamente los productos que posean un stock en depósito superior a 1 unidad**.