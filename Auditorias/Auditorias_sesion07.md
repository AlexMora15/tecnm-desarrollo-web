# Bitácora de Requerimientos y Auditoría IA — Sesión 07
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Especificación OpenAPI (Swagger) y ReDoc  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Nombre Completo]  
**Matrícula:** [No. de Control]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Anotación manual de metadata de endpoints  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> Cuando lo hice a mano en `app_artesano.py`, lo más pesado fue tener que escribir toda la documentación a mano dentro de los decoradores y los `Field` (título, descripción, `summary`, ejemplos de cada campo y la descripción del `Body`) para que la interfaz de Swagger no saliera vacía. Además, sin modelos separados para las respuestas y los errores, Swagger solo te muestra la respuesta `200` por defecto y no documenta bien qué pasa cuando mandas un dato vacío (`400`) o un tipo inválido (`422`), ni valida solo los espacios en blanco si no pones el `if` con `.strip()`.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Contrato Swagger/OpenAPI v3.1 interactivo |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Haz el código completo con estas reglas:
- Configura FastAPI con título, descripción y versión claros para que salgan en /docs y /redoc.
- Crea modelos Pydantic bien documentados con Field y ejemplos: PayloadRequest (dato con min_length=1 y max_length=100), ResponseSuccess (status y mensaje) y ResponseError (detail).
- En el decorador @app.post("/api/recurso") pon summary, description, response_model=ResponseSuccess y el diccionario responses documentando los errores 400 y 422.
- Limpia el texto con .strip() y si queda vacío lanza error 400 Bad Request; si todo sale bien devuelve ResponseSuccess con código 200.
Pásame puro código limpio en Python listo para guardar en app_ia.py, sin tanto rollo.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
from fastapi import FastAPI, HTTPException, status, Body
from pydantic import BaseModel, Field

app = FastAPI(
    title="API Científico (Optimizada)",
    description="API robusta y auto-documentada utilizando el estándar OpenAPI v3.1",
    version="1.1.0"
)


class PayloadRequest(BaseModel):
    dato: str = Field(
        ...,
        min_length=1,
        max_length=100,
        description="El dato o texto de entrada que procesará el servidor. No puede estar vacío ni contener solo espacios.",
        example="Texto de ejemplo para análisis"
    )


class ResponseSuccess(BaseModel):
    status: str = Field("success", description="Estado de la transacción")
    mensaje: str = Field(..., description="Mensaje detallado con la confirmación del procesamiento")


class ResponseError(BaseModel):
    detail: str = Field(..., description="Detalle descriptivo del error ocurrido")


@app.post(
    "/api/recurso",
    status_code=status.HTTP_200_OK,
    response_model=ResponseSuccess,
    responses={
        status.HTTP_400_BAD_REQUEST: {"model": ResponseError, "description": "Entrada inválida o vacía"},
        status.HTTP_422_UNPROCESSABLE_ENTITY: {"description": "Error de validación de esquema"}
    },
    summary="Procesar Recurso con Validación Avanzada",
    description="Valida el payload de entrada, procesa el texto eliminando espacios en blanco innecesarios y retorna un resultado estructurado."
)
def procesar_recurso(payload: PayloadRequest = Body(..., description="Estructura de entrada obligatoria con el dato a validar")):
    clean_dato = payload.dato.strip()
    if not clean_dato:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="El dato proporcionado no puede ser un campo vacío."
        )
    return ResponseSuccess(
        status="success",
        mensaje=f"Procesado correctamente: {clean_dato}"
    )
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Verificación de renderizado de interfaz Swagger UI

* [x ] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [ x] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [x ] Encabezados `Content-Type: application/json` correctamente configurados.
* === AUDITORIA CRITICA WEB: SESION 07 ===

Respuesta Servidor: HTTP 200 - {'status': 'success', 'mensaje': 'Procesado: Prueba Test Harness'}
PASO ✅ - Test Harness HTTP ejecutado con exito.


### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> Al revisar app_ia.py, la ruta se había generado con asteriscos extra (" */api/recurso* ") y en Pydantic v2 el parámetro example dentro de Field marca aviso de deprecación frente a json_schema_extra. Además, si no defines response_model ni el diccionario responses para 400 y 422, Swagger oculta los esquemas reales de error y no limita el tamaño máximo del texto (max_length=100). Se limpió la ruta a "/api/recurso" y se dejaron explícitos los modelos ResponseSuccess, ResponseError y las respuestas documentadas para que el contrato OpenAPI (/openapi.json y /docs) quede completo.

---
**Firma digital:** [AlexMora15]
