# 🥽 UASLP Campus Salinas (CARAO) - Visión 360

Recorrido virtual interactivo en 360 grados de la **Coordinación Académica Región Altiplano Oeste (CARAO)** de la Universidad Autónoma de San Luis Potosí (UASLP), campus Salinas. Esta aplicación está desarrollada exclusivamente para visores de realidad virtual **Meta Quest** y se distribuye como un paquete de instalación nativo.

---

## 🚀 Cómo Instalar y Ejecutar (Usuario Final)

Al ser una aplicación nativa para Meta Quest, no necesitas herramientas de desarrollo para probarla. Sigue estos pasos:

1.  **Descarga el instalador:** Ve a la sección de [Releases](https://github.com) de este repositorio y descarga el archivo `.apk` de la última versión disponible.
2.  **Instala en tus Meta Quest:** Transfiere el archivo `.apk` a tu visor utilizando herramientas de carga lateral autorizadas como **SideQuest** o **Meta Quest Developer Hub**.
3.  **Ejecuta la aplicación:** Ponte el visor, ve a tu biblioteca de aplicaciones, despliega el filtro de categorías en la esquina superior derecha y selecciona **"Orígenes desconocidos"** (Unknown Sources). Ahí encontrarás el recorrido virtual de la CARAO listo para iniciar.

---

## 🛠️ Tecnologías y Entorno de Desarrollo

Si eres desarrollador y deseas modificar o inspeccionar el proyecto, estas son las herramientas utilizadas:

*   **Motor de Desarrollo:** [OpenSpace3D](https://openspace3d.com) (Entorno de desarrollo colaborativo para proyectos AR/VR) en su versión 1.95 .
*   **Captura de Entorno:** Fotografías equirectangulares de alta resolución tomadas con cámara 360 profesional en el campus Salinas.
*   **Lenguaje de Programación:** Lenguaje **Scol** (utilizado internamente por el motor para la gestión de escenas y renderizado 3D).
*   **Plataforma Objetivo:** Ecosistema Meta Quest (Meta Quest 2, Meta Quest 3 y Meta Quest Pro).

---

## 📂 Estructura de Archivos del Proyecto

El código fuente del repositorio contiene los componentes nativos de OpenSpace3D para su edición:

*   `*.xos` (OpenSpace3D Project): Archivos de escena principales que contienen la lógica de nodos, interactividad, transiciones y enlaces de los entornos del campus.
*   `*.scol` (Scol Language Script): Scripts de configuración del motor que gestionan los controladores Touch, el comportamiento de la interfaz y la integración con los sensores del visor.
*   `/assets` o `/medias`: Carpeta con las imágenes 360 originales (esferas de entorno) que componen el recorrido de la CARAO.

---

## ✨ Características de la Experiencia
*   **Instalación Nativa:** Formato `.apk` optimizado para el hardware de Meta Quest, garantizando un rendimiento fluido y libre de tirones.
*   **Navegación Inmersiva:** Desplazamiento interactivo entre áreas comunes, laboratorios y aulas mediante los controles de Meta.
*   **UI Espacial:** Menús flotantes en 3D que interactúan directamente con la mirada y los apuntadores de los mandos.
