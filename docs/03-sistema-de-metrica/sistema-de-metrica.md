# Sistema de métricas para la evaluación de accesibilidad web

## 1. Introducción

Este documento define una propuesta de sistema de métricas para evaluar la accesibilidad de páginas y aplicaciones web. Su finalidad es transformar las comprobaciones realizadas por el auditor en resultados comprensibles, comparables y útiles para priorizar mejoras.

El sistema se construye a partir de los dos apartados anteriores del proyecto:

- **01. Estándares y referentes:** proporciona la base técnica, especialmente WCAG 2.2, sus cuatro principios POUR y sus niveles de conformidad A, AA y AAA. También recoge referentes relacionados, como WAI-ARIA y EN 301 549.
- **02. SOTA (estado del arte):** destaca la importancia de combinar comprobaciones técnicas con revisión manual y evaluación centrada en la experiencia de las personas usuarias. También describe WCAG 3 como un trabajo en desarrollo, por lo que no se utiliza como base normativa de la puntuación propuesta.

La escala de 0 a 10 descrita en este documento es una **propuesta interna del proyecto**. No es una escala oficial del W3C, no sustituye los niveles de conformidad WCAG y no permite declarar por sí sola que una web cumple la normativa.

## 2. Objetivos del sistema de métricas

El sistema tiene los siguientes objetivos:

1. Evaluar de forma ordenada diferentes aspectos de la accesibilidad web.
2. Relacionar cada comprobación con el criterio WCAG o referente técnico correspondiente.
3. Identificar los problemas detectados y su posible impacto sobre las personas usuarias.
4. Obtener una puntuación orientativa de 0 a 10 que facilite la lectura general de los resultados.
5. Priorizar las correcciones según la gravedad de los problemas.
6. Comparar auditorías de una misma web a lo largo del tiempo, siempre que se mantengan condiciones equivalentes.
7. Mostrar qué aspectos se han comprobado y cuáles necesitan revisión manual.

La puntuación debe acompañarse siempre del detalle de los errores. Un único número no explica por sí solo las barreras que puede encontrar una persona al utilizar una página.

## 3. Base técnica y relación con WCAG

La referencia principal para las comprobaciones es **WCAG 2.2**. Sus criterios se organizan en torno a cuatro principios:

- **Perceptible:** la información y los componentes deben poder percibirse.
- **Operable:** la navegación y los componentes deben poder utilizarse.
- **Comprensible:** la información y el funcionamiento deben poder entenderse.
- **Robusto:** el contenido debe poder interpretarse mediante diferentes agentes de usuario y tecnologías de asistencia.

Cada comprobación del auditor debe asociarse, cuando corresponda, con un criterio de éxito WCAG y con su nivel de conformidad (A, AA o AAA). También puede anotarse el referente relacionado, por ejemplo WAI-ARIA cuando se evalúe la semántica y el estado de un componente interactivo.

Los niveles A, AA y AAA son niveles oficiales de conformidad de WCAG. La puntuación de 0 a 10 que se propone aquí es independiente y no equivale a ninguno de ellos.

## 4. Categorías de evaluación y ponderación

Se proponen cinco categorías. Sus pesos suman el 100 % y determinan cuánto contribuye cada categoría a la puntuación final.

| Categoría | Qué se evalúa | Peso |
|---|---|---:|
| 1. Estructura y contenido | Encabezados, estructura semántica, idioma, textos alternativos y nombres descriptivos de enlaces y controles. | 20 % |
| 2. Percepción visual | Contraste, uso del color, legibilidad, foco visible y adaptación visual del contenido. | 20 % |
| 3. Navegación e interacción | Uso mediante teclado, orden y visibilidad del foco, enlaces, botones, controles y ausencia de trampas de teclado. | 25 % |
| 4. Formularios y comprensión | Etiquetas, instrucciones, identificación de campos obligatorios y mensajes de error comprensibles. | 15 % |
| 5. Compatibilidad y robustez | HTML semántico, uso adecuado de ARIA, nombres y estados accesibles y compatibilidad con tecnologías de asistencia. | 20 % |
| **Total** | | **100 %** |

### 4.1. Justificación de las categorías y sus pesos

- **Estructura y contenido (20 %):** la estructura semántica y las alternativas textuales permiten acceder a la información mediante diferentes formas de presentación. Esta categoría se relaciona especialmente con el principio perceptible y con criterios de WCAG sobre contenido no textual y estructura.
- **Percepción visual (20 %):** el contraste, el uso del color y la legibilidad influyen en la posibilidad de percibir la información. También se incluyen aspectos de presentación y foco que ayudan a localizar los elementos.
- **Navegación e interacción (25 %):** recibe el peso mayor porque una persona debe poder recorrer la página y utilizar sus funciones. Las barreras de teclado, foco o interacción pueden impedir completar tareas esenciales. Se relaciona principalmente con el principio operable.
- **Formularios y comprensión (15 %):** los formularios requieren etiquetas, instrucciones y mensajes claros. Los errores en ellos pueden impedir completar procesos, por lo que se relacionan con el principio comprensible.
- **Compatibilidad y robustez (20 %):** la semántica correcta y la comunicación de nombres, roles y estados permiten que los navegadores y las tecnologías de asistencia interpreten los componentes. Se relaciona con el principio robusto.

Los pesos son una decisión metodológica del proyecto, basada en los principios y áreas de evaluación descritos en los documentos 01 y 02. WCAG no establece estos porcentajes. Se podrán revisar si las pruebas del proyecto muestran que alguna categoría necesita mayor o menor importancia, pero cualquier cambio deberá documentarse para que las auditorías sigan siendo comparables.

## 5. Estados de las comprobaciones

Cada comprobación debe registrarse con uno de estos estados:

| Estado | Significado | Tratamiento en el cálculo |
|---|---|---|
| Correcto | La comprobación se ha superado. | Se considera superada. |
| Error | Se ha detectado un incumplimiento. | Se considera no superada. |
| No aplicable | La comprobación no corresponde al contenido evaluado. | Se excluye del cálculo. |
| Revisión manual | Se necesita intervención humana para confirmar el resultado. | No se considera superada ni fallida hasta completar la revisión. |

Las comprobaciones pendientes de revisión manual deben aparecer en el informe y en el indicador de cobertura. No deben contarse como correctas por el hecho de que el análisis automático no haya detectado un error.

## 6. Gravedad de los errores

Además del estado, cada error debe recibir un nivel de gravedad orientativo:

| Nivel | Descripción | Prioridad recomendada |
|---|---|---|
| Crítico | Impide realizar una función esencial o acceder a información importante. | Muy alta |
| Alto | Dificulta considerablemente la navegación o el uso de una funcionalidad. | Alta |
| Medio | Genera obstáculos, aunque existen alternativas o formas de continuar. | Media |
| Bajo | Supone un problema menor que puede afectar a la comodidad o comprensión. | Baja |

Esta clasificación es una propuesta de gestión del proyecto y no una escala oficial de WCAG. La gravedad debe determinarse teniendo en cuenta el contexto, el elemento afectado, la función que cumple y el impacto potencial sobre las personas usuarias.

La gravedad se utiliza para ordenar las correcciones y explicar los resultados. No modifica directamente la fórmula de puntuación de este documento, porque la ponderación ya se realiza mediante las categorías. De este modo se evita penalizar dos veces un mismo problema sin una regla definida.

## 7. Cálculo de la puntuación de 0 a 10

### 7.1. Puntuación de cada categoría

Para cada categoría se calcula el porcentaje de comprobaciones superadas entre las comprobaciones que sí se han podido evaluar:

\[
\text{Porcentaje de la categoría} =
\frac{\text{Comprobaciones correctas}}
{\text{Comprobaciones evaluables}} \times 100
\]

Se consideran evaluables las comprobaciones con estado **Correcto** o **Error**. Se excluyen las marcadas como **No aplicable** y las que continúan en **Revisión manual**.

El porcentaje se convierte a una puntuación de 0 a 10:

\[
\text{Puntuación de la categoría} =
\frac{\text{Porcentaje de la categoría}}{10}
\]

Por ejemplo, si en una categoría se han evaluado 20 comprobaciones y 16 son correctas:

\[
\frac{16}{20}\times100=80\%
\]

La puntuación de esa categoría sería:

\[
\frac{80}{10}=8,0
\]

Si una categoría no tiene comprobaciones evaluables, se indicará como **sin datos** y no se le asignará una puntuación de cero.

### 7.2. Puntuación global ponderada

La puntuación final se obtiene multiplicando la puntuación de cada categoría por su peso y sumando los resultados. Los pesos se expresan como valores decimales:

\[
\begin{aligned}
\text{Puntuación global} ={}&
(Estructura \times 0,20)\\
&+(Percepción\ visual \times 0,20)\\
&+(Navegación \times 0,25)\\
&+(Formularios \times 0,15)\\
&+(Compatibilidad \times 0,20)
\end{aligned}
\]

El resultado se expresa sobre 10 y se redondea a un decimal.

**Ejemplo:** una auditoría obtiene estas puntuaciones:

| Categoría | Puntuación | Peso | Aportación |
|---|---:|---:|---:|
| Estructura y contenido | 8,0 | 0,20 | 1,60 |
| Percepción visual | 7,0 | 0,20 | 1,40 |
| Navegación e interacción | 6,0 | 0,25 | 1,50 |
| Formularios y comprensión | 9,0 | 0,15 | 1,35 |
| Compatibilidad y robustez | 8,0 | 0,20 | 1,60 |
| **Total** | | **1,00** | **7,45** |

La puntuación global sería **7,5 sobre 10**, redondeada a un decimal.

### 7.3. Categorías sin datos y cobertura

Si una categoría no contiene comprobaciones evaluables, no se debe asignar automáticamente un cero ni ocultar la falta de información. Se indicará como «sin datos».

En ese caso, la puntuación global se calculará únicamente con las categorías que sí tengan datos, ajustando proporcionalmente sus pesos para que sumen el 100 %. El informe deberá advertir expresamente de que la puntuación se ha calculado con una evaluación parcial.

También se indicará la cobertura de la auditoría:

\[
\text{Cobertura} =
\frac{\text{Comprobaciones evaluadas}}
{\text{Comprobaciones aplicables previstas}} \times 100
\]

Las comprobaciones evaluadas son las que han terminado con estado Correcto o Error. Las revisiones manuales pendientes se muestran aparte y no se incluyen como evaluadas.

## 8. Interpretación de la puntuación

Se propone la siguiente interpretación interna:

| Puntuación | Interpretación | Acción recomendada |
|---|---|---|
| 9,0–10 | Resultado muy favorable | Mantener las buenas prácticas y revisar los errores restantes. |
| 7,0–8,9 | Resultado favorable con mejoras | Corregir los errores detectados y revisar los elementos pendientes. |
| 5,0–6,9 | Necesita mejoras importantes | Planificar correcciones y priorizar los errores de gravedad alta y crítica. |
| 0–4,9 | Necesita mejoras prioritarias | Abordar primero las barreras que impiden acceder a información o funciones esenciales. |

Estos intervalos son umbrales propuestos para interpretar la puntuación interna del proyecto. No proceden de WCAG ni equivalen a los niveles A, AA o AAA. Una puntuación alta tampoco garantiza conformidad: para declarar un nivel WCAG es necesario evaluar todos los criterios aplicables según las reglas oficiales de conformidad.

## 9. Relación con WCAG 2.2 y evolución descrita en el SOTA

La puntuación propuesta utiliza WCAG 2.2 como referencia técnica porque es el estándar publicado que los documentos 01 y 02 identifican como base operativa del auditor.

El SOTA también recoge la evolución de WCAG 3.0 y su enfoque basado en resultados y niveles de reporte. Sin embargo, el propio documento lo presenta como un trabajo en desarrollo. Por tanto, este sistema no aplica el modelo de WCAG 3 ni utiliza sus posibles niveles o etiquetas como si fueran requisitos definitivos.

La propuesta de puntuación de 0 a 10 puede servir para comunicar el resultado general del proyecto, pero debe mantenerse separada de cualquier declaración oficial de conformidad WCAG.

## 10. Metodología de evaluación

La auditoría seguirá estas fases:

### 10.1. Selección de páginas

Se seleccionarán páginas que representen distintos tipos de contenido y funciones, por ejemplo:

- Página principal.
- Páginas informativas.
- Formularios.
- Páginas con imágenes y contenido multimedia.
- Páginas con elementos interactivos.

### 10.2. Análisis automático

Se ejecutarán las comprobaciones que puedan automatizarse, como la detección de imágenes sin texto alternativo, campos de formulario sin etiquetas, determinados problemas de contraste, elementos sin nombre accesible y errores estructurales del HTML.

### 10.3. Revisión manual

Se revisarán los aspectos que no pueden comprobarse de forma fiable de manera automática, como la adecuación del texto alternativo, el sentido del orden de lectura, la claridad de los enlaces, la utilidad de los mensajes de error y la lógica de la navegación.

### 10.4. Registro de resultados

Cada incidencia deberá registrar, como mínimo:

- Página donde aparece.
- Elemento afectado.
- Criterio WCAG relacionado, si corresponde.
- Categoría de evaluación.
- Estado de la comprobación.
- Nivel de gravedad.
- Descripción del problema.
- Recomendación para solucionarlo.

### 10.5. Elaboración del informe

El informe final incluirá:

- Puntuación global de 0 a 10.
- Puntuación de cada categoría.
- Peso aplicado a cada categoría.
- Cobertura de la evaluación.
- Número de comprobaciones correctas, errores, no aplicables y revisiones manuales pendientes.
- Errores agrupados por gravedad.
- Criterios WCAG relacionados.
- Recomendaciones de mejora.

## 11. Métricas para evaluar la evolución

Para comprobar si la accesibilidad mejora con el tiempo, se pueden comparar:

- Número total de errores detectados.
- Número de errores críticos y altos pendientes.
- Puntuación global y puntuaciones por categoría.
- Porcentaje de comprobaciones superadas.
- Número de errores corregidos.
- Número de errores nuevos.
- Número de revisiones manuales pendientes.
- Cobertura de la auditoría.

La comparación debe realizarse, siempre que sea posible, sobre las mismas páginas, criterios y condiciones de evaluación. Si cambia el conjunto de comprobaciones o su ponderación, deberá indicarse en el informe, ya que las puntuaciones podrían dejar de ser directamente comparables.

## 12. Limitaciones del sistema

Este sistema ofrece una visión organizada del resultado de las comprobaciones, pero presenta limitaciones:

1. No todos los criterios WCAG pueden comprobarse automáticamente.
2. Una herramienta puede detectar que falta un texto alternativo, pero no siempre puede determinar si el texto existente describe correctamente la imagen.
3. La puntuación depende de las páginas seleccionadas y de las comprobaciones incluidas.
4. Los pesos y umbrales son decisiones internas del proyecto y pueden necesitar revisión.
5. Una puntuación elevada no garantiza que todas las personas puedan utilizar correctamente el sitio.
6. La puntuación no sustituye una evaluación completa de conformidad WCAG ni las obligaciones legales que correspondan.
7. Las pruebas deben complementarse con revisión manual y, cuando sea posible, pruebas con personas usuarias y tecnologías de asistencia.

Por estas razones, el auditor debe presentarse como una herramienta de apoyo para detectar barreras y orientar mejoras, no como una certificación oficial de accesibilidad.

## 13. Conclusiones

El sistema de métricas permite transformar las comprobaciones de accesibilidad en resultados medibles y comprensibles. La propuesta utiliza cinco categorías relacionadas con los principios POUR y con las áreas de evaluación descritas en los documentos de estándares y SOTA.

La puntuación ponderada de 0 a 10 facilita la comunicación del estado general de una web, mientras que la clasificación de errores y el registro de cobertura ayudan a interpretar el resultado y priorizar las correcciones.

Los pesos y umbrales definidos son una propuesta interna y deberán revisarse si las pruebas del auditor muestran que no representan adecuadamente los problemas detectados. En cualquier caso, la puntuación debe acompañarse de los resultados detallados y no confundirse con los niveles oficiales de conformidad WCAG.

## 14. Referencias y fuentes consultadas

Las fuentes siguientes sirven de base para las categorías, los principios y la metodología descritos. La ponderación, la fórmula de 0 a 10 y los umbrales son decisiones metodológicas del proyecto, no requisitos establecidos por estas fuentes.

**Documentos del proyecto**

1. *01. Estándares y normativa de accesibilidad web*. Documento de trabajo del proyecto Auditor WCAG. Consultado el 11 de diciembre de 2026.
2. *02. Estado del arte (SOTA) sobre accesibilidad web*. Documento de trabajo del proyecto Auditor WCAG. Consultado el 11 de diciembre de 2026.

**Estándares y documentación del W3C**

3. W3C. *Web Content Accessibility Guidelines (WCAG) 2.2*.  
   https://www.w3.org/TR/WCAG22/  
   Fecha de consulta: 11 de diciembre de 2026.

4. W3C WAI. *Understanding the Four Principles of Accessibility*.  
   https://www.w3.org/WAI/WCAG22/Understanding/intro.html  
   Fecha de consulta: 11 de diciembre de 2026.

5. W3C WAI. *Understanding Conformance*.  
   https://www.w3.org/WAI/WCAG22/Understanding/conformance  
   Fecha de consulta: 11 de diciembre de 2026.

6. W3C. *Accessible Rich Internet Applications (WAI-ARIA) 1.2*.  
   https://www.w3.org/TR/wai-aria-1.2/  
   Fecha de consulta: 11 de diciembre de 2026.

7. W3C. *Guidance on Applying WCAG 2 to Non-Web Information and Communications Technologies (WCAG2ICT)*.  
   https://www.w3.org/TR/wcag2ict-22/  
   Fecha de consulta: 11 de diciembre de 2026.

8. W3C. *W3C Accessibility Guidelines (WCAG) 3.0 — Working Draft*.  
   https://www.w3.org/TR/wcag-3.0/  
   Fecha de consulta: 11 de diciembre de 2026. Se consulta como referencia de evolución y no como estándar final aplicable a la puntuación.

**Normativa y referencias europeas**

9. ETSI. *EN 301 549 — Accessibility requirements for ICT products and services*.  
   https://www.etsi.org/standards  
   Fecha de consulta: 11 de diciembre de 2026.

**Nota metodológica:** antes de utilizar el sistema para comparar auditorías reales, el equipo deberá probar las categorías y sus pesos con un conjunto de páginas representativas. Cualquier modificación de pesos, umbrales o comprobaciones deberá quedar registrada y fechada.
