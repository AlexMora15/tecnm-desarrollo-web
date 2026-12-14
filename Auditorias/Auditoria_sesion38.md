# Bitácora de Requerimientos y Auditoría IA — Sesión 38
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Tareas en Segundo Plano (Background Tasks) Asíncronas  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Procesamiento diferido manual en hilo secundario  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> acerlo a mano está medio latoso porque si mandas cadenas con puros espacios ("   ") Pydantic las toma como texto válido y toca checarlas con .strip(), además de manejar hilos manualmente sin bloquear la respuesta HTTP ni armar tanto código repetitivo.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Background Tasks de FastAPI para envío de emails/procesamiento |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Actúa como un arquitecto de software senior especialista en APIs RESTful y Seguridad Web en FastAPI (Python 3.10+).
Crea un endpoint POST /api/recurso que reciba un payload JSON validado con Pydantic (campo `dato: str`), rechace datos vacíos o solo con espacios usando HTTP 400 Bad Request, registre una tarea diferida con `BackgroundTasks` para que corra después sin bloquear el hilo principal, y responda de inmediato con HTTP 202 Accepted.
Devuelve solo código modular, el esquema Pydantic y los códigos HTTP semánticos.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
import time
from fastapi import FastAPI, BackgroundTasks, status, HTTPException
from pydantic import BaseModel

app = FastAPI(title="API Cientifico - Background Tasks")

class PayloadRequest(BaseModel):
    dato: str

def simular_procesamiento_largo(dato: str):
    time.sleep(3)
    print(f"[BACKGROUND] Procesamiento completado para: {dato}")

@app.post("/api/recurso", status_code=status.HTTP_202_ACCEPTED)
def procesar_recurso(payload: PayloadRequest, background_tasks: BackgroundTasks):
    if not payload.dato.strip():
        raise HTTPException(status_code=status.HTTP_400_BAD_REQUEST, detail="Dato vacio")
    background_tasks.add_task(simular_procesamiento_largo, payload.dato)
    return {
        "status": "accepted",
        "mensaje": "Tarea recibida y en proceso de ejecucion en segundo plano",
        "dato": payload.dato
    }
```[cite: 3]

---

### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> Sin pedirlo explícitamente, la IA suele dejar el `200 OK` por defecto en vez de `202 Accepted` para tareas en segundo plano o no valida textos con espacios en blanco ni límites de longitud/seguridad del payload. Se dejó `status_code=status.HTTP_202_ACCEPTED`, se validó `not payload.dato.strip()` con `400 Bad Request` y se comprobó que `422` y `application/json` pasaran en las pruebas[cite: 3, 5].

---
**Firma digital:** AlexMora15
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de respuesta inmediata (HTTP 202) sin bloqueo

=== INICIANDO AUDITORÍA SEMÁNTICA COMPLETA ===

[TEST 1] Válido -> Status: 202, JSON: {'status': 'accepted', 'mensaje': 'Tarea recibida y en proceso de ejecucion en segundo plano', 'dato': 'Tarea validada'}
✅ Test 1 Completado.

[TEST 2] Vacío -> Status: 400, JSON: {'detail': 'Dato vacio'}
✅ Test 2 Completado.

[TEST 3] Inválido -> Status: 422, JSON: {'detail': [{'type': 'missing', 'loc': ['body', 'dato'], 'msg': 'Field required', 'input': {'dato_incorrecto': 123}}]}
✅ Test 3 Completado.

🎉 TODOS LOS CASOS DE AUDITORÍA FUERON SUPERADOS CON ÉXITO 🎉


### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> Sin pedirlo explícitamente, la IA suele dejar el `200 OK` por defecto en vez de `202 Accepted` para tareas en segundo plano o no valida textos con espacios en blanco ni límites de longitud/seguridad del payload. Se dejó `status_code=status.HTTP_202_ACCEPTED`, se validó `not payload.dato.strip()` con `400 Bad Request` y se comprobó que `422` y `application/json` pasaran en las pruebas[cite: 3, 5].

---
**Firma digital:** [AlexMora15]
