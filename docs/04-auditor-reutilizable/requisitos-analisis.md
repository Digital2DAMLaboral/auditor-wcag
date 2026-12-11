# Requisitos y análisis del auditor de accesibilidad web reutilizable

## 1. Introducción

Un auditor de accesibilidad web reutilizable es una herramienta que permite analizar diferentes páginas y sitios web para detectar posibles problemas de accesibilidad siguiendo criterios establecidos por las pautas WCAG.

Su principal característica es que puede utilizarse en distintos proyectos sin necesidad de desarrollar una herramienta diferente para cada página. El objetivo es disponer de un sistema flexible, organizado y fácil de mantener, capaz de realizar comprobaciones automáticas, registrar resultados y generar informes que ayuden a identificar y corregir problemas.

La reutilización permite mantener criterios de evaluación comunes, evitar duplicar código y facilitar la incorporación de nuevas comprobaciones.

Este documento recoge los requisitos y el análisis funcional del auditor. Describe qué debe permitir la herramienta, qué características debe cumplir y qué limitaciones deben tenerse en cuenta. La arquitectura y la organización de sus módulos se desarrollan en el documento complementario **Diseño del auditor reutilizable**.

## 2. Objetivos del auditor reutilizable

El desarrollo del auditor tiene los siguientes objetivos:

1. Analizar diferentes páginas web utilizando un mismo sistema de evaluación.
2. Detectar problemas relacionados con criterios de accesibilidad WCAG.
3. Evitar la duplicación de código y funcionalidades.
4. Facilitar la incorporación de nuevas reglas de comprobación.
5. Obtener resultados organizados y comprensibles.
6. Generar informes que permitan conocer el estado de accesibilidad de una página.
7. Facilitar el mantenimiento y la actualización de la herramienta.
8. Permitir que otros desarrolladores puedan utilizar el auditor en sus propios proyectos.

## 3. Requisitos funcionales

Los requisitos funcionales describen las acciones que debe poder realizar el auditor.

### 3.1. Entrada y selección del análisis

- Recibir una dirección URL o una lista de páginas que se desean analizar.
- Validar que la dirección proporcionada tenga un formato adecuado.
- Permitir seleccionar las comprobaciones que se desean ejecutar, cuando exista esa opción.
- Recibir los parámetros necesarios para configurar el análisis.

### 3.2. Obtención y análisis del contenido

- Acceder al contenido de la página seleccionada.
- Obtener la información necesaria para ejecutar las comprobaciones.
- Ejecutar reglas de accesibilidad de forma independiente.
- Relacionar cada comprobación con el criterio WCAG correspondiente, cuando proceda.

### 3.3. Registro y clasificación de resultados

Cada resultado debería incluir información suficiente para identificar y comprender el problema:

- Nombre de la comprobación.
- Criterio WCAG relacionado, si corresponde.
- Página y elemento afectados.
- Descripción del resultado.
- Estado de la comprobación.
- Gravedad del problema, cuando se detecte un error.
- Recomendación de mejora.

Se proponen los estados **Correcto**, **Error**, **No aplicable** y **Revisión manual**. La clasificación de gravedad puede organizarse en **Crítico**, **Alto**, **Medio** y **Bajo**, como propuesta de gestión del proyecto y no como escala oficial de WCAG.

### 3.4. Generación de informes

El auditor debe poder reunir los resultados en un informe que incluya:

- Resumen general del análisis.
- Número de comprobaciones realizadas.
- Problemas detectados.
- Clasificación por gravedad.
- Criterios WCAG afectados.
- Comprobaciones que requieren revisión manual.
- Recomendaciones de corrección.

La puntuación global y los indicadores deberán seguir el sistema de métricas definido en el documento **Sistema de métricas para la evaluación de accesibilidad web**. La puntuación del proyecto será orientativa y no sustituirá una declaración oficial de conformidad WCAG.

## 4. Requisitos no funcionales

Además de las funciones anteriores, el auditor debe reunir estas características:

### 4.1. Modularidad

El sistema debe dividirse en módulos con responsabilidades diferenciadas. Esto facilita modificar o ampliar una función sin tener que cambiar toda la aplicación.

### 4.2. Flexibilidad

El auditor debe poder utilizarse con páginas y estructuras web diferentes. No debe depender de una única URL ni de una estructura HTML específica.

### 4.3. Escalabilidad

La herramienta debe permitir incorporar nuevas comprobaciones, criterios, opciones de configuración y formatos de informe conforme evolucione el proyecto.

### 4.4. Mantenibilidad

El código debe estar organizado y documentado. Se recomienda utilizar nombres descriptivos, funciones independientes y una estructura clara de carpetas.

### 4.5. Reutilización

Las comprobaciones principales deben poder ejecutarse en diferentes páginas o integrarse en otras aplicaciones sin tener que desarrollar una implementación distinta para cada sitio.

### 4.6. Robustez y gestión de errores

El auditor debe responder de forma controlada ante direcciones incorrectas, páginas no disponibles, errores de conexión o comprobaciones que no puedan completarse. Un fallo aislado no debería interrumpir innecesariamente todo el análisis.

## 5. Tecnologías y herramientas de referencia

La elección tecnológica definitiva dependerá de la implementación del proyecto. Como referencias generales se contemplan:

- **HTML:** estructura del contenido que se analizará, como encabezados, imágenes, enlaces, formularios y controles.
- **CSS:** presentación visual y aspectos como colores y contraste.
- **JavaScript:** obtención de información de la página y ejecución de comprobaciones.
- **axe-core:** biblioteca de reglas de accesibilidad que puede integrarse en aplicaciones y procesos de pruebas.
- **Lighthouse:** herramienta de análisis que incluye auditorías relacionadas con accesibilidad.
- **WAVE:** herramienta que permite identificar distintos problemas de accesibilidad en páginas web.

Estas herramientas sirven como referencias para el desarrollo o la ampliación del auditor. Sus resultados no sustituyen una evaluación completa ni las revisiones manuales necesarias.

## 6. Relación con los estándares del proyecto

El documento **01. Estándares y normativa de accesibilidad web** establece la base técnica y normativa que debe orientar las comprobaciones. La referencia principal para el análisis del contenido web es WCAG 2.2, organizada en torno a los principios perceptible, operable, comprensible y robusto.

Cada regla del auditor debería indicar qué aspecto evalúa y, cuando corresponda, qué criterio de éxito WCAG utiliza como referencia. También pueden considerarse recursos relacionados, como WAI-ARIA, para analizar la información semántica y los estados de componentes interactivos.

El documento **02. Estado del arte (SOTA)** recoge tendencias y la evolución de las pautas. WCAG 3 se trata como una línea de desarrollo y no como sustituto definitivo de WCAG 2.2 en este planteamiento.

## 7. Limitaciones y aspectos que requieren revisión

El auditor presenta limitaciones que deben tenerse en cuenta desde el análisis:

1. No todos los criterios WCAG pueden evaluarse automáticamente.
2. Las páginas con contenido dinámico pueden necesitar mecanismos adicionales de análisis.
3. Los resultados pueden depender de las condiciones en las que se ejecuta la herramienta.
4. Algunas comprobaciones necesitan revisión humana.
5. Las diferencias entre navegadores y tecnologías de asistencia pueden influir en el comportamiento de una página.
6. La incorporación de nuevas reglas requiere mantenimiento y pruebas.
7. Un informe automático no puede garantizar por sí solo la conformidad completa de un sitio web.

Por ello, el auditor debe considerarse una herramienta de apoyo para identificar problemas y facilitar mejoras, no un sustituto de una auditoría completa.

## 8. Conclusiones

El análisis de requisitos permite definir qué funciones y características debe reunir un auditor de accesibilidad web reutilizable. La herramienta debe poder analizar distintas páginas, ejecutar comprobaciones relacionadas con WCAG, organizar los resultados y facilitar la elaboración de informes.

La modularidad, la flexibilidad, la escalabilidad y la mantenibilidad son condiciones importantes para que el sistema pueda ampliarse y utilizarse en diferentes proyectos. También debe combinar las comprobaciones automáticas con revisiones manuales y comunicar claramente sus limitaciones.

Este documento define las necesidades que debe cubrir el auditor. La propuesta de organización interna y el funcionamiento de sus componentes se describen en el documento **Diseño del auditor reutilizable**.

## 9. Referencias y documentación

- W3C. *Web Content Accessibility Guidelines (WCAG) 2.2*: https://www.w3.org/TR/WCAG22/
- W3C WAI. *Evaluating Web Accessibility*: https://www.w3.org/WAI/test-evaluate/
- axe-core. *Documentación*: https://github.com/dequelabs/axe-core
- Google Lighthouse. *Documentación*: https://developer.chrome.com/docs/lighthouse/
- WAVE. *Web Accessibility Evaluation Tools*: https://wave.webaim.org/
