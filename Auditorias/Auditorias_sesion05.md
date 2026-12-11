# Bitácora de Requerimientos y Auditoría IA — Sesión 05
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Pydantic v2 / DTOs en PHP y Tipado Estático  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Nombre Completo]  
**Matrícula:** [No. de Control]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* DTO manual con validación de tipos primitivos  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
Al construir el `ManualDTO` a mano en `app_artesano.py`, lo más latoso fue tener que revisar cada campo uno por uno con `isinstance()` y lanzar manualmente las excepciones HTTP `422` cuando algo no cuadraba. En Python pasa un detalle tramposo: `bool` hereda de `int`, así que si alguien manda `"cantidad": true`, `isinstance(True, int)` da `True` a menos que lo bloquees explícitamente con `isinstance(cantidad, bool)`. Además, hay que cachar a mano si el JSON viene malformado (`400 Bad Request`) y verificar que el payload sea un diccionario y no una lista o un texto suelto.
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Esquema Pydantic v2 con validadores personalizados |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
con mi práctica de programación web usando FastAPI y Pydantic v2 para validar datos de forma estricta en POST /api/recurso.
Necesito que hagas un esquema llamado RecursoSchema con estas reglas:
- Usa tipos estrictos de Pydantic v2 (StrictStr y StrictInt) para que no acepte coerción automática (por ejemplo, que rechace "5" como texto o true como entero con error 422).
- El campo dato debe ser texto obligatorio con mínimo 1 carácter y un @field_validator que limpie espacios y rechace cadenas vacías o de puros espacios.
- El campo cantidad debe ser entero estricto mayor que 0, con valor por defecto 1.
- Si todo pasa bien, que regrese 200 OK con el mensaje procesado y la cantidad; si falla algún tipo o regla, que devuelva 422 automáticamente.
Pásame puro código limpio en Python listo para guardar en app_ia.py, sin explicaciones largas.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
from fastapi import FastAPI
from pydantic import BaseModel, Field, StrictInt, StrictStr, field_validator

app = FastAPI(title="API Cientifico - Pydantic v2")


class RecursoSchema(BaseModel):
    dato: StrictStr = Field(..., min_length=1)
    cantidad: StrictInt = Field(default=1, gt=0)

    @field_validator("dato")
    @classmethod
    def validar_dato_no_vacio(cls, v: str) -> str:
        if not v.strip():
            raise ValueError("El campo 'dato' no puede contener solo espacios")
        return v.strip()


@app.post("/api/recurso")
def procesar_recurso(payload: RecursoSchema):
    return {
        "status": "success",
        "mensaje": f"Procesado: {payload.dato}",
        "cantidad": payload.cantidad
    }
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de tipos incompatibles y coerción

* [x ] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [ x] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [x ] Encabezados `Content-Type: application/json` correctamente configurados.
* === AUDITORIA CRITICA WEB: SESION 05 ===

Respuesta exitosa: HTTP 200 - {'status': 'success', 'mensaje': 'Procesado: Prueba Test Harness', 'cantidad': 5}
Respuesta error validación: HTTP 422 - {'detail': "El campo 'dato' debe ser una cadena (str) no vacía"}

PASO ✅ - Test Harness HTTP ejecutado con éxito total.
/content/app_artesano.py:37: StarletteDeprecationWarning: 'HTTP_422_UNPROCESSABLE_ENTITY' is deprecated. Use 'HTTP_422_UNPROCESSABLE_CONTENT' instead.
  dto = ManualDTO(body)


### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> Al probar la API, noté que si dejas `str` e `int` normales, Pydantic convierte solo los datos (por ejemplo, acepta `"5"` en vez de mandar error `422`) y deja pasar textos con puros espacios (`"   "`). Lo arreglé cambiando los tipos a `StrictStr` y `StrictInt`, poniendo `gt=0` en la cantidad y agregando un `@field_validator` con `.strip()` para que rechace datos vacíos o de otro tipo con `422`.

---
**Firma digital:** [AlexMora15]
