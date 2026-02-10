# Gestor de Tareas

Una aplicación web simple para gestionar tareas desarrollada con JavaScript vanilla y Bootstrap.

## Descripción

Este es un gestor de tareas básico que permite crear, modificar y eliminar tareas. La aplicación utiliza programación orientada a objetos con JavaScript y una interfaz limpia construida con Bootstrap 5.

## Características

- ✅ Agregar nuevas tareas
- 🔄 Cambiar el estado de las tareas (Pendiente/Completada)
- 🗑️ Eliminar tareas
- 📅 Registro automático de fecha de creación
- 👤 Asignación de responsable (por defecto: "Jefe de Proyecto")

## Estructura del Proyecto

```
proyecto-4-taskflow/
├── index.html          # Estructura HTML principal
├── script.js           # Lógica JavaScript de la aplicación
└── README.md          # Este archivo
```

## Tecnologías Utilizadas

- **HTML5**: Estructura semántica de la página
- **CSS3**: Estilos mediante Bootstrap 5.3.2
- **JavaScript (ES6+)**: Lógica de la aplicación con clases y métodos

## Arquitectura

### Clases Principales

#### `Tarea`
Representa una tarea individual con las siguientes propiedades:
- `id`: Identificador único
- `descripcion`: Descripción de la tarea
- `estado`: Estado actual ("Pendiente" o "Completada")
- `fechaCreacion`: Fecha y hora de creación
- `responsable`: Persona asignada a la tarea

Métodos:
- `cambiarEstado()`: Alterna entre "Pendiente" y "Completada"

#### `GestorTareas`
Maneja la colección de tareas:
- `tareas`: Array de objetos Tarea
- `agregarTarea(tarea)`: Añade una nueva tarea
- `eliminarTarea(id)`: Elimina una tarea por su ID

## Uso

1. Abre `index.html` en tu navegador web
2. Escribe una descripción en el campo de texto
3. Haz clic en "Agregar Tarea" para crearla
4. Usa los botones "Cambiar Estado" y "Eliminar Tarea" para gestionarlas

## Instalación

No requiere instalación. Simplemente clona o descarga los archivos y abre `index.html` en un navegador web moderno.

```bash
git clone <repositorio-url>
cd proyecto-4-taskflow
open index.html
```

## Contribución

Este es un proyecto educativo para aprender conceptos básicos de JavaScript orientado a objetos y manipulación del DOM.

## Licencia

MIT License - puedes usar este código para fines educativos o personales.
