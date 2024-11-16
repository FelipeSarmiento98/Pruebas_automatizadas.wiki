# Pruebas Automatizadas Wiki

## Funcionalidades

| Funcionalidad          | Descripción                                                                                 | Escenarios de Prueba       |
|-------------------------|---------------------------------------------------------------------------------------------|----------------------------|
| **F01 - Importar / Exportar** | Facilita la exportación de contenido como respaldo y la importación de datos en caso de restauración o migración de información. | F01-E1, F01-E2             |
| **F02 - Gestionar Publicaciones** | Permite a los usuarios crear, editar y publicar entradas de blog con contenido personalizado, imágenes, y etiquetas. | F02-E1, F02-E2, F02-E3     |

---

## Escenarios de Prueba

| Indicador | Nombre de la Prueba                                | Descripción                                                                                                 | Funcionalidad                 | Responsable            |
|-----------|----------------------------------------------------|-------------------------------------------------------------------------------------------------------------|--------------------------------|------------------------|
| F01-E1    | Escenario positivo - Exportar contenido            | **Given** que el usuario accede a la sección de importación/exportación, **when** elige exportar el contenido como respaldo, **then** el sistema genera un archivo de exportación con el contenido del sitio. | Importar / Exportar            | Jhoan Felipe Sarmiento |
| F01-E2    | Escenario negativo - Importar archivo inválido     | **Given** que el usuario intenta importar un archivo inválido, **when** selecciona el archivo en la sección de importación, **then** el sistema debería rechazar el archivo y mostrar un mensaje de error.| Importar / Exportar            | Jhoan Felipe Sarmiento |
| F02-E1    | Escenario positivo - Crear y programar publicación | **Given** que el usuario accede a la sección de publicaciones, **when** crea y programa una nueva entrada de blog, **then** la publicación se guarda y se programa correctamente para su publicación en la fecha y hora seleccionadas. | Gestionar Publicaciones        | Jhoan Felipe Sarmiento |
| **Indicador** | **Nombre de la Prueba**                                | **Descripción**                                                                                          | **Funcionalidad**           | **Responsable**              |
|---------------|--------------------------------------------------------|------------------------------------------------------------------
| F02-E2        | Escenario negativo - Crear publicación sin título      | **Given** que el usuario accede a la sección de publicaciones, **when** intenta crear una entrada de blog sin título, **then** el sistema no debería permitir publicar esta entrada y no debe mostrar el modal de éxito. | Gestionar Publicaciones     | Jhoan Felipe Sarmiento      |

| F02-E3    | Escenario positivo - Prueba Creación de publicación con contenido en Markdown | **Given** que el usuario accede a la sección de publicaciones, **when** crea una entrada de blog usando contenido en formato Markdown, **then** el sistema muestra correctamente el contenido formateado en la vista previa y la publicación. | Gestionar Publicaciones        | Jhoan Felipe Sarmiento |
