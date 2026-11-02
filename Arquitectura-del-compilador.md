# Arquitectura del compilador

Esta página muestra cómo está construido MINGOL por dentro. Recorre las etapas en el orden en que se ejecutan, con un mismo programa de ejemplo de punta a punta: sus tokens, su árbol sintáctico y lo que hace con él la etapa semántica. Si nunca estudiaste compiladores, empezá por el [glosario breve](#glosario-breve).

Todos los enlaces al código apuntan al commit [`8d8857b`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/README.md), así que las líneas citadas no cambian aunque el repositorio avance. Para usar el compilador sin mirar el código, ver [[Introducción y uso|Introduccion-y-uso]].

<a id="glosario-breve"></a>
## Glosario breve

Cada término tiene una explicación larga, con ejemplos de MINGOL, en el [glosario de `generales.md`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#glosario). Aquí va lo mínimo para seguir esta página.

- **Lexema**: un pedazo del texto fuente con sentido propio (una palabra, un número, un operador). En `x:=3` los lexemas son `x`, `:=` y `3`. Es lo que el archivo de errores muestra entre corchetes. [Más](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-lexema)
- **Token**: un lexema con su clase. `x:=3` da `IDENT [x]   ASSIGN [:=]   INTEGER [3]`: `IDENT`, `ASSIGN` e `INTEGER` son tipos de token. [Más](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-token)
- **`EOL`** (*end of line*): el token que marca cada salto de línea. En MINGOL importa porque la regla del `;` depende de dónde termina cada línea. [Más](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-eol)
- **`EOF`** (*end of file*): el token que marca el fin del archivo. Es uno de los centinelas de MINGOL. [Más](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-centinela)
- **Centinela**: un valor especial que marca un borde o una ausencia, para no preguntar "¿se terminó?" en cada paso. [Más](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-centinela)
- **Analizador léxico (lexer)**: la primera etapa. Recorre el texto carácter por carácter y produce la lista de tokens. Detecta los errores léxicos (1xx). [Más](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-analizador-lexico)
- **Analizador sintáctico (parser)**: la segunda etapa. Comprueba que los tokens estén en un orden permitido y arma el árbol sintáctico. Detecta los errores sintácticos (2xx). [Más](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-parser)
- **Parser de Pratt**: una técnica para analizar expresiones como `a * 2 + 3`, con una función prefija y una infija por tipo de token y una precedencia por operador. [Más](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-parser-pratt)
- **Árbol sintáctico (AST)**: la representación del programa que arma el parser. Cada construcción contiene a otras, y se descarta lo que solo servía para escribir el texto (`;`, paréntesis obligatorios, espacios). [Más](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-ast)
- **Nodo**: cada elemento del árbol. Un `If` es un nodo y su condición y sus ramas son nodos hijos. [Más](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-nodo)
- **Entorno (tabla de símbolos)**: donde la etapa semántica anota qué nombres existen y qué son, para contestar "¿esta variable está declarada?" y "¿de qué tipo es?". [Más](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-entorno)
- **Evaluación semántica**: la tercera etapa. Comprueba que el programa tenga sentido, más allá de estar bien formado: variables declaradas, tipos compatibles, etiquetas existentes. Detecta los errores semánticos (3xx). [Más](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-evaluacion-semantica)
- **Cascada de errores**: una serie de mensajes falsos que aparecen después de un error real, porque el compilador quedó desfasado. [Más](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-cascada)
- **Resincronización**: tras un error en un comando, saltar tokens sin registrar nada hasta un punto seguro donde empieza algo nuevo. Es la herramienta contra las cascadas. [Más](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-resincronizacion)

## Las etapas

MINGOL trabaja en etapas, una detrás de otra, y cada etapa usa el resultado de la anterior. Este es el diagrama del glosario de [`generales.md`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#glosario), copiado tal cual:

```text
archivo .MINGOL
   │  lectura: se leen las líneas del archivo
   ▼
análisis léxico     → lista de tokens            (src/Lexer)
   ▼
análisis sintáctico → árbol sintáctico (AST)     (src/Parser)
   ▼
evaluación semántica → mensajes 3xx              (src/Evaluador)
   ▼
archivo de errores  → <programa>-errores.txt     (src/Errores)
   ▼
si no hay ERROR: copia a .a68 e invoca a68g      (src/Mingol)
```

El mismo recorrido, con el paquete de `src/` que implementa cada etapa:

```mermaid
flowchart LR
    F["archivo .MINGOL"] --> L["Análisis léxico<br/>paquete Lexer"]
    L -- tokens --> P["Análisis sintáctico<br/>paquete Parser"]
    P -- AST --> E["Evaluación semántica<br/>paquete Evaluador"]
    L -. "mensajes 1xx" .-> A["Archivo de errores<br/>paquete Errores"]
    P -. "mensajes 2xx" .-> A
    E -. "mensajes 3xx" .-> A
    A --> D{"¿hay algún ERROR?"}
    D -- no --> X["copia a .a68 e invoca a68g<br/>paquete Mingol"]
    D -- sí --> Z["fin con código 1"]
```

Las tres etapas de análisis corren siempre, aunque una anterior haya encontrado errores: se reportan todos los errores de todas las líneas, y la categoría solo define el orden ([decisión 4](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#decision-4)). El paquete `Mingol` coordina todo: lee el archivo, llama a las tres etapas, hace escribir el archivo de errores y decide si invoca `a68g`.

## Paquetes de `src/`

| Paquete | Etapa | Clases principales |
| --- | --- | --- |
| `Lexer` | Análisis léxico | [`Lexer`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Lexer/Lexer.java#L47) (el analizador), [`Token`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Lexer/Token.java#L57) (tipo, lexema y línea física), [`MingolToken`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Lexer/MingolToken.java#L64) (la enumeración de tipos de token) |
| `Parser` | Análisis sintáctico | [`Parser`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Parser.java#L66) y las clases de nodos: [`Program`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Program.java), [`Statement`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Statement.java), [`Declaracion`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Declaracion.java), [`Asignacion`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Asignacion.java), [`Secuencia`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Secuencia.java), [`If`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/If.java), [`For`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/For.java), [`Print`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Print.java), [`Read`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Read.java), [`Goto`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Goto.java), [`Skip`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Skip.java), [`Etiqueta`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Etiqueta.java) y otras; todas implementan [`ASTNode`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Interfaces/ASTNode.java) |
| `Evaluador` | Evaluación semántica | [`Evaluator`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Evaluador/Evaluator.java#L59) (recorre el árbol), [`Environment`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Evaluador/Environment.java#L34) (el entorno), [`Objeto`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Evaluador/Objeto.java) y sus variantes ([`Errado`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Evaluador/Errado.java), [`Entero`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Evaluador/Entero.java), [`Real`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Evaluador/Real.java)…) |
| `Errores` | Archivo de errores | [`Mensaje`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Errores/Mensaje.java#L28) (un mensaje: línea, código, texto, lexema), [`ArchivoErrores`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Errores/ArchivoErrores.java#L54) (escribe el `-errores.txt`) |
| `Mingol` | Entrada y ejecución | [`Mingol`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Mingol/Mingol.java#L91), con [`main`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Mingol/Mingol.java#L105), [`Compilar`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Mingol/Mingol.java#L132), [`Preparar`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Mingol/Mingol.java#L165), [`Procesar`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Mingol/Mingol.java#L272) y [`EjecutarA68g`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Mingol/Mingol.java#L661) |

## El programa de ejemplo

Las secciones siguientes usan siempre este programa, el mismo del glosario ([`#termino-ast`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-ast)). Es válido: no produce ningún mensaje.

```text
BEGIN
INT a;
a := 1;
IF ( a > 0 ) THEN
print ( newline )
FI;
SKIP
END
```

La línea 5 no lleva `;` porque es la anterior a `FI`, y la línea 7 tampoco porque es la anterior a `END` ([REQ-LINE-04](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-line-04)).

## Análisis léxico

El [`Lexer`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Lexer/Lexer.java#L98) recibe el fuente completo, con las líneas unidas por un salto de línea real ([arreglo 2](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#arreglo-2)). Cada llamada a [`NextToken()`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Lexer/Lexer.java#L532) devuelve el token siguiente. Cada [`Token`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Lexer/Token.java#L57) guarda su tipo, su lexema y la línea física donde apareció, para que su mensaje vaya debajo de la línea correcta.

Además de cortar el texto, el lexer:

- Descarta los comentarios (`COMMENT … COMMENT`, `CO … CO`, `# … #`): su contenido no llega a las etapas siguientes.
- Detecta los errores que se ven sin entender la estructura: carácter ilegal (101), identificador con mayúsculas (103), número fuera de rango (108, 110), texto de más de 30 caracteres (111), línea de más de 80 columnas (113), entre otros. La tabla completa está en [L1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/lexico.md#l1) y en el [[Catálogo de errores|Catalogo-de-errores]].
- Nunca pega el `-` a un número: valida solo la magnitud y el parser completa el rango ([L4](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/lexico.md#l4)).

Las decisiones del lexer están en [`lexico.md`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/lexico.md#lexico).

### Los tokens del ejemplo

Esta es la secuencia real que produce el lexer para el programa de ejemplo, obtenida llamando a `NextToken()` hasta `EOF`. Cada fila es una línea física, con el formato `TIPO [lexema]`. El lexema de `EOL` es el propio salto de línea, así que se escribe sin corchetes.

```text
1:  BEGIN [BEGIN]   EOL
2:  TYPEINT [INT]   IDENT [a]   SEMICOLON [;]   EOL
3:  IDENT [a]   ASSIGN [:=]   INTEGER [1]   SEMICOLON [;]   EOL
4:  IF [IF]   LPAREN [(]   IDENT [a]   GT [>]   INTEGER [0]   RPAREN [)]   THEN [THEN]   EOL
5:  PRINT [print]   LPAREN [(]   NEWLINE [newline]   RPAREN [)]   EOL
6:  FI [FI]   SEMICOLON [;]   EOL
7:  SKIP [SKIP]   EOL
8:  END [END]   EOF []
```

Algunas cosas para notar:

- `INT` es el token `TYPEINT` y `print` es `PRINT`: son palabras reservadas, no identificadores. Por eso `INT print;` da un 204 (el parser esperaba un `IDENT`).
- `newline` tiene su propio tipo, `NEWLINE`.
- Los espacios no producen tokens: solo separan lexemas.
- Todos los tipos de la secuencia son constantes de la enumeración [`MingolToken`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Lexer/MingolToken.java#L64).

### `EOL` y `EOF`

En muchos lenguajes el fin de línea es un espacio más. En MINGOL no: la regla del `;` depende de dónde termina cada línea ([REQ-LINE-04](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-line-04)). Por eso el lexer emite un token `EOL` por cada línea física. Sin él, el parser no podría saber que a `a := 1` le falta el `;`. Cuando falta, el mensaje nombra justamente ese token. Este ejemplo es del glosario ([`#termino-eol`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-eol)):

```text
BEGIN
INT a;
a := 1
print ( (a) )
END
```

```text
00001 BEGIN
00002 INT a;
00003 a := 1
        ERROR 204: Se esperaba un token de tipo SEMICOLON pero se obtuvo EOL [EOL].
00004 print ( (a) )
00005 END
```

El token `EOF` marca el fin del archivo. Es un **centinela**: un valor especial que marca un borde, para que el código no tenga que preguntar "¿se terminó?" en cada paso. MINGOL usa tres centinelas ([`#termino-centinela`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-centinela)):

| Centinela | Dónde | Qué marca |
| --- | --- | --- |
| Token `EOF` | `Lexer` | El fin del archivo. El lexer lo devuelve indefinidamente si se le siguen pidiendo tokens; por eso un bucle que no se detiene en `EOF` se cuelga (el cuelgue de `ParseBlock` que arregló la spec de [críticos](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/criticos.md#criticos)). |
| `Mensaje.SIN_LINEA` (vale 0) | `Errores/Mensaje` | Un mensaje que no pertenece a ninguna línea: el 307 (falta `BEGIN`), el 308 (falta `END`) y el 115 (nombre de archivo inválido). Van en un bloque al final del archivo de errores. |
| Marcas `BEGIN` y `END` | `Environment` | Que el programa tenía su `BEGIN` y su `END`. Al terminar la evaluación, si falta una marca, se registra el 307 o el 308. |

## Análisis sintáctico

El [`Parser`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Parser.java#L1781) recibe el lexer y [`ParseProgram()`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Parser.java#L1798) devuelve el árbol. Primero carga todos los tokens en una lista y aparta los caracteres ilegales, para que no generen errores sintácticos en cascada; cada 101 se registra cuando el parser pasa por su posición ([`sintaxis.md`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#sintaxis)).

El parser trabaja **por comando**. Mira el primer token de cada comando (el que está en *posición de comando*, [`#termino-posicion-de-comando`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-posicion-de-comando)) y decide con él qué comando es: `read`, `print`, `IF`, `FOR`, una declaración, una asignación, etc. El despacho está en [`ParseSatement()`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Parser.java#L2201). Cada comando tiene su método, por ejemplo [`ParseDeclaracion()`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Parser.java#L956), [`ParseAsignacion()`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Parser.java#L1064), [`ParseIfComando()`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Parser.java#L1254) y [`ParseForComando()`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Parser.java#L1344).

### Dónde termina un comando

Un comando puede ocupar hasta 5 líneas físicas ([REQ-LINE-02](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-line-02)). Cuando una línea no termina en `;`, el parser decide si falta el `;` o si el comando sigue en la línea siguiente. La regla es [S4](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#s4): el comando continúa, salvo que la línea siguiente empiece con algo que solo puede iniciar un comando o cerrar un bloque (`BEGIN`, `END`, `IF`, `FOR`, `print`, `INT`, `FI`, una etiqueta, `identificador :=`…). En ese caso faltaba el `;` y sale el 204 `[EOL]` del ejemplo anterior. Lo decide [`EsContinuacion`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Parser.java#L331) ([`#termino-continuacion`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-continuacion)).

Al llegar al fin del comando, [`TerminarComando()`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Parser.java#L446) aplica la tabla de [REQ-LINE-04](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-line-04):

- `BEGIN`, `END`, `ELSE` y una etiqueta van solos en su línea, sin `;`.
- Una línea que termina en `THEN` o en `DO` no lleva `;`.
- La línea anterior a `END`, `FI`, `OD` o `ELSE` no lleva `;` ([decisión 1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#decision-1)); si lo lleva, sale el 206.
- Cualquier otro comando termina en `;`; si falta, sale el 204 `[EOL]`, y si algo sobra después del `;`, el 202.

### Resincronización sin cascadas

Cuando un comando tiene un error de gramática, el parser lo registra una vez y llama a [`Resincronizar()`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Parser.java#L518). Ese método salta tokens sin registrar nada hasta un punto seguro: el `;` del comando, el fin de línea que lo termina, el fin del archivo o un cierre que cierra un bloque abierto. La técnica clásica se llama recuperación en modo pánico. Así, un error da un solo mensaje ([`#termino-resincronizacion`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-resincronizacion)):

```text
BEGIN
INT a;
read ( a a );
print ( (a) );
SKIP
END
```

```text
00001 BEGIN
00002 INT a;
00003 read ( a a );
        ERROR 204: Se esperaba un token de tipo RPAREN pero se obtuvo IDENT [a].
00004 print ( (a) );
00005 SKIP
00006 END
```

Sin resincronización, el parser intentaría entender `a );` como el comienzo de algo y produciría mensajes falsos: una [cascada](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-cascada). Por la misma razón, un cierre mal ubicado (`print ( newline ); FI;`) da su 202 pero igual cierra el bloque ([P1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/cierres-linea.md#p1)).

### Expresiones y condiciones: una secuencia de tokens

Los requerimientos dicen que no se valida la correctitud de una expresión ni de una condición ([REQ-CMD-02](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-cmd-02), [REQ-CMD-05](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-cmd-05)). Por eso la expresión de una asignación y la condición de un `IF` se recorren como una lista de tokens, sin gramática ([S3](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#s3)). Lo hace [`ParseSecuencia`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Parser.java#L1112), que arma un nodo [`Secuencia`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Secuencia.java) con los identificadores y las constantes (y aparte las palabras de ALGOL). Los operadores no se guardan: a la etapa semántica solo le interesan los operandos.

### Parser de Pratt

Un **parser de Pratt** (por Vaughan Pratt, que lo describió en 1973) es una técnica para analizar expresiones como `a * 2 + 3` ([`#termino-parser-pratt`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-parser-pratt)). A cada tipo de token se le asocian hasta dos funciones:

- una **prefija**, que sabe qué hacer cuando el token inicia una expresión (un número, un identificador, un `-` unario, un paréntesis);
- una **infija**, que sabe qué hacer cuando el token aparece entre dos operandos (`+`, `*`, `<`).

Cada operador infijo tiene además una **precedencia**: cuán fuerte "agarra" a sus operandos. En `a + b * 2` la multiplicación tiene más precedencia, así que se lee `a + (b * 2)` ([`#termino-precedencia`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-precedencia)). El parser usa la precedencia para decidir hasta dónde extender cada subexpresión.

El código original de MINGOL se armó sobre un parser de Pratt. Hoy los comandos ya no lo usan, porque las expresiones y condiciones son una `Secuencia` (S3). Pero el núcleo se conserva sin cambios, aunque ningún programa lo alcance ([M3](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/semantica.md#m3)), porque el código que no piden los requerimientos se deja intacto ([decisión 6](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#decision-6)). Lo que queda:

| Pieza | Qué es |
| --- | --- |
| [`ParseExpression(Precedence)`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Parser.java#L2123) | El bucle de Pratt. Su único cambio fue devolver `null` cuando su prefijo devuelve `null`, para no abortar con `-ea` |
| [`prefixParseFns` / `infixParseFns`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Parser.java#L154), [`RegisterPrefixFns()`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Parser.java#L2547), [`RegisterInfixFns()`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Parser.java#L2751) | Las tablas de funciones prefijas e infijas por tipo de token, con las interfaces [`IPrefixParseFn`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Interfaces/IPrefixParseFn.java) e [`IInfixParseFn`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Interfaces/IInfixParseFn.java) |
| [`Precedence`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Precedence.java#L17) | La enumeración de niveles de precedencia |
| [`Infix`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Infix.java#L21) y [`Prefix`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Prefix.java#L16) | Los nodos de una operación binaria (`a + b`) y de una unaria (`-a`) |

Como MINGOL no valida las expresiones, la precedencia no cambia ningún mensaje: es el intérprete `a68g` el que la aplica al ejecutar.

## Árbol sintáctico del ejemplo

Este es el árbol real que arma `ParseProgram()` para el programa de ejemplo. Cada nodo lleva el nombre de su clase de `src/Parser/` y, cuando ayuda, un detalle.

```mermaid
graph TD
    P["Program"] --> B["Statement: BEGIN"]
    P --> D["Declaracion: INT a"]
    D --> DL["LetStatement: a"]
    P --> A["Asignacion"]
    A --> AI["Identifier: a"]
    A --> AS["Secuencia"]
    AS --> AS1["Integral: 1"]
    P --> E1["ExpressionStatement"]
    E1 --> I["If"]
    I --> C["Secuencia (condición)"]
    C --> C1["Identifier: a"]
    C --> C2["Integral: 0"]
    I --> T["Block (rama then)"]
    T --> E2["ExpressionStatement"]
    E2 --> PR["Print: newline"]
    P --> E3["ExpressionStatement"]
    E3 --> S["Skip"]
    P --> F["Statement: END"]
```

Cómo leerlo:

- `BEGIN` y `END` quedan como nodos `Statement` simples. La etapa semántica los usa como marcas (ver los centinelas).
- Una declaración es un nodo [`Declaracion`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Declaracion.java) con un [`LetStatement`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/LetStatement.java) por cada identificador. Con `INT a, b;` habría dos.
- La [`Asignacion`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Asignacion.java) guarda la variable de la izquierda ([`Identifier`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Identifier.java)) y la expresión como [`Secuencia`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Secuencia.java) de operandos ([`Integral`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Integral.java) es una constante entera).
- La condición del [`If`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/If.java) también es una `Secuencia`. Tiene `a` y `0`, pero no el `>`: **la `Secuencia` no guarda los operadores**. Este `IF` no tiene `ELSE`, así que su rama else queda vacía y no aparece.
- La rama then es un [`Block`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Block.java) con sus comandos.
- `IF`, `FOR`, `read`, `print`, `GOTO`, `SKIP`, una etiqueta y una instrucción de ALGOL llegan envueltos en un [`ExpressionStatement`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/ExpressionStatement.java). `Declaracion` y `Asignacion` son comandos directos de [`Program`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Parser/Program.java).
- Desaparecen los `;`, los paréntesis obligatorios y los `EOL`: es un árbol *abstracto* ([`#termino-ast`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-ast)).

Cuando un comando tiene un error, el parser puede dejar un nodo con algún campo vacío (`null`). El evaluador se salta esos campos sin inventar mensajes ([`#termino-nodo`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-nodo)).

## Evaluación semántica

El [`Evaluator`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Evaluador/Evaluator.java#L59) recorre el árbol nodo por nodo. Tiene un caso por clase de nodo: por ejemplo [`case "Declaracion"`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Evaluador/Evaluator.java#L279), [`case "Asignacion"`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Evaluador/Evaluator.java#L310), [`case "Goto"`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Evaluador/Evaluator.java#L417) o [`case "For"`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Evaluador/Evaluator.java#L467). A pesar de su nombre, no calcula valores: solo valida y registra los errores 3xx ([`#termino-evaluacion-semantica`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-evaluacion-semantica)). Registra cada error y sigue, sin detenerse en el primero.

El evaluador **corre siempre**, aunque el lexer o el parser hayan encontrado errores. Trabaja sobre lo que se pudo analizar, así un error de sintaxis en una línea no oculta los errores semánticos de las demás ([decisión 4](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#decision-4)). Lo coordina [`Mingol.Analizar`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Mingol/Mingol.java#L375): lexer, parser y evaluador, uno detrás de otro, y después junta sus mensajes.

### El entorno y sus dos espacios de nombres

El evaluador anota lo que va encontrando en el [`Environment`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Evaluador/Environment.java#L34), el entorno o tabla de símbolos ([`#termino-entorno`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-entorno)). El entorno sigue siendo un `HashMap` (para las variables y las marcas `BEGIN`/`END`) y suma dos mapas privados ([DM1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/semantica.md#dm1)). Así quedan dos espacios de nombres separados:

```text
Environment
├── variables   a → INT         EsVariable, DeclararTipo, TipoDe
└── etiquetas   fin → (nodo)    RegistrarEtiqueta, EsEtiqueta
```

| Espacio | Qué guarda | Métodos |
| --- | --- | --- |
| Variables | Cada variable declarada, con su tipo (`INT`, `REAL` o `CHAR`) | [`EsVariable`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Evaluador/Environment.java#L60), [`DeclararTipo`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Evaluador/Environment.java#L73), [`TipoDe`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Evaluador/Environment.java#L86) |
| Etiquetas | Cada etiqueta, con el nodo de su primera aparición | [`RegistrarEtiqueta`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Evaluador/Environment.java#L108), [`EsEtiqueta`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Evaluador/Environment.java#L138) |

Como los dos espacios están separados, `INT fin;` y `fin:` en el mismo programa es válido ([M11](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/semantica.md#m11)). Si un nombre es a la vez variable y etiqueta, en `FOR`, `read`, `print` y asignación cuenta la variable, y en `GOTO` la etiqueta ([DM8](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/semantica.md#dm8)). Usar una etiqueta donde va una variable (o al revés) da 303 ([M9](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/semantica.md#m9)).

Con el tipo guardado, el evaluador valida la asignación operando por operando: a una variable `INT` o `REAL` solo le pueden llegar operandos `INT` o `REAL`, y a una `CHAR` solo `CHAR` ([REQ-CMD-02](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-cmd-02)). Cada operando incompatible da un 301.

### La pasada previa de etiquetas

Un `GOTO` puede saltar a una etiqueta que está más adelante ([REQ-CMD-06](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-cmd-06)). Si el evaluador solo recorriera el programa una vez, al llegar al `GOTO` la etiqueta todavía no existiría. Por eso, antes de la evaluación principal, [`case "Program"`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Evaluador/Evaluator.java#L135) llama a [`RegistrarEtiquetas`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Evaluador/Evaluator.java#L801): una pasada rápida que solo anota todas las etiquetas, también las de los cuerpos de `IF` y `FOR`, sin dar mensajes. El 304 de una etiqueta repetida sale después, en la pasada principal ([DM3](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/semantica.md#dm3), [`#termino-pasada-previa`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-pasada-previa)).

Las variables no tienen pasada previa: cuentan como declaradas recién desde su declaración. Usar una variable antes de declararla da 303 ([DM7](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/semantica.md#dm7)).

Las decisiones de esta etapa están en [`semantica.md`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/semantica.md#semantica).

## Archivo de errores

Las tres etapas no escriben nada: cada una arma objetos [`Mensaje`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Errores/Mensaje.java#L28), con la línea, el código, el texto y el lexema. Al final, [`ArchivoErrores.Escribir`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Errores/ArchivoErrores.java#L90) escribe el `<programa>-errores.txt`:

- Copia cada línea del fuente con su número de 5 dígitos y, debajo, sus mensajes con exactamente 8 espacios de sangría ([AE1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/archivo-errores.md#ae1)).
- Dentro de cada línea, ordena los mensajes por categoría (léxico, sintáctico, semántico y al final la advertencia), con un orden estable que conserva el orden de detección. La primera cifra del código es la categoría ([AE2](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/archivo-errores.md#ae2), [`#termino-codigo-de-error`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-codigo-de-error)).
- Un mensaje que el parser detecta "después" de la última línea va debajo de esa última línea; solo con un fuente vacío va al bloque final ([D1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/archivo-errores.md#d1)).
- Los mensajes sin línea (`SIN_LINEA`: 115, 307, 308) van en un bloque al final.

Un programa sin `BEGIN` ni `END` muestra ese bloque final (ejemplo del glosario, [`#termino-centinela`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-centinela)):

```text
INT a;
a := 1;
SKIP
```

```text
00001 INT a;
00002 a := 1;
00003 SKIP
        ERROR 307: No se encontró una sentencia BEGIN [BEGIN].
        ERROR 308: No se encontró una sentencia END [END].
```

Cada código, con su texto exacto y un ejemplo, está en el [[Catálogo de errores|Catalogo-de-errores]].

## Entrada y ejecución

La clase [`Mingol`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Mingol/Mingol.java#L91) une todo. [`main`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Mingol/Mingol.java#L105) solo hace dos cosas: muestra el uso si no hay argumento y termina el proceso con el número que devuelve `Compilar` ([DE1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/entrada-ejecucion.md#de1)). El resto se reparte así:

```mermaid
flowchart TD
    M["main"] --> C["Compilar"]
    C --> P["Preparar<br/>abre el fuente, valida el nombre (115)"]
    P --> R["Procesar<br/>analiza y escribe el -errores.txt"]
    R --> H{"¿algún ERROR?"}
    H -- sí --> B["borra el .a68 viejo<br/>código 1"]
    H -- no --> K["copia el fuente a .a68"]
    K --> X["EjecutarA68g<br/>código de salida de a68g"]
```

- [`Preparar`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Mingol/Mingol.java#L165) abre el fuente. Si la ruta es inválida, no existe, no es un archivo o no se puede leer, avisa por la consola de errores y termina con 1 sin tocar nada ([E7](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/entrada-ejecucion.md#e7), [E18](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/entrada-ejecucion.md#e18), [E19](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/entrada-ejecucion.md#e19)). Si el nombre no cumple [REQ-INPUT-01](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-input-01), agrega un 115 y analiza el fuente igual ([E1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/entrada-ejecucion.md#e1)).
- [`Procesar`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Mingol/Mingol.java#L272) sigue siempre el mismo orden ([E16](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/entrada-ejecucion.md#e16)): (1) escribe el `-errores.txt`, (2) mira si hay algún `ERROR` (las advertencias se permiten), (3) copia el `.a68` y (4) deja la invocación de `a68g` a `EjecutarA68g`. Si falla una escritura, avisa con el motivo, no invoca `a68g` y la salida es 1.
- El `.a68` va a la carpeta actual, junto al `-errores.txt` ([E5](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/entrada-ejecucion.md#e5)), y es una copia byte a byte del fuente ([E10](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/entrada-ejecucion.md#e10)). Con errores no se genera, y si había uno de una corrida anterior se borra ([E6](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/entrada-ejecucion.md#e6)).
- [`EjecutarA68g`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Mingol/Mingol.java#L661) busca `a68g`, lo ejecuta sin pasar por una consola de comandos y devuelve su código de salida tal cual. Cualquier fallo del propio MINGOL termina con 1 ([E3](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/entrada-ejecucion.md#e3)). Dónde lo busca está en [[Introducción y uso|Introduccion-y-uso]].

Las decisiones de esta etapa están en [`entrada-ejecucion.md`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/entrada-ejecucion.md#entrada-ejecucion). Cómo se prueba cada etapa está en [[Desarrollo y pruebas|Desarrollo-y-pruebas]], y por qué se tomó cada decisión, en [[Metodología y decisiones|Metodologia-y-decisiones]]. Para volver al inicio: [[Home]].
