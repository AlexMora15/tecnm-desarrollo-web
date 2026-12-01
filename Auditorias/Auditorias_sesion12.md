# Bitácora de Requerimientos y Auditoría IA — Sesión 12
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Inyección de Dependencias (FastAPI Depends / PHP Container)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Nombre Completo]  
**Matrícula:** [No. de Control]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Inyector de dependencias manual por funciones  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> Lo que más se me dificultó al principio fue entender cómo pasar el repositorio por parámetro usando `Depends(get_repositorio)` en lugar de crear `RepositorioMemoria()` directamente dentro de cada ruta. También tuve que cuidar que `get_repositorio()` regresara siempre la misma instancia guardada en memoria, porque si regresaba una nueva en cada petición, el libro que se guardaba en el `POST` se perdía al hacer el `GET`, además de asegurar que las validaciones de Pydantic siguieran rechazando datos mal escritos (como poner texto en el año) con error `422`.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Contenedor IoC con Depends() en endpoints |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]Contexto:
Estoy trabajando en Python 3.13 con FastAPI y Pydantic en Google Colab usando almacenamiento en memoria.

Especificación:
Escribe el código de app.py implementando inyección de dependencias con Depends:
1. Crea una clase RepositorioMemoria con una lista en memoria y un contador autoincremental para los libros.
2. Crea una función get_repositorio() que devuelva la instancia única de RepositorioMemoria.
3. Implementa el endpoint GET /api/diagnostico que reciba el repositorio con Depends(get_repositorio) y devuelva {"repositorio": "RepositorioMemoria"} con código 200.
4. Implementa el endpoint POST /api/libros (201) y GET /api/libros (200) recibiendo el repositorio mediante Depends(get_repositorio), validando con Pydantic que titulo no esté vacío y anio sea un entero mayor o igual a 0 (devolviendo 422 si es inválido).

Output:
Entrega únicamente el código limpio y funcional listo para guardar en app.py y pasar las pruebas HTTP automatizadas.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
from fastapi import FastAPI, Depends
from pydantic import BaseModel, Field

app = FastAPI(title="Tu endpoint recibirá el repositorio inyectado")


class RepositorioMemoria:
    def __init__(self):
        self.datos = []
        self.cont = 1

    def listar(self):
        return self.datos

    def agregar(self, titulo: str, anio: int):
        libro = {
            "id": self.cont,
            "titulo": titulo,
            "anio": anio
        }
        self.datos.append(libro)
        self.cont += 1
        return libro


repo_memoria = RepositorioMemoria()


def get_repositorio():
    return repo_memoria


class Libro(BaseModel):
    titulo: str = Field(..., min_length=1)
    anio: int = Field(..., ge=0)


@app.get("/api/diagnostico")
def diagnostico(repo: RepositorioMemoria = Depends(get_repositorio)):
    return {"repositorio": repo.__class__.__name__}


@app.get("/api/libros")
def obtener_libros(repo: RepositorioMemoria = Depends(get_repositorio)):
    return {"libros": repo.listar()}


@app.post("/api/libros", status_code=201)
def crear_libro(libro: Libro, repo: RepositorioMemoria = Depends(get_repositorio)):
    return repo.agregar(libro.titulo, libro.anio)
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de ciclo de vida de dependencias por request

* [✓ ] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [ ✓] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [✓ ] Encabezados `Content-Type: application/json` correctamente configurados.

### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> La IA no validó si alguien intenta registrar dos veces el mismo libro o si manda un título con puros espacios en blanco (omitía devolver un error 400 Bad Request o 409 Conflict para duplicados). Además, al revisar el ciclo de vida de la dependencia tuve que asegurarme de que get_repositorio() devolviera una instancia única (repo_memoria) creada fuera de la función, ya que si se instanciaba adentro se reiniciaba la lista en cada petición y fallaba la prueba de conservar el estado entre el POST y el GET.

---
**Firma digital:** [AlexMora15]
