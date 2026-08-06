

# OpenManus-UI

Bienvenido a OpenManus-UI, una interfaz web moderna y responsiva diseñada para dar soporte a [OpenManus](https://github.com/FoundationAgents/OpenManus). Desarrollada con Bootstrap y JavaScript puro utilizando Server-Sent Events (SSE), OpenManus-UI ofrece una interfaz intuitiva para que los usuarios interactúen con la plataforma OpenManus.

## Descripción general

OpenManus-UI es un proyecto de código abierto diseñado para mejorar la funcionalidad de [OpenManus](https://github.com/FoundationAgents/OpenManus) al ofrecer una interfaz web elegante y fácil de usar. Soporta características como la recarga de datos del historial de chat y cuenta con un diseño contemporáneo, lo que facilita su navegación y uso tanto para desarrolladores como para usuarios finales.

## Características

- **Diseño responsivo**: Construido con Bootstrap para un enfoque priorizado para móviles y compatibilidad en todos los tamaños de dispositivo.
- **Actualizaciones en tiempo real**: Utiliza Server-Sent Events (SSE) para la transmisión y actualización de datos en tiempo real.
- **Historial de chat**: Permite recargar y ver los datos del historial de chat de manera fluida.
- **Diseño moderno**: Interfaz de usuario limpia, intuitiva y moderna para mejorar la experiencia del usuario.
- **JavaScript puro**: Ligero y rápido, sin dependencias pesadas además de Bootstrap.

<div align="center" style="display: flex; gap: 20px;">
    <img src="assets/screenshot.png" alt="OpenManus-UI" />
</div>

## Instalación

1. Clona el repositorio en tu máquina local:

   ```bash
   git clone https://github.com/aliasmaya/openmanus-ui.git
   ```

2. Copia "static", "templates" y "app.py" a tu proyecto OpenManus

## Uso

Para iniciar OpenManus-UI, ejecuta el siguiente comando en tu proyecto OpenManus:

```bash
python app.py
```

Abre tu navegador web y navega a `http://localhost:5172` (o el puerto especificado en tu configuración). Deberías ver la interfaz de OpenManus-UI, lista para interactuar con el backend de OpenManus.

## Licencia

Este proyecto está licenciado bajo la Licencia MIT - consulta el archivo [LICENSE](LICENSE) para más detalles.

## Agradecimientos

- Agradecimiento a [OpenManus](https://github.com/FoundationAgents/OpenManus) y a la comunidad por su apoyo y colaboración.
