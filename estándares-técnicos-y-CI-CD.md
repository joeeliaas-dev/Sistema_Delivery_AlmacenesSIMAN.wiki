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

| Carné | Nombre |
|-------|--------|
| 20255871 | Joel Steven Elías Esperanza |
| 20255795 | Jonathan Daniel López Arévalo |
| 20255022 | Cristián Xavier González Mejía |
| 20255662 | Andrea Sofía Torres Hernández |
| 20255812 | Alejandro Andrés Sura Campos |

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
