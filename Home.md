# Sistema de Delivery - Almacenes SIMAN
**Equipo:** Los Linuxeros

## Enlaces de transparencia
* **Aplicación desplegada (Producción):** https://trazzasv.web.app/
* **Tablero del Equipo (4 columnas):** https://canva.link/kjxqsecwxfnc36f
* **Pipeline CI/CD (GitHub Actions):** https://github.com/joeeliaas-dev/Sistema_Delivery_AlmacenesSIMAN/actions

---

## Responsabilidades del Scrum Team
*(Sin jerarquías internas)*
* **Product Owner:** Andrea Torres — Maximiza el valor y ordena el Product Backlog.
* **Scrum Master:** Joel Elías — Cuida la efectividad del marco y remueve impedimentos.
* **QA:** Cristián González - Revisa y se asegura de la calidad
* **Developers:** Andres Sura y Jonathan López — Deciden cuánto trabajo entra al sprint y cómo construirlo técnicamente.

---

## Definition of Done (DoD) del equipo
Ninguna historia pasa a la columna **Listo** ni se presenta en la *Sprint Review* si no cumple el 100% de estos criterios verificables por alguien distinto al autor:
1. El código está integrado en la rama `main` mediante un *Pull Request* (PR).
2. El PR fue revisado y aprobado por al menos otro integrante del equipo (*Code Review*).
3. Existen pruebas automatizadas para la lógica principal y el pipeline de GitHub Actions (`.github/workflows/ci.yml`) pasa en **verde**.
4. Todos los criterios de aceptación (3 a 5 por historia) se cumplen sin ambigüedades.
5. El incremento está desplegado en el ambiente público y funciona ahí (no solo en la máquina local).