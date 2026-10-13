# Arquitectura del sistema

## 1. Propósito

Este documento describe la arquitectura técnica propuesta para el sistema de seguimiento semanal de monitores y asistentes graduados. Define los componentes principales, sus responsabilidades, la estructura del código, las tecnologías seleccionadas y los criterios de seguridad, persistencia, pruebas y despliegue.

La arquitectura está pensada para la primera entrega: un backend API REST con una base de datos relacional, reglas de negocio centralizadas, migraciones versionadas y un proceso de integración continua.

## 2. Objetivos de arquitectura

- Separar las responsabilidades del sistema para facilitar el mantenimiento.
- Centralizar las reglas de negocio en servicios de Go.
- Garantizar la integridad de los datos mediante PostgreSQL y validaciones de negocio.
- Controlar el acceso según el rol y las vinculaciones de cada usuario.
- Versionar la estructura de la base de datos mediante Liquibase.
- Facilitar la ejecución local y reproducible con Docker.
- Automatizar las pruebas y verificaciones de calidad mediante GitHub Actions y SonarQube.

## 3. Decisiones tecnológicas

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| Lenguaje del backend | Go | Implementar toda la lógica de la aplicación. |
| Servidor HTTP y enrutamiento | `net/http` | Recibir solicitudes HTTP y definir las rutas de la API REST. |
| Base de datos | PostgreSQL | Persistir usuarios, roles, períodos, espacios académicos, vinculaciones, tareas y reportes. |
| Acceso a datos | `database/sql` y un driver PostgreSQL compatible | Ejecutar consultas parametrizadas y administrar transacciones. |
| Migraciones | Liquibase | Versionar y aplicar cambios del esquema de PostgreSQL. |
| Autenticación | JWT, si lo exige el diseño definitivo | Identificar al usuario en las solicitudes protegidas. |
| Autorización | Middleware y servicios de Go | Verificar permisos por rol y pertenencia a espacios académicos. |
| Pruebas | Paquete estándar `testing` de Go | Ejecutar pruebas unitarias y de integración. |
| Contenedores | Docker y Docker Compose | Ejecutar la API y PostgreSQL en un entorno reproducible. |
| Integración continua | GitHub Actions | Ejecutar pruebas y verificaciones ante cambios del repositorio. |
| Análisis de calidad | SonarQube | Detectar problemas de calidad y mantener métricas del código. |
| Reportes | Generación de PDF desde Go | Crear y consultar los reportes semanales solicitados. |
| Almacenamiento de PDF | Sistema de archivos en la primera entrega | Conservar los archivos generados y guardar sus metadatos en PostgreSQL. |

### 3.1. Uso exclusivo de Go en el backend

La lógica de aplicación se implementará en Go. No se utilizarán Gin ni Echo: el servidor HTTP y el enrutamiento usarán la biblioteca estándar `net/http`.

Liquibase se conserva como herramienta externa de migraciones. Sus changelogs estarán en YAML, que es un formato de configuración y no un lenguaje de implementación del backend. PostgreSQL seguirá siendo el motor de base de datos.

Se recomienda Go 1.22 o una versión posterior para utilizar el enrutamiento por método HTTP de `net/http`.

## 4. Estilo arquitectónico

Se utilizará un **monolito modular organizado en capas**.

- **Monolito:** la aplicación se compila y despliega como un único servicio.
- **Modular:** el código se divide por responsabilidades y paquetes.
- **En capas:** los controladores HTTP, servicios de negocio y repositorios de datos mantienen responsabilidades separadas.

No se propone una arquitectura de microservicios para la primera entrega porque aumentaría la complejidad operativa sin ser necesaria para el alcance inicial.

## 5. Diagrama de componentes

```mermaid
flowchart TB
    CLIENTE["Cliente HTTP<br/>Postman u otro consumidor"]
    HTTP["Servidor HTTP<br/>Go net/http"]
    MW["Middleware<br/>Autenticación y autorización"]
    HANDLER["Handlers<br/>Validación HTTP y respuestas"]
    SERVICE["Servicios<br/>Reglas de negocio"]
    REPO["Repositorios<br/>Consultas SQL"]
    DB[("PostgreSQL")]
    REPORT["Servicio de reportes<br/>Generación de PDF"]
    FILES[("Sistema de archivos<br/>PDF")]
    LIQUIBASE["Liquibase<br/>Changelogs versionados"]
    CI["GitHub Actions<br/>Pruebas y calidad"]

    CLIENTE --> HTTP
    HTTP --> MW
    MW --> HANDLER
    HANDLER --> SERVICE
    SERVICE --> REPO
    REPO --> DB
    SERVICE --> REPORT
    REPORT --> FILES
    LIQUIBASE -. "actualiza el esquema" .-> DB
    CI -. "valida cambios" .-> HTTP
```

El diagrama representa los componentes lógicos. Liquibase se ejecuta como herramienta de administración de esquema y no como parte de cada solicitud HTTP.

## 6. Responsabilidades por capa

### 6.1. Servidor HTTP y handlers

Responsabilidades:

- Declarar rutas y métodos HTTP.
- Leer y validar la estructura básica de las solicitudes.
- Convertir JSON a estructuras de Go.
- Invocar los servicios correspondientes.
- Devolver códigos HTTP y respuestas JSON consistentes.
- No incluir reglas de negocio complejas ni consultas SQL directamente.

Ejemplos de recursos de la API:

- `/api/v1/usuarios`
- `/api/v1/periodos`
- `/api/v1/espacios`
- `/api/v1/vinculaciones`
- `/api/v1/tareas`
- `/api/v1/reportes`

Estas rutas son propuestas iniciales; el contrato definitivo se documentará por separado.

### 6.2. Middleware

Responsabilidades:

- Verificar credenciales o tokens en rutas protegidas.
- Identificar al usuario que realiza la solicitud.
- Aplicar controles transversales, como registro de solicitudes y recuperación de errores.
- No sustituir las comprobaciones de autorización sobre cada recurso.

### 6.3. Servicios

Responsabilidades:

- Aplicar las reglas de negocio.
- Validar límites de horas y vinculaciones.
- Controlar el registro y modificación de tareas por semana.
- Aplicar reglas de cierre y tratamiento de registros tardíos.
- Comprobar que un profesor solo opere sobre sus espacios autorizados.
- Coordinar repositorios y transacciones.
- Solicitar la generación de reportes.

Los servicios no deben depender de detalles HTTP, como objetos `http.ResponseWriter`.

### 6.4. Repositorios

Responsabilidades:

- Ejecutar SQL parametrizado mediante `database/sql`.
- Consultar e insertar datos en PostgreSQL.
- Gestionar operaciones dentro de transacciones cuando corresponda.
- Convertir resultados de base de datos a estructuras de Go.
- Evitar construir consultas concatenando datos recibidos del usuario.

### 6.5. Modelos

Contendrán las estructuras de Go que representan los datos y conceptos del dominio, por ejemplo usuario, período académico, espacio académico, vinculación, tarea y reporte semanal.

### 6.6. Reportes

Responsabilidades:

- Obtener exclusivamente los datos autorizados para el reporte.
- Preparar la información semanal.
- Generar el archivo PDF.
- Guardar el archivo y registrar en PostgreSQL su ubicación y metadatos.
- Permitir consultar o descargar reportes previamente generados.

La generación mediante IA se integrará solo cuando estén definidos el proveedor, las credenciales, las restricciones de privacidad y el alcance aprobado. No se deben enviar datos a un servicio externo sin autorización y controles adecuados.

## 7. Estructura de carpetas propuesta

```text
proyecto/
├── cmd/
│   └── api/
│       └── main.go
├── internal/
│   ├── config/
│   ├── handler/
│   ├── middleware/
│   ├── service/
│   ├── repository/
│   ├── model/
│   └── report/
├── database/
│   └── liquibase/
│       ├── db.changelog-master.yaml
│       └── changes/
├── tests/
├── docs/
│   ├── arquitectura.md
│   └── modelo-dominio.png
├── Dockerfile
├── compose.yaml
├── .env.example
├── .gitignore
├── go.mod
└── README.md
```

| Ruta | Contenido |
|---|---|
| `cmd/api` | Punto de entrada de la aplicación. |
| `internal/config` | Lectura y validación de configuración. |
| `internal/handler` | Rutas, solicitudes y respuestas HTTP. |
| `internal/middleware` | Autenticación, autorización y funciones transversales. |
| `internal/service` | Reglas de negocio y coordinación de operaciones. |
| `internal/repository` | Consultas y persistencia en PostgreSQL. |
| `internal/model` | Estructuras del dominio. |
| `internal/report` | Preparación y generación de reportes PDF. |
| `database/liquibase` | Changelogs de Liquibase y cambios versionados del esquema. |
| `tests` | Pruebas de integración y apoyo para pruebas. |
| `docs` | Diagramas y documentación técnica. |

La estructura podrá ajustarse conforme se implementen los módulos. No es necesario crear todos los paquetes vacíos desde el primer día.

## 8. Base de datos y Liquibase

PostgreSQL será la fuente persistente de datos. Liquibase administrará los cambios estructurales mediante changelogs almacenados en el repositorio.

### 8.1. Organización de changelogs

```text
database/liquibase/
├── db.changelog-master.yaml
└── changes/
    ├── 001-create-usuarios.yaml
    ├── 002-create-roles.yaml
    ├── 003-create-periodos.yaml
    ├── 004-create-espacios.yaml
    ├── 005-create-vinculaciones.yaml
    ├── 006-create-tareas.yaml
    ├── 007-create-adjuntos.yaml
    └── 008-create-reportes.yaml
```

Los archivos anteriores son una propuesta. El orden definitivo debe respetar las dependencias entre claves foráneas y las entidades del modelo.

### 8.2. Reglas de migración

- Cada cambio tendrá un `changeSet` con identificador único y autor.
- Los cambios aplicados no deben editarse de manera retroactiva en ambientes compartidos; se debe crear un nuevo `changeSet`.
- Las restricciones de integridad deben declararse en PostgreSQL cuando sea posible.
- Los datos de referencia, como roles y estados de tarea, deben cargarse de forma controlada y reproducible.
- Las credenciales de conexión no deben almacenarse en los changelogs versionados.
- Antes de aplicar cambios en producción se debe contar con respaldo y un procedimiento de recuperación.

Liquibase registra el historial de cambios en sus tablas de control, habitualmente `DATABASECHANGELOG` y `DATABASECHANGELOGLOCK`.

### 8.3. Límites entre Go y Liquibase

Go utilizará `database/sql` y un driver compatible con PostgreSQL para las operaciones de la aplicación. Liquibase se ejecutará como herramienta independiente para aplicar migraciones; no se invocará en cada solicitud HTTP.

## 9. Reglas de negocio e integridad

Las reglas de negocio se validarán principalmente en los servicios de Go. Las restricciones de base de datos actuarán como segunda barrera para preservar la integridad.

Ejemplos:

- Las horas registradas no pueden ser negativas.
- Los períodos deben tener fechas coherentes.
- Las tareas deben corresponder a una vinculación válida.
- Las semanas se deben manejar de lunes a domingo, según las reglas del proyecto.
- Un registro de una semana cerrada que se marque como tardío debe respetar las restricciones de modificación definidas.
- Los límites acumulados de horas y vinculaciones requieren consultar varias filas y validar la operación de forma transaccional.

Un `CHECK` normal no es suficiente para validar sumas entre múltiples vinculaciones. Estas reglas deben ejecutarse con transacciones y medidas para controlar solicitudes concurrentes.

## 10. Seguridad

- Las contraseñas se almacenarán mediante hash seguro, nunca en texto plano.
- Los secretos se configurarán mediante variables de entorno o un gestor de secretos.
- Las consultas SQL utilizarán parámetros.
- La autenticación identificará al usuario; la autorización comprobará además sus permisos sobre el recurso concreto.
- Los profesores solo podrán acceder a los espacios, vinculaciones y tareas que les correspondan.
- Los monitores y asistentes graduados solo podrán gestionar sus propios registros, según el alcance autorizado.
- Los archivos PDF se servirán únicamente después de comprobar los permisos.
- Los errores internos no deben exponer contraseñas, tokens ni detalles sensibles.
- Se recomienda utilizar HTTPS fuera del entorno local.

JWT es una opción propuesta, no una decisión irreversible. Deben definirse la duración de los tokens, la firma, la renovación y la invalidación antes de implementar autenticación.

## 11. Reportes y almacenamiento

En la primera versión, los archivos PDF podrán almacenarse en un directorio persistente montado como volumen de Docker. PostgreSQL almacenará los metadatos y la ruta de cada archivo.

La aplicación deberá:

1. Verificar permisos para generar el reporte.
2. Consultar los datos de la semana solicitada.
3. Generar el PDF.
4. Guardar el archivo de forma segura.
5. Registrar sus metadatos en PostgreSQL.
6. Autorizar cada consulta o descarga posterior.

Se debe evitar almacenar el contenido del archivo en una ruta temporal que desaparezca al reiniciar el contenedor.

## 12. Docker y ejecución local

Docker Compose permitirá ejecutar los componentes principales en un entorno de desarrollo reproducible:

- Servicio de API Go.
- Servicio PostgreSQL.
- Volumen persistente para los datos de PostgreSQL.
- Volumen persistente para los reportes PDF.
- Configuración necesaria para ejecutar Liquibase contra PostgreSQL.

Liquibase puede ejecutarse como un servicio o comando de inicialización independiente. La estrategia debe asegurar que la base de datos esté disponible antes de aplicar migraciones y de iniciar la API.

La configuración real de contraseñas debe mantenerse fuera del repositorio. `.env.example` contendrá solo nombres de variables y valores de ejemplo no sensibles.

## 13. Pruebas

Se utilizará el paquete estándar `testing` de Go.

### Pruebas unitarias

- Validación de horas y vinculaciones.
- Reglas de semanas y registros tardíos.
- Autorización según roles y pertenencia a espacios.
- Validación de los datos de entrada de servicios.

### Pruebas de integración

- Conexión y consultas a PostgreSQL.
- Aplicación de migraciones en una base de datos limpia.
- Operaciones CRUD principales.
- Transacciones y restricciones de integridad.
- Generación y recuperación de reportes.
- Acceso denegado a recursos no autorizados.

Las pruebas de integración deben ejecutarse con una base de datos aislada, por ejemplo un contenedor de PostgreSQL, y no contra datos reales.

## 14. Integración continua y calidad

GitHub Actions ejecutará validaciones automatizadas en los cambios del repositorio.

Flujo propuesto:

1. Descargar el código.
2. Configurar la versión de Go definida por el proyecto.
3. Ejecutar `gofmt` como verificación de formato.
4. Ejecutar `go vet ./...`.
5. Ejecutar `go test ./...`.
6. Ejecutar las verificaciones de calidad configuradas en SonarQube.
7. Validar los changelogs de Liquibase y, cuando se configure, comprobar que se pueden aplicar sobre una base de datos de prueba.

Las migraciones de producción deben tener una etapa de despliegue controlada y separada de las pruebas automáticas generales.

## 15. Flujo de una solicitud

1. El cliente envía una solicitud HTTP.
2. `net/http` enruta la solicitud al handler.
3. El middleware identifica al usuario y aplica controles transversales.
4. El handler valida el formato de la solicitud.
5. El servicio ejecuta las reglas de negocio.
6. El repositorio realiza las operaciones necesarias en PostgreSQL.
7. El servicio obtiene el resultado y, si corresponde, solicita generar un PDF.
8. El handler devuelve el código HTTP y la respuesta JSON.

## 16. Decisiones y aspectos pendientes

| Tema | Estado |
|---|---|
| Lenguaje del backend | Definido: Go. |
| Servidor HTTP | Definido: biblioteca estándar `net/http`. |
| Base de datos | Definida: PostgreSQL. |
| Migraciones | Definido: Liquibase. |
| Organización del backend | Propuesta: monolito modular en capas. |
| Autenticación | JWT propuesto; falta confirmar requisitos concretos. |
| Generación de PDF | Debe seleccionarse y probarse una biblioteca compatible con Go. |
| Generación mediante IA | Falta definir proveedor, privacidad y configuración. |
| Almacenamiento de archivos | Propuesta inicial: sistema de archivos persistente. |
| Despliegue | Docker y Docker Compose propuestos. |
| CI y análisis | GitHub Actions y SonarQube propuestos. |
| Contrato de endpoints | Se definirá en el siguiente paso. |
