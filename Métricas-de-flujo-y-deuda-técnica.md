# Métricas de Flujo, DevOps y Gestión de Deuda Técnica
**Equipo:** Los Linuxeros

---

## 1. Métricas de Velocidad y Flujo por Sprint
*Nota: Solo se contabilizan en la velocidad las Historias de Usuario que cumplieron el 100 % de la Definition of Done (DoD) al cierre del viernes.*

| Sprint | Historias Comprometidas | Historias Terminadas (100% DoD) | Velocidad (Clima de Ayer) | Tiempo de Ciclo Promedio (Días) |
| :--- | :---: | :---: | :---: | :---: |
| **Sprint 0** | Esqueleto Caminante | Esqueleto desplegado | Base | ~2 días |
| **Sprint 1** | `HU-3`, `HU-4`, `HU-5` | [Ej. 3 de 3] | [X] historias / pts | [X] días |
| **Sprint 2** | `HU-6`, `HU-7`, `HU-8` | [Ej. 3 de 3] | [X] historias / pts | [X] días |
| **Sprint 3** | [HUs del Sprint 3] | [Ej. X de Y] | [X] historias / pts | [X] días |
| **Sprint 4** | `HU-1`, `HU-11`, `HU-12` + Deuda | [Ej. X de Y] | [X] historias / pts | [X] días |

---

## 2. Métricas DORA (Integración y Despliegue Continuo)
Evolución operativa del equipo tras implementar el pipeline `.github/workflows/ci.yml` y el despliegue automático hacia **Firebase Hosting**:

| Métrica DORA | Antes (Sprint 1) | Después de CI/CD (Sprints 2 al 5) |
| :--- | :--- | :--- |
| **Frecuencia de despliegue** | Manual e irregular (dependía de ejecutar scripts locales como `pedidos.py`). | Automática en cada *Pull Request* aprobado e integrado a la rama `main`. |
| **Tiempo de entrega (Lead Time)** | Horas o días entre terminar el código y publicarlo. | Minutos (lo que tarda el job de `build`, `test` y `deploy` en GitHub Actions). |
| **Tiempo de recuperación** | Incierto (requería corrección manual). | Menos de 5 minutos mediante *revert* del commit/PR en GitHub o rollback en Firebase Hosting. |
| **Tasa de fallos de cambio** | Alta por acoplamiento de nombres de campos y falta de pruebas previas. | Baja: las pruebas unitarias y de integración de los Flujos Críticos (A, B, C y D) bloquean el despliegue si algo se rompe. |

---

## 3. Gestión de Deuda Técnica (Taller Sesión 23)

### A. Inventario: Deuda vs. Desorden
| # | Qué encontramos y dónde (archivo o zona) | ¿Deuda o desorden? | Si es deuda: ¿qué tipo? |
| :---: | :--- | :---: | :--- |
| **1** | Punto de mayor acoplamiento en la colección `pedidos` en Firebase, consumida directamente por la app móvil y el panel web. | **Deuda** | Deliberada y prudente (se forzó por criterios del DoD para sacar adelante los Sprints iniciales). |
| **2** | Ingesta de pedidos de Siman (`HU-1`) escribiendo directamente en Firebase (riesgo de puerta de una vía). | **Deuda** | Accidental y prudente (no había información suficiente sobre cómo Siman mandaría los datos). |
| **3** | Valores repetidos a mano ("strings mágicos") para estados: `"pendiente"`, `"fallido"` y `"entregado"`, repartidos entre web, móvil y `firestore.rules`. | **Desorden** | N/A |
| **4** | Lógica de negocio mezclada con manipulación de UI dentro de archivos monolíticos en `Sprint 1/static/js/app.js` y `styles.css`. | **Desorden** | N/A |
| **5** | Compresión y subida de imágenes (`HU-8`) acoplada fuertemente a la API nativa del teléfono y Firebase Storage en el mismo flujo. | **Deuda** | Deliberada y prudente (se aceptó para no saturar datos móviles y entregar el hito rápido). |

### B. Evaluación de Costos e Intereses
| # | ¿Cada cuánto nos cobra? | Costo de pagarla | Decisión tomada |
| :---: | :--- | :--- | :--- |
| **1** | **Alto:** Un cambio mínimo rompe los contadores web y el itinerario móvil al mismo tiempo. | **Caro:** Semanas (reescribir hacia API o BD relacional). | **Aceptar:** Se documenta en ADR-0004 y se mantiene sincronizado. |
| **2** | **Alto:** Decisión crítica de cara al Sprint 4 que puede corromper datos si cambia el payload externo. | **Medio:** ~6-8 horas (construir capa intermedia). | **Pagar ya:** Entra al Sprint 4 para aislar el sistema de Siman. |
| **3** | **Medio:** Se tocan los estados constantemente en cada nueva HU. | **Barato:** ~1-2 horas (centralizar constantes globales). | **Pagar ya:** Se ataca en el Sprint 4 para evitar errores de tipeo. |
| **4** | **Bajo:** El código de la vista del Sprint 1 rara vez se reestructurará profundamente. | **Caro:** ~8-10 horas (reescribir toda la UI). | **Aceptar:** Se queda como está. |
| **5** | **Bajo:** La lógica de cámara y Storage está aislada y funciona sin cobrar interés diario. | **Medio:** ~5 horas (abstraer capas). | **Aceptar:** No cobra intereses altos; solo se revisa si sobra tiempo. |

### C. Plan de Pago Ejecutado (Incorporado al Sprint 4)
| Tarjeta creada en el tablero | ¿Qué mejora concretamente? | Horas estimadas |
| :--- | :--- | :---: |
| **Capa de aislamiento (Cloud Function) para ingesta (`HU-1`)** | Crea una pieza intermedia que recibe el payload de Siman y protege la BD de Firebase de inyecciones directas o cambios de formato. | 8 horas |
| **Refactorización de estados mágicos** | Centraliza `"pendiente"`, `"fallido"` y `"entregado"` en constantes compartidas, evitando que un error de tipeo rompa consultas web o móviles. | 2 horas |

---

## 4. Registro de Decisiones de Arquitectura (ADRs)

### ADR-0004: Aceptación de acoplamiento directo entre aplicaciones cliente y Firebase
* **Contexto:** El equipo definió usar Firebase como Backend directo (`ADR-0001`) para satisfacer la DoD rápidamente. Esto generó que tanto la app móvil como el panel web estén rígidamente amarrados al documento `pedidos` en Firebase. Si cambia el nombre de un campo o estado, se rompe la lista móvil y los contadores web simultáneamente.
* **Decisión:** Aceptamos el riesgo del alto acoplamiento en la colección `pedidos` para lecturas y escrituras internas (despachadores y motoristas). Decidimos **no** refactorizar para agregar una API intermedia general, asumiendo la deuda técnica de mantener los componentes sincronizados mediante documentación de campos en la DoD.
* **Consecuencias:**
  * *Negativas:* Obliga a tocar simultáneamente web, móvil y reglas de BD ante cambios de esquema.
  * *Positivas:* Evita semanas de reescritura de autenticación y *listeners*, garantizando llegar con el producto funcional desplegado a la Feria de Producto del 6 de noviembre.