# Estrategias de Generación de Datos en Escenarios de Prueba

Para los escenarios de prueba, se implementaron tres estrategias clave de generación de datos: a-priori, pseudoaleatorio dinámico y aleatorio completo, asegurando una cobertura amplia y diversa en las pruebas realizadas. Estas estrategias se integraron de la siguiente manera, evidenciando su implementación, diferencias y cómo los slugs y oráculos jugaron un rol importante en cada caso:

## Pool de Datos A-Priori

**Estrategia:** Se basa en el uso de datos estáticos predefinidos que se conocen de antemano y que se seleccionan específicamente para asegurar que las pruebas cubran las funcionalidades más básicas del sistema bajo condiciones controladas.

**Implementación:**

- **Escenarios aplicados:** Se emplean cuando se requiere consistencia total y un control absoluto sobre los datos, asegurando que el comportamiento básico del sistema esté correctamente validado.
- **Slugs:** Se usan slugs fijos y conocidos, como `tech-short`, `export-slug`, etc., que permiten asegurar que el sistema reaccione de manera esperada ante entradas predeterminadas.

**Ejemplo:**

- En F01-E1, se validó la exportación de contenido utilizando datos estáticos predefinidos.
- En F03-E1, la creación de un tag con un slug predefinido, como `export-slug`, garantizó que la creación de tags funcionara correctamente.

**Beneficio:**

- La reproducibilidad de este enfoque es alta, ya que los datos y slugs no cambian entre ejecuciones, lo que garantiza que las pruebas siempre se realicen bajo las mismas condiciones.

# Pool de Datos Pseudoaleatorio Dinámico

**Estrategia:** Los datos se generan de manera dinámica pero controlada, basados en reglas específicas o combinaciones predefinidas. Esta estrategia permite explorar variaciones dentro de un rango limitado y controlado, pero no totalmente predecible.

**Implementación:**

- **Escenarios aplicados:** En esta estrategia, se generan datos que pueden variar dentro de un rango conocido y específico, pero manteniendo cierto control sobre las posibles combinaciones. Esto permite probar variaciones sin perder el control sobre los posibles resultados.
- **Slugs:** Los slugs en este caso se generan combinando elementos fijos y dinámicos. Por ejemplo, `dynamic-slug-001`, `dynamic-slug-123` pueden ser combinados con valores predefinidos como parte de las reglas que controlan su aleatoriedad.

**Ejemplo:**

- En F02-E2, se utilizó contenido pseudoaleatorio como encabezados (`# Heading`) y contenido en negrita (`**bold text**`), generando diferentes combinaciones para probar el sistema.

**Beneficio:**

- Reproducibilidad media: Aunque los datos siguen un conjunto de reglas predefinidas, las combinaciones cambian entre ejecuciones, lo que proporciona una mayor cobertura sin perder control sobre los resultados.

# Escenario Aleatorio (Generación Aleatoria Completa)

**Estrategia:** En este enfoque, se generan datos completamente aleatorios en cada ejecución, sin ningún tipo de restricción predefinida. Esto se utiliza para simular situaciones del mundo real y probar la robustez del sistema bajo condiciones completamente impredecibles.

**Implementación:**

- **Escenarios aplicados:** Este enfoque es ideal para situaciones donde no se pueden predecir los datos de entrada y se quiere asegurar que el sistema puede manejar cualquier tipo de dato inesperado.
- **Slugs:** Se generan slugs completamente aleatorios, como `random-slug-asd123`, utilizando bibliotecas como Faker.js para producir datos sin ninguna relación con los valores previos.

**Ejemplo:**

- En F03-E3, se generaron tags con nombres y slugs aleatorios, asegurando que el sistema pudiera manejar entradas inesperadas y diversas.

**Beneficio:**

- Baja reproducibilidad: Dado que los datos son generados completamente aleatorios, cada ejecución será única, lo que permite simular un entorno impredecible.

# Uso de Slugs y Oráculos en las Pruebas

**Slugs:**

Los slugs fueron fundamentales en cada enfoque para asegurar que el sistema gestionara correctamente los datos introducidos:

- **A-Priori:** Slugs estáticos como `tech-short` o `export-slug`.
- **Pseudoaleatorio Dinámico:** Slugs generados como `dynamic-slug-001`, combinando elementos controlados con datos aleatorios.
- **Aleatorio:** Slugs completamente aleatorios generados por herramientas como Faker.js (`random-slug-asd123`).

**Oráculos:**

- **Mensajes de error:** Se utilizaron para asegurar que el sistema respondiera adecuadamente a entradas inválidas. Por ejemplo, en F02-E1, intentar publicar una entrada sin título generó un mensaje de error indicando que el campo era obligatorio.
- **Asserts dinámicos:** Validaron respuestas de la API o elementos visibles en listas, como en F01-E2, donde se confirmó que un archivo inválido fuera rechazado correctamente.

# Integración de las Estrategias

Las tres estrategias se combinaron para proporcionar una cobertura integral y asegurar que el sistema pudiera manejar una variedad de datos tanto predecibles como no predecibles.

- **Datos A-Priori:** Garantizan la validez de las funcionalidades básicas con datos predecibles y controlados.
- **Datos Pseudoaleatorios Dinámicos:** Permiten probar configuraciones intermedias, generando datos dentro de un rango controlado.
- **Datos Aleatorios:** Aseguran que el sistema pueda manejar entradas inesperadas, simulando condiciones del mundo real.

## Conclusión

La combinación de estas tres estrategias permite una validación robusta, cubriendo desde pruebas de consistencia con datos predefinidos hasta simulaciones complejas de entradas aleatorias no contempladas previamente.
