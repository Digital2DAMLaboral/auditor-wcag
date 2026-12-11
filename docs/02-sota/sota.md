# Estado del arte (SOTA) sobre accesibilidad web

El estado del arte (State of the Art o SOTA) en el ámbito de las WCAG y la accesibilidad digital permite conocer la situación actual de los estándares, las líneas de evolución y las tendencias tecnológicas y metodológicas. Su análisis ayuda a situar el proyecto de auditoría dentro de un contexto que cambia con la aparición de nuevas pautas, herramientas y necesidades de los usuarios:

## 1. Marco normativo actual: WCAG 2.2 y el ecosistema legal

WCAG 2.2 como Línea Base Operativa: Amplía las versiones anteriores enfocándose en la accesibilidad cognitiva, dispositivos móviles y usuarios con discapacidades motoras. Introduce criterios clave como el tamaño mínimo de objetivos táctiles (Target Size, 2.5.8), la prevención de autenticidades basadas estrictamente en la memoria cognitiva (Accessible Authentication, 3.3.7) y la visibilidad del foco sin obstrucciones (Focus Not Obscured, 2.4.11).

Exigencia Regulatoria Global (EAA y ADA): La implementación de normativas estrictas como la European Accessibility Act (EAA) en Europa y la actualización de la Ley de Accesibilidad en EE. UU. (Título II de la ADA) han transformado la accesibilidad de una recomendación opcional a una rigurosa exigencia legal corporativa e internacional.

## 2. El próximo paradigma: WCAG 3.0 (Project Silver)

Transición de Criterios Binarios a Resultados (Outcomes): El borrador avanzado de WCAG 3.0 abandona la estructura clásica de éxito de tipo "pasa/falla" de las WCAG 2.x. Se replantea bajo un modelo basado en resultados orientados al usuario en lenguaje plano, buscando cerrar la brecha entre un código técnicamente válido y la usabilidad real para personas con discapacidad.

Modelo de Calificación por Niveles (Bronze, Silver, Gold): En lugar de los niveles tradicionales A, AA y AAA, el SOTA normativo evoluciona hacia una escala de puntuación continua por medallas o rangos de calidad. Esto reconoce que la accesibilidad no es un estado absoluto de "blanco o negro", sino un gradiente de madurez inclusiva.

Amplitud de Alcance: WCAG 3.0 trasciende la tradicional página web basada en documentos HTML para cubrir directamente aplicaciones web complejas (SPAs), herramientas de autoría y tecnologías emergentes.

## 3. Tendencias tecnológicas y metodológicas

La Paradoja de la Complejidad y la Accesibilidad: Los datos analíticos globales sobre accesibilidad web señalan que, a pesar de que las herramientas digitales aumentan en sofisticación, los fallos estructurales básicos (contraste de color deficiente, etiquetas de formulario ausentes y textos alternativos faltantes) siguen abarcando la gran mayoría de las barreras digitales detectadas a gran escala.

Integración de Inteligencia Artificial: El estado del arte actual explora de forma intensiva el uso de IA generativa y modelos avanzados para asistir tanto en la remediación automática de código como en la evaluación semántica contextual de elementos complejos (como descripciones detalladas de imágenes complejas, gráficos o estructuras de navegación fluida).

Diseño Inclusivo Centrado en la Experiencia Humana: El SOTA defiende que el cumplimiento técnico normativo por sí solo es insuficiente; la verdadera vanguardia exige combinar el cumplimiento de las WCAG con la co-creación y pruebas directas con usuarios reales que emplean tecnologías de asistencia especializadas.

## 4. Estructura básica de WCAG 2.2

WCAG 2.2 se organiza de forma jerárquica para que sea más fácil de entender y aplicar. Esta estructura permite pasar de principios generales a requisitos concretos que pueden utilizarse durante el diseño, el desarrollo y la evaluación de una página web:

Principios (hay 4):

- **Perceptible:** La información y los componentes de la interfaz deben poder ser percibidos por los usuarios (no pueden ser invisibles para todos sus sentidos).

- **Operable:** Los componentes de la interfaz y la navegación deben poder ser manejados por los usuarios (no se puede exigir una interacción que el usuario no pueda realizar).

- **Comprensible:** La información y el manejo de la interfaz deben ser comprensibles.

- **Robusto:** El contenido debe ser lo suficientemente robusto como para que pueda ser interpretado de forma fiable por una amplia variedad de agentes de usuario, incluyendo las tecnologías de apoyo (como lectores de pantalla).

Directrices: Bajo cada principio hay varias directrices que concretan lo que se debe conseguir.

Criterios de éxito (Success Criteria): Son los requisitos concretos y comprobables. En total hay 86 criterios de éxito en WCAG 2.2.

Estos criterios se clasifican en tres niveles de conformidad:

- **Nivel A:** El nivel mínimo. Son los requisitos básicos.

- **Nivel AA:** El nivel intermedio. Es el más utilizado en leyes, normativas y auditorías de accesibilidad en todo el mundo.

- **Nivel AAA:** El nivel más alto. Es más exigente y no siempre es posible cumplirlo en todos los tipos de contenido.

En la práctica, cuando se habla de “cumplir WCAG”, casi siempre se refiere a alcanzar el nivel AA.

## 5. Principales novedades de WCAG 2.2 respecto a WCAG 2.1

WCAG 2.2 no cambia los criterios que ya existían en la versión 2.1, sino que añade nuevos. En total se añadieron 9 criterios de éxito nuevos y se eliminó uno que había quedado obsoleto (el 4.1.1 Parsing).

De esos 9 criterios nuevos, 6 son importantes para el nivel AA (el nivel que se usa en la mayoría de auditorías y leyes). Estos son:

- **2.4.11** Focus Not Obscured (Minimum) (Nivel AA): El indicador de foco del teclado no debe quedar completamente escondido detrás de otros elementos (como menús fijos o ventanas emergentes).

#### 2.5.7 Dragging Movements (Nivel AA): Si una acción se realiza arrastrando elementos, debe existir una forma alternativa de hacerla sin arrastrar.

- **2.5.8** Target Size (Minimum) (Nivel AA): Los elementos con los que se puede interactuar (botones, enlaces, etc.) deben tener un tamaño mínimo para que sean más fáciles de pulsar, especialmente en pantallas táctiles.

- **3.2.6** Consistent Help (Nivel A): Si existe ayuda (como un chat, un teléfono o un apartado de preguntas frecuentes), debe estar ubicada de forma consistente en las diferentes páginas.

- **3.3.7** Redundant Entry (Nivel A): Se debe evitar que el usuario tenga que volver a escribir información que ya había introducido antes en el mismo proceso.

- **3.3.8** Accessible Authentication (Minimum) (Nivel AA): Los procesos de inicio de sesión o autenticación no deben obligar al usuario a realizar pruebas cognitivas (como recordar una contraseña o resolver un CAPTCHA) sin ofrecer una alternativa accesible.

## 6. Adopción normativa actual

Aunque WCAG no es una ley, muchas normativas la utilizan como referencia técnica.

En el ámbito europeo, la norma más importante es la EN 301 549. Esta norma europea define los requisitos de accesibilidad para productos y servicios de tecnologías de la información y la comunicación (TIC), e incluye las WCAG como parte de sus requisitos para sitios web, documentos y software.

En septiembre de 2026 se publicó la versión EN 301 549 v4.1.1, que ya incorpora WCAG 2.2. Sin embargo, a fecha de octubre de 2026 esta nueva versión todavía no ha sido citada oficialmente en el Diario Oficial de la Unión Europea. Hasta que eso ocurra, la versión que sigue teniendo validez legal es la anterior (v3.2.1), basada en WCAG 2.1.

Se espera que la citación oficial se produzca hacia finales de noviembre de 2026. Aun así, ya es recomendable empezar a trabajar con WCAG 2.2.

## 7. Estado de desarrollo de WCAG 3.0

WCAG 3.0 es la siguiente generación de las pautas de accesibilidad. Su nombre oficial completo es W3C Accessibility Guidelines (WCAG) 3, aunque se sigue conociendo popularmente como WCAG 3.

Actualmente (octubre 2026) se encuentra en fase de Working Draft (borrador de trabajo). La última versión publicada es del 10 de septiembre de 2026.

Esto significa que:

- Todavía no es un estándar final.

- El contenido puede cambiar de forma importante en las próximas versiones.

- No se espera que se convierta en un estándar oficial (W3C Recommendation) hasta dentro de varios años (las estimaciones actuales apuntan a finales de 2027 o 2028 como muy pronto).

- El W3C ha dejado claro que WCAG 3 no va a sustituir de forma inmediata a WCAG 2. Ambas versiones coexistirán durante un tiempo.

## 8. Diferencias clave entre WCAG 2.2 y WCAG 3.0

WCAG 3 no es solo una actualización de la versión 2, sino un cambio de enfoque bastante profundo. Las diferencias más importantes son:

Alcance más amplio: Mientras que WCAG 2 se centra principalmente en el contenido web, WCAG 3 pretende cubrir también aplicaciones nativas, herramientas de autor, documentos digitales y tecnologías emergentes.

Estructura diferente: En lugar de organizarse solo en principios, directrices y criterios de éxito, WCAG 3 trabaja con “resultados esperados” (outcome statements), requisitos centrales (core requirements), requisitos adicionales y declaraciones (assertions).

Nuevo modelo de conformidad: WCAG 2 utiliza los niveles A, AA y AAA. WCAG 3 propone un único nivel de conformidad y un sistema de etiquetas (tags) que clasifican los requisitos según su impacto (por ejemplo: daño físico, riesgo, barrera o fricción). Además, introduce unos “niveles de reporte” (reporting tiers) que permiten indicar no solo si se cumple o no, sino el grado de progreso hacia la conformidad y más allá de ella.

En resumen, WCAG 3 busca ser más flexible y adaptarse mejor a diferentes contextos y tecnologías.

## 9. Conclusiones

El análisis del estado del arte muestra que la accesibilidad web combina una base normativa, herramientas de evaluación y una atención continua a la experiencia de las personas usuarias. Para el trabajo práctico del auditor, resulta importante distinguir entre los estándares publicados y las propuestas que todavía están en desarrollo.

A octubre de 2026, el estándar que se debe utilizar en la práctica para el desarrollo, las auditorías y el cumplimiento normativo es WCAG 2.2 en su nivel AA.

WCAG 3 representa la dirección futura de las pautas de accesibilidad, pero todavía se encuentra en una fase temprana de desarrollo y no debe usarse todavía como referencia de conformidad.

La recomendación actual del propio W3C es clara: la mejor forma de prepararse para el futuro es cumplir correctamente con WCAG 2.2.

### Resumen de los apartados 6 a 9

WCAG no es una ley, pero muchas normativas se basan en ella. En Europa, la norma clave es la EN 301 549, que exige accesibilidad en webs, documentos y software. Su nueva versión v4.1.1 (septiembre de 2026) ya incluye WCAG 2.2, pero todavía no está citada oficialmente en el Diario Oficial de la UE, algo que se espera para finales de noviembre. Hasta entonces, legalmente sigue vigente la v3.2.1, basada en WCAG 2.1, aunque ya conviene trabajar con WCAG 2.2.

WCAG 3.0 es la futura generación de las pautas, pero sigue en borrador y no será un estándar oficial hasta 2027 o 2028 como pronto. Además, no sustituirá a WCAG 2 de golpe: convivirán durante un tiempo. Sus novedades son tres:

Alcance: WCAG 2 nació para páginas web, y con el tiempo se ha estirado para cubrir cosas que no son web (apps móviles, PDFs, software), pero con dificultades, porque sus criterios están redactados pensando en una página con HTML. WCAG 3 se diseña desde el principio para no depender de la tecnología. Por eso habla de resultados y no de cómo implementar cada cosa.

Estructura: WCAG 2 funciona así: 4 principios, de ellos salen directrices y de ellas criterios de éxito, que son reglas concretas con una prueba de “cumple o no cumple”.

WCAG 3 cambia el punto de partida:

Resultados esperados (outcome statements): describen qué debe poder lograr la persona usuaria. Es un enfoque centrado en la experiencia, no en la regla técnica.

Requisitos centrales (core requirements): los básicos, que hay que cumplir para estar en el nivel mínimo.

Requisitos adicionales: van más allá y permiten mejorar la accesibilidad por encima del mínimo.

Declaraciones (assertions): son afirmaciones de quien desarrolla sobre lo que ha hecho. Sirven para cosas difíciles de medir con una prueba automática, como el esfuerzo de diseño o un proceso de trabajo.

Conformidad: En WCAG 2 eliges un nivel (A, AA o AAA) y todo se reduce a si cumples todos sus criterios. Si fallas uno, no cumples el nivel, aunque hayas hecho el 99 % del trabajo.

WCAG 3 propone:

Un único nivel de conformidad, en lugar de tres.

Etiquetas de impacto que clasifican cada requisito según lo grave que es para la persona: daño físico (por ejemplo, contenido que puede provocar convulsiones), riesgo, barrera (impide usar algo) o fricción (lo hace más difícil, pero se puede usar). Así se ve qué problemas son críticos y cuáles son más leves.

Niveles de reporte (reporting tiers): permiten indicar el grado de progreso. No es solo “cumple / no cumple”, sino cuánto se ha avanzado hacia la conformidad e incluso más allá de ella.

Herramientas:

Herramientas para accesibilidad web y aplicaciones

WAVE (Web Accessibility Evaluation Tool): Extensión gratuita para navegadores que muestra errores y alertas de accesibilidad directamente sobre la página web.

axe DevTools: Analizador basado en estándares WCAG que detecta fallos en código y ofrece soluciones claras.

Google Lighthouse: Herramienta integrada en el explorador Chrome que audita el rendimiento y la accesibilidad del sitio.

NVDA y VoiceOver: Lectores de pantalla gratuitos y nativos (en Windows y Mac/iOS) para comprobar cómo interactúan los usuarios ciegos.

WebAIM Contrast Checker: Utilidad web para verificar que los colores de texto y fondo tengan el contraste adecuado. [1, 2, 3]

Herramientas para accesibilidad en PDF

Adobe Acrobat Pro: Permite editar el orden de lectura, añadir etiquetas de estructura y generar texto alternativo en imágenes.

PAC (PDF Accessibility Checker): Software gratuito enfocado en verificar si un documento cumple con los estándares PDF/UA.

Comprobador de Accesibilidad de Microsoft Office: Herramienta nativa en Word o Excel para revisar la accesibilidad antes de exportar el archivo a PDF. [1, 2, 3]
