# Metodología y decisiones

Esta página cuenta cómo se corrigió MINGOL y cómo se registró cada respuesta que dio forma al compilador. Lo que el compilador hace se explica en las otras páginas. Aquí está el **por qué**: qué pregunta apareció, quién la contestó y dónde quedó escrita.

## Cómo se trabajó

El código no se corrigió de una sola vez. El trabajo se dividió en partes (los errores críticos, cinco áreas y los pendientes que quedaron después), y cada parte fue una **spec**: un conjunto de documentos de trabajo con el análisis del defecto (`bugfix.md`), el diseño (`design.md`) y las tareas (`tasks.md`). Esos documentos viven en la carpeta `.kiro/`, que no se versiona. Por eso las decisiones se copiaron al repositorio, en [`DECISIONS.md`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/DECISIONS.md#catalogo-que-es) y en `docs/decisiones/`.

Cada spec siguió el mismo ciclo:

```mermaid
flowchart TD
    A["Diagnóstico ejecutado<br/>(programas de prueba sobre el código sin arreglar)"] --> B["Preguntas al usuario, de a una"]
    B --> C["Decisiones con código<br/>(S1, M10, DT3…)"]
    C --> D["Diseño (design.md)"]
    D --> E["Tareas (tasks.md)"]
    E --> F{"Revisión del usuario"}
    F -- "cambios" --> D
    F -- "visto bueno" --> G["Ejecución de las tareas"]
    G --> H["Verificación<br/>(compilar y correr los arneses)"]
    H --> I["Commit, solo cuando el usuario lo pide"]
```

- **Diagnóstico:** antes de cambiar nada se ejecutaba el compilador sobre programas chicos que mostraran el defecto. Por ejemplo, el pendiente 12 se diagnosticó sobre el commit `6d2a6ea` con seis programas, `e1` a `e6` ([cierres-tras-linea.md](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/cierres-tras-linea.md#pendiente-12)).
- **Preguntas y decisiones:** lo que los requerimientos no fijaban se preguntaba al usuario, una pregunta por vez. Cada respuesta recibía un código. En el pendiente 12 fueron diez preguntas de diseño, `DT1` a `DT10`.
- **Diseño y tareas:** el diseño dice qué cambia en el código; las tareas, en qué orden y cómo se comprueba. Las **reglas de ejecución** (`R1`, `R2`…) salen de `tasks.md`: por ejemplo, compilar con `ant compile` y buscar `BUILD SUCCESSFUL` ([R2 de críticos](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/criticos.md#criticos-r2)) y no hacer commits durante la ejecución ([R4 de críticos](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/criticos.md#criticos-r4)).
- **Verificación:** cada cambio se comprobó con los arneses de prueba, que se describen en [[Desarrollo y pruebas|Desarrollo-y-pruebas]].

## Historia por áreas

Las partes van en el orden en que se trabajaron, con el commit que publicó cada una (según el [índice por área](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/DECISIONS.md#catalogo-indice) de `DECISIONS.md`).

| Orden | Parte | Spec | Commit | Documento |
| --- | --- | --- | --- | --- |
| 0 | Decisiones generales, arreglos originales y pendientes sin spec | steering | arreglos en `0a3753b` | [generales.md](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#generales) |
| 1 | Errores críticos | `mingol-criticos-fix` | `0a3753b` | [criticos.md](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/criticos.md#criticos) |
| 2 | Área 1: archivo de errores | `mingol-archivo-errores-fix` | `0a3753b` | [archivo-errores.md](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/archivo-errores.md#archivo-errores) |
| 3 | Área 2: análisis léxico | `mingol-lexico-fix` | `24f9001` | [lexico.md](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/lexico.md#lexico) |
| 4 | Área 3: análisis sintáctico | `mingol-sintaxis-fix` | `674583b` | [sintaxis.md](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#sintaxis) |
| 5 | Área 4: evaluación semántica | `mingol-semantica-fix` | `0136e1b` | [semantica.md](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/semantica.md#semantica) |
| 6 | Área 5: entrada y ejecución | `mingol-entrada-ejecucion-fix` | `195dcfb` + `eaa5c0f` | [entrada-ejecucion.md](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/entrada-ejecucion.md#entrada-ejecucion) |
| 7 | Pendiente 1: comentarios `CO:` y `COMMENT:` | `mingol-comentarios-arnes` | `df34c72` | [comentarios-arnes.md](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/comentarios-arnes.md#comentarios-arnes) |
| 8 | Pendiente 2: cierres pegados a un comando | `mingol-cierres-linea-fix` | `a251e7c` | [cierres-linea.md](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/cierres-linea.md#cierres-linea) |
| 9 | Pendiente 3: palabras de MINGOL en posición de comando | `mingol-palabras-comando-fix` | `6d2a6ea` | [palabras-comando.md](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/palabras-comando.md#palabras-comando) |
| 10 | Pendiente 12: lo que sigue a `BEGIN`, etiqueta, `ELSE` o ALGOL | `mingol-cierres-tras-linea-fix` | `c94a54c` | [cierres-tras-linea.md](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/cierres-tras-linea.md#cierres-tras-linea) |
| 11 | Pendientes 8 y 9: modos obsoletos de los arneses | `mingol-arneses-limpieza` | `0d3ad25` | [arneses-limpieza.md](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/arneses-limpieza.md#arneses-limpieza) |
| 12 | Limpieza de avisos del IDE y de `javac` | `mingol-avisos-limpieza` | `447d8d5` | [avisos-limpieza.md](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/avisos-limpieza.md#avisos-limpieza) |

Algunas notas sobre la tabla:

- Los errores críticos y el área 1 salieron en el mismo commit. El área 1 se trabajó primero entre las áreas porque todas las demás se verifican leyendo el archivo de errores.
- El área 5 tiene dos commits: `eaa5c0f` ajustó un arnés después de que la integración continua fallara en un caso de dispositivos de Windows.
- Los pendientes son los puntos que quedaron abiertos al cerrar las cinco áreas (numerados del 1 al 12). Los que no tuvieron spec propia están en la sección de [pendientes](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#pendientes) de `generales.md`; varios se cerraron como límites aceptados, sin cambio de código.
- Las dos limpiezas finales no cambian el comportamiento del compilador: la de arneses solo toca código de pruebas y la de avisos solo la calidad del código Java.

## Qué es una decisión

Los requerimientos dicen qué tiene que aceptar y qué tiene que rechazar MINGOL, pero no cubren todos los casos. ¿Qué código lleva un error nuevo? ¿Qué pasa con lo que sigue a un `FI` en la misma línea? ¿Un `GOTO` puede saltar hacia adelante? Cada vez que apareció una pregunta así, el usuario la contestó y la respuesta quedó registrada con un código. Eso es una **decisión**: una regla, aclaración o elección con nombre propio que explica por qué el compilador hace lo que hace.

`DECISIONS.md` distingue tres clases de entradas:

- **Decisiones de comportamiento:** fijan lo que el compilador informa. Por ejemplo [S9](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#s9): un comando en la línea de `THEN` o `DO` da un solo error y el resto se analiza como cuerpo.
- **Decisiones de código y de proceso:** qué se borra, qué se conserva y cómo se prueba. Por ejemplo [DS5](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#ds5).
- **Reglas de ejecución** (`R1`–`R10`): las reglas que cada spec se fijó para su propio trabajo.

Cada entrada describe lo que el compilador hace hoy. Cuando una decisión posterior cambió una anterior, el índice lo indica en su columna "Relaciones". La explicación completa está en [Qué es una decisión](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/DECISIONS.md#catalogo-que-es).

## Cómo leer los códigos

El prefijo de un código dice de qué parte viene la decisión y en qué documento se explica. Algunos ejemplos:

| Prefijo | De dónde viene |
| --- | --- |
| `decisión n` | Las siete decisiones aclaradas por el usuario en los requerimientos |
| `CR` | Errores críticos |
| `D`, `AE` | Área 1, archivo de errores |
| `L` | Área 2, léxico |
| `S`, `DS` | Área 3, sintaxis: `S` del análisis del defecto, `DS` del diseño |
| `M`, `DM` | Área 4, semántica: `M` del análisis del defecto, `DM` del diseño |
| `E`, `DQ`, `DE` | Área 5, entrada y ejecución |
| `C`, `P`/`DC`, `N`/`DN`, `B`/`DT` | Pendientes 1, 2, 3 y 12 |
| `DL`, `Avisos-A…H` | Limpieza de arneses y limpieza de avisos |
| `R` | Reglas de ejecución de cada spec |

La tabla completa, con el documento de cada prefijo, está en [Cómo leer los códigos](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/DECISIONS.md#catalogo-prefijos).

Las reglas `R1`–`R10` se repiten en cada spec con significados distintos. Por eso su ancla lleva siempre el nombre del documento delante: `criticos-r4`, `sintaxis-r9`.

## Cómo seguir un puntero del código

Los comentarios de `src/` y `tests/` citan cada decisión con su código, una frase corta y un **puntero**: la ruta de un documento, relativa a la raíz del repositorio, seguida de `#` y un ancla. Este comentario está en [`src/Parser/Parser.java`, líneas 1287 a 1291](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Parser.java#L1287-L1291):

```java
        // S9 (un comando en la línea de THEN/DO da un solo 202 y el resto es cuerpo;
        // docs/decisiones/sintaxis.md#s9): lo que sigue a THEN en la misma línea es el comienzo del cuerpo
        if (currentToken.getTokenType() == MingolToken.THEN) {
            FinDeCabecera(MingolToken.THEN);
        }
```

Para seguirlo:

1. Tomar la ruta del puntero, `docs/decisiones/sintaxis.md`, y abrirla en GitHub.
2. Agregar el ancla `#s9` a la dirección. El resultado es la [sección de S9](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#s9). GitHub muestra el id como `user-content-s9`, pero resuelve `#s9` igual.
3. En un editor, buscar `id="s9"` dentro del archivo.

El ancla se puede adivinar desde el código: es el código en minúsculas (`DS1` → `ds1`, `M10` → `m10`). Las convenciones completas están en [Cómo usar los punteros del código](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/DECISIONS.md#catalogo-punteros).

## Cifras

`DECISIONS.md` registra **158 decisiones** y **95 reglas de ejecución**: 253 entradas repartidas en 13 documentos.

## Los 13 documentos

- [generales.md](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#generales): las siete decisiones de los requerimientos, los tres arreglos originales, los pendientes sin spec y el glosario de términos.
- [criticos.md](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/criticos.md#criticos): los defectos que hacían abortar o colgar el compilador, y la invocación insegura de `a68g`.
- [archivo-errores.md](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/archivo-errores.md#archivo-errores): cómo se escribe `<Programa>-errores.txt` y cómo se numeran los códigos.
- [lexico.md](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/lexico.md#lexico): el analizador léxico (identificadores, números, textos, comentarios, 80 columnas).
- [sintaxis.md](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#sintaxis): el analizador sintáctico (comandos, secciones, punto y coma, `IF` y `FOR`).
- [semantica.md](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/semantica.md#semantica): la evaluación semántica (variables declaradas, tipos, etiquetas).
- [entrada-ejecucion.md](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/entrada-ejecucion.md#entrada-ejecucion): el nombre del archivo fuente, las salidas, la invocación de `a68g` y el código de salida.
- [comentarios-arnes.md](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/comentarios-arnes.md#comentarios-arnes): pendiente 1, `CO:` y `COMMENT:` abren un comentario.
- [cierres-linea.md](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/cierres-linea.md#cierres-linea): pendiente 2, un `FI`, `OD`, `ELSE` o `END` en la misma línea que un comando.
- [palabras-comando.md](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/palabras-comando.md#palabras-comando): pendiente 3, `newline`, `EQ`…`GE` y `OR` al comienzo de un comando.
- [cierres-tras-linea.md](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/cierres-tras-linea.md#cierres-tras-linea): pendiente 12, lo que sigue a `BEGIN`, a una etiqueta, a un `ELSE` o a una instrucción ALGOL.
- [arneses-limpieza.md](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/arneses-limpieza.md#arneses-limpieza): pendientes 8 y 9, los modos obsoletos que se retiraron de dos arneses.
- [avisos-limpieza.md](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/avisos-limpieza.md#avisos-limpieza): la limpieza de los avisos del editor y de `javac -Xlint:all`, sin cambio de comportamiento.

Los términos de compiladores que usan estos documentos se explican en el [glosario de generales.md](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#glosario) y, más breve, en el [glosario de la wiki](Arquitectura-del-compilador#glosario-breve).
