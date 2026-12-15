# Bitácora de Requerimientos y Auditoría IA — Sesión 11
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Arquitectura en Capas: Router, Servicio y Capa de Datos  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Separación manual de controladores y lógica  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> Lo que más se me complicó al hacerlo a mano fue separar las reglas de validación del endpoint sin que la lógica de negocio dependiera de FastAPI. Al principio todo quedaba mezclado en la misma función, y al dividirlo en capas tuve que crear una excepción propia (`ErrorLogicaNegocio`) para validar si el texto venía vacío, muy corto o repetido, y luego atraparla con `try...except` en el router para devolver un código 400 en vez de que tronara el servidor con un error 500. También fue algo enredado conectar manualmente la instancia del repositorio con el servicio y el controlador.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Patrón Service Layer desacoplado |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Contexto: Estoy desarrollando una API REST en FastAPI 0.110+ con Python 3.10+.
Rol: Actúa como un arquitecto de software senior especialista en APIs RESTful y seguridad web.
Especificación: Implementa los endpoints POST /api/recurso y GET /api/recurso aplicando el patrón Service Layer desacoplado en tres capas (repositorio en memoria, servicio con reglas de negocio y router HTTP) usando inyección de dependencias con Depends. Valida que el campo 'dato' no esté vacío, tenga al menos 3 caracteres y no esté duplicado, manejando los errores con excepciones propias y manejadores globales para devolver respuestas JSON semánticas.
Output: Entrega únicamente el código modular en Python con esquemas Pydantic y los códigos HTTP correspondientes (200, 201, 400, 422 y captura de 500), sin texto extra.

```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
from fastapi import FastAPI, APIRouter, Depends, Request, status
from fastapi.responses import JSONResponse
from pydantic import BaseModel


class RecursoIn(BaseModel):
    dato: str


class RecursoOut(BaseModel):
    id: int
    dato: str


class ErrorNegocio(Exception):
    def __init__(self, detalle: str):
        self.detalle = detalle


class RecursoRepo:
    def __init__(self):
        self._items: list[dict] = []

    def guardar(self, dato: str) -> dict:
        nuevo = {"id": len(self._items) + 1, "dato": dato}
        self._items.append(nuevo)
        return nuevo

    def listar(self) -> list[dict]:
        return self._items

    def existe(self, dato: str) -> bool:
        return any(i["dato"].lower() == dato.lower() for i in self._items)


repo_db = RecursoRepo()


def obtener_repo() -> RecursoRepo:
    return repo_db


class RecursoService:
    def __init__(self, repo: RecursoRepo):
        self.repo = repo

    def registrar(self, payload: RecursoIn) -> RecursoOut:
        texto = payload.dato.strip()
        if not texto:
            raise ErrorNegocio("El campo 'dato' no puede ir vacío.")
        if len(texto) < 3:
            raise ErrorNegocio("El campo 'dato' requiere al menos 3 caracteres.")
        if self.repo.existe(texto):
            raise ErrorNegocio(f"El recurso '{texto}' ya está registrado.")

        registro = self.repo.guardar(texto)
        return RecursoOut(**registro)

    def obtener_todos(self) -> list[RecursoOut]:
        return [RecursoOut(**item) for item in self.repo.listar()]


def obtener_servicio(repo: RecursoRepo = Depends(obtener_repo)) -> RecursoService:
    return RecursoService(repo)


app = FastAPI(title="API Recursos")


@app.exception_handler(ErrorNegocio)
async def error_negocio_handler(request: Request, exc: ErrorNegocio):
    return JSONResponse(
        status_code=status.HTTP_400_BAD_REQUEST,
        content={"status": "error", "detail": exc.detalle},
    )


@app.exception_handler(Exception)
async def error_general_handler(request: Request, exc: Exception):
    return JSONResponse(
        status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
        content={"status": "error", "detail": "Error interno controlado."},
    )


router = APIRouter(prefix="/api", tags=["Recursos"])


@router.post("/recurso", status_code=status.HTTP_201_CREATED)
def crear_recurso(
    payload: RecursoIn,
    servicio: RecursoService = Depends(obtener_servicio),
):
    creado = servicio.registrar(payload)
    return {
        "status": "success",
        "mensaje": f"Procesado: {creado.dato}",
        "data": creado.model_dump(),
    }


@router.get("/recurso", status_code=status.HTTP_200_OK)
def listar_recursos(servicio: RecursoService = Depends(obtener_servicio)):
    datos = servicio.obtener_todos()
    return {
        "status": "success",
        "total": len(datos),
        "data": [d.model_dump() for d in datos],
    }


app.include_router(router)
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de aislamiento de errores en lógica de negocio

--- Auditoría: Fase 1 (app_artesano.py) ---
  POST válido -> 201 | GET -> 200 | Vacío -> 400 | Inválido -> 422

--- Auditoría: Fase 2 (app_ia.py) ---
  POST válido -> 201 | GET -> 200 | Vacío -> 400 | Inválido -> 422

==========================================
RESULTADOS FINALES
==========================================
1. Respuestas HTTP correctas: ✅ EXITOSO
2. Sin errores HTTP 500: ✅ EXITOSO
3. Content-Type application/json: ✅ EXITOSO

✅ AUDITORIA COMPLETADA EXITOSAMENTE



### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> En una primera versión generada de forma básica, la IA devolvía un código 200 OK al crear un recurso nuevo en lugar de 201 Created, y dejaba pasar cadenas con puros espacios en blanco sin limpiarlas con .strip(). Además, no incluía un manejador global para excepciones inesperadas (Exception), lo que podía exponer un error 500 Internal Server Error sin formato controlado. Lo corregí especificando status_code=status.HTTP_201_CREATED en el endpoint POST, validando el texto limpio en la capa de servicio para lanzar ErrorNegocio (que responde 400 Bad Request) y agregando un @app.exception_handler(Exception) que siempre devuelve una respuesta JSON controlada.


---
**Firma digital:** [AlexMora15]
