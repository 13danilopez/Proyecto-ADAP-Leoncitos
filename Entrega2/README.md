# Fuentes de la Entrega 2

- `informe.md`: índice y portada orientativos para preparar manualmente el informe PDF.
- `documentacion/*.md`: explicación y justificación de cada diagrama.
- `diagramas/*.puml`: fuentes PlantUML; exportad manualmente sus diagramas e insertadlos en el informe.
- `informe_scrum.md`: trabajo del equipo y evidencias de Scrum.
- `cambios_entrega1.md`: cambios de análisis y su impacto en el diseño.
- `evidencias/`: capturas reales del tablero de gestión.
- `informe-final/`: PDF consolidado de la segunda entrega.

# Diseño de la plataforma de facturación y cobros de TurbineH

Equipo Leoncitos

La plataforma automatiza la gestión de pagos y cobros de TurbineH. Es de uso interno, así que los clientes no acceden a ella. El diseño cuida que los procesos automáticos sean fiables, que las modificaciones dejen rastro y que el software sea modular para poder ampliarlo.

## Arquitectura

![Diagrama de despliegue](diagramas/arquitectura.png)

El diagrama de despliegue muestra dónde se ejecuta cada parte. El navegador carga una interfaz estática y se comunica con la API en JSON sobre HTTPS. La interfaz y la API van en contenedores Docker. La base de datos SQL está en un host propio, separada de la de TurbineH.

La pasarela de pago es externa y simula a Stripe o Revolut. Confirma los cobros a la API mediante un webhook.

Al separar la interfaz de la lógica de negocio, se puede rehacer una sin tocar la otra. Los permisos por rol se comprueban en el servidor.

## Diagrama de clases

![Diagrama de clases](diagramas/diagrama_clases.png)

`LeoncitosManager` es la clase de control y coordina las operaciones del sistema. Los usuarios internos tienen uno de tres roles: lector, administrador o superadministrador.

Cada cliente tiene al menos un contacto. Sus facturas se conservan aunque se dé de baja, porque una factura emitida tiene valor legal propio. Los pagos, en cambio, solo existen ligados a una factura.

Los estados, tipos, idiomas y roles son listas cerradas de valores. Los importes se guardan siempre junto a su divisa.

## Modelo de datos

![Modelo de datos](diagramas/modelo_datos.png)

El modelo lleva el diseño a tablas relacionales. Las etiquetas de cliente, los emails y teléfonos de contacto y los días de aviso de impago admiten varios valores, por lo que tienen tabla propia.

La base de datos protege varias reglas. Un borrador no tiene número de factura, para no gastar numeración, y el identificador de transacción impide registrar dos veces el mismo pago. Los usuarios se desactivan en lugar de borrarse y así se conserva quién hizo cada cosa.

## Casos de uso

Los diagramas de secuencia muestran el orden de los mensajes en cada caso de uso. `LeoncitosManager` recibe las peticiones y coordina al resto de participantes.

### CU-01: autenticación de usuario

![Secuencia CU-01](diagramas/secuencias/CU-01.png)

El usuario envía su correo y contraseña, y `Usuario` los valida. Si son correctos, entra en el sistema. Si no, ve el mensaje "Usuario o contraseña incorrectos". Los dos resultados quedan registrados en `LogActividad`.

### CU-02: consulta del historial de facturas

![Secuencia CU-02](diagramas/secuencias/CU-02.png)

Se puede consultar el historial de un cliente o el general, filtrarlo y descargar una factura en PDF. Para conocer el estado de un pago, el sistema pregunta a la entidad bancaria y revisa el estado de la factura. Un error en la consulta genera una notificación interna.

### CU-03: generación de facturas

![Secuencia CU-03](diagramas/secuencias/CU-03.png)

Primero se comprueban los permisos. La factura puede ser puntual, extraordinaria o rectificativa, y se puede guardar como borrador. Al emitirla se revisa si necesita aprobación. Una emisión correcta lanza los avisos de cobro. Una fallida se cancela y genera una notificación interna.

### CU-04: modificación de preferencias de pago

![Secuencia CU-04](diagramas/secuencias/CU-04.png)

Un usuario con permisos cambia las condiciones de pago de un cliente. Los descuentos extraordinarios y los precios pactados necesitan aprobación. El cambio queda registrado.

### CU-05: consulta de la documentación de uso

![Secuencia CU-05](diagramas/secuencias/CU-05.png)

El usuario abre la ayuda y el sistema le muestra la guía de uso. No modifica ningún dato.

### CU-06: acceso al dashboard de facturación

![Secuencia CU-06](diagramas/secuencias/CU-06.png)

El sistema comprueba el rol de quien entra. Un administrador o superadministrador recibe el informe financiero y la consulta se registra. A un lector se le deniega el acceso.

### CU-07: gestión de usuarios

![Secuencia CU-07](diagramas/secuencias/CU-07.png)

Un administrador o superadministrador crea usuarios, con la opción de asignarles clientes, o edita los que ya existen. Si falla el guardado, la operación se cancela y se crea una notificación interna.

### CU-08: gestión de clientes

![Secuencia CU-08](diagramas/secuencias/CU-08.png)

Los clientes se pueden crear a mano, importar desde un CSV, editar o dar de baja. Un archivo con formato incorrecto se rechaza. Los guardados, correctos o fallidos, quedan registrados.

### CU-09: historial de modificaciones

![Secuencia CU-09](diagramas/secuencias/CU-09.png)

El historial se muestra en orden cronológico y se puede filtrar por usuario y fechas. La propia consulta también queda anotada.

### CU-10: configuración global

![Secuencia CU-10](diagramas/secuencias/CU-10.png)

El superadministrador cambia los parámetros mientras el sistema mantiene sus acciones en pausa. Si la actualización falla, se restaura la configuración anterior. En ambos casos el sistema se reactiva y el resultado queda registrado.
