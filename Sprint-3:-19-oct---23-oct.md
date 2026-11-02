# Sprint 3: 19 al 23 de octubre
**Equipo:** Los Linuxeros

---

## 1. Sprint Planning

- **Sesión y Fecha:** Sesión 1 (Lunes 19 de octubre) | **Timebox:** Máx. 2 horas
- **¿Por qué es valioso este sprint? (Sprint Goal):**
  > *El despachador podrá asignar pedidos a un motorista activo, de forma manual o aprobando bloques de paquetes cercanos con un clic, viendo en la web solo los envíos del día actual, y el motorista podrá abrir la dirección de entrega en Waze o Google Maps.*
- **¿Qué se puede hacer? (Seleccionado por los Developers según el "Clima de Ayer"):**
  - **Capacidad asumida:** 3 historias / 2-3 puntos.
  - `HU-2`: Asignación y ruteo inteligente — | Revisor DoD: Cristian González*
    - **Criterios de aceptación:**
      - a. *Dado* una bandeja de envíos pendientes, *cuando* el despachador los selecciona y elige un motorista activo, *entonces* se vinculan a ese ID (`motorista_id`) en Firebase y la app del motorista los recibe en su lista.
      - b. *Dado* un bloque automático que necesita corrección, *cuando* se desmarca un paquete, *entonces* este vuelve a estar "libre".
      - c. *Dado* un paquete ya asignado, *cuando* la vista se recarga, *entonces* desaparece de la lista de pendientes.
  - `HU-9`: Algoritmo de agrupación| Revisor DoD: Joel Elías*
    - **Criterios de aceptación:**
      - a. *Dado* decenas de pedidos, *cuando* el algoritmo agrupa, *entonces* sugiere bloques por proximidad, y cada paquete aparece en un solo bloque.
      - b. *Dado* un bloque sugerido, *cuando* el despachador presiona aprobar, *entonces* se asigna completo a un motorista con un clic.
      - c. *Dado* una dirección ilegible, *cuando* no se logra ubicar, *entonces* se envía a la bandeja manual (HU-2).
  - `HU-6` (continuación del Sprint 2): Monitoreo de la operación | Revisor DoD: Jonathan López*
    - **Criterios de aceptación:**
      - a. *Dado* que la vista web está conectada a la colección de pedidos, *cuando* el despachador la abre, *entonces* lee los pedidos directamente desde Firebase.
      - b. *Dado* pedidos de varios días, incluidos algunos creados a las 5:50 p. m. y a las 6:10 p. m., *cuando* se aplica el filtro, *entonces* solo se muestran los del día actual en hora de El Salvador.
  - `HU-11` (solo la tarea de botones; la historia completa está en el Sprint 4): Integración de navegación externa — *Responsable: [Nombre] | Revisor DoD: [Nombre]*
- **¿Cómo se hará el trabajo?:** Tareas descompuestas a ≤ 1 día en el [Tablero Kanban](https://canva.link/vu11a91j04e2kfs). 

---

## 2. Bitácora de Daily Scrum – Sprint 3

| Día y fecha | ¿En ruta al Sprint Goal? | Ajustes al plan de las próximas 24 horas (Coordinación entre Developers) | Impedimentos detectados (Para resolver después del Daily) |
| :--- | :---: | :--- | :--- |
| **Día 1 (Lun 19/10)** | Sí | Tras la Sprint Planning, iniciamos la programación del script que lee direcciones y agrupa paquetes cercanos en bloques (**Flujo B**) con su prueba unitaria (20 pedidos de distintas zonas sin duplicados), además de la interfaz de la tabla de pendientes, sin asignar y el menú de motoristas (`HU-2`). | **Defecto 1 detectado:** Los pedidos creados después de las 6:00 p. m. aparecen como del día siguiente en la vista web porque Firebase guarda las fechas en UTC y el filtro no convierte a la hora de El Salvador (UTC-6). |
| **Día 2 (Mar 20/10)** | En riesgo | Ajustamos el filtro de la vista web (**Flujo D**) a la zona horaria de El Salvador (UTC-6) y agregamos la prueba unitaria con pedidos de borde (5:50 p. m. y 6:10 p. m.). Hoy conectaremos la asignación manual y por bloque de un clic (`HU-9`) desde el panel web hacia Firebase y la app (**Flujo A**). | **Defecto 2 detectado:** El menú desplegable de asignación lee todos los usuarios con rol “motorista” sin validar si están activos, permitiendo asignar paquetes a alguien que no está trabajando ese día. |
| **Día 3 (Mié 21/10)** | En riesgo | Corregimos la consulta del menú y la prueba de integración del **Flujo A** para incluir un motorista inactivo y comprobar que no reciba asignaciones. Hoy integramos la optimización de rutas por zona con la API de Geopify (**Flujo C**) usando respuestas simuladas (*mocks*) para no agotar el límite de consultas de la API. | En las pruebas manuales cruzadas en iOS se detectó el **Defecto 3:** si el motorista no tiene la app de Waze instalada, el botón de navegación en la tarjeta del pedido no hace nada. |
| **Día 4 (Jue 22/10)** | Sí | Ejecutamos la prueba final de integración con la API real de Geopify y completamos las pruebas manuales cruzadas entre pares (quien programó la interfaz de la `HU-2` prueba el botón de bloque de la `HU-9`, y viceversa, probando en Android e iOS). Acordamos dejar como tarea para el Sprint 4 abrir el enlace web de Waze cuando la app no esté instalada. | Ninguno. Todas las pruebas unitarias y de integración (Flujos A, B, C y D) y el despliegue continuo (CD) corren sin errores. Listos para la Sprint Review de mañana. |

## 3. Sprint Review

- **Sesión y Fecha:** Sesión 1 (Viernes 23 de octubre) | **Timebox:** Máx. 1 hora
- **URL inspeccionada en vivo:** [Enlace de Firebase Hosting](#)
- **Historias Terminadas (100% DoD):** `HU-2`, `HU-9`, `HU-6`
- **Historias NO Terminadas (Vuelven al Product Backlog):** `HU-11` (parcial). Los botones de Waze y Google Maps ya están en la tarjeta del pedido, pero falta abrir el enlace web de Waze cuando la app no esté instalada. Pasa al Sprint 4.
- **Feedback de interesados y ajustes al Product Backlog:**
  - *Al usar la aplicación en vivo se comprobó que el despachador asigna pedidos de forma manual y por bloque con un clic, y que la asignación llega a la app del motorista. Antes de cerrar se detectaron tres defectos y se corrigieron los dos primeros: pedidos creados después de las 6:00 p. m. que aparecían como del día siguiente (el filtro usaba UTC en vez de la hora de El Salvador), y motoristas inactivos que aparecían en el menú de asignación. El tercero, el botón de Waze que no hace nada cuando la app no está instalada, se detectó en la prueba manual en iOS y queda para el siguiente sprint.*
  - *Ajuste al backlog: el Sprint 4 prioriza HU-1 (carga masiva de pedidos) y HU-11 (navegación externa). Entra también la tarea de abrir el enlace web de Waze cuando la app no esté disponible.*

---

## 4. Sprint Retrospective

- **Sesión y Fecha:** Sesión 1 (Viernes 23 de octubre) | **Timebox:** Máx. 45 minutos
- **Diagnóstico rápido:**
  - i. *Tiempo desde la idea hasta el usuario:* 5 días (del 19 al 23 de octubre).
  - ii. *¿Qué cambió en nuestro proceso tras la retrospectiva anterior?:* Se aplicó la mejora acordada en el Sprint 2: las pruebas de integración de los flujos y el DoD actualizado, con revisión por pares y pruebas manuales hechas por alguien distinto al autor. Además, la primera tarea del sprint fue corregir el CD (deploy) del repositorio.
  - iii. *¿Pudimos decir que algo no estaría listo sin consecuencias?:* Sí. HU-11 no se dio por terminada porque el botón de Waze no tenía alternativa, y la tarea pasó al siguiente sprint.
- **Inspección del Sprint:**
  - **Qué mantener:** Las pruebas manuales en Android e iOS hechas por alguien distinto al autor, que destaparon el defecto del botón de Waze. También la prueba unitaria con casos de borde (5:50 p. m. y 6:10 p. m.).
  - **Qué mejorar:**
    - *Proceso:* La lógica de fechas se programó sin considerar la zona horaria de El Salvador (UTC-6), y el error apareció hasta probar con pedidos de borde.
    - *Herramientas:* El menú de motoristas leía todos los usuarios con rol "motorista" sin revisar si estaban activos. Se ahorra tiempo revisando qué datos lee cada consulta durante la revisión por pares.
- **Compromiso de Mejora (Adaptación para el Sprint 4):**
  > *Desde el lunes 26 de octubre, toda lógica que use fechas se prueba con casos de borde en la zona horaria de El Salvador (5:50 p. m. y 6:10 p. m.), y quien revisa el código pregunta qué datos lee cada consulta, por ejemplo si filtra por usuarios activos. Se verifica con la prueba unitaria del Flujo D y la prueba de integración del Flujo A, y se refleja en el DoD actualizado.*