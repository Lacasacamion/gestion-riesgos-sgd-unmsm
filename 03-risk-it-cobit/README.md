# 03 · Adopción de Risk IT y alineación con COBIT 2019

Reinterpreta los mismos 20 riesgos con el marco **Risk IT de ISACA**: cada riesgo de TI se lee como un **riesgo del negocio institucional** y se vincula con objetivos de gobierno y gestión de **COBIT 2019**.

**Documento completo:** [`risk-it-cobit.pdf`](risk-it-cobit.pdf)

## Idea central

Risk IT trata el riesgo de TI como el riesgo asociado al uso, propiedad, operación y adopción de la tecnología en la institución. No es solo técnico: afecta objetivos, valor y reputación de la UNMSM.

## Tres categorías de riesgo de TI

| Categoría | Qué significa | Riesgos |
|---|---|---|
| **Habilitación de valor/beneficio** | Oportunidades perdidas de usar la TI para cumplir la misión (incumplimiento normativo, baja adopción, pérdida de patrocinio) | R5, R8, R10, R11, R12 |
| **Entrega de programas y proyectos** | Que el proyecto no se entregue en plazo, costo o calidad | R2, R6, R7, R9, R13, R15, R16, R17, R20 |
| **Entrega de operaciones y servicios** | Que la operación en producción no sea estable, segura ni disponible | R1, R3, R4, R14, R18, R19 |

## Principios de Risk IT y cómo se aplican

| Principio | Aplicación en los 20 riesgos |
|---|---|
| Conectar con los objetivos del negocio | Cada riesgo se expresa por su efecto sobre un objetivo institucional (continuidad documental, cumplimiento legal, valor probatorio) |
| Alinear con la gestión de riesgos empresarial | Los 20 riesgos se integran en una vista institucional con escala común y respuesta coherente con la tolerancia del patrocinador |
| Equilibrar costo y beneficio | Los 9 riesgos altos reciben controles reforzados; los menores (por ejemplo, R12) se aceptan con monitoreo; los controles compartidos se implementan una sola vez |
| Promover una comunicación justa y abierta | Perfil de riesgo, pendientes y decisiones se comunican a todas las dependencias con reportes e indicadores |
| Establecer el tono desde la dirección y la rendición de cuentas | El patrocinador ratifica responsabilidades en cada hito; roles, suplentes y separación de funciones |
| Gestionar el riesgo como proceso continuo | Se revisa en cada sprint e hito, y ante cambios normativos, de infraestructura o de alcance |

## Dominios de Risk IT

| Dominio | Sigla | Enfoque |
|---|---|---|
| Gobierno del riesgo | RG | Visión común, integración con el gobierno, decisiones informadas |
| Evaluación del riesgo | RE | Recolectar datos, analizar el riesgo, mantener el perfil de riesgo |
| Respuesta al riesgo | RR | Gestionar el riesgo, reaccionar a eventos |

## Los 20 riesgos en términos de Risk IT y COBIT

Además, **EDM03** (optimización del riesgo) y **APO12** (gestión del riesgo) gobiernan todos los riesgos de forma transversal.

| ID | Categoría | Dominio | COBIT principal | COBIT complementario |
|---|---|---|---|---|
| R1 | Operaciones | RR | DSS04 Continuidad | DSS05 Servicios de seguridad |
| R2 | Proyectos | RE / RR | APO06 Presupuesto y costos | EDM04 Optimización de recursos |
| R3 | Operaciones | RR | APO10 Proveedores | DSS04 Continuidad |
| R4 | Operaciones | RE / RR | BAI10 Configuración | APO03 Arquitectura empresarial |
| R5 | Valor | RE | MEA03 Cumplimiento de requisitos externos | APO12 Gestión del riesgo |
| R6 | Proyectos | RG / RR | APO08 Relaciones | EDM05 Compromiso de partes interesadas |
| R7 | Proyectos | RR | APO11 Calidad | BAI03 Construcción de soluciones |
| R8 | Valor | RR | BAI05 Cambio organizativo | APO07 Recursos humanos |
| R9 | Proyectos | RE / RR | APO07 Recursos humanos | BAI08 Conocimiento |
| R10 | Valor | RE / RR | MEA03 Cumplimiento externo | BAI02 Definición de requisitos |
| R11 | Valor | RR | APO13 Seguridad / APO14 Datos | MEA03 Cumplimiento externo |
| R12 | Valor | RG | EDM01 Marco de gobierno | EDM05 Compromiso de partes interesadas |
| R13 | Proyectos | RG | APO01 Marco de gestión de I&T | EDM01 Marco de gobierno |
| R14 | Operaciones | RR | BAI05 Cambio organizativo | DSS06 Controles de procesos de negocio |
| R15 | Proyectos | RR | BAI07 Aceptación y transición | APO11 Calidad |
| R16 | Proyectos | RE / RR | BAI02 Definición de requisitos | APO08 Relaciones |
| R17 | Proyectos | RR / RG | BAI06 Cambios de TI / BAI01 Programas | BAI07 Aceptación y transición |
| R18 | Operaciones | RE / RR | DSS05 Servicios de seguridad | APO13 Seguridad |
| R19 | Operaciones | RR | DSS06 Controles de procesos de negocio | DSS05 Servicios de seguridad |
| R20 | Proyectos | RE / RR | BAI03 Construcción de soluciones | APO10 Proveedores |

## Ejemplos de riesgos enunciados en términos de negocio

| Riesgo | Enunciado de negocio |
|---|---|
| R12 Cambio de autoridades | Puede retirar el patrocinio y la prioridad estratégica del proyecto |
| R18 Acceso no autorizado | Vulnera la confidencialidad y el cumplimiento, con alto impacto reputacional |
| R19 Alteración no detectada | Destruye la integridad y el valor probatorio de los documentos |
| R11 Datos personales | Exposición legal, sanciones y daño reputacional |

## Qué aporta frente a los otros análisis

Es el único enfoque de **gobierno**: responde por qué un riesgo importa a la universidad y qué proceso de gestión de TI debe encargarse de él. No recalcula niveles de riesgo; reutiliza los del análisis base.
