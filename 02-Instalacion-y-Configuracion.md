# Instalación y configuración

## Entorno de Ejecución
El proyecto está desarrollado con una arquitectura estática (HTML, CSS y JavaScript Vanilla), por lo que no requiere de un servidor backend complejo ni procesos de *build* (como Node.js o Webpack).

### Pasos para ejecución local:
1. Clonar o descargar el repositorio `CDA-gestion-envios-clientes`.
2. Abrir directamente el archivo `index.html` en cualquier navegador web moderno.
3. *Alternativa recomendada:* Utilizar la extensión **Live Server** en Visual Studio Code para habilitar la recarga automática durante el desarrollo.

## Configuración de Servicios Externos
Control Hub depende de dos plataformas externas para funcionar:
1. **Supabase:** Actúa como motor de base de datos (PostgreSQL) y gestor de autenticación de usuarios.
2. **EmailJS:** Motor utilizado para el envío de correos electrónicos transaccionales sin necesidad de un backend propio.

> ⚠️ **ADVERTENCIA DE SEGURIDAD CRÍTICA**
> El código fuente expone únicamente las claves públicas necesarias para el frontend. **Bajo ninguna circunstancia** se deben incluir, publicar o comitear claves privadas, tokens secretos o la clave `service_role` de Supabase en este repositorio.