# Estrategias de pruebas de equipo – Sprint 1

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

**Prueba/Práctica que lo impide:** Reforzar el Criterio 1 del DoD (Criterios de código) mediante la Revisión por pares. Si el código copiado de la IA o programado por un compañero no es legible por sí solo, no aprueba la revisión y no se integra a la rama principal.

---

# Estrategias de pruebas de equipo – Sprint 2

## I. Flujos críticos

> **1. Flujo A:** El botón "Entregado" de la app móvil: abre la cámara, comprime la foto, la sube a Firebase Storage y guarda la URL generada en el registro del pedido. (Si la foto no queda ligada al pedido, no hay evidencia de la entrega y el cliente puede reclamar).
>
> **2. Flujo B:** La restricción del cambio de estado: el pedido solo pasa a "entregado" si la evidencia se completó. (Si el estado cambia cuando el motorista cancela la foto, el despachador cree que se entregó un paquete que sigue en la calle).
>
> **3. Flujo C:** El cierre de la entrega con firma y comentarios, y el cambio de estado exitoso hacia Firebase. (Si falta la firma o el estado no se guarda, la documentación de la entrega queda incompleta).
>
> **4. Flujo D:** El monitoreo desde la web publicada en Firebase Hosting, leyendo los estados y la evidencia directamente de Firebase. (Si el despachador no ve el avance real de la operación, no puede tomar decisiones).

## II. Niveles de prueba para cada flujo

> **1. Flujo A (cámara - storage - registro del pedido):** Prueba de Integración. Verificar mediante código que al confirmar una foto, el archivo aparece en Firebase Storage, que pesa menos que la original (por ejemplo, de unos 4 MB a menos de 500 KB) y que la URL queda guardada en el nodo del pedido correcto.
>
> **2. Flujo B (restricción de estado):** Prueba Unitaria. Como es solo lógica de estados, se escribe una prueba rápida que verifique: "dado un pedido 'en ruta', si la foto llega cancelada o vacía, la función devuelve el pedido con el mismo estado; si la foto llega completa, lo cambia a 'entregado'". También se prueba qué pasa si falla la subida por falta de señal.
>
> **3. Flujo C (firma, comentarios y estado):** Prueba Unitaria para las validaciones (la firma es obligatoria y los comentarios son opcionales con un máximo de 200 caracteres), y Prueba de Integración para comprobar que el estado final y los datos de la entrega se guardan en Firebase.
>
> **4. Flujo D (web en Firebase Hosting):** Prueba de Integración. Se verifica que la página publicada en Firebase Hosting lee los pedidos desde Firebase y no desde archivos locales, y que un cambio de estado hecho en la app aparece en la web sin recargar.

## III. Pruebas manuales

**Qué se prueba a mano:** El permiso de cámara en el celular (aceptarlo, negarlo y negarlo de forma permanente); el comportamiento al cancelar la foto; que la foto se vea legible después de comprimirla; los campos de firma y comentarios; el ciclo logístico completo en el móvil, desde que el pedido sale hasta que queda entregado; y que la página publicada abra bien desde un celular y desde una computadora.

**Quién lo hace:** Un integrante distinto al que hizo el código. Nunca el autor del código. Por ejemplo, quien programó la cámara prueba la firma y los comentarios, y quien programó la web prueba el flujo en el celular.

## IV. Defectos encontrados en el Sprint 2

### Defecto 1: La app se trababa cuando el motorista negaba el permiso de cámara

> **Descripción:** Al presionar "Entregado" y rechazar el permiso, la app no mostraba ningún mensaje y el botón quedaba sin respuesta. El motorista no tenía forma de continuar sin cerrar la aplicación.
>
> **Prueba/Práctica que lo impide:** La prueba manual con el permiso negado y negado permanentemente, hecha por alguien distinto al autor. Se agrega un mensaje que explica por qué se necesita la cámara y cómo habilitarla en la configuración.

### Defecto 2: El pedido cambiaba a "entregado" aunque la foto no se subiera

> **Descripción:** Si el motorista cancelaba la foto o la subida fallaba por mala señal, el estado igual se actualizaba. Quedaban pedidos "entregados" sin evidencia. Es el defecto más grave del sprint y se detectó al probar el ciclo logístico completo.
>
> **Prueba/Práctica que lo impide:** Las pruebas del Flujo B (foto cancelada y subida fallida) y la prueba de integración del Flujo A. El estado se actualiza solo después de que Firebase confirma que la URL de la foto fue guardada.

### Defecto 3: La web no mostraba las fotos por nombres de campo distintos

> **Descripción:** La app guardaba la URL de la foto en un campo con un nombre y la web la buscaba con otro. Las fotos sí estaban en Firebase, pero el despachador no las veía. Es el mismo punto de acoplamiento del documento de arquitectura: la estructura del documento de pedidos la comparten la app y la web.
>
> **Prueba/Práctica que lo impide:** La prueba de integración del Flujo D, que cambia un estado desde la app y verifica que la web muestre el estado y la foto. Se corrige la base de datos en Firebase y se documentan los nombres de los campos en un solo lugar.

---

# Estrategias de pruebas de equipo – Sprint 3

## I. Flujos críticos

> **1. Flujo A.** La asignación de pedidos (manual o por bloque con un clic) desde el panel web hacia Firebase, y su reflejo en la app del motorista. (Si el pedido no queda asignado en Firebase, el motorista no lo ve y el paquete no sale a entrega).
>
> **2. Flujo B.** El script que lee las direcciones y agrupa paquetes cercanos en bloques. (Si un paquete queda en dos bloques o en ninguno, habrá entregas duplicadas o perdidas).
>
> **3. Flujo C.** La optimización de rutas por zona mediante la API de Geopify. (Si la respuesta llega mal o no llega, el motorista recibe una orden de entrega incorrecta o ninguno).
>
> **4. Flujo D.** El filtrado de la vista web para mostrar solo los envíos del día actual. (Si el filtro falla, el despachador ve pedidos de otros días y asigna paquetes que no corresponden).

## II. Niveles de prueba para cada flujo

> **1. Flujo A (asignación panel web - Firebase - app).** Prueba de Integración. Verificar mediante código que al asignar un pedido, Firebase actualiza el nodo correspondiente con el ID del motorista y que la app del motorista lo recibe en su lista.
>
> **2. Flujo B (agrupación de paquetes).** Prueba Unitaria. Como es solo lógica de listas y distancias, se escribe una prueba rápida que verifique: "dados 20 pedidos de distintas zonas, la función devuelve bloques donde cada paquete aparece una sola vez y los más cercanos quedan juntos".
>
> **3. Flujo C (rutas con Geopify).** Prueba de Integración. Se verifica que nuestro servicio y Geopify se comuniquen bien. Para no gastar consultas del límite de la API, la mayoría de las pruebas usan una respuesta simulada (mock) y se deja una sola prueba con la API real antes de cerrar el sprint.
>
> **4. Flujo D (filtro del día actual).** Prueba Unitaria. Dada una lista de pedidos de varios días, incluidos algunos creados a las 5:50 p. m. y a las 6:10 p. m., la función devuelve solo los del día actual en hora de El Salvador.

## III. Pruebas manuales

**Qué se prueba a mano.** La interfaz de la tabla de pendientes, sin asignar y el menú de motoristas; el botón del bloque que asigna todos sus paquetes con un clic; los botones de Waze y Google Maps en la tarjeta de detalle del pedido, en Android e iOS; y el flujo completo de asignación manual de los pedidos que quedaron sin asignar, simulando la vista móvil.

**Quién lo hace.** Un integrante distinto al que hizo el código. Nunca el autor del código. Por ejemplo, quien programó la interfaz de la HU-2 prueba el botón de bloque de la HU-9, y viceversa.

## IV. Defectos encontrados en el Sprint 3

### Defecto 1: Pedidos del día siguiente después de las 6:00 p. m.

> **Descripción.** La vista web filtraba los pedidos con la fecha en UTC, que es como Firebase guarda las fechas, y no con la hora de El Salvador (UTC-6). Los pedidos creados después de las 6:00 p. m. aparecían como del día siguiente y el despachador no los veía en el día correcto.
>
> **Prueba/Práctica que lo impide.** La prueba unitaria del Flujo D con pedidos de borde (5:50 p. m. y 6:10 p. m.). Además, se agrega al DoD que toda lógica de fechas se pruebe con la zona horaria local.

### Defecto 2: Motoristas inactivos en el menú de asignación

> **Descripción.** El menú de motoristas leía todos los usuarios con rol "motorista" sin revisar si estaban activos. Se podía asignar un paquete a alguien que no estaba trabajando ese día.
>
> **Prueba/Práctica que lo impide.** La prueba de integración del Flujo A, que ahora incluye un motorista inactivo y comprueba que no puede recibir asignaciones. También la revisión por pares, para que quien revisa pregunte qué datos está leyendo la consulta.

### Defecto 3: Botón de Waze sin alternativa

> **Descripción.** Si el motorista no tiene Waze instalado, el botón de la tarjeta del pedido no hace nada. Se encontró en la prueba manual en iOS y no lo habría detectado una prueba automatizada.
>
> **Prueba/Práctica que lo impide.** La prueba manual hecha por alguien distinto al autor, probando con y sin la aplicación instalada. Queda como tarea del Sprint 4 abrir el enlace web de Waze cuando la app no esté disponible.

--- 

# Estrategias de pruebas de equipo – Sprint 4

## I. Flujos críticos

> **1. Flujo A.** La importación masiva de pedidos desde un archivo CSV hacia Firebase, con estado "pendiente". (Si los pedidos no llegan a Firebase o llegan con otro estado, el despachador no los ve en la tabla de pendientes y no se pueden asignar).
>
> **2. Flujo B.** La lectura y validación del archivo CSV antes de importarlo. (Si una fila mal escrita se importa sin avisar, entran pedidos con direcciones o datos incorrectos y se pierden entregas).
>
> **3. Flujo C.** El inicio de sesión con Firebase Authentication y las reglas de seguridad de la base de datos. (Si la autenticación falla o las reglas están abiertas, cualquier persona puede leer o modificar pedidos).
>
> **4. Flujo D.** El control de acceso por roles: cada usuario solo entra a sus páginas y funciones. (Si un motorista accede al panel del despachador, podría ver o reasignar paquetes de otros).

## II. Niveles de prueba para cada flujo

> **1. Flujo A (CSV - Firebase).** Prueba de Integración. Verificar mediante código que al importar un archivo de 20 pedidos, Firebase recibe los 20 registros, cada uno con el estado "pendiente" escrito exactamente igual que lo espera la tabla de pendientes, y que aparecen en el panel web.
>
> **2. Flujo B (lectura del CSV).** Prueba Unitaria. Como es solo lógica de texto y listas, se escribe una prueba rápida que verifique: "dado un archivo de 10 filas donde 2 tienen datos incompletos, la función devuelve 8 pedidos válidos y un reporte de las 2 filas con error". También se prueba con un archivo vacío, con columnas faltantes y con direcciones que llevan comas, tildes y la letra ñ.
>
> **3. Flujo C (autenticación y reglas de Firebase).** Prueba de Integración. Se verifica que la app y Firebase Authentication hablen bien entre sí: un usuario válido inicia sesión, uno con contraseña incorrecta es rechazado, y las reglas de seguridad no permiten leer ni escribir pedidos sin sesión iniciada.
>
> **4. Flujo D (roles y permisos).** Prueba Unitaria para la lógica de permisos: "dado el rol 'motorista', la función solo permite las pantallas del motorista, y dado el rol 'despachador', permite el panel web". Se complementa con una Prueba de Integración que intenta leer datos con el rol equivocado y comprueba que Firebase los rechaza.

## III. Pruebas manuales

**Qué se prueba a mano.** La interfaz web con el área de carga de archivos y el botón de importación (que se vea bien, que muestre los mensajes de error y el resultado de la importación); el recorrido de cada rol al iniciar sesión, viendo que cada uno solo encuentra sus páginas y funciones; el intento de entrar a una página de otro rol escribiendo la dirección directamente; y una revisión rápida de los botones de Waze y Google Maps de la HU-11 para comprobar que no se rompieron con los cambios de sesión, simulando la vista móvil.

**Quién lo hace.** Un integrante distinto al que hizo el código. Nunca el autor del código. Por ejemplo, quien programó la carga del CSV prueba los roles, y quien programó los roles prueba la importación.

## IV. Defectos encontrados en el Sprint 4

### Defecto 1: Pedidos importados que no aparecían en la tabla de pendientes

> **Descripción.** La función de importación guardaba el estado como "Pendiente" con mayúscula, mientras que la tabla de pendientes filtra por "pendiente" en minúscula. Los pedidos sí estaban en Firebase, pero el despachador no los veía. Es el mismo punto de acoplamiento que ya identificamos en el documento de arquitectura: el nombre del estado está repetido en varios lugares.
>
> **Prueba/Práctica que lo impide.** La prueba de integración del Flujo A, que compara el estado guardado con el valor que usa la tabla. Además, se define una sola constante compartida para los estados de un pedido, para no escribirlos a mano en cada archivo.

### Defecto 2: Direcciones con comas partían la fila del CSV

> **Descripción.** La lectura separaba cada línea con un simple corte por comas. Una dirección como "Col. Escalón, Calle 5, San Salvador" se dividía en varias columnas y desplazaba el teléfono y el nombre del cliente. Además, algunas tildes y la ñ se veían con símbolos raros cuando el archivo venía de Excel.
>
> **Prueba/Práctica que lo impide.** La prueba unitaria del Flujo B con direcciones entre comillas, tildes y ñ. Se usa una librería para leer CSV en lugar de separar el texto a mano y se fija la codificación UTF-8 al leer.

### Defecto 3: Un motorista podía entrar al panel del despachador escribiendo la URL

> **Descripción.** La restricción por roles solo ocultaba los botones del menú en la interfaz. Si el motorista escribía la dirección del panel directamente, la página cargaba y mostraba los pedidos. Se detectó en la prueba manual y es el defecto más grave del sprint.
>
> **Prueba/Práctica que lo impide.** La prueba de integración del Flujo D, que intenta leer pedidos con el rol equivocado y espera un rechazo de Firebase. Los permisos se validan en las reglas de seguridad de Firebase y en la lógica de rutas, no solo ocultando elementos de la interfaz. La revisión por pares incluye preguntar "¿qué pasa si alguien entra por otra ruta?".
