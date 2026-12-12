# Patrones de diseño

**Equipo:** Leoncitos · **Versión:** [versión]

---

## 1. Resumen

| ID    | Patrón    | Categoría      | Problema concreto                                                                                               | Elemento afectado                                                                                                                                                                                 |
| ----- | --------- | -------------- | --------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PD-01 | Strategy  | Comportamiento | Los permisos dependen del rol y no deben resolverse con condicionales dispersos por `Usuario`                   | - `Usuario`<br>- `Rol`<br>- `Lector`<br>- `Administrador`<br>- `SuperAdministrador`                                                                                                               |
| PD-02 | Facade    | Estructural    | La interfaz de usuario quedaría acoplada a muchos subsistemas y al orden de las operaciones de cada caso de uso | `LeoncitosManager`<br><br>Subsistemas con los que interactúa: <br>- `Cliente`<br>- `Usuario`<br>- `Factura`<br>- `Pago`<br>- `ConfiguracionGlobal`<br>- `LogActividad`<br>- `NotificacionInterna` |
| PD-03 | Singleton | Creacional     | Debe existir una única configuración global coherente para todo el sistema                                      | `ConfiguracionGlobal`                                                                                                                                                                             |

---

## 2. Documentación de cada aplicación

### PD-01 — Strategy: Permisos por Rol

**Contexto y trazabilidad:**
- Se ven afectadas las clases `Usuario`, interfaz `Rol` y jerarquía `Lector`, `Administrador`, `SuperAdministrador`.
- Se relaciona con los métodos de `Usuario` `puedeAccederDashboard()`, `puedeGestionarUsuarios()`, `puedeConfigurarSistema()`, `veTodosLosClientes()`, `puedeGestionarClientes()`, `puedeAprobarFacturas()`, `puedeConsultarHistorial()` y con `cambiarRol(nuevoRol: Rol)`.
- También afecta a `LeoncitosManager` en operaciones como `iniciarSesion()`, `asignarClientes()` o `listarUsuarios()`.

**Problema de diseño:**
- Hasta ahora, `Usuario` tenía un atributo `rol: RolUsuario` (un Enum), lo cual obligaba a resolver los permisos de cada usuario con condicionales `if/switch` en cada método.
- Esto entraba en conflicto con el ***Principio Open/Closed***, obligando a modificar el código de las clases si queremos extender/modificar el sistema de roles y permisos.
- El profesor nos advirtió que es poco seguro y propenso a errores (es fácil olvidar un caso en un if y dejar un agujero de seguridad).

**Intención y justificación:**
- Queremos encapsular cada conjunto de reglas de permisos en una clase concreta que implementa `Rol` a la que `Usuario` pregunta por sus permisos para una determinada acción en su rol actual.
- Así se favorece el ***Principio Open/Closed***: añadir un nuevo rol no modifica `Usuario`, solo añade una nueva implementación de `Rol`.

**Participantes:**

| Rol del patrón   | Clase/interfaz concreta                         | Responsabilidad                                                 |
| ---------------- | ----------------------------------------------- | --------------------------------------------------------------- |
| Context          | `Usuario`                                       | Mantiene el rol actual y delega en él las consultas de permisos |
| Strategy         | `Rol`                                           | Declara las operaciones de autorización comunes                 |
| ConcreteStrategy | `Lector`, `Administrador`, `SuperAdministrador` | Implementan las reglas concretas de permisos de cada rol        |
| Client           | `LeoncitosManager` / interfaz de usuario        | Invoca operaciones de `Usuario` sin conocer el rol concreto     |

**Estructura:**

```puml
Usuario "*" --> "1" Rol : -rol
Rol <|.. Lector
Rol <|.. Administrador
Rol <|.. SuperAdministrador

class Usuario {
  + puedeAccederDashboard(): boolean
  + puedeGestionarUsuarios(): boolean
  + puedeConfigurarSistema(): boolean
  + puedeGestionarClientes(): boolean
  + puedeAprobarFacturas(): boolean
  + puedeConsultarHistorial(): boolean
  + cambiarRol(nuevoRol: Rol)
}

interface Rol {
  + puedeAccederDashboard(): boolean
  + puedeGestionarUsuarios(): boolean
  + puedeConfigurarSistema(): boolean
  + veTodosLosClientes(): boolean
  + puedeGestionarClientes(): boolean
  + puedeAprobarFacturas(): boolean
  + puedeConsultarHistorial(): boolean
}
```

**Comportamiento:** en el caso de `puedeGestionarUsuarios()`:
1. Con `iniciarSesion()`, la interfaz `LeoncitosManager` obtiene el `Usuario` autenticado.
2. Cuando la interfaz pregunta `usuario.puedeGestionarUsuarios()`, `Usuario` delega en `rol.puedeGestionarUsuarios()`.
3. La interfaz `Rol` consulta la ***Matriz de permisos*** para este método y devuelve su respuesta `true/false`.
4. Por ejemplo, si el rol es `Administrador`, devuelve `true`; si es `Lector`, devuelve `false`.

![CU-07](../../Entrega2-actualizada/diagramas/DIAGRAMAS_CORREGIDOS_(REVISAR)/secuencias/7.png)

[ * ] Si un `SuperAdministrador` cambia su rol mediante `cambiarRol()`, las siguientes consultas usan automáticamente la nueva estrategia sin modificar `Usuario`.

[ * ] ***Matriz de permisos por Rol***:

| Operación (: boolean)     | Lector | Administrador | SuperAdministrador |
| ------------------------- | ------ | ------------- | ------------------ |
| puedeAccederDashboard()   | F      | T             | T                  |
| puedeGestionarUsuarios()  | F      | T             | T                  |
| puedeConfigurarSistema()  | F      | F             | T                  |
| veTodosLosClientes()      | F      | T             | T                  |
| puedeGestionarClientes()  | F      | T             | T                  |
| puedeAprobarFacturas()    | F      | T             | T                  |
| puedeConsultarHistorial() | F      | T             | T                  |

**Consecuencias:** 
- ***Beneficios***: se eliminan condicionales por rol, se facilita añadir roles y se permite el cambio dinámico.
- ***Costes***: mayor cantidad de clases (una por cada tipo de usuario que se quiera tener) y una indirección adicional por delegación.
- ***Cambio futuro facilitado***: añadir un nuevo tipo de usuario, solo requeriría una nueva clase que implemente `Rol` (respeta el ***Principio Open/Closed***).

**Integración:** 
- El diagrama E/R se ha actualizado con la entidad `Rol` y la FK `nombre_rol` en `Usuario`, coherente con esta jerarquía.
- El atributo simple `rol` de `Usuario` se sustituye por la asociación a `Rol` y su jerarquía de implementaciones.


### PD-02 — Facade: LeoncitosManager como fachada

**Contexto y trazabilidad:**
- Clase de control `LeoncitosManager`.
- Tiene operaciones como `darAltaCliente()`, `importarClientesCSV()`, `modificarCliente()`, `darBajaCliente()`, `generarFacturas()`, `procesarPagosSimulados()`, `enviarNotificacionesCobro()`, `actualizarConfiguracionGlobal()` y `consultarHistorialModificaciones()`.
- Coordina entidades como `Cliente`, `Usuario`, `Factura`, `Pago`, `ConfiguracionGlobal`, `LogActividad` y `NotificacionInterna`.

**Problema de diseño:** si la interfaz de usuario invocara directamente a `Cliente`, `Factura`, `Pago`, `ConfiguracionGlobal`, `LogActividad` y `NotificacionInterna`, quedaría fuertemente acoplada a los subsistemas y tendría que conocer el orden exacto de creación, validación, registro y notificación en cada caso de uso.

**Intención y justificación:**
- Ofrecer una interfaz unificada y de alto nivel para los casos de uso del sistema.
- Centralizar la orquestación, ocultando la complejidad de los subsistemas.
- Reducir el acoplamiento entre la presentación y el dominio.
- Facilitar que los flujos se modifiquen en un único punto.

**Participantes:**

| Rol del patrón | Clase/interfaz concreta                                                                               | Responsabilidad                                             |
| -------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| Facade         | `LeoncitosManager`                                                                                    | Expone operaciones de alto nivel y coordina los subsistemas |
| Subsistemas    | `Cliente`, `Usuario`, `Factura`, `Pago`, `ConfiguracionGlobal`, `LogActividad`, `NotificacionInterna` | Realizan la lógica específica de cada entidad               |
| Client         | Interfaz de usuario / controladores externos                                                          | Invoca los casos de uso a través de `LeoncitosManager`      |

**Estructura:**

``` puml
class LeoncitosManager <<control>> {
  + darAltaCliente()
  + importarClientesCSV()
  + modificarCliente()
  + darBajaCliente()
  + generarFacturas()
  + procesarPagosSimulados()
  + enviarNotificacionesCobro()
  + actualizarConfiguracionGlobal()
  + consultarHistorialModificaciones()
}

LeoncitosManager "1" *-- "*" Cliente
LeoncitosManager "1" *-- "*" Usuario
LeoncitosManager "1" *-- "1" ConfiguracionGlobal
```

[ * ] Podemos observar en el `diagrama_clases.puml` cómo `LeoncitosManager` utiliza `Factura`, `Pago`, `LogActividad` y `NotificacionInterna` en la ejecución de sus operaciones.

**Comportamiento:** en el caso de `darAltaCliente()`:
1. Para este caso de uso, la interfaz `LeoncitosManager` invoca únicamente ese método.
2. Internamente, `LeoncitosManager` valida los datos.
3. Crea el `Cliente`.
4. Registra la acción en `LogActividad`.
5. Genera una `NotificacionInterna` si corresponde.

![CU-08](../../Entrega2-actualizada/diagramas/DIAGRAMAS_CORREGIDOS_(REVISAR)/secuencias/8.png)

[ * ] Observar que el cliente externo no necesita conocer ninguna de las clases con las que se interactúa ni el orden de las operaciones.

**Consecuencias:**
- ***Beneficios***: se simplifica el uso del sistema y se centraliza la orquestación (ejecución ordenada de operaciones para un caso de uso).
- ***Costes***: riesgo de que `LeoncitosManager` crezca demasiado y se convierta en una "clase dios".
- ***Cambio futuro facilitado***: añadir una nueva importación CSV o un nuevo flujo de cobro se implementaría como un nuevo método de la fachada, reutilizando los subsistemas existentes.

**Integración:**
- No requiere cambios adicionales en el resto de diagramas E/R.
- Se documenta explícitamente el papel de `LeoncitosManager` como fachada/control de casos de uso en la Entrega 2.


### PD-03 — Singleton: configuración global única

**Contexto y trazabilidad:** clase `ConfiguracionGlobal`, con atributos `plazoPagoDiasDefecto`, `diasAvisoImpago`, `formatoSerieFactura`, `retencionDatosAnios` e `idiomaPrincipal`. En el E/R aparece la restricción de entidad singleton: una única fila con `id_configuracion = 1`. En el diagrama de clases, `LeoncitosManager` mantiene una composición `1..1` con `ConfiguracionGlobal`.

**Problema de diseño:** si existieran varias instancias de `ConfiguracionGlobal`, podrían aplicarse plazos de pago, idiomas o retenciones distintas según el punto del sistema. Esto produciría inconsistencias difíciles de detectar en facturación, avisos de impago y generación de documentos.

**Intención y justificación:** garantizar que todo el sistema utilice una única configuración global coherente. El patrón Singleton centraliza el acceso a esa configuración y evita duplicados. En el modelo actual la unicidad se expresa mediante la restricción de datos y la composición 1..1; para una implementación completa del patrón convendría añadir un acceso controlado tipo `getInstance()`, aunque el diagrama de clases actual no lo muestra explícitamente.

**Participantes:**

|Rol del patrón|Clase/interfaz concreta|Responsabilidad|
|---|---|---|
|Singleton|`ConfiguracionGlobal`|Mantener la única instancia de configuración y exponer sus operaciones|
|Client|`LeoncitosManager`|Solicitar y aplicar la configuración global|

**Estructura:**

``` puml

class ConfiguracionGlobal {
  - plazoPagoDiasDefecto: int = 5
  - diasAvisoImpago: int[*]
  - formatoSerieFactura: String
  - retencionDatosAnios: int = 5
  - idiomaPrincipal: Idioma
  + cambiarIdioma()
  + aplicarCambios()
  + aplicarPlazosNuevos()
  + restaurarValoresPredeterminados()
}
LeoncitosManager "1" *-- "1" ConfiguracionGlobal

```

[ * ] Restricción asociada del E/R: `ConfiguracionGlobal` es singleton de datos, indicado con `id_configuracion = 1` en el comentario.

**Comportamiento:** en el caso de modificar el plazo de pago por defecto del sistema:
1. Con la llamada a `LeoncitosManager.actualizarConfiguracionGlobal()` se cambia el valor de `plazoPagoDiasDefecto: int`.
2. Todos los casos de uso posteriores consultan la misma `ConfiguracionGlobal`.
3. Del mismo modo, métodos como `generarFacturas()` y `enviarNotificacionesCobro()` usan el mismo idioma y los mismos días de aviso.

![CU-10](../../Entrega2-actualizada/diagramas/DIAGRAMAS_CORREGIDOS_(REVISAR)/secuencias/10.png)

**Consecuencias:**
- ***Beneficios***: se garantiza consistencia global y un punto único de cambio.
- ***Costes***: introducir estado global, lo que puede dificultar pruebas unitarias si no se prevé una forma de sustituirlo.
- ***Cambio futuro facilitado***: modificar el idioma principal o los días de aviso se aplica en una sola instancia.

**Integración:**
- Documentación del patrón coherente con la restricción Singleton ya descrita en el E/R.
- En la Entrega 2, se explicita que `ConfiguracionGlobal` no es una entidad más, sino la configuración única del sistema.

---

## 3. Evolución del diseño

| Artefacto anterior                | Cambio                                                                                                                                   | Motivo / patrón                                      | Versión o enlace actualizado                                        |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- | ------------------------------------------------------------------- |
| `diagrama_clases.puml` (Entrega2) | El atributo `rol` de `Usuario` se sustituye por la interfaz `Rol` y las implementaciones `Lector`, `Administrador`, `SuperAdministrador` | PD-01 Strategy                                       | `diagrama_clases.puml` (Entrega2-actualizada)                       |
| `modelo_datos.puml` (Entrega2)    | Se normaliza el rol mediante la entidad `Rol` y `Usuario.nombre_rol` como FK                                                             | PD-01 Strategy, coherencia con el diagrama de clases | `modelo_datos.puml` (Entrega2-actualizada)                          |
| `LeoncitosManager`                | Simplemente se documenta ahora como interfaz que aplica el patrón Facade para los casos de uso del sistema                               | PD-02 Facade                                         | `diagrama_clases.puml` (Entrega2)                                   |
| `ConfiguracionGlobal`             | Se refuerza su carácter único mediante composición 1..1 y restricción singleton del E/R                                                  | PD-03 Singleton                                      | `diagrama_clases.puml` y `modelo_datos.puml` (Entrega2-actualizada) |
