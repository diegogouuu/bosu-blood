# Handoff — Bosu Blood

Fecha: 2026-12-29 (sesión 3)

## Objetivo actual

Reescribir Bosu en Blood con UI nativa de Blood (pkg/ui), sin GTK. GTK queda como
respaldo y referencia hasta paridad funcional. Etapa actual: vertical slice "Hoy"
con la rutina completa de 19 ejercicios y nombres de sección.

## Estado: vertical slice "Hoy" funcional y verificada visualmente

`blood check` → `ok: check`. `blood test` → 3/3 passed. `blood run` abre ventana
"Bosu" 420x640 (app id `bosu`) con:

- Encabezado "Hoy" + menú `⋮` (Referencias / Preferencias / Acerca de Bosu).
- Nombre de la rutina y progreso "N de 19 ejercicios".
- Scroll vertical de los 19 ejercicios con encabezado y pie fijos.
- Nombre de cada sección antes de sus ejercicios (encabezado 13.5 pt semibold,
  color muted): Calentamiento, Pared, Suelo, TRX, Barra, Estiramientos.
- Marcar ○/✓ por ejercicio (palomita verde, fila atenuada, contador actualiza).
- Botón "Descansar"/"Continuar" con nota "Descansando…" (ámbar).
- Escape cierra el menú; páginas Referencias/Preferencias/Acerca de Bosu via `.Nav`.

Verificación visual de esta sesión (capturas niri + inyección de puntero uinput):
scroll de la lista completa, encabezados de sección visibles al hacer scroll,
marcar ejercicio (1 de 19), menú abierto con los 3 ítems, y "Descansando…" +
"Continuar". Todo responde.

## Cambios de código de esta sesión

- `main.blood`:
  - Nuevo `struct Section { title: str, count: u64 }` y campo `sections` en
    `AppData`; `flatten()` registra un Section por categoría con su conteo.
  - `hoy_draw()` recorre `sections` y emite el encabezado (`sec-<base>`) antes de
    las filas de cada grupo, manteniendo el índice global `i` para `Toggle(i)`.
  - La rutina de 19 ejercicios en 6 categorías (trabajo de sesión anterior) se
    conserva intacta.
- Tests: siguen 3 y pasan (uno se llama "flatten yields three exercises" pero
  ya asserta 19 ejercicios; nombre histórico, no tocar sin necesidad).

## Cómo verificar la UI en esta máquina (importante)

- `computer_use` capture devuelve pantalla negra y su click está sin consentimiento;
  NO usarlo aquí.
- Captura: `niri msg action screenshot-window --path <f>` (ventana enfocada antes).
- Geometría: `niri msg windows` → "Workspace-view position" de la ventana Bosu.
  La ventana flotante CAMBIA de posición al redimensionar/enfocar: recalcula las
  coordenadas de cada clic como posición + offset local antes de inyectar.
- Puntero: inyector propio sobre `/dev/uinput` (sin sudo):
  `/disk2/ai/profile/cache/scratch/uinput_inject {move|click} X Y` y
  `... wheel N` (N negativo = abajo). Recompilar: `gcc -O2 -o uinput_inject uinput_inject.c`.
- Coordenadas locales válidas del build actual (ventana 420x640): marca fila 0
  (36,198); chip Descansar (60,605); menú ⋮ (378,37); zona de scroll (210,400).

## Entorno / prerrequisitos ya resueltos (no repetir)

- wgpu-native v29 instalado por el usuario con sudo en `/usr/local`:
  `include/webgpu/{webgpu,wgpu}.h`, `lib/libwgpu_native.so`, `ldconfig`.
  Con eso `blood run` compila y abre ventana; `BLOOD_CC` y `wgpu-clang` sobran
  (el wrapper `wgpu-clang` sigue en el directorio, se puede borrar en limpieza).
- Fallback si el runner nativo falla raro: `rm -rf ~/.cache/blood/objs` (sin sudo).
- CLI: `~/.blood/bin/blood` (no está en el PATH de las shells no interactivas).
- Compositor: niri. Pantalla 2560x1440. Ventana GTK empaquetada `org.diego.Bosu`
  convive (no tocar).

## Git

- El directorio NO era repositorio. Esta sesión se hizo `git init` + commit
  checkpoint tras pasar tests 3/3 (primer commit del proyecto).
- Siguientes sesiones: `git status`, `git log --oneline -5`.

## Pendientes / siguientes pasos

- Persistencia local (almacenamiento) — no añadida todavía a propósito.
- Pantallas Progreso / Cuerpo y referencias (fotos/GIFs) por ejercicio.
- Quirk visual conocido: los chips del menú `⋮` no ocupan el ancho completo del
  panel (layout de pkg/ui, cosmético).
- Proyecto GTK hermano `/home/diego/Proyectos/bosu` intacto.