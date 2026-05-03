 Infografía Interactiva: Evolución de la Acuicultura (Trucha Arcoíris 2024)

Una visualización de datos moderna, académica e interactiva construida con un enfoque de Revelación Progresiva. Este proyecto está diseñado para mostrar datos complejos sobre la producción, densidad, biología y valor económico de la trucha arcoíris, revelando gráficos detallados únicamente cuando el usuario interactúa con los elementos.

✨ Características Principales

Diseño Limpio y Minimalista: Estética científica con temática oscura (dark theme) que resalta los datos sin abrumar al usuario.

Revelación Progresiva (Hover Effects): El contenido profundo y las gráficas complejas se mantienen ocultas en el estado inicial y se revelan mediante una sombra interior interactiva.

Micro-interacciones: Efectos holográficos sutiles en las tarjetas y animaciones fluidas al pasar el cursor.

Gráficos SVG Animados: Integración de gráficos de barras, líneas de tendencia, histogramas y gráficos circulares que se animan secuencialmente mediante CSS.

Totalmente Responsivo: Diseño Mobile First utilizando CSS Grid y Flexbox para adaptarse a cualquier tamaño de pantalla.

🛠️ Tecnologías Utilizadas

Este proyecto ha sido desarrollado evitando frameworks pesados (como Bootstrap o Tailwind) para garantizar el máximo rendimiento:

HTML5 Semántico: Estructuración accesible y lógica del contenido.

CSS3 Puro (Vanilla CSS): Uso de variables nativas, CSS Grid, Flexbox, pseudo-elementos (::before), y animaciones @keyframes.

SVG Integrado (Inline SVG): Iconos vectoriales y gráficos creados directamente en el código para evitar latencia de red y permitir estilización dinámica mediante CSS.

Vanilla JavaScript: Script ligero preparado (fetch) para futuras integraciones con fuentes de datos externas (.json o .csv).

📁 Estructura del Proyecto

Aunque todo el código funcional (HTML, CSS, JS y SVG) está empaquetado y optimizado en un solo archivo para facilitar su portabilidad, la estructura conceptual del proyecto es la siguiente:

/
├── index.html          # Archivo principal (Contiene estructura, estilos, scripts y SVGs)
├── README.md           # Este archivo de documentación
└── data/               # (Opcional/Futuro) Directorio para almacenar archivos de datos
    └── stats.json      # Archivo JSON comentado en el código para inyección dinámica


🚀 Cómo Visualizar Localmente

Visualizar este proyecto es extremadamente sencillo ya que no requiere dependencias de npm ni procesos de compilación (build steps):

Opción 1: Apertura Directa (Recomendado)

Descarga o clona este repositorio en tu computadora.

Navega hasta la carpeta del proyecto.

Haz doble clic en el archivo index.html.

El archivo se abrirá automáticamente en tu navegador web predeterminado (Chrome, Firefox, Safari, Edge).

Opción 2: Usando un Servidor Local (Para pruebas con datos externos)

Si en el futuro decides activar la función fetch en el código JavaScript para cargar datos desde un archivo .json externo, necesitarás un servidor local para evitar errores de políticas CORS:

Abre el proyecto en un editor de código como Visual Studio Code.

Instala la extensión Live Server.

Haz clic derecho sobre el archivo index.html y selecciona "Open with Live Server".

El proyecto se abrirá en http://127.0.0.1:5500/index.html.

🎨 Paleta de Colores Científica

Color

Uso

Hexadecimal

Principal

Encabezados, bases oscuras

#005F73

Secundario

Fondos, interacciones hover

#0A9396

Acento

Bordes, iconos activos, textos destacados

#94D2BD

Oscuro

Fondo general de la página

#001219

👨‍💻 Créditos

Diseño y Desarrollo: Jheremy Danny Atarama Anampa.

Fuentes de Datos: FAO (2024). Perspectivas de la Acuicultura Mundial.