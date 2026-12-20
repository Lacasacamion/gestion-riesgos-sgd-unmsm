# 04 · ISO/IEC 27005:2018 — Activos y valoración CIA

Aplica la norma ISO/IEC 27005 al sistema: define el contexto, identifica **20 activos** (A01–A20), los valora en **Confidencialidad, Integridad y Disponibilidad**, evalúa el riesgo por activo y propone el tratamiento. Es la **base compartida** de OCTAVE Allegro y MAGERIT, que reutilizan este inventario.

**Documento completo:** [`iso-27005.pdf`](iso-27005.pdf)

## Contexto establecido (cláusula 7)

| Elemento | Decisión |
|---|---|
| **Criterios de impacto** | Misma escala 1–5 del análisis base, usada para valorar C, I y D |
| **Criterios de aceptación** | Bandas del Anexo E.2.2 sobre escala 0–8: **0–2 Bajo** (aceptable, monitoreo), **3–5 Medio** (tratar o aceptar con aprobación), **6–8 Alto** (no aceptable sin tratamiento) |
| **Alcance** | El sistema completo: procesos, información, software, interfaces con firma digital y sistemas institucionales |
| **Exclusión justificada** | Activos de sitio (edificios, energía, climatización del campus); su efecto se considera a través de A14 (servidores) |
| **Roles** | Patrocinador (aprueba criterios y acepta residuales), jefe de proyecto, propietarios de activos y equipo de desarrollo |

## Método de valoración

- **Valor del activo** = máximo de C, I y D (escala 1–5).
- **Puntaje de riesgo** = (valor − 1) + (probabilidad − 1), con resultado de 0 a 8. La probabilidad es la **mayor** entre los riesgos R1–R20 vinculados al activo.
- Es una tabla de búsqueda cualitativa, no una medida numérica exacta.

## Resultado por activo

| ID | Activo | C | I | D | Valor | Prob. | Riesgos vinculados | Puntaje | Nivel |
|---|---|---|---|---|---|---|---|---|---|
| A01 | Proceso de registro y clasificación | 3 | 4 | 3 | 4 | 3 | R14, R16 | 5 | Medio |
| A02 | Proceso de derivación y reenvío | 3 | 4 | 4 | 4 | 3 | R13, R16 | 5 | Medio |
| A03 | Proceso de revisión, visto bueno y firma | 4 | 5 | 4 | **5** | 3 | R16, R19, R20 | 6 | **Alto** |
| A04 | Proceso de archivamiento y consulta | 3 | 4 | 3 | 4 | 2 | R5, R10 | 4 | Medio |
| A05 | Resoluciones rectorales y documentos reservados | 5 | 5 | 4 | **5** | 3 | R18 | 6 | **Alto** |
| A06 | Expedientes y documentos administrativos | 3 | 4 | 4 | 4 | 3 | R10, R18 | 5 | Medio |
| A07 | Historial de acciones y trazabilidad | 3 | 5 | 3 | **5** | 2 | R19 | 5 | Medio ¹ |
| A08 | Datos personales de usuarios | 4 | 3 | 2 | 4 | 2 | R11 | 4 | Medio |
| A09 | Credenciales y matriz de roles y permisos | 5 | 5 | 3 | **5** | 3 | R18 | 6 | **Alto** |
| A10 | Aplicación del sistema | 3 | 4 | 4 | 4 | 4 | R5, R7, R17, R20 | 6 | **Alto** |
| A11 | Base de datos y repositorio documental | 5 | 5 | 4 | **5** | 3 | R18, R19 | 6 | **Alto** |
| A12 | Servicios de firma digital y autenticación (terceros) | 4 | 5 | 4 | **5** | 3 | R3, R5, R20 | 6 | **Alto** |
| A13 | Interfaces con sistemas institucionales | 3 | 4 | 3 | 4 | 3 | R4, R20 | 5 | Medio |
| A14 | Servidores y alojamiento | 4 | 4 | 5 | **5** | 2 | R3, R4 | 5 | Medio ¹ |
| A15 | Copias de respaldo | 4 | 4 | 3 | 4 | 2 | R3, R4 | 4 | Medio |
| A16 | Red institucional y acceso remoto | 4 | 3 | 4 | 4 | 2 | R1, R3, R4 | 4 | Medio |
| A17 | Equipo de desarrollo | 3 | 3 | 4 | 4 | 4 | R1, R9 | 6 | **Alto** |
| A18 | Usuarios de las dependencias | 3 | 3 | 3 | 3 | 4 | R8, R14, R15 | 5 | Medio |
| A19 | Administradores y personal de operación | 4 | 4 | 3 | 4 | 4 | R9, R18 | 6 | **Alto** |
| A20 | Documentación del proyecto y de usuario | 2 | 3 | 3 | 3 | 4 | R6, R7, R17 | 5 | Medio |

¹ **Raro pero severo:** valor 5 con baja probabilidad. Quedan en Medio por la matriz, pero se tratan con prioridad de nivel Alto (la norma advierte que estos riesgos deben considerarse aunque su control no se justifique solo en lo económico).

**Distribución:** 7 activos con valor 5 (A03, A05, A07, A09, A11, A12, A14), 11 con valor 4 y 2 con valor 3. **8 activos en nivel Alto, 12 en Medio, ninguno Bajo.**

## Amenazas y vulnerabilidades (ejemplos)

Cada activo se empareja con una amenaza del Anexo C y una vulnerabilidad del Anexo D, que juntas forman el escenario de incidente.

| Activo | Amenaza | Vulnerabilidad | CIA afectada |
|---|---|---|---|
| A03 Firma | Negación de acciones; falsificación de derechos | Falta de prueba de envío o recepción; falta de rastro de auditoría | I |
| A05 Reservados | Divulgación; abuso de derechos | Derechos de acceso mal asignados; falta de procedimientos para información clasificada | C |
| A07 Historial | Corrupción de datos; abuso de derechos | Falta de rastro de auditoría y de auditorías regulares | I |
| A09 Credenciales | Falsificación de derechos | Mala gestión de contraseñas; falta de procedimiento de alta y baja | C, I |
| A11 Base de datos | Corrupción de datos; divulgación | Derechos mal asignados; **falta de copias de respaldo** | C, I, D |
| A12 Servicios de terceros | Falla de mantenibilidad del sistema | SLA insuficiente; dependencia de terceros | D, I |

## Tratamiento propuesto

Opciones de la norma: modificar, retener, evitar, compartir. Se usan los controles NIST como catálogo.

| Opción | Activos |
|---|---|
| **Modificar** (introducir o ajustar controles) | A01–A11, A13, A15–A20 |
| **Compartir y modificar** | A12 (SLA y evaluación de proveedores) |
| **Modificar y compartir con la UNMSM** | A14 |
| **Retener** | R12 (cambio de autoridades), con monitoreo y ratificación en cada hito |
| **Evitar** | Ninguna: la gestión documental electrónica es el objetivo del proyecto |

Se propone **CP-09 (respaldo del sistema)** como control adicional para A11 y A15.

**Prioridad y plazos dentro de los 12 meses:**

| Prioridad | Activos | Plazo |
|---|---|---|
| 1 | A03, A05, A07, A09, A10, A11, A12, A14, A17, A19 | Meses 1–4 (antes del diseño técnico y del primer hito) |
| 2 | A01, A02, A06, A08, A13 | Meses 4–8 (durante el desarrollo) |
| 3 | A04, A15, A16, A18, A20 | Meses 8–12 (antes del paso a producción) |

## Hallazgos importantes

- **Seis de los ocho activos altos** son información o servicios de los que depende la **validez legal** de los documentos; dos son personal.
- **Agregación:** la suma de varios riesgos medios puede ser un riesgo mayor; los 12 activos en Medio comparten amenazas (error de uso, abuso de derechos) y se revisan como conjunto.
- **Diferencia con el análisis base:** al considerar el valor CIA, activos vinculados a riesgos de nivel 12 (como A02, A06 o A13) quedan en Medio, y **A17 y A19 suben a Alto** por la alta probabilidad de R9.
- **R2 y R12** son transversales (afectan a todos los activos) y se tratan como riesgos de proyecto.

## Limitaciones

La probabilidad de cada activo se **toma de los riesgos R1–R20 ya identificados**, por lo que este análisis no puede detectar un riesgo que falte en esa lista. Ese es el motivo por el que OCTAVE y MAGERIT encuentran el hueco de los respaldos (R22) que aquí queda en Medio; ver [`07-comparativa.md`](../07-comparativa.md). Propietarios de activos propuestos, pendientes de confirmar con la UNMSM.
