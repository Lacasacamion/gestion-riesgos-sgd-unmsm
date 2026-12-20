# 06 · MAGERIT v3

Aplica **MAGERIT v3**, la metodología de análisis y gestión de riesgos del sector público español, al sistema. Es el único de los análisis que **calcula el riesgo con números**: valor del activo, daño que sufriría y cada cuánto puede ocurrir. También calcula el **riesgo residual** después de aplicar salvaguardas.

**Documento completo:** [`magerit-v3.pdf`](magerit-v3.pdf)

## Las 4 tareas del análisis

| Tarea | Qué se hace |
|---|---|
| MAR.1 | Caracterizar los activos: qué hay, de qué depende y cuánto vale |
| MAR.2 | Caracterizar las amenazas: qué les puede pasar, cuánto daño y cada cuánto |
| MAR.3 | Caracterizar las salvaguardas: qué controles protegen y qué tan eficaces son |
| MAR.4 | Estimar el estado del riesgo, antes y después de los controles |

**Cinco dimensiones de valor:** disponibilidad [D], integridad [I], confidencialidad [C], **autenticidad [A]** y **trazabilidad [T]**. Las dos últimas son propias de MAGERIT y muy relevantes en un sistema de firmas y derivaciones.

## Fórmulas y escalas

- **Impacto = valor del activo × degradación** (porcentaje del valor que se pierde).
- **Riesgo = impacto × frecuencia anual.**
- El valor se mide de 0 a 10.

| Frecuencia | Veces al año | Nivel de riesgo (impacto × frecuencia) |
|---|---|---|
| MA · Muy frecuente | 100 | Crítico: 20 o más |
| A · Frecuente | 10 | Importante: 8 a menos de 20 |
| M · Normal | 1 | Apreciable: 3 a menos de 8 |
| B · Poco frecuente | 0,1 | Bajo: 1 a menos de 3 |
| MB · Muy poco frecuente | 0,01 | Despreciable: menos de 1 |

## MAR.1 · Valoración de los 20 activos

D, I y C se toman de ISO 27005 (escala 1–5) y se multiplican por 2. Autenticidad y trazabilidad son propuesta del grupo. El valor del activo es el máximo de sus dimensiones.

| ID | Activo | D | I | C | A | T | Valor |
|---|---|---|---|---|---|---|---|
| A01 | Registro y clasificación | 6 | 8 | 6 | 4 | 6 | 8 |
| A02 | Derivación y reenvío | 8 | 8 | 6 | 4 | 8 | 8 |
| A03 | Revisión, visto bueno y firma | 8 | 10 | 8 | 10 | 10 | **10** |
| A04 | Archivamiento y consulta | 6 | 8 | 6 | 4 | 6 | 8 |
| A05 | Resoluciones y documentos reservados | 8 | 10 | 10 | 8 | 8 | **10** |
| A06 | Expedientes administrativos | 8 | 8 | 6 | 4 | 6 | 8 |
| A07 | Historial y trazabilidad | 6 | 10 | 6 | 8 | 10 | **10** |
| A08 | Datos personales | 4 | 6 | 8 | 4 | 4 | 8 |
| A09 | Credenciales y roles | 6 | 10 | 10 | 10 | 8 | **10** |
| A10 | Aplicación del sistema | 8 | 8 | 6 | 6 | 6 | 8 |
| A11 | Base de datos y repositorio | 8 | 10 | 10 | 8 | 8 | **10** |
| A12 | Firma digital y autenticación (terceros) | 8 | 10 | 8 | 10 | 8 | **10** |
| A13 | Interfaces institucionales | 6 | 8 | 6 | 4 | 4 | 8 |
| A14 | Servidores y alojamiento | 10 | 8 | 8 | 4 | 4 | **10** |
| A15 | Copias de respaldo | 6 | 8 | 8 | 4 | 4 | 8 |
| A16 | Red y acceso remoto | 8 | 6 | 8 | 4 | 4 | 8 |
| A17 | Equipo de desarrollo | 8 | 6 | 6 | 4 | 4 | 8 |
| A18 | Usuarios de las dependencias | 6 | 6 | 6 | 4 | 4 | 6 |
| A19 | Administradores y operación | 6 | 8 | 8 | 8 | 8 | 8 |
| A20 | Documentación del proyecto | 6 | 6 | 4 | 2 | 2 | 6 |

**Resultado:** 7 activos con valor 10, 11 con valor 8 y 2 con valor 6.

## MAR.2 a MAR.4 · Amenazas, salvaguardas y riesgo residual

16 pares activo-amenaza, tomados de los escenarios más importantes de OCTAVE y de la matriz R1–R20. Las amenazas vienen del catálogo del Libro II.

| ID | Activo | Amenaza | Valor / Degr. / Frec. | Riesgo potencial | Salvaguardas (NIST) | Riesgo residual | Decisión |
|---|---|---|---|---|---|---|---|
| M01 | A05 | Acceso no autorizado | 10 / 100 % / M | **10,0 importante** | AC-06, CA-08, AU-06 | 1,0 bajo | Mitigar |
| M02 | A05 | Divulgación (copias impresas) | 10 / 30 % / B | 0,3 despreciable | AU-12, AU-06 | 0,3 despreciable | Aplazar |
| M03 | A07 | Modificación deliberada de la información | 10 / 100 % / B | 1,0 bajo | AU-09, AU-10, SI-07 | 0,1 despreciable | Mitigar |
| M04 | A11 | Destrucción de información | 8 / 100 % / M | **8,0 importante** | CP-09, CP-02, CP-04 | 0,2 despreciable | Mitigar |
| M05 | A14 | Avería de origen físico o lógico | 10 / 50 % / M | 5,0 apreciable | CP-02, SA-09 | **3,0 apreciable** | Compartir |
| M06 | A14 | Desastres naturales (sismo) | 10 / 100 % / B | 1,0 bajo | CP-06, CP-02 | 0,5 despreciable | Mitigar |
| M07 | A09 | Suplantación de identidad del usuario | 10 / 50 % / M | 5,0 apreciable | IA-02, IA-05, AC-07 | 0,5 despreciable | Mitigar |
| M08 | A09 | Abuso de privilegios (cuentas sin baja) | 10 / 50 % / M | 5,0 apreciable | AC-02, PS-04, PS-05 | 0,5 despreciable | Mitigar |
| M09 | A17 | Indisponibilidad del personal | 8 / 50 % / M | 4,0 apreciable | SA-05, PS-04, PM-13 | 0,8 despreciable | Mitigar |
| M10 | A12 | Denegación de servicio (terceros) | 8 / 50 % / M | 4,0 apreciable | SA-09, SR-06 | 2,4 bajo | Compartir |
| M11 | A08 | Fugas de información (datos personales) | 8 / 50 % / M | 4,0 apreciable | PT-02, PT-03, SC-28 | 0,2 despreciable | Mitigar |
| M12 | A10 | Vulnerabilidades de los programas | 8 / 50 % / M | 4,0 apreciable | SA-11, CM-03, SI-02 | 0,4 despreciable | Mitigar |
| M13 | A03 | Suplantación de identidad del firmante | 10 / 100 % / B | 1,0 bajo | IA-02, SC-12, AU-10 | 0,5 despreciable | Mitigar |
| M14 | A18 | Errores de los usuarios | 6 / 30 % / A | **18,0 importante** | AT-02, AT-03, SI-10 | 1,8 bajo | Mitigar |
| M15 | A15 | Robo de copias de respaldo | 8 / 100 % / B | 0,8 despreciable | SC-28, MP-04 | 0,1 despreciable | Mitigar |
| M16 | A16 | Fallo de servicios de comunicaciones | 8 / 30 % / M | 2,4 bajo | CP-08, SC-07 | 0,8 despreciable | Mitigar |

## Resultados

| | Antes de salvaguardas | Después de salvaguardas |
|---|---|---|
| Importantes | 3 (M01, M04, M14) | 0 |
| Apreciables | 7 | 1 (M05, falla de servidores) |
| Bajos | 4 | 3 (M01, M10, M14) |
| Despreciables | 2 | 12 |

- **Tratamiento:** 13 amenazas se mitigan, 2 se comparten (M05 con el área de tecnología y M10 con el proveedor por contrato y SLA) y 1 se aplaza (M02).
- **M05 sigue apreciable** porque depende de la infraestructura de la UNMSM (riesgo R4) y no se puede reducir más desde el proyecto.
- **Riesgos raros pero severos** (M03, M06, M13, M15): impacto muy alto pero riesgo bajo por su frecuencia; se mitigan igual.
- **Madurez de salvaguardas:** el proyecto parte de L0–L1 (nada implantado) y el objetivo es llegar a **L3** (proceso definido) antes de producción. Los valores residuales **suponen que se alcanza L3**.

## Relación con los análisis anteriores

| Amenaza | Riesgo previo | Comentario |
|---|---|---|
| M01, M07, M08 | R18 | Se confirma como principal origen de fuga de información |
| M03, M13 | R19, R16, R20 | Se confirman: impacto muy alto, poca frecuencia |
| **M04** | **Nuevo (E4)** | Único riesgo importante que no estaba en R1–R20 → propuesto como **R22** |
| **M02** | **Nuevo (E2)** | Despreciable → propuesto como **R21** |
| M05, M06, M16 | R3, R4 | Dependen de la infraestructura de la UNMSM |

## Limitaciones

Degradaciones, frecuencias, autenticidad, trazabilidad y los límites de los niveles son **estimaciones del grupo**, sin datos históricos. Los resultados son sensibles a ellas: por ejemplo, M14 aparece primero solo por suponer 10 eventos al año. Ver la discusión en [`07-comparativa.md`](../07-comparativa.md).

