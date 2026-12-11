# Bitácora de Requerimientos y Auditoría IA — Sesión 27
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Blindaje OWASP: Prevención Total de SQL Injection (SQLi)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Demostración de vulnerabilidad SQLi en consulta cruda  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> La principal dificultad fue entender cómo se construía la consulta SQL de forma manual usando los datos que manda el usuario. Al principio pensé que solo se estaba mostrando un texto, pero después entendí que concatenar directamente el valor recibido puede provocar vulnerabilidades de SQL Injection. También tuve que revisar que el campo no estuviera vacío para evitar errores al procesar la petición.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Consultas parametrizadas obligatorias y ORM seguro |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Actúa como un arquitecto de software especializado en APIs REST con FastAPI.
Genera una versión segura de la API que evite ataques de SQL Injection utilizando
consultas parametrizadas. Implementa validación de datos con Pydantic, manejo
adecuado de errores HTTP y buenas prácticas de seguridad. Devuelve únicamente
el código fuente necesario para la solución.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
cursor.execute(
    "SELECT ?",
    (payload.dato,)
)
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Auditoría con payloads de inyección SQL destructivos

* [x ] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [x ] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [x ] Encabezados `Content-Type: application/json` correctamente configurados.

### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> Durante la revisión observé que la versión vulnerable construía la consulta SQL mediante concatenación de cadenas, permitiendo posibles ataques de SQL Injection. La corrección consistió en utilizar consultas parametrizadas para que los datos enviados por el usuario fueran tratados como información y no como parte de la instrucción SQL. Además, se mantuvo el manejo de errores para evitar respuestas inesperadas del servidor.

---
**Firma digital:** [AlexMora15]
