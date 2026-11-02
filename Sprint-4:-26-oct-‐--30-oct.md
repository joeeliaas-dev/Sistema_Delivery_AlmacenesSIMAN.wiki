# Sprint 4 (26 al 30 de octubre)

## 1. Sprint Planning

- **Sesión y Fecha:** Sesión 1 (Domingo 25 de octubre) | **Timebox:** Máx. 2 horas
- **¿Por qué es valioso este sprint? (Sprint Goal):**
  > *El despachador podrá iniciar sesión y cargar en bloque los pedidos del día desde un archivo CSV, cada usuario solo verá las pantallas de su rol, y el motorista podrá navegar a cada entrega con Waze o Google Maps.*
- **¿Qué se puede hacer? (Seleccionado por los Developers según el "Clima de Ayer"):**
  - **Capacidad asumida:** 3 historias / 3 puntos.
  - `HU-1`: Carga masiva de pedidos — Revisor DoD: Jonathan López*
    - **Criterios de aceptación:**
      - a. Dado un archivo CSV válido con pedidos, cuando el despachador lo sube al sistema, entonces se crean los registros en Firebase con estado "pendiente".
      - b. Dado un archivo al que le falta la columna de "dirección", cuando se intenta subir, entonces el sistema rechaza el archivo mostrando un error de formato.
      - c. Dado una importación exitosa, cuando finaliza el proceso, entonces los nuevos pedidos aparecen en la bandeja listos para asignarse.
  - `HU-12`: Roles y usuarios — Revisor DoD: Joel Elías / Andrea Torres*
    - **Criterios de aceptación:**
      - a. Dado que un usuario inicia sesión con correo y contraseña, cuando su cuenta tiene un rol válido, entonces la app lo redirige a la vista correspondiente.
      - b. Dado que un usuario no tiene rol asignado, cuando intenta entrar al sistema, entonces se muestra un mensaje de "sin acceso" y se bloquea la navegación.
      - c. Dado que un usuario cierra sesión, cuando vuelve a la app, entonces se le pide ingresar nuevamente y se le restringen las pantallas según su rol.
  - `HU-11`: Integración de navegación externa | Revisor DoD: Andrés Sura / Cristian González*
    - **Criterios de aceptación:**
      - a. Dado el detalle de un paquete, cuando el motorista presiona "Navegar con Waze", entonces el teléfono abre la app de Waze trazando la ruta. Si Waze no está instalada, se abre el enlace web de Waze.
      - b. Dado el detalle de un paquete, cuando presiona "Navegar con Maps", entonces se abre Google Maps.
      - c. Dado que falta la dirección exacta, cuando se presiona el botón, entonces la app muestra un error.
- **¿Cómo se hará el trabajo?:** Tareas descompuestas a ≤ 1 día en el [Tablero Kanban](https://canva.link/vu11a91j04e2kfs). 

---

## 3. Sprint Review

- **Sesión y Fecha:** Sesión 1 (Viernes 30 de octubre) | **Timebox:** Máx. 1 hora
- **URL inspeccionada en vivo:** [Enlace de Firebase Hosting](#)
- **Historias Terminadas (100% DoD):** `HU-1`, `HU-12`, `HU-11`
- **Historias NO Terminadas (Vuelven al Product Backlog):** Ninguna
- **Feedback de interesados y ajustes al Product Backlog:**
  - *Al usar la aplicación en vivo se comprobó que el despachador importa los pedidos desde un archivo CSV y los ve en la tabla de pendientes, que cada rol inicia sesión y solo encuentra sus páginas, y que los botones de Waze y Google Maps funcionan, incluido el enlace web de Waze cuando la app no está instalada. Antes de cerrar se detectaron tres defectos y se corrigieron: los pedidos importados se guardaban como "Pendiente" con mayúscula y no aparecían en la tabla, las direcciones con comas partían la fila del CSV, y un motorista podía entrar al panel del despachador escribiendo la URL.*
  - *Ajuste al backlog: se agrega la tarea de usar una sola constante para los estados de un pedido, en lugar de escribirlos a mano en cada archivo, y de validar todos los permisos en las reglas de Firebase.*

---

## 4. Sprint Retrospective

- **Sesión y Fecha:** Sesión 1 (Viernes 30 de octubre) | **Timebox:** Máx. 45 minutos
- **Diagnóstico rápido:**
  - i. *Tiempo desde la idea hasta el usuario:* 5 días (del 26 al 30 de octubre).
  - ii. *¿Qué cambió en nuestro proceso tras la retrospectiva anterior?:* Se aplicó la mejora acordada en el Sprint 3. La revisión por pares incluyó preguntar qué datos lee cada consulta, y las pruebas manuales las hizo un integrante distinto al autor del código.
  - iii. *¿Pudimos decir que algo no estaría listo sin consecuencias?:* Sí. Al probar a mano se detectó que un motorista podía entrar al panel del despachador por la URL, y la historia no se dio por terminada hasta corregirlo.
- **Inspección del Sprint:**
  - **Qué mantener:** Las pruebas manuales hechas por alguien distinto al autor, que destaparon el defecto más grave, y la revisión rápida de los botones de Waze y Maps después de los cambios de sesión.
  - **Qué mejorar:**
    - *Proceso:* Los permisos solo se validaban ocultando botones en la interfaz. La validación debe estar en las reglas de Firebase y en la lógica de rutas.
    - *Herramientas:* El nombre del estado de un pedido estaba escrito a mano en varios archivos ("Pendiente" y "pendiente"), y la lectura del CSV separaba el texto por comas en vez de usar una librería.
- **Compromiso de Mejora (Adaptación para el Sprint 5):**
  > *Desde el lunes 2 de noviembre, los estados de un pedido se usan solo desde una constante compartida y todo permiso se valida en las reglas de Firebase, no solo en la interfaz. Quien revisa el código pregunta "¿qué pasa si alguien entra por otra ruta?". Se verifica con las pruebas de integración de los flujos A y D, y se refleja en el DoD actualizado.*