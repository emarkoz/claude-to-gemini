# GeminiClaude

[English](README.md) · Español

Un plugin de Claude Code que permite a Claude pasar trabajo rutinario a los modelos Gemini de Google. Claude escribe las instrucciones, la [CLI de Antigravity](https://antigravity.google/docs/getting-started/?tab=cli) (`agy`) las ejecuta en un modelo Gemini y la respuesta vuelve a Claude como el resultado de un subagente.

Úsalo para reservar el uso de Claude para el trabajo que necesita a Claude. Las búsquedas en muchos archivos, las primeras revisiones y las ediciones sencillas van a Gemini, que consume tu plan de Google AI.

```
✦ Gemini running  3 agents                               Hide
› Pre-publish secrets scan          gemini-3.8-flash-medium
› Review band render hook           gemini-4-argon-medium
› Check PLAN.md against code        gemini-4-hydrogen-low
```

## Qué incluye

- **Una herramienta `delegate` para Claude.** Claude llama a `mcp__GeminiClaude__delegate` con un modelo, una etiqueta corta e instrucciones completas. El plugin también añade una sección breve al prompt del sistema para que Claude considere Gemini cada vez que vaya a iniciar un subagente.
- **Ejecuciones en paralelo.** Una llamada acepta hasta 5 tareas y las ejecuta a la vez, con un proceso `agy` por tarea. Las respuestas vuelven juntas, cada una bajo el título de su tarea.
- **Una barra sobre el prompt.** Muestra qué agentes Gemini están en marcha y, después, el modelo, el tiempo, los tokens y el resultado de la última ejecución. Pulsa Hide para ocultarla; la siguiente ejecución la vuelve a mostrar.
- **Un selector opcional.** Activa `askOnSpawn` y se te preguntará "¿Claude o Gemini?" cada vez que Claude inicie un subagente.

## Requisitos

- Claude Code con soporte para módulos de hooks de plugins (mods).
- `agy`, la CLI de Antigravity, instalada y con sesión iniciada en una cuenta de Google cuyo plan la incluya. No hace falta clave de API.

Probado en Windows 11 con agy 1.5.9. Debería funcionar en otras plataformas siempre que `agy` esté en el `PATH`, pero no se ha probado.

## Instalación

En el prompt de una sesión de Claude Code en la terminal:

```
/plugin install GeminiClaude --marketplace emarkoz/GeminiClaude
```

Responde `y` para añadir el marketplace y elige un ámbito. O desde una shell:

```bash
claude plugin install GeminiClaude --marketplace emarkoz/GeminiClaude
```

Para instalar el plugin original, usa `Tu2525/GeminiClaude`.

En la app de escritorio, donde `/plugin` no funciona: haz clic en + junto al cuadro del prompt, luego en Plugins, Add marketplace con `emarkoz/GeminiClaude` y después Add plugin.

## Configurar agy

1. Instálalo (PowerShell en Windows; consulta la [documentación de Antigravity](https://antigravity.google/docs/getting-started/?tab=cli) para otras plataformas):

   ```powershell
   irm https://antigravity.google/cli/install.ps1 | iex
   ```

2. Ejecuta `agy` una vez e inicia sesión.
3. Comprueba que lista modelos:

   ```bash
   agy models
   ```

4. Dale los permisos que necesiten tus tareas en `~/.gemini/antigravity-cli/settings.json`. Sin interfaz, `agy` se salta en silencio cualquier acción que requiera aprobación y aun así termina con código 0, así que permite explícitamente lo que quieras:

   ```json
   {
     "permissions": {
       "allow": ["write_file(src/)", "command(regex:npm (test|run lint))"],
       "deny": ["command(git push)", "command(git commit)", "command(rm -rf)", "write_file(.git/)"]
     }
   }
   ```

   Sin reglas `allow`, Gemini todavía puede leer, buscar y revisar. Consulta la [documentación de permisos](https://antigravity.google/docs/permissions?tab=cli). No uses `--dangerously-skip-permissions`.

Después, inicia una nueva sesión de Claude Code. Si falta `agy` o no tiene sesión iniciada, el plugin no interfiere y la línea de estado muestra `gemini: agy not found or signed out`.

Con `readOnly` activado (el valor por defecto), el plugin añade sus propias reglas de denegación a cada ejecución, así que los permisos de escritura y de comandos de este paso solo cuentan si desactivas `readOnly`.

## Uso

Pídeselo a Claude con tus propias palabras:

- "Que Gemini encuentre todas las llamadas a `parseConfig`."
- "Pide a argon una primera revisión de este diff."
- "Lanza tres agentes Gemini a la vez: uno por paquete, cada uno listando sus exports sin usar."

Claude también elige Gemini por su cuenta para trabajo rutinario y autocontenido. Si nombras una familia de modelos (hydrogen, argon, flash), usa esa. Los modelos disponibles son los que `agy models` lista para tu cuenta.

Cada ejecución de Gemini empieza de cero: ve el directorio de trabajo pero nada de tu conversación, así que Claude tiene que escribirle instrucciones completas. Con `readOnly` desactivado, sus ediciones quedan en tu árbol de trabajo y se le indica a Claude que revise el diff antes de fiarse de él.

## Opciones

| Opción | Por defecto | Qué hace |
| --- | --- | --- |
| `readOnly` | activada | Los agentes Gemini pueden leer archivos, pero no editarlos, ejecutar comandos ni usar herramientas MCP. Cada ejecución recibe reglas de denegación de agy solo para esa sesión (`write_file(*)`, `command(*)`, `mcp(*)`, `execute_url(*)`), que se imponen a cualquier regla `allow` y a los espacios de trabajo de confianza de la configuración de agy; tu archivo de configuración de agy no se modifica. agy no tiene búsqueda de archivos ni listado de directorios propios (busca mediante comandos de shell y herramientas MCP), así que en modo solo lectura solo puede leer los archivos que se le indican por ruta: Claude encuentra los archivos con sus propias herramientas de búsqueda y nombra cada uno por su ruta absoluta en las instrucciones. Desactivada: decide la configuración de agy. |
| `projectWrites` | desactivada | Con `readOnly` activado, Gemini puede crear y editar archivos dentro de la carpeta de la sesión, nunca en `.git`, `.claude`, `CLAUDE.md`, `.mcp.json`, `.vscode`, `.github` ni otra configuración de agentes, editores o CI en la raíz del proyecto, y sigue sin poder ejecutar comandos, usar herramientas MCP ni abrir URLs. Las ejecuciones reciben `--mode accept-edits`, que aprueba solo las ediciones dentro del espacio de trabajo de agy (la carpeta de la sesión); agy en modo no interactivo rechaza todo lo demás, así que una escritura fuera de la carpeta aborta la ejecución. Se le indica a Claude que lea lo que escribió Gemini y corrija sus errores. Se ignora (sigue en solo lectura) cuando la carpeta de la sesión es tu carpeta de usuario, la raíz de una unidad o una carpeta que contiene tu carpeta de usuario. |
| `askOnSpawn` | desactivada | Antes de que arranque un subagente de Claude, pregunta si ejecutarlo en un modelo Gemini. Ofrece hasta tres modelos, primero Hydrogen y Argon. |
| `managerSession` | activada | Las llamadas a `delegate` bloquean el chat, así que Claude abre una sesión aparte con Haiku que ejecuta los agentes Gemini e informa del resultado. Desactivada: `delegate` se ejecuta en el chat principal. Necesita las herramientas de sesión de la app de escritorio; en una terminal simple recurre a una llamada directa. |
| `autoHaiku` | desactivada | Antes de que arranque un subagente de Claude, evalúa sus instrucciones y ejecuta en Haiku, sin preguntar, las triviales (una consulta, una búsqueda, una edición pequeña). Si Claude nombra un modelo, se respeta. |

## Límites

- **Claude espera al lote.** Las ejecuciones no van en segundo plano: una llamada vuelve cuando termina su última tarea.
- **30 minutos por tarea.** Pasado ese tiempo la ejecución se corta, incluso si ha dejado de producir salida.
- **5 tareas por llamada, 5 procesos agy a la vez.** En una sesión no corren más de 5 ejecuciones de `agy` al mismo tiempo, sumando llamadas a `delegate` y subagentes enviados a Gemini; las que pasan de ahí esperan una plaza libre y la barra las muestra en cola. 5 es una estimación de lo que aguanta el límite de uso del plan, ya que Google no lo publica. Es una sola constante, `MAX_PARALLEL`, en [register.tsx](GeminiClaude/hooks/register.tsx).
- **El límite es por sesión.** Otra sesión de Claude Code, incluida la sesión gestora de Haiku, ejecuta su propia copia del plugin con sus propias 5 plazas.
- **Un solo árbol de trabajo.** Las tareas en paralelo editan la misma carpeta, así que asígnales archivos que no se solapen.
- **Sin seguimiento.** Una ejecución de Gemini no se puede continuar; una segunda pregunta es una ejecución nueva.
- **Instrucciones de hasta 30 000 caracteres.** `agy` recibe el prompt como argumento de línea de comandos. Pon el contexto largo en un archivo y nómbralo en las instrucciones.
- **No solo Gemini.** `agy models` también puede listar modelos de otros proveedores, y el plugin ofrece todo lo que liste.

## Cómo funciona

El plugin es un único módulo de hooks, [GeminiClaude/hooks/register.tsx](GeminiClaude/hooks/register.tsx).

1. Al iniciar la sesión ejecuta `agy models` y registra la herramienta `delegate` con esos identificadores de modelo.
2. Para cada tarea ejecuta `agy -p "<instrucciones>" --model <modelo> --output-format stream-json` y sigue sus eventos: la herramienta que está usando, el recuento de tokens y el evento final con la respuesta, cualquier error y el uso de tokens.
3. Una ejecución fallida vuelve a Claude con una explicación clara, no como una respuesta vacía.

[PLAN.md](PLAN.md) contiene las notas de diseño y los motivos de cada decisión (en inglés).

## Desarrollo

```bash
claude plugin validate GeminiClaude
```

```bash
claude plugin test GeminiClaude
```

Las pruebas de [register.test.tsx](GeminiClaude/hooks/register.test.tsx) usan salida real de `agy` como datos de prueba. Para ejecutar el plugin desde una copia local, inicia Claude Code con `claude --plugin-dir GeminiClaude`.

## Mejoras de este fork

Correcciones de robustez de **Edgar Marcos** ([@emarkoz](https://github.com/emarkoz)), hechas con Claude Code:

- **No se pierden escrituras de ejecuciones paralelas.** Las actualizaciones de la lista de ejecuciones recientes, del contador de uso y del log de depuración pasan por colas, así que los agentes que terminan a la vez ya no sobrescriben las entradas de los demás.
- **La barra nunca se queda en "running".** Cada paso de limpieza tras una ejecución está protegido por separado, así que un fallo al escribir en el store ya no deja una ejecución terminada como si siguiera en marcha.
- **Una tarea que falla no arrastra a las demás.** Las tareas en paralelo se recogen con `Promise.allSettled`; la que falla informa de su error en su propia sección en lugar de hacer fallar toda la llamada.
- **Se cortan los bloqueos silenciosos.** El límite de 30 minutos usa su propio temporizador (`$.clock.after`), así que también se detiene una ejecución de `agy` que deja de producir salida.
- **Solo lectura por defecto.** La nueva opción `readOnly` (activada) pasa reglas de denegación de sesión a cada ejecución de agy, de modo que Gemini puede leer pero no editar archivos, ejecutar comandos ni usar herramientas MCP, aunque la configuración de agy lo permita o confíe en la carpeta. Probado en real: con las reglas, la lectura funciona y agy rechaza las escrituras y los comandos. Como agy no puede buscar ni listar sin comandos, se indica a Claude que encuentre primero los archivos y pase rutas absolutas.
- **El juez arne lee bien el veredicto de Haiku.** Toma el primer objeto JSON completo de la respuesta, así que el texto o las llaves extra alrededor del veredicto ya no lo hacen caer en M · medium.
- **El texto de la sesión gestora coincide con el modo solo lectura.** Con `readOnly` activado, a la sesión gestora de Haiku se le pide que transmita lo que encontraron los agentes, en lugar de revisar diffs que no pueden dejar.
- **El recuento de tokens queda fijado a la salida real de agy.** agy informa del uso una vez por llamada al modelo y esas llamadas suman el total de la ejecución; una prueba construida a partir de una ejecución real asegura que el plugin lo respete, incluso cuando una ejecución termina sin su evento final.
- **El campo de modelo describe lo que lista.** `agy models` también ofrece modelos de Claude y GPT-OSS, así que la herramienta `delegate` ya no llama modelo Gemini a todos.
- **Límite de procesos agy para toda la sesión.** Como máximo `MAX_PARALLEL` (5) ejecuciones de `agy` a la vez entre llamadas `delegate` distintas y subagentes enviados a Gemini, no solo dentro de una llamada; el resto espera en orden, se muestra en cola, y una ejecución fallida devuelve su plaza.
- **Escrituras limitadas al proyecto.** La nueva opción `projectWrites` deja que Gemini escriba solo dentro de la carpeta de la sesión, con `.git`, comandos, MCP y URLs aún denegados, y pide a Claude que revise y corrija lo que escriba. Probado en real con agy 1.5.9: las reglas `allow` con ruta, como `write_file(src/)`, nunca coinciden en Windows (ni siquiera con el nombre exacto del archivo), y `write_file(*)` dejó a Gemini escribir en otra unidad, así que el límite lo pone `--mode accept-edits`. La carpeta de usuario y las raíces de unidad vuelven a solo lectura (pruebas 3c a 3f).
- **Los archivos de configuración quedan fuera del alcance de las escrituras.** Además de `.git`, Gemini no puede escribir la configuración y memoria de Claude (`.claude/`, `CLAUDE.md`, `.mcp.json`), la de otros agentes, ni tareas de editor o CI (`.vscode/`, `.idea/`, `.github/`, `.husky/`), así que una ejecución no puede dejar algo que se ejecute o se cargue solo. Probado en real: las reglas de denegación aguantan rutas absolutas, con otras mayúsculas y con `sub/../`. Una regla de archivo solo coincide en la raíz del proyecto, así que un `CLAUDE.md` en una subcarpeta queda a la revisión de Claude.
- **Pruebas para lo que no tenía ninguna:** el selector `askOnSpawn`, `/gemini` y `/gemini log`, el panel de agentes, los botones Details y Hide de la barra, y el uso de la carpeta de instalación de agy cuando no está en el `PATH` (pruebas 31 a 39).
- **Pruebas de regresión** para el bloqueo, el recuento de uso en paralelo y la escritura de limpieza fallida (pruebas 25 a 27); además, el README y el PLAN coinciden ahora con el código (límite de 30 minutos, `stream-json`).

Plugin original de [Tu2525](https://github.com/Tu2525/GeminiClaude).

## Licencia

[MIT](LICENSE)
