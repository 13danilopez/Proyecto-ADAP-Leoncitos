# Patrones de diseño

**Equipo:** Leoncitos · **Versión:** [versión]

---

## 1. Resumen
| ID    | Patrón   | Categoría                               | Problema concreto | Elemento afectado |
| ----- | -------- | --------------------------------------- | ----------------- | ----------------- |
| PD-01 | [nombre] | [creacional/estructural/comportamiento] | [...]             | [...]             |
| ...   | ...      | ...                                     | ...               | ...               |

---

## 2. Documentación de cada aplicación

### PD-XX — [patrón y contexto] (plantilla para cada patrón)

**Contexto y trazabilidad:** 
> Indicar clases, componentes, requisitos/casos de uso relacionados, si procede.

**Problema de diseño:** 
> Explicar qué dificultad existe en este sistema y qué sucedería con una solución directa sin el patrón.

**Intención y justificación:** 
>Explicar por qué este patrón resuelve el problema, qué principio o propiedad de calidad favorece y por qué resulta preferible a una alternativa sencilla.

**Participantes:**

| Rol del patrón  | Clase/interfaz concreta | Responsabilidad |
| --------------- | ----------------------- | --------------- |
| [rol de teoría] | [nombre del modelo]     | [...]           |

**Estructura:** 
>Insertar fragmento del diagrama de clases actualizado; enlazar fuente .puml. Mostrar operaciones, relaciones y participantes relevantes.

**Comportamiento:** 
>Explicar colaboración mediante un escenario concreto; incluir diagrama de secuencia si ayuda a mostrar cómo funciona el patrón.

**Consecuencias:** 
>Beneficios y costes: acoplamiento, extensibilidad, complejidad, etc. Explicar un cambio futuro concreto que facilitaría.

**Integración:** 
>Enlaces a modelos globales actualizados y cambios respecto a Entrega 2.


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

**Comportamiento:** 
1. En `iniciarSesion()`, `LeoncitosManager` obtiene el `Usuario` autenticado.
2. Cuando la interfaz pregunta `usuario.puedeGestionarUsuarios()`, `Usuario` delega en `rol.puedeGestionarUsuarios()`.
3. Si el rol es `Administrador`, devuelve `true`; si es `Lector`, devuelve `false`.

[ * ] Si un `SuperAdministrador` cambia su rol mediante `cambiarRol()`, las siguientes consultas usan automáticamente la nueva estrategia sin modificar `Usuario`.

**Consecuencias:** 
- Se eliminan condicionales por rol, se facilita añadir roles y se permite el cambio dinámico.
- El coste es una mayor cantidad de clases y una indirección adicional por delegación.
- Un cambio futuro como añadir un nuevo tipo de usuario, solo requeriría una nueva clase que implemente `Rol` (respeta el ***Principio Open/Closed***).

**Integración:** 
- El diagrama E/R se ha actualizado con la entidad `Rol` y la FK `nombre_rol` en `Usuario`, coherente con esta jerarquía.
- El atributo simple `rol` de `Usuario` se sustituye por la asociación a `Rol` y su jerarquía de implementaciones.

---

## 3. Evolución del diseño

| Artefacto anterior                | Cambio                                                                                                                                   | Motivo / patrón                                      | Versión o enlace actualizado                  |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- | --------------------------------------------- |
| `diagrama_clases.puml` (Entrega2) | El atributo `rol` de `Usuario` se sustituye por la interfaz `Rol` y las implementaciones `Lector`, `Administrador`, `SuperAdministrador` | PD-01 Strategy                                       | `diagrama_clases.puml` (Entrega2-actualizada) |
| `modelo_datos.puml` (Entrega2)    | Se normaliza el rol mediante la entidad `Rol` y `Usuario.nombre_rol` como FK                                                             | PD-01 Strategy, coherencia con el diagrama de clases | `modelo_datos.puml` (Entrega2-actualizada)    |
| ...                               | ...                                                                                                                                      | ...                                                  | ...                                           |

---

## 4. Catálogo de referencia (eliminar del informe final)

- **Creacionales**: Singleton, Factory Method, Abstract Factory, Builder, Prototype.
- **Estructurales**: Adapter, Composite, Decorator, Facade, Proxy, Bridge.
- **Comportamiento**: Observer, Strategy, Command, State, Template Method, Mediator, Iterator.

> Seleccionar patrones por necesidad, no por cantidad. No se presupone que todos sean aplicables ni que sea obligatorio utilizar uno de cada categoría. El código ejecutable no es necesario para documentar un patrón.
