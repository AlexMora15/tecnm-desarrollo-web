# Bitácora de Requerimientos y Auditoría IA — Sesión 21
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Fundamentos de Persistencia: SQLite / PostgreSQL y Drivers  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Conexión manual y ejecución de sentencias SQL  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> Lo que más se complicó al hacerlo a mano fue estar abriendo y cerrando la conexión de SQLite en cada petición (`sqlite3.connect` y `con.close()`), porque si llegaban varias peticiones al mismo tiempo la base de datos se podía bloquear y marcar error. También tuve que cuidar manualmente que si mandaban el campo `dato` con puros espacios en blanco no se guardara vacío en la tabla, y envolver todo en un `try-except` para que si fallaba la base no tronara el servidor con un error 500 sino que devolviera un 503.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Patrón Singleton de pool de conexiones asíncronas |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Contexto: Estoy desarrollando una API REST en Python 3.13 con FastAPI y SQLite (datos_ia_s21.db) para guardar registros de texto mediante el endpoint POST /api/recurso.
Rol: Actúa como arquitecto de software senior especialista en APIs RESTful y concurrencia en Python.
Especificación: Implementa una clase PoolConexionesAsync usando el patrón Singleton con asyncio.Queue y asyncio.Lock para reutilizar conexiones SQLite sin bloquear el event loop (usando asyncio.to_thread). Integra el inicio y cierre del pool en el lifespan de FastAPI, valida que el campo "dato" no esté vacío tras hacer strip() y captura fallos de base de datos haciendo rollback antes de liberar la conexión.
Output: Entrega únicamente el código completo y modular en Python para app_ia.py usando Pydantic y códigos HTTP semánticos (400 para datos vacíos y 503 si falla la BD), sin explicaciones extra.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
import asyncio
import sqlite3
from contextlib import asynccontextmanager
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel

DB_FILE = "datos_ia_s21.db"


class EntradaDato(BaseModel):
    dato: str


class PoolConexionesAsync:
    _instancia = None
    _lock_instancia = asyncio.Lock()

    def __init__(self, ruta_db: str, tamano: int = 4):
        self.ruta_db = ruta_db
        self.tamano = tamano
        self._disponibles: asyncio.Queue[sqlite3.Connection] = asyncio.Queue()
        self._lock_pool = asyncio.Lock()
        self._cerrado = False

    @classmethod
    async def obtener_instancia(
        cls, ruta_db: str = DB_FILE, tamano: int = 4
    ) -> "PoolConexionesAsync":
        if cls._instancia is None:
            async with cls._lock_instancia:
                if cls._instancia is None:
                    pool = cls(ruta_db=ruta_db, tamano=tamano)
                    await pool.inicializar()
                    cls._instancia = pool
        return cls._instancia

    async def inicializar(self) -> None:
        async with self._lock_pool:
            self._cerrado = False
            while not self._disponibles.empty():
                conn = self._disponibles.get_nowait()
                try:
                    conn.close()
                except sqlite3.Error:
                    pass

            def _crear_y_preparar():
                con = sqlite3.connect(self.ruta_db, check_same_thread=False, timeout=2.0)
                con.execute(
                    "CREATE TABLE IF NOT EXISTS registros (id INTEGER PRIMARY KEY AUTOINCREMENT, dato TEXT)"
                )
                con.commit()
                return con

            for _ in range(self.tamano):
                con = await asyncio.to_thread(_crear_y_preparar)
                await self._disponibles.put(con)

    async def adquirir(self) -> sqlite3.Connection:
        if self._cerrado:
            raise sqlite3.OperationalError("Pool cerrado")
        return await self._disponibles.get()

    async def liberar(self, con: sqlite3.Connection | None) -> None:
        if con is None:
            return
        if self._cerrado:
            try:
                con.close()
            except sqlite3.Error:
                pass
            return
        await self._disponibles.put(con)

    async def cerrar(self) -> None:
        async with self._lock_pool:
            self._cerrado = True
            while not self._disponibles.empty():
                con = self._disponibles.get_nowait()
                try:
                    con.close()
                except sqlite3.Error:
                    pass
        PoolConexionesAsync._instancia = None


@asynccontextmanager
async def lifespan(app: FastAPI):
    pool = await PoolConexionesAsync.obtener_instancia(DB_FILE, tamano=4)
    app.state.pool = pool
    try:
        yield
    finally:
        await pool.cerrar()


app = FastAPI(title="API IA Pool Async", lifespan=lifespan)


@app.post("/api/recurso")
async def procesar_recurso(entrada: EntradaDato):
    texto = entrada.dato.strip()
    if not texto:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST, detail="Dato vacio"
        )
    pool: PoolConexionesAsync = app.state.pool
    con = None
    try:
        con = await pool.adquirir()

        def _insertar():
            cur = con.cursor()
            cur.execute("INSERT INTO registros (dato) VALUES (?)", (texto,))
            nuevo_id = cur.lastrowid
            con.commit()
            cur.close()
            return nuevo_id

        nuevo_id = await asyncio.to_thread(_insertar)
        await pool.liberar(con)
        return {"status": "success", "id": nuevo_id, "mensaje": f"Procesado: {texto}"}
    except (sqlite3.Error, RuntimeError, OSError) as err:
        if con is not None:
            try:
                con.rollback()
                await pool.liberar(con)
            except sqlite3.Error:
                pass
        raise HTTPException(
            status_code=status.HTTP_503_SERVICE_UNAVAILABLE,
            detail=f"Fallo de conexion o BD: {err}",
        )
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de recuperación ante desconexión de DB

* [ ] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [ ] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [ ] Encabezados `Content-Type: application/json` correctamente configurados.
      
      === AUDITORIA CRITICA WEB: SESION 21 ===

[✅] Respuestas semánticas correctas (200 OK, 400 Bad Request, 422 Unprocessable).
[✅] No existen respuestas HTTP 500 Internal Server Error no capturadas (devolvió 503 controlado).
[✅] Encabezados Content-Type: application/json correctamente configurados.

PASO ✅ - Auditoría completa de Fase 3 aprobada sin errores.


### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> Al inicio en el Test Harness hubo un problema porque el puerto 8000 ya estaba ocupado por una ejecución previa (Errno 98: address already in use), así que lo corregí asignando un puerto libre dinámicamente con socket antes de levantar Uvicorn. En cuanto a la API generada por la IA, noté dos detalles: primero, en el except de procesar_recurso devolvía en el detail el mensaje interno de error de SQLite ({err}), lo cual puede exponer información de la estructura de la base de datos si falla en producción; y segundo, en la primera propuesta faltaba contemplar qué pasaba si el pool ya estaba cerrado (Pool cerrado) al intentar adquirir una conexión, por lo que se validó que lanzara sqlite3.OperationalError para responder limpiamente con un 503 Service Unavailable en lugar de un 500.

---
**Firma digital:** [AlexMoora15]
