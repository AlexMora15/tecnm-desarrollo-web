# Bitácora de Requerimientos y Auditoría IA — Sesión 09
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Middleware Web, Intercepción y Logging de Transacciones  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Nombre Completo]  
**Matrícula:** [No. de Control]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Middleware manual de tiempo de respuesta (X-Process-Time)  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
>.Al hacerlo a mano sin middleware global, tendrías que medir el tiempo con time.time(), sacar la IP y el User-Agent, e inyectar el header X-Process-Time usando un Response manual en cada ruta por separado, lo que vuelve el código repetitivo y fácil de romper.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Interceptor de peticiones y auditoría de IP/User-Agent |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Oye IA, ayúdame con mi práctica en FastAPI para crear un middleware HTTP que intercepte todas las peticiones y registre logs con logging ("Auditor-API").
Debe sacar la IP del cliente, el user-agent, el método y la ruta, medir cuánto tarda la petición e inyectar el header X-Process-Time en la respuesta. Agrega también POST /api/recurso con PayloadRequest que valide que dato no esté vacío (error 400). Pásame solo código limpio en Python para app_ia.py.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
Al revisar app_ia.py, la ruta tenía asteriscos extra (" */api/recurso* ") en vez de "/api/recurso". Además, detrás de un proxy request.client.host solo muestra la IP interna en lugar de revisar X-Forwarded-For, y loguear el User-Agent sin limpiarlo puede permitir inyección de saltos de línea en los logs. Se limpió la ruta a "/api/recurso" y se verificó que X-Process-Time se agregue siempre en la respuesta.
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de inyección de encabezados de rastreo

* [x ] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [x ] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [x ] Encabezados `Content-Type: application/json` correctamente configurados.

### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> Al revisar app_ia.py en el cuaderno, la ruta del endpoint se había generado con asteriscos extra (" */api/recurso* "), lo que hacía que no coincidiera con /api/recurso. Además, en producción si el servidor corre detrás de un proxy o balanceador, request.client.host solo ve la IP local del proxy en lugar de revisar X-Forwarded-For, y si se loguea el User-Agent sin sanitizar saltos de línea puede prestarse a inyección de logs (log injection). Se corrigió la ruta a "/api/recurso" y se validó que el middleware inyecte siempre X-Process-Time incluso en respuestas de error.

---
**Firma digital:** [AlexMora15]
