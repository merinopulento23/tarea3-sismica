# Bitácora de uso de IA – Tarea 3 Ingeniería Sísmica

## 1. Herramientas

| Herramienta | Modelo / versión | Uso |
|---|---|---|
| Claude (claude.ai, proyecto "Tarea 3 Ingeniería Sísmica") | | Chats 1–4 |
| Claude (chat con acceso a la carpeta del grupo y a un entorno para ejecutar código) | Claude Opus 5.5 | Chat 2: construcción y pruebas automatizadas de `programa.html` |
| Claude (chat con acceso a la carpeta del grupo, entorno Python/numpy y navegador automático) | Claude Opus 5.5 | Chat 3: verificación independiente (`verificacion.md`); el programa se ejecutó como caja negra, sin leer su código |
| Claude (chat con acceso al repositorio GitHub y a la carpeta `01_normas`) | Claude Opus 5.5 | Revisión normativa: PDF → `parametros_normativos.md` → `programa.html` (rama `normas`) |

## 2. Instrucciones principales (prompts)

| Chat | Etapa | Prompt principal (resumen o referencia) | Fecha |
|---|---|---|---|
| 1 | Parámetros normativos | Ver 00_guia/prompts_chats.md | |
| 2 | Programa | Ver 00_guia/prompts_chats.md (prompt del Chat 2, con el nombre `programa.html`). Se construyó en 8 etapas, revisando cada una antes de seguir. Indicaciones agregadas durante el chat: «apegarse al enunciado y a las normas», «guardar todo lo que haya que verificar para una revisión manual» y «un solo archivo vigente más copias por etapa». | 12–13-12-2026 |
| 3 | Verificación | Ver 00_guia/prompts_chats.md. Pide: deducción del caso de 2 pisos, caso numérico resuelto a mano por norma, casos límite con código independiente y tablas Independiente / Programa / Error %, **sin leer el código de `programa.html`**. Indicación agregada: que la IA ejecutara ella misma el programa. | 13-12-2026 |
| Rev. | Revisión normativa | Revisar en dos pasos (PDF contra `parametros_normativos.md`; documento contra los bloques `NORMA`, `DATOS_NORMA` y `VERIF_NORMA` de `programa.html`), mirando la imagen de cada página, sin usar memoria y sin corregir nada sin aprobación. | 27-12-2026 |
| 4 | Informe | Ver 00_guia/prompts_chats.md | |

## 3. Errores o invenciones de la IA detectados (mínimo 3)

> **Nota del Chat 2:** los tres errores de abajo los encontró la propia IA al revisar sus capturas y salidas de prueba, y los corrigió en el mismo chat. Son errores de programación y de presentación, **no** de valores normativos. En el Chat 2 la IA no inventó ningún valor normativo: todos salen de `parametros_normativos.md`. Si en la revisión manual o en el Chat 3 el grupo encuentra errores normativos o de cálculo, conviene que reemplacen a estos o se agreguen, porque valen más para la evaluación («errores que el grupo detectó»).

### Error N°1
- **Fecha / chat:** 13-12-2026 / Chat 2, etapa 5 (verificaciones normativas).
- **Qué dijo la IA:** en la tabla resumen de corte basal, cuando Q0 < Qmín, el programa mostraba «**NO CUMPLE Qmín**», en rojo y como incumplimiento.
- **Valor o fórmula correcta (con norma, artículo o tabla):** si Q0 < Qmín, la norma no lo trata como incumplimiento. Lo que exige es multiplicar desplazamientos, rotaciones y solicitaciones por Qmín/Q0, para que Q0 llegue a Qmín (NCh433 Of.96 6.3.7.1; mod.2009 6.3.7.1; NCh433:2026 6.3.6.1; filas 8.1–8.3 de `parametros_normativos.md`).
- **Cómo se detectó:** al revisar la captura de la sección e) con el caso flexible de 10 pisos.
- **Cómo se corrigió:** el texto pasó a «Q0 < Qmín → se escala todo por (factor) (obligatorio); luego Q0 = Qmín», en color de aviso.
- **Evidencia:** sin captura del estado anterior (la corrección se hizo antes de guardar `versiones/programa_v5.html`). Queda descrito en el Chat 2.

### Error N°2
- **Fecha / chat:** 13-12-2026 / Chat 2, etapa 4 (respuesta SRSS).
- **Qué dijo la IA:** en la tabla por piso, la columna se titulaba «Δ/h [–]», pero los valores se mostraban multiplicados por 1000 y con el símbolo ‰. Por ejemplo, decía 0,5630‰ en vez de 0,000563. El encabezado y el valor tenían unidades distintas.
- **Valor o fórmula correcta (con norma, artículo o tabla):** Δ/h es adimensional y se compara directo con el límite 0,002 (NCh433 Of.96 5.9.2; NCh433:2026 5.9.2 y Tabla 5; filas 9.1–9.3). Lo correcto es mostrar 0,000563 [–].
- **Cómo se detectó:** al leer la salida de texto de la prueba automatizada del ejemplo de 5 pisos.
- **Cómo se corrigió:** se muestra el valor decimal con 6 decimales y sin ‰, igual que en la verificación de la etapa 5 y en el CSV.
- **Evidencia:** sin captura (se corrigió antes de guardar `versiones/programa_v4.html`). Queda descrito en el Chat 2.

### Error N°3
- **Fecha / chat:** 13-12-2026 / Chat 2, etapa 6 (gráficos).
- **Qué dijo la IA:** el gráfico de espectros de diseño cortaba el eje Y bajo el máximo de Sa: la meseta del espectro quedaba fuera del gráfico. Además, los rótulos T3, T4 y T5 se encimaban.
- **Valor o fórmula correcta (con norma, artículo o tabla):** el gráfico debe mostrar el espectro completo con los Tn marcados (enunciado 1.3 f). Con el gráfico cortado, el valor máximo de Sa no se podía leer.
- **Cómo se detectó:** al revisar la captura del gráfico. En la misma revisión apareció otro error: el valor que aparece al pasar el mouse leía la leyenda en vez del gráfico.
- **Cómo se corrigió:** el máximo del eje se redondea hacia arriba al siguiente valor de la escala; los rótulos de los Tn solo se dibujan si hay espacio; el valor al pasar el mouse se lee del gráfico correcto.
- **Evidencia:** `05_bitacora/chat2_etapa6_eje_espectro_cortado.png` (captura del estado con el error).

### Error N°4
- **Fecha / chat:** 13-12-2026 / Chat 3 (verificación independiente).
- **Qué dijo la IA:** en la primera versión de `verificacion.md`, cuatro valores del cálculo «a mano» estaban mal redondeados en la última cifra:
  - f2 = 6,8210 Hz, cuando el valor es 6,820946, que redondea a 6,8209;
  - Γ1 = 10,6615 √t, cuando el valor es 10,66141, que redondea a 10,6614;
  - u1 = Δ1 = 0,6874 cm en NCh433 Of.96 (caso de 2 pisos, suelo c), cuando el valor es 0,687350, que redondea a 0,6873;
  - R* = 3,4566 en el caso N = 1 (Of.96 y D.S. 117, suelo III), cuando el valor es 3,45654, que redondea a 3,4565.
- **Valor o fórmula correcta (con norma, artículo o tabla):** los valores correctos son los indicados. Las fórmulas estaban bien:
  - f = ω/2π;
  - Γ = φᵀM·1;
  - u = √(Σ un²);
  - R* = 1 + T*/(0,10·T0 + T*/R0), de NCh433 Of.96 6.3.5.3, ec. 6-10, y de la mod.2009 6.3.5.3, ec. 10 (filas 6.1 y 6.2 de `parametros_normativos.md`).

  El error estaba en arrastrar redondeos intermedios en el cálculo a mano, no en el método.
- **Cómo se detectó:** al comparar con el programa. El programa mostraba 6,8209, 10,6614, 0,6873 y 3,4565. Para decidir cuál tenía razón, se imprimió el valor con todas sus cifras desde el script independiente (`verif.py`), y el script dio la razón al programa en los cuatro casos.
- **Cómo se corrigió:** se corrigieron las secciones A y B de `verificacion.md` y se dejó constancia en la sección C.4.
- **Evidencia:** `claude/verificacion.md`, sección C.4.
- **Lección:** la comparación cruzada sirve en los dos sentidos. Una discrepancia no significa automáticamente que el programa esté mal: también puede estarlo la verificación.

### Error N°5
- **Fecha / chat:** 27-12-2026 / revisión normativa. El error venía del Chat 1 y se arrastró al Chat 2.
- **Qué dijo la IA:** en `parametros_normativos.md` y en `programa.html`, NCh433 Of.96 mezclaba dos ediciones de la misma norma:
  - A0, suelos, espectro, R y R0, R*, cortes, deriva y modos (filas 1.1, 3.1, 4.1, 5.1, 6.1, 7.1, 8.1, 9.1 y 10.1) se citaban de la impresión de 1996, con ecuaciones «6-8», «6-9», «6-10», etc.;
  - I (fila 2.1) se citaba de la versión modificada en 2009, porque es la que tiene las categorías I–IV.

  La regla del proyecto dice «no mezclar versiones».
- **Valor o fórmula correcta (con norma, artículo o tabla):** los valores son idénticos en ambas ediciones. Se comprobó con la imagen de cada página de las dos. Por ejemplo:
  - Tabla 6.2: PDF 38 en 1996 y PDF 43 en mod.2009;
  - Tabla 5.1, «Pórticos – Hormigón armado» R = 7, R0 = 11: PDF 30 en 1996 y PDF 35 en mod.2009;
  - R*: ec. 6-10 en 1996 y ec. 10 en mod.2009;
  - corte basal: 6.3.7.1 y 6.3.7.2, en PDF 37 en 1996 y PDF 42 en mod.2009.

  Lo que estaba mal era la fuente citada, no el número.
- **Cómo se detectó:** en la revisión de dos pasos (PDF → documento → programa). La IA marcó la mezcla como observación O1 y el grupo decidió que Of.96 se cita siempre en su versión modificada en 2009.
- **Cómo se corrigió:** se reescribieron las citas de esas filas con las páginas, cláusulas y ecuaciones de la mod.2009, en el documento y en los textos de cita del programa (`DATOS_NORMA.of96`, `VERIF_NORMA.of96`, `CITA_EXTRA.of96` y dos comentarios). Ningún número del programa cambió.
- **Evidencia:** commit en la rama `normas`; `parametros_normativos.md`, sección 5.

## 4. Registro continuo

| Fecha | Chat | Descripción breve | ¿Error de IA? | Acción |
|---|---|---|---|---|
| 12-12-2026 | 2 | La IA no encontró en el proyecto el enunciado ni `parametros_normativos.md`, y lo informó en vez de suponer su contenido. | No | El grupo subió y conectó los archivos. |
| 13-12-2026 | 2 | Etapa 1: mensaje con concordancia incorrecta («faltan 1», «sobran 1»). | Sí (menor) | Se corrigió a «falta 1» / «sobra 1». |
| 13-12-2026 | 2 | Etapa 2: la IA preguntó por el valor de g para P = Σm·g, porque no estaba explícito. Usó 9,81 m/s², coherente con los 981 cm/s² del D.S. 117 Art. 13. | No | El grupo lo aprobó. |
| 13-12-2026 | 2 | Etapa 2: con los N modos siempre se llega al 100 %, así que el aviso del 90 % nunca habría aparecido. Se agregó «Modos a considerar» y el número mínimo de modos para el 90 % (como en ETABS). | No (mejora) | Agregado. |
| 13-12-2026 | 2 | Etapas 3 y 5: la IA revisó sus resultados con scripts escritos por ella misma y con la misma lectura del documento. **No es una verificación independiente.** | Limitación | Queda para la revisión manual y el Chat 3. |
| 13-12-2026 | 2 | Etapa 4: la IA explicó de forma confusa la regla de escalamiento por Qmín/Qmáx y el grupo no la entendió. | Sí (comunicación) | Se reescribió citando las filas 8.1–8.3. |
| 13-12-2026 | 2 | Etapa 4: encabezado «Δ/h [–]» con valores en ‰. | Sí | Ver Error N°2. |
| 13-12-2026 | 2 | Etapa 5: «NO CUMPLE Qmín» cuando corresponde escalar. | Sí | Ver Error N°1. |
| 13-12-2026 | 2 | Etapa 6: eje Y del espectro cortado y rótulos encimados. | Sí | Ver Error N°3. |
| 13-12-2026 | 2 | Etapa 6: el valor que aparece al pasar el mouse leía la leyenda en vez del gráfico. | Sí | Corregido. |
| 13-12-2026 | 2 | Etapa 6: el rótulo «límite 0,0020» del gráfico de deriva quedaba cortado o tapaba la curva. | Sí (menor) | Se movió. |
| 13-12-2026 | 2 | Programa completo, guardado como `claude/programa.html` y en `02_programa/`, con copias por etapa en `02_programa/versiones/`. | – | Pendiente la revisión manual (`pendientes_revision_programa.md`). |
| 13-12-2026 | 3 | La IA leyó el enunciado y `parametros_normativos.md`, pero no el código de `programa.html`, para que la verificación fuera independiente. Escribió su propio script (`verif.py`, numpy/scipy). | No | – |
| 13-12-2026 | 3 | La IA ejecutó `programa.html` como caja negra en un navegador automático. Probó: el caso de 2 pisos, los 6 casos límite, 5 pruebas extra (con zonas, categorías y suelos distintos) y 12 entradas inválidas. **Sin discrepancias** entre el programa y la verificación. | No | Resultado en `verificacion.md`, sección C. |
| 13-12-2026 | 3 | Redondeos mal hechos en 4 valores del cálculo a mano de la verificación (f2, Γ1, u1 de Of.96 y R* de N = 1). | Sí | Ver Error N°4. |
| 13-12-2026 | 3 | Al resumir el Error N°4 en el chat, la IA invirtió la fila de Γ1: puso «decía 10,6614 → correcto 10,6615», cuando era al revés. El documento sí lo tenía bien. | Sí (menor) | Corregido en el chat y en esta bitácora. |
| 13-12-2026 | 3 | Límite declarado: la verificación es independiente en el código, pero usa las mismas decisiones del grupo (A1 SRSS, A6, A7). Si una decisión fuera incorrecta, el programa y la verificación coincidirían en el error. | Limitación | Mencionarlo en el informe. |
| 27-12-2026 | Rev. | Revisión PDF → `parametros_normativos.md` → `programa.html`, mirando la imagen de cada página citada. Ningún valor ni fórmula distinto. | No | Tabla de revisión entregada en el chat. |
| 27-12-2026 | Rev. | Of.96 citada de dos ediciones distintas (1996 y mod.2009). | Sí | Ver Error N°5. |
| 27-12-2026 | Rev. | El programa citaba el D.S. 117, Art. 13 como fuente de g (9,81 m/s² y 981 cm/s²) para las tres normas, aunque Of.96 y 2026 no dan ese valor y g es solo una constante de unidades. Esto corrige la anotación del 13-12 que daba la cita por buena. | Sí (cita) | Se quitó la cita (O2). |
| 27-12-2026 | Rev. | La IA no pudo dejar `01_normas` en solo lectura, porque la carpeta del grupo ya estaba conectada con escritura. Solo leyó y no escribió en ella. | Limitación | – |
| 27-12-2026 | Rev. | Decisión del grupo: solo se usa la denominación G de NCh170:2016. Se quitó del documento la fila 11.2 (grados H del D.S. 60), que el programa no usaba. | No (decisión) | Fila eliminada. |
