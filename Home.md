# Pruebas Automatizadas Wiki

## Funcionalidades

| Funcionalidad              | Descripción                                                                                     | Escenarios de Prueba       |
|----------------------------|-------------------------------------------------------------------------------------------------|----------------------------|
| **F01 - Importar / Exportar** | Facilita la exportación de contenido como respaldo y la importación de datos en caso de restauración o migración de información. | F01-E1, F01-E2             |
| **F02 - Gestionar Publicaciones** | Permite a los usuarios crear, editar y publicar entradas de blog con contenido personalizado, imágenes, y etiquetas. | F02-E1, F02-E2, F02-E3     |

---

## Escenarios de Prueba

| Indicador | Nombre de la Prueba                                | Descripción                                                                                                 | Funcionalidad                 | Responsable             |
|-----------|----------------------------------------------------|-------------------------------------------------------------------------------------------------------------|--------------------------------|-------------------------|
| F01-E1    | Escenario positivo - Exportar contenido            | **Given** que el usuario accede a la sección de importación/exportación, **when** elige exportar el contenido como respaldo, **then** el sistema genera un archivo de exportación con el contenido del sitio. | Importar / Exportar            | Jhoan Felipe Sarmiento  |
| F01-E2    | Escenario negativo - Importar archivo inválido     | **Given** que el usuario intenta importar un archivo inválido, **when** selecciona el archivo en la sección de importación, **then** el sistema debería rechazar el archivo y mostrar un mensaje de error.| Importar / Exportar            | Jhoan Felipe Sarmiento  |
| F02-E1    | Escenario positivo - Crear y programar publicación | **Given** que el usuario accede a la sección de publicaciones, **when** crea y programa una nueva entrada de blog, **then** la publicación se guarda y se programa correctamente para su publicación en la fecha y hora seleccionadas. | Gestionar Publicaciones        | Jhoan Felipe Sarmiento  |
| F02-E2    | Escenario negativo - Crear publicación sin título  | **Given** que el usuario accede a la sección de publicaciones, **when** intenta crear una entrada de blog sin título, **then** el sistema no debería permitir publicar esta entrada y no debe mostrar el modal de éxito. | Gestionar Publicaciones        | Jhoan Felipe Sarmiento  |
| F02-E3    | Escenario positivo - Prueba Creación de publicación con contenido en Markdown | **Given** que el usuario accede a la sección de publicaciones, **when** crea una entrada de blog usando contenido en formato Markdown, **then** el sistema muestra correctamente el contenido formateado en la vista previa y la publicación. | Gestionar Publicaciones        | Jhoan Felipe Sarmiento  |

<h3><strong>Pruebas de Regresión Visual</strong></h3><p>Los mismos escenarios se ejecutaron utilizando herramientas para identificar diferencias visuales entre las versiones de la aplicación:</p><ol><li><p><strong>Cypress y BackstopJS</strong>:</p><ul><li>Capturaron pantallas durante la ejecución de los escenarios de prueba.</li><li>Compararon las capturas entre dos versiones diferentes de Ghost (v4.5 y v5.96.1).</li><li>Generaron reportes visuales que destacan los cambios detectados.</li></ul></li><li><p><strong>Kraken y Resemble.js</strong>:</p><ul><li>Capturaron pantallas durante los escenarios de prueba en Kraken.</li><li>Compararon las imágenes utilizando <strong>Resemble.js</strong> para identificar diferencias visuales entre ambas versiones.</li><li>Se generaron reportes HTML con un porcentaje de diferencia visual por cada escenario.</li></ul></li></ol><hr><h2>Detalle de Escenarios en las Herramientas</h2>
Indicador | Herramienta | Propósito
-- | -- | --
F01-E1 | Kraken, Cypress | Validar funcionalidad de exportar contenido y generar capturas para regresión visual.
F01-E2 | Kraken, Cypress | Validar funcionalidad al manejar archivos inválidos durante la importación.
F02-E1 | Kraken, Cypress | Validar la creación y programación de publicaciones y capturar diferencias visuales.
F02-E2 | Kraken, Cypress | Validar el comportamiento al intentar crear publicaciones sin título.
F02-E3 | Kraken, Cypress | Validar la funcionalidad de creación de publicaciones con Markdown y el formato en la vista previa.

<hr><h2>Reportes Generados</h2><h3><strong>Resemble.js</strong></h3><ul><li>Genera reportes en la carpeta <code>resemble-reports/</code> con:<ul><li>Capturas de comparación entre versiones.</li><li>Imágenes de diferencias detectadas.</li><li>Archivo <code>report.html</code> que incluye los resultados.</li></ul></li></ul><h3><strong>BackstopJS</strong></h3><ul><li>Genera reportes en la carpeta <code>backstop_data/html_report/</code> con:<ul><li>Una tabla que detalla las diferencias visuales.</li><li>Acceso a las capturas de referencia, comparación y diferencias.</li></ul></li></ul>
