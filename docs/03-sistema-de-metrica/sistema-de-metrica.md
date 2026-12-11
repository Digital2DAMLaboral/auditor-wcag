# Sistema de métricas para la evaluación de accesibilidad web

## 1. Introducción

Un sistema de métrica de accesibilidad web permite evaluar de forma objetiva el grado de cumplimiento de los criterios de accesibilidad de una página o aplicación web.

Su finalidad es establecer un conjunto de indicadores, reglas y procedimientos que permitan identificar problemas de accesibilidad, medir su gravedad, comparar resultados y comprobar la evolución de un sitio web después de aplicar mejoras.

En el desarrollo de un auditor WCAG, el sistema de métrica es especialmente importante porque transforma los resultados técnicos de las comprobaciones en información comprensible y útil para los desarrolladores, responsables del proyecto y usuarios.

El sistema debe basarse principalmente en las pautas WCAG 2.2, publicadas por el W3C, y tener en cuenta sus cuatro principios fundamentales:

Perceptible: la información y los componentes de la interfaz deben poder percibirse.

Operable: los componentes y la navegación deben poder utilizarse.

Comprensible: la información y el funcionamiento deben resultar comprensibles.

Robusto: el contenido debe poder interpretarse correctamente mediante diferentes tecnologías, incluidos los productos de apoyo.

El sistema de métricas permite transformar las observaciones de una auditoría en resultados organizados. De esta forma, no solo se identifican problemas concretos, sino que también se puede comparar el estado de distintas páginas y comprobar si las mejoras aplicadas producen avances.

## 2. Objetivos del sistema de métrica

El sistema de métrica tiene los siguientes objetivos:

Medir el nivel de accesibilidad de una página web mediante indicadores verificables.

Detectar errores que dificulten el acceso o la utilización del contenido.

Clasificar los problemas según su gravedad y su impacto potencial.

Facilitar la comparación entre diferentes páginas o versiones de un mismo sitio web.

Proporcionar información útil para priorizar las correcciones.

Comprobar si las mejoras aplicadas producen resultados positivos.

Generar informes que permitan conocer el estado general de accesibilidad de un sitio web.

El sistema no debe limitarse a mostrar una puntuación numérica. También debe explicar qué problemas se han encontrado, dónde aparecen y qué acciones pueden ayudar a solucionarlos.

## 3. Indicadores de accesibilidad

Los indicadores son las medidas utilizadas para evaluar el estado de accesibilidad de una página web.

Para que sean útiles, deben ser claros, medibles y estar relacionados con criterios concretos de accesibilidad.

### 3.1. Indicadores de estructura y contenido

Evalúan si la información está correctamente organizada y puede interpretarse mediante tecnologías de apoyo.

Algunos indicadores son:

Existencia de títulos y encabezados correctamente estructurados.

Uso adecuado de los elementos HTML semánticos.

Presencia de textos alternativos en imágenes informativas.

Identificación de los idiomas del contenido.

Existencia de etiquetas descriptivas en enlaces y botones.

### 3.2. Indicadores de percepción visual

Permiten comprobar si los elementos visuales pueden distinguirse y comprenderse correctamente.

Entre ellos destacan:

Contraste entre el texto y el fondo.

Tamaño y legibilidad del texto.

Uso del color para transmitir información.

Visibilidad de los elementos importantes.

Adaptación del contenido a diferentes tamaños de pantalla.

### 3.3. Indicadores de navegación e interacción

Evalúan si los usuarios pueden navegar e interactuar con la página mediante diferentes métodos de entrada.

Se pueden medir aspectos como:

Posibilidad de navegar utilizando únicamente el teclado.

Visibilidad del indicador de foco.

Orden lógico de navegación.

Existencia de enlaces y botones accesibles.

Ausencia de trampas de teclado.

Funcionamiento adecuado de los elementos interactivos.

### 3.4. Indicadores de formularios

Los formularios son elementos especialmente importantes porque pueden impedir que una persona complete una tarea si no están correctamente diseñados.

Se deben comprobar aspectos como:

Existencia de etiquetas asociadas a los campos.

Identificación clara de los campos obligatorios.

Mensajes de error comprensibles.

Instrucciones suficientes para completar los campos.

Identificación accesible de los controles.

### 3.5. Indicadores de compatibilidad

Evalúan si la página utiliza correctamente los estándares web y puede interpretarse mediante diferentes navegadores y tecnologías de apoyo.

Algunos indicadores son:

Uso correcto de HTML.

Uso adecuado de atributos ARIA cuando sean necesarios.

Identificación de los componentes y sus estados.

Compatibilidad con lectores de pantalla.

Comportamiento consistente de los componentes interactivos.

## 4. Clasificación de los resultados

Para facilitar la interpretación de los resultados, el auditor debe clasificar cada comprobación realizada.

Se propone utilizar cuatro estados:

| Estado | Significado |
| --- | --- |
| Correcto | La comprobación se ha superado. |
| Error | Se ha detectado un incumplimiento. |
| No aplicable | La comprobación no corresponde al contenido evaluado. |
| Revisión manual | Se necesita intervención humana para confirmar el resultado. |

Esta clasificación permite diferenciar entre los problemas detectados automáticamente y aquellos que requieren una evaluación más profunda.

Es importante señalar que una comprobación automática no puede determinar por sí sola el cumplimiento completo de todos los criterios WCAG.

## 5. Clasificación de la gravedad de los errores

No todos los errores de accesibilidad tienen el mismo impacto. Por ello, se propone clasificarlos en diferentes niveles de gravedad.

| Nivel | Descripción | Prioridad |
| --- | --- | --- |
| Crítico | Impide realizar una función esencial o acceder a información importante. | Muy alta |
| Alto | Dificulta considerablemente la navegación o el uso de una funcionalidad. | Alta |
| Medio | Genera obstáculos, aunque existen alternativas o formas de continuar. | Media |
| Bajo | Supone un problema menor que puede afectar a la comodidad o comprensión. | Baja |

Esta clasificación es una propuesta de gestión del proyecto y no una escala oficial establecida por WCAG.

La gravedad debe determinarse teniendo en cuenta el contexto, el contenido afectado, la función del elemento y el impacto que puede tener sobre las personas usuarias.

## 6. Sistema de puntuación

Para ofrecer una visión general del estado de accesibilidad, el auditor puede utilizar una puntuación porcentual basada en las comprobaciones aplicables que hayan podido evaluarse.

Una fórmula posible sería:

\[ \text{Porcentaje de cumplimiento} = \frac{\text{Comprobaciones superadas}} {\text{Comprobaciones evaluables}} \times 100 \]

Por ejemplo, si se realizan 40 comprobaciones evaluables y 32 se superan:

\[ \frac{32}{40}\times100=80\% \]

El resultado sería un 80 % de comprobaciones superadas.

Es importante excluir del cálculo las comprobaciones marcadas como «No aplicable» y no contabilizar como superadas las que necesitan revisión manual.

La puntuación debe presentarse como un indicador orientativo del resultado de las pruebas realizadas, no como una certificación oficial de conformidad WCAG.

### 6.1. Interpretación de la puntuación

Se propone la siguiente escala orientativa:

| Puntuación | Interpretación |
| --- | --- |
| 90–100 % | Resultado favorable |
| 75–89 % | Necesita algunas mejoras |
| 50–74 % | Presenta problemas importantes |
| 0–49 % | Necesita mejoras prioritarias |

Estos intervalos son una propuesta interna del proyecto. No equivalen a los niveles de conformidad A, AA o AAA de WCAG.

## 7. Niveles de conformidad WCAG

El auditor debe tener en cuenta los tres niveles de conformidad establecidos por WCAG:

Nivel A: incluye los requisitos básicos de accesibilidad. Su incumplimiento puede provocar barreras importantes.

Nivel AA: incorpora requisitos adicionales para mejorar la accesibilidad y suele ser el nivel de referencia en muchas obligaciones normativas.

Nivel AAA: establece requisitos más exigentes que proporcionan un mayor nivel de accesibilidad.

El sistema de métrica debe identificar a qué criterio WCAG corresponde cada comprobación y qué nivel de conformidad tiene asociado.

No se debe confundir una puntuación porcentual con el cumplimiento de un nivel WCAG. Para declarar conformidad es necesario evaluar los requisitos aplicables conforme a las reglas oficiales de WCAG.

## 8. Metodología de evaluación

El proceso de evaluación debe seguir una serie de fases para garantizar que los resultados sean organizados y comparables.

### 8.1. Selección de páginas

En primer lugar, se deben seleccionar las páginas que van a analizarse.

Es recomendable incluir diferentes tipos de contenido y funcionalidades, como:

Página principal.

Páginas informativas.

Formularios.

Páginas con imágenes y contenido multimedia.

Páginas con elementos interactivos.

### 8.2. Análisis automático

El auditor ejecutará las comprobaciones que puedan realizarse automáticamente.

Por ejemplo:

Detección de imágenes sin texto alternativo.

Identificación de campos de formulario sin etiquetas.

Comprobación de determinados contrastes.

Detección de elementos sin nombres accesibles.

Identificación de problemas estructurales del HTML.

### 8.3. Revisión manual

Algunas cuestiones requieren intervención humana, ya que no pueden comprobarse de forma fiable mediante herramientas automáticas.

Por ejemplo:

Si un texto alternativo describe correctamente una imagen.

Si el orden de lectura tiene sentido.

Si los enlaces son comprensibles en su contexto.

Si los mensajes de error ayudan realmente al usuario.

Si la navegación resulta lógica y sencilla.

### 8.4. Registro de resultados

Cada problema detectado debe almacenarse con información suficiente para facilitar su revisión.

Se recomienda registrar:

Página donde aparece el problema.

Elemento HTML afectado.

Criterio WCAG relacionado.

Descripción del error.

Nivel de gravedad.

Estado de la comprobación.

Recomendación para solucionarlo.

### 8.5. Elaboración del informe

Finalmente, el auditor generará un informe que reúna los resultados de todas las comprobaciones.

El informe debe incluir una puntuación orientativa, el número de errores detectados, su clasificación por gravedad y las recomendaciones de mejora.

## 9. Métricas para evaluar la evolución

El sistema también debe permitir comprobar si la accesibilidad mejora con el paso del tiempo.

Para ello, se pueden utilizar diferentes indicadores:

Número total de errores: permite conocer cuántos problemas se han detectado.

Errores críticos pendientes: muestra los problemas que necesitan atención prioritaria.

Porcentaje de comprobaciones superadas: permite observar la evolución de los resultados.

Errores corregidos: indica cuántos problemas se han solucionado.

Errores nuevos: identifica los problemas que aparecen después de una modificación.

Porcentaje de revisiones manuales pendientes: permite conocer qué parte del análisis todavía necesita intervención humana.

La comparación debe realizarse utilizando las mismas páginas, criterios y condiciones de evaluación siempre que sea posible.

## 10. Limitaciones del sistema de métricas

Aunque un sistema de auditoría automática permite detectar numerosos problemas, presenta algunas limitaciones.

Entre las más importantes destacan:

No todos los criterios WCAG pueden comprobarse automáticamente.

Una herramienta puede detectar la ausencia de texto alternativo, pero no siempre puede determinar si el texto existente es adecuado.

Los resultados pueden variar según las páginas seleccionadas y las condiciones del análisis.

Una puntuación elevada no garantiza que todas las personas puedan utilizar correctamente el sitio web.

Las pruebas automáticas deben complementarse con revisiones manuales y, cuando sea posible, pruebas con personas usuarias y tecnologías de apoyo.

Los resultados deben interpretarse teniendo en cuenta el contexto y las funcionalidades de cada página.

Por este motivo, el auditor debe presentarse como una herramienta de apoyo para mejorar la accesibilidad, no como un sustituto de una auditoría completa.

La puntuación global debe interpretarse junto con el detalle de los errores, su gravedad y los criterios evaluados. Un único porcentaje facilita la lectura general, pero no explica por sí solo qué barreras encuentra una persona ni qué cambios deben priorizarse.

## 11. Conclusiones

El sistema de métrica es una parte fundamental del auditor WCAG porque permite transformar las comprobaciones de accesibilidad en resultados medibles, organizados y comprensibles.

La utilización de indicadores, clasificaciones de errores y puntuaciones orientativas facilita la identificación de problemas y ayuda a establecer prioridades de corrección.

Sin embargo, la accesibilidad web no puede reducirse únicamente a una puntuación. Es necesario combinar las pruebas automáticas con evaluaciones manuales y comprobar que las páginas pueden utilizarse correctamente mediante diferentes dispositivos, navegadores y tecnologías de apoyo.

En definitiva, el objetivo principal del sistema de métrica es proporcionar información fiable que permita mejorar progresivamente la accesibilidad y la experiencia de todas las personas usuarias.

## 12. Referencias y documentación

W3C – Web Content Accessibility Guidelines (WCAG) 2.2: https://www.w3.org/TR/WCAG22/

W3C – Understanding WCAG 2.2: https://www.w3.org/WAI/WCAG22/Understanding/

W3C – Evaluating Web Accessibility Overview: https://www.w3.org/WAI/test-evaluate/

W3C – Easy Checks: https://www.w3.org/WAI/test-evaluate/preliminary/

W3C – Accessibility Evaluation Tools List: https://www.w3.org/WAI/ER/tools/
