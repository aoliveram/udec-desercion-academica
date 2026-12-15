# Módulo de uso de inteligencia artificial (borrador para discusión)

Estado: **propuesta**, todavía no está en la app. Diciembre de 2026.

La Facultad tiene interés en que la encuesta incluya preguntas sobre el uso de
inteligencia artificial (IA). Este documento reúne lo que dice la literatura,
qué escalas existen y una primera propuesta de ítems, para decidir si el
módulo entra y en qué forma.

## Por qué cabe en este estudio

El módulo no es solo un tema de interés de la Facultad: se conecta con tres
cosas que el instrumento ya mide.

1. **Red de ayuda (G2).** Si la IA reemplaza a los compañeros como fuente de
   ayuda, la red de ayuda observada se adelgaza, y no por falta de integración.
   Sin una pregunta de IA no podríamos distinguir esos dos casos.
2. **Red de confianza (G1), soledad (UCLA-3) y contactos de apoyo.** Contarle a
   una IA lo que a uno le pasa puede complementar o sustituir a las personas
   cercanas.
3. **Trato docente (incivilidad).** Preguntar si la IA explica «más claro que
   mis profesores» toca la relación con el cuerpo docente.

## Qué dice la literatura (revisión inicial, no sistemática)

**El uso es casi universal.**
- **Reino Unido:** en 2025, el 92 % de los estudiantes de pregrado usaba IA de
  alguna forma, frente al 66 % del año anterior, y el 88 % la usaba en trabajos
  evaluados (n = 1.041) [1]. La edición de 2026 reporta un 95 % [2].
- **Chile, Universidad de Chile:** el 81 % de quienes entran a primer año usa
  IA, sobre todo para resolver dudas de contenido. Solo el 18 % considera
  válido usarla para hacer trabajos o tareas [3].
- **Chile, Cadem con Instructure (2026):** el 79 % de los estudiantes la usa
  cada semana, pero solo el 45 % se siente preparado para usarla bien [4].
  Estas cifras vienen de notas de prensa; hay que revisar la metodología antes
  de citarlas.

**Uso de IA y resultados académicos.** Abbas, Jam y Khan (2024) siguieron a 494
estudiantes en tres mediciones [5]:
- La carga académica y la presión de tiempo aumentaban el uso de ChatGPT.
- El uso se asociaba con más procrastinación, más pérdida de memoria y peores
  notas.
- Los propios autores advierten que la dirección causal no es segura: quien ya
  procrastina podría usar más IA.

En la búsqueda **no apareció ningún estudio que relacione el uso de IA con la
intención de abandono o con la deserción**. Esa brecha es un argumento a favor
del módulo y hay que confirmarla con una búsqueda más sistemática.

**IA y ayuda entre pares.**
- **Entrevistas en computación:** Hou et al. (2025) entrevistaron a 17
  estudiantes de computación de pregrado. Encontraron que la búsqueda de ayuda
  pasa cada vez más por la IA, y que hay estudiantes que, cuando un compañero
  les pregunta algo, lo mandan a ChatGPT en vez de ayudarle [6]. El efecto
  alcanza incluso a quienes no usan IA, porque la ayuda de los demás llega
  mediada por ella. Es el hallazgo más cercano a nuestra pregunta de redes.
- **Encuestas y otros estudios:** otros trabajos encuentran que se prefiere el
  chatbot porque no juzga, sobre todo para preguntas que parecen «demasiado
  básicas». También encuentran que quienes evitan preguntarles a sus pares, o
  se sienten menos competentes, usan más IA. Son estudios pequeños o notas de
  prensa sobre encuestas, y falta revisarlos uno por uno.

**Uso afectivo y bienestar.** OpenAI y el MIT Media Lab (2025) hicieron un
ensayo aleatorizado de 28 días con cerca de 1.000 participantes y analizaron
unos 40 millones de conversaciones [7]:
- El uso emocional es poco frecuente y se concentra en un grupo pequeño de
  usuarios intensivos.
- El uso diario más intenso se asoció con más soledad y más dependencia.
- No es una muestra de estudiantes y los resultados no permiten afirmar
  causalidad.

## Escalas candidatas

| Escala | Qué mide | Validación | Comentario |
|---|---|---|---|
| Dependencia de la IA (DIA), Morales-García et al. (2024) [8] | Dependencia, un factor | 528 universitarios peruanos; análisis factorial exploratorio y confirmatorio; invariante por sexo | La candidata más cercana: en español, breve y con universitarios. Falta revisar los ítems y su extensión |
| Escala de uso de ChatGPT, Abbas et al. (2024) [5] | Frecuencia de uso, 8 ítems | 165 estudiantes (Pakistán) | En inglés; habría que traducirla |
| EAEIA GAD [9] | Actitud hacia la IA generativa en la docencia, 10 ítems | 156 estudiantes de ingeniería (Costa Rica) | Muestra pequeña. Mide actitud, no uso |
| EPIA-U [10] | Uso de IA en el aprendizaje, 28 ítems y 4 dimensiones, entre ellas la dependencia percibida | Solo validez de contenido (jueces) | Demasiado larga y sin validación empírica |
| Adaptaciones de UTAUT (México) [11] | Aceptación de la tecnología | Muestra por conveniencia | Mide intención de usar, lo que no nos interesa aquí |

Por la extensión de la encuesta (8 a 13 minutos), no cabe una escala completa
de más de 6 a 8 ítems. Si se usa una, la DIA es la primera que hay que revisar.

## Propuesta de ítems (una pantalla)

Se toman de la encuesta escolar del proyecto hermano (pantallas 23 y 24), se
adaptan a la universidad y se agrega un ítem para la red de ayuda. Irían
**después de las escalas y antes del contexto**, para que no condicionen las
preguntas de redes.

**Introducción:**

> Las siguientes preguntas son sobre inteligencia artificial (IA): programas
> como ChatGPT, Gemini o Claude, a los que les escribes o hablas y te
> responden.

**Frecuencia (opción única):**

| id | Ítem | Opciones | Origen |
|---|---|---|---|
| `ia_frecuencia_estudio` | Este semestre, ¿qué tan seguido has usado IA para tus estudios (entender materia, guías, ejercicios, programación o informes)? | Nunca · Menos de una vez a la semana · Una o varias veces a la semana · Todos o casi todos los días | Escolar, adaptado |

**Acuerdo, de 1 («Totalmente en desacuerdo») a 7 («Totalmente de acuerdo»),
con el formato del resto de la app:**

| id | Ítem | Conecta con | Origen |
|---|---|---|---|
| `ia_antes_que_pares` | Cuando no entiendo un ejercicio, le pregunto a la IA antes que a mis compañeros o compañeras. | G2 (red de ayuda) | Nuevo |
| `ia_explica_mejor` | Cuando no entiendo una materia, la IA me la explica más claro que mis profesores. | Trato docente | Escolar |
| `ia_aprendo_menos` | Siento que, por usar IA, aprendo menos de lo que debería. | Compromiso y autoeficacia | Nuevo |
| `ia_persona` | Trato a la IA como a una persona; por ejemplo, le hablo como a un amigo o amiga. | Soledad | Escolar |
| `ia_emocional` | Cuando me siento triste, enojado/a o nervioso/a, le cuento a la IA lo que me pasa. | G1 (confianza), soledad | Escolar |

Son seis ítems, cerca de un minuto. Se omitió el ítem escolar «Trato a la IA
como una herramienta»: casi todos estarán de acuerdo y aporta poco.

## Decisiones abiertas

1. **¿Entra el módulo?** Si entra, hay que agregarlo al protocolo y al
   consentimiento **antes de enviarlos al comité**; después sería una
   enmienda.
2. **¿Ítems propios o una escala validada (DIA)?** Los ítems propios conectan
   mejor con las redes; la DIA da comparabilidad. Se podría combinar: tres
   ítems propios y una versión breve de la DIA, si sus autores la reportan.
3. **¿Preguntamos por usos no permitidos?** Es lo que más le interesa a la
   Facultad, pero pedir que alguien declare una falta es delicado, aunque la
   encuesta sea seudonimizada, y puede bajar la tasa de respuesta. Una opción
   es preguntar por la percepción («en mi carrera, es común usar IA para hacer
   tareas completas») en vez de la conducta propia.
4. **¿Para qué la usa?** Para eso haría falta una pregunta de selección
   múltiple, que la app todavía no tiene: hay que programar ese tipo de
   pregunta.
5. **Escala de frecuencia:** cuatro categorías (como la escolar, comparable
   entre ambos proyectos) o de 1 a 7.

## Próximos pasos

- Búsqueda sistemática: IA generativa en pregrado y deserción, intención de
  abandono, búsqueda de ayuda, bienestar y procrastinación; en Scopus y WoS,
  además de SciELO para Latinoamérica.
- Conseguir los ítems de la DIA [8] y evaluar si existe una versión breve.
- Decidir los puntos de arriba con Yannely y Hernán, y luego implementarlo en
  `instrumento.py`, `preguntas-encuesta.pdf` y `decisiones.md`.

## Referencias

[1] Freeman, J. (2025). *Student Generative AI Survey 2025* (HEPI Policy Note 61). Higher Education Policy Institute. https://www.hepi.ac.uk/reports/student-generative-ai-survey-2025/

[2] HEPI (2026). *Student Generative Artificial Intelligence Survey 2026* (HEPI Report 199). https://www.hepi.ac.uk/wp-content/uploads/2026/03/HEPI-Report-199-Gen-AI-Survey-2026.pdf

[3] Universidad de Chile (2025). *Según estudio de la U. de Chile, el 81% de sus estudiantes de primer año utiliza inteligencia artificial*. https://uchile.cl/noticias/227747/mas-del-80-de-estudiantes-de-primer-ano-de-la-u-de-chile-usan-ia

[4] Cooperativa Ciencia (2026). *IA en universidades chilenas: estudio revela alto uso pero falta de preparación*. https://www.cooperativaciencia.cl/radiociencia/2026/11/25/ia-en-universidades-chilenas-estudio-revela-alto-uso-pero-falta-de-preparacion/

[5] Abbas, M., Jam, F. A., y Khan, T. I. (2024). Is it harmful or helpful? Examining the causes and consequences of generative AI usage among university students. *International Journal of Educational Technology in Higher Education, 21*, 10. https://doi.org/10.1186/s41239-024-00444-7

[6] Hou, I., Man, O., Hamilton, K., Muthusekaran, S., Johnykutty, J., Zadeh, L., y MacNeil, S. (2025). "All Roads Lead to ChatGPT": How generative AI is eroding social interactions and student learning communities. *ITiCSE 2025*. https://arxiv.org/abs/2504.09779

[7] Phang, J., et al. (2025). *Investigating affective use and emotional well-being on ChatGPT*. OpenAI y MIT Media Lab. https://arxiv.org/abs/2504.03888

[8] Morales-García, W. C., et al. (2024). Development and validation of a scale for dependence on artificial intelligence in university students. *Frontiers in Education, 9*, 1323898. https://doi.org/10.3389/feduc.2024.1323898

[9] Validación psicométrica de la EAEIA GAD: Escala de Actitud Estudiantil hacia la Inteligencia Artificial Generativa en Actividades Docentes. *Investiga.TEC*. https://revistas.tec.ac.cr/index.php/investiga_tec/article/view/8680

[10] Validación de contenido de una escala sobre el uso de la inteligencia artificial en el aprendizaje universitario (EPIA-U). *Apertura*. https://apertura.cugdl.udg.mx/index.php/apertura/article/view/2800

[11] Escala basada en UTAUT para el uso de IA en universitarios mexicanos. *Apertura, 17*(2). https://apertura.cugdl.udg.mx/index.php/apertura/en/article/download/2678/1783

Las referencias [3], [4], [9], [10] y [11] vienen de resultados de búsqueda y faltan los autores completos; hay que completarlas antes de citarlas en el informe.
