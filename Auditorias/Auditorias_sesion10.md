# Bitácora de Requerimientos y Auditoría IA — Sesión 10
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Hito 1: Mock API RESTful con OpenAPI y Validation Harness  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Integración de Router y esquemas de validación  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> Cuando junté todo en un solo proyecto a mano, lo más pesado fue conectar el `APIRouter`, los verbos HTTP (`GET`, `POST`, `PUT`, `DELETE`), los headers y las validaciones de cada campo sin repetir `if` por todos lados. Si validas todo manualmente en un solo archivo, es muy fácil que se te escape un `404` cuando piden un ID que no existe, un `400` cuando mandan texto con puros espacios o que el servidor truene con un `500` al recibir tipos raros.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Contrato formal de API de primer hito semestral |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
- Usa APIRouter con prefijo /api/v1/recursos y configura FastAPI con título, versión y documentación OpenAPI limpia.
- Define modelos Pydantic v2 estrictos: RecursoCreate y RecursoUpdate con nombre (StrictStr, min_length=3, max_length=50) y cantidad (StrictInt, gt=0), más un @field_validator que limpie espacios y rechace textos vacíos.
- Implementa CRUD completo en memoria: GET / (200), GET /{recurso_id} (200 o 404 si no existe), POST / (201 Created), PUT /{recurso_id} (200 o 404) y DELETE /{recurso_id} (200 o 404).
- Agrega un middleware HTTP que inyecte X-Process-Time en las respuestas y asegúrate de que no salga ningún error 500 ante datos inválidos.
Pásame puro código limpio en Python listo para guardar en app_ia.py, sin tanto rollo.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
import time
from typing import Dict, List
from fastapi import APIRouter, FastAPI, HTTPException, Request, status
from pydantic import BaseModel, Field, StrictInt, StrictStr, field_validator

app = FastAPI(
    title="Hito 1 - Mock API RESTful",
    description="API RESTful modular con OpenAPI v3.1 y validación estricta Pydantic v2",
    version="1.0.0"
)


# --- DTOs / Esquemas Pydantic v2 ---
class RecursoBase(BaseModel):
    nombre: StrictStr = Field(..., min_length=3, max_length=50)
    cantidad: StrictInt = Field(default=1, gt=0)

    @field_validator("nombre")
    @classmethod
    def validar_nombre_no_vacio(cls, v: str) -> str:
        limpio = v.strip()
        if len(limpio) < 3:
            raise ValueError("El nombre debe tener al menos 3 caracteres válidos")
        return limpio


class RecursoOut(RecursoBase):
    id: int


# Base de datos simulada en memoria
DB_RECURSOS: Dict[int, RecursoOut] = {
    1: RecursoOut(id=1, nombre="Servidor Web", cantidad=2)
}
contador_id = 1


# --- Middleware de trazabilidad ---
@app.middleware("http")
async def agregar_tiempo_proceso(request: Request, call_next):
    inicio = time.time()
    response = await call_next(request)
    duracion = time.time() - inicio
    response.headers["X-Process-Time"] = f"{duracion:.6f}s"
    return response


# --- Router RESTful ---
router = APIRouter(prefix="/api/v1/recursos", tags=["Recursos"])


@router.get("", response_model=List[RecursoOut])
def listar_recursos():
    return list(DB_RECURSOS.values())


@router.get("/{recurso_id}", response_model=RecursoOut)
def obtener_recurso(recurso_id: int):
    if recurso_id not in DB_RECURSOS:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Recurso con ID {recurso_id} no encontrado"
        )
    return DB_RECURSOS[recurso_id]


@router.post("", response_model=RecursoOut, status_code=status.HTTP_201_CREATED)
def crear_recurso(payload: RecursoBase):
    global contador_id
    contador_id += 1
    nuevo = RecursoOut(id=contador_id, nombre=payload.nombre, cantidad=payload.cantidad)
    DB_RECURSOS[contador_id] = nuevo
    return nuevo


@router.put("/{recurso_id}", response_model=RecursoOut)
def actualizar_recurso(recurso_id: int, payload: RecursoBase):
    if recurso_id not in DB_RECURSOS:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Recurso con ID {recurso_id} no encontrado"
        )
    actualizado = RecursoOut(id=recurso_id, nombre=payload.nombre, cantidad=payload.cantidad)
    DB_RECURSOS[recurso_id] = actualizado
    return actualizado


@router.delete("/{recurso_id}")
def eliminar_recurso(recurso_id: int):
    if recurso_id not in DB_RECURSOS:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Recurso con ID {recurso_id} no encontrado"
        )
    del DB_RECURSOS[recurso_id]
    return {"status": "success", "mensaje": f"Recurso {recurso_id} eliminado"}


app.include_router(router)
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Suite integral de 10 pruebas HTTP destructivas

* [ x] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [ x] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [ x] Encabezados `Content-Type: application/json` correctamente configurados.
* FASE 3: EL AUDITOR
Bateria de pruebas de penetracion y estres de datos
==================================================

Probando API: Artesano
Dato correcto: 200 - EXITOSO
Dato vacio: 400 - EXITOSO
Solo espacios: 400 - EXITOSO
Texto corto: 400 - EXITOSO
Dato incorrecto: 422 - EXITOSO
Sin dato: 422 - EXITOSO

Probando API: Cientifico
Dato correcto: 200 - EXITOSO
Dato vacio: 422 - EXITOSO
Solo espacios: 400 - EXITOSO
Texto corto: 400 - EXITOSO
Dato incorrecto: 422 - EXITOSO
Sin dato: 422 - EXITOSO

==================================================
RESULTADOS FINALES
==================================================
1. Respuestas HTTP correctas: ✅ EXITOSO
2. Sin errores HTTP 500: ✅ EXITOSO
3. Content-Type application/json: ✅ EXITOSO

✅ AUDITORIA COMPLETADA EXITOSAMENTE


### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> Al probar la API, noté que con tipos normales (str e int) Pydantic aceptaba datos convertidos solo o textos con puros espacios en vez de mandar 422, y faltaba validar si el ID existe antes de buscarlo o borrarlo para devolver 404 en lugar de un error 500. Lo corregí usando StrictStr y StrictInt, limpiando el texto con .strip() y validando cada ID antes de responder.

---
**Firma digital:** [AlexMora15]
