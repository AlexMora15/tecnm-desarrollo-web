# Bitácora de Requerimientos y Auditoría IA — Sesión 23
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Operaciones CRUD Transaccionales y Async Sessions  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Operaciones de inserción y consulta manual  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> Hacerlo todo con `sqlite3` a mano fue algo repetitivo porque había que abrir y cerrar la conexión (`con.close()`) en cada ruta (`POST` y `GET`) y acordarse de cerrar también en el `except` cuando salía `sqlite3.IntegrityError` por un dato repetido. Además tocó revisar a mano que `payload.dato.strip()` no viniera vacío para mandar `400` y poner `UNIQUE` en la columna `texto` para que no dejara meter duplicados.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Repositorio asíncrono con AsyncSession y commit |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Estoy desarrollando una API en Python con FastAPI y SQLite asíncrono (sqlite+aiosqlite:///ia_s23.db) para insertar y consultar textos en /api/recurso.
Rol: Actúa como arquitecto de software senior especialista en APIs RESTful y Seguridad Web.
Especificación: Usa create_async_engine, async_sessionmaker y AsyncSession con una dependencia get_db, modelo con columna única para evitar duplicados, validación de texto vacío con strip() (HTTP 400), await db.commit() y await db.rollback() capturando IntegrityError para devolver HTTP 409.
Output: Entrega solo el código completo en Python para app_ia.py sin explicaciones extra.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
from fastapi import FastAPI, HTTPException, Depends, status
from pydantic import BaseModel
from sqlalchemy import String, select
from sqlalchemy.exc import IntegrityError
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker, AsyncSession
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

# Motor y sesion asincrona para SQLite
engine = create_async_engine("sqlite+aiosqlite:///ia_s23.db")
SesionAsync = async_sessionmaker(engine, expire_on_commit=False)

class Base(DeclarativeBase):
    pass

class Dato(Base):
    __tablename__ = "datos"
    id: Mapped[int] = mapped_column(primary_key=True)
    texto: Mapped[str] = mapped_column(String, unique=True)

app = FastAPI(title="API IA AsyncSession")

@app.on_event("startup")
async def inicio():
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)

async def get_db():
    async with SesionAsync() as sesion:
        yield sesion

class PayloadRequest(BaseModel):
    dato: str

@app.post("/api/recurso")
async def crear_recurso(payload: PayloadRequest, db: AsyncSession = Depends(get_db)):
    limpio = payload.dato.strip()
    if not limpio:
        raise HTTPException(status_code=status.HTTP_400_BAD_REQUEST, detail="Dato vacio")

    nuevo = Dato(texto=limpio)
    db.add(nuevo)
    try:
        await db.commit()
        await db.refresh(nuevo)
    except IntegrityError:
        await db.rollback()
        raise HTTPException(status_code=status.HTTP_409_CONFLICT, detail="Ya existe ese dato")

    return {"status": "success", "id": nuevo.id, "mensaje": f"Procesado: {nuevo.texto}"}

@app.get("/api/recurso")
async def listar_recursos(db: AsyncSession = Depends(get_db)):
    res = await db.execute(select(Dato))
    filas = res.scalars().all()
    return [{"id": f.id, "dato": f.texto} for f in filas]
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de inserción doble y manejo de llaves únicas

* [ x] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [ x] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [x ] Encabezados `Content-Type: application/json` correctamente configurados.

### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> Al probar el Test Harness en el puerto 8001 pasaron todas las validaciones (200 en la primera inserción, 409 al repetir "Dato unico prueba", 400 con espacios vacíos y 200 al consultar). Lo que noté en la propuesta de la IA es que usaba @app.on_event("startup") (que ya es viejo en FastAPI en vez de lifespan) y no capturaba otros errores generales de base de datos (SQLAlchemyError) para regresar un 503 controlado en lugar de un 500 si la base fallara, además de que en el Test Harness primero había que cuidar que no chocara el puerto ni faltaran las celdas previas. Para corregirlo, dejé bien verificado el 409 con rollback() en duplicados y mantuve la validación del 400 y el GET funcionando.

---
**Firma digital:** [AlexMora15]
