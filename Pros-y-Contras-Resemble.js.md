**Pros:**
1. **Flexibilidad en reportes:** Aunque requiere más trabajo, permite personalizar completamente el formato del reporte HTML generado.
2. **Independencia de flujos predefinidos:** Es ideal para proyectos con necesidades específicas, ya que se integra fácilmente con cualquier flujo de trabajo.
3. **Manejo dinámico de imágenes:** Permite crear comparaciones personalizadas sin depender de estructuras rígidas.
4. **Ligero y rápido:** Funciona muy bien para comparaciones puntuales.

**Contras:**
1. **Mayor complejidad de instalación:** Requiere instalar dependencias como `canvas` y `playwright`, además de bibliotecas del sistema operativo (en macOS, como `libcairo` y `pango`).
2. **Sin umbral para diferencias:** A diferencia de BackstopJS, no tiene una funcionalidad integrada para configurar un nivel de tolerancia en las pruebas.
3. **Mayor dificultad con Kraken:** Debido a cómo Kraken organiza las carpetas y los nombres de las capturas, fue necesario realizar un procesamiento adicional para organizar las imágenes antes de compararlas.
4. **Reporte básico:** No incluye opciones visuales avanzadas como sliders o tablas preformateadas; se debe construir el HTML del reporte manualmente.