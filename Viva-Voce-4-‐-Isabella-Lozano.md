# Sprint 4 — Viva Voce

---

## 1. BQ19 — Historial de estados de aplicaciones

### ¿Qué se hizo?

**Pregunta:** What is the history of my application statuses over time?

BQ19 es Type 2 — la respuesta es visible directamente en la UI. El estudiante puede ver un bar chart agrupado por fecha mostrando cuántas inscripciones, aplicaciones aceptadas y rechazadas tuvo en cada día. Aparece en `ApplicationHistoryScreen` con un summary card arriba con totales globales.

### ¿Cómo se hizo?
- Datos desde `GET /applications/my` (endpoint existente) — sin nuevo endpoint backend
- `ApplicationsViewModel` ya carga los datos con `async(Dispatchers.IO)` — `ApplicationHistoryScreen` los reutiliza directamente
- Agrupación por fecha usando `SimpleDateFormat` (compatible con minSdk 24)
- Bar chart dibujado con Canvas de Compose — sin librerías externas
- EVC: sirve datos de Room via `ApplicationsViewModel.isOffline` con banner WifiOff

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
2. Mostrar el bar chart con 3 barras por fecha: amarilla (inscripciones), verde (aceptadas), roja (rechazadas)
3. Mostrar el summary card arriba con totales
4. Activar modo avión y volver a abrir — debe aparecer el banner WifiOff con datos de Room

---

## 2. Multi-threading — 2 Dispatchers en Paralelo (PaymentDocumentsScreen)

### ¿Qué se hizo?
Al guardar documentos en `PaymentDocumentsScreen`, se lanzan dos operaciones en paralelo: subir los archivos (RUT + cédula) al backend y persistir el texto (Daviplata + teléfono) en Room. Ninguna espera a la otra. Cuando ambas terminan, se actualiza la UI en el hilo Main.

### ¿Cómo se hizo?
- **Corrutina con un dispatcher (5 pts):** `viewModelScope.launch(Dispatchers.IO)` — el ViewModel ya usa IO para cargar datos del perfil de pago
- **Múltiples corrutinas con I/O (10 pts):** dos `async(Dispatchers.IO)` corriendo en paralelo en `savePaymentDocuments()` — Coroutine 1 sube archivos al backend, Coroutine 2 persiste texto en Room. Ninguna espera a la otra. Tiempo total = max(t_upload, t_room) en vez de t_upload + t_room
- **Una I/O y una en Main (10 pts):** `withContext(Dispatchers.Main)` al finalizar ambos async — actualiza el StateFlow en el hilo principal para que Compose reaccione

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

4. Para demostrar paralelo — ambas corrutinas aparecen en Logcat sin esperar una a la otra

5. Apagar internet y guardar — filtrar `GOATLY_EVC`:

```
Coroutine 1 — RUT upload PENDING (no network)
Coroutine 2 DONE: text saved to Room
```

> **Clave:** El texto siempre se guarda en Room aunque el backend falle — las dos `async` son completamente independientes.

---

## 3. Local Storage — Room (PaymentInfoEntity) + DataStore

### ¿Qué se hizo?
Se implementó una nueva tabla Room `payment_info` que persiste los datos de pago del estudiante entre sesiones. Los campos de texto (Daviplata, teléfono) se guardan siempre en Room, incluso sin red. Las URLs de documentos se actualizan cuando el upload es exitoso.

### ¿Cómo se hizo?

#### BD Local Relacional — Room (nueva tabla Sprint 4)
- `PaymentInfoEntity` — entidad nueva en `GoatlyDatabase` (v2) con campos: `userId`, `daviplata`, `phone`, `rutUrl`, `cedulaUrl`, `pendingUploadRut`, `pendingUploadCedula`, `updatedAt`
- `PaymentInfoDao` — DAO con `insertOrReplace`, `getByUserId`, `updateRutUrl`, `markRutPending`
- `GoatlyDatabase` migración v1→v2: `MIGRATION_1_2` agrega la tabla `payment_info`
- Cada guardado exitoso llama `paymentInfoDao().insertOrReplace()` con `OnConflictStrategy.REPLACE`

#### SharedPreferences — JWT + cola de calendario (heredado de Sprint 3)
- Ya existía desde Sprint 3 — se mantiene para session restore y cola de eventos de calendario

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
                daviplata TEXT NOT NULL DEFAULT '',
                phone TEXT NOT NULL DEFAULT '',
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

2. Apagar internet, cerrar y reabrir `PaymentDocumentsScreen` — los campos de texto deben seguir ahí (cargados desde Room)
3. Mostrar `PaymentInfoEntity.kt`, `PaymentInfoDao.kt`, `GoatlyDatabase.kt` con la migración v1→v2

---

## 4. Eventual Connectivity — PaymentDocumentsScreen + ApplicationHistoryScreen

### ¿Qué se hizo?
Ambas pantallas nuevas tienen EVC completo. `PaymentDocumentsScreen` siempre persiste el texto en Room y marca los archivos como `PENDING_UPLOAD` cuando no hay red. `ApplicationHistoryScreen` sirve datos de Room cuando no hay red mediante el fallback chain de `ApplicationsViewModel`.

### ¿Cómo se hizo?

**`PaymentDocumentsScreen` — EVC (pendingUploadRut/pendingUploadCedula)**
- Coroutine 1 captura `IOException` → en vez de fallar, escribe `pendingUploadRut = true` en Room
- Texto (Daviplata, teléfono) siempre se guarda en Room independientemente de la red
- Banner WifiOff visible: "Sin conexión — el texto se guardó. Los archivos se subirán cuando haya red."
- Logcat tag: `GOATLY_EVC`

**`ApplicationHistoryScreen` — EVC (Room fallback via ApplicationsViewModel)**
- `ApplicationsViewModel.isOffline` detecta falta de red
- Sirve datos desde `_allApplicationsCache` (memoria) o `ApplicationDao` (Room)
- Banner WifiOff visible: "Sin conexión — mostrando datos guardados"
- Logcat tag: `GOATLY_EVC`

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

2. Verificar que el banner amarillo aparece con el mensaje de EVC
3. Verificar que los campos de texto persisten (Room funcionó aunque el upload falló)
4. Apagar internet, abrir `ApplicationHistoryScreen` — debe mostrar el bar chart con datos de Room y el banner WifiOff

> **Vista protegida:** ambas pantallas tienen navegación y features offline reales, no solo un mensaje de error genérico en toda la app.

---

## 5. Caching — PaymentInfoCache Singleton TTL 10 min

### ¿Qué se hizo?
Se implementó `PaymentInfoCache` — un singleton en memoria con TTL de 10 minutos que evita releer Room en cada navegación a `PaymentDocumentsScreen`. Cadena de fallback: `PaymentInfoCache` (RAM) → Room (`payment_info`) → backend (`GET /users/me`).

### ¿Cómo se hizo?
- Singleton `object PaymentInfoCache` con `cachedData: PaymentInfoEntity?` y `cachedAt: Long`
- `get(userId)`: compara `userId` y verifica que `age < TTL_MS (10 min)` antes de devolver
- `put(data)`: actualiza `cachedData` y `cachedAt`
- `invalidate()`: limpia el cache cuando el usuario modifica sus datos
- Hit/miss logueados con tag `GOATLY_LRU`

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
PaymentInfoCache MISS — expired age=...ms   (primera vez, cache vacío)
PaymentInfoCache PUT — userId=X              (se llena después de cargar)
```

2. Navegar fuera y volver a `PaymentDocumentsScreen` dentro de los 10 min. Filtrar `GOATLY_LRU`:

```
PaymentInfoCache HIT — age=XYZms userId=X   (sirve desde RAM, no toca Room)
```

3. Guardar cambios → cache se invalida. Filtrar `GOATLY_LRU`:

```
PaymentInfoCache INVALIDATED
PaymentInfoCache PUT — userId=X
```

---

## 6. Micro-optimización — applyFilters() en HomeViewModel

### ¿Qué se hizo?
`HomeViewModel.applyFilters()` se llamaba manualmente en cada cambio de filtro, aunque los valores no hubieran cambiado. Tocar el mismo chip de categoría dos veces ejecutaba toda la lógica de filtrado (iterar todas las ofertas, aplicar fecha/categoría/distancia/ordenamiento) innecesariamente. Se reemplazó por `combine()` + `distinctUntilChanged()` para que el filtrado solo ocurra cuando los inputs realmente cambien.

### Código — buscar en Android Studio

**Buscar:** `Isabella — Sprint 4: Micro-optimization — combine + distinctUntilChanged`
**Archivo:** `ui/home/HomeViewModel.kt`

**ANTES:**
```kotlin
fun selectCategory(cat: String?) {
    _selectedCategory.value = cat
    applyFilters() // called unconditionally — runs even if cat == _selectedCategory.value
}
```

**DESPUÉS:**
```kotlin
// Isabella — Sprint 4: Micro-optimization — combine + distinctUntilChanged
// After: distinctUntilChanged() ensures applyFilters() only triggers
// when inputs actually change — eliminating redundant recomputations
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
    // no manual applyFilters() call — distinctUntilChanged() handles it
    _selectedCategory.value = cat
}
```

### ¿Cómo demostrarlo?
1. Mostrar screenshot del profiler BEFORE (orange blocks repetidos en cada tap del filtro)
2. Mostrar screenshot del profiler AFTER (gaps más grandes, menos spikes)
3. Explicar que `distinctUntilChanged()` suprime el `collect` cuando el valor combinado es idéntico al anterior

---

## 7. RESUMEN

### BQ19
> *Implementé BQ19 Type 2 — historial de estados de aplicaciones a lo largo del tiempo. Se visualiza en ApplicationHistoryScreen como un bar chart agrupado por fecha con 3 barras por día: inscripciones (amarillo), aceptadas (verde), rechazadas (rojo). Usa los datos de GET /applications/my que ya estaban disponibles en ApplicationsViewModel — sin nuevo endpoint backend.*

### Multi-threading
> *Usé dos async en Dispatchers.IO corriendo en paralelo en savePaymentDocuments(): Coroutine 1 sube RUT y cédula al backend via Supabase Storage, Coroutine 2 persiste Daviplata y teléfono en Room. withContext en Dispatchers.Main actualiza el StateFlow al terminar ambas. Categoría máxima Kotlin — tiempo total es max(t_upload, t_room) en vez de suma.*

### Local Storage
> *Room con nueva tabla payment_info en GoatlyDatabase v2, con migración MIGRATION_1_2. PaymentInfoDao con insertOrReplace, getByUserId, updateRutUrl, markRutPending. El texto siempre se persiste en Room independientemente de la red.*

### Eventual Connectivity
> *PaymentDocumentsScreen: texto siempre en Room, archivos marcados PENDING_UPLOAD cuando hay IOException, banner WifiOff con mensaje específico. ApplicationHistoryScreen: sirve datos desde Room via ApplicationsViewModel cuando hay offline, sin bloquear la navegación.*

### Caching
> *PaymentInfoCache singleton en memoria con TTL de 10 minutos y userId check. Parámetros: cachedData (Pair<PaymentInfoEntity, Long>), TTL_MS = 600000ms. Fallback chain: RAM → Room → backend. Hit/miss logueados con tag GOATLY_LRU.*

---

## Tags de Logcat — Referencia rápida Sprint 4

| Tag | Acción para mostrar | Qué demuestra |
|-----|---------------------|---------------|
| `GOATLY_MT` | Guardar en PaymentDocumentsScreen con internet | 2 async Dispatchers.IO en paralelo |
| `GOATLY_EVC` | Guardar sin internet | PENDING_UPLOAD + texto siempre en Room |
| `GOATLY_LRU` | Navegar a PaymentDocumentsScreen ida y vuelta | Cache HIT/MISS/PUT/INVALIDATED |
| `GOATLY_BQ` | Abrir detalle de oferta | IO → Main del BQ12 (Sprint 3, sigue activo) |
| `GOATLY_CAL` | Aplicar con toggle calendario | Estado sync / pending (Sprint 3, sigue activo) |
