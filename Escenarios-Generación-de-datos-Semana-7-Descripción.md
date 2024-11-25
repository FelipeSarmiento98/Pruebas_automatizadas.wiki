# Estrategias de Generación de Datos en Escenarios de Prueba

Para los escenarios de prueba, se implementaron tres estrategias clave de generación de datos: a-priori, pseudoaleatorio dinámico y aleatorio completo, asegurando una cobertura amplia y diversa en las pruebas realizadas. Estas estrategias se integraron de la siguiente manera, evidenciando su implementación, diferencias y cómo los slugs y oráculos jugaron un rol importante en cada caso:

## Pool de Datos A-Priori

**Estrategia:** Se basa en datos estáticos y predefinidos, cuidadosamente diseñados con base en el conocimiento del dominio y las especificaciones del sistema.

**Implementación:**
- Aplicados en escenarios donde se requiere consistencia y predicción de los resultados.
- Los slugs utilizados en este enfoque son valores predefinidos como `tech-short` o `export-slug`, asegurando que las pruebas se enfoquen en validar funcionalidades básicas y esenciales.
- **Ejemplo:** En F01-E1 se validó la exportación de contenido utilizando datos fijos y estructurados, mientras que en F03-E1, la creación de un tag con un slug predefinido permitió garantizar que la funcionalidad básica de creación estaba operativa.

**Diferencias:**
- Control total sobre los datos y alta reproducibilidad, ya que los datos son consistentes entre ejecuciones.
- **Ejemplo práctico:** En F04-E1, se cambió el color de un tag utilizando colores estáticos como `#FFFFFF`, validando que los cambios fueran registrados correctamente en el sistema.

## Pool de Datos Pseudoaleatorio Dinámico

**Estrategia:** Se genera un conjunto limitado de datos dinámicos, controlados mediante reglas o combinaciones predefinidas, lo que permite explorar variaciones mientras se mantiene un control sobre los resultados.

**Implementación:**
- Diseñado para probar variaciones dentro de un rango predecible.
- Los slugs en este caso se construyen combinando elementos predefinidos y dinámicos, como `dynamic-slug-123`, generados mediante reglas específicas para controlar la aleatoriedad.
- **Ejemplo:** En F02-E2, la creación de un post en Markdown utilizó texto dinámico como encabezados (`# Heading`) y contenido en negrita (`**bold text**`) generado pseudoaleatoriamente, asegurando que todas las combinaciones posibles se probaran de manera eficiente.

**Diferencias:**
- Reproducibilidad media, ya que los datos dinámicos siguen reglas conocidas pero varían ligeramente en cada ejecución.
- **Ejemplo práctico:** En F04-E2, se cambió el color de un tag utilizando valores de color dentro de un rango controlado (`#000000` a `#FFFFFF`), validando el sistema en múltiples configuraciones.

## Escenario Aleatorio

**Estrategia:** Se generan datos completamente aleatorios y únicos en cada ejecución, ampliando la cobertura para encontrar errores bajo condiciones inesperadas.

**Implementación:**
- Ideal para simular escenarios del mundo real y probar la robustez del sistema.
- En el caso de slugs, se utilizan valores generados al azar como `random-slug-asd123` mediante bibliotecas como Faker.js, lo que permite probar el comportamiento del sistema con entradas no previstas.
- **Ejemplo:** En F03-E3, se crearon tags con nombres y slugs completamente aleatorios, evaluando si el sistema es capaz de manejar entradas inesperadas y diversas.

**Diferencias:**
- Sin control en los datos y baja reproducibilidad, ya que cada ejecución genera valores completamente nuevos.
- **Ejemplo práctico:** En F05-E3, se generaron páginas con títulos y contenidos aleatorios, simulando la diversidad de entradas que un usuario podría generar en un entorno real.

## Uso de Slugs y Oráculos en las Pruebas

**Slugs:**
- Representaron un punto crítico de validación, probándose en todos los enfoques:
  - A-Priori: Slugs estáticos como `tech-short` o `export-slug`.
  - Pseudoaleatorio: Combinaciones controladas como `dynamic-slug-001`.
  - Aleatorio: Valores generados sin restricciones como `random-slug-asd123`.

**Oráculos:**
- Se emplearon para validar que el sistema responde correctamente frente a los datos introducidos:
  - Mensajes de error: Confirmaron que las acciones incorrectas son gestionadas adecuadamente, como en F02-E1, donde intentar publicar sin título mostró un mensaje de error.
  - Asserts dinámicos: Validaron respuestas de la API o elementos visibles en listas, como en F01-E2, donde se aseguró que un archivo inválido fuese rechazado.

## Integración de las Estrategias

Estas estrategias se complementaron para abordar diferentes niveles de cobertura y confiabilidad:

- **Datos A-Priori:** Garantizaron que las funcionalidades básicas del sistema se validaran correctamente con datos predecibles.
- **Datos Pseudoaleatorios:** Exploraron escenarios dinámicos y variados con un control parcial, ayudando a identificar errores en configuraciones ligeramente diferentes.
- **Datos Aleatorios:** Simularon escenarios del mundo real, probando la robustez del sistema y descubriendo errores no previstos.

Con esta combinación, los escenarios de prueba cubrieron desde validaciones estructuradas hasta exploraciones más amplias, asegurando un enfoque integral y robusto en el sistema Ghost.
