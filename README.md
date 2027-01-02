# Agenda 2027

Agenda personal de una sola página (`index.html`): calendario (día, semana, mes, año), tareas, hábitos, metas, eventos, notas, estadísticas y temporizador de concentración.

- **Instalable y sin conexión**: `manifest.json` + `sw.js` (PWA). Los datos se guardan en el navegador y se sincronizan con Firebase al iniciar sesión.
- **Copias de seguridad**: Configuración → exportar JSON/CSV; los eventos se exportan a `.ics` (Apple Calendar).
- **Festivos**: calendario de Colombia 2027.

## Publicar
Sirve la carpeta con cualquier hosting estático (p. ej. GitHub Pages). El service worker solo funciona sobre HTTPS o `localhost`.

## Seguridad (Firebase)
La `apiKey` de Firebase en `index.html` es pública por diseño; la protección real son las **reglas de la base de datos**. Deben limitar la lectura/escritura a cada usuario, por ejemplo:

```json
{ "rules": { "agenda": { "$uid": { ".read": "auth.uid === $uid", ".write": "auth.uid === $uid" } } } }
```

Si sube una versión nueva, cambia `CACHE` en `sw.js` para forzar la actualización en los dispositivos.
