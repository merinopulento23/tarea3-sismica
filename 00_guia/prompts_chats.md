# Prompts de los 4 chats

Orden: Chat 1 → Chat 2 → Chat 3 → Chat 4. Cada chat lee lo que guardó el anterior en el proyecto.

Al cerrar los chats 1, 2 y 3, pedir además:
> Agrega a 40_bitacora_ia.md los errores de la IA que detectamos en este chat, con qué dijo, el valor correcto con su cita, cómo se detectó y cómo se corrigió.

---

## Chat 1 – Parámetros normativos

```
Estamos haciendo la Tarea 3 de Ingeniería Sísmica (enunciado en el proyecto, 00_enunciado.pdf): un programa de análisis modal espectral para un edificio plano de marcos de hormigón armado, de N pisos, según NCh433 Of.96, D.S. N°117 y NCh433:2026.

En este chat SOLO vamos a armar la base normativa del programa. Reglas estrictas:
- Usa únicamente los PDF de normas que están en el proyecto. No uses tu memoria para ningún valor.
- Cada valor debe ir con norma, artículo o tabla y página. Si no lo encuentras en los PDF, escribe "NO ENCONTRADO" y no lo inventes.
- No mezcles versiones: cada valor pertenece a una sola norma. Si un parámetro cambia entre normas, indícalo explícitamente.

Necesito, para cada una de las tres normas sísmicas:
1. A0 por zona sísmica (1, 2, 3).
2. Coeficiente de importancia I por categoría de ocupación (I a IV), con la equivalencia de categorías si la norma las nombra distinto.
3. Parámetros de suelo para los casos a–d (Of.96 y D.S. N°117: suelos I, II, III; NCh433:2026: suelos A, B, C, D), por ejemplo S, T0, T', n, p, o los que use cada norma.
4. Expresión completa del espectro de diseño Sa(Tn) y del factor de amplificación α.
5. R y R0 para marcos de hormigón armado (dar el nombre exacto del sistema estructural en la tabla de la norma).
6. Fórmula de R* (incluyendo de qué T* y de qué peso depende) y cualquier límite o tope que tenga.
7. Definición del desplazamiento espectral: Sd en Of.96; Sde en D.S. N°117 y NCh433:2026, con su fórmula exacta y factores (por ejemplo Cd o similares).
8. Corte basal mínimo y máximo: fórmula, cláusula y regla de escalamiento de la respuesta cuando no se cumple.
9. Límites de deformación de entrepiso para este sistema estructural, y qué desplazamiento se usa para verificarlos (reducido, amplificado, en el centro de masas, etc.).
10. Método de combinación modal que exige cada norma (SRSS, CQC) y el criterio de número de modos (90 % de masa).

Y de las normas de hormigón:
11. NCh170:2016: tabla de grados G → f'c (todos los grados).
12. NCh430 y D.S. N°60: expresión del módulo de elasticidad Ec y si corresponde a Ec = 4700 √f'c (MPa). Cita exacta.

Entrega:
- Una tabla en markdown con las columnas: Parámetro | Norma | Artículo/Tabla | Página | Valor o fórmula | Observaciones.
- Una sección de "Diferencias entre normas" y otra de "Ambigüedades o dudas" con lo que tengamos que decidir como grupo.
- Al final, guarda todo como documento del proyecto con el nombre 10_parametros_normativos.md.

Después de entregar la tabla, revisa tú mismo cada fila contra el PDF y marca cualquier valor que hayas corregido en esa revisión. Esas correcciones las vamos a usar en la bitácora de IA.
```

---

## Chat 2 – Programa

```
Estamos haciendo la Tarea 3 de Ingeniería Sísmica (enunciado en el proyecto). Lee el enunciado completo y el documento 10_parametros_normativos.md antes de empezar.

Objetivo: construir un único archivo HTML con JavaScript (20_programa.html) que haga el análisis modal espectral pedido en la parte 1 del enunciado.

Reglas:
- TODO valor normativo debe salir de 10_parametros_normativos.md. Si necesitas un valor que no está ahí, detente y pregúntame; no lo inventes.
- Un solo archivo, sin librerías externas ni CDN (el día de la entrega puede no haber internet). Los gráficos se hacen con SVG o canvas propios.
- Unidades: kN, m, t (1 t = 1 kN·s²/m). Desplazamientos en cm. Dimensión a en cm en la entrada.
- Debe ser usable por alguien que no sabe programar: formulario claro, valores por defecto y mensajes de error comprensibles.

Modelo: ki = ni · 12 Ec I / hi³, con I = β a⁴/12, β = 1,0 por defecto (modificable), Ec = 4700 √f'c, f'c según el grado G. M diagonal y K tridiagonal de corte. N desde 1 hasta al menos 10.

Construyámoslo en etapas. Al final de cada etapa entrégame el archivo completo y un caso de prueba para revisar antes de seguir:
1. Formulario + validación (vectores de largo distinto a N, negativos, grados inexistentes, N fuera de rango).
2. Propiedades (f'c, Ec, I, ki, M, K, masa total, P) + análisis modal: resolver K φ = ω² M φ (por ejemplo con transformación de Cholesky + Jacobi), Φ normalizada con ΦᵀMΦ = I, ω, f, T, Γn, M*n, % acumulado, T* y advertencia si no se llega al 90 %. Comprobaciones internas visibles: ΦᵀMΦ = I, ΦᵀKΦ = Ω, ΣM*n = Σmi.
3. Espectros por norma (una, varias o todas): zona, A0, suelo, I, R, R0, T*, R*, y para cada modo α, Sa(Tn) [g] y Sd o Sde [cm].
4. Respuesta: zi max = Γi Sd,i; desplazamiento por piso, deriva [cm y Δ/h], fuerzas, cortes, Q0, Q0/P, M0 por SRSS; Q0 y techo también con ABSSUM como referencia.
5. Verificaciones normativas: Qmin/Qmax con la cláusula, factor de escalamiento si corresponde, derivas contra el límite de cada norma con el desplazamiento que exige cada una, y mensaje "CUMPLE" / "NO CUMPLE".
6. Gráficos: espectros con los Tn marcados, formas modales y perfiles de desplazamiento, deriva y corte.
7. Exportación de todas las tablas a CSV, con las unidades en los encabezados.
8. Tabla de trazabilidad normativa (parámetro, valor, norma, artículo/tabla) y memoria de cálculo paso a paso de un modo y de un piso que el usuario elija, con los valores reemplazados.

Al terminar cada etapa, lista los supuestos que tomaste. Cuando el programa esté completo, guárdalo como documento del proyecto con el nombre 20_programa.html.
```

---

## Chat 3 – Verificación independiente

```
Estamos haciendo la Tarea 3 de Ingeniería Sísmica (enunciado en el proyecto). En este chat hacemos la verificación independiente de la parte 2. Usa el enunciado y 10_parametros_normativos.md. NO leas el código de 20_programa.html: la verificación debe ser independiente del programa. Yo te voy a pegar o subir los resultados que entrega el programa (CSV o capturas).

Necesito:

A) Caso analítico de 2 pisos (a, h y n iguales en ambos pisos, m1 = m2 = m):
- Deducción a mano y paso a paso de ω1 = 0,618 √(k/m) y ω2 = 1,618 √(k/m), con las formas modales.
- Un caso numérico concreto (propón G, a, h, n, m) resuelto de forma independiente: k, ω, T, Φ normalizada, Γ, M*, y comprobar ΣM*n = Σmi, ΦᵀMΦ = I y ΦᵀKΦ = Ω.
- Para ese mismo caso, Sa, Sd/Sde, desplazamientos, cortes y Q0 para cada norma, calculados a mano con los valores de 10_parametros_normativos.md, mostrando cada reemplazo.

B) Casos límite: define datos para N = 1, N = 10, número de columnas distinto por piso y pisos de altura distinta. Para cada uno, explica qué se espera físicamente (por ejemplo: N = 1 debe coincidir con un sistema de 1 GDL; un piso más blando concentra la deriva; con más columnas aumenta ω, etc.) y calcula con código independiente (Python/numpy) los valores clave.

C) Cuando te entregue los resultados del programa, arma tablas comparativas Valor independiente | Programa | Error % para cada caso, y dime si hay discrepancias y su causa probable.

Si encuentras un error en el programa o en un valor normativo, descríbelo con precisión (qué valor, cuánto debería ser, de dónde sale) para anotarlo en la bitácora.

Al final, guarda todo como documento del proyecto con el nombre 30_verificacion.md.
```

---

## Chat 4 – Informe, manual y bitácora

```
Estamos haciendo la Tarea 3 de Ingeniería Sísmica. Lee el enunciado y los documentos del proyecto: 10_parametros_normativos.md, 20_programa.html, 30_verificacion.md y 40_bitacora_ia.md.

Necesito redactar los entregables:

1. Informe (se entregará en PDF), con esta estructura:
   - Introducción y objetivo.
   - Modelo estructural y supuestos (rigidez de piso, β, Ec, unidades).
   - Base normativa: resumen de los parámetros por norma con su cita (artículo/tabla), incluyendo la verificación de Ec = 4700 √f'c y de G → f'c según NCh170, NCh430 y D.S. N°60.
   - Descripción del programa (flujo de cálculo, combinación modal, verificaciones).
   - Verificaciones de la parte 2: caso analítico de 2 pisos con su deducción, comprobaciones internas y casos límite, con tablas comparativas y su discusión física.
   - Comparación entre normas para un mismo edificio (corte basal, derivas, cumple/no cumple) y comentario de las diferencias.
   - Conclusiones.
   - Anexo: bitácora de uso de IA.

2. Manual de uso de UNA página para alguien que no sabe programar: cómo abrir el programa, qué datos ingresar (con unidades), cómo leer los resultados y exportar, y qué significan los mensajes de error.

3. Bitácora de IA, completa a partir de 40_bitacora_ia.md: herramienta y versión, prompts principales de cada etapa y al menos tres errores o invenciones de la IA, cada uno con: qué dijo la IA, cuál era el valor correcto con su cita, cómo lo detectamos y cómo lo corregimos.

Usa solo información que esté en los documentos del proyecto. Si falta algo (por ejemplo, resultados de un caso), indícalo con [FALTA: ...] en vez de inventarlo. Redacta en español técnico, en tercera persona.
```
