# El catálogo de Netflix en cifras — Proyecto Final de Minería de Datos

Página web estática desarrollada únicamente con **HTML5** y **CSS3** que integra de forma interactiva un dashboard publicado en **Tableau Public** para analizar la composición del catálogo de Netflix.

## ¿Cómo funciona?

1. **Interfaz web (`index.html` y `styles.css`)**:
   - Presenta una vista de dos columnas con diseño responsivo y paleta sincronizada con las visualizaciones (`#f5f5f5`, `#221f1f`, `#e15759` y `#4e79a7`).
   - En la barra lateral izquierda muestra un resumen con las cifras clave del conjunto de datos:
     - **6,234** títulos analizados
     - **68 % · 32 %** proporción entre películas (`4,265`) y series (`1,969`)
     - **Dramas** como categoría principal (`1,077` títulos)
2. **Dashboard interactivo de Tableau Public**:
   - En el panel derecho se incrusta directamente el libro de trabajo de Tableau Public mediante su API de inserción (`viz_v1.js`), permitiendo explorar e interactuar con tres visualizaciones:
     - **Películas vs Series**: comparación de volumen por tipo de contenido.
     - **Top 10 Directores**: directores con mayor cantidad de títulos en el catálogo.
     - **Top 5 Categorías Principales**: distribución de los géneros más frecuentes.

## Estructura del proyecto

```text
├── index.html   # Estructura HTML5 y código de inserción de Tableau Public
├── styles.css   # Estilos CSS3 responsivos (diseño de dos columnas y tarjetas KPI)
└── README.md    # Documentación del proyecto
```

## Cómo visualizarlo

1. Descarga o clona este repositorio.
2. Abre el archivo `index.html` directamente en cualquier navegador web moderno (requiere conexión a internet para cargar el dashboard desde Tableau Public).
3. También puedes publicarlo fácilmente activando **GitHub Pages** desde la configuración del repositorio.

## Enlace al dashboard

- [Ver visualización en Tableau Public](https://public.tableau.com/views/DashboardNeflix_17970964309210/Dashboard)
