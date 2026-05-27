# Sprint 4 — Viva Voce

---


## 1. BQ19 — Historial de estados de aplicaciones

### ¿Qué se hizo?

**Pregunta:** What is the history of my application statuses over time?

BQ19 es Type 2 — la respuesta es visible directamente en la UI. El estudiante puede ver en qué días aplicó a ofertas y cuántas de esas aplicaciones fueron aceptadas o rechazadas, todo en un gráfico de barras agrupado por fecha. La pantalla también muestra un resumen arriba con los totales generales.

### ¿Cómo se hizo?
- Los datos vienen del mismo endpoint que ya usaba la app: `GET /applications/my` — no se necesitó crear nada nuevo en el backend
- La pantalla reutiliza los datos que `ApplicationsViewModel` ya tiene cargados en memoria — no hay una llamada de red adicional
- Las fechas se agrupan usando `SimpleDateFormat` porque es compatible con versiones Android desde API 24
- El gráfico se dibuja directamente con Canvas de Compose — sin instalar ninguna librería extra
- Si no hay internet, la pantalla muestra los datos que Room tiene guardados y un aviso de "sin conexión"

### Código — buscar en Android Studio

**Buscar:** `Isabella — Sprint 4: ApplicationHistory`
**Archivo:** `ui/payment/ApplicationHistoryScreen.kt`

```kotlin
// Isabella — Sprint 4: ApplicationHistory — group by date for bar chart
val chartData: List<DayStats> = remember(applications) {
    val dayKeyFormatter = SimpleDateFormat("yyyy-MM-dd", Locale.getDefault())
    applications
        .groupBy { app ->
            try {
                val date = isoParser.parse(app.createdAt)
                date?.let { dayKeyFormatter.format(it) } ?: app.createdAt.take(10)
            } catch (_: Exception) { app.createdAt.take(10) }
        }
        .entries
        .sortedBy { it.key }
        .map { (dateKey, apps) ->
            DayStats(
                label = label,
                total = apps.size,
                accepted = apps.count { it.status == "accepted" },
                rejected = apps.count { it.status == "rejected" }
            )
        }
}
```

### ¿Cómo demostrarlo?
1. Ir a `StudentProfileScreen` → botón "Historial"
2. Mostrar el gráfico de barras — cada fecha tiene 3 barras: amarilla (cuántas aplicaciones se enviaron ese día), verde (aceptadas), roja (rechazadas)
3. Mostrar el resumen arriba con los totales globales
4. Activar modo avión y volver a abrir — debe aparecer el aviso de sin conexión y el gráfico con los datos que Room tiene guardados

---

## 2. Multi-threading — 2 tareas en paralelo al guardar documentos

### ¿Qué se hizo?
Cuando el estudiante toca "Guardar" en `PaymentDocumentsScreen`, la app hace dos cosas al mismo tiempo sin que una espere a la otra: sube los archivos (RUT y cédula) al backend, y guarda el texto (Daviplata y teléfono) en la base de datos local. Cuando ambas terminan, actualiza lo que ve el usuario en pantalla.

### ¿Cómo se hizo?
- **Una sola tarea en hilo de fondo (5 pts):** cuando la pantalla carga, usa `viewModelScope.launch(Dispatchers.IO)` para leer los datos del perfil de pago desde Room sin bloquear la pantalla
- **Dos tareas en paralelo en hilo de fondo (10 pts):** al guardar, se usan dos `async(Dispatchers.IO)` que corren al mismo tiempo — la Coroutine 1 sube los archivos al backend via Supabase Storage, la Coroutine 2 escribe en Room. Ninguna espera a la otra, entonces el tiempo total es el de la operación más lenta, no la suma de las dos
- **Actualización de pantalla en el hilo principal (10 pts):** cuando las dos tareas terminan, `withContext(Dispatchers.Main)` actualiza el StateFlow en el hilo principal para que Compose muestre el resultado al usuario

### Código — buscar en Android Studio

**Buscar:** `Isabella — Sprint 4: Multi-threading — 2 async(Dispatchers.IO) in parallel`
**Archivo:** `ui/payment/PaymentDocumentsViewModel.kt`

```kotlin
// Isabella — Sprint 4: Multi-threading — 2 async(Dispatchers.IO) in parallel
// Coroutine 1: uploads RUT + cedula to Supabase Storage via backend
// Coroutine 2: persists daviplata + phone to Room
// Total time = max(t_upload, t_roomWrite) instead of t_upload + t_roomWrite

val saveTextAsync = async(Dispatchers.IO) {
    Log.d("GOATLY_MT", "Coroutine 2 START: saving text to Room userId=$userId")
    db.paymentInfoDao().insertOrReplace(entity)
    Log.d("GOATLY_MT", "Coroutine 2 DONE: text saved to Room")
    entity
}

val uploadFilesAsync = async(Dispatchers.IO) {
    Log.d("GOATLY_MT", "Coroutine 1 START: uploading files userId=$userId")
    if (rutUri != null) {
        try {
            val result = api.uploadRut("Bearer $token", buildMultipartPart(...))
            Log.d("GOATLY_MT", "Coroutine 1 — RUT upload SUCCESS")
        } catch (e: IOException) {
            Log.d("GOATLY_EVC", "Coroutine 1 — RUT upload PENDING (no network)")
        }
    }
    Log.d("GOATLY_MT", "Coroutine 1 DONE")
}

val savedEntity = saveTextAsync.await()
val uploadResult = uploadFilesAsync.await()
// withContext(Dispatchers.Main) updates UI when both complete
```

### ¿Cómo demostrarlo?
1. Ir a `StudentProfileScreen` → botón "Documentos"
2. Seleccionar un archivo de RUT, llenar Daviplata y teléfono, tocar "Guardar"
3. Filtrar Logcat por `GOATLY_MT`:

```
Coroutine 2 START: saving text to Room userId=X
Coroutine 1 START: uploading files userId=X
Coroutine 1 — RUT upload SUCCESS
Coroutine 2 DONE: text saved to Room
Coroutine 1 DONE
```

4. La clave es que las dos líneas START aparecen seguidas — eso demuestra que corren en paralelo sin esperar una a la otra

5. Apagar internet y guardar — filtrar `GOATLY_EVC`:

```
Coroutine 1 — RUT upload PENDING (no network)
Coroutine 2 DONE: text saved to Room
```

> **Clave:** El texto se guarda en Room aunque el backend no esté disponible — las dos tareas son completamente independientes.

---

## 3. Local Storage — nueva tabla Room para datos de pago

### ¿Qué se hizo?
Se creó una nueva tabla en la base de datos local de la app para guardar los datos de pago del estudiante entre sesiones. El número de cuenta Daviplata y el teléfono siempre se guardan localmente, incluso si no hay internet. Las URLs de los documentos subidos se guardan también cuando el upload tiene éxito.

### ¿Cómo se hizo?

#### Base de datos relacional nueva — tabla `payment_info` (Room)
- `PaymentInfoEntity` — la entidad nueva que define las columnas de la tabla: userId, daviplata, phone, rutUrl, cedulaUrl, y dos flags que indican si hay una subida pendiente (pendingUploadRut, pendingUploadCedula)
- `PaymentInfoDao` — el objeto que define qué operaciones se pueden hacer sobre esa tabla: insertar, leer por userId, actualizar la URL del RUT, marcar un upload como pendiente
- La base de datos pasó de versión 1 a versión 2 — la migración `MIGRATION_1_2` crea la tabla nueva sin borrar los datos que ya existían
- Cada vez que el usuario guarda, se llama `insertOrReplace` que actualiza si ya existía un registro o crea uno nuevo

#### SharedPreferences (heredado de Sprint 3)
- Sigue usándose para guardar el JWT y la cola de eventos de calendario pendientes — no cambió en Sprint 4

### Código — buscar en Android Studio

**Buscar:** `Isabella — Sprint 4: Local Storage — PaymentInfoDao`
**Archivo:** `data/local/PaymentInfoDao.kt`

```kotlin
// Isabella — Sprint 4: Local Storage — PaymentInfoDao
@Insert(onConflict = OnConflictStrategy.REPLACE)
suspend fun insertOrReplace(paymentInfo: PaymentInfoEntity)

@Query("SELECT * FROM payment_info WHERE userId = :userId")
suspend fun getByUserId(userId: Int): PaymentInfoEntity?

@Query("UPDATE payment_info SET rutUrl = :url, pendingUploadRut = 0, updatedAt = :updatedAt WHERE userId = :userId")
suspend fun updateRutUrl(userId: Int, url: String, updatedAt: Long = System.currentTimeMillis())

@Query("UPDATE payment_info SET pendingUploadRut = 1 WHERE userId = :userId")
suspend fun markRutPending(userId: Int)
```

**Buscar:** `Isabella — Sprint 4: Room — MIGRATION_1_2`
**Archivo:** `data/local/GoatlyDatabase.kt`

```kotlin
// Isabella — Sprint 4: Room — MIGRATION_1_2
val MIGRATION_1_2 = object : Migration(1, 2) {
    override fun migrate(database: SupportSQLiteDatabase) {
        database.execSQL("""
            CREATE TABLE IF NOT EXISTS payment_info (
                userId INTEGER NOT NULL PRIMARY KEY,
                daviplata TEXT NOT NULL DEFAULT \'\',
                phone TEXT NOT NULL DEFAULT \'\',
                rutUrl TEXT,
                cedulaUrl TEXT,
                pendingUploadRut INTEGER NOT NULL DEFAULT 0,
                pendingUploadCedula INTEGER NOT NULL DEFAULT 0,
                updatedAt INTEGER NOT NULL DEFAULT 0
            )
        """)
    }
}
```

### ¿Cómo demostrarlo?
1. Con red, guardar Daviplata y teléfono. Filtrar `GOATLY_MT`:

```
Coroutine 2 START: saving text to Room userId=X
Coroutine 2 DONE: text saved to Room
```

2. Apagar internet, cerrar y reabrir `PaymentDocumentsScreen` — los campos de texto deben seguir ahí porque se cargan desde Room
3. Mostrar los archivos `PaymentInfoEntity.kt`, `PaymentInfoDao.kt`, y la migración en `GoatlyDatabase.kt`

---

## 4. Eventual Connectivity — documentos y historial funcionan sin red

### ¿Qué se hizo?
Las dos pantallas nuevas funcionan sin internet. En `PaymentDocumentsScreen`, el texto siempre se guarda localmente aunque el backend no esté disponible, y los archivos quedan marcados para subirse cuando vuelva la conexión. En `ApplicationHistoryScreen`, el gráfico se muestra con los datos que ya estaban guardados en Room.

### ¿Cómo se hizo?

**`PaymentDocumentsScreen` — qué pasa sin internet**
- La tarea de subida de archivos captura el error de red (`IOException`) en vez de crashear — cuando eso pasa, marca `pendingUploadRut = true` en la base de datos local
- El texto (Daviplata, teléfono) siempre se guarda en Room sin importar si hay red o no
- El usuario ve un banner amarillo que le dice: "Sin conexión — el texto se guardó. Los archivos se subirán cuando haya red."
- Tag en Logcat: `GOATLY_EVC`

**`ApplicationHistoryScreen` — qué pasa sin internet**
- `ApplicationsViewModel` detecta que no hay red y activa el flag `isOffline`
- La pantalla muestra los datos que Room tiene guardados de la última sesión con internet
- El usuario ve un banner amarillo con "Sin conexión — mostrando datos guardados"
- Tag en Logcat: `GOATLY_EVC`

### Código — buscar en Android Studio

**Buscar:** `Isabella — Sprint 4: EVC`
**Archivo:** `ui/payment/PaymentDocumentsViewModel.kt`

```kotlin
// Isabella — Sprint 4: EVC — RUT upload PENDING when offline
val uploadFilesAsync = async(Dispatchers.IO) {
    if (rutUri != null) {
        try {
            val result = api.uploadRut("Bearer $token", buildMultipartPart(context, rutUri, "file"))
            rutUrl = result.rutUrl
            Log.d("GOATLY_MT", "Coroutine 1 — RUT upload SUCCESS url=$rutUrl")
        } catch (e: IOException) {
            rutPending = true
            Log.d("GOATLY_EVC", "Coroutine 1 — RUT upload PENDING (no network)")
        }
    }
}
```

**Buscar:** `GOATLY_EVC` en `ApplicationHistoryScreen.kt`

```kotlin
// Isabella — Sprint 4: EVC — offline banner in ApplicationHistoryScreen
if (isOffline) {
    Row(...) {
        Icon(Icons.Default.WifiOff, ...)
        Text("Sin conexión — mostrando datos guardados", ...)
    }
}
```

### ¿Cómo demostrarlo?
1. Apagar internet, abrir `PaymentDocumentsScreen`, llenar campos y tocar "Guardar". Filtrar `GOATLY_EVC`:

```
Coroutine 1 — RUT upload PENDING (no network)
Coroutine 1 — cedula upload PENDING (no network)
```

2. Verificar que el banner amarillo aparece con el mensaje correcto
3. Verificar que los campos de texto siguen ahí — Room los guardó aunque el upload falló
4. Apagar internet, abrir `ApplicationHistoryScreen` — el gráfico debe aparecer con datos de Room y el banner de sin conexión

> **Vista protegida:** las dos pantallas nuevas tienen navegación y funcionalidades reales sin internet — no es un mensaje de error que bloquea toda la app.

---

## 5. Caching — memoria temporal para datos de pago

### ¿Qué se hizo?
Se creó `PaymentInfoCache`, un objeto que guarda en memoria los datos de pago del estudiante por hasta 10 minutos. Cuando el usuario navega a `PaymentDocumentsScreen`, la app primero revisa si tiene los datos en memoria — si están y son recientes, los usa directamente sin tocar Room ni el backend.

### ¿Cómo se hizo?
- Es un singleton — un único objeto en memoria compartido en toda la app
- Guarda el registro de pago junto con la hora en que se guardó
- Al leer, verifica dos cosas: que el userId coincida con el usuario actual, y que no hayan pasado más de 10 minutos desde que se guardó
- Cuando el usuario guarda cambios, el cache se invalida para forzar la recarga con los datos nuevos
- Los hits y misses se registran en Logcat con el tag `GOATLY_LRU` para poder demostrar que funciona

La cadena de fallback completa es: cache en RAM → Room → backend.

### Código — buscar en Android Studio

**Buscar:** `Isabella — Sprint 4: Caching — PaymentInfoCache singleton`
**Archivo:** `data/local/PaymentInfoCache.kt`

```kotlin
// Isabella — Sprint 4: Caching — PaymentInfoCache singleton, TTL 10 min
// Fallback chain: PaymentInfoCache (RAM) → Room (payment_info table) → backend (GET /users/me)
object PaymentInfoCache {
    private const val TTL_MS = 10 * 60 * 1000L
    private var cachedData: PaymentInfoEntity? = null
    private var cachedAt: Long = 0L

    fun get(userId: Int): PaymentInfoEntity? {
        val data = cachedData ?: return null
        if (data.userId != userId) {
            Log.d("GOATLY_LRU", "PaymentInfoCache MISS — userId mismatch")
            return null
        }
        val age = System.currentTimeMillis() - cachedAt
        return if (age < TTL_MS) {
            Log.d("GOATLY_LRU", "PaymentInfoCache HIT — age=${age}ms userId=$userId")
            data
        } else {
            Log.d("GOATLY_LRU", "PaymentInfoCache MISS — expired age=${age}ms")
            null
        }
    }

    fun put(data: PaymentInfoEntity) {
        cachedData = data
        cachedAt = System.currentTimeMillis()
        Log.d("GOATLY_LRU", "PaymentInfoCache PUT — userId=${data.userId}")
    }

    fun invalidate() {
        cachedData = null
        cachedAt = 0L
        Log.d("GOATLY_LRU", "PaymentInfoCache INVALIDATED")
    }
}
```

### ¿Cómo demostrarlo?
1. Abrir `PaymentDocumentsScreen` por primera vez. Filtrar `GOATLY_LRU`:

```
PaymentInfoCache MISS — expired age=...ms   (primera vez, no hay nada en cache)
PaymentInfoCache PUT — userId=X              (se guarda después de cargar los datos)
```

2. Salir de la pantalla y volver dentro de los 10 minutos. Filtrar `GOATLY_LRU`:

```
PaymentInfoCache HIT — age=XYZms userId=X   (carga desde memoria, no toca Room)
```

3. Guardar cambios → el cache se borra. Filtrar `GOATLY_LRU`:

```
PaymentInfoCache INVALIDATED
PaymentInfoCache PUT — userId=X
```

---

## 6. Micro-optimización — evitar cálculos repetidos al filtrar ofertas

### ¿Qué se hizo?
Antes, cada vez que el usuario tocaba un filtro de categoría en la pantalla de ofertas, la app recalculaba toda la lista de cero — aunque el filtro seleccionado fuera el mismo que ya estaba activo. Por ejemplo, tocar el mismo chip dos veces disparaba dos recálculos innecesarios. Se reemplazó esa lógica por una que solo recalcula cuando algo realmente cambió.

### Código — buscar en Android Studio

**Buscar:** `Isabella — Sprint 4: Micro-optimization — combine + distinctUntilChanged`
**Archivo:** `ui/home/HomeViewModel.kt`

**ANTES — recalcula siempre:**
```kotlin
fun selectCategory(cat: String?) {
    _selectedCategory.value = cat
    applyFilters() // se llama aunque cat sea igual al valor anterior
}
```

**DESPUÉS — solo recalcula si algo cambió:**
```kotlin
// Isabella — Sprint 4: Micro-optimization — combine + distinctUntilChanged
// combine() agrupa los 4 inputs del filtro en un solo Flow
// distinctUntilChanged() bloquea la ejecución si el valor combinado es idéntico al anterior
init {
    viewModelScope.launch {
        combine(_allOffers, _selectedCategory, _distanceFilter, _showOnlyUpcoming) {
            allOffers, category, filter, onlyUpcoming ->
            Triple(allOffers, category, Pair(filter, onlyUpcoming))
        }
        .distinctUntilChanged()
        .collect { (allOffers, category, filterPair) ->
            val (filter, onlyUpcoming) = filterPair
            applyFilters(allOffers, category, filter, onlyUpcoming)
        }
    }
}

fun selectCategory(cat: String?) {
    // ya no llama applyFilters() directamente
    // distinctUntilChanged() se encarga de decidir si debe recalcular o no
    _selectedCategory.value = cat
}
```

### ¿Cómo demostrarlo?
1. Mostrar el screenshot del profiler BEFORE — hay bloques naranjas repetidos cada vez que se toca un filtro, incluso cuando el valor no cambió
2. Mostrar el screenshot del profiler AFTER — hay menos bloques y más espacio vacío entre ellos porque `distinctUntilChanged()` bloquea los recálculos cuando el filtro es el mismo

---

## 7. RESUMEN

### BQ19
> *Implementé BQ19 — historial de estados de aplicaciones a lo largo del tiempo. El estudiante ve un gráfico de barras agrupado por fecha con 3 barras por día: cuántas aplicaciones envió ese día, cuántas fueron aceptadas y cuántas rechazadas. Los datos vienen del endpoint GET /applications/my que ya existía — no necesité crear nada nuevo en el backend.*

### Multi-threading
> *Al guardar en PaymentDocumentsScreen, dos tareas corren al mismo tiempo: una sube los archivos al backend y otra escribe el texto en Room. Ninguna espera a la otra, entonces el tiempo total es el de la tarea más lenta. Cuando ambas terminan, el hilo principal actualiza lo que ve el usuario.*

### Local Storage
> *Creé una nueva tabla en Room llamada payment_info para guardar los datos de pago entre sesiones. La base de datos pasó de versión 1 a 2 con una migración que agrega esa tabla sin tocar los datos existentes. El texto siempre se guarda localmente aunque no haya internet.*

### Eventual Connectivity
> *PaymentDocumentsScreen: el texto siempre se guarda en Room, y los archivos quedan marcados como pendientes si no hay red. ApplicationHistoryScreen: muestra los datos de Room con un aviso de sin conexión. Las dos pantallas tienen funcionalidades reales offline — no es un error que bloquea la app.*

### Caching
> *PaymentInfoCache es un singleton en memoria que guarda los datos de pago por 10 minutos. Antes de tocar Room o el backend, la app revisa si tiene los datos recientes en memoria. Si el usuario cambia algo, el cache se invalida para que la próxima carga traiga los datos actualizados.*

---

## Tags de Logcat — Referencia rápida Sprint 4

| Tag | Acción para mostrar | Qué demuestra |
|-----|---------------------|---------------|
| `GOATLY_MT` | Guardar en PaymentDocumentsScreen con internet | 2 tareas en paralelo en hilo de fondo |
| `GOATLY_EVC` | Guardar sin internet | Archivos pendientes + texto siempre en Room |
| `GOATLY_LRU` | Navegar a PaymentDocumentsScreen ida y vuelta | Cache hit, miss, put e invalidate |
| `GOATLY_BQ` | Abrir detalle de oferta | BQ12 cargando GPA en hilo de fondo (Sprint 3, sigue activo) |
| `GOATLY_CAL` | Aplicar con toggle calendario | Estado de sincronización del calendario (Sprint 3, sigue activo) |