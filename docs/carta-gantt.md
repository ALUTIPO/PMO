# Carta Gantt (V3.48.0)

Carta Gantt interactiva por proyecto, en las áreas Eléctrico y Fabricación (menú Proyectos).
No reemplaza ni modifica la página Planificación.

## Qué hace
- Pestañas Gantt, Actualizar, Tablero, Lista, Carga de trabajo e Historial.
- Grilla con jerarquía y WBS, edición en línea, deshacer/rehacer, barras arrastrables,
  dependencias, hitos, ruta crítica, programación automática y feriados de Chile.
- Actualización rápida del avance, con solicitud por WhatsApp o copia del mensaje.
- Ausencias tomadas de Personal; horas extras visibles en Carga de trabajo solo para
  los roles que ven la página de horas extras.
- Importa `.gan` (GanttProject) o la Planificación actual del proyecto; exporta CSV y `.gan`.
- En pantallas de menos de 760 px muestra lista y Actualizar.
- Grupos (V3.48.2): con un grupo seleccionado, «+ Tarea», «+ Grupo», «+ Hito» y «+ Agregar tarea»
  crean dentro de él; con una tarea seleccionada, debajo de ella. Una fila se mueve con Tab,
  arrastrándola sobre el grupo o con «Mover a grupo…» / «Sacar del grupo» (menú ⋯ y panel).
  Un grupo vacío muestra «—» y no cuenta en fechas ni avance.

## Datos
| Ruta | Contenido |
|---|---|
| `/gantt/{proyectoId}/tareas/{id}` | grupos, tareas e hitos |
| `/gantt/{proyectoId}/avances/{id}` | registro de avances |
| `/gantt/solicitudes/{id}` | solicitudes de actualización |
| `/gantt/meta` | versión del módulo |

Del resto del PMO se leen proyectos, personal (con ausencias) y horas extras. Solo se
escribe en la dotación al importar un `.gan` y elegir "Crear en la dotación" (requiere
permiso para gestionar Personal).

## Permisos
- Ver: cualquier usuario autenticado.
- Editar: Administrador, Jefe de Proyecto, Gerencia, Jefe de Servicios Eléctricos,
  Líder de Terreno, Jefe de Automatización y Jefe de Taller.
- El resto registra avance, pasos y comentario solo en las tareas donde está asignado
  (se le reconoce por nombre o correo en Personal).

## Reglas a pegar
Copiar la clave `"gantt"` de `docs/reglas-gantt.json` dentro de `"rules"` en
Firebase Console > Realtime Database > Reglas, sin borrar las demás.
- Las reglas de Firebase se suman hacia abajo: si un nivel superior ya concede
  escritura a todo usuario autenticado, este fragmento no la restringe.
- Las reglas permiten a cualquier usuario autenticado escribir los campos de avance de
  cualquier tarea y crear avances. La limitación a "sus tareas" la aplica la página.
- Quien no edita también puede marcar una solicitud como respondida, y solo puede crear
  avances, no modificarlos ni borrarlos.
- El rol se lee de `/roles/{uid}/rol`, que el PMO sincroniza al ingresar.

## Cómo probar
Abrir el PMO con `?env=prueba` (base de datos separada), pegar las reglas también en esa
base, y probar con un usuario Jefe de Proyecto y otro Técnico de Terreno.
