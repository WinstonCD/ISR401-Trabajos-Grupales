# 03. Votación ponderada — resultados consensuados del grupo CPR

- **Sistema:** Inscripciones universitarias
- **Grupo:** CPR
- **Responsable de la votación ponderada:** Paca Pilataza Luis Alberto
- **Estado:** puntuaciones consensuadas y aprobadas por el grupo CPR (aprobación comunicada el 28/11/2026).
- **Naturaleza de los valores:** valoraciones grupales consensuadas a partir de una propuesta técnica apoyada con IA generativa, revisada y aceptada por los tres integrantes del grupo (no corresponden a votos individuales independientes).

## Metodología, criterios y pesos

Se aplican los pesos oficiales establecidos para la actividad y una escala numérica discreta de **1 a 5** para cada criterio:

| Criterio | Sigla | Peso | Interpretación de la escala (1 a 5) | Sentido |
|---|---|---:|---|---|
| Valor de negocio | VB | 40 % | `1` = valor muy bajo; `5` = valor muy alto. | Directo |
| Riesgo técnico (viabilidad técnica) | RT | 30 % | `1` = riesgo muy alto; `5` = riesgo muy bajo. | Inverso |
| Esfuerzo (facilidad por esfuerzo) | ES | 30 % | `1` = esfuerzo muy alto; `5` = esfuerzo muy bajo. | Inverso |
| **Total** | | **100 %** | | |

La interpretación inversa en **riesgo técnico (RT)** y **esfuerzo (ES)** permite que un puntaje mayor represente siempre una condición más favorable (mayor valor de negocio, menor riesgo técnico y menor esfuerzo de implementación) dentro de una suma ponderada aditiva.

### Fórmula de cálculo

$$\text{Puntaje} = (\text{VB} \times 0{,}40) + (\text{RT} \times 0{,}30) + (\text{ES} \times 0{,}30)$$

En notación lineal: **`Puntaje = (VB × 0,40) + (RT × 0,30) + (ES × 0,30)`**. El puntaje resultante se ubica en el rango de **1,00 a 5,00** y se reporta con dos decimales.

### Correspondencia entre puntos de esfuerzo (MoSCoW) y el criterio ES

Para mantener coherencia interna con la estimación relativa en puntos de esfuerzo registrada en `tablas/02_matriz_moscow.md` (sin modificar dichos puntos ni la clasificación MoSCoW acordada), se aplica la siguiente correspondencia monotónica para asignar **ES**:

| Rango de puntos de esfuerzo (`02_matriz_moscow.md`) | Puntuación ES | Nivel de esfuerzo | Requisitos comprendidos |
|---|---:|---|---|
| 1–3 puntos | 5 | Muy bajo | R09 (2), R08 (3) |
| 4–7 puntos | 4 | Bajo | R02 (7), R06 (7) |
| 8–10 puntos | 3 | Medio | R01 (8), R05 (8), R07 (9), R04 (10) |
| 11–13 puntos | 2 | Alto | R10 (12) |
| 14 puntos o más | 1 | Muy alto | R03 (14) |

## Matriz de votación ponderada aprobada

| ID | Requisito resumido | MoSCoW acordado | Ptos. esfuerzo | VB (40 %) | RT (30 %) | ES (30 %) | Cálculo ponderado | Puntaje |
|---|---|---|---:|---:|---:|---:|---|---:|
| R01 | Acceso con credenciales institucionales | Must | 8 | 5 | 4 | 3 | 5×0,40 + 4×0,30 + 3×0,30 = 2,00 + 1,20 + 0,90 | **4,10** |
| R02 | Consulta de oferta académica y cupos | Must | 7 | 5 | 4 | 4 | 5×0,40 + 4×0,30 + 4×0,30 = 2,00 + 1,20 + 1,20 | **4,40** |
| R03 | Selección y envío de solicitud de inscripción | Must | 14 | 5 | 3 | 1 | 5×0,40 + 3×0,30 + 1×0,30 = 2,00 + 0,90 + 0,30 | **3,20** |
| R04 | Validación de prerrequisitos y cupos | Must | 10 | 5 | 2 | 3 | 5×0,40 + 2×0,30 + 3×0,30 = 2,00 + 0,60 + 0,90 | **3,50** |
| R05 | Advertencia de cruces de horario | Should | 8 | 4 | 4 | 3 | 4×0,40 + 4×0,30 + 3×0,30 = 1,60 + 1,20 + 0,90 | **3,70** |
| R06 | Consulta de historial académico | Should | 7 | 3 | 4 | 4 | 3×0,40 + 4×0,30 + 4×0,30 = 1,20 + 1,20 + 1,20 | **3,60** |
| R07 | Consulta de obligaciones financieras/bloqueos | Should | 9 | 4 | 2 | 3 | 4×0,40 + 2×0,30 + 3×0,30 = 1,60 + 0,60 + 0,90 | **3,10** |
| R08 | Notificación del resultado | Could | 3 | 3 | 4 | 5 | 3×0,40 + 4×0,30 + 5×0,30 = 1,20 + 1,20 + 1,50 | **3,90** |
| R09 | Descarga de comprobante | Could | 2 | 2 | 5 | 5 | 2×0,40 + 5×0,30 + 5×0,30 = 0,80 + 1,50 + 1,50 | **3,80** |
| R10 | Reportes administrativos agregados | Won't (por ahora) | 12 | 2 | 3 | 2 | 2×0,40 + 3×0,30 + 2×0,30 = 0,80 + 0,90 + 0,60 | **2,30** |

Los datos numéricos equivalentes se mantienen sincronizados en `datos/votacion_propuesta.csv` (con punto decimal y dos decimales).

## Justificación breve de las valoraciones

| ID | Justificación consensuada de VB, RT y ES |
|---|---|
| R01 | **VB = 5:** habilitador indispensable de identidad y control de acceso. **RT = 4:** autenticación institucional basada en mecanismos estándar, con rigor en seguridad. **ES = 3:** esfuerzo medio (8 puntos). |
| R02 | **VB = 5:** imprescindible para que el estudiante conozca asignaturas, horarios y cupos disponibles. **RT = 4:** operación de consulta de bajo riesgo técnico, considerando picos de lectura. **ES = 4:** esfuerzo bajo (7 puntos). |
| R03 | **VB = 5:** núcleo funcional del proceso de inscripción. **RT = 3:** riesgo moderado por gestión transaccional y concurrencia durante períodos de matrícula. **ES = 1:** mayor esfuerzo estimado del catálogo (14 puntos). |
| R04 | **VB = 5:** evita inscripciones inválidas y sobrecupos. **RT = 2:** riesgo técnico alto por condiciones de carrera en la validación concurrente de cupos y reglas de prerrequisitos. **ES = 3:** esfuerzo medio-alto dentro del rango (10 puntos). |
| R05 | **VB = 4:** reduce errores frecuentes de planificación estudiantil y retrabajo posterior. **RT = 4:** lógica determinista local de comparación de intervalos horarios. **ES = 3:** esfuerzo medio (8 puntos). |
| R06 | **VB = 3:** útil para planificar la matrícula, aunque puede existir una consulta académica separada. **RT = 4:** consulta de lectura sobre el registro académico. **ES = 4:** esfuerzo bajo (7 puntos). |
| R07 | **VB = 4:** importante para hacer cumplir restricciones y bloqueos institucionales. **RT = 2:** riesgo técnico alto por dependencia de integración con el registro financiero externo. **ES = 3:** esfuerzo medio (9 puntos). |
| R08 | **VB = 3:** mejora la comunicación al estudiante, aunque el estado puede consultarse dentro del sistema. **RT = 4:** envío de notificaciones sobre infraestructura estándar. **ES = 5:** esfuerzo muy bajo (3 puntos). |
| R09 | **VB = 2:** útil como respaldo documental, pero la confirmación en pantalla cubre la necesidad mínima inicial. **RT = 5:** riesgo muy bajo al generar el documento con datos ya confirmados. **ES = 5:** esfuerzo muy bajo (2 puntos). |
| R10 | **VB = 2:** aporta a la gestión posterior, pero no es indispensable para completar el flujo inicial del estudiante. **RT = 3:** consultas agregadas con posible impacto de rendimiento y control de permisos. **ES = 2:** esfuerzo alto (12 puntos). |

## Orden resultante por puntaje ponderado (de mayor a menor)

| Posición | ID | Requisito resumido | MoSCoW acordado | Puntaje |
|---:|---|---|---|---:|
| 1 | R02 | Consulta de oferta académica y cupos | Must | **4,40** |
| 2 | R01 | Acceso con credenciales institucionales | Must | **4,10** |
| 3 | R08 | Notificación del resultado | Could | **3,90** |
| 4 | R09 | Descarga de comprobante | Could | **3,80** |
| 5 | R05 | Advertencia de cruces de horario | Should | **3,70** |
| 6 | R06 | Consulta de historial académico | Should | **3,60** |
| 7 | R04 | Validación de prerrequisitos y cupos | Must | **3,50** |
| 8 | R03 | Selección y envío de solicitud de inscripción | Must | **3,20** |
| 9 | R07 | Consulta de obligaciones financieras/bloqueos | Should | **3,10** |
| 10 | R10 | Reportes administrativos agregados | Won't (por ahora) | **2,30** |

No se presentaron empates entre los diez puntajes finales.

## Análisis de discrepancias respecto de la clasificación MoSCoW

En el ranking ponderado, **R04 (3,50)** y **R03 (3,20)** —clasificados como **Must**— obtienen puntajes inferiores a **R08 (3,90)** y **R09 (3,80)** —clasificados como **Could**—. Esta diferencia responde directamente a la ponderación oficial:

- Los criterios técnicos (**RT = 30 %** y **ES = 30 %**) concentran el **60 % del puntaje total**, frente al **40 %** asignado al valor de negocio (**VB**).
- Aunque **R03** y **R04** alcanzan el máximo valor de negocio (`VB = 5`), su complejidad técnica y su carga de trabajo penalizan su puntaje global: **R03** concentra el mayor esfuerzo del catálogo (`14 puntos`, `ES = 1`) con riesgo concurrente (`RT = 3`), y **R04** combina alto riesgo técnico por concurrencia sobre cupos y reglas académicas (`RT = 2`) con esfuerzo considerable (`10 puntos`, `ES = 3`).
- Por el contrario, **R08** y **R09** poseen menor valor de negocio (`VB = 3` y `VB = 2`), pero reciben las calificaciones máximas de facilidad (`ES = 5`) y baja exposición técnica (`RT = 4` y `RT = 5`), comportándose como ganancias rápidas (*quick wins*).

**Relación entre ambas técnicas:** el ranking de la votación ponderada **no modifica ni sustituye automáticamente la clasificación MoSCoW acordada**. Ambas técnicas son complementarias:

1. **MoSCoW** fija la obligatoriedad de alcance para la primera versión (**R01–R04** permanecen como *Must*, con un 48,75 % del esfuerzo estimado, por debajo del límite del 60 %).
2. **La votación ponderada** orienta la planificación y la gestión de riesgos: identifica a **R02** y **R01** como requisitos *Must* de mayor viabilidad/facilidad inicial, señala que **R04** y **R03** requieren atención técnica temprana y mitigación de riesgos, y muestra que **R08** y **R09** solo conviene incorporarlos si queda capacidad disponible después de asegurar los requisitos *Must*.

## Registro de aprobación grupal y transparencia en el uso de IA

- **Fecha de aprobación comunicada:** 28/11/2026.
- **Integrantes del grupo CPR que revisaron y aceptaron la matriz:** Cedeño Avila Winston Damian, Paca Pilataza Luis Alberto y Rivera Suarez Jonathan Javier.
- **Responsable de documentar la votación ponderada:** Paca Pilataza Luis Alberto.
- **Modalidad de valoración:** puntuaciones consensuadas a nivel grupal; no se registran votos individuales independientes, firmas ni evidencias de sesión adicionales fuera de lo efectivamente acordado por el grupo.
- **Declaración de transparencia sobre IA generativa:** por acuerdo previo de los tres integrantes del grupo CPR, se utilizó IA generativa como apoyo técnico para proponer las puntuaciones numéricas iniciales bajo la escala definida y verificar la exactitud de los cálculos ponderados. Posteriormente, los integrantes revisaron y aceptaron dichas puntuaciones, asumiendo el grupo la validez y responsabilidad técnica de los resultados aquí registrados.
