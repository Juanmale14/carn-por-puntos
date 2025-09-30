-----

## README para "Gestión del Carné de Convivencia"

### 📚 Gestión del Carné de Convivencia

Aplicación web minimalista y autocontenida para la gestión y registro de las incidencias de convivencia (suma o resta de puntos) de alumnos por grupo. Desarrollada en un único archivo HTML con JavaScript y CSS internos, utilizando `localStorage` para la persistencia de datos.

-----

### 🚀 Funcionalidades Principales

  * **Registro de Incidencias:** Botones claros para "Sumar Puntos" o "Restar Puntos", mostrando el formulario correspondiente de forma dinámica.
  * **Gestión de Datos:** Utiliza el **`localStorage`** del navegador para guardar las incidencias registradas, garantizando que los datos persistan entre sesiones.
  * **Visualización de Resumen:** Pestaña de resumen que muestra todas las incidencias guardadas en formato de tabla.
  * **Exportación de Datos:**
      * **Exportar en Excel/CSV:** Genera un archivo `.csv` descargable con todos los datos.
      * **Exportar en PDF:** Utiliza la librería **`jsPDF`** (cargada vía CDN) para generar un documento PDF con un resumen formateado de las incidencias.
  * **Limpieza de Datos:** Botón para eliminar todas las incidencias de forma segura (limpiando el `localStorage`).

-----

### 💻 Estructura del Proyecto

El proyecto se compone de un **único archivo** `index.html` que contiene toda la lógica de la aplicación:

| Archivo | Descripción |
| :--- | :--- |
| **`index.html`** | Archivo principal. Contiene la estructura HTML, el **CSS interno** (`<style>`) para un diseño colorido e intuitivo, y todo el **JavaScript interno** (`<script>`) para la lógica de las pestañas, formularios, `localStorage` y exportación. |

-----

### 🛠️ Tecnologías Utilizadas

  * **HTML5:** Estructura de la aplicación.
  * **CSS3:** Estilos internos para un diseño responsivo, colorido (degradados, Flexbox/Grid) y funcional.
  * **JavaScript (ES6+):** Lógica principal, manejo del DOM, gestión de eventos, y la persistencia de datos con **`localStorage`**.
  * **jsPDF (v2.5.1):** Librería externa (cargada vía CDN) para la generación de archivos PDF.

-----

### ⚙️ Instalación y Ejecución

Dado que es un archivo **autocontenido** sin dependencias de servidor:

1.  **Clonar el repositorio:**
    ```bash
    git clone https://github.com/tu-usuario/gestion-carne-convivencia.git
    ```
2.  **Abrir el archivo:** Simplemente abre el archivo `index.html` en cualquier navegador web moderno (Chrome, Firefox, Edge, etc.).

La aplicación se ejecutará directamente en el navegador, utilizando el `localStorage` para almacenar la información localmente.

-----

### 🗺️ Guía de Uso

1.  **Pestaña "Incidencia de Convivencia":**

      * Clic en **"Sumar puntos"** o **"Restar puntos"** para mostrar el formulario correspondiente.
      * Rellena los menús desplegables (Grupo, Alumna/o, Puntos) y el cuadro de texto (Motivo).
      * Clic en **"GUARDAR INCIDENCIA"** para almacenar el registro en el navegador.

2.  **Pestaña "Resumen y Exportación":**

      * Muestra una tabla con todas las incidencias guardadas.
      * **"Exportar en Excel/CSV"**: Descarga los datos como un archivo CSV.
      * **"Exportar en PDF"**: Descarga los datos en formato PDF.
      * **"LIMPIAR DATOS"**: Elimina permanentemente todos los registros guardados en `localStorage`.

-----

### 🤝 Contribuciones

Si deseas mejorar la aplicación, añadir nuevas funcionalidades o corregir errores, ¡eres bienvenido/a\!

1.  Haz un Fork del repositorio.
2.  Crea una nueva rama (`git checkout -b feature/mejora-x`).
3.  Realiza tus cambios y haz commit (`git commit -m 'feat: añade mejora x'`).
4.  Empuja la rama (`git push origin feature/mejora-x`).
5.  Abre un Pull Request.