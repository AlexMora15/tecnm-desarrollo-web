# Bitácora de Requerimientos y Auditoría IA — Sesión 01
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Encuadre, Diagnóstico HTTP y Servidor en Colab  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Nombre Completo]  
**Matrícula:** [No. de Control]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Procesamiento manual de JSON de petición sin IA  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Contrato OpenAPI básico para endpoints POST |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]

```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
from fastapi import FastAPI, HTTPException, Request, status
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse
from pydantic import BaseModel, EmailStr, Field

app = FastAPI(
    title="API Diagnóstico HTTP - Sesión 01",
    version="1.0.0",
)

# --- Esquemas Pydantic (DTOs) ---
class RegistroEntrada(BaseModel):
    nombre: str = Field(..., min_length=3, max_length=80, description="Nombre completo")
    matricula: str = Field(..., pattern=r"^[A-Z0-9]{8,10}$", description="No. de Control")
    correo: EmailStr

class RegistroSalida(BaseModel):
    mensaje: str
    datos: RegistroEntrada

# --- Manejadores de Errores Semánticos ---
@app.exception_handler(RequestValidationError)
async def validation_exception_handler(request: Request, exc: RequestValidationError):
    # Distingue JSON sintácticamente inválido (400) de errores de tipo/regla (422)
    for error in exc.errors():
        if error.get("type") == "json_invalid":
            return JSONResponse(
                status_code=status.HTTP_400_BAD_REQUEST,
                content={"error": "JSON malformado en el cuerpo de la petición"},
            )
    return JSONResponse(
        status_code=status.HTTP_422_UNPROCESSABLE_ENTITY,
        content={"error": "Error de validación en los campos", "detalles": exc.errors()},
    )

@app.exception_handler(Exception)
async def global_exception_handler(request: Request, exc: Exception):
    # Evita filtrar trazas internas (stack traces) en errores no controlados
    return JSONResponse(
        status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
        content={"error": "Error interno controlado del servidor"},
    )

# --- Endpoint POST ---
@app.post(
    "/api/v1/registros",
    response_model=RegistroSalida,
    status_code=status.HTTP_201_CREATED,
)
async def crear_registro(payload: RegistroEntrada):
    if payload.matricula == "00000000":
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="La matrícula reservada no puede registrarse.",
        )

    return RegistroSalida(
        mensaje="Registro procesado correctamente",
        datos=payload,
    )
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de códigos de estado HTTP 200, 400 y 422

* [ ] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [ ] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [ ] Encabezados `Content-Type: application/json` correctamente configurados.

### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> 

---
**Firma digital:** [Usuario de GitHub]
