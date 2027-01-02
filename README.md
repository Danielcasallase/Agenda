# Agenda 2027

Agenda personal de una sola página (`index.html`): calendario (día, semana, mes, año), tareas, hábitos, metas, eventos, notas, estadísticas y temporizador de concentración.

- **Instalable y sin conexión**: `manifest.json` + `sw.js` (PWA). Los datos se guardan en el navegador y se sincronizan con Firebase al iniciar sesión.
- **Copias de seguridad**: Configuración → exportar JSON/CSV; los eventos se exportan a `.ics` (Apple Calendar).
- **Festivos**: calendario de Colombia 2027.

## Añadir rápido
El campo de arriba entiende frases en español y decide si es evento o tarea (con hora o palabras como *reunión*, *cita*, *vuelo* es evento):

- `Reunión con Ana mañana 3pm`
- `Pagar arriendo el 5`
- `Cita con el doctor el viernes a las 10:30`
- `Cumpleaños de mamá 15 de marzo` (se repite cada año)
- `t: Almuerzo hoy` / `e: Llamar a Juan` fuerzan tarea o evento.

Debajo del campo se ve cómo lo interpretó y puedes cambiar el tipo antes de pulsar Enter. Todo se puede deshacer. En el computador, la tecla `n` enfoca el campo; el botón «+» abre el formulario completo con selector Evento/Tarea. Doble clic en un día del calendario crea un evento ahí.

## Publicar
Sirve la carpeta con cualquier hosting estático (p. ej. GitHub Pages). El service worker solo funciona sobre HTTPS o `localhost`.

## Seguridad (Firebase)
La `apiKey` de Firebase en `index.html` es pública por diseño; la protección real son las **reglas de la base de datos**. Deben limitar la lectura/escritura a cada usuario, por ejemplo:

```json
{ "rules": { "agenda": { "$uid": { ".read": "auth.uid === $uid", ".write": "auth.uid === $uid" } } } }
```

Si sube una versión nueva, cambia `CACHE` en `sw.js` para forzar la actualización en los dispositivos.
