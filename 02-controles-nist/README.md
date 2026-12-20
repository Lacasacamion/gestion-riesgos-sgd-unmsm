# 02 · Controles NIST para los 20 riesgos

Asigna a cada riesgo de [`01-analisis-base`](../01-analisis-base/) una **estrategia de respuesta**, los **controles de NIST SP 800-53** que lo tratan, cómo se aplican en el proyecto y **cómo se verificaría** que funcionan.

**Documento completo:** [`controles-nist.pdf`](controles-nist.pdf)

## Marco usado

| Publicación NIST | Para qué se usó |
|---|---|
| **SP 800-30 Rev. 1** (Guide for Conducting Risk Assessments) | Lógica de respuesta al riesgo: aceptar, evitar, mitigar, compartir o transferir |
| **SP 800-53A Rev. 5** (Assessing Security and Privacy Controls) | Identificadores, nombres y procedimientos de evaluación de cada control |

**Verificación (800-53A):** cada control se evalúa con tres métodos.

| Método | Qué es | Ejemplo en el proyecto |
|---|---|---|
| **E**xaminar | Revisar políticas, planes, documentación y registros | Revisar el plan de contingencia y sus responsables |
| **I**nterrogar (entrevistar) | Hablar con el personal responsable | Entrevistar al líder del proyecto |
| **P**robar | Ejercitar el mecanismo para comprobar que funciona | Intentar acceder a un documento reservado con un rol no autorizado |

> Los identificadores siguen el formato oficial de 800-53A (por ejemplo, `AC-02` equivale a `AC-2`).

## Controles asignados por riesgo

| Riesgo | Nivel | Respuesta | Controles NIST |
|---|---|---|---|
| R1 Paralizaciones o cierre del campus | 6 | Mitigar | CP-02, CP-04, AC-17 |
| R2 Retraso en el presupuesto | 12 | Mitigar | PM-03, PM-04, SA-02 |
| R3 Interrupción de servicios de terceros | 6 | **Compartir** | SA-09, SR-06, CP-02, CP-04 |
| R4 Cambios en la infraestructura | 6 | Mitigar | PL-08, CM-02, CM-04 |
| R5 Cambios en la normativa | 8 | Mitigar | RA-03, SA-08, PM-15 |
| R6 Comunicación deficiente | 9 | Mitigar | PM-06, CA-05, SA-05 |
| R7 Rechazo de entregables | 9 | Mitigar | SA-04, SA-11, CA-02 |
| R8 Capacitación incompleta | 12 | Mitigar | AT-02, AT-03, AT-04 |
| R9 Rotación de miembros clave | 12 | Mitigar | PS-04, PS-05, SA-05, PM-13 |
| R10 Incumplimiento de interoperabilidad y AGN | 10 | Mitigar | SI-12, AU-11, SA-04, CA-02 |
| R11 Incumplimiento de la Ley 29733 | 8 | Mitigar | PT-02, PT-03, PT-05, SC-28, PM-25 |
| R12 Cambio de autoridades | 6 | **Aceptar con monitoreo** | PM-09, PM-28, PM-10 |
| R13 Desacuerdo entre dependencias | 12 | Mitigar | PL-07, PM-11, AC-05, PL-02 |
| R14 Uso incorrecto tras la puesta en producción | 6 | Mitigar | PL-04, AT-02, SI-10 |
| R15 Demora en validaciones | 9 | Mitigar | PL-02, CA-06, PM-06 |
| R16 Flujos distintos a la práctica real | 9 | Mitigar | PL-07, PM-11, SA-17 |
| R17 Ampliación del alcance | 12 | Mitigar | CM-03, CM-04, CM-02, SA-10 |
| R18 Acceso no autorizado a reservados | 12 | Mitigar | AC-02, AC-03(07), AC-06, IA-02, AU-06, CA-08 (+ PS-05 en el detalle) |
| R19 Alteración no detectada de firmas | 10 | Mitigar | AU-09, AU-10, AU-12, SI-07, SI-04 |
| R20 Falla en la integración con firma digital | 12 | Mitigar | CA-03, SA-05, SA-11, SA-09 |

## Ejemplo en detalle: los dos riesgos de seguridad

### R18 · Acceso no autorizado (Alto, 12)

| Control | Cómo se aplica | Cómo se verifica |
|---|---|---|
| AC-02 Gestión de cuentas | Altas, bajas y cambios por dependencia, con alertas ante uso atípico | E: procedimientos y registros. P: crear, modificar y deshabilitar una cuenta |
| AC-03(07) RBAC | Control por roles y dependencia que aplica la clasificación del documento | E: modelo de roles. P: acceder a un reservado con un rol no autorizado |
| AC-06 Mínimo privilegio | Solo los permisos necesarios; auditoría periódica | E: asignación de privilegios. I: administradores |
| IA-02 Identificación y autenticación | Identificación única; evaluar MFA para perfiles con acceso a reservados | P: autenticación válida e inválida |
| AU-06 Revisión de registros de auditoría | Alertas y revisión de accesos a reservados | E: reportes. P: generar un acceso y verificar la alerta |
| PS-05 Transferencia de personal | Ajustar accesos cuando alguien cambia de área o se da de baja | E: registros de transferencia y baja |
| CA-08 Pruebas de penetración | Pruebas sobre permisos antes de pasar a producción | P: pruebas sobre los controles de acceso |

### R19 · Alteración no detectada de registros (Alto, 10)

| Control | Cómo se aplica | Cómo se verifica |
|---|---|---|
| AU-12 Generación de registros | Registro de toda firma, visto bueno y cambio de estado | P: ejecutar acciones y comprobar los registros |
| AU-09 Protección de la información de auditoría | Registros inmutables (append-only), con firma o hash y acceso de solo lectura | E: configuración. P: intentar modificar o eliminar un registro |
| AU-10 No repudio | Evidencia de que una persona realizó cada acción, vinculada a su identidad | E: diseño y registros |
| SI-07 Integridad de software e información | Verificación de integridad con hashes y revisiones periódicas | P: alterar un registro y verificar que se detecte |
| SI-04 Monitoreo del sistema | Alertas ante modificaciones no autorizadas del historial | P: modificación simulada y respuesta |

## Controles que cubren varios riesgos

Se implementan una sola vez y se reutilizan.

| Control | Riesgos |
|---|---|
| SA-05 Documentación del sistema | R6, R9, R20 |
| PL-02 Planes de seguridad y privacidad | R13, R15 |
| PL-07 Concepto de operaciones | R13, R16 |
| PM-11 Definición de misión y procesos | R13, R16 |
| CM-04 Análisis de impacto | R4, R17 |
| CA-02 Evaluación de controles | R7, R10 |
| SA-09 Servicios de sistemas externos | R3, R20 |
| SA-11 Pruebas del desarrollador | R7, R20 |
| CP-02 Plan de contingencia | R1, R3 |
| AT-02 Capacitación y concientización | R8, R14 |
| PM-06 Medidas de desempeño | R6, R15 |

## Limitaciones

Es una **propuesta de controles** sobre un diseño que aún no existe: no hay controles implantados ni evidencias reales de verificación. Los análisis posteriores agregan un control que no estaba aquí, **CP-09 (respaldo del sistema)**, para cubrir el riesgo nuevo R22; ver [`04-iso-27005`](../04-iso-27005/) y [`07-comparativa.md`](../07-comparativa.md).
