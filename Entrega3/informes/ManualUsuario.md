# Manual de usuario

**Aplicación:** Leoncitos (TurbineH - Gestión) · **Equipo:** Leoncitos · **Versión:** 1.0 (14/12/2026)

---

## 1. Introducción

Leoncitos es la plataforma interna de TurbineH para gestionar clientes, facturas, cobros y usuarios. La usa el personal de TurbineH; los clientes no acceden a ella.

Este manual describe el diseño de la aplicación a partir de sus bocetos; todavía no hay una versión en funcionamiento. Los nombres, importes y fechas de las imágenes son datos de demostración.

### Perfiles de usuario

| Tarea | Lector | Administrador | SuperAdministrador |
|---|---|---|---|
| Consultar el Dashboard | No | Sí | Sí |
| Consultar y gestionar clientes | Solo asignados, según permisos | Sí | Sí |
| Consultar facturas | Solo de clientes asignados | Sí | Sí |
| Generar facturas | Solo asignados, sin modificar el importe | Sí | Sí |
| Cambiar preferencias de pago | Solo lo autorizado | Sí | Sí |
| Gestionar usuarios | No | Sí | Sí |
| Consultar el historial de modificaciones | No | Sí | Sí |
| Consultar la ayuda | Sí | Sí | Sí |
| Cambiar la configuración global | No | No | Sí |

---

## 2. Primer acceso

**Necesitas:** un ordenador, tableta o móvil, y las credenciales que te proporcione el administrador. No existe registro público. Los bocetos muestran la versión de escritorio.

1. Abre Leoncitos.
2. En **Correo electrónico corporativo**, escribe tu correo de TurbineH.
3. En **Contraseña**, escribe tu contraseña. Con el icono del ojo puedes mostrarla u ocultarla.
4. Pulsa **Iniciar sesión**.

![Pantalla de inicio de sesión](../prototipos/UI-01_Inicio_de_sesión.png)

**Resultado esperado:** entras en la aplicación y ves las opciones que permite tu rol.

**Si algo sale mal:**

- «Usuario o contraseña incorrectos»: revisa los datos y vuelve a intentarlo.
- Correo no permitido: usa tu correo corporativo autorizado. Si no tienes, pídelo al administrador.

---

## 3. Visión general de la interfaz

![Dashboard](../prototipos/UI-02_Panel_principal_(Dashboard).png)

- Menú principal (izquierda): Dashboard, Clientes, Facturas, Cobros, Usuarios, Historial de modificaciones, Documentación y Configuración global. Solo puedes usar las opciones de tu rol.
- Buscador (arriba): localiza información relacionada con la pantalla en la que estás.
- Notificaciones y perfil (arriba a la derecha): avisos, tu nombre y tu rol.
- Zona central: contenido y acciones de la pantalla. El botón azul es la acción principal.
- Estado del sistema (abajo a la izquierda): indica «Sistema operativo».

Los estados se muestran siempre con texto y color (por ejemplo, Pagada, Pendiente o Vencida).

La opción **Cobros** no tiene todavía una pantalla propia en el diseño. Para comprobar un pago, sigue el apartado 4.6.

---

## 4. Operaciones principales

### Tareas comunes (según tus permisos)

### 4.1. Buscar y consultar un cliente

**Quién puede realizarla:** todos; el Lector, solo sus clientes asignados.

**Antes de empezar:** haber iniciado sesión.

**Pasos:**

1. Pulsa **Clientes** en el menú.
2. Busca por nombre comercial o NIF, o usa el filtro **Estado**.
3. En la fila del cliente, pulsa el icono del ojo para consultarlo.

![Directorio de clientes](../prototipos/UI-03_Gestión_de_clientes.png)

Iconos de cada fila: ojo (consultar), lápiz (editar), persona con «+» (asignar) y círculo tachado (dar de baja). Solo se activan los que permite tu rol.

**Resultado esperado:** ves los datos del cliente.

**Si algo sale mal:** si no aparece, revisa el texto y el filtro. Si no tienes acceso a ese cliente, pide a un administrador que te lo asigne.

### 4.2. Dar de alta o editar un cliente

**Quién puede realizarla:** Administrador, SuperAdministrador y Lector dentro de sus permisos.

**Antes de empezar:** ten a mano el NIF, el nombre comercial, la razón social, la dirección fiscal y los datos del plan.

**Pasos:**

1. En **Clientes**, pulsa **Nuevo cliente**, o el icono del lápiz para editar uno.
2. Completa los campos marcados con asterisco: NIF, nombre comercial, razón social, dirección fiscal, departamento, tipo de plan, fecha de inicio, rango de facturación anual y estado.
3. Activa o desactiva la **Facturación recurrente**.
4. Indica el contacto principal, su correo y su teléfono. Usa **+ Añadir contacto** si hay más.
5. Pulsa **Guardar cliente**.

![Formulario de cliente](../prototipos/UI-03_Alta_y_edición_de_cliente.png)

**Resultado esperado:** se confirma el guardado y el directorio muestra los datos actualizados.

**Si algo sale mal:** revisa los campos obligatorios y los formatos, y vuelve a guardar. **Cancelar** descarta los cambios.

### 4.3. Importar clientes desde un archivo CSV

**Quién puede realizarla:** usuarios con permiso para dar de alta clientes.

**Antes de empezar:** un archivo `.csv` de 10 MB como máximo.

**Pasos:**

1. En **Clientes**, pulsa **Importar CSV**.
2. Arrastra el archivo o pulsa **Seleccionar archivo**.
3. Revisa la validación: registros detectados, NIF duplicados y errores.
4. Si aparece **Formato correcto**, pulsa **Importar [n] clientes**.

![Importación correcta](../prototipos/UI-03_Importación_CSV_(Formato_correcto).png)

**Resultado esperado:** los clientes del archivo pasan al directorio.

**Si algo sale mal:** se indica cada fila con error (por ejemplo, NIF duplicado, nombre comercial ausente o fecha no válida). Pulsa **Descargar errores**, corrige el archivo y vuelve a cargarlo con **Seleccionar otro archivo**.

![Importación con errores](../prototipos/UI-03_Importación_CSV_(Errores).png)

### 4.4. Dar de baja un cliente

**Quién puede realizarla:** usuarios con permiso sobre ese cliente.

**Antes de empezar:** el cliente no debe tener importes pendientes de pago.

**Pasos:**

1. En **Clientes**, localiza al cliente.
2. Pulsa el icono de baja (círculo tachado).

**Resultado esperado:** el estado del cliente refleja la baja.

**Si algo sale mal:** si tiene facturas impagadas, la baja no se completa. Espera a que se regularice la situación.

### 4.5. Consultar facturas y descargar el PDF

**Quién puede realizarla:** todos; el Lector, solo facturas de sus clientes asignados.

**Antes de empezar:** la factura debe estar emitida.

**Pasos:**

1. Pulsa **Facturas** en el menú.
2. Filtra por número o cliente, estado (Todas, Pendientes, Pagadas, Vencidas), tipo o fechas.
3. Pulsa **Detalle** para ver la factura o **PDF** para descargarla.

![Historial de facturas](../prototipos/UI-04_Historial_de_facturas.png)

**Resultado esperado:** ves la factura u obtienes su PDF. Usa las flechas inferiores para cambiar de página.

**Si algo sale mal:** si no hay resultados, cambia los filtros. Si falla la consulta o la descarga, vuelve a intentarlo.

### 4.6. Comprobar el pago de una factura

**Quién puede realizarla:** quien pueda consultar esa factura.

**Antes de empezar:** localiza la factura en **Facturas**.

**Pasos:**

1. En la fila de la factura, pulsa **Pago**.
2. Revisa el estado devuelto.

**Resultado esperado:** ves el estado del pago. Si se detecta el pago, la factura queda como Pagada y se detienen los recordatorios.

**Si algo sale mal:** se muestra el error; vuelve a intentarlo más tarde. En la primera versión, la consulta bancaria está simulada.

### 4.7. Generar y emitir una factura

**Quién puede realizarla:** usuarios con permiso de generación. El Lector, solo para sus clientes asignados y sin modificar el importe.

**Antes de empezar:** el cliente debe estar registrado. Para una rectificativa, debes conocer la factura original.

**Pasos:**

1. Abre la generación con **Nueva factura** en el Dashboard, o desde el cliente en Clientes (el boceto aún no muestra ese botón).
2. Elige el **Cliente**; sus datos se completan solos.
3. Elige el tipo: **Puntual**, **Recurrente**, **Extraordinaria** o **Rectificativa**.
4. Revisa serie y fechas, y completa importe, concepto, divisa e idioma.
5. Si es rectificativa, selecciona la **Factura original**.
6. Comprueba el **Resumen de emisión**.
7. Pulsa **Guardar borrador** o **Emitir**. El diseño todavía no tiene una pantalla para recuperar borradores.

![Generación de facturas](../prototipos/UI-05_Generación_de_facturas.png)

**Resultado esperado:** al emitir se asigna el número, la factura aparece en el historial y se envía al cliente la notificación de cobro con el PDF. No hay desglose de impuestos.

**Si algo sale mal:**

- **Aprobación pendiente:** las extraordinarias no se emiten hasta que se aprueban.
- **Rechazada:** la factura no se emite.
- Falta de permisos o **Error:** revisa los datos y tus permisos, y vuelve a intentarlo.
- **Cancelar** descarta lo no guardado; los borradores anteriores se conservan.

### 4.8. Cambiar las preferencias de pago

**Quién puede realizarla:** usuarios autorizados para modificar las condiciones del cliente.

**Antes de empezar:** ten clara la preferencia acordada con el cliente.

**Pasos:**

1. Desde el cliente en **Clientes**, abre sus preferencias de pago (el boceto aún no muestra ese botón).
2. Revisa la **Preferencia actual** y si hay un **Cambio pendiente**.
3. Escribe la nueva preferencia en **Editar preferencia de pago**.
4. Pulsa **Guardar cambios**.

![Preferencias de pago](../prototipos/UI-06_Preferencias_de_pago.png)

**Resultado esperado:** estado **Guardado**. Si el cambio requiere revisión, aparece **Aprobación pendiente** y se avisa internamente.

**Si algo sale mal:** con **Falta de permisos** no se aplica nada; pide el cambio a un administrador. Con **Error** se mantienen los datos anteriores; reintenta.

### Tareas de Administrador y SuperAdministrador

### 4.9. Consultar el Dashboard

**Quién puede realizarla:** Administrador y SuperAdministrador.

**Antes de empezar:** haber iniciado sesión.

**Pasos:**

1. Pulsa **Dashboard**.
2. Elige el período y el ámbito de clientes.
3. Revisa facturación total, total cobrado, pendiente de cobro e importe impagado.
4. Consulta los gráficos, la actividad reciente y las últimas facturas. **Ver historial** y **Ver todas** amplían la información.

**Resultado esperado:** los indicadores y gráficos corresponden al período elegido (ver imagen del apartado 3).

**Si algo sale mal:** si no hay datos, cambia el período. Si falla la carga, vuelve a intentarlo. El Lector no tiene acceso.

### 4.10. Crear o modificar usuarios y asignar clientes

**Quién puede realizarla:** Administrador y SuperAdministrador.

**Antes de empezar:** ten el correo corporativo del usuario.

**Pasos:**

1. Pulsa **Usuarios**.
2. Pulsa **Nuevo usuario**, o **Editar** en una cuenta existente.
3. Indica el correo, la contraseña inicial y el rol (**Lector** o **Administrador**).
4. Ajusta **Usuario activo**.
5. Si es Lector, marca sus clientes asignados. También puedes usar **Asignar** en la tabla.
6. Pulsa **Guardar usuario**.

Para retirar el acceso, pulsa **Desactivar** en la fila de la cuenta.

![Gestión de usuarios](../prototipos/UI-07_Gestión_de_usuarios.png)

**Resultado esperado:** estado **Guardado** y el listado actualizado. La operación queda registrada.

**Si algo sale mal:** con **Error** se mantienen los datos anteriores; revisa los campos y reintenta.

### 4.11. Revisar el historial de modificaciones

**Quién puede realizarla:** Administrador y SuperAdministrador.

**Antes de empezar:** decide el usuario o las fechas que te interesan.

**Pasos:**

1. Pulsa **Historial de modificaciones**.
2. Filtra por **Usuario**, **Desde** y **Hasta**.
3. Pulsa **Aplicar**. Con **Limpiar** quitas los filtros.
4. Selecciona una fila para ver su detalle.

![Historial de modificaciones](../prototipos/UI-08_Historial_de_modificaciones.png)

**Resultado esperado:** ves quién hizo cada operación, cuándo y sobre qué.

**Si algo sale mal:** con **Sin resultados**, amplía las fechas o limpia los filtros. Con **Error de consulta**, reintenta.

### Tarea exclusiva del SuperAdministrador

### 4.12. Cambiar la configuración global

**Quién puede realizarla:** SuperAdministrador.

**Antes de empezar:** ten claros los nuevos valores; afectan a todo el sistema.

**Pasos:**

1. Pulsa **Configuración global**.
2. Modifica plazo de pago, días de aviso de impago (**+ Añadir**), formato de serie, idioma (ES, EN, FR, DE) o conservación de datos.
3. Revisa el panel **Confirmación previa**.
4. Pulsa **Guardar / Aplicar**.

**Restaurar predeterminados** recupera los valores por defecto del sistema; **Cancelar** descarta los cambios.

![Configuración global](../prototipos/UI-10_Configuración_global.png)

**Resultado esperado:** **Aplicando** y después **Éxito**.

**Si algo sale mal:** con **Error**, el sistema recupera la configuración original y se reactiva. Revisa los valores y reintenta.

### 4.13. Consultar la ayuda

**Quién puede realizarla:** todos los usuarios autenticados.

**Antes de empezar:** haber iniciado sesión.

**Pasos:**

1. Pulsa **Documentación**.
2. Elige un apartado del índice o usa el buscador.
3. Avanza con **Anterior** y **Siguiente**.

![Documentación y ayuda](../prototipos/UI-09_Documentación_y_ayuda.png)

**Resultado esperado:** ves el contenido del apartado. En el boceto, los textos están pendientes de completar.

**Si algo sale mal:** con **Apartado no disponible**, elige otro. Con **Error de carga**, reintenta.

---

## 5. Problemas frecuentes y ayuda

| Problema                          | Qué puedes hacer                                                                   |
| --------------------------------- | ---------------------------------------------------------------------------------- |
| No puedo iniciar sesión           | Revisa correo y contraseña. Si continúa, contacta con el administrador.            |
| No veo una opción o pantalla      | Depende de tu rol. Consulta la tabla del apartado 1.                               |
| No encuentro un cliente o factura | Revisa búsqueda y filtros. Si eres Lector, comprueba que el cliente esté asignado. |
| El CSV no se importa              | Descarga los errores, corrige las filas indicadas y vuelve a cargarlo.             |
| No puedo dar de baja un cliente   | Comprueba si tiene importes pendientes.                                            |
| La factura no se emite            | Revisa si está pendiente de aprobación, rechazada o si te faltan permisos.         |
| La configuración no se aplica     | El sistema recupera la anterior. Revisa los valores y reintenta.                   |
| Tengo dudas de uso                | Entra en **Documentación**.                                                        |

---

## 6. Cobertura (anexo técnico breve)

| Apartado del manual | Caso de uso | Pantallas |
|---|---|---|
| 2 | CU-01 | UI-01 |
| 4.1 - 4.4 | CU-08 | UI-03 |
| 4.5, 4.6 | CU-02 | UI-04 |
| 4.7 | CU-03 | UI-05 |
| 4.8 | CU-04 | UI-06 |
| 4.9 | CU-06 | UI-02 |
| 4.10 | CU-07 | UI-07 |
| 4.11 | CU-09 | UI-08 |
| 4.12 | CU-10 | UI-10 |
| 4.13 | CU-05 | UI-09 |