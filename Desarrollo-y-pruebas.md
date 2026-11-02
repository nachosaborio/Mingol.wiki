# Desarrollo y pruebas

Esta página es para quien quiere cambiar el compilador: cómo compilarlo, cómo están armadas las pruebas y qué hace la integración continua. Para usar el compilador sin tocar el código, ver [[Introducción y uso|Introduccion-y-uso]]. Para saber cómo está construido por dentro, ver [[Arquitectura del compilador|Arquitectura-del-compilador]].

Todos los enlaces al código apuntan al commit [`8d8857b`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/README.md), así que las líneas citadas no cambian aunque el repositorio avance.

## Compilar

Hace falta el JDK 17 y Apache Ant 1.10 (o NetBeans 12.6, que abre la carpeta [`nbproject/`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/nbproject/project.properties)), según los [requisitos del `README.md`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/README.md#requisitos). El código usa funciones en vista previa de Java 17, así que se compila y se ejecuta con `--enable-preview`. Lo fija [`nbproject/project.properties`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/nbproject/project.properties): `javac.source=17`, `javac.target=17`, `javac.compilerargs= --enable-preview` y `run.jvmargs=-ea --enable-preview`. El [`build.xml`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/build.xml) es el que genera NetBeans: importa [`nbproject/build-impl.xml`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/nbproject/build-impl.xml), que define los objetivos `compile`, `jar` y `clean`.

Desde la raíz del repositorio:

```powershell
ant compile
```

El resultado son las clases en `build\classes`. Se confirma que terminó bien buscando `BUILD SUCCESSFUL` en la salida ([R2 de críticos](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/criticos.md#criticos-r2)).

Tres cuidados, porque el repositorio versiona archivos que Ant regenera:

- **Nunca `ant clean`.** Borra las carpetas `build` y `dist` enteras ([`-do-clean`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/nbproject/build-impl.xml#L1742)), y `dist/Mingol.jar` está versionado ([R3 de críticos](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/criticos.md#criticos-r3)).
- **`ant jar` regenera `dist/Mingol.jar`**, que es el jar versionado. En las specs del proyecto se ejecutó solo cuando hacía falta y con permiso del usuario ([R3 del área 5](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/entrada-ejecucion.md#entrada-ejecucion-r3)). El CI sí lo ejecuta, pero en su propia copia del repositorio.
- **`ant compile` reescribe `build/built-jar.properties`**, que también está versionado. Después de compilar se restaura con git:

```powershell
git checkout -- build/built-jar.properties
```

Las clases de `build/classes` también están versionadas, así que cualquier compilación las marca como modificadas. Eso es esperado.

## Ejecutar desde las clases

Para probar un cambio sin armar el jar, se ejecuta la clase principal directamente ([`README.md`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/README.md#compilar-y-ejecutar)):

```powershell
java --enable-preview -cp build\classes Mingol.Mingol <archivo>.mingol
```

El `-errores.txt` y el `.a68` se escriben en la carpeta actual. Conviene ejecutarlo desde una carpeta de `%TEMP%` (con la ruta completa a `build\classes`) y sobre una copia del programa: nunca sobre `proyecto.mingol` de la raíz, que está versionado ([R5 de críticos](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/criticos.md#criticos-r5)).

## Tipos de prueba

El proyecto no usa JUnit: cada área tiene un **arnés**, un programa Java con un `main` que recibe un **modo** (`unitarias`, `propiedades`, etc.) y corre un grupo de casos. Sale con 0 si todos dan OK, con 1 si alguno da FALLA y con 2 por uso incorrecto, como documenta el encabezado de [`PruebasCriticos`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/tests/arneses/PruebasCriticos.java#L12). Los modos usan cuatro tipos de prueba:

- **Prueba unitaria.** Comprueba un caso concreto escrito a mano: un programa pequeño y la lista exacta de mensajes que debe dar, o una llamada a un método con su resultado esperado. Si el compilador da otra cosa, el caso falla. Es el modo `unitarias` de cada arnés.
- **Prueba de propiedades.** En lugar de casos fijos, genera cientos de programas al azar (con semillas fijas, para que una falla se pueda repetir) y comprueba una regla que debe cumplirse para todos: por ejemplo, que un programa válido no dé mensajes, o que una mutación conocida dé exactamente su error. La respuesta correcta la calcula un **oráculo**, el código que sabe qué mensajes deberían salir ([`#termino-oraculo`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-oraculo)). Es el modo `propiedades`.
- **Prueba de preservación.** Comprueba que lo que no debía cambiar con un arreglo siga igual que antes. Corre los mismos programas que antes del arreglo y compara las salidas con las guardadas. Es el modo `preservacion`.
- **Captura golden.** Es la foto de referencia que usa la preservación: las salidas del compilador sobre decenas de programas, guardadas en una carpeta de `%TEMP%` antes de tocar el código de un área (modo `capturar`). Las capturas nunca se regeneran: si se regeneraran después del arreglo, dejarían de mostrar el comportamiento anterior ([`#termino-captura-golden`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-captura-golden), regla [R9](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/semantica.md#semantica-r9)).

Algunos arneses tienen además un modo `exploracion`. Se escribió antes de cada arreglo para confirmar que el defecto existía: debía fallar en el código sin arreglar. Hoy lo que cuenta en ese modo es el total.

Los casos que podrían colgarse corren en un **proceso hijo**: el arnés lanza otro `java` con un límite de tiempo y de memoria, y si no termina a tiempo lo mata y marca el caso como fallido ([`#termino-proceso-hijo`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/generales.md#termino-proceso-hijo)). Los modos internos `hijo`, `hijotp`, `hijopres`, `hijolote` y parecidos son la parte que corre dentro del hijo; no se llaman a mano.

## Los arneses

Están en [`tests/arneses/`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/tests/arneses/RunTestProyecto.java). Son clases sin paquete, se compilan contra `build\classes` y trabajan siempre en una carpeta de `%TEMP%`. Nunca ejecutan el `a68g` real: usan `java.exe` como sustituto ([`README.md`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/README.md#pruebas)). Los modos de la tabla salen del mensaje `Uso:` de cada arnés (el enlace va a esa línea).

| Arnés | Qué prueba | Modos públicos | Modos internos | En CI |
| --- | --- | --- | --- | --- |
| [`RunTestProyecto`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/tests/arneses/RunTestProyecto.java#L19) | Ayudante, no arnés de casos: llama por reflexión a `TestProyecto` de [`Mingol`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/src/Mingol/Mingol.java) sobre un fuente y escribe sus salidas sin invocar `a68g`. Imprime `TestProyecto=true` o `TestProyecto=false`. | Ninguno: recibe `<archivo>[.mingol]` ([no tiene modos](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/tests/arneses/RunTestProyecto.java#L43)) | — | Solo se compila |
| [`PruebasArchivoErrores`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/tests/arneses/PruebasArchivoErrores.java#L310) | Área 1: el `-errores.txt` (copia numerada, mensajes con 8 espacios, formato y orden por categoría), que el evaluador corra siempre y que el programa sea válido solo sin `ERROR`. | `ejemplos`, `unitarias`, `propiedades`, `main` | `hijo`, `hijopres` | `ejemplos`, `unitarias`, `propiedades`, `main`; con `-ea`: `ejemplos`, `unitarias` |
| [`PruebasCriticos`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/tests/arneses/PruebasCriticos.java#L130) | Los críticos: abortos, cuelgues e invocación de `a68g` (búsqueda, rechazo de `.bat`/`.cmd`, `main` con entorno controlado). | `unitarias`, `main` | `hijopres`, `hijoparser` | `unitarias`, `main`; con `-ea`: `unitarias` |
| [`PruebasLexico`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/tests/arneses/PruebasLexico.java#L117) | Área 2: el analizador léxico (identificadores, comentarios, constantes, longitud de línea, operadores, palabras reservadas) y sus 1xx. | `exploracion`, `capturar [--sobrescribir]`, `preservacion`, `unitarias`, `propiedades` | `hijotp`, `hijofor`, `hijocap` | `unitarias`, `propiedades`; con `-ea`: `unitarias` |
| [`PruebasSintaxis`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/tests/arneses/PruebasSintaxis.java#L173) | Área 3: el analizador sintáctico, y desde los pendientes 2, 3 y 12 los cierres pegados, las palabras de MINGOL en posición de comando y lo que sigue a `BEGIN`, una etiqueta, `ELSE` o ALGOL. | `exploracion`, `capturar [--sobrescribir]`, `preservacion`, `unitarias`, `propiedades`, `cierres`, `palabras`, `restos` | `hijotp`, `hijocap`, `hijolote` | `unitarias`, `propiedades`; con `-ea`: `unitarias` |
| [`PruebasSemantica`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/tests/arneses/PruebasSemantica.java#L129) | Área 4: el analizador semántico (variables y etiquetas, `GOTO` hacia adelante, tipos en la asignación, `CHAR`, `FOR`, `read` y `print`). | `exploracion`, `capturar [--sobrescribir]`, `preservacion`, `unitarias`, `propiedades` | `hijotp`, `hijocap`, `hijolote` | `unitarias`, `propiedades`; con `-ea`: `unitarias` |
| [`PruebasEntrada`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/tests/arneses/PruebasEntrada.java#L171) | Área 5: lectura del fuente, nombre y extensión, salidas, `.a68` y código de salida de `a68g` (con un eco en lugar del `a68g` real). | `exploracion`, `capturar [--sobrescribir]`, `preservacion`, `unitarias`, `main` | `hijoprep <argumento>`, `hijoref <archivo>` | `unitarias`, `main`; con `-ea`: `unitarias` |

Los modos `cierres`, `palabras` y `restos` de `PruebasSintaxis` también están incluidos en `unitarias` y `propiedades`, para que corran en el CI ([encabezado del arnés](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/tests/arneses/PruebasSintaxis.java#L52)).

`PruebasArchivoErrores` y `PruebasCriticos` ya no tienen `capturar` ni `preservacion`: se retiraron en el commit `0d3ad25` porque su captura golden ya no existía y comparaban el formato viejo ([pendientes 8 y 9](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/arneses-limpieza.md#arneses-limpieza)). Hoy un modo retirado da `Modo desconocido`.

Los modos `exploracion`, `capturar` y `preservacion` no corren en el CI: dependen del código sin arreglar y de capturas que solo existen en el `%TEMP%` del equipo donde se tomaron, y en el caso de `PruebasEntrada` también del jar viejo de `dist\` ([comentarios del script](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/tests/ci/ejecutar-pruebas.ps1#L111)).

## Compilar y correr un arnés

Los siete se compilan juntos contra las clases del compilador, a una carpeta de `%TEMP%` (así lo hace el [script de CI](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/tests/ci/ejecutar-pruebas.ps1#L46)). Antes hace falta `ant compile`. Desde la raíz del repositorio:

```powershell
javac -encoding UTF-8 -cp build\classes -d "$env:TEMP\arnes" tests\arneses\RunTestProyecto.java tests\arneses\PruebasArchivoErrores.java tests\arneses\PruebasCriticos.java tests\arneses\PruebasLexico.java tests\arneses\PruebasSintaxis.java tests\arneses\PruebasSemantica.java tests\arneses\PruebasEntrada.java
```

Cada arnés se corre desde su carpeta de trabajo de `%TEMP%`, nunca desde el repositorio. El classpath lleva las clases del compilador y las del arnés:

```powershell
New-Item -ItemType Directory -Force "$env:TEMP\mingol-errores" | Out-Null
Set-Location "$env:TEMP\mingol-errores"
java --enable-preview -cp "<repositorio>\build\classes;$env:TEMP\arnes" PruebasArchivoErrores unitarias
```

Las carpetas de trabajo que usa el script son `mingol-errores`, `mingol-criticos`, `mingol-lexico`, `mingol-sintaxis-arnes`, `mingol-semantica-arnes` y `mingol-entrada-arnes`, todas dentro de `%TEMP%` ([script](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/tests/ci/ejecutar-pruebas.ps1#L91)). La mayoría de los arneses tienen guardias: se niegan a correr si la carpeta actual es el repositorio, y varios también fuera de `%TEMP%`.

Para correr con aserciones de Java activadas se agrega `-ea` antes de `--enable-preview`; los procesos hijo lo heredan. NetBeans ejecuta con `-ea`, por eso el CI hace una segunda pasada con aserciones.

Para correr todo de una vez, el mismo script del CI sirve en local ([`README.md`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/README.md#pruebas)). Con `-SinEa` omite la segunda pasada:

```powershell
powershell -ExecutionPolicy Bypass -File tests\ci\ejecutar-pruebas.ps1
```

## Integración continua

El flujo de GitHub Actions está en [`.github/workflows/ci.yml`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/.github/workflows/ci.yml). Corre en cada push a `main`, en cada pull request a `main`, a mano y al subir una etiqueta `v*` ([`on:`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/.github/workflows/ci.yml#L6)). Tiene dos jobs:

- **Compilar y probar** (`build-test`), en [`windows-2022`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/.github/workflows/ci.yml#L22), porque los arneses usan `java.exe` como `a68g` falso y rutas de Windows.
- **Publicar release** (`release`), en [`ubuntu-latest`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/.github/workflows/ci.yml#L82), solo con una etiqueta `v*`: baja el jar del primer job y crea un Release de GitHub con él.

```mermaid
flowchart TD
    A[Obtener el código] --> B[Instalar JDK 17 Temurin]
    B --> C[Compilar: ant compile]
    C --> D[Correr los arneses:<br/>ejecutar-pruebas.ps1]
    D --> E[Generar el .jar: ant jar]
    E --> F[Probar el .jar sin argumentos:<br/>debe mostrar Uso: y salir con 1]
    F --> G[Guardar el .jar<br/>artefacto Mingol-jar]
    D -. si algo falló .-> H[Guardar los logs<br/>artefacto logs-pruebas]
    G --> I{¿Etiqueta v*?}
    I -- sí --> J[Job release: bajar el .jar<br/>y crear el Release]
    I -- no --> K[Fin]
```

### El script de pruebas

[`tests/ci/ejecutar-pruebas.ps1`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/tests/ci/ejecutar-pruebas.ps1) exige `build\classes` ya compilado, compila los siete arneses en `%TEMP%\arnes` y corre cada modo en su carpeta de trabajo, con un log por corrida (`<Clase>-<modo>[-ea].log`). Sale con 1 si alguna corrida falla. En GitHub Actions, además, muestra las fallas como anotaciones del run.

Son **21 corridas** ([encabezado](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/tests/ci/ejecutar-pruebas.ps1#L5), contadas en los bucles del script):

| Arnés | Primera pasada | Con `-ea` | Total |
| --- | --- | --- | --- |
| `PruebasArchivoErrores` | `ejemplos`, `unitarias`, `propiedades`, `main` | `ejemplos`, `unitarias` | 6 |
| `PruebasCriticos` | `unitarias`, `main` | `unitarias` | 3 |
| `PruebasLexico` | `unitarias`, `propiedades` | `unitarias` | 3 |
| `PruebasSintaxis` | `unitarias`, `propiedades` | `unitarias` | 3 |
| `PruebasSemantica` | `unitarias`, `propiedades` | `unitarias` | 3 |
| `PruebasEntrada` | `unitarias`, `main` | `unitarias` | 3 |
| **Total** | 14 | 7 | **21** |

La [primera pasada](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/tests/ci/ejecutar-pruebas.ps1#L105) y la [pasada con aserciones](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/tests/ci/ejecutar-pruebas.ps1#L128) son los dos bloques del script.

## Trampas

- **El `-errores.txt` está en Cp1252.** El compilador lo escribe en la codificación nativa de Windows. Leído como UTF-8, `válida` o `Carácter` salen rotos. En PowerShell: `[IO.File]::ReadAllText($ruta, [Text.Encoding]::GetEncoding(1252))`. Los logs que deja `>` de PowerShell, en cambio, quedan en UTF-16 ([R6 del léxico](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/lexico.md#lexico-r6)).
- **No ejecutar sobre `proyecto.mingol` de la raíz.** Está versionado; se usa una copia en `%TEMP%` ([R5 de críticos](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/criticos.md#criticos-r5)).
- **Restaurar `build/built-jar.properties`** después de cada `ant compile` ([R2 de críticos](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/docs/decisiones/criticos.md#criticos-r2)), y nunca `ant clean`.
- **El `TEMP` del runner de GitHub es una ruta corta 8.3** (`RUNNER~1`) y los arneses comparan rutas como texto. Por eso el paso de los arneses pone `TEMP` y `TMP` en `runner.temp`, que es una ruta larga ([`ci.yml`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/.github/workflows/ci.yml#L43)).
- **En Windows PowerShell 5.1, redirigir solo la salida estándar del script** (`> log`): si también se redirige la de errores, el aviso `unchecked` de `javac` lo corta ([`README.md`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/README.md#pruebas)).

Las reglas de trabajo de cada spec (cómo compilar, qué no tocar, codificación) están en [`DECISIONS.md`](https://github.com/nachosaborio/Mingol/blob/8d8857b3d18850291a9e777e6c53af1bdd35d727/DECISIONS.md), y cómo se usaron en [[Metodología y decisiones|Metodologia-y-decisiones]].
