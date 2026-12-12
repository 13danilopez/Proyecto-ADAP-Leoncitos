# Diseño de la interfaz gráfica
**Equipo:** [Leoncitos] · **Versión:** [versión]

## 1. Contexto de uso
[Actores, objetivos, dispositivos y entorno de uso; referenciar requisitos y casos de uso existentes.]

Actores: Lector, Administrador, SuperArministrador, Sistema de Mensajería y Entidad Bancaria.. [Casos_de_Uso (Entrega1)]
Objetivos: Minimizar y automatizar lo máximo posible la gestión administrativa para evitar errores de cálculo manuales mediante la generación de una plataforma ágil y sencilla que permita emitir facturas, gestionar pagos y generar cobros de manera automática e independiente a la APP original (BrainOS). [NFR-18, NFR-19]
Dispositivos: Ordenador, móvil, tablet
Entorno de uso: La aplicación está dirigida a un personal administrativo en un entorno laboral  sea en oficina o fuera de ella ya que se pidió la posibilidad de un uso multiplataforma para, en caso de estar viajando poder usar la APP de manera rápida, sencilla e intuitiva para checkeos o acciones rápidas [BR-02, BR-03, NFR-01, NFR-04]



## 2. Catálogo de pantallas
| ID | Pantalla | Actor | Caso(s) de uso | Objetivo | Boceto |
|---|---|---|---|---|---|
| UI-01 | Login | Lector, Administrador, SuperAdministrador | CU-01 | Permitir a un Usuario dado de alta por Turbine iniciar sesión con las credenciales proporcionadas y validarlas | [ruta] |
| UI-02      | Panel Principal (Dashboard)      | Todos                                          | CU-02, CU-06      | Tener una preview rápida de las acciones pendientes de realizar, estados de pago de las empresas, facturación, cuántas se encuentran en cada estado y cuáles son respectivamente                                                                                                               |        |
| UI-03           | Historial                                 | Todos                                          |       |                                                                                                                |        |
|            |                      |                                           |       |                                                                                                                |        |

## 3. Modelo de navegación
[Insertar diagrama exportado y enlace a fuente PlantUML. Identificar pantallas, acciones y condiciones de transición. Incluir retornos, cancelaciones y errores relevantes.]

## 4. Especificación de pantallas
Repetir para cada pantalla principal.
### UI-XX — [nombre]
- Actor(es): [actores autorizados]
- Requisitos y casos de uso: [identificadores]
- Acceso: [pantalla previa, acción y condición]
- Objetivo: [tarea del usuario]

**Boceto:** [insertar imagen, p. ej. `![Pantalla](../prototipos/UI-XX.png)`]

| Elemento de interfaz | Datos mostrados/introducidos | Acción o comportamiento | Validación / feedback |
|---|---|---|---|
| [control] | [datos] | [acción y destino] | [respuesta visible] |

| Situación | Respuesta de la interfaz | Destino o recuperación |
|---|---|---|
| Éxito | [...] | [...] |
| Error relevante | [...] | [...] |
| Cancelación, si procede | [...] | [...] |

## 5. Decisiones de usabilidad y accesibilidad
| Principio | Decisión concreta | Pantalla(s) |
|---|---|---|
| Consistencia y estándares | [...] | [...] |
| Visibilidad del estado y feedback | [...] | [...] |
| Prevención de errores | [...] | [...] |
| Eficiencia y simplicidad | [...] | [...] |
| Accesibilidad | [...] | [...] |

## 6. Coherencia con el diseño del sistema
| Caso de uso | Pantalla y acción | Componente / operación del diseño | Requisito |
|---|---|---|---|
| CU-XX | UI-XX / [acción] | [referencia a Entrega 2] | RF-XX |

### Contrato de interfaz de sistema (complementario, si resulta útil)
[No es un artefacto independiente exigido por §8.3. Repetir para operaciones relevantes si se documentan.]
- Operación / proveedor / consumidor: [...]
- Entradas (tipo, formato, origen): [...]
- Salidas (tipo, formato, destino): [...]
- Precondiciones y postcondiciones: [...]
- Errores y restricciones; protocolo si procede: [...]

## 7. Revisión del diseño
[Indicar problemas detectados y cambios realizados. Si se ha efectuado una evaluación heurística o con usuarios, describir método y resultados reales; no inventar pruebas.]
