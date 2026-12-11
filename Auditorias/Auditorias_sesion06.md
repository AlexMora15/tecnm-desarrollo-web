# Bitácora de Requerimientos y Auditoría IA — Sesión 06
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Validación Estricta, Constraints y Params Query/Body  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Nombre Completo]  
**Matrícula:** [No. de Control]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Filtro manual de rangos y longitudes de texto  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> Cuando lo hice a mano en `app_artesano.py`, tuve que llenar el código de `if` para checar cada regla: limpiar espacios con `.strip()`, medir el largo del texto (`len < 3` o `len > 50`) y revisar que la edad no fuera menor de 18 ni negativa. Si se te pasa validar un campo o agregar parámetros de consulta (`Query`), el código se vuelve largo y repetitivo muy rápido.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Validaciones Pydantic Field(ge=18, min_length=3) |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
ayúdame con mi práctica de programación web en FastAPI para validar restricciones en Body y Query params en POST /api/recurso.
Haz un modelo Pydantic llamado PayloadEstricta con estas reglas:
- El campo dato debe ser texto obligatorio con min_length=3 y max_length=50 usando Field.
- El campo edad debe ser entero obligatorio con ge=18 usando Field (para bloquear menores y números negativos).
- Agrega también un parámetro Query llamado etiqueta con valor por defecto "general", min_length=3 y max_length=20.
- Si todo viene bien, que limpie los espacios de dato y regrese 200 OK con el status, etiqueta, dato y edad; si algo se sale de rango, que FastAPI devuelva 422 automáticamente.
Pásame puro código limpio en Python listo para guardar en app_ia.py, sin tanto rollo.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
from fastapi import FastAPI, Query
from pydantic import BaseModel, Field

app = FastAPI(title="API Cientifico - Pydantic")


class PayloadEstricta(BaseModel):
    dato: str = Field(..., min_length=3, max_length=50, description="Texto entre 3 y 50 caracteres")
    edad: int = Field(..., ge=18, description="Entero mayor o igual a 18")


@app.post("/api/recurso")
def procesar_recurso_ia(
    payload: PayloadEstricta,
    etiqueta: str = Query(default="general", min_length=3, max_length=20)
):
    limpio = payload.dato.strip()
    return {
        "status": "success",
        "etiqueta": etiqueta,
        "dato": limpio,
        "edad": payload.edad
    }
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de desbordamiento de cadenas y números negativos

* [ ] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [ ] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [] Encabezados `Content-Type: application/json` correctamente configurados.
* === INICIANDO AUDITORÍA DETALLADA (FASE 3) ===

1. Probando caso de éxito...
   Status: 200 | Response: {'status': 'success', 'mensaje': 'Procesado: Prueba Correcta', 'edad': 25}

2. Probando desbordamiento de cadena (texto de 60 caracteres)...
   Status: 400 | Response: {'detail': "El campo 'dato' debe tener entre 3 y 50 caracteres"}

3. Probando longitud insuficiente de cadena (texto de 2 caracteres)...
   Status: 400 | Response: {'detail': "El campo 'dato' debe tener entre 3 y 50 caracteres"}

4. Probando valor límite e inválido de edad (edad = -5)...
   Status: 400 | Response: {'detail': "El campo 'edad' debe ser mayor o igual a 18 (no se permiten menores ni negativos)"}

5. Probando tipos incorrectos para forzar error semántico de FastAPI (HTTP 422)...
   Status: 422 | Response: {'detail': [{'type': 'int_parsing', 'loc': ['body', 'edad'], 'msg': 'Input should be a valid integer, unable to parse string as an integer', 'input': 'NoSoyUnNumero'}]}

✅ ¡Todas las pruebas críticas de la Fase 3 del Auditor han pasado exitosamente sin errores 500!


### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> Al revisar app_ia.py en el cuaderno, se coló una línea repetida de %%writefile app_ia.py dentro del archivo generado (lo que tiraba SyntaxError al importarlo) y la ruta tenía asteriscos extra (" */api/recurso* "). Además, si alguien manda un texto de 3 espacios ("   "), pasa min_length=3 aunque al hacer .strip() quede vacío. Se limpió la cabecera duplicada y la ruta a "/api/recurso", y se aseguró que las restricciones Field y Query rechacen desbordamientos de texto y edades negativas con 422.

---
**Firma digital:** [AlexMora15]
