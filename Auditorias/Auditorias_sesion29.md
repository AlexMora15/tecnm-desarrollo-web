# Bitácora de Requerimientos y Auditoría IA — Sesión 29
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Protección Anti-CSRF y Cookies HttpOnly / SameSite  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Manejador de tokens CSRF en formularios  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> La principal dificultad fue entender cómo validar manualmente un token CSRF y verificar que coincidiera con el valor esperado. También fue necesario controlar los casos en que el token no se enviaba o era incorrecto.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Configuración de Cookies seguras Secure; HttpOnly; SameSite=Lax |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Actúa como un arquitecto de software especializado en seguridad web y APIs REST.

Genera una implementación en FastAPI que proteja formularios mediante validación de tokens CSRF y configure cookies seguras utilizando los atributos Secure, HttpOnly y SameSite=Lax. Incluye validación de datos, manejo de errores HTTP y devuelve únicamente el código necesario.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
response.set_cookie(
    key="session",
    value="token_seguro",
    httponly=True,
    secure=True,
    samesite="lax"
)
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de falsificación de peticiones entre sitios

* [x ] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [ x] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [x ] Encabezados `Content-Type: application/json` correctamente configurados.

  === AUDITORIA CRITICA WEB: SESION 29 ===

[✅] Respuestas semánticas correctas (200 OK, 400 Bad Request, 422 Unprocessable).
[✅] Sin errores HTTP 500 no capturados y petición entre sitios rechazada (403 Forbidden).
[✅] Encabezados Content-Type: application/json correctamente configurados.

PASO ✅ - Auditoría Sesión 29 ejecutada con éxito.


### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> La versión inicial no validaba adecuadamente el token CSRF ni utilizaba cookies con atributos de seguridad. La corrección consistió en verificar el token recibido y configurar las cookies con las opciones HttpOnly, Secure y SameSite=Lax para reducir el riesgo de ataques CSRF.

---
**Firma digital:** [AlexMora15]
