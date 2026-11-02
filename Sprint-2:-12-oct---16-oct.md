# Sprint 2 (12 al 16 de octubre) 
---

## 1. Sprint Planning

- **Sesión y Fecha:** Sesión 1 (Lunes 12 de octubre) | **Timebox:** Máx. 2 horas
- **¿Por qué es valioso este sprint? (Sprint Goal):**
  > *El motorista podrá tomar una foto de evidencia, agregar firma y comentarios al marcar un pedido como "entregado", y el despachador verá el progreso de la operación en una web publicada en Firebase Hosting.*
- **¿Qué se puede hacer? (Seleccionado por los Developers según el "Clima de Ayer"):**
  - **Capacidad asumida:** 2 historias / 3-4 puntos.
  - `HU-8`: Evidencia fotográfica — | Revisor DoD: Andrés Sura*
    - **Criterios de aceptación:**
      - a. *Dado* un pedido en ruta, *cuando* el motorista presiona "Entregado" y acepta la foto, *entonces* la app la comprime, la sube a Firebase Storage y guarda la URL (`evidencia_url`) y la `fecha_evidencia` en el pedido correcto.
      - b. *Dado* que el motorista cancela la cámara o la subida falla, *cuando* vuelve al detalle del pedido, *entonces* el estado se mantiene sin cambios y no se marca como "entregado".
      - c. *Dado* que el motorista niega el permiso de cámara, *cuando* presiona "Entregado", *entonces* la app muestra un mensaje que explica por qué se necesita y cómo habilitarlo.
      - d. *Dado* que la foto está confirmada, *cuando* el motorista completa la firma (obligatoria) y los comentarios (opcionales, máx. 200 caracteres), *entonces* el estado cambia a "entregado" en Firebase.
  - `HU-6`: Monitoreo de la operación — | Revisor DoD: Jonathan López*
    - **Criterios de aceptación:**
      - a. *Dado* que el despachador abre el dashboard en Firebase Hosting, *cuando* la página carga, *entonces* lee los pedidos desde Firebase y muestra el conteo de entregados vs. pendientes (los fallidos en una métrica aparte).
      - b. *Dado* que un motorista cambia un estado desde la app, *cuando* el despachador mira el panel, *entonces* los números y la evidencia se actualizan sin recargar.
      - c. *Dado* que el panel pierde conexión con Firebase, *cuando* los datos dejan de ser en tiempo real, *entonces* muestra una etiqueta roja de "Desconectado".
- **¿Cómo se hará el trabajo?:** Tareas descompuestas a ≤ 1 día en el [Tablero Kanban](https://canva.link/vu11a91j04e2kfs). 
---

## 2. Bitácora de Daily Scrum – Sprint 2

| Día y fecha | ¿En ruta al Sprint Goal? | Ajustes al plan de las próximas 24 horas (Coordinación entre Developers) | Impedimentos detectados (Para resolver después del Daily) |
| :--- | :---: | :--- | :--- |
| **Día 1 (Lun 12/10)** | Sí | Tras la Sprint Planning, iniciamos la integración del botón “Entregado” con la cámara del celular, la compresión de la imagen (de ~4 MB a menos de 500 KB) y su subida a Firebase Storage (**Flujo A**), además de los campos de firma obligatoria y comentarios opcionales de máximo 200 caracteres (**Flujo C**). | **Defecto 1 detectado:** Al probar en el celular y negar el permiso de cámara al presionar “Entregado”, la aplicación se traba sin mostrar ningún mensaje y el botón queda sin respuesta, obligando a cerrar la app. |
| **Día 2 (Mar 13/10)** | En riesgo | Ajustamos el plan para agregar un mensaje que explique por qué se necesita la cámara y cómo habilitarla en la configuración. Hoy programaremos la restricción de cambio de estado (**Flujo B**) y sus pruebas unitarias para casos de foto cancelada, vacía o subida fallida por falta de señal. | **Defecto 2 detectado (El más grave del sprint):** Al probar el ciclo logístico completo, notamos que si el motorista cancela la foto o falla la subida por mala señal, el pedido igual cambia a “entregado”, dejando entregas sin evidencia. |
| **Día 3 (Mié 14/10)** | En riesgo | Corregimos la lógica del Flujo B y la prueba de integración del Flujo A para que el estado cambie a “entregado” únicamente después de que Firebase confirme que la URL de la foto fue guardada. Hoy conectamos el monitoreo en la web publicada en Firebase Hosting (**Flujo D**). | **Defecto 3 detectado:** Las fotos sí suben a Firebase, pero el despachador no las ve en la web porque la app guarda la URL de la foto en un campo con un nombre y la web la busca con otro (punto de acoplamiento en el documento de pedidos). |
| **Día 4 (Jue 15/10)** | Sí | Corregimos la base de datos en Firebase, documentamos los nombres de los campos en un solo lugar para mantener iguales la app y la web, y ejecutamos las pruebas manuales cruzadas (quien programó la cámara prueba firma y comentarios; quien programó la web prueba el ciclo completo en el celular con permisos aceptados y negados). | Ninguno. Las pruebas unitarias y de integración de los Flujos A, B, C y D pasan en verde y la web en Firebase Hosting actualiza estados y fotos sin recargar. Listos para la Sprint Review de mañana. |

## 3. Sprint Review

- **Sesión y Fecha:** Sesión 2 (Viernes 16 de octubre) | **Timebox:** Máx. 1 hora
- **Historias Terminadas (100% DoD):** `HU-8`
- **Historias NO Terminadas (Vuelven al Product Backlog):** `HU-6` (parcial). La parte de leer la colección de pedidos y filtrar solo el día actual pasa al Sprint 3.
- **Feedback de interesados y ajustes al Product Backlog:**
  - *Al usar la app en vivo se probó el ciclo completo: el motorista presiona "Entregado", toma la foto, firma y comenta, y la evidencia queda ligada al pedido en Firebase. Al cancelar la foto el pedido ya no cambia de estado. Antes de cerrar se detectaron tres defectos, que se corrigieron: el bloqueo por permiso de cámara negado, el cambio de estado sin foto y los nombres de campo distintos entre app y web.*
  - *Ajuste al backlog: el Sprint 3 prioriza HU-2 (asignación manual) y HU-9 (algoritmo de agrupación). También se mueve a HU-6 la tarea de conectar la vista web a la colección de pedidos y filtrar por el día actual.*

---

## 4. Sprint Retrospective

- **Sesión y Fecha:** Sesión 3 (Viernes 16 de octubre) | **Timebox:** Máx. 45 minutos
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