# Introducción y uso

Esta página explica cómo ejecutar MINGOL y hace un recorrido por el lenguaje, con un primer programa completo. Los términos de compiladores (lexema, token, AST…) se explican en el [glosario](Arquitectura-del-compilador#glosario-breve). Lo que el compilador acepta y rechaza sale de los [requerimientos del proyecto](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md).

## Requisitos

- **JDK 17.** El proyecto usa funciones en vista previa de Java, así que siempre se ejecuta con la opción `--enable-preview`.
- **`a68g` (ALGOL 68 Genie), opcional.** Es el intérprete que ejecuta los programas válidos. Sin él, MINGOL igual analiza el programa y escribe el archivo de errores.

Cómo compilar el proyecto se explica en [[Desarrollo y pruebas|Desarrollo-y-pruebas]].

## Ejecutar el compilador

Desde la carpeta donde está el programa:

```
java --enable-preview -jar Mingol.jar <Programa>.MINGOL
```

Desde la raíz del repositorio se usa el `.jar` versionado, como en el [`README.md`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/README.md):

```
java --enable-preview -jar dist\Mingol.jar proyecto.mingol
```

Sin argumento, MINGOL muestra `Uso: java -jar MINGOL.jar <Programa>.MINGOL` y termina con código 1.

Detalles de la entrada:

- **Extensión.** Vale `.MINGOL` con cualquier combinación de mayúsculas (`.mingol`, `.MinGol`). Si el nombre no tiene ningún punto, se abre `<nombre>.MINGOL` ([E4](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/entrada-ejecucion.md#e4)).
- **Nombre válido.** La parte antes del punto sigue las reglas de [REQ-INPUT-01](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-input-01): hasta 20 caracteres, empieza con letra, solo letras, dígitos y `_`, sin `_` al inicio ni al final. Un nombre o una extensión inválidos dan un solo [`ERROR 115`](Catalogo-de-errores#e115) al final del archivo de errores. El programa se analiza igual, pero no se ejecuta ([E1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/entrada-ejecucion.md#e1)).
- **Fuente inexistente o ilegible.** MINGOL lo avisa en la consola (por ejemplo `No se encontró el archivo fuente: ...`), sin traza de Java, no genera nada y termina con 1 ([E7](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/entrada-ejecucion.md#e7)).
- **Salidas en la carpeta actual.** El `<Programa>-errores.txt` y el `<Programa>.a68` se escriben en la carpeta desde donde se ejecuta, no junto al fuente ([REQ-EXEC-02](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-exec-02), [E5](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/entrada-ejecucion.md#e5)).
- **El `.a68`.** Solo se genera si no hay ningún `ERROR`, y es una copia byte a byte del fuente. Si hay errores, se borra el `.a68` que haya quedado de una corrida anterior ([E6](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/entrada-ejecucion.md#e6), [E10](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/entrada-ejecucion.md#e10)).

## Cómo encuentra `a68g`

MINGOL no ejecuta los programas por sí mismo: le pasa el `.a68` a `a68g`. Lo busca en este orden y usa el primero que exista ([CR1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/criticos.md#cr1)):

1. La ruta completa de la variable de entorno `A68G`.
2. `a68g.exe` en la misma carpeta que el `.jar`.
3. El `PATH` del sistema.

Lo lanza directamente, sin pasar por `cmd`, en la misma consola, y espera a que termine. Por seguridad, un **script por lotes** (`.bat` o `.cmd`, un archivo de comandos que Windows ejecuta a través de `cmd`) se ignora en los tres lugares ([CR2](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/criticos.md#cr2)). Si no encuentra ninguno, la consola muestra:

```
No se encontró a68g. Se buscó en la variable de entorno A68G, en la carpeta de MINGOL y en el PATH. Defina A68G con la ruta completa de a68g.exe.
```

## Código de salida

El **código de salida** es el número que el proceso le devuelve a quien lo lanzó (un script, por ejemplo). Por convención, 0 significa que todo salió bien ([E3](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/entrada-ejecucion.md#e3)):

| Situación | Código de salida |
| --- | --- |
| Programa válido: se ejecuta `a68g` | El mismo que devolvió `a68g`, sin cambiarlo |
| Programa con algún `ERROR` (incluido el 115) | 1 |
| Sin argumento, fuente inexistente o ilegible | 1 |
| `a68g` no encontrado o no se pudo iniciar | 1 |
| Falla al escribir el `-errores.txt` o el `.a68` | 1 |

Hay un límite aceptado: si `a68g` mismo termina con 1, quien lanzó MINGOL no puede distinguirlo de un fallo de MINGOL ([pendiente 6](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#pendiente-6)).

## El lenguaje MINGOL

MINGOL es un subconjunto de ALGOL 68. Esta sección resume las reglas de los [requerimientos](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md); cada subsección enlaza al requerimiento que la define.

### Estructura de un programa

Todo programa tiene la misma forma ([REQ-STRUCT-01](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-struct-01)):

```
+------------------------------------------+
| líneas en blanco y comentarios (opcional) |
+------------------------------------------+
| BEGIN                                    |  sola en su línea, sin ;
|   +--------------------------------------+
|   | sección de variables (opcional)      |  INT a; REAL r, s; CHAR c;
|   +--------------------------------------+
|   | sección de comandos (obligatoria)    |  read, :=, print, FOR, IF,
|   |                                      |  GOTO, SKIP, etiquetas
|   +--------------------------------------+
| END                                      |  sola en su línea, sin ;
+------------------------------------------+
| líneas en blanco y comentarios (opcional) |
+------------------------------------------+
```

- `BEGIN` es la primera instrucción y aparece una sola vez. Antes solo puede haber líneas en blanco o comentarios ([REQ-STRUCT-02](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-struct-02)).
- La **sección de variables** va justo después de `BEGIN`. Termina con el primer comando que no es una declaración; después ya no se puede declarar ([REQ-STRUCT-03](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-struct-03)).
- La **sección de comandos** es obligatoria ([REQ-STRUCT-04](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-struct-04)).
- `END` es la última instrucción y aparece una sola vez. Después solo puede haber líneas en blanco o comentarios ([REQ-STRUCT-05](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-struct-05)).

### Líneas

- Una línea tiene como máximo 80 columnas ([REQ-LINE-01](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-line-01)).
- Cada línea lleva un solo comando. Un comando puede ocupar hasta 5 líneas físicas ([REQ-LINE-02](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-line-02), [REQ-LINE-03](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-line-03)).
- Las líneas en blanco y los espacios de más se ignoran al analizar, pero se conservan en el archivo de errores ([REQ-LINE-05](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-line-05), [REQ-LINE-06](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-line-06)).
- El fuente es texto ASCII, sin tildes, `ñ` ni tabuladores ([REQ-INPUT-02](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-input-02)).

### Tipos y constantes

| Tipo | Uso | Rango o forma |
| --- | --- | --- |
| `INT` | Enteros | -32768 a 32767, sin punto decimal |
| `REAL` | Reales | -32768.00 a 32767.99, con punto y al menos un dígito decimal |
| `CHAR` | Un carácter | Un solo carácter |

Fuente: [REQ-TYPE-01](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-type-01).

- **Constantes enteras:** sin punto ni comas, positivas o negativas (`42`, `-7`) ([REQ-CONST-02](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-const-02)).
- **Constantes reales:** `1.0`, `10.23` y `-1.0` valen; `1.` y `10.` no ([REQ-CONST-03](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-const-03)).
- **Textos:** entre comillas dobles, hasta 30 caracteres, sin comillas dobles adentro. El contenido se respeta tal cual ([REQ-CONST-01](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-const-01)).

### Identificadores y mayúsculas

Un **identificador** es el nombre de una variable o de una etiqueta. Sus reglas ([REQ-IDENT-01](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-ident-01)):

- Hasta 20 caracteres, solo minúsculas.
- Empieza con una letra; contiene letras, dígitos o `_`; no empieza ni termina con `_`.
- No puede ser una **palabra reservada** (una palabra que el lenguaje usa para sí, como `print` o `LONG`) de MINGOL ni de ALGOL.

Válidos: `max_anos`, `factor1`, `respuesta`, y también `end`, porque en minúscula no es reservada. Inválidos: `max-anos`, `1factor`, `_no_se_usa`, `LONG`, `print`.

MINGOL distingue mayúsculas de minúsculas en todo ([REQ-CASE-01](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-case-01)):

| Elemento | Forma válida | Inválido |
| --- | --- | --- |
| `print`, `read`, `newline` | Solo minúsculas | `Print`, `READ` |
| `BEGIN`, `END`, `INT`, `REAL`, `CHAR`, `FOR`, `FROM`, `BY`, `TO`, `DO`, `OD`, `IF`, `THEN`, `ELSE`, `FI`, `GOTO`, `SKIP`, `OR` | Solo mayúsculas | `begin`, `If`, `goto` |
| Variables y etiquetas | Solo minúsculas | `Factor1`, `MAX_ANOS` |

La única excepción es el contenido de un texto entre comillas.

### Declaración de variables

```algol68
INT max_anos;
REAL factor1, factor2, factor3;
CHAR respuesta;
```

Forma: `TIPO id1, id2, ...;`, con los nombres separados por comas y sin coma colgando. No se repiten nombres, ni siquiera con tipos distintos ([REQ-VAR-01](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-var-01), [REQ-VAR-02](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-var-02)). Una declaración con valor inicial (`INT a := 42;`) es error: el valor se asigna después con `:=` ([decisión 3](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#decision-3)).

### Operadores

- **Aritméticos:** `*` y `/` tienen más prioridad que `+` y `-`; los paréntesis van primero ([REQ-OP-01](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-op-01)).
- **Relacionales:** `=` o `EQ`, `/=` o `NE`, `<` o `LT`, `>` o `GT`, `<=` o `LE`, `>=` o `GE`. Los símbolos de dos caracteres van sin espacio en el medio (`<=` vale, `< =` no). Las formas en palabra van en mayúsculas ([REQ-OP-02](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-op-02)).

### Comandos

**`read`** lee una sola variable ya declarada; los paréntesis son obligatorios ([REQ-CMD-01](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-cmd-01)).

```algol68
read ( n );
```

**Asignación** con `:=`, sin espacio entre `:` y `=` ([REQ-CMD-02](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-cmd-02)). MINGOL no revisa la forma de la expresión, pero sí que cada identificador esté declarado (o sea una palabra de ALGOL) y que los tipos sean compatibles: a la izquierda `INT` o `REAL` solo admite `INT` o `REAL` a la derecha; `CHAR` solo admite `CHAR`.

```algol68
suma := suma + i;
resp := "s";
```

**`print`** tiene tres formas. El primer par de paréntesis es obligatorio; el segundo, solo con la lista de variables ([REQ-CMD-03](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-cmd-03)).

```algol68
print ( (n, suma) );
print ( "La suma es grande" );
print ( newline );
```

**`FOR`** repite un bloque. La variable de ciclo es `INT` y los valores de `FROM`, `BY` y `TO` son constantes enteras o variables `INT`. No se permiten `FOR` dentro de otro `FOR` ([REQ-CMD-04](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-cmd-04)).

```algol68
FOR i FROM 1 BY 1 TO n
DO
suma := suma + i
OD;
```

**`IF`** con `ELSE` opcional. La condición va entre paréntesis y la línea termina con `THEN`. Si hay `ELSE`, lleva al menos un comando antes del `FI`. No se permiten `IF` dentro de otro `IF` ([REQ-CMD-05](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-cmd-05)).

```algol68
IF ( suma > 10 ) THEN
print ( "La suma es grande" )
ELSE
print ( "La suma es chica" )
FI;
```

**Etiquetas y `GOTO`.** Una etiqueta es un identificador seguido de `:`, sola en su línea y sin repetir ([REQ-LABEL-01](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-label-01)). `GOTO` salta a una etiqueta definida en cualquier parte del programa, también más adelante ([REQ-CMD-06](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-cmd-06)).

```algol68
GOTO fin;
fin:
```

**`SKIP`** es la instrucción nula: no hace nada ([REQ-CMD-07](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-cmd-07)).

```algol68
SKIP;
```

### Comentarios

Hay tres formas, y cada una se cierra con la misma marca con que se abre ([REQ-COMMENT-01](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-comment-01)):

```algol68
COMMENT esto se ignora COMMENT
CO esto también CO
# y esto #
```

Todo lo que hay en el medio se ignora, aunque ocupe varias líneas. Un comentario siempre empieza en una línea nueva, nunca en medio de un comando ([REQ-COMMENT-02](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-comment-02)).

### Reglas del punto y coma

El `;` termina un comando. Hay excepciones ([REQ-LINE-04](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-line-04)):

| Línea | ¿Lleva `;`? |
| --- | --- |
| `BEGIN` | No, y nada más en la línea |
| `END` | No, y nada más en la línea |
| Etiqueta (`fin:`) | No, y nada más en la línea |
| `ELSE` | No, y nada más en la línea |
| Línea que termina con `THEN` o con `DO` | No |
| Línea inmediatamente anterior a `END`, `FI`, `OD` o `ELSE` | No |
| Cualquier otra | Sí |

Los requerimientos no decían qué pasa con la línea anterior a `ELSE`. Se decidió que, igual que la anterior a `END`, `FI` u `OD`, no lleva `;` ([decisión 1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#decision-1)). Por eso, en el `IF` de arriba, `print ( "La suma es grande" )` va sin `;`.

Una consecuencia: el `;` de un `FI` o un `OD` depende de lo que viene después. En el ejemplo del `FOR`, el `OD;` lleva `;` porque lo sigue otro comando; si lo siguiera `END`, iría sin él.

### Instrucciones de ALGOL

MINGOL reconoce todas las palabras reservadas de ALGOL 68 ([REQ-ALGOL-03](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-algol-03)), aunque solo soporta unas pocas:

- Un comando que empieza con una palabra de ALGOL que MINGOL no soporta (por ejemplo `LONG x;`) se ignora con el resto de la línea y da una **advertencia**, no un error. Las advertencias no impiden ejecutar el programa ([REQ-ALGOL-01](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-algol-01)):

  ```algol68
  Advertencia: instrucción no es soportada por esta versión [LONG].
  ```

- Un comando que no es de MINGOL ni de ALGOL (por ejemplo `RREAL x;`) es error ([`ERROR 205`](Catalogo-de-errores#e205), [REQ-ALGOL-02](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-algol-02)).

## Primer programa

Este programa usa casi todo el lenguaje: un comentario antes de `BEGIN`, declaraciones, `read`, un `FOR`, un comentario en medio, un `IF` con `ELSE`, las tres formas de `print`, una asignación a `CHAR`, un `GOTO` y una etiqueta.

`primero.mingol`:

```text
CO Primer programa: suma los numeros de 1 a n CO
BEGIN
INT n, i, suma;
CHAR resp;
read ( n );
suma := 0;
FOR i FROM 1 BY 1 TO n
DO
suma := suma + i
OD;
# Rama segun el resultado #
IF ( suma > 10 ) THEN
print ( "La suma es grande" )
ELSE
print ( "La suma es chica" )
FI;
print ( newline );
print ( (n, suma) );
resp := "s";
GOTO fin;
SKIP;
fin:
SKIP
END
```

`primero-errores.txt`:

```text
00001 CO Primer programa: suma los numeros de 1 a n CO
00002 BEGIN
00003 INT n, i, suma;
00004 CHAR resp;
00005 read ( n );
00006 suma := 0;
00007 FOR i FROM 1 BY 1 TO n
00008 DO
00009 suma := suma + i
00010 OD;
00011 # Rama segun el resultado #
00012 IF ( suma > 10 ) THEN
00013 print ( "La suma es grande" )
00014 ELSE
00015 print ( "La suma es chica" )
00016 FI;
00017 print ( newline );
00018 print ( (n, suma) );
00019 resp := "s";
00020 GOTO fin;
00021 SKIP;
00022 fin:
00023 SKIP
00024 END
```

El archivo de errores es la copia numerada del fuente, sin ningún mensaje. Como no hay errores, MINGOL copia el fuente a `primero.a68` y ejecuta `a68g primero.a68`.

Fijate en los `;`: no lo llevan `BEGIN`, `END`, `DO`, `ELSE`, la etiqueta `fin:`, la línea con `THEN`, ni las líneas anteriores a `OD`, `ELSE`, `FI` y `END`.

## Programa con errores

El mismo tipo de programa, con cuatro errores de las tres categorías.

`conerrores.mingol`:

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

`conerrores-errores.txt`:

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

Cada mensaje va debajo de su línea, con el código, el texto y, entre corchetes, el lexema que lo provoca:

- [**108**](Catalogo-de-errores#e108) (léxico): `40000` supera el máximo de un `INT`, 32767.
- [**204**](Catalogo-de-errores#e204) (sintáctico): después del `OD` viene `print`, no `END`, `FI`, `OD` ni `ELSE`, así que el `OD` lleva `;`. `EOL` es el fin de la línea.
- [**303**](Catalogo-de-errores#e303) (semántico): `total` no está declarada.
- [**301**](Catalogo-de-errores#e301) (semántico): `resp` es `CHAR` y `n` es `INT`.

Como hay errores, MINGOL no genera `conerrores.a68`, no ejecuta `a68g` y termina con código 1. Todos los códigos, con su texto exacto y un ejemplo, están en el [[catálogo de errores|Catalogo-de-errores]].
