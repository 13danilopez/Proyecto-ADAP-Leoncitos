# Diagramas UML de secuencia

## Selección de escenarios

Para modelar el comportamiento dinámico de la plataforma interna de facturación y cobros de **TurbineH** (`LeoncitosProgram`), se han seleccionado los escenarios correspondientes a los **10 casos de uso especificados** (`CU-01` a `CU-10`), representados en diez diagramas de secuencia en PlantUML (`.puml`). Cada diagrama integra en un mismo flujo el **camino principal**, los **flujos alternativos/opcionales** (fragmentos `alt` y `opt`) y el **manejo de excepciones y errores** (fallos de autenticación, falta de permisos, errores de acceso a base de datos y problemas en la actualización de la configuración global), garantizando la trazabilidad de auditoría (`LogActividad`) y la notificación de incidencias (`NotificacionInterna`).

---

## Descripción de escenarios

### CU-01 — Autenticación de usuario

1. El `Usuario` solicita iniciar sesión (`solicitarInicioSesion()`) y `LeoncitosManager` le muestra los campos de correo corporativo y contraseña (`mostrarCampos(email, contrasena)`).
2. El `Usuario` envía sus credenciales (`iniciarSesion(email, contrasena)`) y `LeoncitosManager` delega la validación de dominio y credenciales en `ObjUsuario` (`autenticar()`).
3. **Si son válidas y el dominio es el de TurbineH (`alt`):** `ObjUsuario` devuelve `true`, `LeoncitosManager` registra el acceso en `LogActividad` (`registrarAccion()`) y concede acceso al sistema (`concederAcceso()`).
4. **Si son incorrectas o el usuario no está registrado (`else`):** `ObjUsuario` devuelve `false`, se registra el intento fallido en `LogActividad` (`registrarAccion()`) y se muestra el error `"Usuario o contraseña incorrectos"` (`mostrarError()`).

![CU-01](../diagramas/secuencias/CU-01.png)

### CU-02 — Consulta del historial de facturas

1. El `Usuario` solicita el historial de facturas de un cliente (`consultarHistorialFacturas(cliente)`) y `LeoncitosManager` comprueba el permiso con `ObjUsuario` (`puedeConsultarHistorial()`).
2. **Si no tiene permiso (`alt`):** `ObjUsuario` devuelve `false`, se registra el intento en `LogActividad` (`registrarAccion()`) y se muestra `"Acceso denegado"`.
3. **Si tiene permiso (`else`) y hay error en la consulta o el cliente o historial no se encuentra (`alt`):** `LeoncitosManager` crea una incidencia en `NotificacionInterna` (`crear()`), registra el fallo en `LogActividad` (`registrarAccion()`) y muestra el error `"Error en consulta / historial vacío"`.
4. **Si la consulta es correcta (`else`):** se muestra el listado de facturas (`mostrarListadoFacturas()`). De forma opcional (`opt`, FA-3), el usuario puede filtrar por estado, tipo y fecha (`filtrarFacturas(estado, tipo, fecha)`), y se muestra el resultado (`mostrarFacturasFiltradas()`).
5. Tras seleccionar una factura (`seleccionarFactura(factura)`), el usuario puede opcionalmente descargar su PDF (`opt`, FA-2, `descargarPDF(factura)`) o comprobar su estado de pago (`opt`, FA-4, `consultarEstadoPago(factura)`). En este último caso `LeoncitosManager` consulta a la `Entidad Bancaria` (`consultarPago()`), verifica el estado interno en `Factura` (`getEstado()`) y muestra el resultado (`mostrarEstadoPago()`).
6. Finalmente, se registra la consulta en `LogActividad` (`registrarAccion()`).

![CU-02](../diagramas/secuencias/CU-02.png)

### CU-03 — Generación de facturas

1. El `Usuario` abre el generador desde el perfil de un cliente (`abrirGeneradorFactura(cliente)`) y `LeoncitosManager` comprueba el acceso con `ObjUsuario` (`puedeAccederACliente(cliente)`).
2. **Si no tiene acceso o permiso (`alt`):** se registra el intento en `LogActividad` (`registrarAccion()`) y se muestra `"Acceso denegado"`.
3. **Si tiene permiso (`else`):** se muestra el formulario con los datos autocompletados del cliente (`mostrarFormulario(datosCliente)`). De forma opcional (`opt`, FA-1 / FA-2), si el usuario edita, guarda un borrador o genera una factura rectificativa, `LeoncitosManager` ejecuta `generarFacturas()` y `Factura` guarda el borrador (`guardarBorrador()`).
4. Al emitir (`emitirFactura()`), `LeoncitosManager` pregunta a `Factura` si requiere aprobación (`reqAprobacion()`). En caso afirmativo (`opt`), crea una solicitud en `NotificacionInterna` (`crear()`) y comprueba si está aprobada (`isAprobada()`).
5. **Si falla el guardado o la emisión (`alt`, FE-1):** se crea una alerta en `NotificacionInterna` (`crear()`), se audita en `LogActividad` (`registrarAccion()`) y se muestra `"Emisión cancelada"`.
6. **Si la emisión es correcta (`else`):** `LeoncitosManager` emite la factura (`Factura.emitir()`), avisa al `Sistema Notificaciones` (`enviarNotificacionesCobro()`), registra la emisión en `LogActividad` (`registrarAccion()`) y confirma al usuario (`confirmarEmision()`).

![CU-03](../diagramas/secuencias/CU-03.png)

### CU-04 — Modificación de preferencias de pagos

1. El `Usuario` solicita el listado de clientes (`listarClientes()`) y `LeoncitosManager` lo muestra (`mostrarListadoClientes()`).
2. El `Usuario` solicita actualizar las condiciones de pago de un cliente (`modificarPreferenciasDePago(cliente, preferencias)`) y `LeoncitosManager` comprueba el acceso con `ObjUsuario` (`puedeAccederACliente(cliente)`).
3. **Si no tiene permiso o acceso al cliente (`alt`):** se registra el intento en `LogActividad` (`registrarAccion()`) y se muestra `"Acceso denegado"`.
4. **Si tiene permiso (`else`):** `LeoncitosManager` actualiza los datos en `Cliente` (`actualizarPreferencias()`), deja traza en `LogActividad` (`registrarAccion()`) y confirma los cambios al usuario (`confirmarCambios()`).

![CU-04](../diagramas/secuencias/CU-04.png)

### CU-05 — Consulta de documentación de uso del sistema

1. El `Usuario` selecciona la pestaña de ayuda/documentación desde el menú principal (`accederDocumentacion()`).
2. `LeoncitosManager` recupera y muestra la guía de uso del sistema (`mostrarDocumentacion()`), sin comprobar permisos ni alterar el estado ni los registros del sistema.

![CU-05](../diagramas/secuencias/CU-05.png)

### CU-06 — Acceso al dashboard de facturación

1. El `Usuario` (Administrador/SuperAdministrador/Lector) solicita el informe del dashboard (`generarReporteDashboard()`) y `LeoncitosManager` consulta a `ObjUsuario` si puede acceder (`puedeAccederDashboard()`).
2. **Si es Administrador o SuperAdministrador (`alt`):** `ObjUsuario` devuelve `true`, `LeoncitosManager` registra la consulta en `LogActividad` (`registrarAccion()`) y devuelve el informe al usuario (`mostrarReporteFinanciero()`).
3. **Si es Lector (`else`):** `ObjUsuario` devuelve `false`, se registra el intento en `LogActividad` (`registrarAccion()`) y se comunica el resultado al usuario (`accesoDenegado()`), sin generar el informe financiero.

![CU-06](../diagramas/secuencias/CU-06.png)

### CU-07 — Gestión de usuarios del sistema

1. El `Personal autorizado (Admin / SuperAdmin)` solicita el listado de usuarios (`listarUsuarios()`) y `LeoncitosManager` comprueba el permiso con `ObjUsuario` (`puedeGestionarUsuarios()`).
2. **Si no tiene permiso (`alt`):** se registra el intento en `LogActividad` (`registrarAccion()`) y se muestra `"Acceso denegado"`.
3. **Si tiene permiso (`else`) y crea un usuario (`alt`):** el actor envía `darAltaUsuario(email, pass, rol)` y `LeoncitosManager` interactúa con la nueva instancia `nuevoUsuario : Usuario` (`autenticar()`). De forma opcional (`opt`), el actor puede asignarle clientes (`asignarClientes(usuario, listaClientes)`).
4. **Si edita o da de baja un usuario existente (`else`):** `LeoncitosManager` muestra el listado (`mostrarListadoUsuarios()`) y permite modificar los datos del usuario seleccionado (`modificarUsuario(usuario, nuevosDatos)`). De forma opcional (`opt`), el actor puede darlo de baja (`darBajaUsuario(usuario)`).
5. **Si se produce un error al guardar en BD (`alt`):** `LeoncitosManager` crea una incidencia en `NotificacionInterna` (`crear()`), registra el fallo en `LogActividad` (`registrarAccion()`) y muestra `"Operación cancelada"`.
6. **Si el guardado es correcto (`else`):** `LeoncitosManager` registra la operación en `LogActividad` (`registrarAccion()`) y confirma el resultado al usuario (`confirmarOperacion()`).

![CU-07](../diagramas/secuencias/CU-07.png)

### CU-08 — Gestión de clientes

1. El `Personal autorizado (Admin / SuperAdmin)` solicita el listado de clientes (`listarClientes()`) y `LeoncitosManager` comprueba el permiso con `ObjUsuario` (`puedeGestionarClientes()`).
2. **Si no tiene permiso (`alt`):** se registra el intento en `LogActividad` (`registrarAccion()`) y se muestra `"Acceso denegado"`.
3. **Si tiene permiso (`else`) y edita, pausa o da de baja un cliente existente (`alt`):** `LeoncitosManager` muestra el listado (`mostrarListadoClientes()`) y permite modificar los datos o solicitar la baja (`modificarCliente() / darBajaCliente()`). De forma opcional (`opt`), se pueden gestionar los contactos mediante la instancia `clienteExistente : Cliente` (`añadirContacto() / quitarContacto()`).
4. **Si crea un cliente manualmente (`else`):** el actor introduce los datos (`darAltaCliente(datos)`) y `LeoncitosManager` interactúa con la nueva instancia `nuevoCliente : Cliente` (`actualizarPreferencias()`).
5. **Si importa clientes mediante CSV (`else`):** el actor envía el archivo (`importarClientesCSV(archivo)`). Si el formato es inválido (`alt`), `LeoncitosManager` muestra `"Formato CSV incorrecto"`. Si es válido (`else`), `LeoncitosManager` se invoca a sí mismo (`darAltaCliente()`) para crear los clientes.
6. **Si la operación es válida pero falla el guardado en BD (`alt`):** `LeoncitosManager` crea una incidencia en `NotificacionInterna` (`crear()`), registra el fallo en `LogActividad` (`registrarAccion()`) y muestra `"Operación cancelada"`.
7. **Si el guardado es correcto (`else`):** `LeoncitosManager` registra la operación en `LogActividad` (`registrarAccion()`) y confirma el resultado al usuario (`confirmarGuardado()`).

![CU-08](../diagramas/secuencias/CU-08.png)

### CU-09 — Consulta de historial de modificaciones

1. El `Personal autorizado (Admin / SuperAdmin)` solicita el historial (`consultarHistorialModificaciones()`) y `LeoncitosManager` comprueba el permiso con `ObjUsuario` (`puedeConsultarHistorial()`).
2. **Si no tiene permiso (`alt`):** se registra el intento en `LogActividad` (`registrarAccion()`) y se muestra `"Acceso denegado"`.
3. **Si tiene permiso (`else`):** `LeoncitosManager` solicita los registros a `LogActividad` (`getLog()`), recibe el listado (`listaLogs`) y lo muestra ordenado cronológicamente (`mostrarLogsCronologicos()`).
4. De forma opcional (`opt`), el usuario puede filtrar por usuario y rango de fechas (`filtrarLogs(usuario, rangoFechas)`) y `LeoncitosManager` devuelve los resultados (`mostrarLogsFiltrados()`).
5. Finalmente, `LeoncitosManager` registra la consulta en `LogActividad` (`registrarAccion()`).

![CU-09](../diagramas/secuencias/CU-09.png)

### CU-10 — Modificación de configuración global

1. El `SuperAdmin` accede a la configuración global (`accederConfiguracionGlobal()`) y `LeoncitosManager` comprueba el permiso con `ObjUsuario` (`puedeConfigurarSistema()`).
2. **Si no tiene permiso (`alt`):** se registra el intento en `LogActividad` (`registrarAccion()`) y se muestra `"Acceso denegado"`.
3. **Si tiene permiso (`else`):** `LeoncitosManager` obtiene la instancia única de `ConfiguracionGlobal` (`getInstance()`) y muestra los parámetros actuales (`mostrarParametros()`).
4. El actor solicita modificar los parámetros (`actualizarConfiguracionGlobal(nuevosParametros)`). `LeoncitosManager` pausa internamente las acciones del sistema (`pausarAccionesSistema()`) y solicita a `ConfiguracionGlobal` aplicar los nuevos valores (`aplicarCambios()`).
5. **Si se produce un error al actualizar (`alt`):** `ConfiguracionGlobal` devuelve `error`, `LeoncitosManager` restaura los valores por defecto (`restaurarValoresPredeterminados()`), rehabilita el sistema (`rehabilitarSistema()`), registra el fallo en `LogActividad` (`registrarAccion()`) y notifica el error (`notificarError()`).
6. **Si la actualización es correcta (`else`):** `ConfiguracionGlobal` devuelve `ok`, `LeoncitosManager` rehabilita el sistema (`rehabilitarSistema()`), registra la modificación en `LogActividad` (`registrarAccion()`) y confirma la actualización (`confirmarActualizacion()`).

![CU-10](../diagramas/secuencias/CU-10.png)

---

## Trazabilidad

| Diagrama (`.puml`)                                       | Caso de uso | Participantes / responsabilidades                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| -------------------------------------------------------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `CU-01_Autenticación_de_usuario`                         | **CU-01**   | `Usuario` (actor; inicia solicitud y envía credenciales), `LeoncitosManager` (coordina el login y los errores), `ObjUsuario : Usuario` (valida dominio corporativo y credenciales con `autenticar()`), `LogActividad` (registra accesos válidos e intentos fallidos con `registrarAccion()`).                                                                                                                                                                     |
| `CU-02_Consulta_del_historial_de_facturas`               | **CU-02**   | `Usuario` (consulta, filtra, descarga PDF o pide estado), `LeoncitosManager` (ejecuta `consultarHistorialFacturas()` y `consultarEstadoPago()`), `ObjUsuario` (comprueba `puedeConsultarHistorial()`), `Factura` (provee su estado con `getEstado()`), `Entidad Bancaria` (pasarela simulada consultada con `consultarPago()`), `NotificacionInterna` (registra errores de consulta), `LogActividad` (audita accesos denegados y consultas).                      |
| `CU-03_Generación_de_facturas`                           | **CU-03**   | `Usuario` (rellena y emite la factura), `LeoncitosManager` (orquesta borrador, aprobación y emisión), `ObjUsuario` (comprueba `puedeAccederACliente()`), `Factura` (`guardarBorrador()`, `reqAprobacion()`, `isAprobada()`, `emitir()`), `NotificacionInterna` (solicitudes de aprobación y errores de emisión), `Sistema Notificaciones` (avisos de cobro con `enviarNotificacionesCobro()`), `LogActividad` (audita la emisión y los errores).                  |
| `CU-04_Modificación_de_preferencias_de_pagos`            | **CU-04**   | `Usuario` (solicita listado y cambio de condiciones), `LeoncitosManager` (coordina `modificarPreferenciasDePago()`), `ObjUsuario` (comprueba `puedeAccederACliente()`), `Cliente` (`actualizarPreferencias()`), `LogActividad` (registra la modificación y los accesos denegados).                                                                                                                                                                                |
| `CU-05_Consulta_de_documentación_de_uso_del_sistema`     | **CU-05**   | `Usuario` (solicita la ayuda), `LeoncitosManager` (recupera y muestra la documentación estática del sistema).                                                                                                                                                                                                                                                                                                                                                     |
| `CU-06_Acceso_al_dashboard_de_facturación`               | **CU-06**   | `Usuario (Admin / SuperAdmin / Lector)` (solicita el informe), `LeoncitosManager` (coordina el acceso y genera el informe con `generarReporteDashboard()`), `ObjUsuario` (comprueba `puedeAccederDashboard()`), `LogActividad` (registra consultas autorizadas e intentos denegados).                                                                                                                                                                             |
| `CU-07_Gestión_de_usuarios_del_sistema`                  | **CU-07**   | `Personal autorizado (Admin / SuperAdmin)` (crea o modifica usuarios y asigna clientes), `LeoncitosManager` (coordina `listarUsuarios()`, `darAltaUsuario()`, `modificarUsuario()`, `darBajaUsuario()` y `asignarClientes()`), `ObjUsuario` (comprueba `puedeGestionarUsuarios()`), `nuevoUsuario : Usuario` (cuenta creada), `NotificacionInterna` (incidencias de guardado), `LogActividad` (audita las operaciones).                                           |
| `CU-08_Gestión_de_clientes`                              | **CU-08**   | `Personal autorizado (Admin / SuperAdmin)` (edita, da de baja, crea o importa clientes), `LeoncitosManager` (coordina `listarClientes()`, `darAltaCliente()`, `modificarCliente()`, `darBajaCliente()` e `importarClientesCSV()`), `ObjUsuario` (comprueba `puedeGestionarClientes()`), `clienteExistente` y `nuevoCliente : Cliente` (gestionan contactos y preferencias), `NotificacionInterna` (errores de guardado), `LogActividad` (audita las operaciones). |
| `CU-09_Consulta_de_historial_de_modificaciones`          | **CU-09**   | `Personal autorizado (Admin / SuperAdmin)` (solicita el historial y aplica filtros), `LeoncitosManager` (coordina `consultarHistorialModificaciones()` y `filtrarLogs()`), `ObjUsuario` (comprueba `puedeConsultarHistorial()`), `LogActividad` (proporciona los registros con `getLog()` y registra las consultas con `registrarAccion()`).                                                                                                                      |
| `CU-10_Modificación_de_configuración_global_del_sistema` | **CU-10**   | `SuperAdmin` (solicita los cambios), `LeoncitosManager` (coordina la actualización, la pausa y la rehabilitación del sistema), `ObjUsuario` (comprueba `puedeConfigurarSistema()`), `ConfiguracionGlobal` (instancia única; aplica los nuevos parámetros y restaura los valores por defecto), `LogActividad` (registra las actualizaciones, los errores y los accesos denegados).                                                                                 |

---

## Consistencia

Los diez diagramas de secuencia mantienen una correspondencia directa con el **diagrama de clases** (`LeoncitosProgram`) y la **arquitectura modular en 3 capas** del sistema. Se presentan únicamente las siguientes diferencias de nivel de abstracción:

1. **Correspondencia de clases y operaciones:** Los participantes internos (`LeoncitosManager`, `Usuario`, `Cliente`, `Factura`, `NotificacionInterna`, `LogActividad` y `ConfiguracionGlobal`) se corresponden con las clases del diagrama de clases. Las operaciones principales de los escenarios existen allí con el mismo nombre: `iniciarSesion()`, `autenticar()`, `consultarHistorialFacturas()`, `puedeAccederACliente()`, `puedeAccederDashboard()`, `puedeGestionarUsuarios()`, `puedeGestionarClientes()`, `puedeConsultarHistorial()`, `puedeConfigurarSistema()`, `generarFacturas()`, `guardarBorrador()`, `reqAprobacion()`, `isAprobada()`, `emitir()`, `getEstado()`, `modificarPreferenciasDePago()`, `actualizarPreferencias()`, `generarReporteDashboard()`, `listarUsuarios()`, `darAltaUsuario()`, `modificarUsuario()`, `darBajaUsuario()`, `asignarClientes()`, `listarClientes()`, `darAltaCliente()`, `modificarCliente()`, `darBajaCliente()`, `importarClientesCSV()`, `añadirContacto()`, `quitarContacto()`, `consultarHistorialModificaciones()`, `filtrarLogs()`, `getLog()`, `registrarAccion()`, `crear()`, `getInstance()`, `aplicarCambios()`, `restaurarValoresPredeterminados()` y `actualizarConfiguracionGlobal()`.
2. **Operaciones propias del nivel de secuencia:** Algunas operaciones de `LeoncitosManager` que aparecen en los diagramas no figuran todavía en el diagrama de clases: `emitirFactura()`, `abrirGeneradorFactura()`, `filtrarFacturas()`, `descargarPDF()`, `consultarEstadoPago()`, `accederDocumentacion()`, `accederConfiguracionGlobal()` y `solicitarInicioSesion()`. Corresponden a pasos de interfaz o a flujos de consulta que el diagrama de clases resume en operaciones más generales.
3. **Control de acceso mediante `Rol` (patrón Strategy):** En los casos de uso con permisos (CU-02, CU-03, CU-04, CU-06, CU-07, CU-08, CU-09 y CU-10) la consulta se hace sobre `ObjUsuario : Usuario`. `Usuario` delega la respuesta en su `Rol` (`Lector`, `Administrador` o `SuperAdministrador`). Esa delegación no se dibuja, para mantener el foco en `LeoncitosManager`, y la regla de cada rol está en la matriz de permisos del diagrama de clases. CU-01 y CU-05 no consultan permisos.
4. **Patrones Facade y Singleton:** `LeoncitosManager` actúa como fachada en todos los diagramas: el actor solo le envía mensajes a él, y es él quien coordina a `Usuario`, `Cliente`, `Factura`, `NotificacionInterna` y `LogActividad`. En CU-10, `LeoncitosManager` obtiene `ConfiguracionGlobal` mediante `getInstance()`, de acuerdo con el patrón Singleton. Los tres patrones se describen en `PatronesDiseno.md`.
5. **Abstracción de la capa de presentación (`Actor`):** El usuario y la interfaz web se representan de forma unificada mediante un único actor, omitiendo las clases de vistas y formularios para centrar el foco en la lógica de negocio. En CU-01 a CU-05 el actor es `Usuario`. En CU-06 a CU-10 el actor se identifica por su rol (`Usuario (Admin / SuperAdmin / Lector)`, `Personal autorizado (Admin / SuperAdmin)` y `SuperAdmin`), lo que ilustra qué perfil puede realizar cada operación. En CU-01 el participante `ObjUsuario` representa la clase `Usuario` que `LeoncitosManager` valida, distinto del actor.
6. **Separación de sistemas externos:** La **Entidad Bancaria** (pasarela de pagos simulada, `FR-43`) y el **Sistema Notificaciones** (envío automático de avisos de cobro, `FR-47` a `FR-52`) aparecen como líneas de vida independientes en `CU-02` y `CU-03`, para mostrar el desacoplamiento mediante adaptadores definido en la arquitectura. En el diagrama de clases su lógica queda tras las operaciones de `LeoncitosManager`.
7. **Métodos auxiliares de flujo y persistencia:** Operaciones como `mostrarCampos()`, `mostrarFormulario()`, `mostrarListadoFacturas()`, `mostrarListadoClientes()`, `mostrarListadoUsuarios()`, `mostrarReporteFinanciero()`, `mostrarLogsCronologicos()`, `mostrarLogsFiltrados()`, `mostrarParametros()`, `confirmarOperacion()`, `confirmarGuardado()`, `confirmarEmision()`, `confirmarCambios()`, `mostrarError()` o `accesoDenegado()` representan respuestas de interfaz o del sistema, y permiten describir cada escenario sin detallar la implementación.
8. **Flujos alternativos y opcionales:** Los diagramas usan fragmentos `alt` para las comprobaciones de permiso (CU-02, CU-03, CU-04, CU-07, CU-08, CU-09 y CU-10), el resultado de autenticación (CU-01), el control de acceso al dashboard (CU-06), los errores de consulta (CU-02), la creación o edición de usuarios (CU-07), los tipos de gestión y la validación del CSV (CU-08), el resultado del guardado (CU-03, CU-07 y CU-08) y el resultado de la actualización de la configuración (CU-10). Los fragmentos `opt` representan el filtrado, la descarga de PDF y la comprobación del pago (CU-02), el borrador y la aprobación previa (CU-03), la asignación de clientes y la baja de usuarios (CU-07), la gestión de contactos (CU-08) y el filtrado del historial (CU-09). Ya no hay fragmento `loop`: CU-01 muestra un único intento de autenticación.
9. **Auditoría, errores y recuperación:** `LogActividad` registra los accesos e intentos de autenticación (CU-01), los accesos denegados por falta de permiso en todos los casos de uso con control de acceso, las consultas y emisiones de facturas (CU-02 y CU-03), las modificaciones de preferencias (CU-04), las consultas del dashboard (CU-06), la gestión de usuarios y clientes (CU-07 y CU-08), las consultas del propio historial (CU-09) y los cambios de configuración (CU-10). `NotificacionInterna` registra incidencias de consulta, emisión de facturas y gestión de usuarios y clientes (CU-02, CU-03, CU-07 y CU-08). En CU-10, si falla una actualización, `ConfiguracionGlobal` vuelve a sus valores por defecto con `restaurarValoresPredeterminados()` y el sistema se rehabilita. CU-05 es una consulta informativa que no modifica el estado ni los registros del sistema.