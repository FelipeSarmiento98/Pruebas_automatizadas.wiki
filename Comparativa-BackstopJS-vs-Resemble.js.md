### Comparación General

| **Característica**                  | **BackstopJS**                                                                 | **Resemble.js**                                                |
|-------------------------------------|--------------------------------------------------------------------------------|---------------------------------------------------------------|
| **Facilidad de instalación**        | Sencilla, sin dependencias complejas.                                          | Compleja, requiere dependencias adicionales (`canvas`, `playwright`). |
| **Uso de capturas externas**        | Directamente reutilizó capturas de Cypress con facilidad.                      | Requiere procesamiento adicional para manejar las capturas generadas por Kraken. |
| **Manejo de imágenes**              | Automático, organizado por referencia y prueba.                               | Requiere procesamiento adicional para organizar las imágenes tomadas por Kraken. |
| **Umbral configurable**             | Permite ajustar la sensibilidad para aprobar/rechazar pruebas.                | No tiene umbral integrado.                                    |
| **Generación de reportes**          | Reporte HTML preformateado con opciones visuales avanzadas (slider).           | Necesita construir el HTML manualmente.                       |
| **Velocidad de ejecución**          | Puede ser más lento en proyectos con muchos escenarios de pruebas o pasos en cada una de ellas.                                      | Ligero y rápido para comparaciones puntuales.                 |