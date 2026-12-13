<img width="75" height="75" alt="trello" src="https://github.com/user-attachments/assets/a9e20526-a82c-48a9-bd6b-708a938e9d3d" />

# Trello Clone - v1.0.1

Un clon funcional de Trello construido con **Next.js** y **TypeScript**. Esta aplicación permite la gestión de tareas a través de tableros, listas y tarjetas, con una experiencia de usuario fluida gracias a la implementación de drag-and-drop.

El proyecto está diseñado para ser utilizado como una demo online y persiste los datos localmente en el navegador.

## Como abrir
1. Descargar el proyecto y abrirlo en la terminal
2. Pegar esto en la terminal para instalar dependencias: ``npm install``
3. Pegar esto en la terminal: ``npm run dev``
4. Abrir el proyecto en ``http:localhost:3000``

## Screenshots

### Tablero Principal
<img src="https://github.com/user-attachments/assets/015ef5b3-e953-4f9e-a39e-f6fa79156098" width="800" alt="Vista principal del tablero" />

### Detalles de Tarjeta
<img src="https://github.com/user-attachments/assets/eae6f75b-2a70-4fb9-ae3d-ebe5ee909757" width="800" alt="Detalle de tarjeta con descripción" />

### Vista Móvil
<img src="https://github.com/user-attachments/assets/3a4bdab2-e97e-465a-b6a6-a01412498217" width="300" alt="Vista móvil" />

## Características

* **Gestión de Tareas:** Crea, edita y elimina listas y tarjetas.
* **Drag & Drop:** Funcionalidad de arrastrar y soltar para reordenar listas y mover tarjetas entre columnas utilizando `@dnd-kit`.
* **Edición de Detalles:** Agrega descripciones detalladas a tus tarjetas con soporte para **Markdown**.
* **Personalización:** Cambia el fondo del tablero seleccionando entre diferentes imágenes predefinidas.
* **Persistencia de Datos:** Todo el estado del tablero se guarda automáticamente en `localStorage`.
* **Diseño Responsivo:** Interfaz adaptada para funcionar tanto en escritorio como en dispositivos móviles.

## Tecnologías Utilizadas

* **Framework:** [Next.js 16](https://nextjs.org/) (App Router)
* **Lenguaje:** [TypeScript](https://www.typescriptlang.org/)
* **Estilos:** CSS Modules para un estilizado modular y eficiente.
* **Drag & Drop:** [@dnd-kit/core](https://dndkit.com/) y `@dnd-kit/sortable`.
* **Iconos:** [Lucide React](https://lucide.dev/).
* **Markdown:** `react-markdown` para renderizar descripciones enriquecidas.

## Author

**Santino Ventrice**
- GitHub: [@SantiVentri](https://github.com/SantiVentri)
- LinkedIn: [Santino Ventrice](https://linkedin.com/in/santinoventrice)
