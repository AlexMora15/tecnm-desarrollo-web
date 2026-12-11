# Bitácora de Requerimientos y Auditoría IA — Sesión 04
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Anatomía RESTful, URIs Nombres y Recursos  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Nombre Completo]  
**Matrícula:** [No. de Control]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Diseño de URIs jerárquicas sin verbos en la ruta  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> Al armar la ruta a mano en `app_artesano.py`, lo más difícil fue salir de la costumbre de poner acciones o verbos en la URL (como `/crearRecurso` o `/obtenerLibros`) y pensar en recursos como sustantivos jerárquicos (`/api/v1/autores/{autor_id}/libros`). Además, al hacerlo manualmente sin modelos bien estructurados, tienes que validar a mano que el ID exista antes de buscar subrecursos, controlar que no lleguen cadenas vacías con `.strip()` y asegurarte de regresar el código `404` correcto cuando piden un autor que no está registrado, en vez de que Python suelte un `KeyError` y tire un error `500`.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Mapeo formal de recursos y parámetros de ruta |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
ayúdame con mi práctica de programación web en FastAPI para diseñar una API RESTful con URIs jerárquicas y sin verbos en las rutas.
Necesito que hagas un ejemplo de autores y libros con estas reglas:
- Usa modelos Pydantic para Autor (id, nombre, pais) y Libro (id, titulo, anio), con unos datos de prueba en memoria.
- Crea las rutas limpias en sustantivos: GET /api/v1/autores para listar todos, GET /api/v1/autores/{autor_id} para traer un autor por ID y GET /api/v1/autores/{autor_id}/libros para traer los libros de ese autor.
- Si piden un autor_id que no existe en cualquiera de las rutas con ID, que regrese error 404 Not Found con un mensaje claro y sin tirar errores 500.
- Tipa bien los parámetros de ruta como enteros para que FastAPI regrese 422 automáticamente si mandan texto en el ID.
Pásame puro código en Python listo para guardar en app_ia.py, sin tanto rollo.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel
from typing import List, Optional

app = FastAPI(
    title="API Cientifico (RESTful Jerárquico)",
    version="1.0.0"
)


# Modelos de datos (C-R-E-O)
class Libro(BaseModel):
    id: int
    titulo: str
    anio: int


class Autor(BaseModel):
    id: int
    nombre: str
    pais: str


# Base de datos simulada en memoria
DB_AUTORES = {
    1: Autor(id=1, nombre="Gabriel García Márquez", pais="Colombia"),
    2: Autor(id=2, nombre="Isabel Allende", pais="Chile")
}

DB_LIBROS = {
    1: [Libro(id=101, titulo="Cien años de soledad", anio=1967)],
    2: [Libro(id=201, titulo="La casa de los espíritus", anio=1982)]
}


# --- ENDPOINTS RESTFUL (URIs Jerárquicas) ---

# 1. Obtener la colección de autores
@app.get("/api/v1/autores", response_model=List[Autor])
def obtener_autores():
    return list(DB_AUTORES.values())


# 2. Obtener un autor específico por ID
@app.get("/api/v1/autores/{autor_id}", response_model=Autor)
def obtener_autor(autor_id: int):
    if autor_id not in DB_AUTORES:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Autor con ID {autor_id} no encontrado"
        )
    return DB_AUTORES[autor_id]


# 3. Obtener subrecursos de forma jerárquica (Libros de un Autor)
@app.get("/api/v1/autores/{autor_id}/libros", response_model=List[Libro])
def obtener_libros_de_autor(autor_id: int):
    if autor_id not in DB_AUTORES:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Autor con ID {autor_id} no encontrado"
        )
    return DB_LIBROS.get(autor_id, [])
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de peticiones a recursos inexistentes (404)

* [ ] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [ ] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [ ] Encabezados `Content-Type: application/json` correctamente configurados.
=== AUDITORIA CRITICA WEB: SESION 04 ===

Respuesta Servidor: HTTP 200 - {'status': 'success', 'mensaje': 'Procesado: Prueba Test Harness'}
PASO ✅ - Test Harness HTTP ejecutado con exito.

### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> Al probar las rutas jerárquicas con el Test Harness, vi que el mayor riesgo en endpoints anidados como /api/v1/autores/{autor_id}/libros es devolver una lista vacía [] con 200 OK cuando el autor_id padre ni siquiera existe, o dejar que el código acceda directo al diccionario y truene con un 500 Internal Server Error. Además, si se dejan rutas con verbos o IDs sin tipado estricto, se expone la estructura interna o se generan errores ambiguos. Esto se corrigió validando explícitamente if autor_id not in DB_AUTORES antes de consultar los subrecursos para lanzar 404 Not Found y tipando autor_id: int para que FastAPI valide el parámetro de ruta con 422.

---
**Firma digital:** [AlexMora15]
