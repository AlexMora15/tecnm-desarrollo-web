# Bitácora de Requerimientos y Auditoría IA — Sesión 28
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Blindaje Web: Cross-Origin Resource Sharing (CORS)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Encabezados manuales Access-Control-Allow-Origin  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> La principal dificultad fue entender cómo funcionan los encabezados CORS y cuándo deben utilizarse. También tuve que validar que el dato recibido no estuviera vacío para evitar respuestas incorrectas del servidor.



---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Middleware CORSMiddleware configurado con orígenes válidos |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Actúa como un arquitecto de software especializado en APIs REST y seguridad web.
Genera una aplicación en FastAPI que implemente CORSMiddleware con orígenes permitidos, validación de datos mediante Pydantic y respuestas HTTP adecuadas. Utiliza buenas prácticas de seguridad y devuelve únicamente el código necesario.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "http://localhost:3000",
        "http://127.0.0.1:3000"
    ],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=*"*"],
)
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de peticiones pre-flight OPTIONS entre dominios

* [ x] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [x ] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [x ] Encabezados `Content-Type: application/json` correctamente configurados.

### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> La versión inicial no incluía configuración CORS, por lo que una aplicación alojada en otro origen podría tener problemas al consumir la API. La corrección consistió en agregar CORSMiddleware y definir explícitamente los orígenes permitidos para mejorar la seguridad y el funcionamiento del servicio.

---
**Firma digital:** [AlexMora15]
