# Ministerio de Trámites Absurdos — Documentación del Proyecto

## Descripción General y Arquitectura
El sistema **Ministerio de Trámites Absurdos** está desarrollado en ANSI C para registrar ciudadanos, gestionar solicitudes absurdas, calcular una puntuación de dictamen, clasificar trámites (*Aprobado*, *Rechazado* o *En revisión*), mantener un historial de resoluciones, generar estadísticas y conservar los datos en el archivo binario `expedientes.dat`.

### Estructuras y Enumeraciones Principales
* `NivelRidiculez`: `RIDICULO_BAJO` (1), `RIDICULO_MEDIO` (2), `RIDICULO_ALTO` (3), `RIDICULO_EXTREMO` (4).
* `EstadoTramite`: `PENDIENTE` (0), `APROBADO` (1), `RECHAZADO` (2), `EN_REVISION` (3).
* `Ciudadano`: almacena `id`, `nombre`, `edad` y `activo`.
* `Solicitud`: vincula `id_ciudadano` con `Ciudadano` y guarda `id`, `descripcion`, `ridiculez`, `urgencia`, `costo`, `estado` y `puntuacion`.
* `Resolucion`: vincula `id_solicitud` con `Solicitud` y guarda `estado_final`, `puntuacion`, `motivo` y `timestamp`.

### Algoritmo Propio de Puntuación y Clasificación
1. **Puntuación (`calcular_puntuacion`)**:
   * Normaliza `ridiculez` (`/ 4.0f`), `urgencia` (`/ 10.0f`) y el factor de costo (`1.0f - min(costo / 1000.0f, 1.0f)`).
   * Combina los componentes con ponderaciones `40%` ridiculez, `35%` urgencia y `25%` factor económico.
2. **Clasificación (`clasificar_solicitud`)**:
   * `puntuacion >= 75.0f` → `APROBADO`
   * `45.0f <= puntuacion < 75.0f` → `EN_REVISION`
   * `puntuacion < 45.0f` → `RECHAZADO`
   * Regla adicional: si `costo > 5000.0f` y quedó como `APROBADO`, pasa a `EN_REVISION`.

---

## Documentación de Evidencias — Sprint Review

### Sprint 1 — Modelado de Datos, E/S Segura y Gestión de Ciudadanos
* Definición de `NivelRidiculez`, `EstadoTramite`, `Ciudadano`, `Solicitud` y `Resolucion`.
* Implementación de `limpiar_buffer`, `leer_entero` y `leer_flotante` para validar rangos y evitar basura en el búfer de entrada.
* Implementación de `registrar_ciudadano`, `buscar_ciudadano_por_id` y `listar_ciudadanos` con crecimiento dinámico mediante `realloc`.
* **Evidencia:** Compilación limpia y pruebas de registro de ciudadanos y rechazo de entradas inválidas.

### Sprint 2 — Solicitudes Absurdas, Algoritmo Propio y Clasificación
* Implementación de `crear_solicitud` y `buscar_solicitud_por_id` relacionando cada solicitud con un `id_ciudadano` válido.
* Implementación de `calcular_puntuacion` y `clasificar_solicitud`.
* **Evidencia:** Pruebas de cálculo de puntaje y clasificación en escenarios de baja/alta ridiculez, urgencia y costos bajos o mayores a `5000.0f`.

### Sprint 3 — Historial, Estadísticas, Persistencia y Liberación de Memoria
* Implementación de `resolver_solicitudes` y `agregar_resolucion` con registro de `motivo` y `timestamp`.
* Implementación de `mostrar_estadisticas` con totales, porcentajes por estado y valores máximo, mínimo y promedio de puntuación.
* Implementación de `guardar_todo`, `cargar_todo` (`expedientes.dat`) y `liberar_memoria`, integradas en `main.c` con guardado automático al salir.
* **Evidencia:** Pruebas de persistencia entre ejecuciones, validación de rangos en lectura de archivo y liberación de memoria al cerrar.

---

## Plantillas PSP

### Resumen del Proyecto
| Campo | Estimado | Real |
| :--- | :--- | :--- |
| Proyecto | Ministerio de Trámites Absurdos (C) | |
| Lenguaje y archivos | C (`ministerio.h`, `ministerio.c`, `main.c` / código fuente) | |
| Tamaño (LDC) | ~290 LDC | ___ LDC |
| Tiempo total | ___ min | ___ min |
| Defectos inyectados / removidos | ___ / ___ | ___ / ___ |

### Registro de Tiempos por Fase
| Fase PSP | Actividades | Tiempo est. (min) | Tiempo real (min) |
| :--- | :--- | :--- | :--- |
| Planeación | Revisión de requisitos, diseño de estructuras y funciones | | |
| Diseño | Definición de `struct`/`enum`, fórmula de puntuación y formato binario | | |
| Codificación | Implementación del menú, lógica de negocio, memoria y archivos | | |
| Pruebas | Pruebas de consistencia, entradas inválidas y persistencia | | |
| Postmortem | Revisión de métricas, retrospectiva y documentación en wiki | | |

### Registro de Defectos
| ID | Fase inyección | Fase remoción | Tipo | Descripción y solución |
| :--- | :--- | :--- | :--- | :--- |
| D-01 | Codificación | Pruebas | Entrada / E/S | Entradas no numéricas o saltos de línea pendientes; resuelto con `limpiar_buffer` y validación de rangos en `leer_entero` y `leer_flotante`. |
| D-02 | Codificación | Pruebas | Memoria dinámica | Verificación de retorno nulo en `realloc`/`malloc` y liberación centralizada en `liberar_memoria`. |
| D-03 | Codificación | Pruebas | Persistencia | Validación de conteos al leer `expedientes.dat` y liberación de memoria temporal ante fallos de lectura. |
| D-04 | Diseño | Pruebas | Lógica de negocio | Ajuste de umbrales (`75.0f` y `45.0f`) y regla de `costo > 5000.0f` en `clasificar_solicitud`. |

---

## Diagramas de Flujo (Uno por Método Programado — Elaborados a Mano)
> *Nota:* Elaborar a mano un diagrama por cada método/función del programa y adjuntar su imagen o fotografía en esta sección según los lineamientos del curso.

### Funciones de Menú y Control Principal
* `menu()`: imprime las opciones del 1 al 7 del menú principal.
* `main()`: inicializa arreglos dinámicos, carga datos con `cargar_todo`, ejecuta el ciclo principal con `switch` (opciones 1 a 7), guarda al salir y llama a `liberar_memoria`.

### Funciones de Entrada y Validación
* `limpiar_buffer()`: consume caracteres hasta `'\n'` o `EOF`.
* `leer_entero()` / `leer_flotante()`: solicita un valor en ciclo hasta que cumple el rango `[min, max]` y limpia el búfer.

### Funciones de Ciudadanos
* `registrar_ciudadano()`: redimensiona el arreglo con `realloc` si es necesario, asigna `id` y `activo = 1`, lee `nombre` y `edad`, e incrementa el contador.
* `buscar_ciudadano_por_id()`: busca un ciudadano activo con el `id` indicado y retorna su índice o `-1`.
* `listar_ciudadanos()`: recorre el arreglo e imprime los ciudadanos activos.

### Funciones de Solicitudes, Algoritmo y Estadísticas
* `calcular_puntuacion()`: calcula la puntuación ponderada de ridiculez, urgencia y costo.
* `clasificar_solicitud()`: asigna la puntuación y el `EstadoTramite` correspondiente aplicando la regla de costo.
* `crear_solicitud()`: redimensiona el arreglo de solicitudes con `realloc` si hace falta, captura datos del trámite, clasifica y agrega la solicitud.
* `buscar_solicitud_por_id()`: busca una solicitud por `id` y retorna su índice o `-1`.
* `agregar_resolucion()`: redimensiona el historial con `realloc` si hace falta y registra resolución, motivo y `timestamp`.
* `resolver_solicitudes()`: clasifica cada solicitud y la agrega al historial de resoluciones.
* `mostrar_estadisticas()`: calcula y muestra cantidades, porcentajes y puntajes promedio, máximo y mínimo.

### Funciones de Persistencia y Memoria
* `guardar_todo()`: escribe cabeceras y arreglos en `expedientes.dat` en modo binario (`"wb"`).
* `cargar_todo()`: lee y valida cabeceras y arreglos desde `expedientes.dat` en modo binario (`"rb"`).
* `liberar_memoria()`: libera los tres arreglos dinámicos con `free`.

---

## Tablero Kanban
| Por hacer | En progreso | Hecho |
| :--- | :--- | :--- |
| Dibujar los diagramas de flujo a mano por método<br>Completar tiempos reales y LDC en PSP<br>Preparar resumen ejecutivo impreso | Revisión final de pruebas de consistencia y casos límite | Estructuras y enumeraciones del ministerio<br>Lectura y validación segura de entradas<br>Gestión dinámica de ciudadanos y solicitudes<br>Algoritmo de puntuación y clasificación<br>Historial de resoluciones y estadísticas<br>Persistencia en `expedientes.dat` y `liberar_memoria` |

---

## Tabla de Seguimiento y Retrospectiva

### Tabla de Seguimiento
| Elemento | Estado | Avance | Notas |
| :--- | :--- | :---: | :--- |
| Código fuente en C | Completado | 100% | Incluye estructuras, punteros, memoria dinámica y archivos |
| Evidencias Sprint Review | Listo | 90% | Ajustar fechas/detalles finales del sprint |
| Plantillas PSP | Listo | 85% | Completar métricas reales de tiempo y LDC |
| Diagramas de flujo a mano | Pendiente | 20% | Dibujar a mano uno por método |
| Kanban, seguimiento y retrospectiva | Listo | 95% | Revisar al cierre |
| Resumen ejecutivo y enlace GitHub | Pendiente | 50% | Imprimir conclusión individual y enviar por correo |

### Retrospectiva
* **Qué salió bien:** La modularidad de las funciones, el uso de arreglos dinámicos con `realloc` y la validación de entradas permitieron probar el flujo de registro, clasificación, estadísticas y guardado sin interrupciones.
* **Qué mejorar:** Llevar un registro más detallado de minutos y defectos durante cada sesión de programación en lugar de consolidarlos al final, y reforzar pruebas con casos límite (como archivos vacíos o ciudadanos inactivos).
* **Próximos pasos:** Completar los diagramas de flujo a mano, llenar los valores reales en las plantillas PSP, subir el repositorio y enviar el enlace junto con el resumen ejecutivo impreso.

---

## Resumen Ejecutivo (Conclusión Individual)
El proyecto **Ministerio de Trámites Absurdos** fue desarrollado en C como una aplicación de consola orientada a la gestión de ciudadanos, solicitudes absurdas, clasificación automática mediante un algoritmo de puntuación, registro histórico de resoluciones, generación de estadísticas y persistencia de datos en el archivo binario `expedientes.dat`. Durante su construcción se aplicaron estructuras relacionadas, apuntadores, memoria dinámica (`malloc`, `realloc` y `free`) con comprobación de errores y validación de entradas para mantener la consistencia de la información ante datos inválidos y entre distintas ejecuciones del programa.
