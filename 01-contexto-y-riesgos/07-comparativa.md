# Comparativa de los métodos de análisis de riesgos

Este documento cruza los resultados de los cinco análisis aplicados al Sistema de Gestión Documental de la UNMSM. La pregunta que responde no es "¿cuál método es mejor?", sino **qué vio cada uno que los otros no vieron**, dónde coinciden y qué prioridades quedan al juntarlos.

> Las escalas de cada método son distintas y **no se pueden comparar número contra número** (un 12 del análisis base no equivale a un 6 de ISO ni a un 30 de OCTAVE). Lo que sí se compara es la **posición relativa** de cada riesgo dentro de su propio método.

---

## 1. Los métodos en una tabla

| | Análisis base | ISO/IEC 27005 | OCTAVE Allegro | MAGERIT v3 |
|---|---|---|---|---|
| **Punto de partida** | Eventos que afectan al proyecto | Activo y su valor CIA | Información crítica y sus contenedores | Activo, amenaza y salvaguarda |
| **Unidad de análisis** | 20 riesgos (R1–R20) | 20 activos (A01–A20) | 8 escenarios sobre 4 activos | 16 pares activo-amenaza |
| **Cómo mide** | Probabilidad × impacto (1–5), escala 1–25 | Valor del activo + probabilidad, escala 0–8 | Impacto ponderado por área (máx. 45) + probabilidad → pools | Impacto = valor × degradación; riesgo = impacto × frecuencia |
| **Tipo de resultado** | Cualitativo | Cualitativo | Cualitativo | Cuantitativo |
| **Riesgo residual** | No se calcula | Se propone reevaluar tras el tratamiento | Se describe por escenario | Se calcula con números |
| **Resultado** | 9 altos, 11 moderados, 0 críticos | 8 activos Alto, 12 Medio, 0 Bajo | 0 en Pool 1; 4 en Pool 2; 4 en Pool 3 | 3 importantes, 7 apreciables, 4 bajos, 2 despreciables |

---

## 2. Los mismos riesgos vistos a travez de cada método


### Acceso no autorizado a documentos reservados (R18)

| Método | Cómo lo ve | Resultado |
|---|---|---|
| Análisis base | R18: probabilidad Media, impacto Alto | **12, Alto** |
| ISO 27005 | A05 (valor 5), A09 (5), A11 (5), A19 (4) | Todos **Alto** (puntaje 6) |
| OCTAVE | E1 (permisos mal asignados) y E7 (cuentas sin dar de baja) | 30/45, probabilidad Media, **Pool 2, mitigar** |
| MAGERIT | M01 (acceso no autorizado a A05), M07 y M08 sobre A09 | M01: **10, importante**. M07 y M08: 5, apreciable |

**Lectura:** es el foco más consistente. Los cuatro métodos lo ubican arriba. OCTAVE y MAGERIT además señalan una causa concreta: las **cuentas que no se dan de baja o de cambio de área** (E7, M08), algo que el análisis base solo mencionaba de pasada. OCTAVE sugiere ampliar R18 para incluir el proceso de altas y bajas.

### Alteración no detectada del historial de firmas y derivaciones (R19)

| Método | Cómo lo ve | Resultado |
|---|---|---|
| Análisis base | R19: probabilidad Baja, impacto Muy alto | **10, Alto** |
| ISO 27005 | A07 (valor 5), probabilidad Baja | **Medio** (puntaje 5). Se trata con prioridad Alto por ser "raro pero severo" |
| OCTAVE | E3 | **41/45**, el puntaje más alto de todos, pero probabilidad Baja → **Pool 3**. Se mitiga por la regla del grupo (impacto Alto en trazabilidad) |
| MAGERIT | M03 | Impacto 10 (muy alto), riesgo **1,0 (bajo)** por frecuencia B |

**Lectura:** es el caso donde los métodos se ven más "en desacuerdo", y a la vez donde mejor se entiende la diferencia entre ellos. Tiene el mayor impacto de todos los escenarios de OCTAVE, pero la probabilidad baja lo desplaza en las matrices (Medio en ISO, Pool 3 en OCTAVE, riesgo bajo en MAGERIT). Los tres análisis llegaron a la misma decisión por un camino manual: **tratarlo igual**, porque la consecuencia (documentos sin valor probatorio) es demasiado grave para dejarla a una matriz.

### Pérdida de información sin respaldo probado (nuevo: R22)

| Método | Cómo lo ve | Resultado |
|---|---|---|
| Análisis base | No existía como riesgo propio; se relacionaba con R4 (infraestructura) | **6, Moderado** (R4) |
| ISO 27005 | A15 (copias de respaldo) y A11 (base de datos) | A15: **Medio** (puntaje 4). A11: **Alto**. Se propone **CP-09** como control adicional |
| OCTAVE | E4 (falla de la base de datos sin respaldo probado) | 37/45, probabilidad Media, **Pool 2, mitigar** |
| MAGERIT | M04 (destrucción de información en A11) | **8, importante**; residual 0,2 con respaldo y pruebas de restauración |

**Lectura:** este es el hallazgo más claro de la comparación. El análisis base lo subestimaba, y ISO 27005 también lo dejó en Medio para el activo de respaldos. Una explicación plausible: en el análisis ISO, la probabilidad de cada activo se tomó **de los riesgos R1–R20 vinculados**, así que un hueco en esa lista se hereda y no se detecta. OCTAVE y MAGERIT, que construyen sus escenarios desde la información y la amenaza, sí lo encontraron. Por eso se propone como **R22**.

### Errores de los usuarios (R14 / R8)

| Método | Cómo lo ve | Resultado |
|---|---|---|
| Análisis base | R14 (uso incorrecto) y R8 (capacitación) | R14: **6, Moderado**. R8: **12, Alto** |
| ISO 27005 | A18 (valor 3) | **Medio** (puntaje 5) |
| OCTAVE | No se seleccionó este activo | No evaluado |
| MAGERIT | M14 (errores de usuarios, A18) | **18, importante**, el valor más alto del análisis, antes de salvaguardas |

**Lectura:** MAGERIT lo coloca primero solo porque se estimó una frecuencia alta (10 veces al año). El impacto individual es bajo (1,8). Este es el resultado **más sensible a un supuesto**: si la frecuencia fuera 1 en vez de 10, el riesgo pasaría de 18 a 1,8. Sirve para ilustrar una limitación del enfoque cuantitativo: los números se ven precisos, pero dependen de estimaciones que nadie midió.

---

## 3. Qué aportó cada método que los otros no

| Método | Aporte propio |
|---|---|
| **Análisis base** | Es el único que cubre riesgos **de proyecto** (presupuesto, rotación, cambio de autoridades, alcance, validaciones). Los métodos basados en activos casi no los tocan. |
| **NIST SP 800-53A** | Convierte cada riesgo en controles concretos **con forma de verificarlos** (Examinar, Entrevistar, Probar). Es el catálogo que usan los demás para tratar. |
| **Risk IT / COBIT** | Traduce cada riesgo a términos de negocio y lo asocia a objetivos de gobierno. Responde "¿por qué le importa esto a la universidad?". |
| **ISO/IEC 27005** | Inventario de **20 activos** con valoración CIA y propietario. Es la base compartida: OCTAVE y MAGERIT la reutilizan. También aporta el criterio de tratar los "raros pero severos" y de revisar el efecto de agregación de riesgos medios. |
| **OCTAVE Allegro** | Mira **dónde vive la información** (contenedores técnicos, físicos y de personas). Por eso encontró el riesgo de las **copias impresas** (R21), que los demás no veían. Define impacto según lo que más importa a la institución (trazabilidad y sanciones por encima del costo). |
| **MAGERIT v3** | Único método que calcula **riesgo residual** con números y mide la **madurez** de las salvaguardas (L0 a L5). Agrega las dimensiones de **autenticidad y trazabilidad**, muy relevantes en un sistema de firmas. |

---

## 4. Dónde coinciden

Con métodos de lógica muy distinta, los resultados convergen en tres focos:

1. **Control de accesos y ciclo de vida de cuentas** (R18, E1, E7, M01, M07, M08).
2. **Integridad y trazabilidad del historial** (R19, E3, M03, A07).
3. **Respaldos y recuperación** (R22, E4, M04).

Que OCTAVE (cualitativo, desde la información) y MAGERIT (cuantitativo, desde el activo) lleguen a los mismos focos le da más peso a la conclusión que si saliera de un solo método.

## 5. Dónde difieren, y por qué

| Diferencia | Explicación |
|---|---|
| Los riesgos más altos del análisis base son de **gestión** (R2, R8, R9, R13, R17, todos 12); los de los demás métodos son de **seguridad** | Los métodos basados en activos solo ven lo que afecta a activos de información. No evalúan presupuesto, alcance ni coordinación entre dependencias. |
| Riesgos raros pero severos (R19, A07, A14) quedan Medio o Bajo en las matrices | Las matrices penalizan la baja probabilidad. Los tres análisis tuvieron que **corregir manualmente** con una regla (ISO) o una excepción (OCTAVE). |
| La copia impresa de reservados (R21) es Pool 3 en OCTAVE y despreciable en MAGERIT | Ambos coinciden en **aplazar** y monitorear; es nuevo pero de bajo riesgo. |
| M14 (errores de usuario) es el riesgo más alto en MAGERIT pero Medio en ISO | Depende de una frecuencia estimada (10 por año). |

Los riesgos transversales **R2** (presupuesto) y **R12** (cambio de autoridades) no entran en ningún método basado en activos. ISO 27005 los trata como riesgos de proyecto; R12 se retiene con monitoreo.

---

## 6. Prioridades consolidadas

Combinando los cuatro análisis, el orden de tratamiento que se desprende es:

| Prioridad | Tema | Riesgos y escenarios | Controles NIST principales |
|---|---|---|---|
| 1 | Control de acceso y ciclo de vida de cuentas | R18, E1, E7, M01, M07, M08 | AC-02, AC-03(07), AC-06, IA-02, PS-04, PS-05, AU-06, CA-08 |
| 2 | Integridad del historial y no repudio | R19, E3, M03, M13 | AU-09, AU-10, AU-12, SI-07, SI-04 |
| 3 | Respaldo y recuperación | **R22**, E4, M04 | CP-09, CP-02, CP-04 |
| 4 | Servicios de terceros y firma digital | R3, R20, E6, M10, A12 | SA-09, SR-06, SA-11 |
| 5 | Capacitación y errores de uso | R8, R14, M14 | AT-02, AT-03, AT-04, SI-10 |
| 6 | Copias impresas de reservados | **R21**, E2, M02 | AU-12, AU-06 (aplazar y monitorear) |

Los riesgos de gestión de proyecto (presupuesto, alcance, validaciones, rotación) siguen siendo responsabilidad del análisis base y de sus controles NIST.

---

## 7. Limitaciones de esta comparación

- **Supuestos no validados.** Probabilidades, degradaciones, frecuencias y límites de impacto son estimaciones del grupo. Los resultados cuantitativos de MAGERIT son los más sensibles a ellos.
- **Cobertura desigual.** OCTAVE cubre 4 de 20 activos y MAGERIT 16 pares activo-amenaza; no analizan lo mismo. Algunas ausencias (por ejemplo, A18 en OCTAVE) son decisiones de alcance.
- **Dependencia entre análisis.** OCTAVE y MAGERIT parten del inventario de ISO 27005, y este de las probabilidades del análisis base. No son análisis totalmente independientes; coinciden en parte porque comparten insumos.
- **Escenario hipotético.** No hay datos históricos ni incidentes reales sobre los que calibrar.

