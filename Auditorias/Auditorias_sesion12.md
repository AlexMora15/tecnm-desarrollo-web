# Bitácora de Requerimientos y Auditoría IA — Sesión 12
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Inyección de Dependencias (FastAPI Depends / PHP Container)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Inyector de dependencias manual por funciones  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> Hacerlo a mano mezcla el armado de dependencias con la lógica del endpoint, obliga a validar tipos como anio manualmente y complica mantener el mismo estado en memoria entre peticiones sin repetir código ni arriesgarse a errores 500.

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
[Pega aquí el prompt formal que redactaste para la IA]
Progama como  especialista en APIs RESTful y Seguridad Web usando FastAPI y Pydantic.
Genera el código modular para `app.py` implementando inyección de dependencias con `Depends` y una función `get_repositorio()` que devuelva una instancia compartida de `RepositorioMemoria` para conservar libros en memoria entre peticiones.
Incluye:
- Esquemas Pydantic para validar `titulo` (`str`) y `anio` (`int`), devolviendo `422` si el tipo es inválido.
- `GET /api/diagnostico` -> `200 OK` con `{"repositorio": "RepositorioMemoria"}`.
- `POST /api/libros` -> `201 Created` devolviendo el libro creado con `id` incremental.
- `GET /api/libros` -> `200 OK` devolviendo `{"libros": [...]}`.
Responde únicamente con código limpio y modular.

---

## 3. Código Devuelto por el Modelo
```python
from fastapi import Depends, FastAPI, status
from pydantic import BaseModel

app = FastAPI(title="Catálogo de libros con Inyección de Dependencias")


class LibroEntrada(BaseModel):
    titulo: str
    anio: int


class Libro(LibroEntrada):
    id: int


class RepositorioMemoria:
    def __init__(self) -> None:
        self.nombre = "RepositorioMemoria"
        self._libros: list[Libro] = []
        self._siguiente_id: int = 1

    def agregar(self, datos: LibroEntrada) -> Libro:
        libro = Libro(id=self._siguiente_id, titulo=datos.titulo, anio=datos.anio)
        self._siguiente_id += 1
        self._libros.append(libro)
        return libro

    def listar(self) -> list[Libro]:
        return list(self._libros)


_repositorio = RepositorioMemoria()


def get_repositorio() -> RepositorioMemoria:
    return _repositorio


@app.get("/api/diagnostico", status_code=status.HTTP_200_OK)
def diagnostico(repo: RepositorioMemoria = Depends(get_repositorio)) -> dict[str, str]:
    return {"repositorio": repo.nombre}


@app.post("/api/libros", status_code=status.HTTP_201_CREATED)
def crear_libro(
    datos: LibroEntrada,
    repo: RepositorioMemoria = Depends(get_repositorio),
) -> Libro:
    return repo.agregar(datos)


@app.get("/api/libros", status_code=status.HTTP_200_OK)
def listar_libros(repo: RepositorioMemoria = Depends(get_repositorio)) -> dict[str, list[Libro]]:
    return {"libros": repo.listar()}

```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de ciclo de vida de dependencias por request

==============================================================================
VERIFICACIÓN DEL RESULTADO · 4 casos · app.py
==============================================================================
✅ 01. El diagnóstico revela el repositorio inyectado
✅ 02. El endpoint inyectado crea un libro
✅ 03. El repositorio conserva el estado
✅ 04. La validación sigue en el borde
------------------------------------------------------------------------------
RESULTADO: 4/4 casos correctos. ¡Resultado logrado!

✅ El endpoint usa Depends
✅ Existe la función de inyección
------------------------------------------------------------------------------
RESULTADO: 2/2 comprobaciones correctas. ¡Resultado logrado!


### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> Sin un esquema Pydantic estricto y status_code=201 explícito, se podía devolver 200 en POST o dejar pasar tipos inválidos/500; lo resolví usando LibroEntrada (titulo: str, anio: int) para forzar 422 en el borde y status.HTTP_201_CREATED en la creación, además de mantener _repositorio compartido en get_repositorio() para que no se pierda el estado entre requests.

---
**Firma digital:** [AlexMora15]
