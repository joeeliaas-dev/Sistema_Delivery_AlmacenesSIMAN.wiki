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