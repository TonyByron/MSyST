# Proyecto final — Borrador 1 (retención de clientes, Divvy)

Reporte ejecutivo en PDF desde `Borrador_1.Rmd` (xelatex + bookdown). Objetivo:
subir los tres criterios donde la Tarea Práctica 5 perdió puntos
(planteamiento 2.7/3, exploración 1.5/2, aspectos de supervivencia 2/3),
manteniendo narrativa y formato (1/1 y 1/1), y cerrar sin fallas importantes
de Judgment-Day ni de asesor-reporte.

## Specs

S1. "Hay que atacar las areas de oportunidad indicadas por la profesora; y
    pasar a la estructura de lo que sera el proyecto final, este es el primer
    borrador; aun asi queremos hacer el mejor trabajo posible."
S2. Requisitos del proyecto (Instrucciones_Borrador_1.md, sección proyecto):
    contexto y definición del problema; análisis descriptivo;
    pre-procesamiento (perdidos, extremos, relación entre variables,
    justificación de decisiones); adaptación a supervivencia (variable de
    falla/censura, variables de segregación, definición de tiempo);
    estimaciones no paramétricas; estadísticas relevantes; interpretación en
    contexto; pruebas de hipótesis y apoyos gráficos; conclusiones (insights);
    narrativa y storytelling.
S3. "El reporte debe ser un PDF presentable" (sin contenido innecesario,
    buen formato, gráficas limpias y homogéneas, revisión ortográfica,
    comunicación efectiva, especificaciones técnicas solo si son necesarias,
    debe incluir a los integrantes del equipo).
S4. "ignora lo referene al video del reporte, ese lo debo hacer con el equipo
    de forma conjunta, por ahora haremos el reporte".
S5. Identidad: «Divvy · Renta de bicicletas en línea» se mantiene (decisión de
    Tony, 2026-12-06).
S6. Extensión: sin tope explícito; mantener concisión ("Ser concisos", "No
    saturar con texto"); referencia de ritmo: la Tarea 5 funcionó en 7 pp.
S7. Definición de supervivencia: "Fortalecer la justificación" — mantener el
    par tiempo = `Last_Purchase_Days_Ago`, evento = `Target_Churn` y defender
    la censura y el sesgo de la medición hacia atrás (decisión de Tony,
    2026-12-06).
S8. Plantilla: usar los comandos LaTeX definidos en la plantilla
    (`tabla()`, `notatecnica`, `hallazgo`, paleta centralizada, `\titulo`)
    "en la medida de lo posible"; el pipeline de compilación no cambia.
S9. Criterio de término: "El trabajo se considerara terminado cuando tras
    hacer revisiones con Judgement-Day y Asesor-Reporte (Agentes) y no
    indiquen fallos importantes… no terminaremos con algun warning importante
    de alguno de los jueces (antes de lanzar los jueces debemos verificar que
    pueden usar los modelos disponibles de la suscripcion NaN x Gentleman
    Programming)". Tras eso, fallos menores y pulido.
S10. Preguntas previas y explicación de cada paso antes de ejecutar: "Arnamos
    primero un plan con ODD… cualquier detalle que no este perfectamente
    claro preguntamelo primero" — resuelto con el plan aprobado ("ok, podemos
    continuar").
S11. Commits en slices revisables (~400 líneas) sobre la rama de trabajo;
    push / PR / merge solo por decisión de Tony. `--no-verify` vigente (.gga
    con provider caído, estado heredado de la Tarea 5).

## Tasks

T2 | S7 | Fortalecer la definición del par de supervivencia (censura, sesgo
de medición hacia atrás, nota técnica formal; opcional: hazard por tramos)
| inline | commit `feat(reporte): justifica el par de supervivencia`
T3 | S2 | Profundizar la exploración descriptiva (tabla resumen estadístico,
contrastes estado vs experiencia; sin inflar páginas) | inline | commit
`feat(reporte): descriptiva completada con tabla resumen`
T4 | S2 | Afinar planteamiento y propuesta (pregunta de negocio, propuesta
metodológica y alcance explícitos) | inline | commit
`feat(reporte): planteamiento y propuesta nítidos`
T5 | S3 | Verificación pre-jueces: render limpio sin warnings, .log sin
"Missing character", overfull, cifras y referencias correctas | inline
T6 | S9 | Judgment-Day (sonda NaN ya verificada: jd-judge-a responde) hasta
cero severos; máximo 2 rondas de re-judgment | jueces + jd-fix-agent
T7 | S9 | Asesor-reporte hasta sin fallas importantes (PDF primero, luego
código) | asesor
T8 | S3, S9 | Pulido de fallos menores, render final y cierre con reporte de
veredictos de ambos procesos | inline

## Log

L1. petición original (verbatim): "Sigue las instrucciones de
@Instrucciones_Borrador_1.md". Contenido: retroalimentación de la Tarea 5
(10.2/12; deducciones en planteamiento 2.7/3, exploración 1.5/2, aspectos de
supervivencia 2/3), instrucciones del proyecto final, preferencia por los
comandos LaTeX de la plantilla, plan con ODD antes de escribir archivos,
término con Judgment-Day y Asesor-Reporte verificados con modelos NaN.
L2. 2026-12-06, Tony respondió: sin comentarios de la profesora (solo
puntuaciones); seguir con Divvy; extensión sin tope explícito; fortalecer la
justificación de la definición de supervivencia. Plan aprobado: "ok, podemos
continuar".
L3. 2026-12-06, T0: sonda jd-judge-a → MODE_OK (modelo NaN disponible).
Sonda de render bloqueada por modo auto pausado tras veredictos inválidos del
clasificador; Tony ajustó los permisos y se reintentó.
L4. 2026-12-06, Tony modificó los permisos ("intenta de nuevo, modifique los
permisos") → se reanuda T1.
