# Pruebas Automatizadas Wiki

## Inventario de pruebas manuales 
[inventario-pruebas-exploratorias.xlsx](https://github.com/user-attachments/files/17967341/inventario-pruebas-exploratorias.xlsx)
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


# Escenarios Estrategia de Validación de Datos

| Indicador | Nombre de la Prueba | Descripción | Funcionalidad | Responsable |
|-----------|---------------------|-------------|---------------|-------------|
| F01-E1    | Escenario positivo - Exportar contenido (a-priori) | Given que el usuario accede a la sección de exportación, when elige exportar con datos estáticos, then genera un respaldo. | Importar / Exportar | Jhoan Felipe Sarmiento |
| F01-E2    | Escenario negativo - Importar archivo inválido (pseudo) | Given que accede a importación, when importa un archivo generado con datos pseudoaleatorios, then rechaza el archivo. | Importar / Exportar | Jhoan Felipe Sarmiento |
| F01-E3    | Escenario negativo - Exportar contenido (random) | Given que accede a exportación, when genera datos aleatorios para exportar, then valida el respaldo generado. | Importar / Exportar | Jhoan Felipe Sarmiento |
| F01-E4    | Escenario negativo - Importar archivo inválido (a-priori) | Given que intenta importar un archivo inválido conocido, when lo selecciona, then rechaza el archivo. | Importar / Exportar | Jhoan Felipe Sarmiento |
| F01-E5    | Escenario negativo - Importar archivo inválido (pseudo) | Given que intenta importar datos pseudoaleatorios en un archivo, when selecciona el archivo, then rechaza la operación. | Importar / Exportar | Jhoan Felipe Sarmiento |
| F01-E6    | Escenario negativo - Importar archivo inválido (random) | Given que intenta importar un archivo inválido generado aleatoriamente, when lo selecciona, then rechaza el archivo. | Importar / Exportar | Jhoan Felipe Sarmiento |
| F02-E1    | Escenario negativo - Crear publicación inválida (a-priori) | Given que accede a publicaciones, when intenta crear sin título usando datos estáticos, then no permite publicarlo. | Gestionar Publicaciones | Jhoan Felipe Sarmiento |
| F02-E2    | Escenario negativo - Crear publicación inválida (pseudo) | Given que accede a publicaciones, when intenta crear sin título usando datos pseudoaleatorios, then no permite publicarlo, then el contenido se renderiza. | Gestionar Publicaciones | Jhoan Felipe Sarmiento |
| F02-E3    | Escenario negativo - Crear publicación inválida (random) | Given que intenta crear una publicación con datos aleatorios y sin título, when intenta guardarlo, then valida el error. | Gestionar Publicaciones | Jhoan Felipe Sarmiento |
| F02-E4    | Escenario positivo - Crear publicación en Markdown (a-priori) | Given que accede a publicaciones, when crea con Markdown estático, then valida que se renderiza correctamente. | Gestionar Publicaciones | Jhoan Felipe Sarmiento |
| F02-E5    | Escenario positivo - Crear publicación en Markdown (pseudo) | Given que accede a publicaciones, when crea usando datos pseudoaleatorios en Markdown, then el contenido se renderiza correctamente. | Gestionar Publicaciones | Jhoan Felipe Sarmiento |
| F02-E6    | Escenario positivo - Crear publicación en Markdown (random) | Given que accede a publicaciones, when crea con datos Markdown completamente aleatorios, then valida la creación y renderización. | Gestionar Publicaciones | Jhoan Felipe Sarmiento |
| F02-E7    | Escenario positivo - Programar publicación (a-priori) | Given que accede a publicaciones, when programa una publicación con datos estáticos, then se guarda correctamente. | Gestionar Publicaciones | Jhoan Felipe Sarmiento |
| F02-E8    | Escenario positivo - Programar publicación (pseudo) | Given que accede a publicaciones, when programa una publicación con datos pseudoaleatorios, then valida la programación. | Gestionar Publicaciones | Jhoan Felipe Sarmiento |
| F02-E9    | Escenario positivo - Programar publicación (random) | Given que accede a publicaciones, when programa una publicación con datos generados aleatoriamente, then valida la programación. | Gestionar Publicaciones | Jhoan Felipe Sarmiento |
| F03-E1    | Escenario positivo - Crear tag (a-priori) | Given que accede a Tags, when crea con datos conocidos, then valida la creación del tag. | Gestionar Tags | Jhoan Felipe Sarmiento |
| F03-E2    | Escenario positivo - Crear tag (pseudoaleatorios) | Given que accede a Tags, when crea con datos pseudoaleatorios, then valida la creación. | Gestionar Tags | Jhoan Felipe Sarmiento |
| F03-E3    | Escenario positivo - Crear tag (random) | Given que accede a Tags, when crea con datos generados aleatoriamente, then valida la creación. | Gestionar Tags | Jhoan Felipe Sarmiento |
| F04-E1    | Escenario positivo - Asignar rol (a-priori)       | Given que accede a Settings > Staff, when selecciona un usuario y asigna un rol predefinido, then valida el rol. | Gestión de Roles       | Jhoan Felipe Sarmiento   |
| F04-E2    | Escenario positivo - Asignar rol (pseudoaleatorio) | Given que accede a Settings > Staff, when selecciona un usuario y asigna un rol pseudoaleatorio, then valida el rol. | Gestión de Roles       | Jhoan Felipe Sarmiento   |
| F04-E3    | Escenario positivo - Asignar rol (random)         | Given que accede a Settings > Staff, when selecciona un usuario y asigna un rol generado aleatoriamente, then valida el rol. | Gestión de Roles       | Jhoan Felipe Sarmiento   |


**Datos A-Priori:**
En escenarios como F01-E1, F02-E4, F02-E7, F03-E1, F04-E1, se emplean datos estáticos predeterminados para validar funcionalidades fundamentales y asegurar la consistencia del sistema bajo condiciones controladas.

**Datos Pseudoaleatorios Dinámicos:**
En F01-E2, F02-E2, F02-E5, F03-E2,F04-E2, se genera contenido pseudoaleatorio utilizando reglas específicas, como títulos o tags con combinaciones controladas. Este enfoque explora diferentes configuraciones pero bajo ciertas restricciones predefinidas, lo que ayuda a verificar la robustez del sistema con datos intermedios.

**Datos Aleatorios (Random):**
En F01-E3, F02-E3, F02-E6, F02-E9, F03-E3,F04-E3 se generan entradas completamente aleatorias para probar la capacidad del sistema de manejar situaciones no previstas, simulando un entorno más impredecible y validando la capacidad de respuesta ante datos completamente nuevos.
