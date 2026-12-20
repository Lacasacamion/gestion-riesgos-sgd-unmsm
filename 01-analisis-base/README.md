# 01 · Análisis base de riesgos (R1–R20)

Punto de partida de todo el repositorio. Identifica **20 riesgos del proyecto** del Sistema de Gestión Documental de la UNMSM, los clasifica con una matriz probabilidad × impacto y define una medida de respuesta para cada uno.

📄 **Documento completo:** [`analisis-riesgos-base.pdf`](analisis-riesgos-base.pdf)

## Contexto

| | |
|---|---|
| **Sistema** | Gestión de resoluciones rectorales, oficios, informes y expedientes: registro, clasificación, derivación, visto bueno, firma, archivamiento, consulta y seguimiento |
| **Requisitos clave** | Usuarios y niveles de acceso por dependencia; historial de acciones para trazabilidad |
| **Presupuesto** | S/ 550 000 |
| **Plazo** | 12 meses de desarrollo |

## Escalas usadas

**Probabilidad**

| Nivel | Valor | Descripción |
|---|---|---|
| Muy bajo | 1 | Hasta 10 %. Solo en circunstancias excepcionales |
| Bajo | 2 | Más de 10 % y hasta 30 % |
| Medio | 3 | Más de 30 % y hasta 50 %. Hay antecedentes en el sector público |
| Alto | 4 | Más de 50 % y hasta 80 %. Presente en la mayoría de proyectos similares |
| Muy alto | 5 | Más de 80 %. Hay indicios actuales |

**Impacto**

| Nivel | Valor | Criterio |
|---|---|---|
| Muy bajo | 1 | Retraso de hasta 1 semana o sobrecosto menor a 1 % |
| Bajo | 2 | Retraso de 1 a 3 semanas o sobrecosto de 1 a 3 %; afecta funciones secundarias |
| Medio | 3 | Retraso de 3 semanas a 2 meses o sobrecosto de 3 a 8 %; afecta funciones principales |
| Alto | 4 | Retraso de 2 a 4 meses o sobrecosto de 8 a 15 %; compromete parcialmente la trazabilidad, acceso indebido sin difusión externa o sanciones administrativas |
| Muy alto | 5 | Retraso mayor a 4 meses o sobrecosto mayor a 15 %; fuga de información reservada, alteración no detectada de firmas o incumplimiento legal que invalida documentos |

**Nivel de riesgo = probabilidad × impacto:** 1–4 Bajo · 5–9 Moderado · 10–14 Alto · 15–25 Crítico.

## Los 20 riesgos

| ID | Riesgo | Tipo | Prob. | Impacto | Nivel | Respuesta principal |
|---|---|---|---|---|---|---|
| R1 | Paralizaciones, huelgas o cierre del campus | Externo | Bajo | Medio | **6** Moderado | Trabajo remoto para levantamiento y pruebas; holgura en el cronograma |
| R2 | Retraso en la asignación o desembolso del presupuesto | Externo | Medio | Alto | **12** Alto | Seguimiento al cronograma de desembolsos; continuar con recursos disponibles |
| R3 | Interrupción de servicios tecnológicos de terceros | Externo | Bajo | Medio | **6** Moderado | Identificar servicios críticos y SLA; entornos de contingencia |
| R4 | Cambios en la infraestructura de la UNMSM | Externo | Bajo | Medio | **6** Moderado | Confirmar infraestructura antes del diseño; revisar cambios previstos |
| R5 | Cambios en la normativa de gestión documental o firma digital | Externo | Bajo | Alto | **8** Moderado | Seguimiento normativo; módulos críticos con diseño flexible |
| R6 | Comunicación deficiente entre los participantes | Gestión | Medio | Medio | **9** Moderado | Plan de comunicaciones, reuniones y reportes formales |
| R7 | Rechazo de entregables por criterios de aceptación poco claros | Gestión | Medio | Medio | **9** Moderado | Plan de calidad con criterios validados; lista de verificación previa |
| R8 | Capacitación y acompañamiento incompletos | Gestión | Alto | Medio | **12** Alto | Plan de capacitación por perfil; acompañamiento posterior |
| R9 | Salida o rotación de miembros clave | Gestión | Alto | Medio | **12** Alto | Revisión mensual de disponibilidad; documentación por sprint; suplentes |
| R10 | Incumplimiento de interoperabilidad y lineamientos del AGN | Legal | Bajo | Muy alto | **10** Alto | Revisar requisitos contra la normativa del AGN; especialista; checklist |
| R11 | Datos personales sin cumplir la Ley 29733 | Legal | Bajo | Alto | **8** Moderado | Revisión legal; inventario de datos y finalidad; cifrado y permisos |
| R12 | Cambio de autoridades institucionales | Organizacional | Bajo | Medio | **6** Moderado | Seguimiento del calendario; ratificar al patrocinador en cada hito |
| R13 | Desacuerdos entre dependencias sobre responsabilidades | Organizacional | Medio | Alto | **12** Alto | Talleres de flujos; aprobación formal firmada; escalar al patrocinador |
| R14 | Uso incorrecto del sistema tras la puesta en producción | Organizacional | Bajo | Medio | **6** Moderado | Evaluación al final de la capacitación; manuales; soporte inicial |
| R15 | Demora en la validación de entregables | Organizacional | Medio | Medio | **9** Moderado | Plazo máximo por hito; seguimiento semanal; escalamiento |
| R16 | Flujos distintos a la forma de trabajo real | Requisitos | Medio | Medio | **9** Moderado | Validar flujos con cada dependencia; documento único de reglas |
| R17 | Ampliación recurrente del alcance | Requisitos | Alto | Medio | **12** Alto | Alcance firmado; control formal de cambios; comité de impacto |
| R18 | Acceso no autorizado a documentos clasificados o reservados | Seguridad | Medio | Alto | **12** Alto | RBAC por dependencia; pruebas de permisos; alertas; auditorías |
| R19 | Alteración no detectada de firmas, vistos buenos y derivaciones | Seguridad | Bajo | Muy alto | **10** Alto | Registros inmutables (append-only); hash o firma; monitoreo |
| R20 | Falla o complejidad en la integración con firma digital y sistemas | Técnico | Medio | Alto | **12** Alto | Documentar interfaces; prototipo temprano; pruebas de integración |

## Resultado

- **9 riesgos altos:** R2, R8, R9, R10, R13, R17, R18, R19, R20.
- **11 moderados** y **ningún crítico**.
- Los riesgos altos más numerosos son de **gestión y organización** (presupuesto, capacitación, rotación, desacuerdos, alcance). Los de **seguridad** (R18, R19) son los dos que afectan directamente la validez legal de los documentos.

## Limitaciones

Probabilidades e impactos son estimaciones del grupo para un proyecto hipotético. Este análisis no considera el **valor del activo** afectado, lo que se corrige en [`04-iso-27005`](../04-iso-27005/). Los métodos posteriores proponen dos riesgos nuevos (R21 y R22); ver [`07-comparativa.md`](../07-comparativa.md).

