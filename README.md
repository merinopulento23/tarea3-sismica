# Tarea 3 – Ingeniería Sísmica: análisis modal espectral

Programa de análisis modal espectral para un edificio plano de marcos de hormigón armado de N pisos, según NCh433 Of.96, D.S. N°117 y NCh433:2026.

**Entrega: 05 de enero de 2027, 08:30.**

## Cómo usar el programa

En línea: https://merinopulento23.github.io/tarea3-sismica/02_programa/programa.html

Sin internet: abrir `02_programa/programa.html` con doble clic (Chrome, Edge o Firefox). Es un solo archivo HTML + JavaScript, sin librerías y sin internet.

## Estado (27-12-2026)

- Se trabaja solo en la rama **`diseno`**, que une los cálculos de `programa`, las citas de `normas` y el diseño nuevo. A `main` entra solo lo que apruebe la revisión.
- N va de 1 a 15 pisos. La deriva es |uᵢ − uᵢ₋₁| con los desplazamientos ya combinados por SRSS (decisión del grupo).
- Falta: revisión manual del grupo, informe en PDF, manual de una página y bitácora final.

## Qué hay en el repositorio

| Ruta | Contenido |
|---|---|
| `02_programa/programa.html` | **Versión vigente del programa.** Es el archivo que se edita. |
| `02_programa/versiones/` | Copias congeladas de cada etapa (v1 a v8). No se editan: son historial y evidencia para la bitácora. |
| `02_programa/resumen_chat2_programa.md` | Qué hace el programa, decisiones tomadas y **valores de referencia** para comprobar que sigue calculando bien. |
| `parametros_normativos.md` | Base normativa: cada valor con su norma, artículo/tabla y página. Todo valor del código sale de aquí. |
| `03_verificacion/verificacion.md` | Verificación independiente: caso de 2 pisos, casos límite, comparación con el programa y método de deriva (C.6). |
| `03_verificacion/pendientes_revision_programa.md` | Lista de revisión manual antes de entregar. |
| `05_bitacora/` | Bitácora de uso de IA y evidencia. |
| `00_guia/` | Prompts usados en cada chat e instrucciones del proyecto. |
| `Tarea_3_Enunciado.pdf` | Enunciado. |

Los PDF de las normas **no** están en el repositorio (derechos de autor del INN). Cada integrante los tiene en su carpeta local `01_normas/`, que está ignorada por `.gitignore`.

## Reglas para editar `programa.html`

1. **Antes de editar, bajar los cambios** (`git pull` o "Fetch/Pull" en GitHub Desktop), para no trabajar sobre una versión vieja.
2. Todo valor normativo del código (bloques `NORMA`, `DATOS_NORMA` y `VERIF_NORMA`) debe estar respaldado en `parametros_normativos.md`. Si se cambia un valor, se actualiza también ese documento.
3. **Después de cualquier cambio, comprobar los casos de referencia** de `02_programa/resumen_chat2_programa.md`, sección 6 (ejemplo de 5 pisos, caso de 2 pisos y caso con Q0 < Qmín). Si un cambio "visual" mueve un número, algo se rompió.
4. Hacer commits pequeños con un mensaje que diga qué se cambió (por ejemplo: "Ajusta texto de ayuda del campo a").
5. Si se detecta un error de la IA, anotarlo en `05_bitacora/bitacora_ia.md`.
6. Avisarse por chat antes de hacer cambios grandes en la misma parte del código, para evitar conflictos.

## Flujo básico con Git

```
git checkout diseno           # trabajar en la rama diseno
git pull                      # bajar lo último
# ... editar 02_programa/programa.html ...
git add 02_programa/programa.html
git commit -m "Describe el cambio"
git push                      # subir
```

Sin terminal: con **GitHub Desktop** (https://desktop.github.com) se hace lo mismo con botones (Fetch/Pull → Commit → Push).
