# Bitácora de Requerimientos y Auditoría IA — Sesión 24
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Migraciones de Base de Datos con Alembic / Phinx  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Script SQL de actualización de esquema  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> En `app_artesano.py` solo puse que revisara con `.strip()` que `dato` no viniera vacío para mandar `400`, pero aún no guardaba en base de datos. Cuando quieres cambiar tablas a mano con scripts SQL cuesta trabajo llevar el control de qué cambios ya se corrieron y cómo regresar atrás si algo falla sin dañar los datos que ya estaban.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Control de versiones de base de datos con Alembic |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Rol: Actúa como arquitecto de software senior especialista en APIs RESTful y Seguridad Web.
Especificación: Crea el modelo RecursoDB para la tabla recursos, la sesión con get_db, validación para que dato no vaya vacío (HTTP 400) y deja lista la Base para migrar con Alembic.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
from fastapi import FastAPI, HTTPException, Depends
from pydantic import BaseModel
from sqlalchemy import create_engine, Column, Integer, String
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker, Session

DATABASE_URL = "sqlite:///./test.db"
engine = create_engine(DATABASE_URL, connect_args={"check_same_thread": False})
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base = declarative_base()

# Modelo de SQLAlchemy que será gestionado por Alembic
class RecursoDB(Base):
    __tablename__ = "recursos"
    id = Column(Integer, primary_key=True, index=True)
    dato = Column(String, nullable=False)

app = FastAPI(title="API IA - Alembic")

class PayloadRequest(BaseModel):
    dato: str

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

@app.post("/api/recurso")
def crear_recurso(payload: PayloadRequest, db: Session = Depends(get_db)):
    if not payload.dato.strip():
        raise HTTPException(status_code=400, detail="Dato vacio")
    nuevo = RecursoDB(dato=payload.dato)
    db.add(nuevo)
    db.commit()
    db.refresh(nuevo)
    return {"status": "success", "id": nuevo.id, "mensaje": f"Guardado: {nuevo.dato}"}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de actualización (upgrade) y reversión (downgrade)

* [ x] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [x ] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [x ] Encabezados `Content-Type: application/json` correctamente configurados.

### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> En la prueba con el Test Harness en el puerto 8000 salió HTTP 200 ({'status': 'success', 'id': 1, 'mensaje': 'Guardado: Prueba Test Harness IA'}), pero noté que el código usa Base.metadata.create_all directo en vez de dejar que Alembic maneje las migraciones (upgrade y downgrade), y tampoco atrapa errores de base de datos con try/except si llega a fallar el guardado, lo que podría soltar un error 500 feo. Para corregirlo, dejé probado el endpoint con app_ia.py y anoté correr las migraciones de Alembic y agregar manejo de errores si falla la base.

---
**Firma digital:** [AlexMora15]
