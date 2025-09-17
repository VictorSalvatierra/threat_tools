# DevSecOps Labs

Este repositorio contiene ejemplos vulnerables para practicar **SAST, DAST, SCA y seguridad en contenedores** en el módulo de *DevSecOps Essentials*.

## 📌 Estructura
- `sast-example/` → Código vulnerable para pruebas con **Semgrep, SonarQube, Bandit**.
- `sca-example/` → Dependencias intencionalmente vulnerables para usar con **Snyk, Dependabot, npm audit**.
- `dast-example/` → Levanta **OWASP Juice Shop** con Docker para ejecutar scans con **OWASP ZAP**.
- `containers-example/` → Dockerfile con malas prácticas para analizar con **Trivy**.
- `reports-template/` → Plantillas para que los estudiantes entreguen resultados.

## 🚀 Instrucciones rápidas
1. Clonar repo (si lo subes a GitHub) o descargar el ZIP.
2. Seguir instrucciones de cada carpeta para ejecutar los labs.
3. Guardar tus resultados en `reports-template/`.

## 📝 Notas
- Este repo es **deliberadamente vulnerable**. No usar en producción.
- Usar únicamente en entornos de laboratorio o académicos.

# Threat Tools - Resultados de Análisis SAST con Semgrep

Este repositorio contiene los resultados del **Lab 1 — SAST con Semgrep**.

## Pasos realizados

1. Se clonó el repositorio base con ejemplos de contenedores, SAST y DAST.
2. Se instaló/ejecutó **Semgrep** usando la configuración automática de reglas.
   ```bash
   semgrep --config=auto --json . > semgrep-results.json
   ```
3. Se revisaron los hallazgos y se documentaron en el archivo `lab1-resumen.md`.

## Archivos principales

- **semgrep-results.json** → archivo JSON con todos los hallazgos detectados por Semgrep.  
- **lab1-resumen.md** → documento en Markdown con el resumen organizado de los 11 hallazgos, su severidad, ubicación y propuestas de mitigación.  
- **lab1-resumen.pdf** → versión en PDF del informe de hallazgos, lista para entregar.  

## Hallazgos destacados

- Contenedores ejecutándose como root.  
- Configuración insegura en `docker-compose.yml`.  
- Vulnerabilidades de **SQL Injection** en distintos frameworks (Django, Flask, SQLAlchemy).  
- Falta de middleware CSRF en Express y riesgo de XSS.  
- Exposición de Flask en `0.0.0.0` sin protección.

## Próximos pasos

- Aplicar las mitigaciones propuestas en cada hallazgo.  
- Integrar **Semgrep** en un pipeline de CI/CD para ejecutar los análisis de forma automática.  
- Filtrar falsos positivos usando reglas específicas o exclusiones de archivos.

---

_Proyecto elaborado como parte del laboratorio de seguridad (DevSecOps)._  
