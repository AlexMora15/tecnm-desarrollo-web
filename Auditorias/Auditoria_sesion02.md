# Bitácora de Requerimientos y Auditoría IA — Sesión 02
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Gestión en GitHub Web y Métodos HTTP (GET, POST, PUT, DELETE)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Nombre Completo]  
**Matrícula:** [No. de Control]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Enrutamiento manual por verbo HTTP  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Especificación semántica de verbos e idempotencia |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Oye IA, ayúdame con mi tarea de programación web usando FastAPI y Pydantic para la ruta /api/recurso.
Haz que soporte GET, POST, PUT y DELETE bien hechos:
- Con GET que regrese el recurso y su versión.
- Con POST que guarde un dato (sin dejar pasar textos vacíos o puros espacios, dando error 400 si viene vacío), sume 1 a la versión y devuelva código 201.
- Con PUT que actualice el dato sin subir la versión (para que sea idempotente) y también rechace si viene vacío.
- Con DELETE que borre el dato y confirme.
- Si mandan un método que no es ese, como PATCH, que dé error 405.
Pásame solo el código en Python limpio y listo para pegar en app_ia.py, sin tanto rollo.

```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
```python
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel

app = FastAPI(title="API Cientifico")


class PayloadRequest(BaseModel):
    dato: str


recurso = {"dato": "inicial", "version": 1}


@app.get("/api/recurso")
def leer_recurso():
    return {"status": "success", "metodo": "GET", "recurso": recurso}


@app.post("/api/recurso", status_code=status.HTTP_201_CREATED)
def crear_recurso(payload: PayloadRequest):
    if not payload.dato.strip():
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST, detail="Dato vacio"
        )
    recurso["dato"] = payload.dato.strip()
    recurso["version"] += 1
    return {
        "status": "success",
        "metodo": "POST",
        "mensaje": f"Procesado: {recurso['dato']}",
        "version": recurso["version"],
    }


@app.put("/api/recurso")
def actualizar_recurso(payload: PayloadRequest):
    if not payload.dato.strip():
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST, detail="Dato vacio"
        )
    recurso["dato"] = payload.dato.strip()
    return {
        "status": "success",
        "metodo": "PUT",
        "mensaje": f"Actualizado: {recurso['dato']}",
        "version": recurso["version"],
    }


@app.delete("/api/recurso")
def borrar_recurso():
    recurso["dato"] = ""
    return {"status": "success", "metodo": "DELETE", "mensaje": "Recurso eliminado"}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de métodos no permitidos (HTTP 405)


=== AUDITORIA CRITICA WEB: SESION 02 ===

POST /api/recurso: HTTP 200 - {'status': 'success', 'metodo': 'POST', 'mensaje': 'Procesado: Prueba Test Harness'}
GET /api/recurso:  HTTP 200 - {'status': 'success', 'metodo': 'GET', 'recurso': {'dato': 'Prueba Test Harness'}}
DELETE /api/recurso: HTTP 200 - {'status': 'success', 'metodo': 'DELETE', 'mensaje': 'Recurso eliminado'}
PATCH /api/recurso: HTTP 405 - {'detail': 'Metodo PATCH no permitido'}

PASO ✅ - ¡Todas las pruebas del Test Harness (incluyendo HTTP 405) pasaron con éxito!


### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> 

---
**Firma digital:** [AlexMora15]
