# Bitácora de Requerimientos y Auditoría IA — Sesión 26
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Transacciones ACID, Aislamiento y Rollback  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Bloque try/except con rollback() explicito  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> La principal dificultad fue garantizar la consistencia de los datos cuando ocurría una excepción durante una operación intermedia. Fue necesario crear manualmente una copia de respaldo del estado actual de la colección (snapshot o respaldo) y restaurarla dentro del bloque except para simular un rollback. Además, se tuvo que validar que el campo dato no estuviera vacío y devolver respuestas HTTP apropiadas sin provocar errores internos no controlados.



---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Manejador transaccional con nivel de aislamiento serializable |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Actúa como un arquitecto de software senior especializado en FastAPI,
transacciones ACID y seguridad web.

Diseña un endpoint POST /api/recurso que reciba un DTO Pydantic con el
campo "dato".

Requisitos:
- Validar que el dato no esté vacío.
- Simular una transacción con aislamiento serializable.
- Utilizar Lock para evitar condiciones de carrera.
- Implementar snapshot y rollback automático ante errores.
- Simular una falla cuando el valor recibido sea "error".
- Responder con códigos HTTP semánticos.
- Devolver JSON en todas las respuestas.
- Evitar errores HTTP 500 no controlados.
- Generar código limpio y modular.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from threading import Lock

app = FastAPI(title="API IA")

datos = []
lock = Lock()

class PayloadRequest(BaseModel):
    dato: str

@app.post("/api/recurso")
def procesar_recurso(payload: PayloadRequest):

    if not payload.dato.strip():
        raise HTTPException(
            status_code=400,
            detail="Dato vacio"
        )

    with lock:
        snapshot = datos.copy()

        try:
            datos.append(payload.dato)

            if payload.dato.lower() == "error":
                raise RuntimeError(
                    "Fallo transaccional simulado"
                )

            datos.append("commit")

            return {
                "status": "success",
                "datos": datos
            }

        except Exception as e:
            datos.clear()
            datos.extend(snapshot)

            raise HTTPException(
                status_code=500,
                detail=f"Rollback aplicado: {e}"
            )
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de aborto por falla intermedia y consistencia

* [ x] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [ x] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [ x] Encabezados `Content-Type: application/json` correctamente configurados.

### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> La implementación propuesta devolvía deliberadamente un código 500 Internal Server Error cuando ocurría una falla transaccional simulada. Desde una perspectiva REST, esta respuesta puede considerarse poco precisa porque el error fue provocado y controlado por la aplicación. Como mejora, se podría devolver un código 409 Conflict o 422 Unprocessable Entity, manteniendo el rollback y evitando clasificar el evento como una falla interna del servidor. También se verificó que la validación de Pydantic generara correctamente respuestas 422 ante solicitudes mal formadas.

---
**Firma digital:** [AlexMora15]
