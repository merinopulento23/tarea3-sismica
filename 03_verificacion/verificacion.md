# Verificación independiente del programa – Tarea 3 Ingeniería Sísmica (parte 2)

Fecha: 13-12-2026. Actualizado el 13-12-2026 con la comparación contra el programa (sección C) y el 27-12-2026 con el método de deriva decidido por el grupo (sección C.6).

**Independencia.** Esta verificación se hizo sin leer `programa.html`. Las fuentes fueron tres:

- el enunciado (`Tarea_3_Enunciado.pdf`);
- `parametros_normativos.md`, versión del 13-12;
- un script propio de Python/numpy, `verif.py`, que está en el anexo 2.

Todo valor normativo usado aquí cita la fila de `parametros_normativos.md` de donde sale.

**Convenciones adoptadas.** Son las decisiones del grupo registradas en `parametros_normativos.md`:

| Tema | Convención usada | Respaldo |
|---|---|---|
| Unidades | kN, m, t (1 t = 1 kN·s²/m); desplazamientos en cm | Enunciado 1.1 |
| g | 9,81 m/s² (D.S. 117: 981 cm/s², que es lo mismo) | Fila 1.2 |
| Peso sísmico | P = Σmi·g | Enunciado 1.1 y diferencia 11 |
| Desplazamiento espectral para la respuesta modal y la deriva | Sd,n = Sa(Tn)·g·Tn²/(4π²), con el Sa **reducido** por R* de cada norma | Decisión A7 |
| Sde elástico (D.S. 117 y 2026) | Solo informativo | Filas 7.2 y 7.3 |
| Combinación | SRSS; ABSSUM solo para Q0 y el desplazamiento del techo | Decisión A1; enunciado 1.3 d |
| Φ | Normalizada por masa (ΦᵀMΦ = I), con el **signo positivo en el techo** | Enunciado 1.3 b |
| Deriva | Δi = \|ui − ui−1\|, con los u ya combinados por SRSS | Decisión del grupo del 27-12-2026 (sección C.6) |
| Corte | SRSS de los cortes modales (no la suma de F SRSS) | Enunciado 1.3 d |
| Escalamiento | Si Q0 < Qmín, se escalan desplazamientos, derivas y fuerzas por Qmín/Q0 (obligatorio). Si Q0 > Qmáx, se informa Qmáx/Q0, aplicable solo a las fuerzas (optativo) | Filas 8.1, 8.2 y 8.3 |
| Datos sísmicos comunes | Zona 3 (A0 = 0,40 g), categoría II (I = 1,0), R = 7, R0 = 11, β = 1,0 | Filas 1.x, 2.x y 5.x |

---

## A. Caso analítico de 2 pisos

### A.1 Deducción a mano de ω1 y ω2

**Hipótesis.** Hay dos pisos con igual a, h y n, así que k1 = k2 = k. Las masas son iguales: m1 = m2 = m. El modelo es un edificio de corte: diafragma rígido y columnas biempotradas.

**Matrices.** Con u = [u1, u2]ᵀ (piso 1 abajo):

- Corte del entrepiso 1: k1·u1.
- Corte del entrepiso 2: k2·(u2 − u1).
- Equilibrio del piso 1: m·ü1 + k1·u1 − k2·(u2 − u1) = 0, es decir, m·ü1 + (k1 + k2)·u1 − k2·u2 = 0.
- Equilibrio del piso 2: m·ü2 + k2·(u2 − u1) = 0.

Por lo tanto:

```
M = m·[1 0; 0 1]        K = [k1+k2  −k2; −k2  k2] = k·[2 −1; −1 1]
```

**Problema de valores propios.** (K − ω²M)·φ = 0 tiene solución no trivial solo si det(K − ω²M) = 0:

```
det [2k − ω²m    −k     ]
    [  −k      k − ω²m  ] = 0
⇒ (2k − ω²m)(k − ω²m) − k² = 0
```

Se define λ = ω²m/k y se divide por k²:

```
(2 − λ)(1 − λ) − 1 = 0  ⇒  λ² − 3λ + 1 = 0  ⇒  λ = (3 ∓ √5)/2
λ1 = 0,381966      λ2 = 2,618034
```

Como ω = √λ·√(k/m):

```
ω1 = √0,381966·√(k/m) = 0,618034·√(k/m)
ω2 = √2,618034·√(k/m) = 1,618034·√(k/m)
```

Además √λ1 = (√5 − 1)/2 y √λ2 = (√5 + 1)/2, porque ((√5 ∓ 1)/2)² = (6 ∓ 2√5)/4 = (3 ∓ √5)/2. Son el inverso de la razón áurea y la razón áurea. ∎

**Formas modales.** De la segunda fila: −k·φ1 + (k − ω²m)·φ2 = 0, así que φ1/φ2 = 1 − λ.

- Modo 1: φ1/φ2 = 1 − 0,381966 = 0,618034, es decir, **φ1 = [0,618; 1]**. Ambos pisos se mueven en el mismo sentido.
- Modo 2: φ1/φ2 = 1 − 2,618034 = −1,618034, es decir, **φ2 = [−1,618; 1]**. Los pisos se mueven en sentidos opuestos (un nodo).

Se comprueba la ortogonalidad: φ1ᵀMφ2 = m·(0,618·(−1,618) + 1·1) = m·(−1 + 1) = 0, porque 0,618·1,618 = 1.

**Normalización por masa** (φᵀMφ = 1):

- Modo 1: φ1ᵀMφ1 = m·(0,618² + 1) = 1,381966·m. Por lo tanto φ1 = [0,618; 1]/√(1,381966·m).
- Modo 2: φ2ᵀMφ2 = m·(1,618² + 1) = 3,618034·m. Por lo tanto φ2 = [−1,618; 1]/√(3,618034·m).

**Factores de participación y masas efectivas generales** (Γ = φᵀM·1; M* = Γ²):

- Γ1 = m·(0,618 + 1)/√(1,381966·m) = 1,376382·√m. Entonces M*1 = 1,894427·m, que es el **94,72 %** de 2m.
- Γ2 = m·(−1,618 + 1)/√(3,618034·m) = −0,324920·√m. Entonces M*2 = 0,105573·m, que es el **5,28 %**.
- Σ M* = 2,000000·m = Σmi. ✓

### A.2 Caso numérico concreto

**Datos propuestos.** Hay que ingresarlos tal cual en el programa:

| N | G | a | h1 = h2 | n1 = n2 | m1 = m2 | β | Zona | Categoría | Suelo |
|---|---|---|---|---|---|---|---|---|---|
| 2 | G25 | 40 cm | 3,50 m | 3 | 60 t | 1,0 | 3 | II | **caso c** (el anexo 1 trae también a, b y d) |

Se eligió el caso c porque es el único en que **las tres normas usan suelos y espectros distintos**: III para Of.96 y para el D.S. 117, C para 2026. Además, en este caso Q0 > Qmáx, lo que pone a prueba ese mensaje del programa.

**Propiedades:**

- f'c = 25 MPa (NCh170, Tabla 1, fila 11.1).
- Ec = 4700·√25 = 23 500 MPa = 23,5·10⁶ kPa (fila 12.5).
- a = 0,40 m, así que I = 1,0·0,40⁴/12 = 2,13333·10⁻³ m⁴.
- Rigidez de una columna: 12·Ec·I/h³ = 12·23,5·10⁶·2,13333·10⁻³/3,5³ = 601 600/42,875 = 14 031,49 kN/m.
- **k = 3·14 031,49 = 42 094,46 kN/m** en cada piso.
- K = [84 188,92  −42 094,46; −42 094,46  42 094,46] kN/m.
- M = diag(60; 60) t.
- Masa total = 120 t; **P = 120·9,81 = 1177,20 kN**.

**Frecuencias y períodos.** √(k/m) = √(42 094,46/60) = √701,574 = 26,4872 rad/s.

| Modo | ω = c·√(k/m) [rad/s] | ω² [1/s²] | f = ω/2π [Hz] | T = 2π/ω [s] |
|---|---|---|---|---|
| 1 | 0,618034·26,4872 = **16,3700** | 267,978 | 2,6054 | **0,38382** |
| 2 | 1,618034·26,4872 = **42,8573** | 1836,745 | 6,8209 | **0,14661** |

**Matriz modal normalizada.** Modo 1: dividir por √(1,381966·60) = 9,10593. Modo 2: dividir por √(3,618034·60) = 14,7337.

```
Φ = [ 0,067872   −0,109819 ]   (piso 1)
    [ 0,109819    0,067872 ]   (piso 2)      [1/√t]
```

Como la matriz es simétrica en valor absoluto, un error que intercambie filas y columnas no se detectaría con este caso.

**Participación y masa efectiva:**

| Modo | Γ = φᵀM·1 [√t] | M* = Γ² [t] | % | % acumulado |
|---|---|---|---|---|
| 1 | 60·(0,067872 + 0,109819) = **10,6614** | **113,666** | 94,72 | 94,72 |
| 2 | 60·(−0,109819 + 0,067872) = **−2,5168** | **6,334** | 5,28 | 100,00 |

T* = T1 = 0,38382 s, porque el modo 1 tiene la mayor M*.

**Comprobaciones internas** (a mano; el script las confirma a precisión de máquina):

- **ΣM*n = 113,666 + 6,334 = 120,000 t = Σmi.** ✓
- **ΦᵀMΦ = I:**
  - φ1ᵀMφ1 = 60·(0,067872² + 0,109819²) = 60·(0,0046066 + 0,0120602) = 1,0000.
  - φ1ᵀMφ2 = 60·(0,067872·(−0,109819) + 0,109819·0,067872) = 0.
  - El script da un error máximo de 4·10⁻¹⁶. ✓
- **ΦᵀKΦ = Ω = diag(ω²):**
  - φ1ᵀKφ1 = 84 188,92·0,067872² − 2·42 094,46·0,067872·0,109819 + 42 094,46·0,109819² = 387,83 − 627,52 + 507,67 = 267,98 = ω1².
  - El término fuera de la diagonal da 0. El script da diag(267,978; 1836,745), con un error máximo de 7·10⁻¹³ kN/m. ✓

### A.3 Espectros, desplazamientos y cortes por norma (caso c, zona 3, cat. II), con cada reemplazo

**Fórmulas comunes:**

- Sd = Sa·g·T²/(4π²).
- Desplazamiento modal: un = φn·Γn·Sd,n.
- Fuerza modal: Fn = M·φn·Γn·Sa,n·g.
- Corte basal modal: Vb,n = M*n·Sa,n·g.
- Valores auxiliares: T1²/(4π²) = 0,147317/39,4784 = 3,73160·10⁻³ s²; T2²/(4π²) = 0,021494/39,4784 = 5,44457·10⁻⁴ s².

#### A.3.1 NCh433 Of.96, suelo III

Parámetros: S = 1,20; T0 = 0,75 s; p = 1,0 (fila 3.1). A0 = 0,40 g (fila 1.1). I = 1,0 (fila 2.1). R0 = 11 (fila 5.1).

- **R*** (ec. 6-10, fila 6.1) = 1 + 0,38382/(0,10·0,75 + 0,38382/11) = 1 + 0,38382/(0,075 + 0,034893) = 1 + 0,38382/0,109893 = **4,4927**.
- **α** (ec. 6-9, fila 4.1):
  - Modo 1: Tn/T0 = 0,51176, así que α1 = (1 + 4,5·0,51176)/(1 + 0,51176³) = 3,30293/1,134031 = **2,91256**.
  - Modo 2: Tn/T0 = 0,19548, así que α2 = 1,87966/1,007470 = **1,86571**.
- **Sa** = I·A0·α/R* (ec. 6-8; **sin S**):
  - Sa1 = 1,0·0,40·2,91256/4,4927 = **0,25932 g**, que equivale a 2,54388 m/s².
  - Sa2 = 0,40·1,86571/4,4927 = **0,16611 g**, que equivale a 1,62954 m/s².
- **Sd:**
  - Sd1 = 2,54388·3,73160·10⁻³ = 9,4929·10⁻³ m = **0,9493 cm**.
  - Sd2 = 1,62954·5,44457·10⁻⁴ = **0,0887 cm**.
- **Coordenadas modales z = Γ·Sd:** z1 = 10,6614·0,9493 = 10,1208 cm; z2 = −2,5168·0,08872 = −0,2233 cm.
- **u modal = φ·z** [cm]:
  - Modo 1: [0,68691; 1,11145].
  - Modo 2: [0,02452; −0,01516].
- **u SRSS:**
  - u1 = √(0,68691² + 0,02452²) = **0,6873 cm**.
  - u2 = √(1,11145² + 0,01516²) = **1,1116 cm**.
- **Deriva** (diferencia de los u SRSS):
  - Δ1 = **0,6873 cm**, es decir, Δ/h = 0,6873/350 = **0,001964**.
  - Δ2 = |1,11155 − 0,68735| = **0,4242 cm**, es decir, Δ/h = **0,001212**.
- **Fuerzas modales** [kN]:
  - Modo 1: 60·0,067872·10,6614·2,54388 = 110,45 y 60·0,109819·10,6614·2,54388 = 178,71.
  - Modo 2: 60·(−0,109819)·(−2,5168)·1,62954 = 27,02 y 60·0,067872·(−2,5168)·1,62954 = −16,70.
  - **F SRSS = [113,70; 179,48] kN.**
- **Corte modal:**
  - Base del modo 1: 289,15 kN (= M*1·Sa1·g = 113,666·2,54388 ✓). Base del modo 2: 10,32 kN.
  - **V2 = √(178,71² + 16,70²) = 179,48 kN.**
  - **Q0 = V1 = √(289,15² + 10,32²) = 289,34 kN.**
  - **Q0/P = 289,34/1177,20 = 0,2458.**
- **M0:**
  - Modo 1: 110,45·3,5 + 178,71·7,0 = 1637,50 kN·m. Modo 2: 27,02·3,5 − 16,70·7,0 = −22,33 kN·m.
  - **M0 = 1637,65 kN·m.**
- **ABSSUM:** Q0,abs = 289,15 + 10,32 = **299,47 kN**; u techo,abs = 1,11145 + 0,01516 = **1,1266 cm**.
- **Qmín** = I·A0·P/(6g) = 1,0·0,40·1177,20/6 = **78,48 kN** (6.3.7.1, fila 8.1). Q0 > Qmín, así que **no se escala**.
- **Qmáx** = I·0,35·S·A0·P = 1,0·0,35·1,20·0,40·1177,20 = **197,77 kN** (6.3.7.2, fila 8.1). Q0 > Qmáx, así que **se pueden reducir las fuerzas** por 197,77/289,34 = **0,6835**. No se reducen los desplazamientos.
- **Deriva:** Δ/h máx = 0,001964 ≤ 0,002 (5.9.2, fila 9.1), así que **CUMPLE**, con poco margen: 98 % del límite.

#### A.3.2 D.S. N°117, suelo III

Parámetros:

- Tabla 2 (fila 3.2): Ta = 0; Tb = 0,37 s; Tc = 0,68 s; Td = 1,75 s; αAA = 1142·Z; αVV = 144·Z; αDD = 50·Z; p = 0,6.
- Z = 1,00 (fila 1.2). T0 = 0,75 s; S = 1,20 (tabla 1, fila 3.2).

Cálculo:

- **R*** (mod.2009, ec. 10, fila 6.2): con T0 = 0,75 da lo mismo que Of.96: **4,4927**.
- **Sae** (figura del Art. 13 y A6):
  - Modo 1: T1 = 0,38382 está en [Tb, Tc] = [0,37; 0,68], en la meseta, así que **Sae1 = 1142 cm/s²**.
  - Modo 2: T2 = 0,14661 está en [Ta, Tb], en la recta que parte en A0, así que Sae2 = 392,4 + (1142 − 392,4)·(0,14661 − 0)/(0,37 − 0) = 392,4 + 749,6·0,39624 = **689,42 cm/s²**. Aquí A0 = 0,40·981 = 392,4 cm/s².
- **Sa** = Sae/(R*/I) (ec. 9, fila 4.2):
  - Sa1 = 1142/4,4927 = 254,19 cm/s², es decir, **0,25911 g**.
  - Sa2 = 689,42/4,4927 = 153,45 cm/s², es decir, **0,15643 g**.
- **Sd (reducido):**
  - Sd1 = 254,19·3,73160·10⁻³ = **0,9486 cm**.
  - Sd2 = 153,45·5,44457·10⁻⁴ = **0,0835 cm**.
- **Sde elástico** (Art. 9, fila 7.2; solo informativo):
  - Sde1 = 1142·3,73160·10⁻³ = **4,2616 cm**.
  - Sde2 = 689,42·5,44457·10⁻⁴ = **0,3753 cm**.
- **Coordenadas modales:** z1 = 10,6614·0,94855 = 10,1129 cm; z2 = −2,5168·0,083546 = −0,2103 cm.
- **u modal** [cm]:
  - Modo 1: [0,68638; 1,11058].
  - Modo 2: [0,02309; −0,01427].
- **u SRSS = [0,6868; 1,1107] cm.**
- **Deriva = [0,6868; 0,4239] cm**, con Δ/h = [0,001962; 0,001211].
- **Fuerzas:**
  - Modo 1: [110,36; 178,57]. Modo 2: [25,45; −15,73].
  - F SRSS = [113,26; 179,26] kN.
  - Corte modal en la base: 288,93 y 9,72 kN.
  - **Q0 = 289,09 kN.** Q0/P = 0,2456. V2 = 179,26 kN.
- **M0 = 1636,36 kN·m.**
- **ABSSUM:** Q0,abs = 298,65 kN; u techo,abs = 1,1249 cm.
- **Qmín** = I·A0·P/(6g) = **78,48 kN** (mod.2009, 6.3.7.1, fila 8.2; sin S). **Qmáx** = 0,35·1,20·0,40·1177,20 = **197,77 kN**. Q0 > Qmáx, así que el factor optativo para las fuerzas es **0,6841**.
- **Deriva:** 0,001962 ≤ 0,002, así que **CUMPLE**.

Para estos períodos, Of.96 y el D.S. 117 dan casi lo mismo en el suelo III. Es una coincidencia numérica: el D.S. 117 usa un espectro de otra forma.

#### A.3.3 NCh433:2026, suelo C

Parámetros: S = 1,05; T0 = 0,40 s; p = 1,6 (Tabla 8, fila 3.3).

- **R*** (ec. 10, fila 6.3) = 1 + 0,38382/(0,040 + 0,034893) = 1 + 0,38382/0,074893 = **6,1249**.
- **α** (ec. 9):
  - Modo 1: Tn/T0 = 0,95956; 0,95956^1,6 = 0,93608; 0,95956³ = 0,88352. Entonces α1 = (1 + 4,5·0,93608)/(1 + 0,88352) = 5,21236/1,88352 = **2,76736**.
  - Modo 2: Tn/T0 = 0,36653; 0,36653^1,6 = 0,20072; 0,36653³ = 0,04924. Entonces α2 = 1,90324/1,04924 = **1,81385**.
- **Sa** = I·S·A0·α/R* (ec. 8; **con S**):
  - Sa1 = 1,0·1,05·0,40·2,76736/6,1249 = **0,18976 g**.
  - Sa2 = 0,42·1,81385/6,1249 = **0,12438 g**.
- **Sd:**
  - Sd1 = 0,18976·9,81·3,73160·10⁻³ = **0,6947 cm**.
  - Sd2 = 0,12438·9,81·5,44457·10⁻⁴ = **0,0664 cm**.
- **Sde elástico** (ec. 11, fila 7.3; sin S, I ni R*), con Cd* = 1,0 para el suelo C porque ambos Tn ≤ 0,65 s (Tabla 10, fila 3.4):
  - Sde1 = 3,73160·10⁻³·2,76736·392,4·1,0 = **4,0523 cm**.
  - Sde2 = 5,44457·10⁻⁴·1,81385·392,4 = **0,3875 cm**.
- **u SRSS = [0,5030; 0,8134] cm.**
- **Deriva = [0,5030; 0,3104] cm**, con Δ/h = [0,001437; 0,000887].
- **Fuerzas:** F SRSS = [83,32; 131,37] kN.
  - Corte modal en la base: 211,60 y 7,73 kN.
  - **Q0 = 211,74 kN.** Q0/P = 0,1799. V2 = 131,37 kN.
- **M0 = 1198,42 kN·m.**
- **ABSSUM:** Q0,abs = 219,33 kN; u techo,abs = 0,8247 cm.
- **Qmín** = I·S·A0·P/(6g) = 1,0·1,05·0,40·1177,20/6 = **82,40 kN** (6.3.6.1, fila 8.3; **con S**).
- **Qmáx** = 0,35·1,05·0,40·1177,20 = **173,05 kN**. Q0 > Qmáx, así que el factor optativo es **0,8173**.
- **Deriva:** Dcm/h = 0,001437 ≤ 0,0020 (fila 9.3), así que **CUMPLE**.

#### A.3.4 Resumen del caso A (caso c)

| Resultado | Of.96 | D.S. 117 | 2026 |
|---|---|---|---|
| R* | 4,4927 | 4,4927 | 6,1249 |
| Forma espectral, modos 1 y 2 | α = 2,91256; 1,86571 | Sae = 1142; 689,42 cm/s² | α = 2,76736; 1,81385 |
| Sa1; Sa2 [g] | 0,25932; 0,16611 | 0,25911; 0,15643 | 0,18976; 0,12438 |
| Sd1; Sd2 [cm] | 0,9493; 0,0887 | 0,9486; 0,0835 | 0,6947; 0,0664 |
| Sde1; Sde2 elástico [cm] | — | 4,2616; 0,3753 | 4,0523; 0,3875 |
| u1; u2 [cm] | 0,6873; 1,1116 | 0,6868; 1,1107 | 0,5030; 0,8134 |
| Δ1; Δ2 [cm] | 0,6873; 0,4242 | 0,6868; 0,4239 | 0,5030; 0,3104 |
| Δ/h máx | 0,001964 (piso 1) | 0,001962 (piso 1) | 0,001437 (piso 1) |
| F1; F2 [kN] | 113,70; 179,48 | 113,26; 179,26 | 83,32; 131,37 |
| V1; V2 [kN] | 289,34; 179,48 | 289,09; 179,26 | 211,74; 131,37 |
| Q0 [kN]; Q0/P | 289,34; 0,2458 | 289,09; 0,2456 | 211,74; 0,1799 |
| M0 [kN·m] | 1637,65 | 1636,36 | 1198,42 |
| Q0 ABSSUM [kN]; u techo ABSSUM [cm] | 299,47; 1,1266 | 298,65; 1,1249 | 219,33; 0,8247 |
| Qmín; Qmáx [kN] | 78,48; 197,77 | 78,48; 197,77 | 82,40; 173,05 |
| Factor Qmín (obligatorio) | 1,000 | 1,000 | 1,000 |
| Factor Qmáx (optativo, solo fuerzas) | 0,6835 | 0,6841 | 0,8173 |
| Deriva | Cumple | Cumple | Cumple |

---

## B. Casos límite

Datos base: G25, a = 40 cm, β = 1, zona 3, cat. II, suelo **caso c**. Los resultados de los otros suelos están en el anexo 1.

| Caso | N | hi [m] | ni | mi [t] | Qué se prueba |
|---|---|---|---|---|---|
| B1 | 1 | 3,5 | 3 | 60 | Debe coincidir con un sistema de 1 GDL |
| B2 | 10 | 3,5 × 10 | 3 × 10 | 60 × 10 | N máximo, solución analítica conocida y escalamiento por Qmín |
| B3a | 3 | 3,5 × 3 | 3, 3, 3 | 60 × 3 | Referencia para B3b y B3c |
| B3b | 3 | 3,5 × 3 | **6**, 3, 3 | 60 × 3 | Distinto número de columnas por piso |
| B3c | 3 | 3,5 × 3 | **6, 6, 6** | 60 × 3 | Duplicar todas las columnas |
| B4 | 3 | **5,0**; 3,5; 3,5 | 3 × 3 | 60 × 3 | Piso de altura distinta (piso blando) |

### B1. N = 1

**Qué se espera.** El sistema debe coincidir con un oscilador de 1 GDL:

- ω = √(k/m).
- φ = 1/√m, Γ = √m y M* = m (100 %).
- Γ·φ = 1, así que u = Sd.
- Q0 = m·Sa·g = k·u.
- SRSS = ABSSUM, porque hay un solo modo.
- La única deriva es igual a u1.

**Valores calculados a mano:**

- k = 42 094,46 kN/m.
- ω = √(42 094,46/60) = **26,4872 rad/s**; T = **0,23722 s**.
- φ = 1/√60 = 0,129099; Γ = √60 = 7,74597; M* = 60 t.

Of.96, suelo III:

- R* = 1 + 0,23722/(0,075 + 0,021565) = **3,4565**.
- α = (1 + 4,5·0,31629)/(1 + 0,31629³) = 2,42332/1,031642 = 2,34899.
- Sa = 0,40·2,34899/3,4565 = **0,27183 g**.
- **Q0 = 60·0,27183·9,81 = 160,00 kN.**
- u = Sa·g/ω² = 2,66665/701,574 = **0,3801 cm**.
- Q0 = k·u = 42 094,46·0,003801 = 160,0 ✓.

| Norma | R* | Sa [g] | u = Sd [cm] | Q0 [kN] | Q0/P | M0 [kN·m] | Qmín | Qmáx | Δ/h |
|---|---|---|---|---|---|---|---|---|---|
| Of.96 | 3,4565 | 0,27183 | 0,3801 | 160,00 | 0,2718 | 560,0 | 39,24 | 98,88 | 0,00109, cumple |
| D.S. 117 | 3,4565 | 0,25745 | 0,3600 | 151,54 | 0,2575 | 530,4 | 39,24 | 98,88 | 0,00103, cumple |
| 2026 | 4,8531 | 0,21128 | 0,2954 | 124,36 | 0,2113 | 435,3 | 41,20 | 86,52 | 0,00084, cumple |

Q0/P es igual a Sa en g, como corresponde a 1 GDL. En el D.S. 117 (suelo III), T = 0,237 s no cae en la meseta [0,37; 0,68] s, sino en la recta inicial (T < Tb = 0,37 s). Entonces Sae = 392,4 + 749,6·0,23722/0,37 = 873,0 cm/s², y Sa = 873,0/3,4565/981 = 0,25745 ✓. Esto pone a prueba el primer tramo del espectro.

### B2. N = 10 (uniforme)

**Qué se espera:**

1. Para un edificio de corte uniforme existe una solución exacta: ωj = 2√(k/m)·sin[(2j − 1)π/(2(2N + 1))]. El programa debe reproducirla a precisión de máquina.
2. El modo 1 no llega al 90 %: es 84,8 %. Hacen falta 2 modos (93,9 %). Si el programa permite truncar modos, con 1 modo debe aparecer la advertencia.
3. Los Γj alternan de signo (con la convención de techo positivo).
4. El corte y la deriva crecen hacia la base: con k uniforme, la deriva máxima está en el piso 1.
5. T1 es largo (1,59 s), así que Sa es bajo y **Q0 < Qmín en Of.96 y en 2026**. Esto debe activar el escalamiento obligatorio de desplazamientos y fuerzas. En el D.S. 117 no se activa, porque su espectro decae más lento.

**Comparación con la solución exacta** (√(k/m) = 26,4872):

| j | ω exacta [rad/s] | ω del script | T [s] | M* [t] | % acumulado |
|---|---|---|---|---|---|
| 1 | 3,95879 | 3,95879 | 1,58715 | 508,755 | 84,79 |
| 2 | 11,78793 | 11,78793 | 0,53302 | 54,845 | 93,93 |
| 3 | 19,35376 | 19,35376 | 0,32465 | 18,549 | 97,02 |
| 4 | 26,48725 | 26,48725 | 0,23722 | 8,571 | 98,45 |
| 5 | 33,02906 | 33,02906 | 0,19023 | 4,493 | 99,20 |
| 6 | 38,83305 | 38,83305 | 0,16180 | 2,460 | 99,61 |
| 7 | 43,76958 | 43,76958 | 0,14355 | 1,328 | 99,83 |
| 8 | 47,72837 | 47,72837 | 0,13164 | 0,663 | 99,94 |
| 9 | 50,62099 | 50,62099 | 0,12412 | 0,272 | 99,99 |
| 10 | 52,38282 | 52,38282 | 0,11995 | 0,065 | 100,00 |

- El error relativo máximo es de 4·10⁻¹⁵. ΣM* = 600,000 t.
- ω4 coincide con el ω de B1 (26,4872), como predice la fórmula: sin(7π/42) = sin(π/6) = 1/2.
- Γ = [22,556; −7,406; 4,307; −2,928; 2,120; −1,568; 1,152; −0,814; 0,521; −0,255].

**Resultados del suelo c:**

| Norma | R* | Sa1 [g] | Q0 sin escalar [kN] | Qmín [kN] | Factor Qmín | u techo sin escalar [cm] | Δ/h máx escalada | Cumple |
|---|---|---|---|---|---|---|---|---|
| Of.96 | 8,2378 | 0,04877 | 257,80 | 392,40 | **1,5221** | 3,8936 | 0,00266 (piso 1) | **No** |
| D.S. 117 | 8,2378 | 0,08486 | 431,06 | 392,40 | 1,000 | 6,7443 | 0,00293 (piso 1) | **No** |
| 2026 | 9,6124 | 0,02879 | 156,36 | 412,02 | **2,6351** | 2,3052 | 0,00280 (piso 1) | **No** |

- La deriva de Of.96 sin escalar sería 0,00175 y cumpliría; **solo deja de cumplir por el escalamiento a Qmín**. Este es el caso clave para verificar que el programa escala también los desplazamientos (6.3.7.1).
- Los perfiles Δ/h de Of.96 escalados, del piso 1 al 10, son: 0,00266; 0,00255; 0,00235; 0,00213; 0,00189; 0,00165; 0,00139; 0,00111; 0,00079; 0,00041. Decrecen con la altura.
- Los perfiles de V de Of.96 sin escalar [kN] son: 257,80; 246,90; 230,44; 212,81; 195,91; 179,09; 159,85; 134,80; 100,67; 55,35.
- M0 sin escalar: Of.96 = 5736,4; D.S. 117 = 9936,4; 2026 = 3396,2 kN·m.
- ABSSUM sin escalar:
  - Q0: Of.96 = 366,60; D.S. 117 = 540,56; 2026 = 239,17 kN.
  - u techo: Of.96 = 4,4158; D.S. 117 = 7,2501; 2026 = 2,6928 cm.

### B3. Distinto número de columnas por piso

**Qué se espera:**

- **B3c (todas ×2).** K se duplica y M no cambia. Entonces ω se multiplica por √2 y T se divide por √2. **Φ, Γ y M* no cambian**, porque la forma modal depende solo de las razones entre rigideces.
- **B3b (solo el piso 1 ×2).** Aumentan todas las ω, pero menos que en B3c. El piso 1 se rigidiza, así que **la deriva máxima se traslada del piso 1 al piso 2**. El modo 1 pierde masa efectiva: el edificio se parece menos a un voladizo de corte uniforme.

| | B3a (3, 3, 3) | B3b (6, 3, 3) | B3c (6, 6, 6) | Comprobación |
|---|---|---|---|---|
| k [kN/m] | 42 094 × 3 | 84 189; 42 094; 42 094 | 84 189 × 3 | — |
| ω [rad/s] | 11,788; 33,029; 47,728 | 13,711; 37,459; 51,169 | 16,671; 46,710; 67,498 | B3c/B3a = 1,41421 = √2 ✓ |
| T [s] | 0,53302; 0,19023; 0,13164 | 0,45827; 0,16774; 0,12279 | 0,37690; 0,13451; 0,09309 | — |
| Γ | 12,827; −3,671; 1,410 | 12,218; −4,472; 3,274 | 12,827; −3,671; 1,410 | B3c = B3a ✓ |
| M* [t] (% del modo 1) | 164,53; 13,48; 1,99 (91,4 %) | 149,28; 20,00; 10,72 (82,9 %) | igual a B3a | — |
| Φ (modo 1) | 0,04234; 0,07630; 0,09514 | 0,02728; 0,07454; 0,10182 | igual a B3a | — |

Resultados del suelo c:

| Caso | Norma | Q0 [kN] | u techo [cm] | Δ/h por piso (1; 2; 3) | Máximo | Cumple |
|---|---|---|---|---|---|---|
| B3a | Of.96 | 375,68 | 2,0026 | 0,00255; 0,00204; 0,00113 | piso 1 | No |
| B3a | D.S. 117 | 353,92 | 1,8866 | 0,00240; 0,00192; 0,00107 | piso 1 | No |
| B3a | 2026 | 233,48 | 1,2434 | 0,00158; 0,00126; 0,00070 | piso 1 | Sí |
| B3b | Of.96 | 364,58 | 1,6092 | 0,00124; **0,00213**; 0,00123 | **piso 2** | No |
| B3b | D.S. 117 | 347,48 | 1,5339 | 0,00118; **0,00203**; 0,00117 | **piso 2** | No |
| B3b | 2026 | 246,46 | 1,0864 | 0,00084; **0,00144**; 0,00083 | **piso 2** | Sí |
| B3c | Of.96 | 420,50 | 1,1210 | 0,00143; 0,00114; 0,00063 | piso 1 | Sí |
| B3c | D.S. 117 | 422,78 | 1,1273 | 0,00143; 0,00115; 0,00064 | piso 1 | Sí |
| B3c | 2026 | 309,76 | 0,8258 | 0,00105; 0,00084; 0,00047 | piso 1 | Sí |

- Con más columnas, el edificio es más rígido: los períodos bajan, los desplazamientos bajan y Q0 sube o se mantiene según el tramo del espectro.
- En B3a (Of.96) la deriva del piso 1 no cumple, y con el doble de columnas (B3c) sí cumple.
- En el suelo a, B3a y B3b activan el escalamiento por Qmín (anexo 1). Así se prueba el escalamiento en un edificio corto.

### B4. Pisos de altura distinta (h1 = 5,0 m)

**Qué se espera:**

- k1 = k·(3,5/5,0)³ = 0,343·k = 14 438,4 kN/m. El primer piso queda **blando**, con un tercio de la rigidez de los demás.
- Sube T1. El modo 1 se concentra en el piso 1 (φ1 alto en el piso 1) y su masa efectiva aumenta (98,3 %).
- **La deriva se concentra en el piso 1.** La razón Δ1/Δ2 sube mucho respecto de B3a.
- El límite se evalúa con h1 = 5,0 m, no con 3,5 m: el programa debe usar el hi de cada piso en Δ/h.
- M0 usa las cotas acumuladas z = [5,0; 8,5; 12,0] m.

| Resultado | Valor |
|---|---|
| k [kN/m] | 14 438,40; 42 094,46; 42 094,46 |
| ω [rad/s]; T [s] | 8,14506; 28,81455; 46,37151 · 0,77141; 0,21806; 0,13550 |
| Γ; M* [t] | 13,3045; −1,6818; 0,4015 · 177,010; 2,829; 0,161 (98,34 % en el modo 1) |
| Φ (modo 1) | 0,06113; 0,07632; 0,08429 |

| Norma | R* | Q0 [kN] | Qmáx [kN] | u [cm] (1; 2; 3) | Δ/h (1; 2; 3) | Cumple |
|---|---|---|---|---|---|---|
| Of.96 | 6,3154 | 296,49 | 296,65 | 2,0535; 2,5634; 2,8312 | **0,00411**; 0,00146; 0,00077 | No |
| D.S. 117 | 6,3154 | 296,35 | 296,65 | 2,0525; 2,5622; 2,8299 | **0,00411**; 0,00146; 0,00076 | No |
| 2026 | 8,0047 | 154,66 | 259,57 | 1,0712; 1,3370; 1,4768 | **0,00214**; 0,00076; 0,00040 | No |

- M0: Of.96 = 2628,9; D.S. 117 = 2627,6; 2026 = 1371,7 kN·m.
- Δ1/Δ2 en Of.96: 0,00411·5,0/(0,00146·3,5) = 4,0. En B3a era 0,00255/0,00204 = 1,25.

**Ojo.** En Of.96 y en el D.S. 117, Q0 queda a **0,05 % de Qmáx** (296,49 frente a 296,65). Una diferencia mínima de redondeo en el programa puede cambiar el mensaje «escalar / no escalar» por Qmáx. Si el programa dice «Q0 > Qmáx» aquí, no es necesariamente un error: hay que revisar la diferencia numérica antes de concluir.

---

## C. Comparación con el programa

**Cómo se ejecutó.** El programa (`02_programa/programa.html`, versión v8 del 13-12, 101 705 bytes; las derivas se volvieron a comparar el 27-12 con la versión unida, ver C.6) se corrió como **caja negra**:

- Se abrió en Chromium sin interfaz (Playwright).
- Se llenaron los campos del formulario y se presionó «Validar y calcular».
- Se leyó el texto de los resultados que muestra la página.

No se leyó el código JavaScript del cálculo. Solo se consultaron los identificadores de los campos del formulario para poder llenarlos.

Error % = (Programa − Independiente)/Independiente·100. El programa muestra entre 4 y 6 cifras, así que un error de «0,00 %» significa que los valores son iguales en todas las cifras que muestra el programa.

### C.1 Caso A (2 pisos, zona 3, cat. II, caso c)

**Modelo y análisis modal:**

| Magnitud | Independiente | Programa | Error % |
|---|---|---|---|
| f'c [MPa] | 25 | 25,0 | 0,00 |
| Ec [MPa] | 23 500 | 23 500,0 | 0,00 |
| I [m⁴] | 2,13333·10⁻³ | 2,13333·10⁻³ | 0,00 |
| k1 = k2 [kN/m] | 42 094,46 | 42 094,5 | 0,00 |
| P [kN] | 1177,20 | 1177,20 | 0,00 |
| ω1 [rad/s] | 16,3700 | 16,3700 | 0,00 |
| ω2 [rad/s] | 42,8573 | 42,8573 | 0,00 |
| ω1/√(k/m) (a partir del ω del programa) | 0,618034 | 16,3700/26,4872 = 0,618034 | 0,00 |
| ω2/√(k/m) | 1,618034 | 42,8573/26,4872 = 1,618034 | 0,00 |
| f1; f2 [Hz] | 2,6054; 6,8209 | 2,6054; 6,8209 | 0,00 |
| T1; T2 [s] | 0,38382; 0,14661 | 0,3838; 0,1466 | 0,00 |
| Φ (pisos 1 y 2, modo 1) | 0,067872; 0,109819 | 0,06787; 0,10982 | 0,00 |
| Φ (pisos 1 y 2, modo 2) | −0,109819; 0,067872 | −0,10982; 0,06787 | 0,00 |
| Γ1; Γ2 [√t] | 10,6614; −2,5168 | 10,6614; −2,5168 | 0,00 |
| M*1; M*2 [t] | 113,666; 6,334 | 113,6656; 6,3344 | 0,00 |
| % acumulado | 94,72; 100,00 | 94,72; 100,00 | 0,00 |
| ΣM*n [t] | 120,000 | 120,000000 | 0,00 |
| ΦᵀMΦ = I (error máx.) | 4·10⁻¹⁶ | 4,44·10⁻¹⁶ | ✓ |
| ΦᵀKΦ = Ω (error máx.) | 7·10⁻¹³ kN/m (absoluto) | 4,64·10⁻¹⁷ (relativo a máx. ω²) | ✓ |
| T* [s] | 0,38382 (modo 1) | 0,3838 (modo 1) | 0,00 |

**Respuesta por norma.** El programa da el mismo valor que el cálculo independiente en todas las filas, así que el error es 0,00 % en todas:

| Magnitud | Of.96 | D.S. 117 | 2026 |
|---|---|---|---|
| R* | 4,4927 | 4,4927 | 6,1249 |
| α o Sae, modos 1 y 2 | 2,9126; 1,8657 | 1142,00; 689,42 cm/s² (tramos: meseta y lineal) | 2,7674; 1,8139 |
| Sa1; Sa2 [g] | 0,25932; 0,16611 | 0,25911; 0,15643 | 0,18976; 0,12438 |
| Sd1; Sd2 [cm] | 0,9493; 0,0887 | 0,9486; 0,0835 | 0,6947; 0,0664 |
| Sde1; Sde2 [cm] y Cd* | — | 4,2616; 0,3753 | 4,0523; 0,3875 (Cd* = 1,0) |
| u1; u2 [cm] | 0,6873; 1,1116 | 0,6868; 1,1107 | 0,5030; 0,8134 |
| Δ2 [cm] | 0,4242 | 0,4239 | 0,3104 |
| Δ/h máx (piso) | 0,001964 (1) | 0,001962 (1) | 0,001437 (1) |
| F1; F2 [kN] | 113,70; 179,48 | 113,26; 179,26 | 83,32; 131,37 |
| V1 = Q0; V2 [kN] | 289,34; 179,48 | 289,09; 179,26 | 211,74; 131,37 |
| Q0/P | 0,24578 | 0,24557 | 0,17987 |
| M0 [kN·m] | 1637,65 | 1636,36 | 1198,42 |
| Q0 ABSSUM [kN]; u techo ABSSUM [cm] | 299,47; 1,1266 | 298,65; 1,1249 | 219,33; 0,8247 |
| Qmín; Qmáx [kN] | 78,48; 197,77 | 78,48; 197,77 | 82,40; 173,05 |
| Mensaje de corte | Excede Qmáx, factor 0,6835 | Excede Qmáx, factor 0,6841 | Excede Qmáx, factor 0,8173 |
| Mensaje de deriva | Cumple | Cumple | Cumple |

La memoria de cálculo del programa (modo 1 y piso 1 de Of.96) muestra los mismos reemplazos que A.3.1, paso por paso: R* = 4,4927; α = 2,91256; Sa = 0,259315 g; Sd = 0,949289 cm; z = 10,1208 cm; u = 0,686912 cm; F = 110,446 kN; V = 289,336 kN.

### C.2 Casos límite (zona 3, cat. II, caso c)

En todos los casos B, el error en los valores comparados es **0,00 %**: el programa da las mismas cifras que el script.

| Caso | Magnitud | Independiente | Programa |
|---|---|---|---|
| B1 (N = 1) | ω; T; Γ; M* | 26,4872; 0,23722; 7,74597; 60,000 | 26,4872; 0,2372; 7,7460; 60,0000 |
| | φ = 1/√m | 0,12910 | 0,12910 |
| | R*: Of.96; D.S. 117; 2026 | 3,4565; 3,4565; 4,8531 | 3,4565; 3,4565; 4,8531 |
| | Q0 = m·Sa·g [kN]: Of.96; D.S. 117; 2026 | 160,00; 151,54; 124,36 | 160,00; 151,54; 124,36 |
| | u = Sd [cm] | 0,3801; 0,3600; 0,2954 | 0,3801; 0,3600; 0,2954 |
| | ABSSUM/SRSS (Q0 y u) | 1,000 | 1,000 |
| | M0 [kN·m] | 560,00; 530,38; 435,25 | 560,00; 530,38; 435,25 |
| | Factor Qmáx | 0,6180; 0,6525; 0,6958 | 0,6180; 0,6525; 0,6958 |
| B2 (N = 10) | ω1…ω10 | Solución exacta (tabla B2) | 3,9588; 11,7879; 19,3538; 26,4872; 33,0291; 38,8331; 43,7696; 47,7284; 50,6210; 52,3828 |
| | % acumulado de los modos 1 y 2; modos mínimos | 84,79; 93,93; 2 | 84,79; 93,93; 2 |
| | Q0 sin escalar [kN] | 257,80; 431,06; 156,36 | 257,80; 431,06; 156,36 |
| | Factor Qmín | 1,5221; 1,000; 2,6351 | 1,5221; (cumple); 2,6351 |
| | Δ/h máx escalada (piso 1) | 0,00266; 0,00293; 0,00280 | 0,002663; 0,002926; 0,002797 |
| | Mensaje de deriva | No; No; No | No cumple ×3 |
| | u techo sin escalar [cm] | 3,8936; 6,7443; 2,3052 | 3,8936; 6,7443; 2,3052 |
| | M0 [kN·m] | 5736,4; 9936,4; 3396,2 | 5736,43; 9936,44; 3396,22 |
| | Q0 ABSSUM [kN] | 366,60; 540,56; 239,17 | 366,60; 540,56; 239,17 |
| | V de Of.96 por piso, del 1 al 10 | 257,80 … 55,35 | Iguales en los 10 pisos |
| B3a | Q0 | 375,68; 353,92; 233,48 | Iguales |
| | Δ/h de Of.96 (pisos 1, 2, 3) | 0,00255; 0,00204; 0,00113 | 0,002550; 0,002038; 0,001134 |
| | Mensaje de deriva | No; No; Sí | No; No; Cumple |
| B3b | ω | 13,711; 37,459; 51,169 | 13,7108; 37,4586; 51,1694 |
| | M* del modo 1 | 82,93 % | 82,93 % |
| | Δ/h de Of.96 (pisos 1, 2, 3) | 0,00124; **0,00213**; 0,00123 | 0,001237; **0,002129**; 0,001231 |
| | Piso con la deriva máxima | 2 (en las 3 normas) | 2 (en las 3 normas) |
| B3c | ω / ω de B3a | √2 = 1,41421 | 16,6707/11,7879 = 1,41421 |
| | Φ, Γ y M* | Iguales a B3a | Iguales a B3a |
| | Q0 | 420,50; 422,78; 309,76 | Iguales |
| | Mensaje de deriva | Cumple ×3 | Cumple ×3 |
| B4 | ω; T1 | 8,1451; 28,8145; 46,3715; 0,77141 | 8,1451; 28,8145; 46,3715; 0,7714 |
| | M* del modo 1 | 98,34 % | 98,34 % |
| | Δ/h (pisos 1, 2, 3), Of.96 | **0,00411**; 0,00146; 0,00077 | **0,004107**; 0,001457; 0,000765 |
| | Q0 frente a Qmáx, Of.96 | 296,49 < 296,65: no excede | 296,49 / 296,65: «CUMPLE Qmín ≤ Q0 ≤ Qmáx» |
| | Mensaje de deriva | No ×3 | No cumple ×3 |

### C.3 Pruebas adicionales

| Prueba | Qué se busca | Independiente | Programa | ¿Coincide? |
|---|---|---|---|---|
| B2 con «Modos a considerar» = 1 | Aviso de que no se llega al 90 % de la masa | 84,79 % < 90 %; Q0 = 243,40 / 423,52 / 143,69 kN; factor Qmín 1,6121 / — / 2,8673; Δ/h 0,002663 / 0,002875 / 0,002797 | Aviso: «El único modo considerado suma 84,79 %… se necesitan al menos 2 modos». Valores iguales | Sí |
| B3a con suelo a | Escalamiento por Qmín en un edificio bajo | Factor 1,3386 / 1,2390 / 1,3386; Δ/h escalada 0,000799 / 0,000799 / 0,000719 | Iguales | Sí |
| A con suelo d | 2026 con suelo D no cumple la deriva | 2026: Q0 = 347,20; Qmín = 94,18; factor Qmáx 0,5696; Δ/h = 0,002357, no cumple | Iguales | Sí |
| B3b con zona 1 y cat. IV | Z = 0,50 del D.S. 117 e I = 1,2 | R* = 7,3950; Q0 = 100,35 / 108,38 / 100,35; Qmín = 70,63; Qmáx = 148,33; M0 = 818,97 / 885,88 / 818,97 | Iguales | Sí |
| B4 con zona 2 y cat. I | Z = 0,75 e I = 0,6 | Q0 = 27,24 / 31,56 / 24,52; Qmín = 52,97 / 52,97 / 47,68; Qmáx = 100,12; factor 1,9447 / 1,6786 / 1,9447 | Iguales | Sí |

**Validación de los datos de entrada.** Se probaron 12 entradas inválidas. En todas, el programa **no calculó**, mostró un mensaje comprensible y no dio errores de JavaScript:

| Entrada inválida | Mensaje del programa |
|---|---|
| h con 2 valores para N = 3 | «Altura h: escribió 2 valores, pero N = 3; falta 1 (el del piso 3)» |
| G23 | «G23 no existe en NCh170:2016… Grados válidos: G17, G20…» |
| G10 | «G10 existe, pero no se permite en hormigón armado (NCh170:2016, 3.18: grado mínimo G17)» |
| m = −60 | «Masa m, piso 2: el valor −60 es negativo; debe ser mayor que 0» |
| n = 2,5 | «debe ser un número entero de columnas» |
| n = 0; h = 0 | «el valor es 0; debe ser mayor que 0» |
| a = «abc» | «Lado de la columna a: «abc» no es un número» |
| N = 0 | «debe estar entre 1 y 30», más los vectores vacíos |
| Modos = 3 con N = 2 | «no puede ser mayor que N = 2» |
| β = −1 | «Factor β: debe ser mayor que 0» |
| Ninguna norma marcada | «marque al menos una norma para analizar» |

### C.4 Resultado de la comparación

**No hay discrepancias entre el programa y la verificación independiente.** Se compararon:

- el caso A;
- los 6 casos límite;
- 5 pruebas adicionales que cubren las tres zonas, las categorías I, II y IV, y los suelos a, b, c y d;
- 12 entradas inválidas.

En todos los valores comparados, el programa coincide en todas las cifras que muestra. Las comprobaciones internas (ΦᵀMΦ = I, ΦᵀKΦ = Ω y ΣM* = Σm) dan errores del orden de 10⁻¹⁶.

**Errores de la propia verificación (corregidos).** En la primera versión de este documento, cuatro valores estaban mal redondeados a mano. El programa los mostraba correctos y el script lo confirmó:

| Valor | Decía | Correcto |
|---|---|---|
| f2 | 6,8210 | 6,8209 (6,820946) |
| Γ1 | 10,6615 | 10,6614 (10,66141) |
| u1 y Δ1 de Of.96 | 0,6874 | 0,6873 (0,687350) |
| R* de B1 | 3,4566 | 3,4565 (3,45654) |

Son errores de redondeo de cálculo a mano, no de método. Ya están corregidos en las secciones A y B.

**Límites de esta verificación (para el informe):**

1. La verificación es independiente en la **implementación**, pero no en la **interpretación**. El programa y el script aplican las mismas decisiones del grupo: SRSS (A1), el Sd reducido con R* (A7), el primer tramo del D.S. 117 desde A0 (A6), Qmín y Qmáx según `parametros_normativos.md`, y g = 9,81. Si alguna de esas decisiones fuera incorrecta, ambos coincidirían en el error. La correspondencia con las normas depende de `parametros_normativos.md`, que se revisó por separado.
2. El margen en B4 es estrecho: en Of.96, Q0 = 296,49 kN está a 0,05 % de Qmáx = 296,65 kN. El programa y el script coinciden en que no lo excede.
3. Los gráficos no se compararon valor por valor (solo se comprobó que la página los genera sin errores). N entre 11 y 15 y las tablas del CSV se probaron el 27-12 (sección C.6).

### C.5 Firmas de errores típicos (para diagnosticar discrepancias)

Calculé de antemano cuánto cambiaría el resultado del caso A (suelo c) con cada error probable. Si la discrepancia del programa coincide con una de estas firmas, esa es la causa más probable.

| # | Posible error en el programa | Firma en el caso A (caso c) |
|---|---|---|
| 1 | Φ normalizada con el techo = 1 en vez de ΦᵀMΦ = I | Φ11 = 0,618 y Φ21 = 1; ΦᵀMΦ = diag(82,92; 217,08) ≠ I; Γ1 = 97,08 (no 10,66). M* solo sale bien si se divide por φᵀMφ |
| 2 | Of.96 con S en Sa | Sa de Of.96 ×1,20: Sa1 = 0,31118 g y Q0 = 347,2 kN (que es el valor de 2026 con suelo D) |
| 3 | 2026 sin S en Sa | Sa1 = 0,18072 g (÷1,05) |
| 4 | Qmín de Of.96 o del D.S. 117 con S, o Qmín de 2026 sin S | Of.96: 94,18 en vez de 78,48; 2026: 78,48 en vez de 82,40 |
| 5 | Desplazamientos con Sde elástico en vez de Sd reducido | u2 del D.S. 117 = 4,99 cm (×R*/I = ×4,49); u2 de 2026 = 4,74 cm (×5,83, porque Sde no lleva S). Of.96 no tiene Sde |
| 6 | Deriva combinada modo a modo (SRSS de las derivas modales) en vez de \|ui − ui−1\|, que es el método decidido por el grupo | Δ2 = 0,4264 (Of.96) en vez de 0,4242: +0,5 %. La diferencia crece en los pisos superiores |
| 7 | Corte como suma acumulada de las F SRSS | V1 = 293,19 en vez de 289,34 kN: +1,3 % |
| 8 | D.S. 117 con la recta inicial partiendo de Sae = 0 (y no de A0) | Sae2 = 452,5 en vez de 689,4 cm/s², así que Sa2 = 0,1027 g. En B1, Sa = 0,2159 g en vez de 0,2575 g |
| 9 | D.S. 117 usando α de Of.96 | Sa1 = 0,2593 en vez de 0,2591. Casi indistinguible aquí; en B2 suelo c, Sa1 = 0,0488 en vez de 0,0849 |
| 10 | T0 de otra norma en R* (por ejemplo, 0,75 de Of.96 en 2026 suelo C) | R* de 2026 = 4,4927 en vez de 6,1249 |
| 11 | T* tomado como el T del último modo o del modo más corto | R* de Of.96 con T2 = 0,14661: 2,6598 en vez de 4,4927 |
| 12 | Escalar los desplazamientos por Qmáx (no permitido) | u multiplicado por 0,6835 en Of.96 |
| 13 | g = 9,8 en vez de 9,81 | Diferencias de ≈ 0,1 % en P, Qmín y Sd |
| 14 | Factor Qmín aplicado solo a las fuerzas | En B2, la deriva escalada de Of.96 debe ser 0,00266 (no cumple); sin escalar sería 0,00175 (cumple) |

### C.6 Actualización del 27-12-2026: método de deriva

**Decisión del grupo.** La deriva es Δi = |ui − ui−1|, con los u ya combinados por SRSS, igual que en la calculadora del grupo. Hasta el 13-12 el programa y esta verificación combinaban por SRSS las derivas de cada modo. Cambian solo Δ y Δ/h del piso 2 hacia arriba; u, F, V, Q0 y M0 no cambian. En los casos A y B ningún «cumple / no cumple» cambió. Las tablas de las secciones A, B, C y del anexo 1, y el script del anexo 2, ya usan el método nuevo.

**Limitación.** El método nunca da más que la combinación modo a modo (desigualdad triangular) y a veces da menos, porque al restar valores ya combinados se pierde el signo de cada modo. Las normas piden combinar los modos por CQC y advierten que los desplazamientos así obtenidos no satisfacen la compatibilidad (NCh433 Of.96 mod.2009, 6.3.6.2 y 6.3.8, PDF 41–42; NCh433:2026, 6.3.5.2 y 6.3.7, PDF 49–50). El programa avisa solo cuando ui < ui−1.

**Ejemplo en que cambia el resultado.** N = 5, G20, a = 40 cm, β = 1, h = 4 5 3 5 5 m, n = 5 5 2 8 2, m = 40 93 34 63 130 t, zona 2, caso b, categoría II. Límite 0,002:

| Norma | Δ/h máx, método del grupo | Resultado | Δ/h máx, modo a modo | Resultado |
|---|---|---|---|---|
| Of.96 | 0,001914 (piso 5) | Cumple | 0,002593 (piso 5) | No cumple |
| D.S. 117 | 0,002218 (piso 5) | No cumple | 0,002420 (piso 5) | No cumple |
| 2026 | 0,001914 (piso 5) | Cumple | 0,002593 (piso 5) | No cumple |

En 4000 edificios al azar con las tres normas, 145 de los 2578 resultados que no cumplían modo a modo cumplen con el método del grupo. En ninguno de los 145 ocurre ui < ui−1, así que el aviso no aparece.

**Nueva comparación con el programa.** Se ejecutó la versión que une cálculo y diseño (rama `diseno`) con 68 edificios: los casos A y B en los cuatro suelos, los tres casos de referencia, el ejemplo anterior, 5 edificios flexibles (T1 cercano a 7,8 s), uno irregular de 15 pisos y 30 al azar de 10 a 15 pisos. Se compararon u, Δ, Δ/h, F y V de cada piso, leídos del CSV, y el resultado de la deriva. La mayor diferencia relativa fue 6·10⁻¹² y todos los «cumple / no cumple» coinciden.

---

## D. Observaciones sobre los valores normativos (para la bitácora)

Revisé la consistencia interna de los parámetros de `parametros_normativos.md` que usa esta verificación. **No encontré ningún valor normativo erróneo.** Las comprobaciones fueron estas:

**Continuidad del espectro del D.S. 117 (fila 3.2).** Con Z = 1:

| Suelo | En Tc: 2π·αVV/Tc^p contra αAA | En Td: 2π·αVV/Td^p contra 4π²·αDD/Td² |
|---|---|---|
| I | 1085 contra 1087 | 154,0 contra 154,2 |
| II | 1095 contra 1099 | 362,6 contra 362,8 |
| III | 1140 contra 1142 | 646,7 contra 644,5 |

Las diferencias son menores que el 0,4 % y vienen del redondeo de la tabla. Respaldan la transcripción.

**Continuidad de Cd* de 2026 (fila 3.4).**

- Suelo A: 1,000 en 0,23 s; 1,478 contra 1,480 en 2,52 s.
- Suelo B: 0,997 en 0,47 s; 2,469 contra 2,470 en 2,02 s.
- Suelo C: 1,001 en 0,65 s; 1,781 contra 1,782 en 2,02 s.
- Suelo D: 0,99 en 0,90 s (salto de 1 % desde 1,0); 1,925 contra 1,93 en 1,75 s.

Es continua dentro del redondeo de la norma.

**Ninguno de los casos usados aquí cae en un tramo sin expresión** (Tn > 5 s en Cd*, o el suelo E).

Hay un riesgo que vale la pena anotar, aunque no es un error: en el suelo III, **Of.96 y el D.S. 117 dan resultados casi idénticos** para T entre 0,37 y 0,68 s (Sa 0,2593 frente a 0,2591). Con un solo caso en ese rango, un programa que usara por error el espectro de Of.96 para el D.S. 117 pasaría la verificación. Los casos B1 (T = 0,237 s) y B2 (T = 1,59 s) sí los distinguen.

---

## Anexo 1. Resultados de todos los suelos (zona 3, cat. II)

Columnas:

- R*.
- Sa1 [g].
- Q0 sin escalar [kN].
- Qmín y Qmáx [kN].
- f = factor Qmín.
- fmáx = Qmáx/Q0, si es menor que 1.
- u techo sin escalar [cm].
- Δ/h máx ya escalada y el piso donde ocurre.
- Cumple.
- M0 sin escalar [kN·m].

```
## A_2pisos  T=[0.3838 0.1466]
a Of96  R*=8.693 Sa1=0.0790 Q0=   88.39 Qmin=  78.48 Qmax= 148.33 f=1.000 fmax=1.000 utop=0.339 Δ/h max=0.00060@1 OK M0=498.9
a DS117 R*=8.693 Sa1=0.0816 Q0=   91.37 Qmin=  78.48 Qmax= 148.33 f=1.000 fmax=1.000 utop=0.350 Δ/h max=0.00062@1 OK M0=515.8
a 2026  R*=8.693 Sa1=0.0711 Q0=   79.55 Qmin=  70.63 Qmax= 148.33 f=1.000 fmax=1.000 utop=0.305 Δ/h max=0.00054@1 OK M0=449.0
b Of96  R*=6.915 Sa1=0.1404 Q0=  156.81 Qmin=  78.48 Qmax= 164.81 f=1.000 fmax=1.000 utop=0.602 Δ/h max=0.00106@1 OK M0=887.0
b DS117 R*=6.915 Sa1=0.1448 Q0=  161.67 Qmin=  78.48 Qmax= 164.81 f=1.000 fmax=1.000 utop=0.621 Δ/h max=0.00110@1 OK M0=914.5
b 2026  R*=6.915 Sa1=0.1404 Q0=  156.81 Qmin=  78.48 Qmax= 164.81 f=1.000 fmax=1.000 utop=0.602 Δ/h max=0.00106@1 OK M0=887.0
c Of96  R*=4.493 Sa1=0.2593 Q0=  289.34 Qmin=  78.48 Qmax= 197.77 f=1.000 fmax=0.684 utop=1.112 Δ/h max=0.00196@1 OK M0=1637.7
c DS117 R*=4.493 Sa1=0.2591 Q0=  289.09 Qmin=  78.48 Qmax= 197.77 f=1.000 fmax=0.684 utop=1.111 Δ/h max=0.00196@1 OK M0=1636.4
c 2026  R*=6.125 Sa1=0.1898 Q0=  211.74 Qmin=  82.40 Qmax= 173.05 f=1.000 fmax=0.817 utop=0.813 Δ/h max=0.00144@1 OK M0=1198.4
d Of96  R*=4.493 Sa1=0.2593 Q0=  289.34 Qmin=  78.48 Qmax= 197.77 f=1.000 fmax=0.684 utop=1.112 Δ/h max=0.00196@1 OK M0=1637.7
d DS117 R*=4.493 Sa1=0.2591 Q0=  289.09 Qmin=  78.48 Qmax= 197.77 f=1.000 fmax=0.684 utop=1.111 Δ/h max=0.00196@1 OK M0=1636.4
d 2026  R*=4.493 Sa1=0.3112 Q0=  347.20 Qmin=  94.18 Qmax= 197.77 f=1.000 fmax=0.570 utop=1.334 Δ/h max=0.00236@1 NO M0=1965.2

## B1_N1  T=[0.2372]
a Of96  R*=7.487 Sa1=0.1321 Q0=   77.76 Qmin=  39.24 Qmax=  74.16 f=1.000 fmax=0.954 utop=0.185 Δ/h max=0.00053@1 OK M0=272.2
a DS117 R*=7.487 Sa1=0.1393 Q0=   81.98 Qmin=  39.24 Qmax=  74.16 f=1.000 fmax=0.905 utop=0.195 Δ/h max=0.00056@1 OK M0=286.9
a 2026  R*=7.487 Sa1=0.1189 Q0=   69.99 Qmin=  35.32 Qmax=  74.16 f=1.000 fmax=1.000 utop=0.166 Δ/h max=0.00048@1 OK M0=245.0
b Of96  R*=5.600 Sa1=0.1990 Q0=  117.14 Qmin=  39.24 Qmax=  82.40 f=1.000 fmax=0.703 utop=0.278 Δ/h max=0.00080@1 OK M0=410.0
b DS117 R*=5.600 Sa1=0.2000 Q0=  117.74 Qmin=  39.24 Qmax=  82.40 f=1.000 fmax=0.700 utop=0.280 Δ/h max=0.00080@1 OK M0=412.1
b 2026  R*=5.600 Sa1=0.1990 Q0=  117.14 Qmin=  39.24 Qmax=  82.40 f=1.000 fmax=0.703 utop=0.278 Δ/h max=0.00080@1 OK M0=410.0
c Of96  R*=3.457 Sa1=0.2718 Q0=  160.00 Qmin=  39.24 Qmax=  98.88 f=1.000 fmax=0.618 utop=0.380 Δ/h max=0.00109@1 OK M0=560.0
c DS117 R*=3.457 Sa1=0.2575 Q0=  151.54 Qmin=  39.24 Qmax=  98.88 f=1.000 fmax=0.653 utop=0.360 Δ/h max=0.00103@1 OK M0=530.4
c 2026  R*=4.853 Sa1=0.2113 Q0=  124.36 Qmin=  41.20 Qmax=  86.52 f=1.000 fmax=0.696 utop=0.295 Δ/h max=0.00084@1 OK M0=435.3
d Of96  R*=3.457 Sa1=0.2718 Q0=  160.00 Qmin=  39.24 Qmax=  98.88 f=1.000 fmax=0.618 utop=0.380 Δ/h max=0.00109@1 OK M0=560.0
d DS117 R*=3.457 Sa1=0.2575 Q0=  151.54 Qmin=  39.24 Qmax=  98.88 f=1.000 fmax=0.653 utop=0.360 Δ/h max=0.00103@1 OK M0=530.4
d 2026  R*=3.457 Sa1=0.3262 Q0=  192.00 Qmin=  47.09 Qmax=  98.88 f=1.000 fmax=0.515 utop=0.456 Δ/h max=0.00130@1 OK M0=672.0

## B2_N10  T1=1.5871
a Of96  R*=10.964 Sa1=0.0155 Q0=   82.95 Qmin= 392.40 Qmax= 741.64 f=4.731 fmax=1.000 utop=1.240 Δ/h max=0.00266@1 NO M0=1827.2
a DS117 R*=10.964 Sa1=0.0208 Q0=  108.43 Qmin= 392.40 Qmax= 741.64 f=3.619 fmax=1.000 utop=1.656 Δ/h max=0.00266@1 NO M0=2440.0
a 2026  R*=10.964 Sa1=0.0140 Q0=   74.65 Qmin= 353.16 Qmax= 741.64 f=4.731 fmax=1.000 utop=1.116 Δ/h max=0.00240@1 NO M0=1644.5
b Of96  R*=10.107 Sa1=0.0148 Q0=   85.76 Qmin= 392.40 Qmax= 824.04 f=4.576 fmax=1.000 utop=1.193 Δ/h max=0.00266@1 NO M0=1758.0
b DS117 R*=10.107 Sa1=0.0423 Q0=  216.64 Qmin= 392.40 Qmax= 824.04 f=1.811 fmax=1.000 utop=3.362 Δ/h max=0.00266@1 NO M0=4953.2
b 2026  R*=10.107 Sa1=0.0148 Q0=   85.76 Qmin= 392.40 Qmax= 824.04 f=4.576 fmax=1.000 utop=1.193 Δ/h max=0.00266@1 NO M0=1758.0
c Of96  R*=8.238 Sa1=0.0488 Q0=  257.80 Qmin= 392.40 Qmax= 988.85 f=1.522 fmax=1.000 utop=3.894 Δ/h max=0.00266@1 NO M0=5736.4
c DS117 R*=8.238 Sa1=0.0849 Q0=  431.06 Qmin= 392.40 Qmax= 988.85 f=1.000 fmax=1.000 utop=6.744 Δ/h max=0.00293@1 NO M0=9936.4
c 2026  R*=9.612 Sa1=0.0288 Q0=  156.36 Qmin= 412.02 Qmax= 865.24 f=2.635 fmax=1.000 utop=2.305 Δ/h max=0.00280@1 NO M0=3396.2
d Of96  R*=8.238 Sa1=0.0488 Q0=  257.80 Qmin= 392.40 Qmax= 988.85 f=1.522 fmax=1.000 utop=3.894 Δ/h max=0.00266@1 NO M0=5736.4
d DS117 R*=8.238 Sa1=0.0849 Q0=  431.06 Qmin= 392.40 Qmax= 988.85 f=1.000 fmax=1.000 utop=6.744 Δ/h max=0.00293@1 NO M0=9936.4
d 2026  R*=8.238 Sa1=0.0585 Q0=  309.35 Qmin= 470.88 Qmax= 988.85 f=1.522 fmax=1.000 utop=4.672 Δ/h max=0.00320@1 NO M0=6883.7

## B3a (n = 3,3,3)  T=[0.5330 0.1902 0.1316]
a Of96  R*=9.400 Sa1=0.0536 Q0=   87.94 Qmin= 117.72 Qmax= 222.49 f=1.339 fmax=1.000 utop=0.463 Δ/h max=0.00080@1 OK M0=682.3
a DS117 R*=9.400 Sa1=0.0581 Q0=   95.01 Qmin= 117.72 Qmax= 222.49 f=1.239 fmax=1.000 utop=0.501 Δ/h max=0.00080@1 OK M0=738.2
a 2026  R*=9.400 Sa1=0.0483 Q0=   79.15 Qmin= 105.95 Qmax= 222.49 f=1.339 fmax=1.000 utop=0.417 Δ/h max=0.00072@1 OK M0=614.1
b Of96  R*=7.794 Sa1=0.0905 Q0=  147.20 Qmin= 117.72 Qmax= 247.21 f=1.000 fmax=1.000 utop=0.781 Δ/h max=0.00100@1 OK M0=1150.2
b DS117 R*=7.794 Sa1=0.1055 Q0=  171.27 Qmin= 117.72 Qmax= 247.21 f=1.000 fmax=1.000 utop=0.910 Δ/h max=0.00116@1 OK M0=1340.0
b 2026  R*=7.794 Sa1=0.0905 Q0=  147.20 Qmin= 117.72 Qmax= 247.21 f=1.000 fmax=1.000 utop=0.781 Δ/h max=0.00100@1 OK M0=1150.2
c Of96  R*=5.317 Sa1=0.2324 Q0=  375.68 Qmin= 117.72 Qmax= 296.65 f=1.000 fmax=0.790 utop=2.003 Δ/h max=0.00255@1 NO M0=2950.4
c DS117 R*=5.317 Sa1=0.2189 Q0=  353.92 Qmin= 117.72 Qmax= 296.65 f=1.000 fmax=0.838 utop=1.887 Δ/h max=0.00240@1 NO M0=2779.5
c 2026  R*=7.026 Sa1=0.1443 Q0=  233.48 Qmin= 123.61 Qmax= 259.57 f=1.000 fmax=1.000 utop=1.243 Δ/h max=0.00158@1 OK M0=1831.9
d Of96  R*=5.317 Sa1=0.2324 Q0=  375.68 Qmin= 117.72 Qmax= 296.65 f=1.000 fmax=0.790 utop=2.003 Δ/h max=0.00255@1 NO M0=2950.4
d DS117 R*=5.317 Sa1=0.2189 Q0=  353.92 Qmin= 117.72 Qmax= 296.65 f=1.000 fmax=0.838 utop=1.887 Δ/h max=0.00240@1 NO M0=2779.5
d 2026  R*=5.317 Sa1=0.2789 Q0=  450.81 Qmin= 141.26 Qmax= 296.65 f=1.000 fmax=0.658 utop=2.403 Δ/h max=0.00306@1 NO M0=3540.5

## B3b (n = 6,3,3)  T=[0.4583 0.1677 0.1228]
a Of96  R*=9.088 Sa1=0.0641 Q0=   97.63 Qmin= 117.72 Qmax= 222.49 f=1.206 fmax=1.000 utop=0.417 Δ/h max=0.00066@2 OK M0=778.1
a DS117 R*=9.088 Sa1=0.0678 Q0=  102.82 Qmin= 117.72 Qmax= 222.49 f=1.145 fmax=1.000 utop=0.441 Δ/h max=0.00066@2 OK M0=822.2
a 2026  R*=9.088 Sa1=0.0577 Q0=   87.87 Qmin= 105.95 Qmax= 222.49 f=1.206 fmax=1.000 utop=0.376 Δ/h max=0.00059@2 OK M0=700.3
b Of96  R*=7.395 Sa1=0.1125 Q0=  167.24 Qmin= 117.72 Qmax= 247.21 f=1.000 fmax=1.000 utop=0.731 Δ/h max=0.00096@2 OK M0=1364.9
b DS117 R*=7.395 Sa1=0.1217 Q0=  180.64 Qmin= 117.72 Qmax= 247.21 f=1.000 fmax=1.000 utop=0.791 Δ/h max=0.00104@2 OK M0=1476.5
b 2026  R*=7.395 Sa1=0.1125 Q0=  167.24 Qmin= 117.72 Qmax= 247.21 f=1.000 fmax=1.000 utop=0.731 Δ/h max=0.00096@2 OK M0=1364.9
c Of96  R*=4.928 Sa1=0.2478 Q0=  364.58 Qmin= 117.72 Qmax= 296.65 f=1.000 fmax=0.814 utop=1.609 Δ/h max=0.00213@2 NO M0=3005.4
c DS117 R*=4.928 Sa1=0.2362 Q0=  347.48 Qmin= 117.72 Qmax= 296.65 f=1.000 fmax=0.854 utop=1.534 Δ/h max=0.00203@2 NO M0=2864.8
c 2026  R*=6.612 Sa1=0.1673 Q0=  246.46 Qmin= 123.61 Qmax= 259.57 f=1.000 fmax=1.000 utop=1.086 Δ/h max=0.00144@2 OK M0=2028.9
d Of96  R*=4.928 Sa1=0.2478 Q0=  364.58 Qmin= 117.72 Qmax= 296.65 f=1.000 fmax=0.814 utop=1.609 Δ/h max=0.00213@2 NO M0=3005.4
d DS117 R*=4.928 Sa1=0.2362 Q0=  347.48 Qmin= 117.72 Qmax= 296.65 f=1.000 fmax=0.854 utop=1.534 Δ/h max=0.00203@2 NO M0=2864.8
d 2026  R*=4.928 Sa1=0.2974 Q0=  437.49 Qmin= 141.26 Qmax= 296.65 f=1.000 fmax=0.678 utop=1.931 Δ/h max=0.00256@2 NO M0=3606.5

## B3c (n = 6,6,6)  T=[0.3769 0.1345 0.0931]
a Of96  R*=8.651 Sa1=0.0806 Q0=  131.21 Qmin= 117.72 Qmax= 222.49 f=1.000 fmax=1.000 utop=0.348 Δ/h max=0.00045@1 OK M0=1024.7
a DS117 R*=8.651 Sa1=0.0832 Q0=  135.42 Qmin= 117.72 Qmax= 222.49 f=1.000 fmax=1.000 utop=0.359 Δ/h max=0.00046@1 OK M0=1057.6
a 2026  R*=8.651 Sa1=0.0726 Q0=  118.09 Qmin= 105.95 Qmax= 222.49 f=1.000 fmax=1.000 utop=0.313 Δ/h max=0.00040@1 OK M0=922.2
b Of96  R*=6.865 Sa1=0.1433 Q0=  231.92 Qmin= 117.72 Qmax= 247.21 f=1.000 fmax=1.000 utop=0.618 Δ/h max=0.00079@1 OK M0=1819.8
b DS117 R*=6.865 Sa1=0.1474 Q0=  238.60 Qmin= 117.72 Qmax= 247.21 f=1.000 fmax=1.000 utop=0.635 Δ/h max=0.00081@1 OK M0=1872.2
b 2026  R*=6.865 Sa1=0.1433 Q0=  231.92 Qmin= 117.72 Qmax= 247.21 f=1.000 fmax=1.000 utop=0.618 Δ/h max=0.00079@1 OK M0=1819.8
c Of96  R*=4.449 Sa1=0.2602 Q0=  420.50 Qmin= 117.72 Qmax= 296.65 f=1.000 fmax=0.705 utop=1.121 Δ/h max=0.00143@1 OK M0=3303.2
c DS117 R*=4.449 Sa1=0.2616 Q0=  422.78 Qmin= 117.72 Qmax= 296.65 f=1.000 fmax=0.702 utop=1.127 Δ/h max=0.00143@1 OK M0=3321.6
c 2026  R*=6.075 Sa1=0.1917 Q0=  309.76 Qmin= 123.61 Qmax= 259.57 f=1.000 fmax=0.838 utop=0.826 Δ/h max=0.00105@1 OK M0=2433.3
d Of96  R*=4.449 Sa1=0.2602 Q0=  420.50 Qmin= 117.72 Qmax= 296.65 f=1.000 fmax=0.705 utop=1.121 Δ/h max=0.00143@1 OK M0=3303.2
d DS117 R*=4.449 Sa1=0.2616 Q0=  422.78 Qmin= 117.72 Qmax= 296.65 f=1.000 fmax=0.702 utop=1.127 Δ/h max=0.00143@1 OK M0=3321.6
d 2026  R*=4.449 Sa1=0.3122 Q0=  504.60 Qmin= 141.26 Qmax= 296.65 f=1.000 fmax=0.588 utop=1.345 Δ/h max=0.00171@1 OK M0=3963.8

## B4 (h = 5,0; 3,5; 3,5)  T=[0.7714 0.2181 0.1355]
a Of96  R*=10.062 Sa1=0.0348 Q0=   60.54 Qmin= 117.72 Qmax= 222.49 f=1.945 fmax=1.000 utop=0.578 Δ/h max=0.00163@1 OK M0=537.6
a DS117 R*=10.062 Sa1=0.0403 Q0=   70.13 Qmin= 117.72 Qmax= 222.49 f=1.679 fmax=1.000 utop=0.669 Δ/h max=0.00163@1 OK M0=622.6
a 2026  R*=10.062 Sa1=0.0313 Q0=   54.48 Qmin= 105.95 Qmax= 222.49 f=1.945 fmax=1.000 utop=0.520 Δ/h max=0.00147@1 OK M0=483.8
b Of96  R*=8.704 Sa1=0.0499 Q0=   86.75 Qmin= 117.72 Qmax= 247.21 f=1.357 fmax=1.000 utop=0.828 Δ/h max=0.00163@1 OK M0=770.1
b DS117 R*=8.704 Sa1=0.0757 Q0=  131.44 Qmin= 117.72 Qmax= 247.21 f=1.000 fmax=1.000 utop=1.255 Δ/h max=0.00182@1 OK M0=1165.9
b 2026  R*=8.704 Sa1=0.0499 Q0=   86.75 Qmin= 117.72 Qmax= 247.21 f=1.357 fmax=1.000 utop=0.828 Δ/h max=0.00163@1 OK M0=770.1
c Of96  R*=6.315 Sa1=0.1707 Q0=  296.49 Qmin= 117.72 Qmax= 296.65 f=1.000 fmax=1.000 utop=2.831 Δ/h max=0.00411@1 NO M0=2628.9
c DS117 R*=6.315 Sa1=0.1706 Q0=  296.35 Qmin= 117.72 Qmax= 296.65 f=1.000 fmax=1.000 utop=2.830 Δ/h max=0.00411@1 NO M0=2627.6
c 2026  R*=8.005 Sa1=0.0890 Q0=  154.66 Qmin= 123.61 Qmax= 259.57 f=1.000 fmax=1.000 utop=1.477 Δ/h max=0.00214@1 NO M0=1371.7
d Of96  R*=6.315 Sa1=0.1707 Q0=  296.49 Qmin= 117.72 Qmax= 296.65 f=1.000 fmax=1.000 utop=2.831 Δ/h max=0.00411@1 NO M0=2628.9
d DS117 R*=6.315 Sa1=0.1706 Q0=  296.35 Qmin= 117.72 Qmax= 296.65 f=1.000 fmax=1.000 utop=2.830 Δ/h max=0.00411@1 NO M0=2627.6
d 2026  R*=6.315 Sa1=0.2049 Q0=  355.78 Qmin= 141.26 Qmax= 296.65 f=1.000 fmax=0.834 utop=3.397 Δ/h max=0.00493@1 NO M0=3154.6
```

---

## Anexo 2. Script independiente (`verif.py`)

Requiere Python 3 con numpy y scipy. Se ejecuta con `python verif.py A_2pisos B1_N1 …`.

```python
"""Verificación independiente – Tarea 3 Ingeniería Sísmica (parte 2).
Escrito sin leer programa.html. Valores normativos: parametros_normativos.md.
Unidades: kN, m, t (1 t = 1 kN s²/m); desplazamientos en cm.
"""
import numpy as np
from scipy.linalg import eigh

g = 9.81  # m/s²

# ---------------- Parámetros normativos (parametros_normativos.md) ----------------
A0_ZONA = {1: 0.20, 2: 0.30, 3: 0.40}                 # fila 1.1/1.2/1.3 [g]
Z_ZONA = {1: 0.50, 2: 0.75, 3: 1.00}                  # fila 1.2 (D.S.117)
I_CAT = {"I": 0.6, "II": 1.0, "III": 1.2, "IV": 1.2}  # filas 2.1–2.3
R, R0 = 7, 11                                         # filas 5.1–5.3

# Of.96 Tabla 6.3 (fila 3.1): S, T0, T', n, p
OF96 = {"I": (0.90, 0.15, 0.20, 1.00, 2.0), "II": (1.00, 0.30, 0.35, 1.33, 1.5),
        "III": (1.20, 0.75, 0.85, 1.80, 1.0)}
# NCh433:2026 Tabla 8 (fila 3.3)
N2026 = {"A": (0.90, 0.15, 0.20, 1.00, 2.0), "B": (1.00, 0.30, 0.35, 1.33, 1.5),
         "C": (1.05, 0.40, 0.45, 1.40, 1.6), "D": (1.20, 0.75, 0.85, 1.80, 1.0)}
# D.S.117 Art.14 (fila 3.2): tabla 1 (S,T0,T',n) y tabla 2 (Ta,Tb,Tc,Td,aAA,aVV,aDD,p)
DS117_1 = {"I": (0.90, 0.15, 0.20, 0.85), "II": (1.00, 0.30, 0.35, 0.70), "III": (1.20, 0.75, 0.85, 0.80)}
DS117_2 = {"I": (0, 0.13, 0.22, 2.53, 1087, 51.5, 25.0, 0.8),
           "II": (0, 0.20, 0.32, 2.02, 1099, 88.0, 37.5, 0.6),
           "III": (0, 0.37, 0.68, 1.75, 1142, 144.0, 50.0, 0.6)}
CASO = {"a": ("I", "I", "A"), "b": ("II", "II", "B"), "c": ("III", "III", "C"), "d": ("III", "III", "D")}


def alpha(T, T0, p):  # ec. 6-9 Of.96 / ec. 9 2026
    r = T / T0
    return (1 + 4.5 * r**p) / (1 + r**3)


def Rstar(Ts, T0):  # ec. 6-10 / ec.10 / ec.10
    return 1 + Ts / (0.10 * T0 + Ts / R0)


def Sae_ds117(T, suelo, zona):  # [cm/s²], figura Art.13 + A6
    Ta, Tb, Tc, Td, aA, aV, aD, p = DS117_2[suelo]
    Z = Z_ZONA[zona]; aA, aV, aD = aA * Z, aV * Z, aD * Z
    A0 = A0_ZONA[zona] * 981
    if T <= Tb:
        return A0 + (aA - A0) * (T - Ta) / (Tb - Ta)
    if T <= Tc:
        return aA
    if T <= Td:
        return 2 * np.pi / T**p * aV
    return 4 * np.pi**2 / T**2 * aD


def Cd_2026(T, s):  # Tabla 10 (fila 3.4)
    if s == "A":
        return 1.0 if T <= 0.23 else (-0.055*T**2 + 0.36*T + 0.92 if T <= 2.52 else 0.08*T**2 - 0.9*T + 3.24)
    if s == "B":
        return 1.0 if T <= 0.47 else (0.95*T + 0.55 if T <= 2.02 else 0.065*T**2 - 0.75*T + 3.72)
    if s == "C":
        return 1.0 if T <= 0.65 else (0.57*T + 0.63 if T <= 2.02 else 0.055*T**2 - 0.63*T + 2.83)
    if s == "D":
        return 1.0 if T <= 0.90 else (1.1*T if T <= 1.75 else 1.93)


# ---------------- Modelo y análisis modal ----------------
def modelo(G, a_cm, h, n, m, beta=1.0):
    h, n, m = map(lambda v: np.asarray(v, float), (h, n, m))
    N = len(m)
    fc = float(G)                       # NCh170 Tabla 1: GXX -> f'c = XX MPa
    Ec = 4700 * np.sqrt(fc) * 1000      # kPa
    a = a_cm / 100
    I = beta * a**4 / 12
    k = n * 12 * Ec * I / h**3
    K = np.zeros((N, N))
    for i in range(N):
        K[i, i] += k[i]
        if i + 1 < N:
            K[i, i] += k[i + 1]; K[i, i+1] = K[i+1, i] = -k[i + 1]
    M = np.diag(m)
    w2, Phi = eigh(K, M)                # Phi ya sale con Phi^T M Phi = I
    for j in range(N):                  # signo: techo positivo
        if Phi[-1, j] < 0: Phi[:, j] *= -1
    w = np.sqrt(w2)
    Gam = Phi.T @ M @ np.ones(N)
    Mst = Gam**2
    return dict(N=N, fc=fc, Ec=Ec, I=I, k=k, K=K, M=M, m=m, h=h, w=w, f=w/2/np.pi, T=2*np.pi/w,
                Phi=Phi, Gam=Gam, Mst=Mst, chkM=Phi.T@M@Phi, chkK=Phi.T@K@Phi)


# ---------------- Espectral + combinación ----------------
def espectral(md, norma, caso, zona=3, cat="II"):
    T = md["T"]; Ts = T[np.argmax(md["Mst"])]
    I = I_CAT[cat]; A0 = A0_ZONA[zona]
    s96, s117, s26 = CASO[caso]
    if norma == "Of96":
        S, T0, Tp, nn, p = OF96[s96]
        al = alpha(T, T0, p); Rs = Rstar(Ts, T0)
        Sa = I * A0 * al / Rs; Sde = None
        Qmin_c = I * A0 / 6; Cmax = 0.35 * S * A0; forma = al
    elif norma == "2026":
        S, T0, Tp, nn, p = N2026[s26]
        al = alpha(T, T0, p); Rs = Rstar(Ts, T0)
        Sa = I * S * A0 * al / Rs
        Sde = np.array([t**2/(4*np.pi**2) * a_ * A0*981 * Cd_2026(t, s26) for t, a_ in zip(T, al)])  # cm
        Qmin_c = I * S * A0 / 6; Cmax = 0.35 * S * A0; forma = al
    else:  # DS117
        S, T0, Tp, nn = DS117_1[s117]
        Rs = Rstar(Ts, T0)
        Sae = np.array([Sae_ds117(t, s117, zona) for t in T])  # cm/s²
        Sa = Sae / (Rs / I) / 981          # [g]
        Sde = T**2 / (4*np.pi**2) * Sae    # cm
        Qmin_c = I * A0 / 6; Cmax = 0.35 * S * A0; forma = Sae
    Sd = Sa * g * T**2 / (4*np.pi**2)      # m (reducido, decisión A7)
    Phi, Gam, M, m, h = md["Phi"], md["Gam"], md["M"], md["m"], md["h"]
    U = Phi * (Gam * Sd)                   # u_n (m), columnas = modos
    F = M @ U * md["w"]**2                 # = K U
    D = np.vstack([U[0], np.diff(U, axis=0)])
    V = np.cumsum(F[::-1], axis=0)[::-1]   # corte de piso (piso i = suma desde i hasta techo)
    z = np.cumsum(h)
    M0n = (F * z[:, None]).sum(0)
    srss = lambda X: np.sqrt((X**2).sum(1))
    P = m.sum() * g
    Q0 = np.sqrt((V[0]**2).sum()); Q0abs = np.abs(V[0]).sum()
    Qmin = Qmin_c * P                      # Qmin_c ya incluye I (y S solo en 2026)
    Qmax = I * Cmax * P
    fesc = max(1.0, Qmin / Q0)
    u = srss(U)                            # desplazamientos ya combinados
    d = np.abs(np.diff(np.r_[0, u]))       # deriva |ui - ui-1| (decisión del grupo, 27-12-2026)
    d_modal = srss(D)                      # solo para comparar (sección C.6)
    drift = d * fesc
    return dict(Ts=Ts, Rs=Rs, S=S, T0=T0, forma=forma, Sa=Sa, Sd_cm=Sd*100, Sde=Sde,
                u=u*100, d=d*100, dh=d/h, dh_modal=d_modal*fesc/h, F=srss(F), V=srss(V), Q0=Q0, P=P,
                Q0P=Q0/P, M0=np.sqrt((M0n**2).sum()), Q0abs=Q0abs, utop_abs=np.abs(U[-1]).sum()*100,
                Qmin=Qmin, Qmax=Qmax, fesc=fesc, dh_esc=drift/h, cumple=bool((drift/h <= 0.002).all()),
                Vn=V, Un=U, Fn=F)


def imprime(md, titulo):
    np.set_printoptions(precision=5, suppress=True, linewidth=150)
    print(f"\n===== {titulo} =====")
    print("f'c=", md["fc"], "MPa  Ec=", md["Ec"]/1000, "MPa  I=", md["I"], "m4")
    print("k [kN/m]=", md["k"])
    print("w=", md["w"], "\nf=", md["f"], "\nT=", md["T"])
    print("Phi=\n", md["Phi"])
    print("Gamma=", md["Gam"], "\nM*=", md["Mst"], " suma=", md["Mst"].sum(), " Σm=", md["m"].sum())
    print("%acum=", np.cumsum(md["Mst"])/md["m"].sum()*100)
    print("max|PhiTMPhi-I|=", np.abs(md["chkM"]-np.eye(md["N"])).max(),
          " max|PhiTKPhi-diag(w2)|=", np.abs(md["chkK"]-np.diag(md["w"]**2)).max())


def imprime_esp(r, nombre):
    print(f"-- {nombre}: T*={r['Ts']:.4f} R*={r['Rs']:.4f} S={r['S']} T0={r['T0']}")
    print("  forma=", r["forma"], "\n  Sa[g]=", r["Sa"], "\n  Sd[cm]=", r["Sd_cm"])
    if r["Sde"] is not None: print("  Sde elástico [cm]=", r["Sde"])
    print("  u[cm]=", r["u"], "\n  Δ[cm]=", r["d"], " Δ/h=", r["dh"])
    print("  F[kN]=", r["F"], "\n  V[kN]=", r["V"])
    print(f"  Q0={r['Q0']:.2f} kN Q0/P={r['Q0P']:.5f} M0={r['M0']:.2f} Q0abs={r['Q0abs']:.2f} utop_abs={r['utop_abs']:.4f}cm")
    print(f"  P={r['P']:.2f} Qmin={r['Qmin']:.2f} Qmax={r['Qmax']:.2f} f_esc={r['fesc']:.4f} Δ/h esc={r['dh_esc']} cumple={r['cumple']}")


if __name__ == "__main__":
    casos = {
        "A_2pisos": dict(G=25, a_cm=40, h=[3.5]*2, n=[3]*2, m=[60]*2),
        "B1_N1": dict(G=25, a_cm=40, h=[3.5], n=[3], m=[60]),
        "B2_N10": dict(G=25, a_cm=40, h=[3.5]*10, n=[3]*10, m=[60]*10),
        "B3a_N3_uniforme": dict(G=25, a_cm=40, h=[3.5]*3, n=[3]*3, m=[60]*3),
        "B3b_N3_n633": dict(G=25, a_cm=40, h=[3.5]*3, n=[6, 3, 3], m=[60]*3),
        "B3c_N3_n666": dict(G=25, a_cm=40, h=[3.5]*3, n=[6]*3, m=[60]*3),
        "B4_N3_h533": dict(G=25, a_cm=40, h=[5.0, 3.5, 3.5], n=[3]*3, m=[60]*3),
    }
    import sys
    sel = sys.argv[1:] or list(casos)
    for nom in sel:
        md = modelo(**casos[nom]); imprime(md, nom)
        for caso in ("a", "b", "c", "d"):
            print(f" >> suelo caso {caso}, zona 3, cat II")
            for nm in ("Of96", "DS117", "2026"):
                imprime_esp(espectral(md, nm, caso), nm)
```
