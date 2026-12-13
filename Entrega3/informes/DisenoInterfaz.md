# Diseño de la interfaz gráfica

**Equipo:** Leoncitos  
**Proyecto:** Plataforma interna de gestión, facturación y cobros de
TurbineH  
**Versión:** Actualización de las pantallas de alta fidelidad  
**Fecha de revisión:** 13/12/2026


## 1. Contexto de uso

La aplicación Leoncitos está destinada al personal interno de TurbineH y permite centralizar la gestión administrativa de clientes, facturas, cobros y usuarios. Se plantea como una plataforma independiente de la aplicación original BrainOS. Los clientes no acceden directamente a esta interfaz.

### Actores principales

- **Lector:** puede consultar los clientes y las facturas que tenga asignados y realizar las operaciones expresamente autorizadas para su rol. No tiene acceso al Dashboard. En la generación de facturas puede crear y editar facturas de sus clientes asignados, pero no modificar el importe.
- **Administrador:** puede gestionar clientes, facturas y usuarios, consultar la información financiera y acceder al historial de modificaciones.
- **SuperAdministrador:** dispone de las funciones administrativas y, además, puede acceder a la configuración global del sistema.

La visibilidad de las pantallas y de las acciones depende del rol y, en el caso del Lector, de las asignaciones de clientes.

### Sistemas externos

- **Sistema de Notificaciones:** recibe las solicitudes de envío de comunicaciones generadas por el backend.
- **Entidad Bancaria / módulo de consulta de cobros:** proporciona la información necesaria para comprobar el estado de los pagos.

Estos sistemas no se manejan directamente desde la interfaz gráfica. La comunicación se realiza a través del backend.

### Objetivos

La interfaz busca reducir el trabajo administrativo manual y los errores asociados a la gestión de clientes, facturas y cobros. Para ello, reúne en una misma plataforma las consultas, formularios, filtros, acciones de facturación y comprobaciones de pago. \[BR-01, BR-02, BR-03, BR-04 NFR-19\]

### Dispositivos y entorno de uso

La aplicación está destinada a utilizarse desde ordenador, tableta y teléfono móvil. Su entorno principal es el trabajo administrativo de TurbineH, tanto en oficina como fuera de ella. La interfaz debe adaptarse a los distintos tamaños de pantalla y permitir realizar comprobaciones y acciones habituales de forma sencilla. \[NFR-01,NFR-02, NFR-03, NFR-04\]

Las capturas incluidas en este documento representan la distribución de escritorio exportada desde el diseño. No se han aportado capturas específicas de las versiones para móvil o tableta.

## 2. Catálogo de pantallas
| ID    | Pantalla | Actores | Caso(s) de uso | Objetivo | Boceto|
|-------|-----------------------------|-----------------------------------------------------------------------------------------|----------------|-------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| UI-01 | Inicio de sesión | Lector, Administrador y SuperAdministrador | CU-01 | Permitir el acceso mediante las credenciales corporativas proporcionadas por TurbineH.| `../prototipos/UI-01-inicio-sesion.png` |
| UI-02 | Panel principal (Dashboard) | Administrador y SuperAdministrador. Lector: acceso denegado. | CU-06 | Mostrar un resumen de clientes, facturación, cobros, importes pendientes e impagados. | `../prototipos/UI-02-dashboard.png` |
| UI-03 | Gestión de clientes | Administrador, SuperAdministrador y Lector dentro de sus asignaciones y permisos. | CU-08 | Consultar, buscar, filtrar, crear, editar, dar de baja e importar clientes mediante CSV.  | Cuatro estados: listado, alta/edición e importación CSV correcta o con errores. |
| UI-04 | Historial de facturas | Administrador, SuperAdministrador y Lector (solo facturas de clientes asignados). | CU-02 | Consultar y filtrar facturas, descargar sus PDF y acceder a la consulta del estado de pago. | `../prototipos/UI-04-historial-facturas.png` |
| UI-05 | Generación de facturas| Usuarios con permisos de generación, incluido el Lector dentro de su ámbito autorizado. | CU-03 | Preparar, guardar como borrador y emitir facturas puntuales, recurrentes, extraordinarias y rectificativas. | `../prototipos/UI-05-generacion-facturas.png` |
| UI-06 | Preferencias de pago| Usuarios autorizados para modificar las condiciones del cliente.  | CU-04 | Consultar las preferencias actuales y registrar cambios en las preferencias de pago.| `../prototipos/UI-06-preferencias-pago.png`  |
| UI-07 | Gestión de usuarios | Administrador y SuperAdministrador. | CU-07 | Crear y editar usuarios, asignar roles, asignar clientes y desactivar cuentas. | `../prototipos/UI-07-gestion-usuarios.png`|
| UI-08 | Historial de modificaciones | Administrador y SuperAdministrador.| CU-09 | Consultar cronológicamente la actividad registrada y filtrar los registros.| `../prototipos/UI-08-historial-modificaciones.png`|
| UI-09 | Documentación y ayuda| Todos los usuarios autenticados.| CU-05 | Consultar los apartados de ayuda y documentación de Leoncitos.| `../prototipos/UI-09-documentacion-ayuda.png` |
| UI-10 | Configuración global| SuperAdministrador. | CU-10 | Consultar y modificar los parámetros generales del sistema. | `../prototipos/UI-10-configuracion-global.png`  |

### Notas del catálogo

- **UI-03** contiene cuatro capturas que representan estados de una misma pantalla: directorio de clientes, formulario de alta/edición, importación CSV correcta e importación CSV con errores.
- La opción **Cobros** aparece en el menú lateral, pero no se ha aportado una pantalla independiente para ese módulo. La consulta del estado de pago se documenta en UI-04, mediante la acción «Pago» de cada factura.
- El acceso del Lector está limitado a los clientes y facturas que tenga asignados. Las operaciones disponibles también dependen de sus permisos.
- Las pantallas incluyen datos ficticios de demostración. Las cifras, nombres, fechas y registros que aparecen en las capturas no representan datos reales de producción.

## 3. Modelo de navegación

El acceso comienza en UI-01. Tras validar las credenciales, el sistema permite acceder a las opciones correspondientes al rol del usuario.

Los usuarios Administrador y SuperAdministrador pueden acceder al Dashboard y, desde el menú lateral, a los módulos de clientes, facturas, cobros, usuarios, historial de modificaciones, documentación y configuración global. La configuración global solo está disponible para SuperAdministrador.

Desde la gestión de clientes se puede abrir el formulario de alta o edición, importar un CSV, iniciar la generación de una factura o acceder a las preferencias de pago del cliente. Desde el historial de facturas se puede consultar el detalle, descargar el PDF o utilizar la acción de consulta de pago.

El Lector no puede acceder al Dashboard. Su navegación se limita a los clientes y facturas asignados y a las operaciones permitidas para su rol.

**Diagrama de navegación:**

<figure>
<img src="../diagrams/modelo_navegacion.png"
alt="Modelo de navegación de Leoncitos" />
<figcaption aria-hidden="true">Modelo de navegación de
Leoncitos</figcaption>
</figure>

**Fuente editable:** [navegacion.puml](../sources/navegacion.puml)

### Transiciones y restricciones principales

- **Inicio de sesión correcto:** permite entrar en la aplicación y muestra las opciones autorizadas.
- **Inicio de sesión incorrecto:** mantiene al usuario en UI-01 y muestra el error correspondiente.
- **Clientes:** las operaciones de alta, edición e importación se realizan desde UI-03.
- **Facturación:** la generación se realiza desde UI-05 y, al guardar el borrador o emitir, la factura queda disponible para su consulta en UI-04.
- **Preferencias de pago:** los cambios se guardan desde UI-06 y se vuelve al contexto del cliente.
- **Usuarios:** la creación, edición, asignación y desactivación se realizan desde UI-07.
- **Historial:** los filtros y la selección de registros se realizan dentro de UI-08.
- **Documentación:** el usuario puede cambiar de apartado mediante el índice y los controles anterior/siguiente de UI-09.
- **Configuración global:** desde UI-10 se pueden cancelar los cambios, restaurar los valores predeterminados o guardar/aplicar la nueva configuración. Si falla la actualización, se recupera la configuración anterior.

## 4. Especificación de pantallas

### UI-01 — Inicio de sesión

- **Actores:** Lector, Administrador y SuperAdministrador.
- **Requisitos y casos de uso:** CU-01, UR-04, FR-56, FR-57, FR-58, NFR-10 y NFR-12.
- **Acceso:** pantalla inicial de la aplicación.
- **Objetivo:** autenticar al usuario mediante su correo corporativo y contraseña.

**Boceto:**

<figure>
<img src="../prototipos/UI-01-inicio-sesion.png"
alt="Inicio de sesión" />
<figcaption aria-hidden="true">Inicio de sesión</figcaption>
</figure>

| Elemento de interfaz| Datos mostrados/introducidos| Acción o comportamiento | Validación / feedback|
|-----------------------------------------|------------------------------------------------------------------------|----------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| Identidad visual| Logotipo, nombre Leoncitos y texto «TurbineH - Gestión».| Identifica la plataforma.| Se mantiene la identidad visual en la pantalla de acceso.|
| Campo de correo electrónico corporativo | Dirección de correo del usuario.| Permite introducir la credencial corporativa.| Se comprueba el formato y que el correo pertenezca al dominio corporativo permitido. |
| Campo de contraseña| Contraseña del usuario.| Permite introducir la credencial de acceso.| El contenido permanece oculto inicialmente.|
| Control de mostrar/ocultar contraseña| Contraseña introducida.| Alterna la visibilidad del contenido del campo.| El icono permite identificar el estado de visibilidad.|
| Botón «Iniciar sesión»| Correo electrónico y contraseña.| Envía las credenciales para su validación.| Si la autenticación falla, se informa del error.|
| Mensaje informativo | Aviso de que las credenciales son proporcionadas por el administrador. | Informa de que el acceso no se realiza mediante un registro público. | Permanece visible en la pantalla de acceso.|

| Situación| Respuesta de la interfaz| Destino o recuperación |
|--------------------------|-----------------------------------------------------------|-----------------------------------------------------------------------|
| Autenticación correcta   | Se confirma el acceso.| Se inicia la sesión y se muestran las opciones permitidas por el rol. |
| Credenciales incorrectas | Se muestra el mensaje «Usuario o contraseña incorrectos». | El usuario puede volver a introducir sus credenciales.|
| Correo no permitido| Se rechaza el acceso y se informa del problema.| El usuario debe utilizar su correo corporativo autorizado.|
| Cancelación o abandono| No se envían las credenciales. | Se permanece en la pantalla de inicio de sesión.|

### UI-02 — Panel principal (Dashboard)

- **Actores:** Administrador y SuperAdministrador. El Lector tiene el acceso denegado, según CU-06.
- **Requisitos y casos de uso:** CU-06, UR-09, BR-06, FR-78, FR-79, FR-80, NFR-01, NFR-02, NFR-03, NFR-04 y NFR-06.
- **Acceso:** después de iniciar sesión correctamente. El sistema comprueba el rol antes de mostrar el informe financiero.
- **Objetivo:** ofrecer una visión general de la situación de clientes, facturación y cobros, y facilitar el acceso a las operaciones habituales.

**Boceto:**

<figure>
<img src="../prototipos/UI-02-dashboard.png" alt="Panel principal" />
<figcaption aria-hidden="true">Panel principal</figcaption>
</figure>

| Elemento de interfaz| Datos mostrados/introducidos| Acción o comportamiento | Validación / feedback|
|------------------------------------|------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|----------------------------------------------------------------------------|
| Barra lateral | Dashboard, Clientes, Facturas, Cobros, Usuarios, Historial de modificaciones y Configuración global. | Permite acceder a los módulos de la aplicación.| Las opciones disponibles dependen del rol.|
| Buscador general | Texto para buscar clientes o facturas. | Permite localizar información desde la cabecera. | Se muestran coincidencias o se informa si no hay resultados.|
| Perfil y notificaciones | Nombre, rol, avatar y acceso a notificaciones. | Identifica al usuario conectado y permite consultar avisos. | Se muestra la sesión activa.|
| Indicador de clientes activos| Número total de clientes activos. | Ofrece una referencia rápida del volumen de clientes.| Se actualiza con los datos del sistema. |
| Selector de período | Período del informe; en la captura se muestra marzo de 2025.| Permite cambiar el período que se consulta.| Los indicadores y gráficos se actualizan con el período elegido.|
| Selector de clientes | Opción «Clientes» situada junto al selector de período.| Permite seleccionar el ámbito de clientes del informe.| El contenido se ajusta a la selección disponible. |
| Botón «Nueva factura» | Acción de creación de factura.| Abre UI-05.| Solo se permite continuar si el usuario dispone de permisos de generación. |
| Indicador de facturación total| Importe facturado durante el período seleccionado.| Muestra el total facturado.| Se presenta con su divisa.|
| Indicador de total cobrado | Importe cobrado y número de facturas pagadas.| Muestra los cobros recibidos.| Se actualiza según los pagos registrados.|
| Indicador pendiente de cobro| Importe pendiente y número de facturas pendientes. | Permite identificar importes que todavía no se han cobrado. | Se diferencia de los importes vencidos.|
| Indicador de importe impagado | Importe vencido y número de facturas vencidas. | Permite identificar la deuda vencida. | Se diferencia visualmente del importe pendiente. |
| Gráfico «Evolución de facturación» | Evolución de los ingresos registrados durante los últimos meses. | Permite observar la evolución de la facturación.            | Se actualiza según el período consultado. |
| Gráfico «Estado de los cobros»| Distribución de facturas pagadas, pendientes y vencidas. | Resume visualmente el estado de las facturas. | Cada estado aparece identificado mediante texto y color. |
| Actividad reciente | Operaciones recientes, como creación de facturas, recepción de cobros o actualización de clientes. | Permite consultar los últimos movimientos. | Se muestra la información disponible de cada actividad. |
| Últimas facturas| Número de factura, cliente, fecha, importe y estado. | Permite consultar las facturas más recientes.| Los estados se identifican mediante etiquetas.|
| Estado del sistema | Indicador «Sistema operativo» en la parte inferior del menú lateral.| Informa del estado general mostrado en el prototipo.| Se representa mediante un indicador visual y texto.|

| Situación| Respuesta de la interfaz | Destino o recuperación|
|---------------------------|------------------------------------------------------------------|-------------------------------------------------------------------|
| Acceso permitido | Se muestran los indicadores, gráficos y listados. | El usuario permanece en el Dashboard y puede abrir otros módulos. |
| Acceso de Lector | Se deniega el acceso al informe financiero. | Se impide consultar el Dashboard.|
| Error al cargar los datos | Se informa de que no ha sido posible recuperar la información.   | Se permite volver a intentar la consulta. |
| Período sin información | Se informa de que no existen datos para el período seleccionado. | El usuario puede cambiar el período. |
| Cambio de período | Se actualizan los indicadores y gráficos. | El usuario permanece en el Dashboard. |

**Nota:** los importes y cantidades visibles en la captura son datos de demostración.

### UI-03 — Gestión de clientes

- **Actores:** Administrador, SuperAdministrador y Lector, este último limitado a sus clientes asignados y a las operaciones permitidas.
- **Requisitos y casos de uso:** CU-08, UR-03, UR-06, FR-01 a FR-16, FR-36, FR-37, FR-59, FR-62 y FR-69.
- **Acceso:** desde la opción Clientes del menú lateral o desde el acceso correspondiente del Dashboard.
- **Objetivo:** consultar y administrar el directorio de clientes, crear o modificar sus fichas e importar varios clientes mediante archivos CSV.

**Bocetos:**

<figure>
<img src="../prototipos/UI-03-gestion-clientes.png"
alt="Listado de clientes" />
<figcaption aria-hidden="true">Listado de clientes</figcaption>
</figure>

<figure>
<img src="../prototipos/UI-03-alta-edicion-cliente.png"
alt="Alta y edición de cliente" />
<figcaption aria-hidden="true">Alta y edición de cliente</figcaption>
</figure>

<figure>
<img src="../prototipos/UI-03-importacion-csv-correcta.png"
alt="Importación CSV correcta" />
<figcaption aria-hidden="true">Importación CSV correcta</figcaption>
</figure>

<figure>
<img src="../prototipos/UI-03-importacion-csv-errores.png"
alt="Importación CSV con errores" />
<figcaption aria-hidden="true">Importación CSV con errores</figcaption>
</figure>

| Elemento de interfaz | Datos mostrados/introducidos | Acción o comportamiento | Validación / feedback |
|----------------------------------------|-----------------------------------------------------------------------------------------|------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| Buscador de clientes | Nombre comercial o NIF. | Permite localizar un cliente concreto. | Se muestran los registros coincidentes. |
| Filtro de estado | Estado del cliente; la captura muestra «Todos». | Permite limitar el listado por estado. | Se actualiza el directorio según la selección. |
| Contador de clientes | Número total de clientes registrados. | Informa del volumen de registros. | Se actualiza con los datos disponibles. |
| Botón «Importar CSV» | Archivo CSV con los datos de clientes. | Abre el diálogo de importación masiva. | Se comprueba que el archivo tenga formato CSV y no supere el límite mostrado de 10 MB. |
| Botón «Nuevo cliente» | Datos de una nueva ficha. | Abre el formulario de alta. | Los campos obligatorios aparecen marcados con asterisco.                                      |
| Directorio de clientes | Nombre comercial, NIF, responsable, tipo de plan, facturación anual, estado y acciones. | Permite consultar y seleccionar clientes. | Solo se muestran los clientes que el usuario puede consultar. |
| Acciones de cada cliente | Iconos de consulta, edición, asignación y desactivación. | Permiten operar sobre el registro seleccionado. | Las acciones se habilitan según los permisos del usuario. |
| Formulario: identificación | NIF, nombre comercial y razón social.                                                   | Permite introducir los datos identificativos de la empresa. | Se validan los campos obligatorios. |
| Formulario: dirección y clasificación  | Dirección fiscal, departamento, tipo de plan y fecha de inicio del plan. | Permite completar la información administrativa del cliente. | Se comprueba que los campos obligatorios estén cumplimentados y que los valores sean válidos. |
| Formulario: facturación | Rango de facturación anual, estado y control de facturación recurrente. | Permite establecer las características de facturación mostradas en la ficha. | Se validan los valores seleccionados. |
| Información de contactos | Contacto principal, correo electrónico y teléfono. | Permite registrar los datos de contacto. | Se comprueba el formato de los datos introducidos. |
| Acción «Añadir contacto» | Datos de un contacto adicional. | Permite incorporar otro contacto a la ficha. | Se validan los datos del nuevo contacto. |
| Botones «Cancelar» y «Guardar cliente» | Datos introducidos en el formulario. | Descarta o guarda la ficha.                                                  | Se informa del resultado de la operación. |
| Área de carga CSV | Archivo arrastrado o seleccionado desde el equipo. | Permite seleccionar el archivo que se va a validar. | Se muestra el nombre y tamaño del archivo seleccionado. |
| Resultado de validación CSV | Número de registros detectados, duplicados y errores. | Permite revisar el archivo antes de importarlo.                              | Se indica si el formato es correcto o si existen errores que deben corregirse. |
| Botón «Descargar errores» | Relación de errores encontrados. | Permite descargar el informe de errores de la importación. | Solo se muestra en el estado de importación con errores. |
| Botones de importación | «Importar \[n\] clientes» o «Seleccionar otro archivo». | Confirma la importación o permite sustituir el CSV. | La importación solo puede confirmarse cuando la validación lo permite. |

| Situación | Respuesta de la interfaz | Destino o recuperación |
|----------------------------------------|--------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| Consulta correcta | Se muestra el directorio de clientes. | El usuario puede buscar, filtrar o seleccionar un registro. |
| Alta o modificación correcta | Se confirma el guardado de la ficha. | El directorio refleja los datos actualizados. |
| CSV válido | Se muestra el aviso «Formato correcto» y el número de clientes listos para importar. | El usuario puede confirmar la importación. |
| CSV con errores | Se muestra el número de errores y se identifican las filas y campos afectados. | El usuario puede descargar los errores, corregir el archivo y volver a seleccionarlo. |
| Error de guardado | Se informa de que no se ha podido completar la operación. | Se permite revisar los datos y volver a intentarlo. |
| Baja de cliente con facturas impagadas | Se informa de que la baja no puede completarse mientras existan importes pendientes. | Se mantiene el seguimiento hasta regularizar la situación. |
| Acceso no autorizado | Se impide consultar o modificar clientes fuera del ámbito asignado. | Se mantiene el acceso dentro de los permisos del usuario. |

**Nota:** los ejemplos de importación mostrados en las capturas son ficticios. En el ejemplo correcto aparecen 18 registros y ningún NIF duplicado; en el ejemplo con errores se señalan un NIF duplicado, un nombre comercial ausente y una fecha de inicio no válida.

### UI-04 — Historial de facturas

- **Actores:** Administrador, SuperAdministrador y Lector (solo facturas de clientes asignados).
- **Requisitos y casos de uso:** CU-02, UR-02, UR-07, UR-08, FR-24, FR-26, FR-28, FR-29, FR-38, FR-42, FR-43, FR-44, FR-45, FR-46 y FR-63.
- **Acceso:** desde la opción Facturas del menú lateral. También se contempla el acceso desde el contexto de un cliente.
- **Objetivo:** consultar las facturas emitidas, localizar registros mediante filtros, descargar los documentos PDF y comprobar el estado de los pagos.

**Boceto:**

<figure>
<img src="../prototipos/UI-04-historial-facturas.png"
alt="Historial de facturas" />
<figcaption aria-hidden="true">Historial de facturas</figcaption>
</figure>

| Elemento de interfaz | Datos mostrados/introducidos  | Acción o comportamiento | Validación / feedback |
|----------------------------|--------------------------------------------------------------------------------------|-----------------------------------------------------|---------------------------------------------------------------------|
| Buscador | Número de factura o nombre del cliente. | Permite localizar facturas concretas. | Se muestran las coincidencias. |
| Filtro de estado | Todas, Pendientes, Pagadas y Vencidas. | Permite filtrar por situación de pago. | El listado se actualiza según el estado seleccionado.|
| Filtro de tipo| Tipo de factura.| Permite limitar los resultados por tipo.| Se muestran las facturas coincidentes.|
| Filtro de fechas| Período de emisión o consulta.| Permite limitar el historial por fechas.| Se actualiza el listado con el intervalo seleccionado.|
| Contador de facturas| Número de facturas disponibles.| Informa del volumen de registros.| Se actualiza según los datos y filtros.|
| Tabla de facturas emitidas | Número, cliente, fecha de emisión, fecha de vencimiento, importe, estado y acciones. | Permite consultar las facturas disponibles.| El Lector solo ve las facturas de los clientes que tiene asignados. |
| Etiqueta de estado| Pagada, Pendiente o Vencida.| Permite reconocer la situación de la factura.| El estado se representa mediante texto y color.|
| Acción «Detalle»| Información de la factura seleccionada.| Abre la consulta del detalle correspondiente.| Se comprueba que el usuario tenga permiso de consulta.|
| Acción «PDF»| Documento PDF asociado a la factura.| Permite descargar el documento.| Se informa si la descarga no puede realizarse.|
| Acción «Pago»| Información del estado de pago.| Permite consultar el estado del pago de la factura. | Se muestra el resultado de la consulta o el error correspondiente.  |
| Paginación| Página actual y total de páginas.| Permite recorrer el historial.| Se actualiza el conjunto de facturas mostrado.|

| Situación| Respuesta de la interfaz| Destino o recuperación|
|------------------------------|--------------------------------------------------------------------|---------------------------------------------------------------|
| Consulta correcta| Se muestra el historial de facturas.| El usuario puede seleccionar una factura.|
| Filtrado correcto| Se actualiza el listado según los criterios seleccionados.| Se permanece en UI-04.|
| Descarga correcta| Se obtiene el documento PDF.| Se permanece en el historial.|
| Consulta de pago correcta| Se muestra el estado devuelto para la factura.| Se permanece en el historial o en el detalle correspondiente. |
| Sin resultados| Se informa de que no hay facturas que coincidan con los criterios. | Se pueden modificar los filtros.|
| Error de consulta o descarga | Se informa de que no ha sido posible completar la operación.| Se permite volver a intentarlo.|
| Acceso no autorizado| Se impide acceder a facturas no asignadas.| Se mantiene el ámbito de consulta permitido.|

### UI-05 — Generación de facturas

- **Actores:** usuarios con permisos de generación; el Lector puede crear y editar facturas de sus clientes asignados dentro de las restricciones establecidas.
- **Requisitos y casos de uso:** CU-03, UR-01, UR-08, FR-17 a FR-35, FR-47 a FR-55, FR-60 y FR-61.
- **Acceso:** desde el botón «Nueva factura» del Dashboard o desde el contexto de gestión de clientes.
- **Objetivo:** preparar una factura, seleccionar su modalidad, revisar el resumen de emisión y guardar un borrador o emitirla cuando se cumplan los permisos y aprobaciones necesarios.

**Boceto:**

<figure>
<img src="../prototipos/UI-05-generacion-facturas.png"
alt="Generación de facturas" />
<figcaption aria-hidden="true">Generación de facturas</figcaption>
</figure>

| Elemento de interfaz| Datos mostrados/introducidos| Acción o comportamiento| Validación / feedback|
|---------------------------------------------------|-------------------------------------------------------------------------------------------|----------------------------------------------------------------------------|--------------------------------------------------------------------------|
| Selector de cliente| Cliente al que se asociará la factura.| Permite seleccionar el cliente.| Solo deben estar disponibles los clientes accesibles para el usuario.    |
| Datos autocompletados| Nombre comercial, razón social, NIF, responsable y dirección.| Completa la información del cliente seleccionado.| Se utilizan los datos registrados en su ficha.|
| Selector de tipo de factura| Puntual, Recurrente, Extraordinaria o Rectificativa.| Permite elegir la modalidad de facturación.| La selección determina los apartados específicos que se muestran.|
| Datos de emisión| Serie, número, fecha de emisión y vencimiento.| Permite revisar los datos identificativos y temporales de la factura.| El número se asigna al emitir la factura, tal como indica el prototipo.  |
| Datos económicos y descriptivos| Importe, concepto, divisa e idioma.| Permite completar la información de la factura.| Se validan los datos necesarios antes de guardar o emitir.|
| Apartado de factura rectificativa| Selector de factura original.| Permite vincular la rectificativa con la factura que se corrige.| Se solicita cuando se selecciona el tipo Rectificativa.|
| Estado de aprobación extraordinaria| Indicador de aprobación pendiente.| Informa de que una factura extraordinaria requiere aprobación previa.| No se debe emitir hasta cumplir la condición de aprobación.|
| Resumen de emisión| Cliente, tipo, fecha de emisión, vencimiento e importe.| Permite revisar los datos principales antes de emitir.| El resumen refleja la información introducida.|
| Estados contemplados| Borrador guardado, Aprobación pendiente, Aprobada, Rechazada y Error.| Informa del estado del proceso de emisión o aprobación.| Cada estado aparece identificado en el panel correspondiente.|
| Información de notificación| Aviso de que la notificación de cobro se enviará al emitir la factura, incluyendo el PDF. | Informa del envío automático previsto.| El envío se realiza a través del sistema de notificaciones.|
| Botones «Cancelar», «Guardar borrador» y «Emitir» | Datos de la factura.| Permiten abandonar el formulario, guardar sin emitir o iniciar la emisión. | La emisión está condicionada por los permisos y aprobaciones aplicables. |

| Situación| Respuesta de la interfaz| Destino o recuperación|
|-----------------------------|--------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| Guardado correcto| Se muestra el estado «Borrador guardado».| El borrador queda disponible para su recuperación.|
| Emisión correcta| Se confirma la emisión de la factura.| La factura pasa al historial de UI-04.|
| Requiere aprobación| Se muestra «Aprobación pendiente».| La emisión queda pendiente de la aprobación correspondiente.|
| Rechazo de aprobación| Se muestra el estado «Rechazada».| No se completa la emisión.|
| Error de permisos| Se informa de que el usuario no puede realizar la operación. | Se impide guardar o emitir la acción no autorizada.|
| Error de guardado o emisión | Se muestra el estado de error.| Se permite revisar los datos y volver a intentarlo.|
| Cancelación| Se abandona el formulario.| Los cambios no guardados se descartan; los borradores previamente guardados permanecen disponibles. |

**Notas de diseño:**

- El prototipo indica que la notificación de cobro se enviará automáticamente al emitir la factura y que incluirá el documento PDF.
- La pantalla muestra el aviso «Sin desglose fiscal»; por tanto, no se documentan campos de impuestos que no aparecen en el diseño.
- El Lector puede crear y editar facturas de sus clientes asignados, pero no modificar el importe. La emisión sigue sujeta a los permisos y aprobaciones correspondientes.
- Los datos de cliente e importes de la captura son de demostración.

### UI-06 — Preferencias de pago

- **Actores:** usuarios autorizados para modificar las condiciones del cliente. El Lector dispone únicamente de las modificaciones expresamente permitidas.
- **Requisitos y casos de uso:** CU-04, FR-07, FR-08, FR-39 y FR-40.
- **Acceso:** desde el contexto de gestión del cliente, mediante la opción de preferencias de pago.
- **Objetivo:** consultar la información del cliente y sus preferencias actuales, registrar una nueva preferencia y mostrar si el cambio queda guardado o requiere aprobación.

**Boceto:**

<figure>
<img src="../prototipos/UI-06-preferencias-pago.png"
alt="Preferencias de pago" />
<figcaption aria-hidden="true">Preferencias de pago</figcaption>
</figure>

| Elemento de interfaz| Datos mostrados/introducidos| Acción o comportamiento| Validación / feedback|
|----------------------------------------|---------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Identificación del cliente| Nombre comercial, razón social, NIF y responsable.| Identifica al cliente cuyas preferencias se consultan.| Se muestran los datos de la ficha seleccionada.|
| Información del plan| Tipo de plan, fecha de inicio, rango de facturación anual, divisa, estado y facturación recurrente.| Permite revisar las características del cliente relacionadas con su facturación. | Se muestran los valores registrados.|
| Preferencia actual| Texto de la preferencia registrada.| Permite consultar la preferencia vigente.| Si no hay una preferencia registrada, se muestra ese estado.|
| Cambio pendiente| Información de si existe una modificación pendiente.| Permite identificar si hay cambios sin resolver.| Si no existen, se muestra «Sin cambios pendientes».|
| Campo «Editar preferencia de pago»| Texto libre para describir la preferencia acordada.| Permite registrar el cambio solicitado.| Se conserva el contenido introducido para su validación y guardado.|
| Aviso de revisión| Mensaje que indica que algunos cambios pueden generar una solicitud de aprobación y una notificación interna. | Informa de que el cambio puede requerir revisión.| Se muestra cuando corresponda según las reglas de autorización.|
| Estados posibles| Guardado, Aprobación pendiente, Falta de permisos y Error.| Informa del resultado de la operación.| El estado se muestra mediante una etiqueta identificada por texto y color.|
| Información de permisos| Restricciones aplicables al Lector.| Informa de los cambios permitidos para clientes asignados.| El Lector puede modificar los datos, el estado, el tipo de plan y el rango de facturación de sus clientes asignados; otros cambios requieren autorización. |
| Botones «Cancelar» y «Guardar cambios» | Preferencia introducida.| Descarta o solicita guardar la modificación.| Se informa del resultado y, si procede, de la aprobación pendiente.|

| Situación| Respuesta de la interfaz| Destino o recuperación|
|------------------------------|-----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------|
| Modificación correcta| Se muestra el estado «Guardado».| La preferencia queda actualizada.|
| Cambio que requiere revisión | Se muestra «Aprobación pendiente» y se genera la solicitud y notificación interna correspondientes. | El cambio queda pendiente de resolución.|
| Falta de permisos| Se muestra «Falta de permisos».| No se aplican los cambios no autorizados.|
| Error de actualización| Se muestra el estado «Error».| Se mantienen los datos anteriores y se permite volver a intentarlo. |
| Cancelación| Se descartan los cambios no guardados.| Se vuelve al contexto del cliente.|

**Nota:** la propia captura indica que las preferencias actuales no especifican métodos ni condiciones de pago. Por ello, no se añaden campos de métodos de pago, cuotas o condiciones concretas que no estén definidos en el diseño.

### UI-07 — Gestión de usuarios

- **Actores:** Administrador y SuperAdministrador.
- **Requisitos y casos de uso:** CU-07, UR-03, FR-58, FR-64, FR-65, FR-66, FR-67, FR-68, FR-69 y FR-83.
- **Acceso:** desde la opción Usuarios del menú lateral. La pantalla indica que esta sección está disponible únicamente para Administrador y SuperAdministrador.
- **Objetivo:** administrar las cuentas internas, sus roles, su estado y los clientes que tiene asignados cada Lector.

**Boceto:**

<figure>
<img src="../prototipos/UI-07-gestion-usuarios.png"
alt="Gestión de usuarios" />
<figcaption aria-hidden="true">Gestión de usuarios</figcaption>
</figure>

| Elemento de interfaz| Datos mostrados/introducidos| Acción o comportamiento| Validación / feedback|
|----------------------------------------|---------------------------------------------------------------------------|----------------------------------------------------------------------|---------------------------------------------------------------|
| Indicadores de usuarios| Total de usuarios, usuarios activos e inactivos.| Ofrecen un resumen de las cuentas registradas.| Se actualizan con los datos disponibles.|
| Buscador de usuarios| Correo corporativo.| Permite localizar una cuenta.| Se muestran las coincidencias.|
| Tabla de usuarios| Correo corporativo, rol, estado, número de clientes asignados y acciones. | Permite consultar y seleccionar usuarios.| Se muestran los usuarios disponibles para el administrador.   |
| Acciones por usuario| Editar, Asignar y Desactivar.| Permiten modificar la cuenta, gestionar sus clientes o desactivarla. | Se aplican los permisos del usuario que realiza la operación. |
| Botón «Nuevo usuario»| Datos de una nueva cuenta.| Prepara el formulario de alta.| Se comprueban los campos obligatorios.|
| Correo corporativo| Dirección de correo del nuevo usuario.| Identifica la cuenta.| Debe pertenecer al dominio corporativo permitido.|
| Contraseña inicial| Contraseña inicial del usuario.| Permite establecer la credencial inicial.| Se valida antes de guardar.|
| Selector de rol| Lector o Administrador.| Permite asignar uno de los roles disponibles en el formulario.| El rol asignado determina los permisos de la cuenta.|
| Control «Usuario activo»| Estado activo/inactivo.| Permite activar o desactivar la cuenta desde el formulario.| Se refleja el estado seleccionado.|
| Clientes asignados al Lector| Listado de clientes con casillas de selección.| Permite seleccionar los clientes que podrá consultar el Lector.| Se guardan las asignaciones seleccionadas.|
| Resultado del guardado| Estados Guardado o Error.| Informa del resultado de la operación.| Se muestra el estado correspondiente.|
| Registro de actividad| Aviso de que la actividad se registra en LogActividad.| Informa de la auditoría de las operaciones.| Los cambios confirmados quedan registrados.|
| Botones «Cancelar» y «Guardar usuario» | Datos de la cuenta y asignaciones.| Descarta o guarda la información.| Se confirma el resultado del guardado.|

| Situación| Respuesta de la interfaz| Destino o recuperación|
|------------------------|----------------------------------------------------------|------------------------------------------------------------|
| Creación correcta| Se confirma el alta del usuario.| La cuenta aparece en el listado.|
| Modificación correcta  | Se confirma la actualización de los datos, rol o estado. | Se muestra el listado actualizado.|
| Asignación correcta| Se confirma la asignación de clientes.| El Lector tendrá acceso a los clientes seleccionados.|
| Desactivación correcta | Se actualiza el estado de la cuenta.| El usuario queda inactivo.|
| Error de guardado| Se muestra el estado «Error».| Se mantienen los datos anteriores y se permite reintentar. |
| Acceso no autorizado| Se impide acceder a la sección o ejecutar la operación.| Se vuelve a las opciones permitidas para el rol.|

### UI-08 — Historial de modificaciones

- **Actores:** Administrador y SuperAdministrador.
- **Requisitos y casos de uso:** CU-09, FR-55, FR-75, FR-81, FR-82 y FR-83.
- **Acceso:** desde la opción Historial de modificaciones del menú lateral.
- **Objetivo:** consultar cronológicamente las operaciones registradas, identificar quién las realizó y revisar la entidad y el detalle asociado.

**Boceto:**

<figure>
<img src="../prototipos/UI-08-historial-modificaciones.png"
alt="Historial de modificaciones" />
<figcaption aria-hidden="true">Historial de modificaciones</figcaption>
</figure>

| Elemento de interfaz| Datos mostrados/introducidos| Acción o comportamiento| Validación / feedback|
|-----------------------------------|----------------------------------------------------------------------|--------------------------------------------------------|----------------------------------------------------|
| Indicadores de actividad| Total de registros y actividad del día.| Ofrecen un resumen del historial.| Se actualizan con los registros disponibles.|
| Filtro de usuario| Usuario responsable de la operación.| Permite consultar la actividad de un usuario concreto. | Se actualizan los resultados según la selección.   |
| Filtro «Desde»| Fecha inicial del período.| Establece el comienzo del intervalo de consulta.| Se valida el intervalo seleccionado.|
| Filtro «Hasta»| Fecha final del período.| Establece el final del intervalo de consulta.| Se valida el intervalo seleccionado.|
| Botón «Aplicar»| Criterios de búsqueda seleccionados.| Ejecuta la consulta filtrada.| Se muestran los resultados coincidentes.|
| Botón «Limpiar»| Filtros aplicados.| Restablece los criterios de búsqueda.| Se permite volver a consultar sin esos filtros.|
| Registro de actividad| Fecha/hora, autor, acción, tipo de entidad, ID de entidad y detalle. | Permite consultar los eventos registrados.| Los registros aparecen ordenados cronológicamente. |
| Detalle del registro seleccionado | Fecha/hora, autor, acción, entidad, identificador y detalle.| Amplía la información del registro seleccionado.| Se actualiza al seleccionar otra fila.|
| Estados de consulta| Resultados, Sin resultados y Error de consulta.| Informa del resultado de la búsqueda.| El estado se identifica mediante texto y color.    |
| Paginación| Página actual y total de páginas.| Permite recorrer los registros.| Se actualiza el conjunto de filas mostrado.|

| Situación| Respuesta de la interfaz| Destino o recuperación|
|----------------------|----------------------------------------------------|---------------------------------------------------------------|
| Consulta correcta| Se muestran los registros de actividad.| El usuario puede seleccionar un registro para ver su detalle. |
| Filtrado correcto| Se muestran únicamente los registros coincidentes. | Se permanece en UI-08.|
| Sin resultados| Se muestra el estado «Sin resultados».| Se pueden modificar los filtros o limpiarlos.|
| Error de consulta    | Se muestra el estado «Error de consulta».| Se permite volver a intentar la consulta.|
| Acceso no autorizado | Se impide consultar el historial.| Se vuelve a las opciones permitidas para el rol.|

### UI-09 — Documentación y ayuda

- **Actores:** todos los usuarios autenticados.
- **Requisitos y casos de uso:** CU-05 y FR-88.
- **Acceso:** desde la opción Documentación del menú lateral.
- **Objetivo:** proporcionar un centro de ayuda organizado por apartados para facilitar la consulta de instrucciones de uso de Leoncitos.

**Boceto:**

<figure>
<img src="../prototipos/UI-09-documentacion-ayuda.png"
alt="Documentación y ayuda" />
<figcaption aria-hidden="true">Documentación y ayuda</figcaption>
</figure>

| Elemento de interfaz | Datos mostrados/introducidos | Acción o comportamiento | Validación / feedback |
|----------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|----------------------------------------------------------------------------|
| Buscador de documentación | Texto de búsqueda. | Permite localizar contenido de ayuda. | Se muestran las coincidencias disponibles. |
| Índice de documentación | Nueve apartados: Introducción, Inicio de sesión, Gestión de clientes, Historial de facturas, Generación de facturas, Preferencias de pago, Gestión de usuarios, Historial de modificaciones y Configuración global. | Permite seleccionar el apartado que se desea consultar. | El apartado seleccionado queda resaltado. |
| Ruta o breadcrumb | Ubicación del apartado dentro de la documentación. | Identifica la sección abierta. | Se actualiza al cambiar de apartado. |
| Estado del contenido | Estado «Cargado», «Apartado no disponible» o «Error de carga». | Informa de la disponibilidad del contenido. | Se muestra el estado correspondiente. |
| Panel de contenido | Título, explicación y contenido del apartado seleccionado. | Presenta la información de ayuda. | Se muestra el contenido disponible.|
| Contenido demostrativo | Texto de ejemplo de la sección seleccionada.| Permite visualizar la estructura prevista de la ayuda. | El prototipo indica que el contenido completo está pendiente de completar. |
| Botones «Anterior» y «Siguiente» | Posición del apartado dentro del índice.| Permiten recorrer los apartados de forma secuencial. | Se actualiza el contenido y el indicador de posición.  |

| Situación | Respuesta de la interfaz | Destino o recuperación |
|----------------------------|----------------------------------------------------|-----------------------------------------------------------------------------------------|
| Contenido disponible | Se muestra el apartado seleccionado. | El usuario puede consultar otro apartado desde el índice o los controles de navegación. |
| Apartado no disponible | Se muestra el estado «Apartado no disponible». | Se permite seleccionar otro apartado. |
| Error de carga | Se muestra el estado «Error de carga». | Se puede volver a intentar la consulta o cambiar de apartado.|
| Navegación entre apartados | Se actualiza el contenido y el número de apartado. | Se permanece en UI-09. |

**Nota de alcance:** la captura indica «Pendiente de completar» y aclara que el texto mostrado es demostrativo. Por tanto, el diseño visual del centro de ayuda está representado, pero el contenido definitivo de sus apartados todavía debe completarse.

### UI-10 — Configuración global

- **Actores:** exclusivamente SuperAdministrador.
- **Requisitos y casos de uso:** CU-10, UR-05, FR-70, FR-71, FR-72, FR-73, FR-74, FR-75, FR-76, FR-77, FR-83 y FR-84.
- **Acceso:** desde la opción Configuración global del menú lateral, visible únicamente para SuperAdministrador.
- **Objetivo:** consultar y modificar los parámetros generales del sistema, revisar los cambios antes de aplicarlos y disponer de recuperación ante errores.

**Boceto:**

<figure>
<img src="../prototipos/UI-10-configuracion-global.png"
alt="Configuración global" />
<figcaption aria-hidden="true">Configuración global</figcaption>
</figure>

| Elemento de interfaz | Datos mostrados/introducidos | Acción o comportamiento | Validación / feedback  |
|-----------------------------------|-----------------------------------------------------------|-----------------------------------------------------------|-------------------------------------------------------------------------------|
| Parámetros de pagos  | Plazo de pago por defecto, expresado en días.  | Permite establecer el plazo general de pago.  | Se valida que el valor introducido sea válido.  |
| Días de aviso de impago  | Lista editable de días en los que se realizarán avisos. | Permite añadir días de aviso. | Se muestra la lista configurada; en la captura aparece sin días configurados. |
| Formato de serie de factura | Plantilla de numeración, por ejemplo `FAC-{AAAA}-{NNNN}`. | Permite definir el formato de la serie de facturación.| Se comprueba que el formato sea válido.|
| Idioma principal | ES, EN, FR o DE.| Permite seleccionar el idioma principal de la aplicación. | Se muestra la opción seleccionada.|
| Período de conservación de datos  | Número de años.| Permite establecer el período de conservación.| Se valida el valor introducido.|
| Panel «Confirmación previa» | Resumen de los valores que se van a aplicar. | Permite revisar la configuración antes de confirmarla. | Se muestra el estado «Pendiente de confirmar». |
| Estados de aplicación | Aplicando, Éxito y Error. | Informa del resultado del proceso de actualización. | Se muestra el estado correspondiente. |
| Botón «Cancelar» | Cambios no aplicados. | Permite abandonar la modificación. | Se mantienen los valores anteriores. |
| Botón «Restaurar predeterminados» | Parámetros de configuración. | Solicita recuperar los valores predeterminados. | La acción se diferencia de la recuperación automática ante un error.|
| Botón «Guardar / Aplicar» | Nuevos parámetros. | Solicita aplicar la configuración revisada.| Se muestra el estado del proceso de actualización. |

| Situación | Respuesta de la interfaz | Destino o recuperación |
|------------------------|--------------------------------------------------------|------------------------------------------------------------------------------------------|
| Revisión previa | Se muestra el resumen de los valores que se aplicarán. | El SuperAdministrador puede confirmar, cancelar o restaurar los valores predeterminados. |
| Aplicación correcta | Se muestra el estado «Éxito». | La nueva configuración queda aplicada. |
| Error de actualización | Se muestra el estado «Error». | Se restaura la configuración original y se reactiva el sistema. |
| Acceso no autorizado | Se impide acceder a la configuración. | Se vuelve a las opciones permitidas para el rol.                                         |
| Cancelación | Se descartan los cambios no aplicados. | Se conserva la configuración anterior. |

**Nota:** los valores que aparecen en la captura son demostrativos. El
diseño mostrado incluye parámetros de pagos, avisos de impago, serie de
factura, idioma y conservación de datos; no se añaden otros apartados de
configuración que no aparezcan en la pantalla.


## 5. Decisiones de usabilidad y accesibilidad

| Principio | Decisión concreta | Pantalla(s) |
|-----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------|
| Consistencia y estándares | Se mantiene una estructura común con menú lateral, barra superior, título de pantalla, paneles oscuros y controles con el mismo estilo. El azul se utiliza para la navegación seleccionada y las acciones principales. | Todas |
| Visibilidad del estado y feedback | Las facturas, operaciones y consultas muestran estados textuales como Pagada, Pendiente, Vencida, Guardado, Aprobación pendiente, Error o Sin resultados. Los colores refuerzan la identificación, pero no sustituyen al texto. | UI-02 a UI-10  |
| Prevención de errores | Se marcan los campos obligatorios, se validan los datos del cliente y los CSV, se muestran los errores por fila y se contemplan permisos y aprobaciones antes de operaciones sensibles. La configuración global incluye una confirmación previa. | UI-01, UI-03, UI-05, UI-06, UI-07 y UI-10 |
| Eficiencia y simplicidad | Se incorporan buscadores, filtros, paginación, acciones por registro y autocompletado de datos del cliente para reducir pasos y evitar introducir información repetida. | UI-02, UI-03, UI-04, UI-05, UI-07 y UI-08 |
| Accesibilidad | Se utiliza texto legible sobre fondos oscuros, etiquetas descriptivas y estados identificados mediante texto y color. La implementación debe conservar contraste suficiente y permitir el uso de los controles en distintos tamaños de pantalla. | Todas |

Estas decisiones se relacionan con los requisitos de usabilidad, portabilidad, rendimiento y seguridad establecidos para el sistema. [NFR-01, NFR-02, NFR-03, NFR-04, NFR-05, NFR-06 y NFR-10]

## 6. Coherencia con el diseño del sistema

La siguiente tabla relaciona los casos de uso con las pantallas y operaciones del diseño. Se conservan los nombres de operaciones utilizados en la documentación del sistema.

| Caso de uso | Pantalla y acción | Componente / operación del diseño | Requisito |
|-------------|-------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------|
| CU-01 | UI-01 / Introducir credenciales e iniciar sesión. | `LeoncitosManager.iniciarSesion()`, `Usuario.autenticar()` y `LogActividad.registrarAccion()`. | FR-56, FR-57 y FR-58 |
| CU-02 | UI-04 / Consultar, filtrar y descargar facturas; comprobar el estado de pago. | `LeoncitosManager.consultarHistorialFactura()`, `consultarEstadoPago()`, `Factura.getEstado()`, `Entidad Bancaria.consultarPago()` y `LogActividad`. | FR-24, FR-26, FR-28, FR-29, FR-38, FR-42 a FR-46 y FR-63 |
| CU-03 | UI-05 / Crear, guardar borrador y emitir facturas. | `LeoncitosManager.generarFacturaPuntual()`, `generarFacturaExtraordinaria()`, `generarFacturaRectificativa()`, `emitirFacturaIndiv()`, `Factura.guardarBorrador()`, `reqAprobacion()` e `isAprobada()`. | FR-17 a FR-35, FR-47 a FR-55, FR-60 y FR-61 |
| CU-04 | UI-06 / Consultar y modificar las preferencias de pago. | `LeoncitosManager.modificarPreferenciasDePago()`, `Usuario.isAllowed()`, `Cliente.actualizarPreferencias()` y `LogActividad.registrarAccion()`. | FR-07, FR-08, FR-39 y FR-40 |
| CU-05 | UI-09 / Consultar la documentación de uso. | `LeoncitosManager.mostrarDocumentacion()`. | FR-88 |
| CU-06 | UI-02 / Acceder al Dashboard y consultar el informe financiero. | `LeoncitosManager.accederDashboard()`, `Usuario.getRole()`, `generarReporteDashboard()`, `mostrarReporteFinanciero()` y `LogActividad.registrarAccion()`. | FR-78, FR-79 y FR-80  |
| CU-07 | UI-07 / Crear y modificar usuarios y asignar clientes. | `LeoncitosManager.darAltaUsuario()`, `listarUsuarios()`, `modificarUsuario()` y `asignarClientes()`. | FR-64, FR-65, FR-66, FR-67, FR-68, FR-69 y FR-83 |
| CU-08 | UI-03 / Consultar, crear, modificar, dar de baja e importar clientes. | `LeoncitosManager.listarClientes()`, `darAltaCliente()`, `modificarCliente()`, `darBajaCliente()` e `importarClientesCSV()`.| FR-01 a FR-16, FR-36, FR-37, FR-59, FR-62 y FR-69 |
| CU-09 | UI-08 / Consultar y filtrar el historial de modificaciones. | `LeoncitosManager.consultarHistorialModificaciones()`, `LogActividad.getLog()`, `mostrarLogsCronologicos()` y `mostrarLogsFiltrados()`. | FR-55, FR-75, FR-81, FR-82 y FR-83 |
| CU-10 | UI-10 / Consultar y modificar la configuración global.                        | `LeoncitosManager.actualizarConfiguracionGlobal()`, `pausarAccionesSistema()`, `ConfiguracionGlobal.aplicarCambios()`, `restaurarConfiguracionOriginal()` y `rehabilitarSistema()`. | FR-70 a FR-77, FR-83 y FR-84 |

### 6.1. Consulta del estado de los pagos

- **Operación:** `consultarPago()`.
- **Proveedor:** módulo de consulta de cobros, inicialmente simulado e intercambiable.
- **Consumidor:** `LeoncitosManager`.
- **Caso de uso relacionado:** CU-02.
- **Requisitos relacionados:** FR-42, FR-43, FR-44, FR-45 y FR-46.

| Aspecto | Descripción |
|-------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Entradas | Referencia de la factura cuyo estado de pago se desea comprobar. |
| Salidas | Resultado de la consulta con el estado del pago asociado a la factura.|
| Precondiciones | La factura debe existir y el usuario debe disponer de permisos para consultarla.|
| Postcondiciones | Si se detecta el pago, la factura se marca como pagada y se detiene el flujo de recordatorios. Si no se ha recibido el pago, se mantiene su seguimiento hasta su vencimiento.                |
| Errores y restricciones | La consulta puede fallar por problemas de acceso a los datos o por inexistencia del cliente. Los errores contemplados en CU-02 se registran mediante `NotificacionInterna` y `LogActividad`. |
| Protocolo | No se especifica un protocolo concreto. La integración inicial será simulada y deberá permitir sustituir posteriormente el módulo por conexiones reales con Stripe o Revolut. |

### 6.2. Envío de notificaciones

- **Operación:** `enviarNotificacionesCobro()`.
- **Proveedor:** Sistema de Notificaciones.
- **Consumidor:** `LeoncitosManager`.
- **Caso de uso relacionado:** CU-03.
- **Requisitos relacionados:** FR-47 a FR-55.

| Aspecto | Descripción |
|-------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Entradas | Información de la factura, datos del cliente, destinatario y tipo de notificación. Cuando se emite una factura, se incluye el documento PDF correspondiente.   |
| Salidas | Resultado del envío de la notificación. |
| Precondiciones | Debe existir una operación que requiera el envío y deben estar disponibles los datos del destinatario. |
| Postcondiciones | Se envía la comunicación correspondiente al cliente o al usuario interno de TurbineH. Se registra el destinatario, canal, fecha y estado del envío.|
| Errores y restricciones | Las notificaciones al cliente se enviarán mediante correo electrónico y podrán utilizar también WhatsApp. Se deberán incluir los datos de contacto de soporte.|
| Protocolo | No se especifica un protocolo concreto de comunicación con el proveedor.|

El sistema contempla las siguientes comunicaciones de cobro:

- Envío de la factura al cliente cuando se genera.
- Primer recordatorio de pago el día 3.
- Segundo recordatorio el día 5.
- Avisos de impago cada 2-3 días desde el día 5 hasta detectar el pago.
- Notificación al usuario de TurbineH asignado cuando se detecte un pago y cuando se genere cada aviso de impago.

### 6.3. API de consulta de facturas pendientes

- **Operación:** consulta de facturas pendientes de un cliente.
- **Proveedor:** API de Leoncitos.
- **Consumidor:** otros sistemas externos autorizados, como una futura integración con BrainOS.
- **Requisitos relacionados:** FR-85, FR-86 y FR-87.

| Aspecto | Descripción |
|-------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| Entradas | Identificador del cliente sobre el que se desea realizar la consulta. |
| Salidas | Información que permita determinar si el cliente tiene facturas pendientes de pago.|
| Precondiciones | El cliente debe existir y el sistema externo debe disponer de autorización para realizar la consulta. |
| Postcondiciones | Se devuelve el resultado de la consulta sin modificar la información almacenada en Leoncitos. |
| Errores y restricciones | La consulta debe respetar los permisos y las restricciones de acceso a la información. |
| Protocolo | Todavía no se han definido el protocolo, los endpoints ni el formato de intercambio de datos. La API deberá diseñarse de forma extensible. |

Esta interfaz permitirá que otros sistemas consulten información sobre los pagos pendientes sin acceder directamente a la aplicación.


## 7. Revisión del diseño

La revisión se ha realizado contrastando las especificaciones con las capturas exportadas de las pantallas. Se han actualizado las descripciones para que reflejen los elementos que aparecen realmente en los diseños.

### 7.1. Estado de las pantallas

| Elemento | Estado |
|-------------------------------------|-----------------------------------------------------------------------------------------------|
| UI-01 — Inicio de sesión | Diseñado y exportado en PNG. |
| UI-02 — Dashboard | Diseñado y exportado en PNG. |
| UI-03 — Gestión de clientes | Diseñado y exportado en PNG: listado, alta/edición e importación CSV correcta y con errores. |
| UI-04 — Historial de facturas | Diseñado y exportado en PNG. |
| UI-05 — Generación de facturas | Diseñado y exportado en PNG. |
| UI-06 — Preferencias de pago | Diseñado y exportado en PNG. |
| UI-07 — Gestión de usuarios | Diseñado y exportado en PNG. |
| UI-08 — Historial de modificaciones | Diseñado y exportado en PNG. |
| UI-09 — Documentación y ayuda | Diseño visual exportado en PNG; contenido definitivo de los apartados pendiente de completar. |
| UI-10 — Configuración global | Diseñado y exportado en PNG. |

### 7.2. Observaciones y límites identificados

- Las capturas recibidas corresponden a pantallas de escritorio de 1440 × 1024 píxeles. La adaptación a móvil y tableta sigue siendo necesaria por los requisitos de portabilidad, pero no se aportan bocetos específicos de esos tamaños.
- Los datos visibles en las pantallas son de demostración y no deben interpretarse como información real de TurbineH.
- El contenido de ayuda de UI-09 está representado mediante texto demostrativo y debe completarse.
- UI-06 no concreta métodos ni condiciones de pago; la pantalla permite registrar una preferencia en texto libre y muestra los estados de autorización.
- La opción Cobros aparece en la navegación general, pero no se ha aportado una pantalla independiente para ella. La consulta de pago está representada en UI-04.
- UI-10 muestra los parámetros de plazo de pago, días de aviso de impago, formato de serie de factura, idioma principal y período de conservación. No se incorporan otros apartados que no estén representados en la captura.
- No se afirma que se hayan realizado pruebas con usuarios ni una evaluación heurística formal. La revisión documentada se limita a la comprobación de coherencia entre las capturas, el catálogo y las especificaciones.

### 7.3. Criterios comprobados

- Las diez pantallas del catálogo tienen una especificación y una referencia visual.
- UI-03 documenta sus cuatro estados exportados.
- Los permisos del Lector, Administrador y SuperAdministrador se reflejan en las pantallas correspondientes.
- Se documentan los estados de éxito, error, aprobación pendiente, ausencia de resultados y acceso no autorizado cuando corresponden al diseño.
- Las imágenes están incluidas en `prototipos/` y se enlazan mediante rutas relativas para que puedan visualizarse desde este documento.
