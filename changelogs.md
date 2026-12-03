# Changelog

## 1.0.3

- Fix: the floating button stayed visible on top of every screen
  (Settings, plugin manager, file browser, other full-screen pages) and
  over non-editor tabs. It now shows only on the editor screen: it hides
  while any page other than the main one (`wc-page#root`) is open, or
  while the active tab is not a text editor. The "Show floating button"
  setting still applies.
- Change: removed the white dot in the button's top right corner while
  locked. The colored button is now the only locked indication.

## 1.0.2

- Fix (root cause of both persisting bugs): the settings panel's 3rd
  argument to `setPluginInit` was wired with one `cb` per list item.
  Acode only calls a single, shared `cb(key, value)` for the whole
  `list`, so those per-item callbacks were never invoked at all - toggling
  any checkbox genuinely did nothing. Confirmed by inspecting a working
  reference plugin (Pinch to Zoom) and matching its exact `{ list, cb }`
  shape.
- Fix: settings resetting on every app restart. `window.localStorage` is
  not the storage Acode persists for plugins. Settings are now stored the
  same way the working reference plugin does it: inside Acode's own
  settings module, at `acode.require("settings").value[PLUGIN_ID]`,
  written to disk via `settings.update(false)`. `state` is now a live
  reference into that object, migrated on load (missing keys filled in,
  obsolete keys dropped) instead of a local copy in `localStorage`.

## 1.0.1

- Fix: "Show floating button" and "Double tap to toggle" were ignored when
  turned off (superseded by the 1.0.2 fix above - the real cause was the
  cb wiring, not value typing, though the added type coercion is kept as
  extra robustness).
- Fix: "Max delay between touches" not persisting (superseded by 1.0.2).
- Change: the double-tap gesture no longer triggers on the text-editing
  area. It now targets the active file's tab (editorManager.activeFile.tab
  - the element where you select/close the current working file), and
  re-binds automatically whenever you switch, open, or close a file.

## 1.0.0

- Primera versión.
- Botón flotante arrastrable para bloquear/liberar el teclado.
- Gesto de doble toque como alternativa al botón (configurable).
- Compatibilidad con CodeMirror 6 y con el motor legado Ace.
- Comando "Alternar bloqueo del teclado" (Ctrl-Alt-K).
- Ajustes: mostrar/ocultar botón, activar/desactivar doble toque, retardo
  del doble toque.
