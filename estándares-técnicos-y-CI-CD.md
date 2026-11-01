# Estrategia de Pruebas del Equipo – Sprint 1
---
## I. Flujos Críticos y Niveles de Prueba (Sprint 1)

| Flujo Crítico | Riesgo de Negocio si falla | Nivel de Prueba | Qué se verifica |
| :--- | :--- | :---: | :--- |
| **Flujo A:** Cambio de estado de un pedido a "entregado" o "fallido" desde la app móvil hacia Firebase | Si el despachador no ve esto reflejado, la logística colapsa. | **Integración** | Verificar mediante código que al disparar el evento "fallido", Firebase realmente recibe y actualiza el nodo correspondiente. |
| **Flujo B:** Filtrado del itinerario por el ID del motorista en la pantalla principal de la app | Si un motorista ve los paquetes de otro, habrá entregas cruzadas o perdidas. | **Unitaria** | Lógica de listas: "dada una lista de 10 paquetes mezclados, la función devuelve solo los 3 del ID 'Motorista 01'". |
| **Flujo C:** Sincronización de estados actualizados con la base de datos (Firebase) | El despachador no podría ver el progreso real de las entregas. | **Integración** | Verificar que el servicio de la aplicación y la base de datos se comuniquen correctamente entre sí. |

---

## II. Pruebas Manuales (Verificación Cruzada)
* **Qué se prueba a mano:** 
  * [ ] Diseño adaptable (*responsive*) en simuladores de celular.
  * [ ] Comportamiento visual de la interfaz (barra de progreso).
  * [ ] Funcionamiento de los filtros de búsqueda.
* **Quién lo hace:** Un integrante distinto al que hizo el código. **Nunca el autor del código.**

---

## III. Defectos Encontrados e Inmunización (Sprint 1)

| Defecto Detectado | Descripción / Impacto | Prueba o Práctica que lo impide |
| :--- | :--- | :--- |
| **Defecto 1: Dependencia de un entorno local** | Se utilizó un script local de Python (`pedidos.py`) como parche temporal para manejar la lógica y datos de prueba, haciendo que el sistema dependiera de una sola computadora y rompiendo el requisito de web desplegada en la nube. | Aplicar estrictamente el **Criterio 3 de la DoD** (integración y despliegue) + **Prueba de integración** que verifique lectura/escritura directa con Firebase y no con archivos locales. |
| **Defecto 2: Código inaccesible** | Se integró código (incluyendo fragmentos generados por IA) cuya lógica solo comprende quien lo hizo, trabando al equipo al requerir explicaciones adicionales para continuarlo. | Reforzar el **Criterio 1 de la DoD** mediante **Revisión por pares (*Code Review*)**: si el código no es legible por sí solo, no se aprueba el PR ni se integra a `main`. |

---