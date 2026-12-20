# 05 · OCTAVE Allegro

Aplica el método **OCTAVE Allegro** (SEI, Carnegie Mellon) al sistema. En lugar de repetir los 20 riesgos, parte de la **información crítica**, revisa dónde vive y cómo se podría dañar, y construye escenarios de amenaza. Sirve para comprobar si el análisis anterior los cubría.

**Documento completo:** [`octave-allegro.pdf`](octave-allegro.pdf)

## Los 8 pasos del método

| Paso | Qué se hace |
|---|---|
| 1 | Definir los criterios de medición de riesgo |
| 2 | Perfilar los activos de información |
| 3 | Identificar los contenedores (técnicos, físicos, personas) |
| 4 | Identificar áreas de preocupación |
| 5 | Identificar escenarios de amenaza |
| 6 | Identificar riesgos |
| 7 | Analizar los riesgos (puntaje relativo) |
| 8 | Elegir el enfoque de mitigación |

## Paso 1 · Criterios: qué le importa más a la UNMSM

Las áreas de impacto se ordenan de 5 (más importante) a 1. El grupo puso **trazabilidad y sanciones por encima del costo**, porque un sistema documental existe para dar valor legal a los documentos y el presupuesto se ajusta con más facilidad que un historial perdido.

| Rango | Área de impacto | Impacto alto (3) |
|---|---|---|
| 5 | Trazabilidad y valor probatorio | Se pierde o altera el historial y el documento deja de tener valor probatorio |
| 4 | Multas y sanciones | Sanción o incumplimiento de ley o norma |
| 3 | Reputación y confianza | Autoridades o comunidad pierden confianza en el sistema |
| 2 | Productividad | Retraso mayor a 1 mes o paraliza el proyecto |
| 1 | Financiero | Más del 15 % del presupuesto |

## Pasos 2 y 3 · Activos críticos y contenedores

Se eligieron 4 de los 20 activos del inventario ISO 27005, por su mayor valor CIA.

| Activo | Requisito principal | Contenedores |
|---|---|---|
| **A05** Resoluciones y documentos reservados | Confidencialidad | Aplicación, base de datos, servidores, respaldos, red, **copias impresas**, usuarios y administradores |
| **A07** Historial y trazabilidad | Integridad | Base de datos, aplicación, servidores, respaldos, administradores |
| **A08** Datos personales | Confidencialidad | Base de datos, aplicación, servicios de terceros, interfaces, usuarios y administradores |
| **A09** Credenciales y matriz de roles | Confidencialidad | Aplicación, tablas de cuentas, autenticación de terceros, administradores y equipo de desarrollo |

## Pasos 4 a 6 · Escenarios de amenaza

8 escenarios, 2 por activo. **Seis coinciden con riesgos ya identificados** y **dos son nuevos**.

| ID | Activo | Qué nos preocupa | Prob. |
|---|---|---|---|
| E1 | A05 | Un usuario de otra dependencia ve o modifica una resolución reservada por permisos mal asignados | Media |
| E2 | A05 | Un usuario autorizado imprime una resolución reservada y la deja a la vista o la lleva fuera | Baja |
| E3 | A07 | Se alteran registros de firma, visto bueno o derivación y nadie lo nota | Baja |
| E4 | A07 | Falla la base de datos o el servidor y el historial no se puede recuperar porque no hay respaldo probado | Media |
| E5 | A08 | El sistema recopila, guarda o muestra datos personales sin cumplir la Ley 29733 | Baja |
| E6 | A08 | El proveedor de firma digital o autenticación recibe datos personales y los protege mal | Baja |
| E7 | A09 | Alguien que cambió de área o dejó la universidad conserva su cuenta y entra al sistema | Media |
| E8 | A09 | Un administrador o miembro clave se va y solo él conoce las claves y la configuración de roles | Alta |

## Paso 7 · Puntaje relativo

Impacto por área (Bajo = 1, Medio = 2, Alto = 3) × rango del área, sumado. **Máximo: 45 puntos.**

*Ejemplo con E3:* Reputación 3×3 = 9 · Financiero 1×1 = 1 · Productividad 2×2 = 4 · Sanciones 3×4 = 12 · Trazabilidad 3×5 = 15 → **41 / 45**.

## Paso 8 · Pools y decisión

Matriz de riesgo relativo (Pool 1 es el más urgente):

| Probabilidad | Puntaje 30–45 | Puntaje 16–29 | Puntaje 0–15 |
|---|---|---|---|
| Alta | Pool 1 | Pool 2 | Pool 2 |
| Media | Pool 2 | Pool 2 | Pool 3 |
| Baja | Pool 3 | Pool 3 | Pool 4 |

**Regla definida por el grupo:** los Pools 1 y 2 se mitigan; el Pool 3 se mitiga si el impacto es Alto en trazabilidad o sanciones, y si no, se aplaza.

| ID | Puntaje | Prob. | Pool | Decisión |
|---|---|---|---|---|
| E4 | 37 | Media | 2 | Mitigar |
| E1 | 30 | Media | 2 | Mitigar |
| E7 | 30 | Media | 2 | Mitigar |
| E8 | 20 | Alta | 2 | Mitigar |
| **E3** | **41** | Baja | 3 | Mitigar (impacto alto en trazabilidad) |
| E6 | 29 | Baja | 3 | Mitigar y compartir (impacto alto en sanciones) |
| E5 | 26 | Baja | 3 | Mitigar (impacto alto en sanciones) |
| E2 | 25 | Baja | 3 | Aplazar |

**Resultado:** 7 escenarios se mitigan y 1 se aplaza. Ninguno cayó en el Pool 1.

## Estrategia de mitigación

| Escenario | Acciones principales | Controles NIST |
|---|---|---|
| E1 | RBAC por dependencia; pruebas de permisos; alertas y revisión de accesos a reservados | AC-03(07), AC-06, CA-08, AU-06 |
| E2 | Aplazar: registro de descargas e impresiones y revisión en cada hito | AU-12, AU-06 |
| E3 | Registros append-only; hash o firma; alertas de cambios; revisión periódica | AU-09, AU-10, AU-12, SI-07, SI-04 |
| E4 | Respaldos automáticos; plan de contingencia; pruebas de restauración | CP-09, CP-02, CP-04 |
| E5 | Revisión legal; mínimo de datos; cifrado | PT-02, PT-03, PT-05, SC-28, PM-25 |
| E6 | Contrato con SLA y cláusulas de seguridad; evaluar al proveedor; enviarle solo lo necesario | SA-09, SR-06, PM-25 |
| E7 | Procedimiento de alta, baja y cambio de área; revisión periódica de cuentas; autenticación obligatoria | AC-02, PS-04, PS-05, IA-02, AU-06 |
| E8 | Suplente por rol clave; documentar roles y claves en lugar seguro; transferir funciones | SA-05, PS-04, PS-05, PM-13 |

## Relación con los 20 riesgos anteriores

| Escenario | Riesgo previo | Comentario |
|---|---|---|
| E1, E7 | R18 | Se confirma. Se sugiere ampliar R18 para incluir el proceso de altas y bajas |
| E3 | R19 | Se confirma. Pool 3 pero se mitiga por su impacto en trazabilidad |
| E5, E6 | R11, R3 | Se confirman |
| E8 | R9 | Se confirma. Es el único con probabilidad Alta |
| **E2** | **Nuevo** | Copias impresas de documentos reservados → propuesto como **R21** |
| **E4** | **Nuevo** | Falla de la base de datos sin respaldo probado → propuesto como **R22** |

## Conclusiones

- La mayoría de los riesgos ya identificados están bien ubicados (6 de 8 escenarios coinciden).
- El método **aportó dos riesgos nuevos** (R21 y R22).
- Los de mayor puntaje (E3, E4, E1, E7) giran en torno a **trazabilidad, respaldos y permisos de acceso**.

## Limitaciones

Responsables, límites de impacto y probabilidades son **supuestos del grupo**. El método se aplicó a 4 activos, no a los 20.

