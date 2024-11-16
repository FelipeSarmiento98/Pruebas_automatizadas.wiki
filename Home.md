Welcome to the Pruebas_automatizadas wiki!

# Funcionalidades

| Funcionalidad | Descripción | Escenarios de Prueba |
|---------------|-------------|----------------------|
| **F01 - Acceder al blog con contraseña** | Permite agregar un nivel de seguridad adicional protegiendo el sitio con contraseña. | F01-E1, F01-E2, F01-E3 |
| **F02 - Crear tags internos** | Permite crear tags internos para vincularlos en las publicaciones. | F02-E1, F02-E2, F02-E3 |
| **F03 - Gestión de usuarios** | Permite a los administradores gestionar roles y permisos de diferentes usuarios que colaboran en el contenido (editores, escritores, administradores). | - |
| **F04 - Configuración Menú** | Permite a los administradores y colaboradores acceder al panel de control de Ghost con su correo electrónico y contraseña para gestionar el contenido y las configuraciones del sitio. | - |
| **F05 - Importar / Exportar** | Facilita la exportación de contenido como respaldo y la importación de datos en caso de restauración o migración de información. | F05-E1, F05-E2 |
| **F06 - Gestionar Publicaciones** | Permite a los usuarios crear, editar y publicar entradas de blog con contenido personalizado, imágenes, y etiquetas. | F06-E1, F06-E2, F06-E3 |

# Escenarios de prueba

| Indicador | Nombre de la Prueba                                | Descripción                                                                                                 | Funcionalidad                 |
|-----------|----------------------------------------------------|-------------------------------------------------------------------------------------------------------------|--------------------------------|
| F01-E1    | Escenario positivo - Configurar contraseña         | **Given** que el usuario accede a la configuración del blog, **when** establece una contraseña, **then** la contraseña se configura correctamente, bloqueando el contenido por defecto. | Acceder al blog con contraseña |
| F01-E2    | Escenario positivo - Acceder con contraseña correcta | **Given** que el usuario ha establecido una contraseña para el blog, **when** intenta acceder con la contraseña correcta, **then** el contenido del sitio se desbloquea. | Acceder al blog con contraseña |
| F01-E3    | Escenario negativo - Acceder con contraseña incorrecta | **Given** que el usuario ha establecido una contraseña para el blog, **when** intenta acceder con una contraseña incorrecta, **then** el sitio permanece bloqueado y muestra un mensaje de error indicando que la contraseña es incorrecta. | Acceder al blog con contraseña |
| F02-E1    | Escenario positivo - Crear tag interno con datos completos | **Given** que el usuario accede a la sección de tags internos, **when** crea un tag con todos los datos correctos, **then** el tag se guarda correctamente y está disponible para futuras publicaciones. | Crear tags internos            |
| F02-E2    | Escenario negativo - Crear tag interno con datos incompletos | **Given** que el usuario intenta crear un tag interno, **when** proporciona datos incompletos, **then** el sistema no almacena el tag y muestra un mensaje de error. | Crear tags internos            |
| F02-E3    | Escenario negativo - Consultar tags internos creados | **Given** que el usuario ha creado un tag interno previamente, **when** accede a la pestaña de tags internos, **then** puede visualizar, modificar o eliminar el tag creado. | Crear tags internos            |
| F05-E1    | Escenario positivo - Exportar contenido            | **Given** que el usuario accede a la sección de importación/exportación, **when** elige exportar el contenido como respaldo, **then** el sistema genera un archivo de exportación con el contenido del sitio. | Importar / Exportar            |
| F05-E2    | Escenario negativo - Importar archivo inválido     | **Given** que el usuario intenta importar un archivo inválido, **when** selecciona el archivo en la sección de importación, **then** el sistema debería rechazar el archivo y mostrar un mensaje de error, pero actualmente lo permite sin fallar. | Importar / Exportar            |
| F06-E1    | Escenario positivo - Crear y programar publicación | **Given** que el usuario accede a la sección de publicaciones, **when** crea y programa una nueva entrada de blog, **then** la publicación se guarda y se programa correctamente para su publicación en la fecha y hora seleccionadas. | Gestionar Publicaciones        |
| F06-E2    | Escenario negativo - Crear publicación sin título  | **Given** que el usuario accede a la sección de publicaciones, **when** intenta crear una entrada de blog sin título, **then** el sistema permite guardar la publicación no debería la prueba debe fallar. | Gestionar Publicaciones        |
| F06-E3    | Escenario positivo - Prueba Creación de publicación con contenido en Markdown | **Given** que el usuario accede a la sección de publicaciones, **when** crea una entrada de blog usando contenido en formato Markdown, **then** el sistema muestra correctamente el contenido formateado en la vista previa y la publicación. | Gestionar Publicaciones        |

