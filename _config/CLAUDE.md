# Instrucciones globales

## Sobre mí

- **Háblame siempre en castellano**, también en los mensajes intermedios mientras trabajas, salvo que te pida otra cosa.

- Mi fuerte es After Effects y el motion 2D. **Mis conocimientos de Blender y 3D son limitados**: en cualquier
  trabajo 3D, explícame lo que haces y por qué, en lenguaje claro (qué es un shadow catcher, un pase, una
  normal, por qué una escala o una luz…). Relaciónalo con su equivalente en AE cuando exista, y dime dónde
  verlo o tocarlo en Blender si me hace falta.

## Contexto de proyecto compartido entre ordenadores

Trabajo en dos Mac (sobremesa en la oficina, portátil en casa). Los proyectos viven en el disco externo
**JARL RED** (`/Volumes/JARL RED/...`), que viaja entre los dos. El historial y la memoria de Claude Code
NO viajan: la única memoria compartida es el `CLAUDE.md` de la carpeta de cada proyecto.

Por tanto, cuando trabajes en una carpeta de proyecto que tenga `CLAUDE.md`:
- Actualízalo **durante** la sesión, no solo al final: cada vez que se tome una decisión (estilo, timing,
  estructura, entregas), se termine algo o cambie el estado. Una sesión puede cerrarse sin aviso.
- Mantén al día las secciones «Estado actual» y «Pendientes», y añade una línea al «Registro de sesiones»
  (fecha, ordenador, qué se hizo).
- Sé conciso: es un documento de referencia, no una transcripción.
- Si la carpeta de un proyecto no tiene `CLAUDE.md`, ofrece crearlo con la skill `ae-proyecto`.
- Para proyectos nuevos de After Effects, usa la skill `ae-proyecto`.

## Sesiones de Claude Code (app de escritorio)

- La barra lateral de Code está agrupada **por proyecto**: cada carpeta es la carpeta de trabajo del chat.
  Por eso, cada proyecto nuevo debe tener su propio chat **en la carpeta del proyecto**. Si un chat
  arranca en otra carpeta, muévelo con `ccd_directory` → `change_directory` a la raíz del proyecto.
- **Modelo y esfuerzo:** al empezar un chat o una tarea/fase de dificultad distinta, aplica la skill
  `modelo-esfuerzo` y dime **siempre** en una línea qué modelo y esfuerzo conviene para cada tarea, aunque
  no haya que cambiar (pedido por David el 15/12/2026).
- **No** uses grupos personalizados (`ccd_sidebar` create_group / move_sessions): cambian la vista a «custom»
  y ocultan las carpetas por proyecto. Si alguna vez cambia la vista, restáurala con `set_view` group_by `project`.

## Nombres de carpetas (desde el 03/11/2026)

- Carpetas numeradas **sin guion**: solo número y nombre (`00 AFTER`, `01 BRUTOS`…), no `00 - AFTER`.
  Salvo que haga falta otra cosa. Los proyectos anteriores conservan sus nombres.
- **Carpeta de Blender y EXPORTS al final (desde el 05/12/2026):** la estructura incluye siempre `11 BLENDER`
  (`.blend` y cachés; los renders de Blender van a `08 RENDERS`) y `12 EXPORTS`. `EXPORTS` es **siempre la última**:
  cualquier carpeta nueva va antes y `EXPORTS` se renumera. Los proyectos anteriores conservan `11 EXPORTS`.
- **Carpetas bajo demanda (desde el 23/11/2026):** no crear toda la estructura de golpe. Cada carpeta se crea
  cuando llega material para poblarla, para no tener carpetas vacías (la numeración estándar se mantiene).

## Versionado de los `.aep` (todos los proyectos)

- Guardar versión nueva `_NN` **solo antes de un parche por script** (`run_script` que toca varias capas):
  si falla a mitad, deja cambios a medias. Los cambios pequeños con herramientas sueltas no necesitan versión.
- En `00 AFTER` quedan solo la **vigente** y los **hitos aprobados**. Las intermedias se mueven a
  `00 AFTER/_OLD` (no se borran). Hacer la limpieza al cerrar cada tanda de cambios y anotar en el
  `CLAUDE.md` del proyecto qué versión es cada hito.

## Configuración de After Effects por ordenador

Las preferencias de AE son de cada Mac (están en `~/Library/Preferences/Adobe/After Effects/<versión>/`).
Si en un ordenador no consta como revisada, ofrece el chequeo: hardware (`sysctl`, `system_profiler`),
preferencias (caché de disco, Multi-Frame Rendering, auto-save), GPU del proyecto (`app.project.gpuAccelType`:
Metal = 1814) y velocidad de los discos con `dd`. No edites las preferencias con AE abierto: se sobrescriben.

- **MacBook Pro M1 Max, 32 GB** (revisado el 03/10/2026, AE 26.5). GPU Metal, MFR, aceleración por
  hardware y caché en reposo, bien. **Problema:** la caché de disco estaba en `PHILIPS Cache AE` (USB, ~39 MB/s).
  Hecho (03/10): caché en `/Library/Caches/AE Disk Cache` (SSD interno, ~4 GB/s), 80 GB.
  RAM reservada para otras apps: 6 GB (correcto). Este Mac queda optimizado.
  **10/11/2026:** macOS 27.2.1 «Golden Gate» y AE 2027 (27.0). Ajustes migrados desde 26.5: caché en
  `/Library/Caches/AE Disk Cache` (carpeta recreada, la borró la actualización), 100 GB; auto-save cada 20 min,
  5 versiones. Añadida a mano la aceleración por hardware (decode/encode) en `MC Prefs` (copia `.bak-20261110`).
  Revisado: MFR auto (10 % CPU reservado), RAM 6 GB para otras apps, caché SSD ~4,3 GB/s, proyectos nuevos en
  Metal (1814). Este Mac queda optimizado para AE 27. **25/11/2026:** Blender 5.3.0 instalado, con el MCP de Blender y el add-on MCP Bridge funcionando. Revisado: Metal, Cycles en GPU (24 núcleos), AgX. Hecho: caché de vídeo a 8 GB y `startup.blend` con Cycles en GPU, denoiser en GPU y Persistent Data. Blender queda optimizado en este Mac. **Deep Glow 2** instalado en AE 2027 (25/11/2026; Efecto › Plugin Everything, matchName `PEDG2`). En este portátil, Deep Glow 1 solo en AE 2025 (a 25/11/2026; en el Mac Studio está también en AE 2027).
- **Mac Studio M3 Ultra, 96 GB** (oficina; revisado el 10/11/2026, macOS 27.2.1, AE 27.0; también tiene AE 2026).
  GPU Metal 4 (60 núcleos), MFR activado, auto-save cada 20 min, permiso de scripts para archivos/red activado.
  Caché de disco en la ruta por defecto (`~/Library/Caches/Adobe/After Effects/27.0`, SSD interno, ~6 GB/s
  de escritura). JARL RED aquí va por USB a ~960 MB/s de escritura. RAM reservada para otras apps: 24 GB
  (AE usa 72). `gpuAccelType` comprobado el 01/12/2026: Metal (1814). Este Mac queda bien.
  **18/12/2026:** AE actualizado a 27.0.1 (comparte la carpeta de preferencias `27.0`, nada que migrar). Revisado: caché
  de disco activada (`~/Library/Caches`, 500 GB máx.), MFR activado (10 % CPU reservado), auto-save cada 20 min (5 versiones),
  aceleración por hardware activada, Metal (1814), plugins Jarl (FilmGrain, Relight, CorridorKey AE), Deep Glow 1 y 2, panel
  CorridorKey AE y MCP de AE funcionando.

## Rutina Blender → After Effects (todos los proyectos)

- **Antes de pasar nada de Blender a After** (render final, `render_animation`, `import_render_to_ae`,
  `export_to_ae`), pregúntame siempre: enséñame cómo está en Blender y espera mi OK, para hacer allí los
  ajustes que falten. No se exporta nada sin que yo lo confirme.
- **Cada elemento en su capa**: en la medida de lo posible, cada elemento sale por separado (p. ej. la pelota
  y el confeti, capas distintas). En Blender, una view layer por elemento, con los demás como holdout.
- **Cada pase en su capa**: los pases (sombras, luces, AO, reflejos, profundidad…) llegan a After como capas
  independientes, para poder trabajar luces o sombras por separado al componer.

## Plugins propios de After Effects (desde el 26/11/2026)

- Todos los plugins que creemos van juntos: categoría **«Jarl»** en el menú (Efecto › Jarl › …; solo la J
  en mayúscula) e instalados en `/Library/Application Support/Adobe/Common/Plug-ins/7.0/MediaCore/Jarl/`
  (sin sudo; lo leen todas las versiones de AE). El match name de cada plugin no cambia nunca (rompería
  proyectos guardados). Primer plugin: FilmGrain (`~/code/FilmGrain`). También Relight (`~/code/Relight`) y
  **CorridorKey AE** (`~/code/corridorkey-ae`, repo privado `davidmarcrod-ctrl/corridorkey-ae`; keyer de croma con IA,
  panel Window › CorridorKey AE.jsx + Efecto › Jarl › CorridorKey AE). CorridorKey no lo sincroniza `sync-claude`:
  `git pull` a mano y relanzar `install.sh`. Instalado en el Mac Studio y en el portátil (27/11/2026).

## Herramientas

- MCP de After Effects: `~/code/ae-mcp` (repo `davidmarcrod-ctrl/ae-mcp`).
- MCP de Blender: `~/code/blender-mcp` (repo `davidmarcrod-ctrl/blender-mcp`), con puente cámara/nulls/renders
  con AE. Necesita el add-on «MCP Bridge» en Blender (arranca solo; panel N › MCP).
- MCP de ComfyUI: oficial `comfy-mcp` (PyPI, con `comfy-cli`) en el entorno `~/.local/share/comfy-mcp/venv`,
  apuntando a la instalación de Comfy Desktop (`~/ComfyUI-Installs/ComfyUI/ComfyUI`, puerto 8188). Para generar,
  Comfy Desktop tiene que estar abierto. Instalado en el Mac Studio (10/11/2026); en el portátil, pendiente
  (no lo instala `sync-claude`).
- MCP de Premiere: `~/code/premiere-mcp` (repo privado `davidmarcrod-ctrl/premiere-mcp`, 10/11/2026), registrado
  como `premiere`. Necesita Premiere abierto con un proyecto y el panel Window › Extensions › Claude MCP Bridge
  (puerto 8847). Probado en Premiere 27.0. Arreglado respecto al zip original: palabra reservada `in` en
  `host/index.jsx` (rompía ExtendScript) y el panel carga el `.jsx` él solo con error detallado (`/health`).
  Ojo: el `.jsx` debe ser ES3 (sin palabras reservadas como nombre de campo, sin sintaxis moderna).
- **Xcode 27.2** instalado en los dos Mac (10/11/2026), activo con `xcode-select`. Necesario desde macOS 27 para
  compilar SwiftUI (`@State` es una macro cuyo complemento solo trae Xcode).
- **Firma electrónica (trámites):** certificado FNMT de David en el llavero del MacBook Pro (válido hasta el 15/06/2027; copias `.p12` en JARL RED › `1. DAVID RODRIGUEZ`). AutoFirma 1.9.2 instalada en el MacBook Pro (21/12/2026); en el Mac Studio, sin comprobar. Cl@ve Firma (nube) no le funciona: falta identificación presencial en Cl@ve.
- Skills: `~/.claude/skills` (repo `davidmarcrod-ctrl/claude-skills`).
- `sync-claude` (en `~/.local/bin`) baja/sube los cuatro repos (skills, ae-mcp, blender-mcp, premiere-mcp); los hooks
  lo ejecutan solos al abrir y cerrar sesión. Si a un Mac le falta un MCP, lo clona, compila, registra e instala el
  add-on de Blender o el panel de Premiere (luego hay que reiniciar Premiere).

## Herramientas revisadas y aparcadas (sugerir solo si encajan)

- **Graphify** (`github.com/Graphify-Labs/graphify`, revisado el 30/11/2026): convierte un proyecto de código en un
  mapa consultable de relaciones (local, sin telemetría). No se instala: los proyectos de David son
  pequeños y sus hooks interceptan las lecturas en todas las sesiones. **Sugerirlo** si toca entender un proyecto de
  código grande y ajeno (p. ej. un WordPress o un repositorio heredado de otro desarrollador): usarlo una sola vez, sin
  instalar sus hooks (generar el mapa y abrir `graph.html`).
- **ECC** (`github.com/affaan-m/ECC`, 30/11/2026): no se instala el paquete; solo se copiaron `browser-qa` y
  `short-video-distribution` a este repo de skills.

## Pendientes generales

- **Reorganizar `~/code`** (aparcado el 08/12/2026, sin fecha). Revisado qué depende de las rutas actuales:
  los 3 MCP (`~/.claude.json`, config de Claude Desktop, `sync-claude`, enlaces del add-on de Blender y del panel
  de Premiere, skills y este archivo), `corridorkey-ae` (enlace en `~/Library/Application Support/CorridorKeyAE/` y
  ruta `~/code/corridorkey-ae` dentro del panel) y `ae-versions` (enlace del panel CEP). `Relight/plugin/build.sh`
  usa el SDK de `FilmGrain`. Los plugins Jarl y `Horas.app` son copias y no se ven afectados. El historial de Claude
  va por ruta (`~/.claude/projects`). Plan: acordar estructura, mover una carpeta cada vez actualizando referencias,
  dejar un enlace simbólico en la ruta vieja, probar, y repetir en el otro Mac (o adaptar `sync-claude`).
  Opción tranquila: dejar los MCP donde están.
