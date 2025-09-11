⏰ CineClock - Reloj con integración IMDb

Aplicación móvil desarrollada en React Native que combina la funcionalidad de un reloj digital interactivo con información de películas y series obtenida desde la API de IMDb.

El objetivo es ofrecer una experiencia diferente donde, además de ver la hora en tiempo real, el usuario pueda descubrir recomendaciones de cine y televisión.

🚀 Características principales

📅 Reloj en tiempo real (formato 12h/24h).

🎬 Consumo de la API de IMDb para mostrar:

Películas populares.

Series en tendencia.

Detalles de cada título (sinopsis, puntuación, reparto principal).

🔍 Búsqueda de películas/series directamente desde la app.

⭐ Sección de favoritos para guardar contenido.

🎨 Interfaz minimalista y responsiva con estilos personalizables.

🛠️ Tecnologías utilizadas

React Native

Expo
 (para desarrollo rápido y testing)

Axios
 para consumo de la API

React Navigation
 para gestión de pantallas

IMDb API
 como fuente de datos

📂 Estructura del proyecto
cineclock/
├── src/
│   ├── components/       # Componentes reutilizables (Reloj, Card de películas, etc.)
│   ├── screens/          # Pantallas (Home, Detalles, Favoritos, Buscar)
│   ├── navigation/       # Configuración de navegación
│   ├── services/         # Lógica para consumir la API de IMDb
│   ├── utils/            # Funciones auxiliares (formatos de hora, etc.)
│   └── assets/           # Imágenes, íconos y fuentes
├── App.js
└── package.json

⚙️ Instalación y configuración

Clonar el repositorio:

git clone https://github.com/Alex2004d/Reloj.git
cd Reloj


Instalar dependencias:

npm install


o

yarn install


Configurar la API Key de IMDb:

Regístrate en IMDb API
 y genera tu API Key.

Crea un archivo .env en la raíz del proyecto:

IMDB_API_KEY=tu_api_key


Iniciar la aplicación:

npx expo start

📱 Funcionalidades futuras (Roadmap)

⏱️ Alarmas personalizadas vinculadas con recomendaciones de películas.

🌓 Modo oscuro / claro automático.

🌍 Soporte multi-idioma.

📌 Widgets para la pantalla de inicio del teléfono.

🤝 Contribución

Haz un fork del repositorio.

Crea una nueva rama:

git checkout -b feature/nueva-funcionalidad


Haz tus cambios y haz un commit:

git commit -m "Agregada nueva funcionalidad"


Haz un push a tu rama:

git push origin feature/nueva-funcionalidad


Abre un Pull Request.

📄 Licencia

Este proyecto está bajo la licencia MIT.