# Parámetros normativos – Tarea 3 Ingeniería Sísmica (Chat 1)

Fuente única: los PDF de `01_normas/` (carpeta local del grupo). Ningún valor sale de memoria.
Fecha de extracción: 12-12-2026.

**Convención de páginas:** «PDF p. X» es la página del archivo; «impr. Y» es el número impreso al pie.
- NCh433 Of.96: se usa **siempre la versión modificada en 2009** (`NCh433 Of 1996 mod 2009.pdf`, escaneado, leído por OCR y verificado con imagen): impr. = PDF − 12. Lo decidió el grupo el 27-12-2026. La impresión de 1996 (`NCh433 of 1996.pdf`) ya no se cita.
- D.S. N°117 (`Decreto-117_14-FEB-2011.pdf`, copia de leychile): «PDF p.» = «página X de 10» de leychile. Las tablas, fórmulas y figuras son **imágenes** dentro del PDF.
- NCh433:2026 (`NCh 433 2026.pdf`, 5.ª edición, 2026-03-26): impr. = PDF − 5.
- NCh170:2016, NCh430 Of.2008, NCh430:2026, D.S. N°60 (`Decreto-60_13-DIC-2011.pdf`, artículo 3° en imágenes).
- Agregados el 13-12-2026: `NCh433 Of 1996 mod 2009.pdf`, `ACI 08.pdf` (ACI 318S-08, escaneado sin texto) y `ACI 19.pdf` (ACI 318-19 en español, con texto).

**Marca de revisión:** las filas que cambiaron en la segunda revisión contra el PDF llevan **[CORREGIDO EN REVISIÓN]** en Observaciones. El detalle está en la sección final, «Registro de la revisión».

---

## 1. Tabla de parámetros

| # | Parámetro | Norma | Artículo/Tabla | Página | Valor o fórmula | Observaciones |
|---|---|---|---|---|---|---|
| 1.1 | A0 por zona | NCh433 Of.96 mod.2009 | 6.2.3.2, Tabla 6.2 | PDF 38 (impr. 26) y PDF 43 (impr. 31) | Zona 1: 0,20 g · Zona 2: 0,30 g · Zona 3: 0,40 g | — |
| 1.2 | A0 y Z por zona | D.S. 117 | Art. 14, tabla «Valor de la aceleración efectiva A0 y del factor Z» | PDF 9 (imagen) | Zona 1: A0 = 0,20 g, Z = 0,50 · Zona 2: 0,30 g, Z = 0,75 · Zona 3: 0,40 g, Z = 1,00 | El Art. 13 (PDF 7) indica que para construir el espectro se debe usar g = 981 cm/s². Z multiplica αAA, αVV y αDD (ver 3.2). |
| 1.3 | A0 por zona | NCh433:2026 | 6.2.3.2, Tabla 7 | PDF 51 (impr. 46) | Zona 1: 0,20 g · Zona 2: 0,30 g · Zona 3: 0,40 g | Igual a Of.96. |
| 2.1 | I por categoría | NCh433 Of.96 mod.2009 | 4.3.1, Tabla 4.1 (categorías) y Tabla 6.1 | PDF 19–20 (impr. 7–8) y PDF 43 (impr. 31) | Cat. I: 0,6 · II: 1,0 · III: 1,2 · IV: 1,2 | Categorías I–IV, las mismas que pide el enunciado (1.2). |
| 2.2 | I por categoría | NCh433 Of.96 mod.2009 (supletoria del D.S. 117, Art. 1°) | 4.3.1, Tabla 4.1 (categorías) y Tabla 6.1 | PDF 19–20 (impr. 7–8) y PDF 43 (impr. 31) | Cat. I: 0,6 · II: 1,0 · III: 1,2 · IV: 1,2 | El D.S. 117 no define I y remite a la cláusula 6.2.3 de la mod.2009 (Art. 12, PDF 7). La mod.2009 ya usa las categorías I–IV (I = aisladas o provisionales; II = habitación o uso público; III = aglomeración de personas o contenido de gran valor; IV = esenciales y gubernamentales). **[ACTUALIZADO 13-12 con nuevo PDF]** |
| 2.3 | I por categoría | NCh433:2026 | 4.3.1, Tabla 3 y Tabla 6 | PDF 30–31 (impr. 25–26) y PDF 51 (impr. 46) | Cat. I: 0,6 · II: 1,0 · III: 1,2 · IV: 1,2 | Tabla 3 nombra los tipos: I = provisorias o menores; II = ocupación normal; III = importantes; IV = estratégicas. |
| 3.1 | Parámetros de suelo (casos a–d = I, II, III, III) | NCh433 Of.96 mod.2009 | Tabla 6.3 (tipos definidos en Tabla 4.3) | PDF 43 (impr. 31); Tabla 4.3 en PDF 25 (impr. 13) | **I:** S = 0,90; T0 = 0,15 s; T' = 0,20 s; n = 1,00; p = 2,0 · **II:** 1,00; 0,30; 0,35; 1,33; 1,5 · **III:** 1,20; 0,75; 0,85; 1,80; 1,0 · (IV: 1,30; 1,20; 1,35; 1,80; 1,0, no se usa) | Los casos c y d usan ambos suelo III (según la tabla de equivalencias del enunciado). |
| 3.2 | Parámetros de suelo (casos a–d = I, II, III, III) | D.S. 117 | Art. 14: tabla «parámetros que dependen del tipo de suelo» y tabla «parámetros que definen el espectro de pseudo aceleraciones elásticas» | PDF 9 (imagen) | Tabla 1 (S, T0, T', n): **I:** 0,90; 0,15 s; 0,20 s; 0,85 · **II:** 1,00; 0,30; 0,35; 0,70 · **III:** 1,20; 0,75; 0,85; 0,80. Tabla 2 (Ta, Tb, Tc, Td en s; αAA, αVV, αDD; p): **I:** 0; 0,13; 0,22; 2,53; 1087 Z; 51,5 Z; 25,0 Z; 0,8 · **II:** 0; 0,20; 0,32; 2,02; 1099 Z; 88,0 Z; 37,5 Z; 0,6 · **III:** 0; 0,37; 0,68; 1,75; 1142 Z; 144,0 Z; 50,0 Z; 0,6 | La primera tabla **no tiene columna p**. El p del D.S. 117 es el de la segunda tabla y es otro p (exponente del tramo de velocidad). **Los valores de n difieren de Of.96.** Nota de la tabla: «el período del suelo está entre Tb y Tc». El suelo IV necesita estudio especial (Art. 5, PDF 4). |
| 3.3 | Parámetros de suelo (casos a–d = A, B, C, D) | NCh433:2026 | Tabla 8 (tipos en Tabla 2) | PDF 51 (impr. 46); Tabla 2 en PDF 29 (impr. 24) | **A:** S = 0,90; T0 = 0,15 s; T' = 0,20 s; n = 1,00; p = 2,0 · **B:** 1,00; 0,30; 0,35; 1,33; 1,5 · **C:** 1,05; 0,40; 0,45; 1,40; 1,6 · **D:** 1,20; 0,75; 0,85; 1,80; 1,0 · (E: 1,30; 1,20; 1,35; 1,80; 1,0, no se usa) | A, B y D coinciden con I, II y III de Of.96. C es nuevo. |
| 3.4 | Cd* (factor de desplazamiento) | NCh433:2026 | Tabla 10 | PDF 52 (impr. 47) | **A:** 1,0 si Tn ≤ 0,23 s; −0,055Tn² + 0,36Tn + 0,92 si 0,23 < Tn ≤ 2,52 s; 0,08Tn² − 0,9Tn + 3,24 si 2,52 < Tn ≤ 5,00 s · **B:** 1,0 si Tn ≤ 0,47 s; 0,95Tn + 0,55 si 0,47 < Tn ≤ 2,02 s; 0,065Tn² − 0,75Tn + 3,72 si 2,02 < Tn ≤ 5,00 s · **C:** 1,0 si Tn ≤ 0,65 s; 0,57Tn + 0,63 si 0,65 < Tn ≤ 2,02 s; 0,055Tn² − 0,63Tn + 2,83 si 2,02 < Tn ≤ 5,00 s · **D:** 1,0 si Tn ≤ 0,90 s; 1,1Tn si 0,90 < Tn ≤ 1,75 s; 1,93 si 1,75 < Tn ≤ 5,00 s | Solo existe en NCh433:2026. No hay expresión para Tn > 5,00 s ni para el suelo E (6.3.4.4 pide un estudio especial). |
| 4.1 | Espectro de diseño y α | NCh433 Of.96 mod.2009 | 6.3.5.1 (ec. 8) y 6.3.5.2 (ec. 9) | PDF 40 (impr. 28) | Sa = I·A0·α / R* · α = [1 + 4,5 (Tn/T0)^p] / [1 + (Tn/T0)³] | **Sa de Of.96 no lleva S.** T0 y p de la Tabla 6.3. |
| 4.2 | Espectro de diseño | D.S. 117 | Art. 12 (ec. 9), Art. 13 (figura) y Art. 14 (tablas) | PDF 7 (ec. 9), PDF 8 (figura), PDF 9 (tablas) | Sa = Sae / (R*/I). Sae (cm/s²) según la «definición genérica» de la figura: tramo T entre Ta y Tb sube desde A0 hasta αAA; meseta αAA entre Tb y Tc; entre Tc y Td vale (2π/T^p)·αVV; para T > Td vale (4π²/T²)·αDD | **El D.S. 117 no usa α ni T0/p de la ec. 6-9.** Está definido por una figura, no por una ecuación con tramos. Que el primer tramo sea lineal es lectura de la figura (ver A6). Revisé la continuidad de los tramos con la tabla del suelo I y calza (en Tc: 2π·51,5Z/0,22^0,8 ≈ 1085Z frente a 1087Z). |
| 4.3 | Espectro de diseño y α | NCh433:2026 | 6.3.4.1 (ec. 8) y 6.3.4.2 (ec. 9) | PDF 46 (impr. 41) | Sa = I·S·A0·α / R* · α = [1 + 4,5 (Tn/T0)^p] / [1 + (Tn/T0)³] | **Sa de 2026 sí incluye S.** α tiene la misma forma que en Of.96. T0 y p de la Tabla 8. |
| 5.1 | R y R0 | NCh433 Of.96 mod.2009 | 5.7.1, Tabla 5.1 | PDF 32 (impr. 20) y PDF 35 (impr. 23) | Sistema «**Pórticos**», material «**Hormigón armado**»: R = 7; R0 = 11 | Nota 1 de la tabla: los valores suponen que se cumple 5.3.4 (NCh430). |
| 5.2 | R y R0 | NCh433 Of.96 mod.2009 (supletoria del D.S. 117, Art. 1°) | 5.7.1, Tabla 5.1 | PDF 32 (impr. 20) y PDF 35 (impr. 23) | Sistema «**Pórticos**», material «**Hormigón armado**»: R = 7; R0 = 11 | Nota 1: los valores suponen que se cumple 5.3.4 (NCh430). **[ACTUALIZADO 13-12 con nuevo PDF]** |
| 5.3 | R, R0 y Dcm | NCh433:2026 | 5.7.1, Tabla 5 | PDF 36 (impr. 31) y PDF 39 (impr. 34) | Sistema «**Marcos resistentes a momento**», material «Hormigón armado», fila a) «**Marcos especiales de hormigón vaciado en sitio**»: R = 7; R0 = 11; Dcm máx = 0,002 0 h | La tabla solo trae **marcos especiales**. No hay fila para marcos de hormigón «corrientes» o «intermedios» (ver A5). |
| 6.1 | R* | NCh433 Of.96 mod.2009 | 6.3.5.3 (ec. 10) | PDF 41 (impr. 29) | R* = 1 + T* / (0,10·T0 + T*/R0) | T* es el período del modo con mayor masa traslacional equivalente en la dirección de análisis. **No depende de ningún peso.** **No hay tope ni límite para R*.** La ec. 11 alternativa (R* = 1 + N·R0/(4·T0·R0 + N)) es solo para edificios con muros y no aplica a marcos. |
| 6.2 | R* | NCh433 Of.96 mod.2009 (supletoria del D.S. 117, Art. 1°) | 6.3.5.3 (ec. 10) | PDF 41 (impr. 29) | R* = 1 + T* / (0,10·T0 + T*/R0) | El D.S. 117 usa R* en Sa = Sae/(R*/I) y lo toma de la mod.2009. T* = período del modo con mayor masa traslacional equivalente. **No depende de ningún peso. No tiene tope.** T0: el D.S. 117 trae su propia tabla de T0 (Art. 14, PDF 9), que para los suelos I, II y III coincide con la mod.2009 (0,15; 0,30; 0,75 s). La ec. 11 (muros) no aplica. **[ACTUALIZADO 13-12 con nuevo PDF]** |
| 6.3 | R* | NCh433:2026 | 6.3.4.3 (ec. 10) | PDF 46 (impr. 41) | R* = 1 + T* / (0,10·T0 + T*/R0) | Misma forma que Of.96, con T0 de la Tabla 8. T* = período del modo con mayor masa de traslación equivalente. **No depende de ningún peso.** **No hay tope para R*.** Símbolo R1 = R*·(Q0/Qmín) si Q0/Qmín ≤ 1, y R1 = R* si el cociente es mayor (3.2, PDF 10, impr. 5). R1 se usa solo para separaciones (5.10.1). |
| 7.1 | Sd | NCh433 Of.96 mod.2009 | — | — | **NO ENCONTRADO.** La norma no define ningún desplazamiento espectral ni Sd. | La relación Sd = Sa·(Tn/2π)² viene de la notación de clases del enunciado, no de la norma. La norma solo pide calcular los desplazamientos con las acciones de diseño de la cláusula 6 (5.9.1, PDF 32). |
| 7.2 | Sde | D.S. 117 | Art. 4 (símbolos) y Art. 9 | PDF 3 y PDF 6 (imagen) | Sde(T) = T²/(4π²) · Sae(T), con Sde en cm y Sae en cm/s². Además δu = 1,3·Sde(Tag) | **No hay Cd ni factor equivalente.** Es elástico, con 5 % de amortiguamiento y sin R*. Se usa para el desplazamiento de diseño del techo δu (hormigón armado). Tag es el período agrietado del modo con mayor masa traslacional y se permite aproximarlo como 1,5 veces el período con secciones brutas. |
| 7.3 | Sde | NCh433:2026 | 6.3.4.4 (ec. 11) y 5.9.5 (ec. 2) | PDF 47 (impr. 42) y PDF 38 (impr. 33) | Sde(Tn) = Tn²/(4π²) · α · A0 · Cd*, con Sde en cm, A0 en cm/s² y Cd* de la Tabla 10. Además δu = 1,3·I·Sde(Tag) | **Sde no lleva S, I ni R*.** El I aparece recién en δu. Es elástico (5 %). Para el suelo E se necesita un estudio especial. |
| 8.1 | Corte basal mín. y máx. | NCh433 Of.96 mod.2009 | 6.3.7.1, 6.3.7.2, 6.2.3.1 y Tabla 6.4 | PDF 42 (impr. 30), PDF 37 (impr. 25) y PDF 43 (impr. 31) | Qmín = I·A0·P/(6g) · Qmáx = I·Cmáx·P, con Cmáx para R = 7: 0,35·S·A0/g (Tabla 6.4) | Si Q0 < Qmín: se **deben** multiplicar desplazamientos, rotaciones y solicitaciones por un factor tal que Q0 llegue a Qmín. Si Q0 > Qmáx: las solicitaciones **pueden** multiplicarse por un factor para no pasar de Qmáx, y **esto no rige para los desplazamientos**. **Qmín no lleva S.** P es el peso total sobre el nivel basal (6.2.3.3, PDF 38). |
| 8.2 | Corte basal mín. y máx. | NCh433 Of.96 mod.2009 (supletoria del D.S. 117, Art. 1°) | 6.3.7.1, 6.3.7.2 y Tabla 6.4 | PDF 42 (impr. 30) y PDF 43 (impr. 31) | Qmín = I·A0·P/(6g) · Qmáx = I·Cmáx·P, con Cmáx para R = 7: 0,35·S·A0/g | Mismo texto y misma regla de escalamiento que Of.96: bajo Qmín se escalan desplazamientos y solicitaciones (obligatorio); sobre Qmáx se pueden escalar solo las solicitaciones, nunca los desplazamientos. Qmín no lleva S. S sale de la tabla de suelo del D.S. 117 (Art. 14). **[ACTUALIZADO 13-12 con nuevo PDF]** |
| 8.3 | Corte basal mín. y máx. | NCh433:2026 | 6.3.6.1, 6.3.6.2, 6.2.3.1.2 y Tabla 9 | PDF 50 (impr. 45) y PDF 51 (impr. 46) | Qmín = I·S·A0·P/(6g) · Qmáx = I·Cmáx·P, con Cmáx para R = 7 (fila «6 o más»): 0,35·(S·A0)/g. Para R fuera de la tabla: Cmáx = [2,5/(R + 0,8)]·S·A0/g | Regla de escalamiento igual a la de Of.96: bajo Qmín se escalan desplazamientos y solicitaciones (obligatorio); sobre Qmáx se pueden escalar solo las solicitaciones. **Qmín sí incluye S.** P es el peso sísmico total (6.2.3.3). |
| 9.1 | Límite de deriva | NCh433 Of.96 mod.2009 | 5.9.1 y 5.9.2 | PDF 32 (impr. 20) | Δ ≤ 0,002·h, medido en el **centro de masas** | Se calcula con las acciones sísmicas de diseño de la cláusula 6 (5.9.1), es decir, con el espectro **reducido** por R* y **sin amplificar**. Es el mismo límite para todos los sistemas. Si Q0 < Qmín, los desplazamientos también se escalan (6.3.7.1). (5.9.3, PDF 33, no aplica a un modelo 2D.) |
| 9.2 | Límite de deriva | NCh433 Of.96 mod.2009 (supletoria del D.S. 117, Art. 1°) (el Art. 9 del D.S. 117 solo trata δu) | 5.9.1 y 5.9.2 | PDF 32 (impr. 20) | Δ ≤ 0,002·h, medido en el **centro de masas** | Se calcula con las acciones de diseño de la cláusula 6, es decir, con el espectro **reducido** y sin amplificar. Es el mismo límite para todos los sistemas. **[ACTUALIZADO 13-12 con nuevo PDF]** |
| 9.3 | Límite de deriva | NCh433:2026 | 5.9.2, Tabla 5 y def. de Dcm en 3.2 | PDF 37 (impr. 32), PDF 39 (impr. 34) y PDF 11 (impr. 6) | Dcm ≤ 0,002 0·h (marcos especiales de HA vaciados en sitio), medido en el **centro de masas** | Dcm se «evalúa con el espectro de diseño», es decir, **reducido**. C5.9.2 lo confirma («se obtiene utilizando el espectro reducido»). **Sin amplificar.** Para acero SMF el límite sería 0,0025h. El límite depende del sistema solo en 2026. |
| 10.1 | Combinación modal y n.º de modos | NCh433 Of.96 mod.2009 | 6.3.6.2 (ec. 12 a 15) y 6.3.3 | PDF 41–42 (impr. 29–30) y PDF 39 (impr. 27) | X = √(Σi Σj ρij·Xi·Xj), con ρij por **CQC** (ξ = 0,05) o por **CQC con ruido blanco filtrado** (T0). Modos: todos los necesarios para que la suma de masas equivalentes sea **≥ 90 % de la masa total** | **La norma no permite SRSS.** El programa usa SRSS, como pide el enunciado (ver A1). |
| 10.2 | Combinación modal y n.º de modos | NCh433 Of.96 mod.2009 (supletoria del D.S. 117, Art. 1°) | 6.3.6.2 (ec. 12 a 15) y 6.3.3 | PDF 41–42 (impr. 29–30) y PDF 39 (impr. 27) | Combinación por CQC (ξ = 0,05) o CQC con ruido blanco filtrado. Modos: los necesarios para llegar a **≥ 90 %** de la masa total | Por decisión del grupo, el programa usa **SRSS**, como pide el enunciado (ver A1). **[ACTUALIZADO 13-12 con nuevo PDF]** |
| 10.3 | Combinación modal y n.º de modos | NCh433:2026 | 6.3.5.2 (ecuaciones en C6.3.5.2) y 6.3.2 | PDF 49–50 (impr. 44–45) y PDF 45 (impr. 40) | Método **CQC** o **CQC con ruido blanco filtrado** por suelo T0, con ξ = 0,05. Modos o vectores de Ritz necesarios para llegar a **≥ 90 %** de la masa total en cada dirección | **No permite SRSS.** |
| 11.1 | Grados G → f'c | NCh170:2016 | 4.1, Tabla 1 | PDF 12 (impr. 6) | G05 = 5 · G10 = 10 · G15 = 15 · G17 = 17 · G20 = 20 · G25 = 25 · G30 = 30 · G35 = 35 · G40 = 40 · G45 = 45 · G50 = 50 · G55 = 55 · G60 = 60 (MPa) | f'c se mide a los 28 días en probetas cilíndricas de 150 × 300 mm. La nota dice que «pueden existir grados mayores». Según 3.18 (PDF 10, impr. 4), **el grado mínimo para hormigón armado es G17**, lo que sirve para validar la entrada. NCh430:2026, Tabla 1 (4.2.1.2, PDF 12) repite la misma tabla. |
| 12.1 | Ec | NCh430 Of.2008 | 8.6.1 | PDF 12 (impr. 10) | Texto: «… módulo de elasticidad del hormigón Ec, según 8.5». Remite al **ACI 318-05**, que **no está** en los PDF. | El PDF «ACI 08» es la edición 318S-08, no la 318-05. Para el ACI 318S-08, ver la fila 12.4. **[ACTUALIZADO 13-12]** |
| 12.2 | Ec | D.S. 60 | Art. 3°, 8.7.1 | PDF 7 (imagen) | Texto: «… módulo de elasticidad del hormigón, Ec, según 8.5» del **ACI 318S-08**, que es el que adopta el D.S. 60 (Art. 1°). La fórmula está en la fila 12.4. | El comentario R.8.7.1 dice que en la práctica chilena se han usado secciones brutas, lo que respalda β = 1,0. **[ACTUALIZADO 13-12]** |
| 12.3 | Ec | NCh430:2026 | 4.1 (adopta ACI 318-19) y comentario a 19.2.2.1 | PDF 7 (impr. 2) y PDF 76 (impr. 71) | Remite al **ACI 318-19, 19.2.2.1**; la fórmula está en la fila 12.5. El comentario agregado por NCh430:2026 advierte que el Ec de esas ecuaciones difiere de los ensayos nacionales y que, en alta resistencia, el Ec real es menor. | **[ACTUALIZADO 13-12]** |
| 12.4 | Ec | ACI 318S-08 (adoptado por el D.S. 60) | 8.5.1 | PDF 115 (impr. 113) | Ec = wc^1,5 · 0,043·√f'c (MPa), para wc entre 1440 y 2560 kg/m³. **Para concreto de densidad normal: Ec = 4700·√f'c** (MPa) | PDF escaneado; verificado con la imagen. R8.5.1: los valores medidos varían típicamente entre 120 % y 80 % del valor especificado. **[NUEVO 13-12]** |
| 12.5 | Ec | ACI 318-19 (adoptado por NCh430:2026) | 19.2.2.1 (a) y (b) | PDF 365 (impr. 368) | (a) Ec = wc^1,5 · 0,043·√f'c (MPa), para wc entre 1440 y 2560 kg/m³ · **(b) para concreto de peso normal: Ec = 4700·√f'c (MPa)** (ec. 19.2.2.1.b) | **Confirma la expresión del enunciado** (Ec y f'c en MPa, hormigón de peso normal). **[NUEVO 13-12]** |

---

## 2. Diferencias entre normas

1. **El factor de suelo S en el espectro.** NCh433:2026 lo incluye en Sa (ec. 8) y en Qmín. NCh433 Of.96 mod.2009 no lo incluye en ninguno de los dos (ec. 8 y 6.3.7.1). Of.96 solo usa S en la Tabla 6.4, para Cmáx.
2. **La forma del espectro del D.S. 117.** No usa α, sino un espectro elástico Sae construido por tramos (Ta, Tb, Tc, Td, αAA, αVV, αDD, p), escalado con Z, en cm/s² y con g = 981 cm/s². Luego Sa = Sae·I/R*. Of.96 y 2026 usan α = [1 + 4,5(Tn/T0)^p]/[1 + (Tn/T0)³].
3. **El parámetro n cambia con la norma:**

   | Suelo | Of.96 | D.S. 117 |
   |---|---|---|
   | I | 1,00 | 0,85 |
   | II | 1,33 | 0,70 |
   | III | 1,80 | 0,80 |

   Además, p significa cosas distintas: en Of.96 y 2026 es el exponente de α; en el D.S. 117 es el exponente del tramo 2π·αVV/T^p.
4. **El suelo C (caso c) en 2026** tiene parámetros propios (S = 1,05; T0 = 0,40; T' = 0,45; n = 1,40; p = 1,6). En Of.96 y en el D.S. 117 el caso c es suelo III, igual que el caso d.
5. **Las categorías de ocupación.** Of.96 mod.2009 y 2026 usan las mismas categorías, I a IV, con los mismos valores de I (0,6; 1,0; 1,2; 1,2). Cambian las descripciones de cada categoría (Tabla 4.1 de la mod.2009 frente a la Tabla 3 de 2026).
6. **El nombre del sistema estructural.** Of.96 dice «Pórticos – Hormigón armado». 2026 dice «Marcos resistentes a momento – Hormigón armado – a) Marcos especiales de hormigón vaciado en sitio». R = 7 y R0 = 11 en ambas.
7. **El límite de deriva.** En Of.96 es 0,002h para todos los sistemas. En 2026 depende del sistema (Tabla 5): 0,0020h para marcos de HA y 0,0025h para marcos de acero. En la práctica, para HA el valor es el mismo.
8. **El desplazamiento espectral.** Of.96 no tiene. El D.S. 117 usa Sde = T²/(4π²)·Sae, sin Cd. 2026 usa Sde = Tn²/(4π²)·α·A0·Cd*, con Cd* de la Tabla 10 y sin S. En ambos casos Sde es elástico y se usa para δu, no para la deriva.
9. **δu.** El D.S. 117 usa δu = 1,3·Sde(Tag), sin I. 2026 usa δu = 1,3·I·Sde(Tag).
10. **Cmáx para R fuera de la tabla.** 2026 agrega la fórmula Cmáx = [2,5/(R + 0,8)]·S·A0/g y agrupa «6 o más». Of.96 solo tabula los valores de R 2, 3, 4, 5,5, 6 y 7. Para R = 7 ambas dan 0,35·S·A0/g.
11. **Los nombres del peso P.** Of.96 habla de «peso total del edificio sobre el nivel basal» y 2026 de «peso sísmico total». En el programa es lo mismo: P = Σmi·g según el enunciado.

---

## 3. Ambigüedades o dudas (para decidir como grupo)

**Decisiones tomadas (13-12-2026):**
- **A1 resuelta:** se usa **SRSS**, como pide el enunciado, que es lo que se ve en la teoría del curso, y además ABSSUM como referencia. En el informe se menciona que la norma exige CQC.
- **A3 resuelta:** se usa **solo el D.S. 117**, tal como está en el PDF. No se usa el D.S. 61.
- **A7 resuelta:** se sigue el enunciado. Para la respuesta modal y la deriva, el desplazamiento espectral se calcula con el factor R* de cada norma: Sd,n = Sa(Tn)·g·Tn²/(4π²), con el Sa reducido. El Sde elástico del D.S. 117 y de NCh433:2026 se muestra solo como información.


- **A1. SRSS contra CQC.** Las dos normas disponibles (Of.96 6.3.6.2 y 2026 6.3.5.2) exigen CQC y ninguna permite SRSS. El enunciado (1.3 d) pide SRSS y ABSSUM. Propuesta: implementar SRSS como pide el enunciado y, si hay tiempo, agregar CQC (ξ = 0,05). En cualquier caso, declarar en el informe que la norma exige CQC.
- **A2 RESUELTA (13-12):** el grupo agregó la mod.2009. Las filas 2.2, 5.2, 6.2, 8.2, 9.2 y 10.2 ya citan esa norma. ~~El D.S. 117 depende de una norma que no tenemos.~~ El Art. 1° del decreto remite supletoriamente a «NCh 433 Of.1996 mod.2009», y el PDF que tenemos es Of.96 sin la modificación 2009. Para el D.S. 117 no se pueden respaldar con su propia norma base: I, R, R0, R*, Qmín/Qmáx, la deriva ni la combinación modal. Opciones: (a) conseguir NCh433 Of.96 mod.2009 y agregarla a `01_normas/`; (b) usar Of.96 (1996) y declararlo como supuesto.
- **A3. El estado del D.S. 117.** El encabezado del PDF de leychile dice «Texto derogado: 13-DIC-2011; Decreto-61». Hay que confirmar con la profesora que el ramo quiere exactamente el D.S. 117 y no su reemplazo, el D.S. 61, que no está en `01_normas/`. Esto cambia el espectro completo.
- **A4 RESUELTA (13-12):** para NCh433 Of.96 se usan las categorías I–IV, como indica el enunciado, con la Tabla 6.1 de la mod.2009. ~~Equivalencia A–D ↔ I–IV.~~ Texto anterior: Ningún PDF la declara de forma explícita. Sin embargo, la Tabla 4.1 de la mod.2009 (PDF 19–20) repite casi literalmente las descripciones de Of.96: «salas destinadas a asambleas para 100 o más personas» aparece en B (Of.96) y en III (mod.2009); hospitales y cuarteles de bomberos aparecen en A y en IV. Eso respalda la propuesta. Propuesta para que el grupo la apruebe: I↔D, II↔C, III↔B, IV↔A, por la similitud de las descripciones (4.3.1 de Of.96 frente a la Tabla 3 de 2026) y porque los valores de I coinciden. Hay que declararla como supuesto.
- **A5. La fila de marcos de HA en NCh433:2026.** En la Tabla 5 hay cuatro filas de marcos de hormigón armado. Tres dan R = 7 y R0 = 11: a) vaciados en sitio; b) vaciados en sitio con prefabricados no estructurales; c) prefabricados con uniones dúctiles. La fila d), prefabricados con uniones secas, da R = 5 y R0 = 6. El edificio del enunciado es de hormigón armado común, vaciado en sitio, así que se usa la fila a): R = 7, R0 = 11 y Dcm = 0,002·h. Solo hay que nombrar la fila en el informe.
- **A6. El primer tramo del espectro del D.S. 117 (aclarado el 13-12).** La recta **no parte de Sae = 0**: parte de Sae = A0 en T = Ta y sube hasta Sae = αAA en T = Tb. En la tabla, Ta = 0 para los suelos I, II y III, así que el espectro vale A0 (en cm/s², A0·981) en T = 0. Fórmula usada: Sae(T) = A0 + (αAA − A0)·(T − Ta)/(Tb − Ta), para Ta ≤ T ≤ Tb. Que sea recta es lectura de la figura: la norma no da una ecuación para ese tramo. Los tramos 2 a 4 están rotulados en la figura y son continuos con la tabla.
- **A7. Qué «desplazamiento espectral» usar en z = Γ·Sd.** El enunciado dice que Sd se evalúe «con el factor de reducción R* de cada norma». Pero Sde, tanto en el D.S. 117 como en 2026, es **elástico**: no lleva R* y se usa para δu. La deriva en Of.96 y 2026 se controla con el espectro **reducido** (5.9.1 y la definición de Dcm). Propuesta: para la respuesta modal y la deriva usar Sd,n = Sa(Tn)·g·Tn²/(4π²) con el Sa reducido de cada norma, y mostrar Sde (elástico) por separado, solo como información y para δu. Hay que confirmarlo con la profesora.
- **A8. Tag en el D.S. 117 y en 2026.** δu usa el período agrietado. El D.S. 117 permite tomar Tag ≈ 1,5·T con secciones brutas. 2026 remite a NCh430 (C5.9.5). Esto solo importa si el programa calcula δu, que no es un resultado exigido.
- **A9 RESUELTA (13-12):** Ec = 4700√f'c (MPa, hormigón de peso normal) está en el ACI 318S-08, 8.5.1 (vía D.S. 60), y en el ACI 318-19, 19.2.2.1(b) (vía NCh430:2026). Solo NCh430:2008 remite al ACI 318-05, que no está en los PDF; en el informe basta con citar las otras dos. ~~La expresión no aparece en ninguno de los PDF de hormigón~~: NCh430:2008 y el D.S. 60 remiten al 8.5 del ACI 318 y NCh430:2026 al 19.2.2.1 del ACI 318-19. Para citarla en el informe, como exige el enunciado, hay que agregar el extracto del ACI 318 correspondiente a `01_normas/`. Mientras tanto queda «no verificada».
- **A10. Tope de R*.** No hay ninguno en Of.96 (6.3.5.3), en la mod.2009 (6.3.5.3) ni en 2026 (6.3.4.3). Si alguien del grupo recuerda un tope, hay que encontrarlo en un PDF antes de usarlo.
- **A11. El nombre del archivo.** El LEEME del grupo y las instrucciones del proyecto llaman este documento `10_parametros_normativos.md`. En este chat se pidió `parametros_normativos.md`, y así quedó guardado. Hay que decidir si se renombra.

---

## 4. Registro de la revisión (fila por fila contra el PDF)

Método de la revisión:
- **PDF con texto** (NCh433:2026, NCh170, NCh430): cada número de la tabla se volvió a buscar en el texto extraído de la página citada, con un script.
- **PDF escaneados o en imagen** (Of.96, tablas y fórmulas del D.S. 117 y del D.S. 60): se volvió a mirar la imagen de la página citada.

El resultado de cada fila está en la tabla de abajo.

| Filas | Forma de verificación | Resultado |
|---|---|---|
| 1.3, 2.3, 3.3, 3.4, 4.3, 5.3, 6.3, 7.3, 8.3, 9.3, 10.3 (NCh433:2026) | Script: cada número y fórmula buscado en el texto de la página citada; números de página impresa comprobados al pie | Todo coincide. Sin cambios. |
| 1.1, 2.1, 3.1, 4.1, 5.1, 6.1, 8.1, 9.1, 10.1 (Of.96) | Imagen de las páginas PDF 15, 27, 28, 30, 34, 35, 36, 37, 38 y 39 | Todo coincide. Sin cambios. |
| 1.2, 2.2, 3.2, 4.2, 5.2, 6.2, 7.2, 8.2, 9.2, 10.2 (D.S. 117) | Imágenes de las tablas del Art. 14 ampliadas ×2 (PDF 9), ec. 9 (PDF 7), figura (PDF 8), Art. 9 (PDF 6) y tabla del Art. 7 (PDF 5) | Todo coincide. Sin cambios. |
| 11.1, 11.2, 12.1, 12.2, 12.3 (hormigón) | Script de texto (NCh170, NCh430) e imagen recortada (D.S. 60, 5.1.2 y 8.7.1) | Todo coincide. Sin cambios. |

**Resultado: la revisión no corrigió ningún valor numérico ni ninguna fórmula.** Por eso ninguna fila lleva la marca [CORREGIDO EN REVISIÓN].

Hubo una sola corrección, de forma y no de contenido, hecha antes de la revisión: tres referencias cruzadas de la tabla apuntaban a la ambigüedad equivocada (A3→A4, A4→A5, A5→A6).

**Actualización del 13-12-2026 (nuevos PDF):** las filas 2.2, 5.2, 6.2, 8.2, 9.2, 10.2 y 12.1 a 12.5 se completaron con los PDF agregados. Cada valor nuevo se verificó con la imagen de la página citada:
- mod.2009: PDF 35, 41, 42 y 43;
- ACI 318S-08: PDF 115;
- ACI 318-19: PDF 365.

Ningún valor anterior cambió: lo que antes decía «NO ENCONTRADO» ahora tiene cita.

**Riesgos detectados durante la extracción** (útiles para la bitácora de IA como «errores que habría cometido una lectura automática»):

1. **El OCR de la Tabla 5.1 de Of.96 salió desordenado.** Leía «Pórticos Hormigón armado 7 11» mezclado con otras filas, así que el valor se tomó de la imagen y no del texto OCR.
2. **El texto extraído de la Tabla 5 de 2026 desalinea la columna Dcm.** Hace parecer que 0,0020h corresponde solo a la fila c). La imagen muestra que es una celda combinada para todas las filas a) a d) de HA.
3. **Las tablas, fórmulas y figuras del D.S. 117 son imágenes.** Una lectura solo de texto no las ve y habría «rellenado» el espectro con la forma α de Of.96, que no corresponde.
4. **La relación Ec = 4700√f'c no está en NCh430 ni en el D.S. 60:** las dos remiten al ACI. Hay que citarla desde el ACI 318S-08 (8.5.1) o el ACI 318-19 (19.2.2.1b), no «desde NCh430».
5. **El ACI 08 es un PDF escaneado sin capa de texto.** Una búsqueda de texto no encuentra el 8.5.1; hubo que ubicarlo por OCR (página 115).

---

## 5. Revisión del 27-12-2026 (PDF → documento → programa)

- **Paso 1, PDF contra este documento:** se miró la imagen de cada página citada:
  - las dos ediciones de NCh433 Of.96;
  - las tablas, la ecuación y la figura del D.S. 117;
  - NCh433:2026;
  - NCh170;
  - NCh430:2008 y NCh430:2026;
  - el D.S. 60;
  - el ACI 318S-08 y el ACI 318-19.

  No se encontró ninguna diferencia de valor ni de fórmula.
- **Paso 2, este documento contra `02_programa/programa.html`:** se revisaron los bloques `NORMA`, `DATOS_NORMA` y `VERIF_NORMA` y las fórmulas de espectro, R*, Sd, corte mínimo y máximo, y deriva. No se encontró ninguna diferencia de valor ni de fórmula.
- **Cambios aprobados por el grupo (solo citas; ningún número cambia):**
  - **O1.** NCh433 Of.96 se cita siempre en su versión modificada en 2009. Se cambiaron las páginas, cláusulas y números de ecuación de las filas 1.1, 2.1, 3.1, 4.1, 5.1, 6.1, 7.1, 8.1, 9.1 y 10.1 (por ejemplo, ec. 6-10 → ec. 10). Los valores son los mismos en ambas ediciones.
  - **Grados H eliminados.** Se trabaja solo con la denominación G de NCh170:2016 (fila 11.1), que es la vigente. Se quitó la fila 11.2, con la tabla de grados H del D.S. 60 (5.1.2), que el programa no usaba. Las menciones a la fila 11.2 en la sección 4 son historial.
  - **O2.** g es una constante de unidades y no se cita como valor normativo. Se quitó del programa la fila de trazabilidad que lo atribuía al Art. 13 del D.S. 117. La fila 1.2 conserva solo la instrucción propia del D.S. 117 para construir su espectro en cm/s².
- **Pendiente para más adelante, para revisarlo el grupo:**
  - **A7:** si para el D.S. 117 y NCh433:2026 se usa el desplazamiento reducido por R* (como hace hoy el programa) o el Sde elástico. Hay que confirmarlo con la profesora.
  - **A3:** confirmar que se usa el D.S. 117 aunque el PDF diga que fue derogado por el D.S. 61.
  - **A6:** declarar en el informe que el primer tramo del espectro del D.S. 117 es una recta de A0 a αAA, leída de la figura.
  - Unir la rama `normas` con `main` cuando el grupo la apruebe, y actualizar `claude/parametros_normativos.md` y `claude/programa.html` en el proyecto de Claude.
