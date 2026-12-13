# CLAUDE.md — Plataforma de exámenes de Calvary Christian School

Guía para trabajar en este repositorio. Describe cómo está la página y las reglas para que **cada maestro tenga sus propias pruebas** sin mezclarse con las de otros ni con el proceso de admisión. La interfaz, los comentarios y los mensajes de commit están **en español**.

## Qué es
Sitio estático (HTML + CSS + JavaScript con módulos ES) con **Supabase** (Auth, Postgres con RLS y funciones RPC) como backend. No hay compilación ni gestor de paquetes.

- **Estudiantes**: sin cuenta. Entran con código del examen + nombre + correo.
- **Maestros**: cuenta de Supabase Auth. Crean y revisan sus exámenes.
- **Administración**: cuenta con `role = 'admin'` en `profiles`. Ve las pruebas de admisión, hace entrevistas, coevaluaciones y reportes.

## Cómo correrlo
```bash
python -m http.server 8000
```
- Abrir http://localhost:8000 (la cámara exige localhost o HTTPS).
- `config.js` lleva la URL y la *anon key* de Supabase (pública por diseño; la seguridad la dan las políticas RLS). Ojo: apunta a la base real, también en local.
- La base se crea ejecutando **`supabase/schema.sql` completo** en Supabase → SQL Editor. Se puede volver a ejecutar entero, y hay que hacerlo después de cada cambio de esquema.
- No hay tests automáticos ni linter. Revisión rápida de sintaxis: `node --input-type=module --check < archivo.js`.

## Estructura
```
index.html · styles.css · config.js · supabase/schema.sql
js/main.js      punto de entrada: registra views/loaders/acts y conecta los clics
js/events.js    eventos input/change (editor de examen, respuestas del estudiante)
js/core/        config (cliente sb), state, router, api (q, rpc, fullExam, EXAM_COLS), ui, util, run,
                levels, profile, report-calc, report-pdf, interview-rubrics, coeval-rubric
js/features/    auth · exams · rubrics · results · student · audio · interviews · coeval · reports
```
Cada archivo de `features/` exporta `views` (HTML), `loaders` (datos previos) y `acts` (botones `data-act`). Para una pantalla nueva: crear el archivo, exportar esos objetos, añadirlo en `main.js` y, si exige sesión o rol, en las listas de `router.js`.

## Convenciones
- Los botones usan `data-act`; un solo listener en `main.js` ejecuta la acción y muestra los errores como toast.
- Todo texto del usuario o de la base se escapa con `esc()` antes de ir a `innerHTML`.
- Panel: `q(sb.from(...))`. RPC: `rpc(nombre, args)` (solo reintenta guardado, alertas y fotos).
- El listado de exámenes no baja las preguntas (pesan MB por los audios): usar `EXAM_COLS`; `fullExam(id)` solo al editar, exportar o ver un intento.
- Estado compartido en `state` (`js/core/state.js`); no reasignar variables importadas.
- Código denso, comentarios breves, sin dependencias nuevas. No reformatear archivos enteros (finales de línea de Windows).

## Datos (Supabase)
| Tabla | Para qué |
|---|---|
| `profiles` | Rol: `teacher` (por defecto) o `admin`. No se cambia desde la app. |
| `exams` | `owner`, `code` único, `minutes`, `camera`, `shuffle`, `show_score`, `questions` (jsonb), `rubric_id`/`levels`, **`admission`**, **`close_on_leave`**. |
| `attempts` | Un intento por correo y examen, `token` secreto, respuestas, nota, `flags` (alertas). |
| `shots` | Fotos de cámara (máx. 30 por intento; se purgan a los 60 días). |
| `rubrics` | Tipos `exam` (maestro), `report` e `interview` (administración). |
| `interviews`, `coevaluations`, `report_overrides` | Solo administración. |
| `reports`, `report_entries` | Sistema antiguo, sin uso. |

Preguntas: `{id, type: 'mc'|'text', text, options, correct, answers, points, audio?, plays?}`. Las de `text` se comparan sin mayúsculas, acentos ni espacios de más.

## Cada maestro con sus pruebas (regla central)
1. Cada maestro solo ve y edita **sus** exámenes y resultados. Lo impone RLS en el servidor, no solo la interfaz.
2. **«Es prueba de admisión»** (`exams.admission`): marcada, la administración la ve y cuenta en Reportes y Coevaluación; sin marcar, la administración no la ve (RLS en `exams`, `attempts`, `shots` y `admin_set_score`). Los exámenes antiguos quedaron como admisión; los nuevos nacen sin marcar.
3. **«Cerrar al salir»** (`exams.close_on_leave`, opcional): al cambiar de pestaña o minimizar, el examen se envía solo y queda una alerta. Perder el foco **solo deja alerta, no cierra** (decisión del usuario).
4. Cada maestro puede importar/exportar JSON, copiar el enlace `#/examen/CODIGO` y enviar exámenes a otro maestro (`transfer_exams`).
5. Las rúbricas de examen son privadas de cada maestro.

### Alta de un maestro
Profesores → Crear cuenta (confirmar el correo si Supabase lo exige). El perfil se crea solo con rol `teacher`. Para nombrar a la administración, una vez en el SQL Editor:
`update public.profiles set role = 'admin' where email = 'correo@colegio.edu';`

### JSON de un examen
```json
{ "title": "…", "code": "7MAT1S4", "minutes": 90, "admission": false, "close_on_leave": false,
  "camera": false, "shuffle": false, "show_score": true,
  "questions": [ {"id": "q1", "type": "text", "text": "…", "answers": ["3/4", "3 / 4"], "points": 2},
                 {"id": "q2", "type": "mc", "text": "…", "options": ["a", "b"], "correct": 1, "points": 1} ] }
```
Si el código ya existe, al importar se le añade un sufijo.

## Estudiante y seguridad
- El estudiante nunca accede a las tablas: solo RPC `student_*`, que no devuelven respuestas correctas. La nota se calcula en el servidor.
- El `token` del intento permite reanudar tras recargar; el tiempo se valida en el servidor (30 s de gracia).
- Alertas: cambio de pestaña, pérdida de foco, copiar/pegar, cámara desconectada, reingreso. Es disuasorio: no detecta un segundo dispositivo ni programas que no quitan el foco.
- RPC nuevas: `security definer` con `set search_path`, revocar a `public` antes de otorgar a `anon, authenticated`.

## Al cambiar cosas
- Consultas nuevas: apoyarse en RLS (`owner`) y, si son de admisión, filtrar por `exams.admission`.
- Columna nueva: `alter table … add column if not exists …` en `schema.sql` antes del `notify pgrst`, actualizar `EXAM_COLS` si hace falta y documentar en `README.md`.
- Avisar siempre que hay que **volver a ejecutar `supabase/schema.sql`**.
- Commit, merge y push **solo cuando el usuario lo pida**. `main` es la rama de publicación.
