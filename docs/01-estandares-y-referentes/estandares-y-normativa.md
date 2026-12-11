# Estándares y normativa de accesibilidad web

## 1. Introducción

Las **Web Content Accessibility Guidelines (WCAG)** son las Pautas de
Accesibilidad para el Contenido Web desarrolladas por el **World Wide
Web Consortium (W3C)** a través de su iniciativa **Web Accessibility
Initiative (WAI)**.

Su objetivo es establecer criterios que permitan que las páginas web,
las aplicaciones y el contenido digital sean accesibles para personas
con distintas capacidades, incluidas aquellas con discapacidades
visuales, auditivas, físicas, cognitivas o neurológicas.

La accesibilidad web no consiste únicamente en permitir el uso de
lectores de pantalla. También implica facilitar la navegación mediante
teclado, proporcionar suficiente contraste, utilizar textos
comprensibles, evitar barreras en formularios y garantizar que el
contenido funcione correctamente en diferentes dispositivos.

La accesibilidad debe tenerse en cuenta durante todo el ciclo de vida de
un proyecto: desde el diseño inicial hasta el desarrollo, las pruebas,
la publicación y el mantenimiento.

La referencia técnica principal de este documento es **WCAG 2.2**,
publicada como recomendación del W3C el 5 de octubre de 2023.

Referencia oficial: [WCAG 2.2 --- W3C](https://www.w3.org/TR/WCAG22/).

### 1.1. Los cuatro principios fundamentales de WCAG

WCAG organiza sus criterios de accesibilidad alrededor de cuatro
principios fundamentales, conocidos como POUR.

  -----------------------------------------------------------------------
  Principio               Descripción             Ejemplo práctico
  ----------------------- ----------------------- -----------------------
  Perceptible             La información debe     Añadir textos
                          poder percibirse        alternativos a las
                          mediante los sentidos.  imágenes.

  Operable                Los componentes y la    Permitir navegar
                          navegación deben poder  mediante teclado.
                          utilizarse.             

  Comprensible            La información y el     Utilizar etiquetas
                          funcionamiento deben    claras en formularios.
                          ser fáciles de          
                          entender.               

  Robusto                 El contenido debe poder Utilizar HTML semántico
                          interpretarse mediante  correctamente.
                          diferentes navegadores  
                          y tecnologías de        
                          asistencia.             
  -----------------------------------------------------------------------

Estos cuatro principios constituyen la base para evaluar la
accesibilidad de una página web.

Referencia: [Understanding the Four Principles of Accessibility ---
W3C](https://www.w3.org/WAI/WCAG22/Understanding/intro.html).

### 1.2. Niveles de conformidad

WCAG establece tres niveles de conformidad:

-   **Nivel A:** recoge los requisitos básicos de accesibilidad.
-   **Nivel AA:** incorpora requisitos adicionales y representa el nivel
    de referencia habitual en numerosos proyectos y marcos normativos.
-   **Nivel AAA:** establece requisitos más exigentes para conseguir un
    mayor grado de accesibilidad.

Los niveles son acumulativos. Para alcanzar el nivel AA es necesario
cumplir los criterios de los niveles A y AA.

Para evaluar un sitio web no basta con comprobar algunos elementos
aislados. Es necesario analizar los criterios de éxito aplicables al
contenido y al alcance de la evaluación.

Referencia: [Understanding Conformance ---
W3C](https://www.w3.org/WAI/WCAG22/Understanding/conformance).

------------------------------------------------------------------------

## 2. Organismos y referentes internacionales

### 2.1. W3C y WAI

El **World Wide Web Consortium (W3C)** es una organización internacional
que desarrolla estándares y recomendaciones para garantizar el
crecimiento y la interoperabilidad de la Web.

Dentro de esta organización, la **Web Accessibility Initiative (WAI)**
se centra específicamente en mejorar la accesibilidad digital.

WAI publica estándares, recomendaciones, técnicas de implementación y
materiales de formación destinados a diseñadores, desarrolladores,
evaluadores y organizaciones.

Entre sus principales recursos destacan:

-   WCAG: pautas para garantizar la accesibilidad del contenido web.
-   ATAG: pautas para las herramientas utilizadas para crear contenido.
-   UAAG: pautas para navegadores y otros agentes de usuario.
-   WAI-ARIA: especificaciones para mejorar la información semántica de
    componentes e interfaces dinámicas.

Estos recursos cubren diferentes partes del ecosistema web. No se
centran exclusivamente en el contenido final, sino también en las
herramientas que lo producen y en los programas que permiten
visualizarlo e interactuar con él.

**Importancia para el auditor:**

Los estándares del W3C proporcionan una base técnica reconocida para
identificar problemas de accesibilidad y establecer recomendaciones de
mejora.

Referencia: [W3C WAI --- Standards and
Guidelines](https://www.w3.org/WAI/standards-guidelines/).

### 2.2. ATAG: Authoring Tool Accessibility Guidelines

**ATAG** establece pautas de accesibilidad para las herramientas de
autoría, como editores web, sistemas de gestión de contenidos (CMS),
plataformas de publicación y herramientas utilizadas para crear
contenido digital.

Persigue dos objetivos principales:

1.  Que las propias herramientas de autoría sean accesibles para las
    personas que las utilizan.
2.  Que estas herramientas faciliten la creación de contenido accesible.

ATAG se divide en dos grandes partes:

-   **Parte A:** aborda la accesibilidad de la interfaz de la propia
    herramienta de autoría.
-   **Parte B:** se centra en las funcionalidades que ayudan a los
    autores a producir contenido accesible.

**Ejemplo práctico:**

Un gestor de contenidos debería permitir introducir textos alternativos
en las imágenes, utilizar encabezados correctamente estructurados y
ofrecer avisos cuando se detecten posibles problemas de accesibilidad.

También debería permitir que una persona con discapacidad pueda utilizar
todas sus funciones mediante tecnologías de asistencia.

**Importancia para el auditor:**

ATAG permite identificar si las herramientas utilizadas para desarrollar
y mantener un sitio web facilitan o dificultan la creación de contenido
accesible.

Referencia: [ATAG 2.0 --- W3C](https://www.w3.org/TR/ATAG20/).

### 2.3. UAAG: User Agent Accessibility Guidelines

**UAAG** se centra en los agentes de usuario, es decir, los programas
que permiten acceder al contenido digital, como navegadores web,
reproductores multimedia y otras aplicaciones.

Su objetivo es mejorar:

-   La accesibilidad de la propia interfaz del navegador o aplicación.
-   La interacción con las tecnologías de asistencia.
-   Las posibilidades de configuración de la presentación del contenido.
-   La navegación mediante diferentes dispositivos de entrada.

**Ejemplo práctico:**

Un navegador debería permitir utilizar sus funciones mediante teclado,
facilitar el aumento del tamaño del texto y ofrecer compatibilidad con
lectores de pantalla.

También debe proporcionar mecanismos para que los usuarios puedan
controlar aspectos de la presentación del contenido.

**Importancia para el auditor:**

UAAG ayuda a comprender que la accesibilidad no depende exclusivamente
del código de una página web. También influyen las herramientas que
utiliza cada persona para acceder a ella.

**Nota:** UAAG 2.0 es un documento técnico del W3C, pero no alcanzó el
estado formal de recomendación W3C.

Referencia: [UAAG 2.0 --- W3C](https://www.w3.org/TR/UAAG20/).

### 2.4. WAI-ARIA: Accessible Rich Internet Applications

**WAI-ARIA** proporciona atributos que permiten comunicar información
semántica sobre componentes web a las tecnologías de asistencia.

Resulta especialmente útil en interfaces dinámicas que contienen:

-   Menús personalizados.
-   Pestañas.
-   Cuadros de diálogo.
-   Controles desplegables.
-   Componentes interactivos complejos.
-   Actualizaciones dinámicas de contenido.

Mediante atributos ARIA se pueden definir roles, nombres, propiedades y
estados de los componentes.

**Buenas prácticas de implementación:**

1.  Priorizar los elementos HTML nativos cuando sean adecuados.
2.  No utilizar atributos ARIA que contradigan la semántica del
    elemento.
3.  Gestionar correctamente el foco y la navegación mediante teclado.
4.  Comunicar el estado de los controles y los mensajes relevantes.
5.  Comprobar la compatibilidad con diferentes tecnologías de
    asistencia.
6.  Evitar utilizar atributos ARIA innecesarios.

**Ejemplo práctico:**

Un botón que despliega un menú puede utilizar el atributo
`aria-expanded` para comunicar si el menú está abierto o cerrado.

De esta forma, un lector de pantalla puede transmitir al usuario el
estado actual del componente.

ARIA no hace accesible automáticamente un componente. Debe combinarse
con una implementación correcta de su comportamiento, su teclado y su
gestión del foco.

**Importancia para el auditor:**

WAI-ARIA resulta especialmente relevante al evaluar aplicaciones web
modernas que utilizan JavaScript y componentes personalizados.

Referencia: [WAI-ARIA 1.2 --- W3C](https://www.w3.org/TR/wai-aria-1.2/).

### 2.5. WCAG2ICT

**WCAG2ICT** proporciona orientación para aplicar los criterios de WCAG
2 a documentos electrónicos y software que no son páginas web.

Puede resultar útil al evaluar:

-   Documentos PDF.
-   Documentos electrónicos.
-   Aplicaciones de escritorio.
-   Aplicaciones nativas.
-   Interfaces de software.

Su objetivo es explicar cómo interpretar los criterios de WCAG cuando se
aplican a entornos tecnológicos diferentes de una página web
tradicional.

**Ejemplo práctico:**

Al evaluar un documento PDF, pueden analizarse aspectos como la
estructura de encabezados, el orden de lectura, los textos alternativos
y la identificación de los elementos del documento.

**Importancia para el auditor:**

Este referente amplía el contexto de la accesibilidad digital y permite
comprender que muchas barreras también aparecen fuera de las páginas
web.

Es importante entender que se trata de orientación para interpretar y
aplicar los criterios, no de un sustituto de WCAG ni de una obligación
legal independiente por sí misma.

Referencia: [WCAG2ICT --- W3C](https://www.w3.org/TR/wcag2ict-22/).

### 2.6. WCAG 3

**WCAG 3** es una iniciativa del W3C orientada al desarrollo de futuras
pautas de accesibilidad.

Su objetivo es ampliar y evolucionar los enfoques actuales de evaluación
para responder a las necesidades de diferentes tipos de contenido y
tecnologías digitales.

Entre sus ámbitos de interés se encuentran:

-   Sitios web.
-   Aplicaciones.
-   Herramientas de creación.
-   Publicaciones digitales.
-   Nuevas tecnologías y entornos interactivos.

WCAG 3 propone un enfoque de evaluación diferente al modelo tradicional
de WCAG 2 y continúa en desarrollo.

**Importancia para el auditor:**

Permite conocer la evolución de los estándares de accesibilidad y
anticipar futuras metodologías de evaluación.

**Nota:** mientras siga siendo un borrador, no debe presentarse como
sustituto definitivo de WCAG 2.2. Para evaluar la conformidad de un
proyecto actual debe utilizarse el estándar publicado que corresponda.

Referencia: [WCAG 3 --- W3C](https://www.w3.org/TR/wcag-3.0/).

------------------------------------------------------------------------

## 3. Normativa europea

Es fundamental distinguir entre un estándar técnico y una obligación
legal.

Los estándares técnicos, como WCAG, proporcionan criterios para diseñar
y evaluar contenido accesible. Las leyes y normas establecen las
obligaciones que deben cumplir las organizaciones, los servicios y los
productos incluidos en sus respectivos ámbitos de aplicación.

### 3.1. EN 301 549

La norma europea **EN 301 549** establece requisitos de accesibilidad
para productos y servicios de tecnologías de la información y la
comunicación (TIC).

Su ámbito incluye diferentes elementos del entorno digital:

-   Sitios web.
-   Aplicaciones móviles.
-   Software.
-   Documentos electrónicos.
-   Equipos y dispositivos.
-   Servicios digitales.

La norma no se limita a enumerar criterios de accesibilidad, sino que
también incorpora procedimientos de prueba y metodologías de evaluación.

Es un referente especialmente importante en el ámbito europeo porque
relaciona los requisitos técnicos de accesibilidad con diferentes
disposiciones legislativas.

**Relación con WCAG:**

La norma incorpora requisitos relacionados con WCAG para la evaluación
de contenido web. Sin embargo, su alcance es más amplio y contempla
otros productos y servicios TIC.

**Importancia para el auditor:**

EN 301 549 permite disponer de una referencia técnica europea para
evaluar la accesibilidad de diferentes tipos de productos y servicios
digitales.

Es necesario consultar la edición aplicable y comprobar su relación con
la normativa correspondiente, ya que la publicación de una nueva versión
técnica no implica automáticamente su armonización jurídica.

Referencias:

-   [ETSI --- EN 301 549](https://www.etsi.org/standards).
-   [Comisión Europea --- Standards and
    Harmonisation](https://digital-strategy.ec.europa.eu/en/policies/web-accessibility-directive-standards-and-harmonisation).

### 3.2. Directiva (UE) 2016/2102

La **Directiva (UE) 2016/2102**, aprobada el 26 de octubre de 2016,
regula la accesibilidad de los sitios web y las aplicaciones para
dispositivos móviles de los organismos del sector público de los Estados
miembros de la Unión Europea.

Su finalidad es mejorar el acceso de todas las personas a la información
y a los servicios públicos digitales.

Entre sus principales objetivos destacan:

-   Garantizar que los servicios digitales públicos sean accesibles.
-   Reducir las barreras de acceso a la información.
-   Mejorar la igualdad de oportunidades.
-   Establecer mecanismos de seguimiento y control.
-   Facilitar la presentación de reclamaciones relacionadas con la
    accesibilidad.

La directiva contempla mecanismos como las declaraciones de
accesibilidad y los procedimientos de comunicación para informar sobre
posibles incumplimientos.

**Ejemplo práctico:**

Una administración pública debe tener en cuenta los requisitos de
accesibilidad en su portal web y en sus aplicaciones móviles para que
las personas puedan consultar información y realizar trámites sin
barreras evitables.

**Importancia para el auditor:**

Esta directiva constituye una de las principales referencias legales
para evaluar la accesibilidad de los sitios web y las aplicaciones
móviles del sector público.

Referencia: [EUR-Lex --- Directiva (UE)
2016/2102](https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX:32016L2102).

### 3.3. Directiva (UE) 2019/882: Acta Europea de Accesibilidad

La **Directiva (UE) 2019/882**, conocida como Acta Europea de
Accesibilidad o European Accessibility Act (EAA), establece requisitos
de accesibilidad para determinados productos y servicios.

Su finalidad es mejorar la accesibilidad en el mercado europeo y reducir
las diferencias entre los requisitos aplicables en los distintos Estados
miembros.

Entre los productos y servicios incluidos en su ámbito se encuentran
determinados:

-   Equipos informáticos de uso general.
-   Terminales de autoservicio.
-   Servicios de comunicaciones electrónicas.
-   Servicios que proporcionan acceso a contenidos audiovisuales.
-   Servicios relacionados con el transporte de viajeros.
-   Servicios bancarios para consumidores.
-   Libros electrónicos y sus programas de lectura.
-   Servicios de comercio electrónico.

La directiva contempla también exclusiones, excepciones y condiciones
específicas de aplicación.

Sus requisitos son aplicables desde el 28 de junio de 2025, de acuerdo
con las condiciones y disposiciones previstas en la propia directiva.

**Ejemplo práctico:**

Una plataforma de comercio electrónico incluida en su ámbito debe tener
en cuenta que sus procesos de navegación, selección de productos,
identificación y pago deben cumplir los requisitos de accesibilidad
aplicables.

**Importancia para el auditor:**

Esta directiva amplía la importancia de la accesibilidad más allá de las
administraciones públicas, ya que afecta a determinados productos y
servicios ofrecidos por operadores económicos.

Es importante no asumir que todas las páginas web privadas están
sometidas exactamente a las mismas obligaciones. La aplicación depende
del tipo de producto o servicio, de las exclusiones previstas y de la
legislación nacional correspondiente.

Referencia: [EUR-Lex --- Directiva (UE)
2019/882](https://eur-lex.europa.eu/eli/dir/2019/0882).

------------------------------------------------------------------------

## 4. Normativa española

### 4.1. Real Decreto 1112/2018

En España, el **Real Decreto 1112/2018, de 7 de septiembre**, regula la
accesibilidad de los sitios web y las aplicaciones para dispositivos
móviles del sector público dentro de su ámbito de aplicación.

Esta disposición incorpora al ordenamiento español los requisitos
relacionados con la Directiva (UE) 2016/2102.

Entre sus principales aspectos destacan:

-   Requisitos de accesibilidad para sitios web y aplicaciones móviles.
-   Declaraciones de accesibilidad.
-   Mecanismos de comunicación y reclamación.
-   Seguimiento y revisión del cumplimiento.
-   Responsabilidades de las entidades incluidas en su ámbito de
    aplicación.

También contempla aspectos relacionados con documentos electrónicos,
formularios, contenidos multimedia y procesos de identificación,
autenticación, firma y pago.

**Ejemplo práctico:**

Una universidad pública debe prestar atención a la accesibilidad de su
página web, sus formularios de matrícula, sus documentos descargables y
los procedimientos digitales que ofrece a sus estudiantes.

**Importancia para el auditor:**

Es una de las referencias legales más importantes para evaluar la
accesibilidad digital de las administraciones y entidades incluidas en
el ámbito de aplicación español.

Referencia: [BOE --- Real Decreto
1112/2018](https://www.boe.es/eli/es/rd/2018/09/07/1112).

### 4.2. Real Decreto 193/2023

Como referencia normativa española complementaria, destaca el **Real
Decreto 193/2023, de 21 de marzo**, por el que se regulan las
condiciones básicas de accesibilidad y no discriminación de las personas
con discapacidad para el acceso y utilización de los bienes y servicios
a disposición del público.

Esta disposición establece condiciones básicas de accesibilidad en
diferentes ámbitos de los bienes y servicios disponibles para la
ciudadanía.

Su artículo 14 aborda la información y la comunicación accesibles.

También contempla aspectos relacionados con la accesibilidad de sitios
web y aplicaciones móviles no financiados con fondos públicos cuyo
contenido se refiera a bienes y servicios a disposición del público.

**Importancia para el auditor:**

Permite ampliar el análisis del contexto normativo español y tener en
cuenta que la accesibilidad digital también puede estar relacionada con
servicios ofrecidos fuera del sector público.

Referencia: [BOE --- Real Decreto
193/2023](https://www.boe.es/buscar/act.php?id=BOE-A-2023-7417).

------------------------------------------------------------------------

## 5. Comparativa de estándares y normativa

La siguiente tabla resume las principales referencias estudiadas y su
utilidad para un proyecto de auditoría de accesibilidad.

  ------------------------------------------------------------------------
  Referencia        Tipo              Ámbito principal  Utilidad
  ----------------- ----------------- ----------------- ------------------
  WCAG 2.2          Estándar técnico  Contenido web     Evaluar criterios
                                                        de accesibilidad.

  W3C / WAI         Organización e    Estándares web    Proporcionar
                    iniciativa                          recursos y
                                                        recomendaciones.

  ATAG 2.0          Estándar técnico  Herramientas de   Evaluar
                                      autoría           herramientas de
                                                        creación de
                                                        contenido.

  UAAG 2.0          Pautas técnicas   Navegadores y     Comprender la
                                      agentes de        accesibilidad de
                                      usuario           las herramientas
                                                        de acceso.

  WAI-ARIA 1.2      Especificación    Interfaces        Mejorar la
                    técnica           dinámicas         información
                                                        semántica para
                                                        tecnologías de
                                                        asistencia.

  WCAG2ICT          Documento de      Documentos y      Interpretar
                    orientación       software no web   criterios de
                                                        accesibilidad
                                                        fuera de la web.

  WCAG 3            Borrador técnico  Futuras pautas de Conocer la
                                      accesibilidad     evolución de los
                                                        estándares.

  EN 301 549        Norma europea     Productos y       Establecer
                                      servicios TIC     requisitos y
                                                        procedimientos de
                                                        evaluación.

  Directiva         Legislación       Sector público    Regular la
  2016/2102         europea                             accesibilidad web
                                                        pública.

  Directiva         Legislación       Determinados      Ampliar las
  2019/882          europea           productos y       obligaciones de
                                      servicios         accesibilidad.

  RD 1112/2018      Legislación       Sector público    Aplicar los
                    española                            requisitos de
                                                        accesibilidad en
                                                        España.

  RD 193/2023       Legislación       Bienes y          Establecer
                    española          servicios a       condiciones
                                      disposición del   básicas de
                                      público           accesibilidad y no
                                                        discriminación.
  ------------------------------------------------------------------------

------------------------------------------------------------------------

## 6. Aplicación de los referentes al auditor WCAG

Los estándares y las disposiciones normativas descritos constituyen la
base documental para el desarrollo de un auditor de accesibilidad web.

Su utilización permite establecer qué aspectos deben evaluarse, qué
criterios técnicos deben tenerse en cuenta y qué referencias respaldan
las recomendaciones de mejora.

Para aplicar correctamente estos referentes, es importante diferenciar
entre tres niveles.

### 6.1. Criterios técnicos de evaluación

WCAG proporciona criterios de éxito que pueden utilizarse para
identificar problemas concretos de accesibilidad.

Por ejemplo:

-   Ausencia de texto alternativo en imágenes informativas.
-   Contraste insuficiente entre texto y fondo.
-   Elementos interactivos que no pueden utilizarse mediante teclado.
-   Formularios sin etiquetas adecuadas.
-   Componentes que no comunican correctamente su estado.

### 6.2. Referencias normativas

Las normas y disposiciones legales permiten identificar qué requisitos
son aplicables dependiendo del tipo de organización, producto o servicio
evaluado.

No todos los proyectos tienen las mismas obligaciones. Por eso es
necesario identificar primero el ámbito de aplicación correspondiente.

### 6.3. Utilización de los resultados

Los resultados del auditor deben permitir:

1.  Identificar los problemas detectados.
2.  Relacionarlos con los criterios técnicos correspondientes.
3.  Explicar por qué representan una barrera de accesibilidad.
4.  Proponer posibles soluciones.
5.  Facilitar una revisión posterior para comprobar las mejoras.

**Ejemplo práctico:**

Si el auditor detecta una imagen informativa sin texto alternativo,
puede relacionar el problema con el criterio WCAG 1.1.1 (Contenido no
textual), identificar el elemento afectado y recomendar la incorporación
de una alternativa textual adecuada.

De esta manera, el resultado no se limita a señalar un error, sino que
proporciona información útil para corregirlo.

------------------------------------------------------------------------

## 7. Conclusiones

Los estándares y referentes normativos de accesibilidad constituyen la
base para desarrollar soluciones digitales más inclusivas.

WCAG 2.2 proporciona los criterios técnicos fundamentales para evaluar
la accesibilidad del contenido web, mientras que otros recursos del W3C,
como ATAG, UAAG y WAI-ARIA, permiten ampliar el análisis a las
herramientas de creación, los agentes de usuario y los componentes de
las interfaces.

Por otra parte, EN 301 549 y las disposiciones europeas y españolas
establecen referencias técnicas y obligaciones legales que deben tenerse
en cuenta dependiendo del ámbito del proyecto.

Para el desarrollo del auditor WCAG, es importante utilizar estas
referencias de forma conjunta, manteniendo una relación clara entre los
problemas detectados, los criterios de accesibilidad y las
recomendaciones de mejora.

Un auditor de accesibilidad no debe limitarse a encontrar errores
técnicos. También debe ayudar a comprender las barreras que pueden
encontrar las personas usuarias y facilitar su corrección.

------------------------------------------------------------------------

## 8. Referencias bibliográficas y fuentes oficiales

Las siguientes fuentes se han seleccionado por proceder de organismos
responsables de los estándares y de la legislación mencionada.

### 8.1. Estándares y documentación del W3C

1.  W3C. *Web Content Accessibility Guidelines (WCAG) 2.2*.\
    https://www.w3.org/TR/WCAG22/

2.  W3C WAI. *WCAG Overview*.\
    https://www.w3.org/WAI/standards-guidelines/wcag/

3.  W3C WAI. *Understanding the Four Principles of Accessibility*.\
    https://www.w3.org/WAI/WCAG22/Understanding/intro.html

4.  W3C. *Authoring Tool Accessibility Guidelines (ATAG) 2.0*.\
    https://www.w3.org/TR/ATAG20/

5.  W3C. *User Agent Accessibility Guidelines (UAAG) 2.0*.\
    https://www.w3.org/TR/UAAG20/

6.  W3C. *Accessible Rich Internet Applications (WAI-ARIA) 1.2*.\
    https://www.w3.org/TR/wai-aria-1.2/

7.  W3C. *Guidance on Applying WCAG 2 to Non-Web Information and
    Communications Technologies*.\
    https://www.w3.org/TR/wcag2ict-22/

8.  W3C. *WCAG 3.0 Working Draft*.\
    https://www.w3.org/TR/wcag-3.0/

### 8.2. Normativa europea y española

9.  ETSI. *EN 301 549 --- Accessibility requirements for ICT products
    and services*.\
    https://www.etsi.org/standards

10. Comisión Europea. *Web Accessibility Directive --- Standards and
    Harmonisation*.\
    https://digital-strategy.ec.europa.eu/en/policies/web-accessibility-directive-standards-and-harmonisation

11. Parlamento Europeo y Consejo. *Directiva (UE) 2016/2102*.\
    https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX:32016L2102

12. Boletín Oficial del Estado. *Real Decreto 1112/2018, de 7 de
    septiembre*.\
    https://www.boe.es/eli/es/rd/2018/09/07/1112

13. Parlamento Europeo y Consejo. *Directiva (UE) 2019/882*.\
    https://eur-lex.europa.eu/eli/dir/2019/0882

14. Boletín Oficial del Estado. *Real Decreto 193/2023, de 21 de
    marzo*.\
    https://www.boe.es/buscar/act.php?id=BOE-A-2023-7417

### 8.3. Criterio de consulta

Se han priorizado las fuentes oficiales del W3C, WAI, ETSI, Comisión
Europea, EUR-Lex y BOE.

Las referencias técnicas y legales deben consultarse en su versión
vigente y teniendo en cuenta el ámbito de aplicación correspondiente. La
publicación de una nueva versión de un estándar no implica
automáticamente que esta haya sido incorporada a todas las referencias
legales aplicables.
