# Lab 1 — SAST con Semgrep

## Hallazgo 1 — Docker como root
- **Regla:** dockerfile.security.missing-user.missing-user  
- **Severidad:** ERROR  
- **Archivo / línea:** containers-example/Dockerfile:9  
- **Resumen:** No se especifica un usuario no-root; el contenedor corre como root, lo que aumenta el riesgo si hay compromiso.  
- **Mitigación:** Añadir un usuario no-root (`USER appuser`) al final del Dockerfile y usarlo en `CMD`/`ENTRYPOINT`.

---

## Hallazgo 2 — docker-compose sin `no-new-privileges`
- **Regla:** yaml.docker-compose.security.no-new-privileges.no-new-privileges  
- **Severidad:** WARNING  
- **Archivo / línea:** dast-example/docker-compose.yml:3  
- **Resumen:** El servicio `juice-shop` permite escalamiento de privilegios (setuid/setgid).  
- **Mitigación:** En el servicio, agregar:
  ```yaml
  security_opt:
    - no-new-privileges:true
  ```

---

## Hallazgo 3 — docker-compose con filesystem escribible
- **Regla:** yaml.docker-compose.security.writable-filesystem-service.writable-filesystem-service  
- **Severidad:** WARNING  
- **Archivo / línea:** dast-example/docker-compose.yml:3  
- **Resumen:** El servicio `juice-shop` corre con filesystem root escribible; permite descargar payloads o modificar archivos del contenedor.  
- **Mitigación:** Configurar `read_only: true` y usar `tmpfs` para archivos temporales.

---

## Hallazgo 4 — Express sin middleware CSRF
- **Regla:** javascript.express.security.audit.express-check-csurf-middleware-usage.express-check-csurf-middleware-usage  
- **Severidad:** INFO  
- **Archivo / línea:** sast-example/javascript/app.js:2  
- **Resumen:** No se detectó middleware CSRF (`csurf` o `csrf`) en la app de Express. Esto deja al sistema vulnerable a ataques CSRF.  
- **Mitigación:** Integrar un middleware CSRF y usar tokens en formularios o cookies.

---

## Hallazgo 5 — XSS por escritura directa en Express
- **Regla:** javascript.express.security.audit.xss.direct-response-write.direct-response-write  
- **Severidad:** WARNING  
- **Archivo / línea:** sast-example/javascript/app.js:9  
- **Resumen:** Se escribe directamente input del usuario en la respuesta, sin escape → posible XSS.  
- **Mitigación:** Usar `res.render()` o sanitizar input antes de enviarlo al cliente.

---

## Hallazgo 6 — SQL Injection en Django (cursor.execute)
- **Regla:** python.django.security.injection.sql.sql-injection-using-db-cursor-execute.sql-injection-db-cursor-execute  
- **Severidad:** WARNING  
- **Archivo / línea:** sast-example/python/app.py:8–13  
- **Resumen:** Input del usuario llega directo a `cursor.execute()`. Vulnerabilidad crítica de SQL Injection.  
- **Mitigación:** Usar ORM de Django (`Model.objects.filter(...)`) o parámetros en la query.

---

## Hallazgo 7 — SQL Injection en Django (concatenación de string)
- **Regla:** python.django.security.injection.tainted-sql-string.tainted-sql-string  
- **Severidad:** ERROR  
- **Archivo / línea:** sast-example/python/app.py:12  
- **Resumen:** Se detectó construcción manual de string SQL con input del usuario. Riesgo alto de SQL Injection.  
- **Mitigación:** Usar consultas parametrizadas o el ORM de Django en lugar de concatenar.

---

## Hallazgo 8 — SQL Injection en Flask (string SQL insegura)
- **Regla:** python.flask.security.injection.tainted-sql-string.tainted-sql-string  
- **Severidad:** ERROR  
- **Archivo / línea:** sast-example/python/app.py:12  
- **Resumen:** Igual que en Django: concatenación manual de SQL con input del usuario en una app Flask/SQLAlchemy.  
- **Mitigación:** Usar consultas preparadas (`text()` con parámetros) o el ORM de SQLAlchemy.

---

## Hallazgo 9 — SQL Injection en Python (query formateada)
- **Regla:** python.lang.security.audit.formatted-sql-query.formatted-sql-query  
- **Severidad:** WARNING  
- **Archivo / línea:** sast-example/python/app.py:13  
- **Resumen:** Posible query SQL construida con formato de string. Esto permite inyección SQL si input no está sanitizado.  
- **Mitigación:** Usar consultas parametrizadas (placeholders `?` o `:param`).

---

## Hallazgo 10 — SQL Injection en SQLAlchemy (raw query)
- **Regla:** python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query  
- **Severidad:** ERROR  
- **Archivo / línea:** sast-example/python/app.py:13  
- **Resumen:** Se ejecuta query SQL cruda con input concatenado en SQLAlchemy. Riesgo crítico de SQL Injection.  
- **Mitigación:** Usar `text()` con parámetros o preferir el ORM.

---

## Hallazgo 11 — Flask expuesto en 0.0.0.0
- **Regla:** python.flask.security.audit.app-run-param-config.avoid_app_run_with_bad_host  
- **Severidad:** WARNING  
- **Archivo / línea:** sast-example/python/app.py:19  
- **Resumen:** Flask corre con `host="0.0.0.0"`, exponiendo la app públicamente.  
- **Mitigación:** En desarrollo, usar `127.0.0.1`; en producción, usar WSGI (gunicorn/uwsgi) detrás de un proxy y controlar accesos.

---

# Comando usado para el análisis
```bash
semgrep --config=auto --json . > semgrep-results.json
```

# Consejos de filtrado
- Para reducir falsos positivos:
  ```bash
  semgrep --config=auto --exclude node_modules --exclude dist .
  ```
- Para repos grandes:
  ```bash
  semgrep --config=auto src/
  ```
- Para CI/CD:
  ```bash
  semgrep --config p/ci .
  ```
