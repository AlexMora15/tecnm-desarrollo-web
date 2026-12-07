# Bitácora de Requerimientos y Auditoría IA — Sesión 25
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Consultas Complejas, Joins y Carga Ansiosa (Eager Loading)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Consulta SQL con INNER JOIN manual  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> En `app_artesano.py` solo puse que revisara con `.strip()` que `dato` no viniera vacío para mandar `400`. Hacer joins a mano con SQL y armar las respuestas en Python cuesta trabajo porque hay que cuidar bien cómo se unen las tablas y cómo acomodar los datos para no repetir filas o equivocarse en los nombres de las columnas.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Consultas ORM con selectinload / joinedload |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Rol: Actúa como arquitecto de software senior especialista en APIs RESTful y Seguridad Web.
Especificación: Define los modelos Autor y Libro relacionados, sesión get_db, validación para que dato no venga vacío (HTTP 400), endpoint POST /api/recurso y endpoint GET /api/autores-libros usando selectinload para cargar los libros sin hacer una consulta extra por cada autor.
Output: Dame solo el código completo en Python para app_ia.py sin explicaciones extra.

```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
from typing import List
from fastapi import FastAPI, HTTPException, Depends, status
from pydantic import BaseModel
from sqlalchemy import ForeignKey, String, create_engine, select
from sqlalchemy.orm import (
    DeclarativeBase,
    Mapped,
    Session,
    mapped_column,
    relationship,
    selectinload,
    sessionmaker,
)

engine = create_engine("sqlite:///./s25_eager.db", connect_args={"check_same_thread": False})
SesionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

class Base(DeclarativeBase):
    pass

class Autor(Base):
    __tablename__ = "autores"
    id: Mapped[int] = mapped_column(primary_key=True)
    nombre: Mapped[str] = mapped_column(String)
    libros: Mapped[List["Libro"]] = relationship(back_populates="autor")

class Libro(Base):
    __tablename__ = "libros"
    id: Mapped[int] = mapped_column(primary_key=True)
    titulo: Mapped[str] = mapped_column(String)
    autor_id: Mapped[int] = mapped_column(ForeignKey("autores.id"))
    autor: Mapped["Autor"] = relationship(back_populates="libros")

Base.metadata.create_all(bind=engine)

app = FastAPI(title="API IA Eager Loading")

def get_db():
    db = SesionLocal()
    try:
        yield db
    finally:
        db.close()

class PayloadRequest(BaseModel):
    dato: str

@app.post("/api/recurso")
def procesar_recurso(payload: PayloadRequest, db: Session = Depends(get_db)):
    limpio = payload.dato.strip()
    if not limpio:
        raise HTTPException(status_code=status.HTTP_400_BAD_REQUEST, detail="Dato vacio")

    autor = Autor(nombre=limpio)
    autor.libros = [Libro(titulo=f"Capitulo 1 - {limpio}")]
    db.add(autor)
    db.commit()
    db.refresh(autor)
    return {"status": "success", "id": autor.id, "mensaje": f"Procesado: {autor.nombre}"}

@app.get("/api/autores-libros")
def listar_autores_con_libros(db: Session = Depends(get_db)):
    # selectinload carga todos los libros en una consulta aparte en vez de 1 consulta por autor (N+1)
    stmt = select(Autor).options(selectinload(Autor.libros))
    autores = db.scalars(stmt).all()
    return [
        {
            "id": a.id,
            "autor": a.nombre,
            "libros": [l.titulo for l in a.libros],
        }
        for a in autores
    ]
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Prevención del problema N+1 de consultas en bucle

* [x ] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [ x] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [ x] Encabezados `Content-Type: application/json` correctamente configurados.

### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> En el Test Harness pasaron POST /api/recurso con HTTP 200, el texto vacío con HTTP 400 y GET /api/autores-libros con HTTP 200 usando selectinload. Al principio salió un SyntaxError porque se quedó pegada una línea %%writefile app_ia.py dentro del archivo y lo corregí quitándola y volviendo a correr la celda. Además, noté que en app_ia.py faltaba un try/except por si falla el commit() en la base de datos (para evitar un 500 sin controlar) y que POST devuelve 200 en vez de 201 al crear un recurso nuevo.

---
**Firma digital:** [AlexMora15
