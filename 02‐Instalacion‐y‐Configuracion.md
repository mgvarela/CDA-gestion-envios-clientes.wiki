# Instalación y configuración

## Ejecución del proyecto
1. El proyecto está construido de forma estática[cite: 1]. 
2. Para inicializarlo localmente, basta con abrir el archivo `index.html` en el navegador o ejecutar la aplicación mediante Live Server[cite: 1].

## Configuración de servicios
La aplicación requiere la vinculación de dos plataformas externas:
* **Supabase:** Motor de base de datos y autenticación de usuarios[cite: 1].
* **EmailJS:** Plataforma utilizada para la gestión y envío de correos electrónicos transaccionales[cite: 1].

## Seguridad
* Las claves públicas necesarias para que los servicios frontend se comuniquen correctamente ya se encuentran configuradas[cite: 1].
* **Aclaración crítica:** Bajo ninguna circunstancia se deben publicar, exponer o inventar claves privadas, tokens secretos o service_role keys en el repositorio[cite: 1].