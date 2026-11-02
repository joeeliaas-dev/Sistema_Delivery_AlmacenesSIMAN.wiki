# Sprint 4 (26 al 30 de octubre)
**Equipo:** Los Linuxeros

## 1. Sprint Planning

- **Sesión y Fecha:** Sesión 1 (Lunes 26 de octubre) | **Timebox:** Máx. 2 horas
- **¿Por qué es valioso este sprint? (Sprint Goal):**
  > *El despachador podrá iniciar sesión y cargar en bloque los pedidos del día desde un archivo CSV, cada usuario solo verá las pantallas de su rol, y el motorista podrá navegar a cada entrega con Waze o Google Maps.*
- **¿Qué se puede hacer? (Seleccionado por los Developers según el "Clima de Ayer"):**
  - **Capacidad asumida:** 3 historias / 3 puntos.
  - `HU-1`: Carga masiva de pedidos | Revisor DoD: Andrés Sura / Cristian González*
    - **Criterios de aceptación:**
      - a. *Dado* un archivo CSV válido con pedidos, *cuando* el despachador lo sube al sistema, *entonces* se crean los registros en Firebase con estado "pendiente".
      - b. *Dado* un archivo al que le falta la columna de "dirección", *cuando* se intenta subir, *entonces* el sistema rechaza el archivo mostrando un error de formato.
      - c. *Dado* una importación exitosa, *cuando* finaliza el proceso, *entonces* los nuevos pedidos aparecen en la bandeja listos para asignarse.
  - `HU-12`: Roles y usuarios | Revisor DoD: Andrea Torres / Joel Elías*
    - **Criterios de aceptación:**
      - a. *Dado* que un usuario inicia sesión con correo y contraseña, *cuando* su cuenta tiene un rol válido, *entonces* la app lo redirige a la vista correspondiente.
      - b. *Dado* que un usuario no tiene rol asignado, *cuando* intenta entrar al sistema, *entonces* se muestra un mensaje de "sin acceso" y se bloquea la navegación.
      - c. *Dado* que un usuario cierra sesión, *cuando* vuelve a la app, *entonces* se le pide ingresar nuevamente y se le restringen las pantallas según su rol.
  - `HU-11`: Integración de navegación externa | Revisor DoD: Jonathan López*
    - **Criterios de aceptación:**
      - a. *Dado* el detalle de un paquete, *cuando* el motorista presiona "Navegar con Waze", *entonces* el teléfono abre la app de Waze trazando la ruta. Si Waze no está instalada, se abre el enlace web de Waze.
      - b. *Dado* el detalle de un paquete, *cuando* presiona "Navegar con Maps", *entonces* se abre Google Maps.
      - c. *Dado* que falta la dirección exacta, *cuando* se presiona el botón, *entonces* la app muestra un error.
- **¿Cómo se hará el trabajo?:** Tareas descompuestas a ≤ 1 día en el [Tablero Kanban](https://canva.link/vu11a91j04e2kfs).

---

## 2. Bitácora de Daily Scrum – Sprint 4

| Día y fecha | ¿En ruta al Sprint Goal? | Ajustes al plan de las próximas 24 horas (Coordinación entre Developers) | Impedimentos detectados (Para resolver después del Daily) |
| :--- | :---: | :--- | :--- |
| **Día 1 (Lun 26/10)** | Sí | Tras la Sprint Planning, iniciamos la interfaz de carga e importación masiva de pedidos desde archivo CSV hacia Firebase (**Flujo A**) y la lógica de lectura/validación previa del archivo (**Flujo B**). | **Defecto 2 detectado:** Al probar con archivos provenientes de Excel, las direcciones con comas (ej. *"Col. Escalón, Calle 5, San Salvador"*) parten la fila desplazando teléfono y nombre del cliente, y las tildes/letra ñ se ven con símbolos raros. |
| **Día 2 (Mar 27/10)** | En riesgo | Ajustamos la lectura del CSV usando una librería en lugar de separar texto a mano por comas, fijamos la codificación UTF-8 y agregamos la prueba unitaria del **Flujo B** (10 filas con 2 incompletas, archivo vacío y direcciones con comillas, tildes y ñ). | **Defecto 1 detectado:** Los pedidos importados sí llegan a Firebase, pero no aparecen en la tabla de pendientes del despachador porque la importación guarda `"Pendiente"` con mayúscula y la tabla filtra por `"pendiente"` en minúscula. |
| **Día 3 (Mié 28/10)** | En riesgo | Resolvemos el acoplamiento de nombres de estado creando una sola constante compartida para los estados del pedido y ajustando la prueba de integración del **Flujo A** (20 pedidos importados). Hoy integramos Firebase Authentication (**Flujo C**) y el control de acceso por roles (**Flujo D**). | **Defecto 3 detectado (El más grave del sprint):** En las pruebas manuales, descubrimos que la restricción por roles solo ocultaba botones del menú; si un motorista escribía directamente la URL del panel del despachador, la página cargaba y mostraba los pedidos. |
| **Día 4 (Jue 29/10)** | Sí | Reforzamos las reglas de seguridad de Firebase y la lógica de rutas para rechazar lecturas con el rol equivocado (**Flujo D**). Ejecutamos las pruebas manuales cruzadas (quien programó la carga del CSV prueba roles, quien programó roles prueba la importación, y verificamos que los botones de Waze y Google Maps de la `HU-11` no se rompieron con los cambios de sesión). | Ninguno. Las pruebas automatizadas de los Flujos A, B, C y D pasan en verde y el despliegue continuo (CD) se ejecuta sin errores. Listos para la Sprint Review 4 de mañana. |

## 3. Sprint Review

- **Sesión y Fecha:** Sesión 2 (Viernes 30 de octubre) | **Timebox:** Máx. 1 hora
- **Historias Terminadas (100% DoD):** `HU-1`, `HU-12`, `HU-11`
- **Historias NO Terminadas (Vuelven al Product Backlog):** Ninguna
- **Feedback de interesados y ajustes al Product Backlog:**
  - *Al usar la aplicación en vivo se comprobó que el despachador importa los pedidos desde un archivo CSV y los ve en la tabla de pendientes, que cada rol inicia sesión y solo encuentra sus páginas, y que los botones de Waze y Google Maps funcionan, incluido el enlace web de Waze cuando la app no está instalada. Antes de cerrar se detectaron tres defectos y se corrigieron: los pedidos importados se guardaban como "Pendiente" con mayúscula y no aparecían en la tabla, las direcciones con comas partían la fila del CSV, y un motorista podía entrar al panel del despachador escribiendo la URL.*
  - *Ajuste al backlog: se agrega la tarea de usar una sola constante para los estados de un pedido, en lugar de escribirlos a mano en cada archivo, y de validar todos los permisos en las reglas de Firebase.*

---

## 4. Sprint Retrospective

- **Sesión y Fecha:** Sesión 3 (Viernes 30 de octubre) | **Timebox:** Máx. 45 minutos
- **Diagnóstico rápido:**
  - i. *Tiempo desde la idea hasta el usuario:* 5 días (del 26 al 30 de octubre).
  - ii. *¿Qué cambió en nuestro proceso tras la retrospectiva anterior?:* Se aplicó la mejora acordada en el Sprint 3. La revisión por pares incluyó preguntar qué datos lee cada consulta, y las pruebas manuales las hizo un integrante distinto al autor del código.
  - iii. *¿Pudimos decir que algo no estaría listo sin consecuencias?:* Sí. Al probar a mano se detectó que un motorista podía entrar al panel del despachador por la URL, y la historia no se dio por terminada hasta corregirlo.
- **Inspección del Sprint:**
  - **Qué mantener:** Las pruebas manuales hechas por alguien distinto al autor, que destaparon el defecto más grave, y la revisión rápida de los botones de Waze y Maps después de los cambios de sesión.
  - **Qué mejorar:**
    - *Proceso:* Los permisos solo se validaban ocultando botones en la interfaz. La validación debe estar en las reglas de Firebase y en la lógica de rutas.
    - *Herramientas:* El nombre del estado de un pedido estaba escrito a mano en varios archivos ("Pendiente" y "pendiente"), y la lectura del CSV separaba el texto por comas en vez de usar una librería.