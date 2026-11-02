# Sprint 2: 12 al 16 de octubre
**Equipo:** Los Linuxeros

---

## 1. Sprint Planning
* **Sesión y Fecha:** Sesión 1 (Domingo 4 de octubre) | **Timebox:** Máx. 2 horas
* **¿Por qué es valioso este sprint? (Sprint Goal):**
  > *El motorista podrá ver en el celulcar la lsita de entregas pendientes filtrada por su ID y marcar cada envío como "entregado" o "fallido", con el cambio reflejado en Firebase.*
* **¿Qué se puede hacer? (Seleccionado por los Developers según el "Clima de Ayer"):**
  * **Capacidad asumida:** 3 historias / 3 puntos.
  * `HU-3`: Visualización de itinerario —  | Revisor DoD: Cristian González*
    * **Criterios de aceptación:**
      1. Dado que la app móvil está conectada a Firebase, cuando el motorista carga la pantalla principal, entonces visualiza una lista plana de entregas pendientes.
      2. Dado que hay varios motoristas simulados, cuando el usuario entra, entonces la lista filtra y muestra solo los paquetes asignados a su ID.
      3. Dado que se pierde la conexión a internet, cuando el motorista abre la app, entonces el sistema carga la última lista guardada en caché.
  * `HU-4`: Reporte de anomalías —  | Revisor DoD: Joel Elías*
    * **Criterios de aceptación:**
      1. Dado un paquete en estado pendiente, cuando el motorista presiona “fallido”, entonces el estado se actualiza en Firebase.
      2. Dado un reporte exitoso, cuando la base de datos confirma el cambio, entonces la app notifica al usuario del éxito de la acción.
      3. Dado que el botón fue presionado, cuando la pantalla se recarga, entonces el pedido desaparece visualmente de la lista de pendientes.
  * `HU-5`: Confirmación de entrega —  | Revisor DoD: Andrea Torres*
    * **Criterios de aceptación:**
      1. Dado una entrega exitosa, cuando el motorista presiona “entregado”, entonces el estado cambia a “entregado” en la base central.
      2. Dado que el estado se actualiza, cuando el motorista vuelve a la vista principal, entonces el envío ya no es visible en su itinerario.
      3. Dado un fallo de red, cuando el motorista confirma la entrega, entonces la app encola el cambio para enviarlo a Firebase al recuperar señal.
* **¿Cómo se hará el trabajo?:** Tareas descompuestas a $\le$ 1 día en el [Tablero Kanban](https://canva.link/vu11a91j04e2kfs).

---

## 2. Bitácora de Daily Scrum (Sincronización de 15 min)
| Día | ¿En ruta al Sprint Goal? | Coordinación para las próximas 24h | Impedimentos detectados |
| :--- | :---: | :--- | :--- |
| **Lunes** | Sí | [Acuerdo del equipo] | Ninguno |
| **Martes** | Sí | [Acuerdo del equipo] | [Si hubo bloqueo] |
| **Miércoles** | Riesgo | [Ajuste del plan tras check-in de medio sprint] | [Si hubo bloqueo] |
| **Jueves** | Sí | [Cierre de pruebas cruzadas y PRs] | Ninguno |

* **Fotos y evidencias:**
![Review](https://github.com/joeeliaas-dev/Sistema_Delivery_AlmacenesSIMAN/blob/main/img-daily/Agiles1.jpeg)
![alt](https://github.com/joeeliaas-dev/Sistema_Delivery_AlmacenesSIMAN/blob/main/img-daily/Agiles2.jpeg)
---

## 3. Sprint Review

- **Sesión y Fecha:** Sesión 1 (Viernes 16 de octubre) | **Timebox:** Máx. 1 hora
- **Historias Terminadas (100% DoD):** `HU-8`
- **Historias NO Terminadas (Vuelven al Product Backlog):** `HU-6` (parcial). La parte de leer la colección de pedidos y filtrar solo el día actual pasa al Sprint 3.
- **Feedback de interesados y ajustes al Product Backlog:**
  - *Al usar la app en vivo se probó el ciclo completo: el motorista presiona "Entregado", toma la foto, firma y comenta, y la evidencia queda ligada al pedido en Firebase. Al cancelar la foto el pedido ya no cambia de estado. Antes de cerrar se detectaron tres defectos, que se corrigieron: el bloqueo por permiso de cámara negado, el cambio de estado sin foto y los nombres de campo distintos entre app y web.*
  - *Ajuste al backlog: el Sprint 3 prioriza HU-2 (asignación manual) y HU-9 (algoritmo de agrupación). También se mueve a HU-6 la tarea de conectar la vista web a la colección de pedidos y filtrar por el día actual.*

---

## 4. Sprint Retrospective

- **Sesión y Fecha:** Sesión 1 (Viernes 16 de octubre) | **Timebox:** Máx. 45 minutos
- **Diagnóstico rápido:**
  - i. *Tiempo desde la idea hasta el usuario:* 5 días (del 12 al 16 de octubre).
  - ii. *¿Qué cambió en nuestro proceso tras la retrospectiva anterior?:* Se aplicó la mejora acordada. La base de datos se corrigió para usar Firebase en lugar del script local, y las pruebas las hizo un integrante distinto al autor del código.
  - iii. *¿Pudimos decir que algo no estaría listo sin consecuencias?:* Sí. Al probar el ciclo logístico completo se detectó que el pedido cambiaba a "entregado" sin foto. El equipo no lo dio por terminado hasta corregirlo.
- **Inspección del Sprint:**
  - **Qué mantener:** Las pruebas manuales hechas por alguien distinto al autor, y probar el ciclo logístico completo en el móvil, que fue lo que destapó el defecto más grave.
  - **Qué mejorar:**
    - *Proceso:* Los casos de permiso de cámara negado y de foto cancelada se probaron al final del sprint. Además, app y web usaban nombres distintos para el mismo campo (el de la URL de la foto) y las fotos no se veían.
    - *Herramientas:* Los nombres de los campos de la base de datos no estaban documentados en un solo lugar.
- **Compromiso de Mejora (Adaptación para el Sprint 3):**
  > *Desde el lunes 19 de octubre, los nombres de los campos de la base de datos quedan documentados en un solo lugar y deben ser iguales en la app y en la web. Además, ningún pedido cambia de estado hasta que Firebase confirme que su evidencia quedó guardada. Se verifica con las pruebas de integración de los flujos A y D, y se refleja en el DoD actualizado.*