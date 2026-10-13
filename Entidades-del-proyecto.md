# Modelo de Dominio — Entidades

## 1. Usuario

| Atributo | Descripción |
|---|---|
| `id` | Identificador único del usuario |
| `nombre` | Nombre completo |
| `correo` | Correo electrónico |
| `identificador` | Identificador institucional o nombre de usuario |
| `passwordHash` | Hash de la contraseña |

## 2. Rol

| Atributo | Descripción |
|---|---|
| `id` | Identificador único del rol |
| `nombre` | Nombre del rol: Administrador, Profesor, Monitor o Asistente graduado |

## 3. UsuarioRol

| Atributo | Descripción |
|---|---|
| `usuarioId` | Identificador del usuario |
| `rolId` | Identificador del rol |

## 4. PeriodoAcademico

| Atributo | Descripción |
|---|---|
| `id` | Identificador único del período |
| `codigo` | Código del período académico |
| `fechaInicio` | Fecha de inicio |
| `fechaFin` | Fecha de finalización |
| `habilitado` | Indica si permite crear nuevos espacios académicos |

## 5. EspacioAcademico

| Atributo | Descripción |
|---|---|
| `id` | Identificador único del espacio |
| `periodoAcademicoId` | Identificador del período académico |
| `profesorId` | Identificador del profesor responsable |
| `tipo` | Curso o proyecto |
| `nombre` | Nombre del curso o proyecto |
| `estado` | Estado del espacio académico |
| `fechaCierre` | Fecha de cierre, si aplica |

## 6. Vinculacion

| Atributo | Descripción |
|---|---|
| `id` | Identificador único de la vinculación |
| `usuarioId` | Identificador del usuario vinculado |
| `espacioAcademicoId` | Identificador del curso o proyecto |
| `rolOperativo` | Rol desempeñado en el espacio |
| `horasContratadas` | Horas semanales contratadas |
| `fechaCreacion` | Fecha de creación de la vinculación |

## 7. Tarea

| Atributo | Descripción |
|---|---|
| `id` | Identificador único de la tarea |
| `vinculacionId` | Identificador de la vinculación |
| `estadoTareaId` | Identificador del estado |
| `titulo` | Título de la actividad |
| `descripcion` | Descripción de la tarea |
| `horasInvertidas` | Horas enteras dedicadas a la actividad |
| `observaciones` | Información adicional |
| `semanaInicio` | Fecha del lunes de la semana reportada |
| `semanaFin` | Fecha del domingo de la semana reportada |
| `esTardia` | Indica si corresponde a una semana anterior ya cerrada |

## 8. EstadoTarea

| Atributo | Descripción |
|---|---|
| `id` | Identificador único del estado |
| `nombre` | Estado: abierto, en desarrollo o finalizado |

## 9. Adjunto

| Atributo | Descripción |
|---|---|
| `id` | Identificador único del adjunto |
| `tareaId` | Identificador de la tarea asociada |
| `nombreArchivo` | Nombre original del archivo |
| `ruta` | Ubicación del archivo almacenado |
| `tipoMime` | Tipo de contenido del archivo |

## 10. ReporteSemanal

| Atributo | Descripción |
|---|---|
| `id` | Identificador único del reporte |
| `usuarioId` | Identificador de la persona reportada |
| `profesorGeneradorId` | Identificador del profesor que generó el reporte |
| `semanaInicio` | Fecha del lunes de la semana reportada |
| `semanaFin` | Fecha del domingo de la semana reportada |
| `rutaPDF` | Ubicación del archivo PDF |
| `fechaGeneracion` | Fecha y hora de generación |

## Resumen de relaciones

| Entidad origen | Entidad destino | Relación |
|---|---|---|
| Usuario | Rol | Muchos a muchos mediante UsuarioRol |
| PeriodoAcademico | EspacioAcademico | Uno a muchos |
| Usuario | EspacioAcademico | Uno a muchos como profesor responsable |
| Usuario | Vinculacion | Uno a muchos |
| EspacioAcademico | Vinculacion | Uno a muchos |
| Vinculacion | Tarea | Uno a muchos |
| EstadoTarea | Tarea | Uno a muchos |
| Tarea | Adjunto | Uno a muchos |
| Usuario | ReporteSemanal | Uno a muchos como persona reportada |
| Usuario | ReporteSemanal | Uno a muchos como profesor generador |
