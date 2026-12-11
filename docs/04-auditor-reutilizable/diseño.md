# Diseño del auditor de accesibilidad web reutilizable

## 1. Introducción

Este documento desarrolla una propuesta de diseño para el auditor de accesibilidad web reutilizable. Parte de los objetivos y requisitos recogidos en **Requisitos y análisis del auditor de accesibilidad web reutilizable**.

Se propone una arquitectura modular en la que cada componente tenga una responsabilidad específica. Esta organización facilita el mantenimiento, permite reutilizar las comprobaciones y hace posible incorporar nuevas reglas sin tener que reconstruir todo el sistema.

El diseño se plantea como una propuesta para el proyecto; no implica que todos los módulos estén ya implementados.

## 2. Arquitectura general

El funcionamiento puede organizarse en los siguientes módulos:

1. Módulo de entrada.
2. Módulo de obtención del contenido.
3. Motor de comprobaciones.
4. Módulo de resultados.
5. Módulo de informes.
6. Módulo de configuración.

Cada módulo recibe información definida y entrega resultados al siguiente componente. De esta forma, las tareas quedan separadas y se facilita la detección de errores.

## 3. Descripción de los módulos

### 3.1. Módulo de entrada

Recibe la información necesaria para iniciar un análisis. Puede aceptar:

- Una dirección URL.
- Una lista de páginas.
- Parámetros de configuración.
- El conjunto de comprobaciones que se desea ejecutar.

Antes de iniciar el proceso, debe comprobar que los datos de entrada tienen un formato válido.

### 3.2. Módulo de obtención del contenido

Se encarga de acceder a la página web y obtener el contenido necesario para las comprobaciones.

Debe gestionar situaciones como direcciones incorrectas, problemas de conexión o contenido no disponible. Cuando no pueda obtenerse una página, el sistema debe registrar el problema y comunicarlo de forma comprensible.

### 3.3. Motor de comprobaciones

Es el componente principal del auditor. Ejecuta las reglas de accesibilidad disponibles y devuelve un resultado independiente por cada comprobación.

Algunos ejemplos de reglas son:

- Comprobar si las imágenes informativas tienen alternativas textuales.
- Detectar campos de formulario sin etiquetas.
- Revisar determinados valores de contraste.
- Identificar elementos interactivos sin nombre accesible.
- Comprobar aspectos de la estructura semántica.

Cada regla debe estar relacionada, cuando corresponda, con un criterio WCAG concreto. Las comprobaciones que no puedan resolverse automáticamente deben marcarse para revisión manual.

### 3.4. Módulo de resultados

Recoge los resultados generados por el motor de comprobaciones y los organiza con un formato homogéneo.

Cada resultado debería incluir:

- Nombre de la comprobación.
- Criterio WCAG relacionado, si corresponde.
- Página y elemento afectados.
- Descripción del resultado.
- Estado de la comprobación.
- Gravedad del problema, cuando exista un error.
- Recomendación de mejora.

Los estados propuestos son Correcto, Error, No aplicable y Revisión manual. La gravedad puede clasificarse como Crítico, Alto, Medio o Bajo, siguiendo la propuesta de gestión del proyecto.

### 3.5. Módulo de informes

Transforma los resultados en información útil para las personas que revisan la página.

El informe puede incluir:

- Resumen general del análisis.
- Número de comprobaciones realizadas.
- Problemas detectados.
- Clasificación por gravedad.
- Criterios WCAG afectados.
- Comprobaciones pendientes de revisión manual.
- Recomendaciones de corrección.

Cuando se incluya una puntuación, deberá utilizarse el método definido en el documento **Sistema de métricas para la evaluación de accesibilidad web**. La puntuación será orientativa y no una certificación de conformidad.

### 3.6. Módulo de configuración

Permite adaptar el funcionamiento del auditor sin modificar directamente el código. Puede incluir opciones como:

- Nivel WCAG que se utiliza como referencia.
- Reglas que se van a ejecutar.
- Parámetros del análisis.
- Formato de salida del informe.

La configuración elegida debe quedar registrada para facilitar la comparación entre análisis.

## 4. Flujo de funcionamiento

El proceso general del auditor puede organizarse en las siguientes fases:

### 4.1. Inicio del análisis

La persona usuaria proporciona la URL o las páginas que desea evaluar. El módulo de entrada valida los datos y recoge la configuración.

### 4.2. Obtención del contenido

El auditor accede a la página y obtiene la información necesaria. Si se produce un error de acceso, lo registra y lo comunica.

### 4.3. Ejecución de comprobaciones

El motor ejecuta las reglas seleccionadas. Cada regla analiza un aspecto concreto y devuelve su resultado de forma independiente.

### 4.4. Clasificación de resultados

Los resultados se organizan por estado y, cuando corresponda, por gravedad. Las comprobaciones que necesitan intervención humana se identifican como Revisión manual.

### 4.5. Generación del informe

El módulo de informes reúne los resultados y presenta un resumen, los problemas detectados, los criterios relacionados y las recomendaciones.

### 4.6. Finalización

El auditor muestra o guarda el informe. El proceso debe poder finalizar de forma controlada aunque algunas comprobaciones no puedan ejecutarse.

## 5. Reutilización de las comprobaciones

Una parte fundamental del diseño es que las reglas puedan reutilizarse en diferentes páginas.

Para conseguirlo, cada comprobación debe desarrollarse como una unidad independiente, con una entrada y una salida definidas. Por ejemplo, una función que comprueba la presencia de alternativas textuales en imágenes puede ejecutarse sobre páginas diferentes sin crear una implementación nueva para cada sitio.

Las comprobaciones deben compartir un formato de resultados. Esto permite:

1. Ejecutar las mismas reglas en diferentes páginas.
2. Incorporar nuevas comprobaciones sin modificar el motor principal.
3. Mantener resultados consistentes.
4. Facilitar la detección de errores en el propio auditor.
5. Reutilizar las reglas en futuras versiones del proyecto.

## 6. Gestión de errores y excepciones

El diseño debe contemplar situaciones que pueden impedir o dificultar el análisis:

- URL incorrecta.
- Página no disponible.
- Error de conexión.
- Contenido que no se puede analizar.
- Comprobaciones que no pueden ejecutarse.
- Resultados incompletos.

El sistema debe informar de estos problemas de forma clara y evitar que un error en una comprobación interrumpa innecesariamente el resto del análisis. También es recomendable registrar los errores para facilitar el mantenimiento.

## 7. Pruebas y validación del diseño

Antes de utilizar el auditor en diferentes proyectos, será necesario comprobar que los módulos funcionan correctamente y que sus resultados son coherentes.

Se proponen los siguientes tipos de pruebas:

### 7.1. Pruebas funcionales

Comprueban que cada módulo realiza correctamente su función. Por ejemplo, verificar que una regla detecta imágenes sin alternativa textual.

### 7.2. Pruebas de integración

Comprueban que los módulos funcionan correctamente cuando se utilizan conjuntamente. Por ejemplo, que los resultados del motor llegan correctamente al módulo de informes.

### 7.3. Pruebas con diferentes páginas

Se debe probar el auditor con páginas que tengan estructuras y contenidos distintos para comprobar que no depende de una única web.

### 7.4. Pruebas de errores

Se deben probar situaciones como direcciones incorrectas, páginas no disponibles o comprobaciones que no puedan completarse. El objetivo es comprobar que el sistema responde de forma controlada.

### 7.5. Validación manual

Los resultados automáticos deben revisarse manualmente cuando sea necesario. Esto permite comprobar que los problemas detectados son reales y que no se consideran correctos elementos que presentan barreras de accesibilidad.

## 8. Documentación y mantenimiento

Para que otros desarrolladores puedan utilizar el auditor, la documentación debería incluir:

- Descripción general del proyecto.
- Requisitos para ejecutar la herramienta.
- Instrucciones de instalación.
- Explicación de los módulos.
- Configuración disponible.
- Descripción de las comprobaciones.
- Formato de los resultados.
- Ejemplos de utilización.

También es recomendable mantener un historial de cambios. El mantenimiento debe incluir la corrección de errores, la actualización de las reglas y la incorporación de mejoras.

## 9. Limitaciones del diseño

La arquitectura propuesta organiza el trabajo, pero no elimina las limitaciones propias de la evaluación automática:

1. No todos los criterios WCAG pueden comprobarse automáticamente.
2. Las páginas con contenido dinámico pueden necesitar mecanismos adicionales.
3. Los resultados pueden depender de las condiciones de ejecución.
4. Algunas comprobaciones necesitan revisión humana.
5. Las diferencias entre navegadores y tecnologías de asistencia pueden influir en el comportamiento de una página.
6. La incorporación de nuevas reglas requiere mantenimiento y pruebas.
7. Un informe automático no garantiza por sí solo la conformidad completa de un sitio web.

Por ello, el auditor debe considerarse una herramienta de apoyo para identificar problemas y facilitar mejoras, no un sustituto de una auditoría completa.

## 10. Conclusiones

El diseño modular propuesto permite organizar el auditor en componentes con responsabilidades diferenciadas: entrada, obtención del contenido, comprobaciones, resultados, informes y configuración.

El flujo de funcionamiento define cómo se conectan esos componentes, mientras que la reutilización de reglas facilita aplicar las mismas comprobaciones a diferentes páginas. Las pruebas, la documentación y el mantenimiento son necesarios para que el sistema pueda evolucionar de forma ordenada.

Esta arquitectura constituye una propuesta de diseño que deberá concretarse y validarse durante la implementación del proyecto.

## 11. Referencias y documentación

- W3C. *Web Content Accessibility Guidelines (WCAG) 2.2*: https://www.w3.org/TR/WCAG22/
- W3C WAI. *Evaluating Web Accessibility*: https://www.w3.org/WAI/test-evaluate/
- axe-core. *Documentación*: https://github.com/dequelabs/axe-core
- Google Lighthouse. *Documentación*: https://developer.chrome.com/docs/lighthouse/
- WAVE. *Web Accessibility Evaluation Tools*: https://wave.webaim.org/
