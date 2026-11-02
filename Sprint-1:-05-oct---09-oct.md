# Sprint 1: 5 al 9 de octubre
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

## 2. Bitácora de Daily Scrum – Sprint 1
* **Timebox:** 15 minutos diarios.
* **Propósito:** Inspeccionar el avance hacia el Sprint Goal y ajustar el plan de las próximas 24 horas (sin caer en reportes de estado ni resolver problemas técnicos dentro de los 15 minutos).

| Día y Fecha | ¿En ruta al Sprint Goal? | Ajustes al plan de las próximas 24 horas (Coordinación entre Developers) | Impedimentos detectados (Para resolver después del Daily) |
| :--- | :---: | :--- | :--- |
| **Día 1 (Lun 05/10)** | Sí | Tras la Sprint Planning, iniciamos la estructura de la pantalla principal de la app móvil (`app.js` y `styles.css`) y la lógica para filtrar el itinerario por ID del motorista (**Flujo B**). | Aún no está lista la conexión definitiva en la nube con Firebase; se usará temporalmente un script local de Python (`pedidos.py`) con datos de prueba para no frenar el diseño de la interfaz. |
| **Día 2 (Mar 06/10)** | En riesgo | Ajustamos el plan para programar los botones de cambio de estado a `"entregado"` y `"fallido"` (**Flujo A**) y escribir la prueba unitaria del filtro de lista (10 paquetes mezclados $\rightarrow$ devuelve 3 del `'Motorista 01'`). | **Defecto 2 detectado:** Se integraron fragmentos de código (incluyendo código generado por IA) cuya lógica solo entiende quien lo subió, trabando al resto del equipo al intentar conectar los componentes. |
| **Día 3 (Mié 07/10)** | En riesgo | Acordamos refactorizar las funciones confusas y aplicar estrictamente la revisión por pares (*Code Review*): ningún PR se aprueba si el código no es legible por sí solo. Iniciamos pruebas de sincronización hacia Firebase (**Flujo C**). | **Defecto 1 detectado:** Depender de `pedidos.py` hace que el sistema solo corra en una computadora local, poniendo en riesgo el criterio 3 de la DoD (tener la web desplegada y accesible en la nube). |
| **Día 4 (Jue 08/10)** | Sí | Reemplazamos el uso local por la lectura/escritura contra Firebase y ejecutamos las pruebas manuales cruzadas (un integrante distinto al autor verifica en simulador móvil el diseño *responsive*, la barra de progreso y los filtros de búsqueda). | Ninguno. Queda pendiente formalizar en la Retrospectiva de mañana el bloqueo definitivo a scripts locales y a PRs con código ilegible dentro de nuestra DoD. |

* **Fotos y evidencias:**
![Review](https://github.com/joeeliaas-dev/Sistema_Delivery_AlmacenesSIMAN/blob/main/img-daily/Agiles1.jpeg)
![alt](https://github.com/joeeliaas-dev/Sistema_Delivery_AlmacenesSIMAN/blob/main/img-daily/Agiles2.jpeg)
---

## 3. Sprint Review
* **Sesión y Fecha:** Sesión 1 (Viernes 9 de octubre) | **Timebox:** Máx. 1 hora
* **Historias Terminadas (100% DoD):** `HU-3`, `HU-4`, `HU-5`
* **Historias NO Terminadas (Vuelven al Product Backlog):** Ninguna.
* **Feedback de interesados y ajustes al Product Backlog:**
  * * 1. Al usar la app en vivo se comprobó que el motorista ve su lista filtrada por ID y que los botones “fallido” y “entregado” cambian el estado del pedido. Se observó que parte de la lógica y los datos de prueba dependían de un script local (pedidos.py) y no de Firebase.
    * 2. Ajuste al backlog: el Sprint 2 incluye corregir la base de datos puesta en Firebase, y se priorizan HU-6 (Monitoreo de la operación) y HU-8 (Evidencia fotográfica), que dependen de los botones de estado de HU-4/HU-5. *

---

## 4. Sprint Retrospective
* **Sesión y Fecha:** Sesión 1 (Viernes 9 de octubre) | **Timebox:** Máx. 45 minutos
* **Diagnóstico rápido:**
  1. *Tiempo desde la idea hasta el usuario:* 5 días (del 5 al 9 de octubre).
  2. *¿Qué cambió en nuestro proceso tras la retrospectiva anterior?:* Es la primera retrospectiva con historias de usuario. Se aprovechó lo dejado en el Sprint 0: tablero Kanban, repositorio en GitHub y entorno de despliegue en Firebase.
  3. *¿Pudimos decir que algo no estaría listo sin consecuencias?:* Parcialmente. Se identificó que el parche local no cumplía el DoD, pero se detectó al cierre y no al inicio del trabajo..
* **Inspección del Sprint:**
  * **Qué mantener:** El tablero Kanban con tareas de ≤ 1 día, y probar los clics y documentar el resultado como evidencia..
  * **Qué mejorar:** 
     * Proceso: Se usó un script local de Python (pedidos.py) como parche, y el sistema dependió de una sola computadora en lugar de la nube.
     * Personas: Se integró código, que solo entendía quien lo hizo, y eso trabó al resto del equipo.
* **Compromiso de Mejora (Adaptación para el Sprint 2):**
  > **Desde el lunes 12 de octubre, ningún código entra a la rama principal sin revisión por pares de otro integrante que pueda explicarlo sin su autor, y ninguna historia se marca como Hecha si lee o guarda en archivos locales en vez de Firebase. Esto se verifica con una prueba de integración y se refleja en los Criterios 1 y 3 de la DoD.**