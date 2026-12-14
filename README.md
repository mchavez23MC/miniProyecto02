# Control de inventario de una tienda

**Materia:** Organización y Arquitectura de Computadores · **Período:** 2026-2 · **Estado:** cuatro avances documentados.

| Datos del proyecto | Detalle |
| --- | --- |
| Institución | Universidad Espíritu Santo, Facultad de Ingeniería |
| Asignatura | UCOM250 – Organización y Arquitectura de Computadores |
| Docente | Allan Roberto Avendano Sudario |
| Grupo | 1 |
| Integrantes | Allan Becerra, Mateo Chavez y Jeremy Llerena |
| Fecha | 9 de diciembre de 2026 |

## Capturas / Demo

Consulta las figuras de la ejecución y los registros en el [informe en PDF](Control_de_inventario_en_MIPS_Grupo_1.pdf). El repositorio no contiene una copia independiente de las capturas en `docs/screenshots/`.

## Funcionalidad

El programa lee dos posiciones de memoria, calcula un resultado y guarda un indicador de estado. El informe documenta formatos de instrucción, datapath, riesgos de segmentación y el efecto del tamaño de bloque en la caché. [Hito: avance de localidad y caché](https://github.com/mchavez23MC/miniProyecto02/commit/533e4e19).

## Tecnologías

Ensamblador MIPS y simulación con Mipsy Web o MARS.

## Escenario

Una tienda de productos tecnológicos inicia la jornada con 12 unidades en `inventario` y 25 en `registro`. El programa en ensamblador MIPS lee ambas cantidades y utiliza registros temporales para calcular sumas y diferencias. Durante el procesamiento, sobrescribe `$t0` con 6 y actualiza `$t4` de 36 a 18.

## Resultado esperado

El programa suma 36 (`$t5`) y 12 (`$t6`), con lo que obtiene 48 en `$t8`. El segundo dato, 25, queda en `$t7` y no interviene en esta suma. Como 48 es distinto de cero, el programa guarda **101** en la posición de memoria `estado` para indicar que el inventario se procesó correctamente. Si el valor calculado fuera cero, guardaría **0** en esa misma posición.

## Avance 2: formatos de instrucción y datapath

El informe incluye ahora el análisis de las instrucciones del programa:

- **Clasificación R / I / J** de todas las instrucciones del código (Tabla 4). Las de formato R hacen los cálculos (`add`, `sub`, `syscall`), las de formato I acceden a memoria, cargan constantes y toman la decisión (`lw`, `sw`, `addi`, `beq`) y la de formato J salta a `FIN` (`j`).
- **Campos y codificación** de las instrucciones seleccionadas, con su operación y su efecto en registros, memoria y PC (Tablas 5 a 8):

| Formato | Instrucción | Codificación |
| --- | --- | --- |
| R | `add $t1, $t0, $t0` | `0x01084820` |
| R | `sub $t4, $t1, $t0` | `0x01286022` |
| I | `lw $t0, 0($s0)` | `0x8E080000` |
| I | `addi $t0, $zero, 6` | `0x20080006` |
| I | `sw $t9, 0($s2)` | `0xAE590000` |
| I | `beq $t8, $zero, CERO` | `0x13000003` |
| J | `j FIN` | `0x08100017` |

- **Datapath:** cómo intervienen el PC, la memoria de instrucciones, el banco de registros, la extensión de signo, la ALU, la memoria de datos, los multiplexores y la unidad de control, con las señales de control de cada instrucción (Tabla 9).
- **Dependencias en un pipeline de 5 etapas:** RAW, WAR, WAW y de control presentes en el código (ampliadas en la Tabla 14 del Avance 3).

## Ejecución

1. Abrir [Mipsy Web](https://cgi.cse.unsw.edu.au/~cs1521/mipsy/) (o MARS).
2. Cargar [`programa_inventario.s`](programa_inventario.s) y ejecutarlo completo.
3. Comprobar los resultados: `$t8 = 48`, `$t4 = 18`, `$t7 = 25` y la palabra `estado` = **101**.
4. Para ver las direcciones y codificaciones, abrir la pestaña *decompiled* de Mipsy (Figura 1 del informe) o la vista de código ensamblado de MARS; la pestaña *data* muestra `0c`, `19` y `65` en `0x10010000`, `0x10010010` y `0x10010020`. El segmento `.text` empieza en `0x00400000`, así que `j FIN` apunta a `0x0040005C`.

## Avance 3: modelos y riesgos de segmentación

El análisis incorporado al informe Word y al PDF define:

- Ejecución secuencial de 800 ps por instrucción y pipeline IF-ID-EX-MEM-WB de 220 ps por ciclo, con los supuestos de registros, memorias y saltos.
- Identificación por instrucción de RAW, WAR, WAW, RAR y riesgos estructurales y de control. WAR/WAW no provocan conflictos en el modelo en orden; RAR no constituye un riesgo de datos.
- Evaluación de stalls, forwarding, separación de memorias, flush y una extensión conceptual de renombramiento para ejecución fuera de orden.
- Cronogramas de I04-I06: 11 ciclos sin forwarding y 8 con forwarding y un stall carga-uso. Son cálculos del modelo, no mediciones.
- Actividades, escenarios E0-E6, evidencias y criterios de aceptación.

## Avance 4: localidad y memoria caché

El informe se reorganizó con la plantilla del curso (Descripción, Análisis, Implementación, Conclusiones y Bibliografía) y reúne los cuatro avances. Lo nuevo de este avance:

- **Accesos a la memoria de datos** con su dirección efectiva, verificados en Mipsy (Figura 2):

| Instrucción | Dirección efectiva | Tipo | Valor |
| --- | --- | --- | --- |
| `lw $t0, 0($s0)` | `0x10010000` (`inventario`) | Lectura | 12 |
| `lw $t7, 0($s1)` | `0x10010010` (`registro`) | Lectura | 25 |
| `sw $t9, 0($s2)` | `0x10010020` (`estado`) | Escritura | 101 |

- **Caché:** con bloques de 16 B, el `.space 12` deja cada variable en un bloque distinto y los 3 accesos fallan; con 32 B y 64 B aparecen 1 y 2 aciertos. Los fallos son todos obligatorios, por lo que el mapeo directo, asociativo por conjuntos y completamente asociativo dan el mismo resultado. En instrucciones, 23 búsquedas secuenciales: 16 aciertos y 7 fallos con bloques de 16 B.
- **Registros más usados:** `$t1` (6 lecturas), `$t0` (5 lecturas y 2 escrituras), `$t2` y `$zero`; `$t3`, `$t4` (primera escritura) y `$t7` se calculan y no se usan.
- **Localidad:** la temporal está en el banco de registros; en memoria solo hay localidad espacial, alta en instrucciones y débil en datos.
- **Evidencias:** figuras de Mipsy Web en el [informe](Control_de_inventario_en_MIPS_Grupo_1.pdf).

## Entrega

Repositorio público: [mchavez23MC/miniProyecto02](https://github.com/mchavez23MC/miniProyecto02).

El SHA completo del commit de esta entrega se consulta con `git rev-parse HEAD` o en el historial de GitHub. Se informa por separado para evitar una autorreferencia dentro del commit.

## Archivos del proyecto

- [Informe en PDF](Control_de_inventario_en_MIPS_Grupo_1.pdf)
- [Informe editable en Word](Control_de_inventario_en_MIPS_Grupo_1.docx)
- [Código base MIPS comentado](c_digo_base_comentado.md)
- [Programa listo para ensamblar (.s)](programa_inventario.s)

## Métricas de progreso

| Indicador | Valor al 14 de diciembre de 2026 |
| --- | --- |
| Commits en main, antes de este README | 4 |
| Avances documentados | 4 |
| Último cambio en código y documentación | 2026-12-09 |
| Validación | Resultado reproducible en el simulador; cobertura no medida |

## Reflexión y aprendizajes

El resultado en memoria permite comprobar el programa, pero no permite deducir por sí solo cuántos ciclos tarda. La comparación de segmentación requería declarar los supuestos y distinguir los ciclos calculados de una medición. Una mejora sería automatizar el trazado de accesos y contrastar los casos con otro tamaño de bloque y otra alineación.

## Referencias utilizadas

- Patterson, D. A., & Hennessy, J. L. (2020). *Computer organization and design MIPS edition: The hardware/software interface* (6.ª ed.). Morgan Kaufmann.
- Sanchez, C. (2020, 24 de enero). *Citas APA*. [Normas APA](https://normas-apa.org/citas/)
- UNSW CSE. (s. f.). *Mipsy Web* [Simulador]. [Universidad de Nueva Gales del Sur](https://cgi.cse.unsw.edu.au/~cs1521/mipsy/)
