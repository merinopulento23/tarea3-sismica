# Pendientes de revisión manual – programa.html (Chat 2)

Lista de todo lo que el grupo debe revisar a mano antes de entregar. Se actualiza al cerrar cada etapa.
Marcar con [x] lo revisado. «Fila» = fila de `parametros_normativos.md`.

Última actualización: 13-12-2026, etapa 8 (programa completo). Versión vigente: `02_programa/programa.html` (también en el proyecto como `claude/programa.html`); copias por etapa en `02_programa/versiones/`.

---

## A. Valores normativos cargados en el programa (bloques `NORMA`, `DATOS_NORMA` y `VERIF_NORMA` del código)

Comparar cada número del código con el documento y, si se quiere, con el PDF.

- [ ] Grados G → f'c (G17 a G60) y rechazo de G05, G10 y G15 por NCh170 3.18 (fila 11.1).
- [ ] Ec = 4700·√f'c en MPa (filas 12.4 y 12.5).
- [ ] A0 por zona en las tres normas, y Z del D.S. 117 (filas 1.1 a 1.3).
- [ ] I por categoría I–IV, iguales en las tres normas (filas 2.1 a 2.3).
- [ ] Parámetros de suelo de Of.96: S, T0, T', n y p (fila 3.1).
- [ ] Parámetros de suelo del D.S. 117: S, T0, T', n, Ta, Tb, Tc, Td, αAA, αVV, αDD y p (fila 3.2).
- [ ] Parámetros de suelo de 2026 para A, B, C y D (fila 3.3).
- [ ] Cd* de 2026, las 4 expresiones por suelo (fila 3.4). Hoy solo es informativo.
- [ ] R = 7 y R0 = 11 en las tres normas (filas 5.1 a 5.3).
- [ ] Qmín: Of.96 y D.S. 117 sin S; 2026 con S (filas 8.1 a 8.3).
- [ ] Cmáx = 0,35·S·A0 para R = 7 (filas 8.1 a 8.3).
- [ ] Límite de deriva 0,002·h en las tres normas (filas 9.1 a 9.3).

## B. Interpretaciones y decisiones que hay que confirmar (idealmente con la profesora)

- [ ] **A1:** se combina por SRSS aunque la norma exige CQC. Mencionarlo en el informe.
- [ ] **A6:** primer tramo del espectro del D.S. 117, recta desde A0 en T = Ta hasta αAA en T = Tb (lectura de la figura).
- [ ] **A7:** Sd = Sa·g·Tn²/(4π²) con el Sa **reducido** por R*. El Sde elástico solo se muestra como información.
- [ ] **R\* del D.S. 117:** fórmula de la mod.2009, con T0 de la tabla del D.S. 117 y R0 = 11.
- [ ] **Equivalencia de suelos:** los casos c y d usan suelo III en Of.96 y en el D.S. 117 (enunciado 1.2).
- [ ] **g:** g = 9,81 m/s² para P = Σm·g y g = 981 cm/s² para el espectro. Aprobado por el grupo el 13-12.
- [ ] **T\*:** se toma el modo de mayor M*n entre todos los modos, no solo entre los considerados.
- [ ] **Corte basal y escalamiento:**
  - Si Q0 < Qmín, se multiplican todo (desplazamientos y fuerzas) por Qmín/Q0, de forma obligatoria.
  - Si Q0 > Qmáx, solo se muestra el factor Qmáx/Q0 para las fuerzas, como opción, y las tablas quedan sin reducir.
  - Los desplazamientos nunca se reducen.
- [ ] **Deriva:** se verifica con el desplazamiento del espectro reducido, en el centro de masas, sin amplificar y escalado por Qmín si corresponde.
- [ ] **Combinación de la deriva (cambiada el 27-12-2026):** Δᵢ = |uᵢ − uᵢ₋₁| con los u ya combinados por SRSS, como en el programa de la calculadora del grupo. Antes se calculaba Δ en cada modo y se combinaba por SRSS. Con el método nuevo, la deriva de los pisos superiores sale igual o menor (en un edificio de 3 pisos de la calculadora, hasta 27 % menor en el piso 3). Si uᵢ < uᵢ₋₁ aparece un aviso. **Las tablas de deriva de los pisos 2 en adelante de `verificacion.md` (Chat 3) se calcularon con el método anterior y hay que actualizarlas.** V, Q0 y M0 siguen combinándose por SRSS modo a modo.

## C. Comprobaciones numéricas sugeridas (para el Chat 3 / informe)

- [ ] Caso de 2 pisos iguales: ω1/√(k/m) = 0,618 y ω2/√(k/m) = 1,618 (botón «Cargar caso de verificación»).
- [ ] ΦᵀMΦ = I, ΦᵀKΦ = Ω y ΣM*n = Σmi: el programa las muestra.
- [ ] Q0n = M*n·San·g en cada modo: el programa lo muestra.
- [ ] N = 1: T = 2π√(m/k), Γ = √m, M* = m y Q0 = m·Sa·g.
- [ ] Uno o dos valores de Sa por norma calculados con calculadora (ver los casos de prueba de las etapas 3 y 4 más abajo).
- [ ] Caso con Q0 < Qmín (ej.: N = 10, G25, a = 45, β = 0,5, h = 10*3,2, n = 10*3, m = 10*90, zona 3, caso d, cat. II): revisar el factor y la deriva escalada.
- [ ] Caso con Q0 > Qmáx (ej.: N = 2, G30, a = 60, h = 3 3, n = 6 6, m = 20 20): revisar que los desplazamientos no se reduzcan.

## D. Usabilidad y validación

- [ ] Probar los mensajes de error de la tabla de la etapa 1 (largo del vector, negativos, G27, G15, N fuera de rango, sin norma).
- [ ] Rangos de los avisos que no bloquean el cálculo: a entre 20 y 150 cm, h entre 2 y 8 m y β > 1. No son normativos: decidir si se dejan.
- [ ] Entrada con coma decimal, «;» y la notación `5*3,0`.
- [ ] Límite N ≤ 15 (el enunciado pide al menos 10; el grupo lo bajó de 30 a 15 el 27-12-2026).

## D2. Gráficos (etapa 6)

- [ ] Espectro: las curvas y los puntos de cada modo coinciden con la tabla de la sección c). Muchas veces Of.96 y 2026 quedan uno encima del otro (casos a y b, donde S = 1 o T0 y p son iguales): por eso se diferencian por el trazo y la marca.
- [ ] Formas modales: el número de cruces por cero del modo n es n − 1.
- [ ] Perfiles: se grafican los valores **de diseño**, ya escalados por Qmín/Q0 si corresponde, igual que en la sección e).
- [ ] Deriva: la línea roja es el límite de cada norma (hoy 0,002 en las tres).
- [ ] Revisar que se lean bien al imprimir o al exportar a PDF para el informe.

## D3. Exportación CSV (etapa 7)

- [ ] Abrir `tarea3_todas_las_tablas.csv` en el Excel del grupo con el formato «Excel en español» y confirmar que las columnas se separan bien y que los números se leen como números.
- [ ] Si algún computador tiene Excel en inglés, probar el formato «Internacional».
- [ ] Comparar algunos valores del CSV con la pantalla. El CSV trae 12 cifras significativas y la pantalla viene redondeada.
- [ ] Confirmar que las 16 tablas traen las unidades en el encabezado.

## D4. Trazabilidad y memoria de cálculo (etapa 8)

- [ ] Tabla de trazabilidad (sección h): cada fila trae la cita correcta. Revisar sobre todo las citas que remiten a la mod.2009 en las filas del D.S. 117.
- [ ] Memoria de cálculo (sección i): rehacer con calculadora un modo y un piso de una norma, siguiendo los valores reemplazados, y compararlos con el resultado.
- [ ] Memoria del D.S. 117: revisar que el tramo del espectro que muestra corresponda al Tn (Ta–Tb, meseta, Tc–Td o T > Td).
- [ ] Memoria de un piso escalado por Qmín (caso flexible de la sección C): revisar que el factor se aplique a u, Δ y V.

## F. Para el informe y la bitácora

- [ ] Las versiones de cada etapa están en `02_programa/versiones/` y sirven de evidencia para la bitácora.
- [ ] Detalles corregidos durante el chat 2, por si sirven para la bitácora (son errores de programación, no normativos):
  - Etapa 6: el tooltip leía el SVG de la leyenda en vez del gráfico.
  - Etapa 6: el eje Y del espectro cortaba la meseta.
  - Etapa 5: un texto decía «NO CUMPLE Qmín» cuando lo que corresponde es escalar.
- [ ] Manual de uso de una página (Chat 4).

## E. Valores de referencia entregados en el chat (ejemplo de 5 pisos: G25, a = 50 cm, h = 3,5 4*3, n = 5*4, m = 60 60 60 60 45, zona 2, caso b, cat. II)

| | Of.96 | D.S. 117 | NCh433:2026 |
|---|---|---|---|
| T1 = T* [s] | 0,3875 | 0,3875 | 0,3875 |
| R* | 6,9404 | 6,9404 | 6,9404 |
| Sa1 [g] | 0,10421 | 0,10758 | 0,10421 |
| Sd1 [cm] | 0,3888 | 0,4013 | 0,3888 |
| Q0 SRSS [kN] | 269,99 | 278,71 | 269,99 |
| Techo SRSS [cm] | 0,4787 | 0,4942 | 0,4787 |
| M0 [kN·m] | 2785,04 | 2875,00 | 2785,04 |

Caso de 2 pisos (G30, a = 40, h = 3, n = 3, m = 30): k = 73 224,4 kN/m; ω = 30,5337 y 79,9383 rad/s; T = 0,2058 y 0,0786 s; Γ = 7,5388 y −1,7797; M* = 56,833 y 3,167 t.
