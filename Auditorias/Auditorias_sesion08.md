# Bitácora de Requerimientos y Auditoría IA — Sesión 08
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Respuestas Semánticas y Excepciones HTTP Personalizadas  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Nombre Completo]  
**Matrícula:** [No. de Control]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Lanzamiento manual de excepciones estructuradas  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> Al hacerlo a mano en `app_artesano.py`, tienes que lanzar `HTTPException` manualmente en cada validación (por ejemplo, checar `.strip()` para que no pasen textos vacíos y soltar un `400 Bad Request`). El detalle es que, si no configuras un manejador global, cada error devuelve el formato genérico de FastAPI (`{"detail": "..."}`) en vez de una estructura JSON uniforme propia de nuestra API, y si ocurre algún fallo inesperado fuera de esas validaciones, el servidor puede tronar con un `500` sin formato claro.


---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Manejador global de HTTPException y JSON response |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
- Crea un manejador global de excepciones con @app.exception_handler(HTTPException) que devuelva un JSONResponse con el mismo status_code y una estructura ordenada: status ("error") y un objeto error con codigo, mensaje y tipo ("ExcepcionSemantica").
- Define el modelo Pydantic PayloadRequest con el campo dato: str obligatorio.
- En POST /api/recurso, limpia el texto con .strip() y si queda vacío lanza HTTPException con código 400 Bad Request; si todo viene bien devuelve 200 OK con status "success" y el mensaje procesado.
Pásame puro código limpio en Python listo para guardar en app_ia.py, sin tanto rollo.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM

from fastapi import FastAPI, HTTPException, Request, status
from fastapi.responses import JSONResponse
from pydantic import BaseModel, Field

app = FastAPI(title="API Cientifico - Optimizado con Control Global")


# Modelo de datos de entrada
class PayloadRequest(BaseModel):
    dato: str = Field(..., description="El dato a procesar, no debe estar vacío")


# 1. Manejador Global de Excepciones HTTP para respuestas semánticas estandarizadas
@app.exception_handler(HTTPException)
def manejador_global_http_exception(request: Request, exc: HTTPException):
    return JSONResponse(
        status_code=exc.status_code,
        content={
            "status": "error",
            "error": {
                "codigo": exc.status_code,
                "mensaje": exc.detail,
                "tipo": "ExcepcionSemantica"
            }
        }
    )


# 2. Endpoint optimizado
@app.post("/api/recurso")
def procesar_recurso(payload: PayloadRequest):
    dato_limpio = payload.dato.strip()
    if not dato_limpio:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="El dato no puede estar vacío o contener solo espacios"
        )
    return {
        "status": "success",
        "mensaje": f"Procesado: {dato_limpio}"
    }
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de captura de errores sin crashing (HTTP 500)

* [x ] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [x ] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [x ] Encabezados `Content-Type: application/json` correctamente configurados.

### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> Al revisar app_ia.py, noté que el @app.exception_handler(HTTPException) captura bien las excepciones HTTP lanzadas en los endpoints (como el 400 Bad Request), pero por sí solo no atrapa errores de validación de esquema (RequestValidationError, que siguen devolviendo el formato por defecto de FastAPI en 422) ni excepciones generales no previstas (Exception), que podrían exponer trazas o devolver un 500 sin formato controlado. Además, en app_artesano.py la ruta tenía asteriscos extra (" */api/recurso* "), así que se dejó limpia como "/api/recurso" en app_ia.py asegurando respuestas JSON consistentes.

---
**Firma digital:** [AlexMora15]
