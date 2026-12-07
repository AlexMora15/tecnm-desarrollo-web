# Bitácora de Requerimientos y Auditoría IA — Sesión 22
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Modelado Relacional (1:1, 1:N, N:M) con ORMs  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Definición de tablas relacionales en código  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> Al principio en `app_artesano.py` solo hice un endpoint sencillo que revisaba con `.strip()` que el texto no viniera vacío y devolvía un 400 si faltaba dato. Cuando piensas en hacerlo ya con tablas relacionadas a mano, lo que más cuesta es conectar bien un registro con otro (por ejemplo, que un libro pertenezca a un autor) sin que se queden datos sueltos o que alguien intente meter un libro con un ID de autor que ni existe, además de validar bien qué viene vacío y qué código HTTP toca regresar en cada caso.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Modelos SQLAlchemy 2.0 / Doctrine ORM con llaves foráneas |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Contexto: Estoy haciendo una API en Python con FastAPI y SQLite (datos_relacionales.db) para la materia de Desarrollo de Aplicaciones Web.
Rol: Actúa como arquitecto de software senior especialista en APIs RESTful y Seguridad Web.
Especificación: Crea los modelos con SQLAlchemy 2.0 para una relación 1:N entre autores y libros usando ForeignKey y relationship con cascada, junto con la sesión de base de datos, esquemas Pydantic y endpoints POST para crear un autor y para agregarle libros validando que el autor exista y que los textos no estén vacíos.
Output: Dame solo el código completo y bien organizado en Python para app_ia.py con códigos HTTP correctos (201 al crear, 400 si está vacío y 404 si no existe el autor).
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM

from fastapi import FastAPI, HTTPException, Depends, status
from pydantic import BaseModel
from typing import List
from sqlalchemy import create_engine, ForeignKey
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship, Session, sessionmaker

# 1. Configuración de Base de Datos
DATABASE_URL = "sqlite:///./datos_relacionales.db"
engine = create_engine(DATABASE_URL, connect_args={"check_same_thread": False})
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

class Base(DeclarativeBase):
    pass

# 2. Modelos SQLAlchemy (Relación 1:N - Autor y Libros)
class AutorDB(Base):
    __tablename__ = "autores"
    
    id: Mapped[int] = mapped_column(primary_key=True, index=True)
    nombre: Mapped[str] = mapped_column(nullable=False)
    
    # Relación uno-a-muchos con cascade delete
    libros: Mapped[List["LibroDB"]] = relationship(back_populates="autor", cascade="all, delete-orphan")

class LibroDB(Base):
    __tablename__ = "libros"
    
    id: Mapped[int] = mapped_column(primary_key=True, index=True)
    titulo: Mapped[str] = mapped_column(nullable=False)
    autor_id: Mapped[int] = mapped_column(ForeignKey("autores.id", ondelete="CASCADE"), nullable=False)
    
    autor: Mapped["AutorDB"] = relationship(back_populates="libros")

# Crear tablas
Base.metadata.create_all(bind=engine)

# 3. Esquemas Pydantic
class LibroBase(BaseModel):
    titulo: str

class LibroResponse(LibroBase):
    id: int
    class Config:
        from_attributes = True

class AutorCreate(BaseModel):
    nombre: str

class AutorResponse(BaseModel):
    id: int
    nombre: str
    libros: List[LibroResponse] = []
    class Config:
        from_attributes = True

# 4. Inicialización de FastAPI y Dependencias
app = FastAPI(title="API Cientifica - SQLAlchemy 2.0")

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

# 5. Endpoints de la API (C-R-E-O)
@app.post("/autores", response_model=AutorResponse, status_code=status.HTTP_201_CREATED)
def crear_autor(autor: AutorCreate, db: Session = Depends(get_db)):
    if not autor.nombre.strip():
        raise HTTPException(status_code=400, detail="El nombre del autor no puede estar vacio")
    nuevo_autor = AutorDB(nombre=autor.nombre)
    db.add(nuevo_autor)
    db.commit()
    db.refresh(nuevo_autor)
    return nuevo_autor

@app.post("/autores/{autor_id}/libros", response_model=LibroResponse, status_code=status.HTTP_201_CREATED)
def agregar_libro(autor_id: int, libro: LibroBase, db: Session = Depends(get_db)):
    autor = db.query(AutorDB).filter(AutorDB.id == autor_id).first()
    if not autor:
        raise HTTPException(status_code=404, detail="Autor no encontrado")
    if not libro.titulo.strip():
        raise HTTPException(status_code=400, detail="El titulo del libro no puede estar vacio")
    
    nuevo_libro = LibroDB(titulo=libro.titulo, autor_id=autor_id)
    db.add(nuevo_libro)
    db.commit()
    db.refresh(nuevo_libro)
    return nuevo_libro
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de integridad referencial y cascadas

* [x ] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [x ] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [x ] Encabezados `Content-Type: application/json` correctamente configurados.

### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> Al probar con el Test Harness funcionó bien el 201 al crear el autor y el libro y el 404 cuando pedí el autor 999, pero me fijé que en SQLite no se activa por defecto el PRAGMA foreign_keys=ON si alguien borra directo en la base o hace cambios fuera del ORM, y que en app_ia.py no pusimos un endpoint para borrar un autor y comprobar en la práctica que se borren también sus libros en cascada (cascade="all, delete-orphan"), además de que faltaba un try/except por si algún error de base de datos soltaba un 500 en vez de manejarlo bien. Para corregirlo, dejé bien probada la validación del 404 antes de insertar y anoté agregar el endpoint de borrado y revisar la restricción de llaves foráneas en SQLite.

---
**Firma digital:**[AlexMora15]
