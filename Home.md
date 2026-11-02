# MINGOL

[![CI](https://github.com/nachosaborio/Mingol/actions/workflows/ci.yml/badge.svg)](https://github.com/nachosaborio/Mingol/actions/workflows/ci.yml)

## Qué es MINGOL

Un **compilador** es un programa que lee el texto de otro programa, comprueba que esté bien escrito y lo traduce o lo prepara para ejecutarlo.

MINGOL es un compilador escrito en Java para un subconjunto simplificado de ALGOL 68. Recibe un archivo de texto con extensión `.MINGOL` y revisa el programa en tres análisis:

- **Léxico:** separa el texto en palabras y símbolos (por ejemplo `suma`, `:=`, `40000`) y revisa cada uno por separado.
- **Sintáctico:** revisa que esas piezas formen comandos con la estructura correcta (el `;` al final, los paréntesis de `read`, el `FI` que cierra un `IF`).
- **Semántico:** revisa el significado: que cada variable esté declarada, que los tipos de una asignación sean compatibles, que la etiqueta de un `GOTO` exista.

Los términos de compiladores que aparecen en la wiki (lexema, token, AST, entorno…) se explican en el [glosario](Arquitectura-del-compilador#glosario-breve).

Al terminar, MINGOL escribe `<Programa>-errores.txt`: una copia del fuente con las líneas numeradas y cada mensaje debajo de la línea donde ocurre. Si el programa no tiene errores (las advertencias se permiten), copia el fuente a `<Programa>.a68` y lo ejecuta con [`a68g`](https://jmvdveer.home.xs4all.nl/en.algol-68-genie.html), el intérprete de ALGOL 68 Genie. Si hay errores, no invoca `a68g`.

Es un proyecto académico del curso 03307 Compiladores de la Universidad Estatal a Distancia (UNED), Costa Rica. Lo que el compilador debe aceptar y rechazar está en los [requerimientos del proyecto](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md).

## Cómo funciona, en un vistazo

```mermaid
flowchart TD
    A["Lectura del fuente .MINGOL"] --> B["Análisis léxico"]
    B --> C["Análisis sintáctico"]
    C --> D["Análisis semántico"]
    D --> E["Escribir &lt;Programa&gt;-errores.txt"]
    E --> F{"¿Hay algún ERROR?"}
    F -- "sí" --> G["Fin con código de salida 1<br/>(no se genera el .a68)"]
    F -- "no" --> H["Copiar el fuente a &lt;Programa&gt;.a68"]
    H --> I["Ejecutar a68g &lt;Programa&gt;.a68<br/>(sale con el código de a68g)"]
```

- **Lectura:** el fuente se lee línea por línea.
- **Léxico, sintáctico y semántico:** se reportan todos los errores de todas las líneas. En cada línea se listan primero los léxicos (códigos 1xx), después los sintácticos (2xx) y al final los semánticos (3xx).
- **Archivo de errores:** se escribe siempre, con o sin errores, en la carpeta desde donde se ejecuta MINGOL.
- **Decisión:** solo un `ERROR` impide la ejecución. Una advertencia (instrucción de ALGOL que MINGOL no soporta) no la impide.
- **Ejecución:** el `.a68` es una copia byte a byte del fuente. El orden es fijo: primero el `-errores.txt`, después la revisión de errores, después el `.a68` y por último `a68g` ([E16](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/entrada-ejecucion.md#e16)).
- **Código de salida:** el número con el que termina el proceso. Con un programa válido es el que devuelve `a68g`; en cualquier fallo de MINGOL es 1 ([E3](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/entrada-ejecucion.md#e3)).

## Un ejemplo de 10 segundos

Este programa, `conerrores.mingol`, tiene cuatro errores de las tres categorías:

```text
BEGIN
INT n, i, suma;
CHAR resp;
read ( n );
suma := 40000;
FOR i FROM 1 BY 1 TO n
DO
suma := suma + i
OD
print ( (n, total) );
resp := n
END
```

MINGOL escribe `conerrores-errores.txt` y termina con código 1, sin ejecutar `a68g`:

```text
00001 BEGIN
00002 INT n, i, suma;
00003 CHAR resp;
00004 read ( n );
00005 suma := 40000;
        ERROR 108: Constante entera fuera de rango [40000].
00006 FOR i FROM 1 BY 1 TO n
00007 DO
00008 suma := suma + i
00009 OD
        ERROR 204: Se esperaba un token de tipo SEMICOLON pero se obtuvo EOL [EOL].
00010 print ( (n, total) );
        ERROR 303: Identificador no encontrado [total].
00011 resp := n
        ERROR 301: Discrepancia de tipos [n].
00012 END
```

- **108 (léxico):** un `INT` va de -32768 a 32767.
- **204 (sintáctico):** la línea que sigue al `OD` no es `END`, `FI`, `OD` ni `ELSE`, así que el `OD` lleva `;`.
- **303 (semántico):** `total` no está declarada.
- **301 (semántico):** a una variable `CHAR` solo se le asignan valores `CHAR`, y `n` es `INT`.

Cada código está explicado, con un ejemplo, en el [[catálogo de errores|Catalogo-de-errores]].

## Guía de lectura

- [[Introducción y uso|Introduccion-y-uso]]: cómo ejecutar el compilador y un recorrido por el lenguaje MINGOL, con un primer programa.
- [[Arquitectura del compilador|Arquitectura-del-compilador]]: cómo está construido por dentro, etapa por etapa, con el glosario de términos.
- [[Catálogo de errores|Catalogo-de-errores]]: cada código de error y la advertencia, con su texto exacto y un ejemplo real.
- [[Desarrollo y pruebas|Desarrollo-y-pruebas]]: cómo compilar el proyecto, qué prueba cada arnés y cómo funciona la integración continua.
- [[Metodología y decisiones|Metodologia-y-decisiones]]: cómo se trabajó por áreas y cómo se registró cada decisión.

## Estado del proyecto

El trabajo está terminado:

- Se corrigieron los errores críticos (cuelgues, excepciones, la invocación de `a68g`) y las cinco áreas: archivo de errores, análisis léxico, análisis sintáctico, análisis semántico, y entrada y ejecución.
- Se cerraron los pendientes que quedaron abiertos tras las áreas: algunos con su propio arreglo y otros como límites aceptados.
- El flujo de GitHub Actions compila con Ant y corre los arneses de prueba en cada push a `main`. Su estado actual es el de la insignia de arriba.

El programa de ejemplo [`proyecto.mingol`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/proyecto.mingol) pasa los tres análisis. Lo único que impide su ejecución son tres textos de más de 30 caracteres (`ERROR 111`), como exige el requisito de constantes de texto.

Esta wiki describe el código del commit `8d8857b3d18850291a9e777e6c53af1bdd35d727`. Todos sus enlaces al repositorio apuntan a ese commit, así que siguen siendo válidos aunque el código cambie después.

> **Sobre las decisiones.** Los requerimientos no cubren todos los casos. Cada vez que apareció una pregunta (qué código lleva un error nuevo, qué pasa con lo que sigue a un `FI` en la misma línea), la respuesta quedó registrada como una decisión con nombre propio. Todas están en el catálogo [`DECISIONS.md`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/DECISIONS.md), y cada comportamiento del compilador se puede seguir hasta una de ellas. Cómo leerlas se explica en [[Metodología y decisiones|Metodologia-y-decisiones]].
