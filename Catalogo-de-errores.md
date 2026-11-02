# Catálogo de errores

Esta página lista todos los mensajes que puede dar MINGOL: los errores léxicos (1xx), los sintácticos (2xx), los semánticos (3xx) y la advertencia de instrucción ALGOL no soportada. Cada código tiene su texto exacto, cuándo sale y un ejemplo real: un programa mínimo y el `-errores.txt` que produjo el compilador al ejecutarlo, copiados sin cambios.

Si algún término no te resulta conocido (lexema, token, `EOL`, cascada), está explicado en el [glosario breve](Arquitectura-del-compilador#glosario-breve) de [[Arquitectura del compilador|Arquitectura-del-compilador]].

## Índice

| Código | Mensaje | Categoría |
| --- | --- | --- |
| [101](#e101) | Carácter ilegal | Léxico |
| [102](#e102) | Constante numérica no convertible | Léxico (sin ejemplo) |
| [103](#e103) | Identificador con mayúsculas | Léxico |
| [104](#e104) | Identificador de más de 20 caracteres | Léxico |
| [105](#e105) | Identificador mal formado | Léxico |
| [106](#e106) | Palabra reservada usada como etiqueta | Léxico |
| [107](#e107) | Comentario sin cerrar | Léxico |
| [108](#e108) | Constante entera fuera de rango | Léxico |
| [109](#e109) | Constante real sin dígito | Léxico |
| [110](#e110) | Constante real fuera de rango | Léxico |
| [111](#e111) | Texto de más de 30 caracteres | Léxico |
| [112](#e112) | Texto sin comilla de cierre | Léxico |
| [113](#e113) | Línea de más de 80 columnas | Léxico |
| [114](#e114) | Operador con blanco intermedio | Léxico |
| [115](#e115) | Nombre de archivo inválido | Léxico |
| [201](#e201) | Valor inicial que no corresponde al tipo | Retirado |
| [202](#e202) | Algo sobra en la línea | Sintáctico |
| [203](#e203) | Token que no puede iniciar una expresión | Retirado |
| [204](#e204) | Se esperaba otro token | Sintáctico |
| [205](#e205) | Instrucción no válida | Sintáctico |
| [206](#e206) | Punto y coma antes de un cierre | Sintáctico |
| [207](#e207) | Comando antes de BEGIN | Sintáctico |
| [208](#e208) | Comando después de END | Sintáctico |
| [209](#e209) | Declaración tardía | Sintáctico |
| [210](#e210) | Declaración con valor inicial | Sintáctico |
| [211](#e211) | Falta la coma | Sintáctico |
| [212](#e212) | Coma colgando | Sintáctico |
| [213](#e213) | Palabra de MINGOL fuera de lugar | Sintáctico |
| [214](#e214) | IF anidado | Sintáctico |
| [215](#e215) | FOR anidado | Sintáctico |
| [216](#e216) | Bloque sin comandos | Sintáctico |
| [217](#e217) | Falta la sección de comandos | Sintáctico |
| [301](#e301) | Discrepancia de tipos | Semántico |
| [302](#e302) | Operador inválido | Semántico (sin ejemplo) |
| [303](#e303) | Identificador no encontrado | Semántico |
| [304](#e304) | Identificador ya declarado | Semántico |
| [305](#e305) | BEGIN repetido | Semántico |
| [306](#e306) | END repetido | Semántico |
| [307](#e307) | Falta BEGIN | Semántico |
| [308](#e308) | Falta END | Semántico |
| [309](#e309) | Un CHAR es un solo carácter | Semántico |
| [310](#e310) | Variable de ciclo no INT | Semántico |
| [311](#e311) | Límite del FOR no INT | Semántico |
| [Advertencia](#advertencia) | Instrucción ALGOL no soportada | Advertencia |

## Cómo leer el archivo de errores

Cada vez que compilás `<Programa>.MINGOL`, MINGOL escribe `<Programa>-errores.txt` en la carpeta desde donde lo ejecutaste ([REQ-ERR-01](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-err-01)). El archivo tiene estas reglas:

- **Copia numerada del fuente.** Todas las líneas, también las vacías y los comentarios, con su número a 5 dígitos y ceros a la izquierda: `00001`, `00002`… ([REQ-ERR-02](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-err-02)).
- **Mensajes debajo de su línea.** Cada mensaje va en la línea siguiente a la línea de código que lo causó, con exactamente 8 espacios de sangría, así empieza en la columna 9 ([REQ-ERR-03](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-err-03), decisión [AE1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/archivo-errores.md#ae1)). Una línea puede tener varios mensajes, uno por renglón.
- **Formato del mensaje.** `ERROR NNN: texto descriptivo [lexema].` El lexema, entre corchetes, es el fragmento del fuente que provocó el error ([REQ-ERR-04](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-err-04)). La advertencia no lleva código: `Advertencia: instrucción no es soportada por esta versión [lexema].`
- **Se informan todos.** Un error no oculta a los demás: se reportan los de todas las líneas y todas las categorías ([decisión 4](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#decision-4)).
- **Orden dentro de una línea.** Primero los léxicos, después los sintácticos, después los semánticos y al final las advertencias ([REQ-ERR-05](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-err-05)).
- **Mensajes sin línea.** El 115 (nombre de archivo), el 307 (falta `BEGIN`) y el 308 (falta `END`) no pertenecen a ninguna línea: van en un bloque al final del archivo, el 115 primero.
- **Mensajes más allá del final.** Si un mensaje cae en una línea que no existe (por ejemplo, falta un `FI` y el archivo se termina), se escribe bajo la última línea del fuente ([decisión D1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/archivo-errores.md#d1)).

Si el archivo no tiene ningún `ERROR`, el programa es válido y MINGOL invoca `a68g`. Las advertencias no lo impiden.

### Ejemplo anotado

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

- Línea 5: `40000` no entra en un `INT` (-32768 a 32767). Es léxico ([108](#e108)) y el lexema es la constante.
- Línea 9: `OD` no es la última línea antes de un cierre, así que necesita `;`. El parser esperaba `SEMICOLON` y encontró el fin de línea ([204](#e204)).
- Línea 10: `total` nunca se declaró ([303](#e303)). El error de la línea 9 no impide encontrarlo.
- Línea 11: `resp` es `CHAR` y `n` es `INT` ([301](#e301)). La línea anterior a `END` no lleva `;`, por eso aquí no hay 204.

## Cómo se numeran los códigos

La centena dice la categoría: 1xx léxico, 2xx sintáctico, 3xx semántico ([decisión 5](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#decision-5)). Los códigos que ya existían se conservaron cuando su significado se mantuvo, y los duplicados se separaron. Cada código nuevo toma el siguiente número libre de su categoría ([AE2](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/archivo-errores.md#ae2)). Un código retirado no se reutiliza.

Los rangos vigentes son 101–115, 202 y 204–217, y 301–311. Los códigos 201 y 203 están [retirados](#codigos-retirados).

## Léxicos (1xx)

El análisis léxico lee el texto carácter por carácter y lo agrupa en tokens. Sus errores tienen que ver con la forma de cada pieza: un carácter que no existe en el lenguaje, un identificador mal escrito, un número fuera de rango, una línea demasiado larga.

<a id="e101"></a>
### 101 · Carácter ilegal

**Texto:** `ERROR 101: Carácter ilegal [x].`

**Cuándo sale:** un carácter que no forma ningún token de MINGOL, como `@` o un `:` suelto. El lexema es el carácter ([AE2](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/archivo-errores.md#ae2)).

`e101.mingol`:

```text
BEGIN
INT a;
a := 1 @ 2
END
```

```text
00001 BEGIN
00002 INT a;
00003 a := 1 @ 2
        ERROR 101: Carácter ilegal [@].
00004 END
```

<a id="e102"></a>
### 102 · Constante numérica no convertible

**Texto:** `ERROR 102: Constante numérica no convertible a entero [n].` o `ERROR 102: Constante numérica no convertible a real [n].`

**Cuándo sale:** cuando el parser no logra convertir una constante numérica a entero o a real. Es una protección que reemplazó una caída del compilador ([arreglo 3](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#arreglo-3), [AE2](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/archivo-errores.md#ae2)).

> **Sin ejemplo: no se puede producir desde un programa.** El lexer ya valida la magnitud de cada número: una constante enorme da [108](#e108) (o [110](#e110) si es real) antes de llegar a la conversión. Por ejemplo, `a := 99999999999999999999` da `ERROR 108: Constante entera fuera de rango [99999999999999999999].`, no 102.

<a id="e103"></a>
### 103 · Identificador con mayúsculas

**Texto:** `ERROR 103: Identificador con mayúsculas [Factor1].`

**Cuándo sale:** un identificador con alguna letra mayúscula. Los identificadores de MINGOL van solo en minúsculas ([L1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/lexico.md#l1)). Al comienzo de un comando, si no sigue `:=`, una palabra con mayúsculas se trata como instrucción desconocida y da [205](#e205) en lugar de 103 ([L2](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/lexico.md#l2)).

`e103.mingol`:

```text
BEGIN
INT Factor1;
SKIP
END
```

```text
00001 BEGIN
00002 INT Factor1;
        ERROR 103: Identificador con mayúsculas [Factor1].
00003 SKIP
00004 END
```

<a id="e104"></a>
### 104 · Identificador de más de 20 caracteres

**Texto:** `ERROR 104: Identificador de más de 20 caracteres [id].`

**Cuándo sale:** un identificador de más de 20 caracteres ([L1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/lexico.md#l1)).

`e104.mingol`:

```text
BEGIN
INT identificador_muy_largo;
SKIP
END
```

```text
00001 BEGIN
00002 INT identificador_muy_largo;
        ERROR 104: Identificador de más de 20 caracteres [identificador_muy_largo].
00003 SKIP
00004 END
```

<a id="e105"></a>
### 105 · Identificador mal formado

**Texto:** `ERROR 105: Identificador que no empieza con letra o que empieza o termina con _ [_x].`

**Cuándo sale:** un identificador que empieza con un dígito o con `_`, o que termina en `_`. Incluye casos como `1factor` ([L1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/lexico.md#l1)).

`e105.mingol`:

```text
BEGIN
INT _x;
SKIP
END
```

```text
00001 BEGIN
00002 INT _x;
        ERROR 105: Identificador que no empieza con letra o que empieza o termina con _ [_x].
00003 SKIP
00004 END
```

<a id="e106"></a>
### 106 · Palabra reservada usada como etiqueta

**Texto:** `ERROR 106: Palabra reservada de MINGOL o ALGOL usada como etiqueta [LONG].`

**Cuándo sale:** una palabra reservada seguida de `:`, en el lugar de una etiqueta ([L1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/lexico.md#l1)). La excepción son `CO:` y `COMMENT:`: abren un comentario y no dan 106 ([C1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/comentarios-arnes.md#c1)).

`e106.mingol`:

```text
BEGIN
SKIP;
LONG:
SKIP
END
```

```text
00001 BEGIN
00002 SKIP;
00003 LONG:
        ERROR 106: Palabra reservada de MINGOL o ALGOL usada como etiqueta [LONG].
00004 SKIP
00005 END
```

<a id="e107"></a>
### 107 · Comentario sin cerrar

**Texto:** `ERROR 107: Comentario sin cerrar al final del archivo [CO].`

**Cuándo sale:** un comentario (`COMMENT`, `CO` o `#`) que llega al final del archivo sin cerrarse con la misma forma. El mensaje va bajo la línea donde se abrió y el lexema es la forma usada ([L1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/lexico.md#l1)).

`e107.mingol`:

```text
BEGIN
SKIP
END
CO comentario sin cerrar
```

```text
00001 BEGIN
00002 SKIP
00003 END
00004 CO comentario sin cerrar
        ERROR 107: Comentario sin cerrar al final del archivo [CO].
```

<a id="e108"></a>
### 108 · Constante entera fuera de rango

**Texto:** `ERROR 108: Constante entera fuera de rango [32768].`

**Cuándo sale:** un entero fuera de -32768 a 32767. El signo es un operador aparte: el lexer valida la magnitud y el parser completa el rango con el `-` unario, así `-32768` es válido y `32768` no ([L4](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/lexico.md#l4)).

`e108.mingol`:

```text
BEGIN
INT a;
a := 32768
END
```

```text
00001 BEGIN
00002 INT a;
00003 a := 32768
        ERROR 108: Constante entera fuera de rango [32768].
00004 END
```

<a id="e109"></a>
### 109 · Constante real sin dígito

**Texto:** `ERROR 109: Constante real sin dígito antes o después del punto [1.].`

**Cuándo sale:** un real sin dígito a uno de los lados del punto, como `1.` o `.5` ([L1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/lexico.md#l1), [L8](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/lexico.md#l8)).

`e109.mingol`:

```text
BEGIN
REAL r;
r := 1.
END
```

```text
00001 BEGIN
00002 REAL r;
00003 r := 1.
        ERROR 109: Constante real sin dígito antes o después del punto [1.].
00004 END
```

<a id="e110"></a>
### 110 · Constante real fuera de rango

**Texto:** `ERROR 110: Constante real fuera de rango [32768.0].`

**Cuándo sale:** un real fuera de -32768.00 a 32767.99. Como en el 108, el `-` lo valida el parser: `-32768.00` es válido y `-32768.50` no ([L4](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/lexico.md#l4)).

`e110.mingol`:

```text
BEGIN
REAL r;
r := 32768.0
END
```

```text
00001 BEGIN
00002 REAL r;
00003 r := 32768.0
        ERROR 110: Constante real fuera de rango [32768.0].
00004 END
```

<a id="e111"></a>
### 111 · Texto de más de 30 caracteres

**Texto:** `ERROR 111: Texto de más de 30 caracteres [texto].`

**Cuándo sale:** una constante de texto de más de 30 caracteres ([REQ-CONST-01](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-const-01), [L1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/lexico.md#l1)). El lexema es el contenido sin las comillas.

`e111.mingol`:

```text
BEGIN
print ( "este texto tiene mas de treinta caracteres" )
END
```

```text
00001 BEGIN
00002 print ( "este texto tiene mas de treinta caracteres" )
        ERROR 111: Texto de más de 30 caracteres [este texto tiene mas de treinta caracteres].
00003 END
```

<a id="e112"></a>
### 112 · Texto sin comilla de cierre

**Texto:** `ERROR 112: Texto sin comilla de cierre ["texto].`

**Cuándo sale:** un texto que no se cierra en su misma línea. Un texto nunca cruza líneas: termina donde termina la línea ([L5](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/lexico.md#l5)). El lexema es la comilla de apertura y el resto de la línea, sin los espacios finales.

`e112.mingol`:

```text
BEGIN
print ( "sin cierre )
END
```

```text
00001 BEGIN
00002 print ( "sin cierre )
        ERROR 112: Texto sin comilla de cierre ["sin cierre )].
        ERROR 204: Se esperaba un token de tipo RPAREN pero se obtuvo EOL [EOL].
00003 END
```

El 204 que sigue no es una cascada: el `)` quedó dentro del texto, así que al `print` de verdad le falta su paréntesis de cierre. El 112 va primero porque los léxicos se listan antes que los sintácticos.

<a id="e113"></a>
### 113 · Línea de más de 80 columnas

**Texto:** `ERROR 113: Línea de más de 80 columnas [81].`

**Cuándo sale:** una línea física de más de 80 columnas ([REQ-LINE-01](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-line-01)). Cuentan los espacios finales, y vale también para comentarios y líneas en blanco ([L3](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/lexico.md#l3)). El lexema es la cantidad de columnas.

`e113.mingol`:

```text
BEGIN
# xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx #
SKIP
END
```

```text
00001 BEGIN
00002 # xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx #
        ERROR 113: Línea de más de 80 columnas [81].
00003 SKIP
00004 END
```

<a id="e114"></a>
### 114 · Operador con blanco intermedio

**Texto:** `ERROR 114: Operador de dos caracteres con blanco intermedio [< =].`

**Cuándo sale:** un operador de dos caracteres escrito con un espacio en el medio, como `< =` o `: =` ([REQ-OP-02](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-op-02), [L1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/lexico.md#l1)). El lexer emite igual el operador correcto, así el resto de la línea se analiza sin cascadas. El lexema es lo que se escribió.

`e114.mingol`:

```text
BEGIN
INT a;
a := 1;
IF ( a < = 1 ) THEN
print ( newline )
FI
END
```

```text
00001 BEGIN
00002 INT a;
00003 a := 1;
00004 IF ( a < = 1 ) THEN
        ERROR 114: Operador de dos caracteres con blanco intermedio [< =].
00005 print ( newline )
00006 FI
00007 END
```

<a id="e115"></a>
### 115 · Nombre de archivo inválido

**Texto:** `ERROR 115: Nombre de archivo inválido [_malo.mingol].`

**Cuándo sale:** el nombre del archivo fuente no cumple [REQ-INPUT-01](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-input-01) (empieza con letra, solo letras ASCII, dígitos y `_`, no empieza ni termina con `_`, hasta 20 caracteres) o la extensión no es `.mingol` (sin distinguir mayúsculas) ([E1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/entrada-ejecucion.md#e1), [E13](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/entrada-ejecucion.md#e13)). No tiene línea: va en el bloque final, antes de 307 y 308 ([E20](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/entrada-ejecucion.md#e20)). El fuente se analiza igual.

En este ejemplo el programa es correcto. El error está en el nombre del archivo: `_malo.mingol` empieza con `_`.

`_malo.mingol`:

```text
BEGIN
SKIP
END
```

```text
00001 BEGIN
00002 SKIP
00003 END
        ERROR 115: Nombre de archivo inválido [_malo.mingol].
```

## Sintácticos (2xx)

El análisis sintáctico revisa que los tokens formen comandos con la estructura correcta: dónde va el `;`, qué puede ir en una misma línea, en qué orden van las secciones, cómo se abren y cierran los bloques `IF` y `FOR`.

<a id="e202"></a>
### 202 · Algo sobra en la línea

**Texto:** tiene dos formas.

- `ERROR 202: No puede haber nada en la línea después de X [sobrante].`
- `ERROR 202: X debe ir solo en su línea [X].` (X es `FI`, `OD`, `ELSE` o `END`)

**Cuándo sale la primera forma:** algo sobra después de un `;`, después de `THEN` o `DO` ([S9](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#s9)), después de un `FI` u `OD` sin `;` ([DS10](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#ds10)), o después de `BEGIN`, una etiqueta o un `ELSE` al comienzo de la línea ([B1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/cierres-tras-linea.md#b1)). El lexema es lo primero que sobra. El resto de la línea se sigue analizando.

`e202a.mingol`:

```text
BEGIN
SKIP; SKIP
END
```

```text
00001 BEGIN
00002 SKIP; SKIP
        ERROR 202: No puede haber nada en la línea después de SEMICOLON [SKIP].
00003 END
```

**Cuándo sale la segunda forma:** un cierre pegado a un comando en la misma línea, con o sin `;` ([P1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/cierres-linea.md#p1), [P3](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/cierres-linea.md#p3)). El cierre igual hace su efecto: cierra el bloque, pasa a la rama `ELSE` o cierra el programa. Por eso no aparecen otros errores en cascada.

`e202b.mingol`:

```text
BEGIN
INT a;
a := 1;
IF ( a > 0 ) THEN
print ( newline ) FI
END
```

```text
00001 BEGIN
00002 INT a;
00003 a := 1;
00004 IF ( a > 0 ) THEN
00005 print ( newline ) FI
        ERROR 202: FI debe ir solo en su línea [FI].
00006 END
```

<a id="e204"></a>
### 204 · Se esperaba otro token

**Texto:** `ERROR 204: Se esperaba un token de tipo X pero se obtuvo Y [lexema].`

**Cuándo sale:** la gramática pedía un token de tipo X y llegó otro de tipo Y ([S1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#s1)). El caso más común es la falta de `;`: `SEMICOLON` contra `EOL` ([S4](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#s4)). Otro es un `FI` u `OD` que falta, que se nota al llegar a `END`. El lexema es el token que llegó.

`e204.mingol`:

```text
BEGIN
INT a;
a := 1
print ( newline )
END
```

```text
00001 BEGIN
00002 INT a;
00003 a := 1
        ERROR 204: Se esperaba un token de tipo SEMICOLON pero se obtuvo EOL [EOL].
00004 print ( newline )
00005 END
```

La línea 3 necesita `;` porque no es la anterior a un cierre. La línea 4 no lo necesita: está antes de `END` ([REQ-LINE-04](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-line-04)).

<a id="e205"></a>
### 205 · Instrucción no válida

**Texto:** `ERROR 205: No es una instrucción válida de MINGOL ni de ALGOL [RREAL].`

**Cuándo sale:** un comando que empieza con algo que no es instrucción de MINGOL ni palabra reservada de ALGOL ([REQ-ALGOL-02](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-algol-02), [S8](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#s8)). También los símbolos `=`, `/=`, `<`, `>`, `<=` y `>=` al comienzo de un comando ([DN1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/palabras-comando.md#dn1)).

`e205.mingol`:

```text
BEGIN
RREAL x;
SKIP
END
```

```text
00001 BEGIN
00002 RREAL x;
        ERROR 205: No es una instrucción válida de MINGOL ni de ALGOL [RREAL].
00003 SKIP
00004 END
```

<a id="e206"></a>
### 206 · Punto y coma antes de un cierre

**Texto:** `ERROR 206: La línea anterior a X no lleva punto y coma [;].` (X es `END`, `FI`, `OD` o `ELSE`)

**Cuándo sale:** la línea inmediatamente anterior a `END`, `FI`, `OD` o `ELSE` termina en `;` ([REQ-LINE-04](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-line-04), [decisión 1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#decision-1), [S1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#s1)).

`e206.mingol`:

```text
BEGIN
SKIP;
END
```

```text
00001 BEGIN
00002 SKIP;
        ERROR 206: La línea anterior a END no lleva punto y coma [;].
00003 END
```

<a id="e207"></a>
### 207 · Comando antes de BEGIN

**Texto:** `ERROR 207: Comando antes de BEGIN [print].`

**Cuándo sale:** un comando antes de `BEGIN`. Antes de `BEGIN` solo puede haber líneas en blanco o comentarios. Sale uno por línea ([S6](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#s6)).

`e207.mingol`:

```text
print ( newline );
BEGIN
SKIP
END
```

```text
00001 print ( newline );
        ERROR 207: Comando antes de BEGIN [print].
00002 BEGIN
00003 SKIP
00004 END
```

<a id="e208"></a>
### 208 · Comando después de END

**Texto:** `ERROR 208: Comando después de END [print].`

**Cuándo sale:** un comando después de `END`. Después de `END` solo puede haber líneas en blanco o comentarios. Sale uno por línea ([S6](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#s6)).

`e208.mingol`:

```text
BEGIN
SKIP
END
print ( newline );
```

```text
00001 BEGIN
00002 SKIP
00003 END
00004 print ( newline );
        ERROR 208: Comando después de END [print].
```

<a id="e209"></a>
### 209 · Declaración tardía

**Texto:** `ERROR 209: Declaración después del primer comando [REAL].`

**Cuándo sale:** una declaración después de que la sección de variables terminó. La sección termina con el primer comando que no es una declaración ([S5](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#s5)). El lexema es el tipo.

`e209.mingol`:

```text
BEGIN
SKIP;
REAL r;
SKIP
END
```

```text
00001 BEGIN
00002 SKIP;
00003 REAL r;
        ERROR 209: Declaración después del primer comando [REAL].
00004 SKIP
00005 END
```

<a id="e210"></a>
### 210 · Declaración con valor inicial

**Texto:** `ERROR 210: Declaración con valor inicial [:=].`

**Cuándo sale:** una declaración con valor, como `INT a := 42;`. En MINGOL solo vale `TIPO id1, id2, ...;` y el valor se asigna después ([decisión 3](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#decision-3), [S2](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#s2)). La variable queda declarada igual, así sus usos no dan 303 ([DS2](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#ds2)).

`e210.mingol`:

```text
BEGIN
INT a := 42;
SKIP
END
```

```text
00001 BEGIN
00002 INT a := 42;
        ERROR 210: Declaración con valor inicial [:=].
00003 SKIP
00004 END
```

<a id="e211"></a>
### 211 · Falta la coma

**Texto:** `ERROR 211: Falta la coma entre dos elementos de la lista [b].`

**Cuándo sale:** dos elementos seguidos sin coma, en una declaración o en la lista de `print ( (...) )` ([S1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#s1)). El lexema es el segundo elemento.

`e211.mingol`:

```text
BEGIN
INT a b;
SKIP
END
```

```text
00001 BEGIN
00002 INT a b;
        ERROR 211: Falta la coma entre dos elementos de la lista [b].
00003 SKIP
00004 END
```

<a id="e212"></a>
### 212 · Coma colgando

**Texto:** `ERROR 212: Coma colgando en la lista [,].`

**Cuándo sale:** una coma al principio o al final de una lista de declaración o de `print` ([S1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#s1)).

`e212.mingol`:

```text
BEGIN
INT a, b,;
SKIP
END
```

```text
00001 BEGIN
00002 INT a, b,;
        ERROR 212: Coma colgando en la lista [,].
00003 SKIP
00004 END
```

<a id="e213"></a>
### 213 · Palabra de MINGOL fuera de lugar

**Texto:** `ERROR 213: Palabra de MINGOL fuera de lugar [OD].`

**Cuándo sale:** al comienzo de un comando aparece una palabra de MINGOL que no puede iniciarlo: un `FI`, `OD`, `THEN` o `TO` suelto, `newline`, los relacionales en palabra (`EQ`…`GE`) u `OR` ([S1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#s1), [N1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/palabras-comando.md#n1), [N2](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/palabras-comando.md#n2)).

`e213.mingol`:

```text
BEGIN
newline;
SKIP
END
```

```text
00001 BEGIN
00002 newline;
        ERROR 213: Palabra de MINGOL fuera de lugar [newline].
00003 SKIP
00004 END
```

<a id="e214"></a>
### 214 · IF anidado

**Texto:** `ERROR 214: IF anidado dentro de otro IF [IF].`

**Cuándo sale:** un `IF` dentro del cuerpo de otro `IF` ([REQ-CMD-05](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-cmd-05), [S7](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#s7)). El `IF` interno se analiza igual, así su `FI` no queda suelto.

`e214.mingol`:

```text
BEGIN
INT a;
a := 1;
IF ( a > 0 ) THEN
IF ( a > 1 ) THEN
print ( newline )
FI
FI
END
```

```text
00001 BEGIN
00002 INT a;
00003 a := 1;
00004 IF ( a > 0 ) THEN
00005 IF ( a > 1 ) THEN
        ERROR 214: IF anidado dentro de otro IF [IF].
00006 print ( newline )
00007 FI
00008 FI
00009 END
```

<a id="e215"></a>
### 215 · FOR anidado

**Texto:** `ERROR 215: FOR anidado dentro de otro FOR [FOR].`

**Cuándo sale:** un `FOR` dentro del cuerpo de otro `FOR` ([REQ-CMD-04](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-cmd-04), [S7](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#s7)). El `FOR` interno se analiza igual.

`e215.mingol`:

```text
BEGIN
INT i, j;
FOR i FROM 1 BY 1 TO 3
DO
FOR j FROM 1 BY 1 TO 3
DO
print ( newline )
OD
OD
END
```

```text
00001 BEGIN
00002 INT i, j;
00003 FOR i FROM 1 BY 1 TO 3
00004 DO
00005 FOR j FROM 1 BY 1 TO 3
        ERROR 215: FOR anidado dentro de otro FOR [FOR].
00006 DO
00007 print ( newline )
00008 OD
00009 OD
00010 END
```

<a id="e216"></a>
### 216 · Bloque sin comandos

**Texto:** `ERROR 216: Bloque sin comandos antes de X [X].` (X es `ELSE`, `FI` u `OD`)

**Cuándo sale:** un `THEN`, `ELSE` o `DO` sin ningún comando antes de su cierre ([S7](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#s7)). Una instrucción ALGOL ignorada no cuenta como comando ([DS1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#ds1)).

`e216.mingol`:

```text
BEGIN
INT a;
a := 1;
IF ( a > 0 ) THEN
FI
END
```

```text
00001 BEGIN
00002 INT a;
00003 a := 1;
00004 IF ( a > 0 ) THEN
00005 FI
        ERROR 216: Bloque sin comandos antes de FI [FI].
00006 END
```

<a id="e217"></a>
### 217 · Falta la sección de comandos

**Texto:** `ERROR 217: Falta la sección de comandos [END].`

**Cuándo sale:** entre `BEGIN` y `END` no hay ningún comando: solo declaraciones, instrucciones ALGOL ignoradas o nada ([REQ-STRUCT-04](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-struct-04), [DS1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#ds1), [DS8](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#ds8)).

`e217.mingol`:

```text
BEGIN
INT a
END
```

```text
00001 BEGIN
00002 INT a
00003 END
        ERROR 217: Falta la sección de comandos [END].
```

## Semánticos (3xx)

La evaluación semántica revisa el significado: que cada variable esté declarada, que los tipos sean compatibles, que las etiquetas existan y no se repitan, que el programa tenga un solo `BEGIN` y un solo `END`. Corre siempre, aunque haya errores léxicos o sintácticos.

<a id="e301"></a>
### 301 · Discrepancia de tipos

**Texto:** `ERROR 301: Discrepancia de tipos [x].`

**Cuándo sale:** en una asignación, un operando de la derecha cuyo tipo no es compatible con la variable de la izquierda. `INT` y `REAL` son compatibles entre sí, `CHAR` solo con `CHAR`, y `TRUE`/`FALSE` con ninguno ([M5](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/semantica.md#m5), [M6](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/semantica.md#m6)). Sale uno por operando incompatible ([M7](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/semantica.md#m7)). Para una constante, el lexema es el literal sin el `-` ([DM5](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/semantica.md#dm5)).

`e301.mingol`:

```text
BEGIN
INT a;
CHAR c;
a := c
END
```

```text
00001 BEGIN
00002 INT a;
00003 CHAR c;
00004 a := c
        ERROR 301: Discrepancia de tipos [c].
00005 END
```

<a id="e302"></a>
### 302 · Operador inválido

**Texto:** `ERROR 302: Operador inválido: A op B [op].`

**Cuándo sale:** solo dentro del cálculo de expresiones que el código conserva (`Infix`/`Prefix`), que no forma parte de los requerimientos y se dejó intacto ([decisión 6](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#decision-6), [AE2](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/archivo-errores.md#ae2)).

> **Sin ejemplo: no se puede producir desde un programa.** MINGOL lee una asignación o una condición como una secuencia de tokens, sin gramática de expresiones, y no calcula su valor ([S3](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#s3)). Por eso un operador mal puesto no llega al cálculo: por ejemplo, `a := 1 + * 2` no da ningún mensaje.

<a id="e303"></a>
### 303 · Identificador no encontrado

**Texto:** `ERROR 303: Identificador no encontrado [x].`

**Cuándo sale:** una variable no declarada (o una etiqueta usada como variable) en `read`, una asignación, `print`, `FOR` o la condición de un `IF`; o un `GOTO` a una etiqueta que no existe ([M9](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/semantica.md#m9)). Sale uno por aparición ([M13](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/semantica.md#m13)). Una variable debe estar declarada antes de usarse ([DM7](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/semantica.md#dm7)); una etiqueta, en cambio, puede estar más adelante.

`e303.mingol`:

```text
BEGIN
print ( (x) )
END
```

```text
00001 BEGIN
00002 print ( (x) )
        ERROR 303: Identificador no encontrado [x].
00003 END
```

<a id="e304"></a>
### 304 · Identificador ya declarado

**Texto:** `ERROR 304: Identificador ya declarado [x].`

**Cuándo sale:** una variable declarada dos veces, aunque sea con otro tipo, o una etiqueta repetida. El mensaje va bajo la segunda aparición ([M10](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/semantica.md#m10)). Una variable y una etiqueta con el mismo nombre no chocan: viven en espacios separados ([M11](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/semantica.md#m11)).

`e304.mingol`:

```text
BEGIN
INT a;
REAL a;
SKIP
END
```

```text
00001 BEGIN
00002 INT a;
00003 REAL a;
        ERROR 304: Identificador ya declarado [a].
00004 SKIP
00005 END
```

<a id="e305"></a>
### 305 · BEGIN repetido

**Texto:** `ERROR 305: No puede haber más de una sentencia BEGIN por archivo [BEGIN].`

**Cuándo sale:** un segundo `BEGIN` en el programa ([REQ-STRUCT-02](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-struct-02), [AE2](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/archivo-errores.md#ae2)).

`e305.mingol`:

```text
BEGIN
BEGIN
SKIP
END
```

```text
00001 BEGIN
00002 BEGIN
        ERROR 305: No puede haber más de una sentencia BEGIN por archivo [BEGIN].
00003 SKIP
00004 END
```

<a id="e306"></a>
### 306 · END repetido

**Texto:** `ERROR 306: No puede haber más de una sentencia END por archivo [END].`

**Cuándo sale:** un segundo `END` en el programa ([REQ-STRUCT-05](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-struct-05), [AE2](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/archivo-errores.md#ae2)).

`e306.mingol`:

```text
BEGIN
SKIP
END
END
```

```text
00001 BEGIN
00002 SKIP
00003 END
00004 END
        ERROR 306: No puede haber más de una sentencia END por archivo [END].
```

<a id="e307"></a>
### 307 · Falta BEGIN

**Texto:** `ERROR 307: No se encontró una sentencia BEGIN [BEGIN].`

**Cuándo sale:** el programa no tiene `BEGIN`. No tiene línea: va en el bloque final. Si faltan `BEGIN` y `END`, salen 307 y 308 juntos ([AE2](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/archivo-errores.md#ae2)). Sin `BEGIN`, los comandos se analizan igual y no dan un 207 por línea ([S6](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#s6)).

`e307.mingol`:

```text
SKIP
END
```

```text
00001 SKIP
00002 END
        ERROR 307: No se encontró una sentencia BEGIN [BEGIN].
```

<a id="e308"></a>
### 308 · Falta END

**Texto:** `ERROR 308: No se encontró una sentencia END [END].`

**Cuándo sale:** el programa no tiene `END`. Como el 307, va en el bloque final, sin línea ([AE2](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/archivo-errores.md#ae2)).

`e308.mingol`:

```text
BEGIN
SKIP
```

```text
00001 BEGIN
00002 SKIP
        ERROR 308: No se encontró una sentencia END [END].
```

<a id="e309"></a>
### 309 · Un CHAR es un solo carácter

**Texto:** `ERROR 309: Un CHAR es un solo carácter [ab].`

**Cuándo sale:** se asigna a una variable `CHAR` un texto que no tiene exactamente un carácter, también el texto vacío `""` (con lexema `[STRING]`, [DM4](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/semantica.md#dm4)). No se suma a un 301 por el mismo operando ([M8](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/semantica.md#m8)).

`e309.mingol`:

```text
BEGIN
CHAR c;
c := "ab"
END
```

```text
00001 BEGIN
00002 CHAR c;
00003 c := "ab"
        ERROR 309: Un CHAR es un solo carácter [ab].
00004 END
```

<a id="e310"></a>
### 310 · Variable de ciclo no INT

**Texto:** `ERROR 310: La variable de ciclo del FOR no es INT [r].`

**Cuándo sale:** la variable de ciclo del `FOR` está declarada como `REAL` o `CHAR` ([REQ-CMD-04](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-cmd-04), [M12](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/semantica.md#m12)). Si no está declarada, el error es 303.

`e310.mingol`:

```text
BEGIN
REAL r;
FOR r FROM 1 BY 1 TO 3
DO
print ( newline )
OD
END
```

```text
00001 BEGIN
00002 REAL r;
00003 FOR r FROM 1 BY 1 TO 3
        ERROR 310: La variable de ciclo del FOR no es INT [r].
00004 DO
00005 print ( newline )
00006 OD
00007 END
```

<a id="e311"></a>
### 311 · Límite del FOR no INT

**Texto:** `ERROR 311: Valor de FROM/BY/TO no es constante entera ni variable INT [r].`

**Cuándo sale:** un valor de `FROM`, `BY` o `TO` es una variable `REAL` o `CHAR`. Sale uno por valor ([M12](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/semantica.md#m12)).

`e311.mingol`:

```text
BEGIN
INT i;
REAL r;
FOR i FROM 1 BY r TO 3
DO
print ( newline )
OD
END
```

```text
00001 BEGIN
00002 INT i;
00003 REAL r;
00004 FOR i FROM 1 BY r TO 3
        ERROR 311: Valor de FROM/BY/TO no es constante entera ni variable INT [r].
00005 DO
00006 print ( newline )
00007 OD
00008 END
```

<a id="advertencia"></a>
## Advertencia de instrucción ALGOL

**Texto:** `Advertencia: instrucción no es soportada por esta versión [LONG].`

**Cuándo sale:** un comando empieza con una palabra reservada de ALGOL que MINGOL no soporta ([REQ-ALGOL-01](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/requerimientos.md#req-algol-01), [advertencia en el glosario](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-advertencia)). El resto de la línea se ignora, salvo un cierre que cierre un bloque abierto ([B4](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/cierres-tras-linea.md#b4)). No tiene código, no es un error y no impide invocar `a68g`. No cuenta como comando para el 216 y el 217 ([DS1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#ds1)). En una línea, se lista después de los errores.

`algol.mingol`:

```text
BEGIN
LONG x;
SKIP
END
```

```text
00001 BEGIN
00002 LONG x;
        Advertencia: instrucción no es soportada por esta versión [LONG].
00003 SKIP
00004 END
```

Este programa es válido: el archivo no tiene ningún `ERROR`.

<a id="codigos-retirados"></a>
## Códigos retirados

Estos números ya no se emiten al analizar un programa y no se reutilizan ([AE2](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/archivo-errores.md#ae2)).

<a id="e201"></a>
### 201 · Valor inicial que no corresponde al tipo (retirado)

**Texto histórico:** `ERROR 201: El valor inicial no corresponde al tipo INT de la variable a [1.5].`

**Estado:** retirado. Salía cuando el valor inicial de una declaración no correspondía al tipo. Como una declaración con valor inicial ya es error por sí misma ([210](#e210)), el 201 dejó de tener sentido ([S1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#s1), [S2](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#s2)).

<a id="e203"></a>
### 203 · Token que no puede iniciar una expresión (retirado)

**Texto histórico:** `ERROR 203: Token que no puede iniciar una expresión [EOF].`

**Estado:** retirado. El análisis de comandos ya no lo produce: las asignaciones y condiciones se leen como secuencias de tokens, y tras un error el parser se resincroniza sin cascadas de 203 ([S1](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/sintaxis.md#s1)). Solo queda en el núcleo del parser de Pratt conservado por la [decisión 6](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#decision-6), que un programa no alcanza.
