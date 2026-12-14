# Informe Scrum · Entrega 3

**Equipo:** Leoncitos

---

## Identificación del equipo

| NOMBRE Y APELLIDO | ROL |
| :--- | :--- |
| Daniel Delgado | Scrum Máster |
| Wail Amchi El Haskouri | Product Owner |
| José Javier Jiménez | Miembro del equipo |
| Daniel López | Miembro del equipo |
| Jesús García | Miembro del equipo |
| Fernando Montero | Miembro del equipo |
| Luis San Juan | Miembro del equipo |

---

## Reuniones del periodo

| Fecha | Inicio | Duración | Participantes | Temas y acuerdos |
| :--- | :--- | :--- | :--- | :--- |
| 10/12/2026 | 8:45 | 1 hora y 45 minutos | - Luis<br>- Daniel D.<br>- Jesús | Visualización del contenido a realizar en esta Entrega 3, organización de las actividades según el tiempo y la disponibilidad limitada de los miembros, y corrección de la Entrega 2. |
| 11/12/2026 | 13:00 | 20 minutos | - Luis<br>- Daniel D.<br>- Jesús<br>- José Javier<br>- Daniel L.<br>- Wail | Una vez iniciada y casi terminada la corrección de la Entrega 2, se organizaron las tareas específicas de cada miembro para esta Entrega 3. |

---

## Estado del product backlog y Sprint backlog

**Tablero:** https://trello.com/b/I2x1Sr53/entrega3-leoncitos-sprint-planning

#### Estado del tablero en el Sprint Planning

| Estado | Tareas |
| :--- | :--- |
| Tareas pendientes de la Entrega | - Actualizar el informe Scrum de la Entrega 3.<br>- Cerrar la corrección de la Entrega 2.<br>- Completar el diseño de interfaz.<br>- Completar los patrones de diseño.<br>- Elaborar el manual de usuario. |
| Tareas omitidas del Sprint actual | - Tareas sujetas a ajuste o posposición según disponibilidad del Sprint (revisión de alcance de *Patrones de diseño* y *Manual de usuario*). |
| En progreso | - Informe Scrum según se van completando reuniones.<br>- Diseño de interfaz. |
| En revisión | - Actualización de los 10 diagramas de secuencia en PlantUML (`CU-01` a `CU-10`).<br>- Repaso general del informe de feedback. |
| Completado | - Planificación del Scrum.<br>- Implementación de las sugerencias de la presentación de pósters. |

#### Estado del tablero en la Sprint Retrospective

| Qué hacer | Qué hemos hecho |
| :--- | :--- |
| **Mantener** | - La alta tasa de tareas completadas durante las sesiones.<br>- El trabajo individual y su posterior puesta en común para aportar nuevas ideas y puntos de vista.<br>- La coordinación en reuniones breves y enfocadas para repartir tareas y resolver bloqueos rápido. |
| **Mejorar** | - La revisión cruzada entre compañeros antes de dar una tarea por cerrada para asegurar coherencia entre documentos.<br>- Validar desde el principio la renderización visual y la codificación de los archivos `.puml` para evitar caracteres corruptos o errores de sintaxis.<br>- Asegurar el encapsulado de bifurcaciones y pasos opcionales en bloques `alt`/`else`/`end` y `opt`/`end` desde el primer borrador.<br>- Mantener al día el estado del tablero y de los informes conforme avanza el Sprint para no acumular correcciones ni dejar tareas pendientes. |
| **Cambiar** | - Dejar de apoyarse en herramientas o exportaciones que no soportan diagramas de secuencia sin comprobar antes su alcance y su salida real.<br>- Evitar arrastrar correcciones de entregas anteriores al inicio del Sprint, ya que condiciona el avance de las tareas nuevas. |

---

## Información de tareas

| Tarea | Responsable | Milestone | Prioridad | Etiqueta | Descripción / estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Corrección del informe Scrum de la Entrega 2 | Luis y Daniel D. | Entrega 2 actualizada | Alta | informe | Corregir datos faltantes en el informe Scrum y revisar anotaciones del profesorado. |
| Actualización del diagrama de clases | Wail | Entrega 2 actualizada | Alta | diagramas | Corrección de apartados del diagrama de clases y alineación de roles, métodos y relaciones. |
| Actualizar los 10 diagramas de secuencia | Luis | Entrega 2 actualizada | Alta | diagramas | Dar consistencia a los diagramas de secuencia (`CU-01` a `CU-10`) con el diagrama de clases actualizado y encapsular bloques `alt`/`opt`. |
| Realizar patrones de diseño | Daniel L. y Wail | Entrega 3 | Media | patrones | Completar y terminar el archivo `.md` de los patrones de diseño. |
| Realización del diseño de la interfaz | Jesús | Entrega 3 | Media | interfaz | Completar y terminar el archivo `.md` del diseño de interfaz. |
| Realización del informe Scrum | Luis | Entrega 3 | Media | informe | Tener al día el informe Scrum con novedades, reuniones e inconvenientes. |
| Realización del manual de usuario | Daniel D. | Entrega 3 | Media | manual | Completar y terminar el manual de usuario. |
| Implementación de la interfaz | José Javier y Jesús | Entrega 3 | Baja | implementación | Con el tiempo disponible, José Javier y Jesús se encargan de la implementación voluntaria de la interfaz. |

---

## Problemas y riesgos

| Sprint | Problema / riesgo | Impacto | Medida aplicada | Estado |
| :--- | :--- | :--- | :--- | :--- |
| Sprint 1 | Corrección de errores en la entrega anterior. | Retraso en tareas de la Entrega 3. | Organización y ejecución rápida de las correcciones para dar continuidad a la Entrega 3. | Terminado |
| Sprint 1 | Actualización del diagrama de clases. | Modificación o ajuste en los demás diagramas. | Actualización y revisión coordinada de los diagramas afectados para mantener consistencia. | Terminado |
| Sprint 2 | Organización de las tareas para la Entrega 3. | Falta de alineación en el equipo. | Llamada grupal de 20 minutos para repartir tareas y dejar claro el rol de cada miembro. | Terminado |

---

## Revisión y retrospectiva

- **Logros:**
  - Evolución y refinamiento del diagrama de clases (incorporando la interfaz `Rol` con `Lector`, `Administrador` y `SuperAdministrador`, métodos específicos en las entidades y nuevas restricciones/relaciones).
  - Generación y estructuración completa de los diagramas de secuencia de `CU-01` a `CU-10` en formato PlantUML (`.puml`), alineados con el modelo de clases y las especificaciones de casos de uso.
  - Corrección de los flujos condicionales y opcionales en los `.puml` (`alt`/`else`/`end` y `opt`/`end`) a partir de las observaciones del profesor.

- **Aspectos positivos:**
  - Reparto y división eficiente de tareas.
  - Capacidad de reacción rápida para reestructurar los archivos `.puml` y corregir las ramas que iban seguidas sin encapsular en bloques `alt`/`opt`.
  - Esfuerzo por mantener la trazabilidad entre el diagrama de clases actualizado, las especificaciones de casos de uso (`CU-01`–`CU-10`) y los diagramas de secuencia.
  - Coordinación del equipo para unificar criterios y revisar los cambios antes de la entrega.

- **Mejoras:**
  - Evitar depender de conversores o plugins que no soportan diagramas de secuencia o que requieren ajustes manuales, validando desde el principio la renderización de cada `.puml` (y su codificación UTF-8 para tildes y caracteres especiales).
  - Revisar con mayor antelación la consistencia exacta de nombres de métodos y parámetros entre clases y secuencias.
  - Encapsular siempre desde el inicio las bifurcaciones (`True`/`False`, éxito/error) y pasos opcionales dentro de `alt`/`else`/`end` y `opt`/`end` al redactar o exportar los `.puml`.

- **Acciones siguientes:**
  - Verificar la renderización visual de los 10 archivos `.puml` (`CU-01.puml` a `CU-10.puml`) y comprobar que no haya caracteres corruptos ni errores de sintaxis.
  - Contrastar los `.puml` corregidos y el diagrama de clases actualizado con el feedback del profesor y las validaciones/objeciones del cliente.
  - Preparar la versión final integrada en el repositorio para la entrega correspondiente.
