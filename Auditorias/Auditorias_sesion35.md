# Bitácora de Requerimientos y Auditoría IA — Sesión 35
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Renderizado Dinámico del DOM y Estado del Cliente  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Actualización dinámica de elementos HTML sin recargar  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> Se me complicó un poco entender cómo actualizar los datos sin tener que recargar la página. También tuve dificultades al validar la información, porque si escribía algo mal, el programa podía marcar errores.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Gestor de estado ligero en JavaScript para la interfaz |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Contexto:
Estoy trabajando con Python y FastAPI.

Rol:
Actúa como un programador experto en aplicaciones web.

Especificación:
Necesito crear una API que permita consultar
y actualizar datos sin reiniciar la aplicación.

También debe validar la información y manejar
correctamente los errores HTTP.

Output:
Genera código Python sencillo y funcional
utilizando FastAPI y Pydantic.

```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field

app = FastAPI(title="API Sesion 35")

class PayloadRequest(BaseModel):
    dato: str = Field(min_length=1, max_length=100)

estado = {
    "dato": "Sin datos",
    "actualizaciones": 0
}

@app.get("/api/estado")
def obtener_estado():
    return estado.copy()

@app.post("/api/recurso")
def actualizar(payload: PayloadRequest):

    dato = payload.dato.strip()

    if not dato:
        raise HTTPException(
            status_code=400,
            detail="El dato no puede estar vacio"
        )

    estado["dato"] = dato
    estado["actualizaciones"] += 1

    return {
        "status": "success",
        "mensaje": f"Procesado: {dato}",
        "estado_actual": estado.copy()
    }
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de reactividad ante cambios de datos en la API

* [ ] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [ ] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [ ] Encabezados `Content-Type: application/json` correctamente configurados.
=== AUDITORIA SESION 35 ===
Estado inicial: {'dato': 'Sin datos', 'actualizaciones': 0}
✅ Prueba 1 superada: Respuestas y encabezados correctos para GET.
HTTP actualizacion: 200 {'status': 'success', 'mensaje': 'Procesado: Hola Alejandro', 'estado_actual': {'dato': 'Hola Alejandro', 'actualizaciones': 1}}
✅ Prueba 2 superada: Actualización exitosa (200 OK) con Content-Type correcto.
HTTP validación de error: 422 {'detail': [{'type': 'string_too_short', 'loc': ['body', 'dato'], 'msg': 'String should have at least 1 character', 'input': '', 'ctx': {'min_length': 1}}]}
✅ Prueba 3 superada: Manejo de errores semánticos correcto (422 en lugar de 500) y JSON garantizado.




### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> Al revisar el código de la IA, me di cuenta de que era importante validar los datos para evitar errores. Utilicé Pydantic para que, cuando se envíe información incorrecta, aparezca el error 422 en lugar de que falle el programa.

También agregué una validación para evitar que se guarden datos que solo contienen espacios. Así la aplicación funciona de manera más segura.

---
**Firma digital:** [AlexMora15
