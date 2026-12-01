# Bitácora de Requerimientos y Auditoría IA — Sesión 11
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Arquitectura en Capas: Router, Servicio y Capa de Datos  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Nombre Completo]  
**Matrícula:** [No. de Control]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Separación manual de controladores y lógica  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> Lo que más se me complicó al separar todo en varios archivos fue no revolver las cosas y que las rutas siguieran funcionando igual que antes. Al principio es fácil confundirse con qué va en cada archivo y cómo pasar los datos del router al servicio y luego al repositorio sin que se rompa el código o cambie lo que devuelve la página (los códigos 200, 201 y 422). También costó un poco cuidar que las validaciones de los datos (como que el título no vaya vacío y el año sea un número válido) siguieran funcionando bien antes de guardar el libro en la lista.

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
# --- repositorio.py ---
class LibrosRepositorio:
    def __init__(self):
        self._libros = []
        self._siguiente_id = 1

    def obtener_todos(self):
        return self._libros

    def guardar(self, libro_datos: dict):
        nuevo_libro = {
            "id": self._siguiente_id,
            "titulo": libro_datos["titulo"],
            "anio": libro_datos["anio"]
        }
        self._libros.append(nuevo_libro)
        self._siguiente_id += 1
        return nuevo_libro

repositorio = LibrosRepositorio()

# --- servicio.py ---
from repositorio import repositorio

class LibrosServicio:
    def __init__(self):
        self.repo = repositorio

    def listar_libros(self):
        return self.repo.obtener_todos()

    def crear_libro(self, libro_datos: dict):
        return self.repo.guardar(libro_datos)

servicio = LibrosServicio()

# --- router.py ---
from fastapi import APIRouter, HTTPException, status
from pydantic import BaseModel, Field
from servicio import servicio

router = APIRouter(prefix="/api/libros", tags=["Libros"])

class LibroEsquemaEntrada(BaseModel):
    titulo: str = Field(..., min_length=1)
    anio: int = Field(..., ge=0)

@router.get("", status_code=status.HTTP_200_OK)
def obtener_libros():
    libros = servicio.listar_libros()
    return {"libros": libros}

@router.post("", status_code=status.HTTP_201_CREATED)
def crear_libro(libro: LibroEsquemaEntrada):
    nuevo_libro = servicio.crear_libro(libro.model_dump())
    return nuevo_libro

# --- app.py ---
from fastapi import FastAPI
from router import router as libros_router

app = FastAPI(title="Biblioteca por capas")
app.include_router(libros_router)
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de aislamiento de errores en lógica de negocio

* [ x] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [x ] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [ x] Encabezados `Content-Type: application/json` correctamente configurados.

### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> Acoplamiento de estado y escritura de archivos en el entorno: En la primera iteración, las celdas con %%writefile no habían materializado los módulos en el sistema de archivos antes de lanzar el test harness, provocando fallos de importación en tiempo de ejecución. Se corrigió asegurando la escritura explícita en disco (utf-8) y manteniendo una única instancia compartida (repositorio = LibrosRepositorio()) para evitar pérdida de estado en memoria entre peticiones.

Omisión de regla de negocio para duplicados (409 Conflict / 400 Bad Request) y limpieza de entradas: Aunque Pydantic valida los tipos de datos (422 Unprocessable Entity cuando anio no es entero) y límites básicos (ge=0, min_length=1), la IA dejó una importación sin usar (HTTPException) en router.py y no implementó validación de títulos duplicados ni sanitización de espacios en blanco (titulo.strip()), lo que permitiría registrar libros con títulos compuestos solo por espacios ("   ") o registros repetidos sin devolver un código semántico 400/409.

---
**Firma digital:** [AlexMora15]
