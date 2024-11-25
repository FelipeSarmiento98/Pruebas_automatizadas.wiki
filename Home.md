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

## Pruebas de Regresión Visual
<p>Los mismos escenarios se ejecutaron utilizando herramientas para identificar diferencias visuales entre las versiones de la aplicación:</p><ol><li><p><strong>Cypress y BackstopJS</strong>:</p><ul><li>Capturaron pantallas durante la ejecución de los escenarios de prueba.</li><li>Compararon las capturas entre dos versiones diferentes de Ghost (v4.5 y v5.96.1).</li><li>Generaron reportes visuales que destacan los cambios detectados.</li></ul></li><li><p><strong>Kraken y Resemble.js</strong>:</p><ul><li>Capturaron pantallas durante los escenarios de prueba en Kraken.</li><li>Compararon las imágenes utilizando <strong>Resemble.js</strong> para identificar diferencias visuales entre ambas versiones.</li><li>Se generaron reportes HTML con un porcentaje de diferencia visual por cada escenario.</li></ul></li></ol><hr><h2>Detalle de Escenarios en las Herramientas</h2>

| **Indicador** | **Herramienta**       | **Propósito**                                                                                  |
|---------------|-----------------------|----------------------------------------------------------------------------------------------|
| **F01-E1**    | Kraken, Cypress       | Validar funcionalidad de exportar contenido y generar capturas para regresión visual.       |
| **F01-E2**    | Kraken, Cypress       | Validar funcionalidad al manejar archivos inválidos durante la importación.                |
| **F02-E1**    | Kraken, Cypress       | Validar la creación y programación de publicaciones y capturar diferencias visuales.       |
| **F02-E2**    | Kraken, Cypress       | Validar el comportamiento al intentar crear publicaciones sin título.                      |
| **F02-E3**    | Kraken, Cypress       | Validar la funcionalidad de creación de publicaciones con Markdown y el formato en la vista previa. |


## Reportes Generados

### **Resemble.js**
![image](https://github.com/user-attachments/assets/6c67368a-b899-4127-be89-029d16d58a35)


### **BackstopJS**
![image](https://github.com/user-attachments/assets/a5b41238-772b-47ac-a6b7-f1c7e5f5c6b6)

## Documentos de Estrategias

- [Estrategia Presupuesto 1](https://uniandes-my.sharepoint.com/:w:/g/personal/jf_sarmiento23_uniandes_edu_co/EVTV7-LGynRGsywZRO7NjRgBQtBBgjig3KRZMGLcl5Z0Yw?e=eXPx3z)
- [Estrategia Presupuesto 2](https://uniandes-my.sharepoint.com/:w:/g/personal/jf_sarmiento23_uniandes_edu_co/EXjglshVed9Dhmym-5O8eZABqDykkc_oKK-jtJHrVaZpLg?e=1Y46oj)

## Enlace a Video

- [Video](https://youtu.be/XXANj51JxD0)


# Escenarios de Prueba Semana 7 - Generación de Datos

| Indicador | Nombre de la Prueba | Descripción | Funcionalidad | Responsable |
|-----------|---------------------|-------------|---------------|-------------|
| F01-E1    | Escenario positivo - Exportar contenido | Given que el usuario accede a la sección de exportación, when elige exportar, then genera un respaldo. | Importar / Exportar | Jhoan Felipe Sarmiento |
| F01-E2    | Escenario negativo - Importar archivo inválido | Given que el usuario intenta importar un archivo inválido, when lo selecciona, then rechaza el archivo. | Importar / Exportar | Jhoan Felipe Sarmiento |
| F02-E1    | Escenario negativo - Crear publicación sin título | Given que el usuario accede a publicaciones, when intenta crear sin título, then no permite publicarlo. | Gestionar Publicaciones | Jhoan Felipe Sarmiento |
| F02-E2    | Escenario positivo - Crear publicación en Markdown | Given que el usuario accede a publicaciones, when crea con Markdown, then el contenido se renderiza. | Gestionar Publicaciones | Jhoan Felipe Sarmiento |
| F02-E3    | Escenario positivo - Programar publicación | Given que el usuario accede a publicaciones, when programa una entrada, then se guarda y programa. | Gestionar Publicaciones | Jhoan Felipe Sarmiento |
| F03-E1    | Escenario positivo - Crear tag con datos a priori | Given que el usuario accede a Tags, when crea con datos conocidos, then el tag es creado exitosamente. | Gestionar Tags | Jhoan Felipe Sarmiento |
| F03-E2    | Escenario positivo - Crear tag con datos pseudoaleatorios | Given que accede a Tags, when crea con datos pseudoaleatorios, then se valida la creación. | Gestionar Tags | Jhoan Felipe Sarmiento |
| F03-E3    | Escenario positivo - Crear tag con datos aleatorios | Given que accede a Tags, when crea con datos generados aleatoriamente, then se valida su creación. | Gestionar Tags | Jhoan Felipe Sarmiento |
| F04-E1    | Escenario positivo - Cambiar color con datos a priori | Given que el usuario accede a un tag, when cambia su color con datos estáticos, then se guarda el cambio. | Personalización de Tags | Jhoan Felipe Sarmiento |
| F04-E2    | Escenario positivo - Cambiar color con datos pseudoaleatorios | Given que el usuario accede a un tag, when cambia su color usando datos pseudoaleatorios, then valida el cambio. | Personalización de Tags | Jhoan Felipe Sarmiento |
| F04-E3    | Escenario positivo - Cambiar color con datos aleatorios | Given que accede a un tag, when cambia el color con datos generados aleatoriamente, then valida su cambio. | Personalización de Tags | Jhoan Felipe Sarmiento |
| F05-E1    | Escenario positivo - Crear página con datos a priori | Given que el usuario accede a la sección de páginas, when crea una nueva página con datos estáticos, then se valida su creación. | Crear Página | Jhoan Felipe Sarmiento |
| F05-E2    | Escenario positivo - Crear página con datos pseudoaleatorios | Given que el usuario accede a la sección de páginas, when crea una nueva página con datos pseudoaleatorios, then se valida su creación. | Crear Página | Jhoan Felipe Sarmiento |
| F05-E3    | Escenario positivo - Crear página con datos aleatorios | Given que el usuario accede a la sección de páginas, when crea una nueva página con datos aleatorios, then se valida su creación. | Crear Página | Jhoan Felipe Sarmiento |





