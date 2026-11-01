# Sprint 1: 5 al 9 de octubre
**Equipo:** Los Linuxeros

---

## 1. Sprint Planning
* **Sesión y Fecha:** Sesión [X] ([Fecha]) | **Timebox:** Máx. 2 horas
* **¿Por qué es valioso este sprint? (Sprint Goal):**
  > *[Una oración que explique qué nueva capacidad tendrá el usuario sobre la ruta del esqueleto caminante]*
* **¿Qué se puede hacer? (Seleccionado por los Developers según el "Clima de Ayer"):**
  * **Capacidad asumida:** [X] historias / [X] puntos.
  * `HU-X`: [Título] — *Responsable: [Nombre] | Revisor DoD: [Nombre]*
    * **Criterios de aceptación:**
      1. *Dado* [contexto], *cuando* [acción], *entonces* [resultado verificable].
      2. *Dado* [contexto], *cuando* [acción], *entonces* [resultado verificable].
      3. *Dado* [contexto], *cuando* [acción], *entonces* [resultado verificable].
* **¿Cómo se hará el trabajo?:** Tareas descompuestas a $\le$ 1 día en el [Tablero Kanban](Enlace).

---

## 2. Bitácora de Daily Scrum (Sincronización de 15 min)
| Día | ¿En ruta al Sprint Goal? | Coordinación para las próximas 24h | Impedimentos detectados |
| :--- | :---: | :--- | :--- |
| **Lunes** | Sí | [Acuerdo del equipo] | Ninguno |
| **Martes** | Sí | [Acuerdo del equipo] | [Si hubo bloqueo] |
| **Miércoles** | Riesgo | [Ajuste del plan tras check-in de medio sprint] | [Si hubo bloqueo] |
| **Jueves** | Sí | [Cierre de pruebas cruzadas y PRs] | Ninguno |

---

## 3. Estrategia de Pruebas y Defectos del Sprint
## I. Flujos críticos

1. **Flujo A:** El cambio de estado de un pedido a "entregado" o "fallido" desde la app móvil hacia Firebase. (Si el despachador no ve esto reflejado, la logística colapsa).
2. **Flujo B:** El filtrado del itinerario por el ID del motorista en la pantalla principal de la app. (Si un motorista ve los paquetes de otro, habrá entregas cruzadas o perdidas).
3. **Flujo C:** La sincronización de los estados actualizados con la base de datos (próximamente Firebase) para que el despachador vea el progreso.

## II. Niveles de prueba para cada flujo

1. **Flujo A (Cambio de estado App -> Firebase):** Prueba de Integración. Verificar mediante código que al disparar el evento "fallido", Firebase realmente recibe y actualiza el nodo correspondiente.
2. **Flujo B (Filtro por ID de motorista):** Prueba Unitaria. Como es solo lógica de listas, se puede escribir una prueba rápida que verifique: "dada una lista de 10 paquetes mezclados, la función devuelve solo los 3 del ID 'Motorista_01'".
3. **Flujo C (Sincronización Firebase):** Prueba de Integración. Esta verificará que el servicio de la aplicación y la base de datos hablen bien entre sí.

## III. Pruebas manuales

- **Qué se prueba a mano:** El diseño adaptable (responsive) en simuladores de celular, el comportamiento visual de la interfaz (como la barra de progreso) y los filtros de búsqueda.
- **Quién lo hace:** El que hizo el código. Nunca el autor del código.

## IV. Defectos encontrados en el Sprint 1

### Defecto 1: Dependencia de un entorno local

**Descripción:** Se utilizó un script local de Python (`pedidos.py`) como parche temporal para manejar la lógica y los datos de prueba. Esto provocó que el sistema dependiera de una ejecución en una única computadora, rompiendo el requerimiento de tener una web desplegada en la nube.

**Prueba/Práctica que lo impide:** Aplicar estrictamente el Criterio 3 del DoD (Criterios de integración y despliegue). La prueba que evita esto es una prueba de integración que verifique que la interfaz está leyendo y guardando los estados interactuando directamente con Firebase, no con archivos locales.

### Defecto 2: Código inaccesible

**Descripción:** Se integró código (incluyendo fragmentos generados por IA) cuya lógica solo comprende la persona que lo hizo, volviéndolo inaccesible para el resto y trabando al equipo porque requiere explicaciones adicionales para poder continuarlo.
---

## 4. Evidencia Técnica (Revisión por Pares, Tablero y CI/CD)
| Historia / Tarea | Pull Request (Code Review por un par) | Pipeline CI/CD (`build` + `deploy`) | Verificación Manual Cruzada | Estado Final |
| :--- | :--- | :---: | :--- | :---: |
| `HU-X` | [PR #00](Enlace) aprobado por @[Usuario] | 🟢 Verde | Probado por @[Usuario] | Listo (Cumple DoD) |

* **Captura del Tablero al cierre del Sprint:** *(Insertar imagen)*
* **Captura del Pipeline de GitHub Actions en verde:** *(Insertar imagen)*

---

## 5. Sprint Review
* **Sesión y Fecha:** Sesión [Y] (Viernes [Fecha]) | **Timebox:** Máx. 1 hora
* **URL inspeccionada en vivo:** [Enlace a Firebase Hosting]
* **Historias Terminadas (100% DoD):** `HU-X`, `HU-Y`.
* **Historias NO Terminadas (Vuelven al Product Backlog):** Ninguna / `HU-Z`.
* **Feedback de interesados y ajustes al Product Backlog:**
  * *[Qué se observó al usar la aplicación en vivo y cómo se reordenó el backlog para el próximo sprint]*

---

## 6. Sprint Retrospective
* **Sesión y Fecha:** Sesión [Y] (Viernes [Fecha]) | **Timebox:** Máx. 45 minutos
* **Diagnóstico rápido:**
  1. *Tiempo desde la idea hasta el usuario:* [Ej. 4 días].
  2. *¿Qué cambió en nuestro proceso tras la retrospectiva anterior?:* [Ej. Se aplicó la mejora acordada en el sprint pasado].
  3. *¿Pudimos decir que algo no estaría listo sin consecuencias?:* [Sí, transparencia en el check-in].
* **Inspección del Sprint:**
  * **Qué mantener:** [Práctica que funcionó].
  * **Qué mejorar:** [Problema detectado en proceso, personas o herramientas].
* **Compromiso de Mejora (Adaptación para el Sprint [N+1]):**
  > **[Escribir la acción concreta y verificable que entra en vigor el lunes siguiente + actualización de la DoD]**