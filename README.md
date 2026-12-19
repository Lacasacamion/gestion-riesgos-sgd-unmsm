# Gestión de riesgos del Sistema de Gestión Documental de la UNMSM

Análisis de riesgos de un sistema de gestión documental institucional aplicando **cinco marcos distintos sobre el mismo caso**: ISO/IEC 27005, OCTAVE Allegro, MAGERIT v3, NIST SP 800-53 y Risk IT / COBIT 2019.

> **Naturaleza del proyecto:** trabajo académico del curso *Gestión de Riesgos de Software* (Escuela Profesional de Ingeniería de Software, UNMSM, 2026). El escenario es un proyecto de desarrollo con presupuesto de S/ 550 000 y 12 meses de duración. Las probabilidades, degradaciones, responsables y límites de impacto son **supuestos del grupo** y no fueron validados con la institución.

---

## Resumen

El sistema gestiona resoluciones rectorales, oficios, informes y expedientes: registro, clasificación, derivación, visto bueno, firma, archivamiento y seguimiento, con roles por dependencia y un historial de acciones que da valor probatorio a cada documento.

| | |
|---|---|
| **Riesgos identificados** | 20 (R1–R20), más 2 propuestos por los métodos posteriores (R21, R22) |
| **Activos inventariados** | 20 (A01–A20), valorados con el enfoque CIA |
| **Marcos aplicados** | ISO/IEC 27005:2018 · OCTAVE Allegro · MAGERIT v3 · NIST SP 800-30 / 800-53A · Risk IT + COBIT 2019 |
| **Conclusión común** | Los riesgos centrales son el **control de accesos**, la **integridad del historial (trazabilidad)** y los **respaldos probados** |

---

## Cómo se trabajó: el flujo

Cada documento parte del anterior. No son análisis independientes: el inventario de riesgos y de activos se reutiliza y cada método lo contrasta desde un ángulo distinto.

```mermaid
flowchart TD
    A["1. Análisis base<br/>20 riesgos R1-R20<br/>probabilidad x impacto"] --> B["2. Controles NIST<br/>respuesta al riesgo +<br/>controles SP 800-53A"]
    B --> C["3. Risk IT / COBIT<br/>riesgo de TI como<br/>riesgo de negocio"]
    B --> D["4. ISO/IEC 27005<br/>20 activos, valoración CIA,<br/>riesgo por activo"]
    D --> E["5. OCTAVE Allegro<br/>4 activos críticos,<br/>8 escenarios de amenaza"]
    D --> F["6. MAGERIT v3<br/>16 pares activo-amenaza,<br/>riesgo cuantitativo"]
    E --> G["7. Comparativa<br/>qué aportó cada método"]
    F --> G
    C --> G
    G --> H["Riesgos nuevos R21 y R22<br/>y prioridades de tratamiento"]
```

| Paso | Pregunta que responde | Resultado principal |
|---|---|---|
| **1. Análisis base** | ¿Qué puede salir mal en el proyecto? | 20 riesgos clasificados por tipo, con escala 1–25 (1–4 Bajo, 5–9 Moderado, 10–14 Alto, 15–25 Crítico). Resultado: 9 altos, 11 moderados, ninguno crítico. |
| **2. Controles NIST** | ¿Qué controles verificables aplico a cada riesgo? | Cada riesgo con estrategia de respuesta (mitigar, compartir, aceptar) y controles SP 800-53A, con cómo se aplican y cómo se verifican (Examinar / Entrevistar / Probar). Se identifican controles reutilizables entre riesgos. |
| **3. Risk IT / COBIT** | ¿Qué significa cada riesgo para el negocio? | Cada riesgo clasificado en una de las 3 categorías de Risk IT, ubicado en su dominio (RG/RE/RR) y vinculado a objetivos COBIT 2019. |
| **4. ISO/IEC 27005** | ¿Qué activos hay y cuánto valen? | 20 activos valorados en C, I y D. 8 activos en nivel Alto, 12 en Medio. Plan de tratamiento priorizado en 3 fases dentro de los 12 meses. |
| **5. OCTAVE Allegro** | Partiendo de la información crítica, ¿qué escenarios me preocupan? | 8 escenarios sobre 4 activos. 7 se mitigan y 1 se aplaza. **Aporta 2 riesgos nuevos**: copias impresas de reservados (R21) y falla de base de datos sin respaldo probado (R22). |
| **6. MAGERIT v3** | ¿Cuánto riesgo es, en números, antes y después de los controles? | 16 pares activo-amenaza. 3 riesgos importantes antes de salvaguardas; después, 12 despreciables, 3 bajos y 1 apreciable (falla de servidores, que depende de la UNMSM). |
| **7. Comparativa** | ¿En qué coinciden y en qué difieren los métodos? | Ver [`07-comparativa.md`](07-comparativa.md). |

### Por qué varios métodos sobre el mismo caso

Cada marco mira el riesgo desde un lugar distinto, y por eso los resultados se complementan:

| Marco | Punto de partida | Tipo de resultado |
|---|---|---|
| Análisis base | El **proyecto** (eventos que lo afectan) | Cualitativo, matriz 5×5 |
| ISO/IEC 27005 | El **activo** y su valor CIA | Cualitativo, escala 0–8 |
| OCTAVE Allegro | La **información** crítica y sus contenedores | Cualitativo, puntaje relativo y pools |
| MAGERIT v3 | El **activo, la amenaza y la salvaguarda** | Cuantitativo (impacto = valor × degradación; riesgo = impacto × frecuencia) |
| NIST SP 800-53A | El **control** y cómo verificarlo | Catálogo de controles |
| Risk IT / COBIT | El **negocio** y el gobierno | Alineación de gobierno y gestión |

**Lo que se obtuvo al cruzarlos:**

- Un riesgo que el análisis base no valoraba por el activo (por ejemplo, la integridad del historial) sube de prioridad al considerar el valor CIA (ISO 27005) y el impacto (MAGERIT).
- OCTAVE Allegro y MAGERIT, con métodos muy distintos, **coinciden** en los mismos focos: accesos no autorizados, destrucción del historial sin respaldo y errores de usuario.
- Dos riesgos **no estaban** en la lista original: R21 (copias impresas de documentos reservados) y R22 (falla de base de datos sin respaldo probado).
- Los riesgos de **impacto muy alto pero baja probabilidad** (alteración de firmas, desastre en servidores, suplantación del firmante) quedan bajos en las matrices numéricas; se tratan igual por su severidad.

---

## Estructura del repositorio

```
.
├── README.md
├── 01-analisis-base/             # 20 riesgos, escala y matriz
├── 02-controles-nist/            # controles SP 800-53A por riesgo
├── 03-risk-it-cobit/             # adopción de Risk IT y alineación COBIT
├── 04-iso-27005/                 # 20 activos, valoración CIA, tratamiento
├── 05-octave-allegro/            # 8 escenarios, pools, R21 y R22
├── 06-magerit-v3/                # análisis cuantitativo y riesgo residual
├── 07-comparativa.md             # qué aportó cada método
├── registro-de-riesgos.csv       # R1-R22 en formato tabla
└── trazabilidad-wazuh.md         # vínculo con el home lab (ver abajo)
```

Cada carpeta contiene el documento en PDF.

---

## Los 20 riesgos de partida

| Tipo | Riesgos |
|---|---|
| Externos | R1 paralizaciones del campus · R2 retraso de presupuesto · R3 caída de servicios de terceros · R4 cambios de infraestructura · R5 cambios normativos |
| Gestión de proyecto | R6 comunicación deficiente · R7 rechazo de entregables · R8 capacitación incompleta · R9 rotación de personal clave |
| Legales | R10 incumplimiento de interoperabilidad y lineamientos del AGN · R11 incumplimiento de la Ley 29733 |
| Organizacionales | R12 cambio de autoridades · R13 desacuerdo entre dependencias · R14 uso incorrecto del sistema · R15 demora en validaciones |
| Requisitos | R16 flujos distintos a la práctica real · R17 ampliación del alcance |
| Seguridad | R18 acceso no autorizado a documentos reservados · R19 alteración no detectada de firmas y registros |
| Técnico | R20 falla en la integración con firma digital |

**Nuevos tras OCTAVE y MAGERIT:** R21 (copias impresas de reservados) · R22 (falla de base de datos sin respaldo probado).

---

## Conexión con la práctica: home lab con Wazuh

Los riesgos de seguridad (R18 y R19) se evaluaron en papel. Parte de los controles que se proponen se pueden **observar funcionando** en mi home lab con un SIEM:

| Riesgo | Control NIST | Qué se demuestra en el lab |
|---|---|---|
| R19 / E3 / M03: alteración no detectada de registros | SI-07, SI-04 | Detección de modificaciones de archivos con FIM y verificación de hash (caso de uso UC-03) |
| R18 / E7 / M07: acceso indebido por cuentas | IA-02, AC-07, AU-06 | Detección de fuerza bruta contra SSH con alertas y tiempos medidos (caso de uso UC-01) |
| R18 / E1: abuso de privilegios | AC-06, AU-06 | Detección de escalación de privilegios vía sudo (caso de uso UC-06) |

Repositorio del home lab: **[[Soc-wazuh-lab](https://github.com/Lacasacamion/Soc-wazuh-lab)]**

> Esta tabla muestra la relación entre un control y una detección real. No significa que el lab implemente por completo el control del sistema documental.

---

## Alcance y limitaciones

- Es un ejercicio académico sobre un proyecto **hipotético**; no se usó información interna real de la UNMSM.
- Los responsables de activos, los límites de impacto (por ejemplo, 5 % y 15 % del presupuesto), las degradaciones y las frecuencias son **estimaciones del grupo** y deberían validarse con el patrocinador y el área de tecnología.
- Los controles existentes de la universidad no se verificaron; el análisis supone que no hay controles implantados (nivel L0–L1 en MAGERIT).
- MAGERIT y OCTAVE se aplicaron sobre un subconjunto de activos y escenarios (16 pares y 4 activos respectivamente), no sobre los 20 activos completos.

---

## Normas y fuentes

- ISO/IEC 27005:2018, *Information security risk management*
- Alberts et al. (2007), *Introducing OCTAVE Allegro*, CMU/SEI-2007-TR-012
- MAGERIT v3 (2012), Libros I, II y III, Ministerio de Hacienda y Administraciones Públicas (España)
- NIST SP 800-30 Rev. 1 y SP 800-53A / 800-53 Rev. 5
- ISACA, *Risk IT Framework* · COBIT 2019
- Ley N.° 29733, Ley de Protección de Datos Personales (Perú)

---

## Integrantes

Trabajo grupal del Grupo 2. Docente: Joel Fernando Machado Vicente.

*Integrantes:*
 1. Chavez Gave, José Luis
 2. Tataje Guzmán, Kenner Alison
 3. Patricio Julca, Vilberto Alberto
 4. Munayco Vivanco, Renzo Alexander