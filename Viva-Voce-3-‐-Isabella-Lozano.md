# Sprint 3 — Viva Voce

---

## 1. BQ12 — Average GPA of Applicants

### ¿Qué se hizo?

**Pregunta:** What is the average GPA of students who have applied to this offer?

BQ12 es Type 2 — la respuesta es visible directamente en la UI. El estudiante puede ver el GPA promedio de quienes ya aplicaron a una oferta para evaluar su competitividad antes de postularse. Solo aparece cuando hay aplicantes con GPA registrado.

### ¿Cómo se hizo?
- Endpoint `GET /analytics/gpa-by-offer` llamado via Retrofit en `ApiService.kt`
- `loadGpaForOffer(offerId)` en `OfferDetailViewModel.kt` corre en `Dispatchers.IO`
- Filtra el resultado por el `offerId` actual de la pantalla
- Actualiza el estado con `withContext(Dispatchers.Main)`
- La card solo aparece cuando `avgGpa != null`

### Código — buscar en Android Studio

**Buscar:** `Isabella — Sprint 3: BQ12 — Average GPA of applicants`
**Archivo:** `ui/home/OfferDetailViewModel.kt`

```kotlin
// Isabella — Sprint 3: BQ12 — Average GPA of applicants
private fun loadGpaForOffer(offerId: String) {
    viewModelScope.launch(Dispatchers.IO) {
        Log.d("GOATLY_BQ", "loadGpaForOffer — fetching GPA data on Dispatchers.IO for offerId=$offerId")
        try {
            val offerIdInt = offerId.toIntOrNull() ?: return@launch
            val gpaData = RetrofitClient.api.getGpaByOffer()
            val offerGpa = gpaData.find { it.offerId == offerIdInt }
            withContext(Dispatchers.Main) {
                _state.value = _state.value.copy(
                    avgGpa = offerGpa?.averageGpa,
                    totalApplicants = offerGpa?.totalApplicants ?: 0
                )
            }
        } catch (e: Exception) {
            Log.e("GOATLY_BQ", "loadGpaForOffer — failed: ${e.message}")
        }
    }
}
```

### ¿Cómo demostrarlo?
1. Abrir el detalle de una oferta con aplicantes
2. Mostrar la card **COMPETENCIA** con GPA promedio y total de aplicantes en pantalla
3. Filtrar Logcat por `GOATLY_BQ`:

```
loadGpaForOffer — fetching GPA data on Dispatchers.IO for offerId=X
loadGpaForOffer — result: avgGpa=3.8 totalApplicants=5
loadGpaForOffer — updating UI on Dispatchers.Main
```

---

## 2. Multi-threading — 3 Dispatchers en Paralelo

### ¿Qué se hizo?
Al aplicar a una oferta con el toggle de calendario activado, se lanzan dos operaciones en paralelo: el POST al backend y el insert al calendario del dispositivo. Ninguna espera a la otra. Cuando ambas terminan, se actualiza la UI en el hilo Main.

### ¿Cómo se hizo?
- **Corrutina con un dispatcher (5 pts):** `viewModelScope.launch(Dispatchers.IO)` en `loadGpaForOffer()` — una sola coroutine en IO que fetchea el GPA del backend y actualiza el estado
- **Múltiples corrutinas con I/O (10 pts):** dos `async(Dispatchers.IO)` corriendo en paralelo en `applyAndSyncCalendar()` — uno hace el POST al backend, el otro hace el insert via `CalendarContract`. Ninguno espera al otro
- **Una I/O y una en Main (10 pts):** `withContext(Dispatchers.Main)` al finalizar los dos async — actualiza el `StateFlow` en el hilo principal para que Compose pueda leer el nuevo estado

### Código — buscar en Android Studio

#### Corrutina con un dispatcher (5 pts)

**Buscar:** `Isabella — Sprint 3: Multi-threading — Coroutine 1: Dispatchers.IO (network)`
**Archivo:** `ui/home/OfferDetailViewModel.kt → loadGpaForOffer()`

```kotlin
private fun loadGpaForOffer(offerId: String) {
    viewModelScope.launch(Dispatchers.IO) {
        try {
            val offerIdInt = offerId.toIntOrNull() ?: return@launch
            val gpaData = RetrofitClient.api.getGpaByOffer()
            val offerGpa = gpaData.find { it.offerId == offerIdInt }
            withContext(Dispatchers.Main) {
                _state.value = _state.value.copy(
                    avgGpa = offerGpa?.averageGpa,
                    totalApplicants = offerGpa?.totalApplicants ?: 0
                )
            }
        } catch (e: Exception) {
            Log.e("GOATLY_BQ", "loadGpaForOffer — failed: ${e.message}")
        }
    }
}
```

#### Múltiples corrutinas con I/O (10 pts)

**Buscar:** `Isabella — Sprint 3: Multi-threading — Coroutines 1 y 2: Dispatchers.IO paralelo`
**Archivo:** `ui/home/OfferDetailViewModel.kt → applyAndSyncCalendar()`

```kotlin
// Coroutine 1 — backend POST
val backendJob = async(Dispatchers.IO) {
    try {
        RetrofitClient.api.applyToOffer("Bearer $token", request)
        Log.d("GOATLY_MT", "applyAndSyncCalendar — backend POST success on Dispatchers.IO")
        true
    } catch (e: Exception) {
        Log.e("GOATLY_MT", "applyAndSyncCalendar — backend POST failed: ${e.message}")
        false
    }
}

// Coroutine 2 — calendar insert (corre en paralelo con Coroutine 1)
val calendarJob = async(Dispatchers.IO) {
    try {
        if (addToCalendar) {
            val result = CalendarSyncManager.addOfferToCalendar(...)
            Log.d("GOATLY_MT", "applyAndSyncCalendar — calendar insert result=$result")
            result
        } else false
    } catch (e: Exception) {
        Log.e("GOATLY_MT", "applyAndSyncCalendar — calendar insert failed: ${e.message}")
        false
    }
}

val backendSuccess = backendJob.await()
val calendarSuccess = calendarJob.await()
```

#### Una I/O y una en Main (10 pts)

**Buscar:** `Isabella — Sprint 3: Multi-threading — Coroutine 3: Dispatchers.Main`
**Archivo:** `ui/home/OfferDetailViewModel.kt → applyAndSyncCalendar()`

```kotlin
// Coroutine 3 — UI update en Main
Log.d("GOATLY_MT", "applyAndSyncCalendar — updating UI on Dispatchers.Main — backend=$backendSuccess calendar=$calendarSuccess")
withContext(Dispatchers.Main) {
    if (backendSuccess) {
        _state.value = _state.value.copy(
            hasApplied = true,
            isAddedToCalendar = addToCalendar && calendarSuccess,
            isCalendarPending = addToCalendar && !calendarSuccess
        )
        onSuccess()
    } else {
        onSuccess()
        _error.value = "No hay conexión a internet. Intenta de nuevo cuando tengas red."
    }
}
```

### ¿Cómo demostrarlo?
1. Aplicar a una oferta con el toggle de calendario activado
2. Filtrar Logcat por `GOATLY_MT`:

```
applyAndSyncCalendar — launching backend POST on Dispatchers.IO
applyAndSyncCalendar — launching calendar insert on Dispatchers.IO (parallel)
applyAndSyncCalendar — backend POST success on Dispatchers.IO
applyAndSyncCalendar — calendar insert on Dispatchers.IO result=true
applyAndSyncCalendar — updating UI on Dispatchers.Main — backend=true calendar=true
```

3. Para demostrar resiliencia — apagar internet y aplicar:

```
applyAndSyncCalendar — backend POST failed on Dispatchers.IO
applyAndSyncCalendar — calendar insert on Dispatchers.IO result=true
applyAndSyncCalendar — updating UI on Dispatchers.Main — backend=false calendar=true
```

> **Clave:** El calendario funciona aunque el backend falle — los dos `async` son completamente independientes.

---

## 3. Local Storage — Room + SharedPreferences

### ¿Qué se hizo?
Se implementaron tres mecanismos de almacenamiento local para garantizar que la app funcione sin red. Room persiste las ofertas en una base de datos relacional que sobrevive reinicios de la app. SharedPreferences se usa en dos contextos independientes: guardar el perfil del usuario para no forzar re-login sin red, y guardar una cola de eventos de calendario pendientes que se sincronizan cuando vuelve la conexión.

### ¿Cómo se hizo?

#### BD Local Relacional — Room (10 pts)
- `GoatlyDatabase` — Singleton Room database anotado con `@Database`. Una sola instancia compartida en toda la app via `getInstance(context)`
- `OfferEntity` — entidad que mapea cada oferta con los campos: `id`, `title`, `category`, `valueCop`, `dateTimeMillis`, `durationHours`, `isOnSite`, `lat`, `lng`
- `OfferDao` — DAO con `insertAll` usando `OnConflictStrategy.REPLACE` para actualizar sin duplicar, más `getAll`, `getById`, `clearAll` y `count`
- Cada fetch exitoso de red llama `offerDao().insertAll()` — las ofertas persisten entre reinicios sin necesidad de red

#### SharedPreferences — perfil offline (5 pts)
- `TokenManager.saveUserProfile()` guarda `name`, `email`, `major`, `role`, `language`, `isDarkMode` en SharedPreferences
- Se escribe al hacer login o registro, se lee en `restoreSession()` cuando la red falla — el estudiante no pierde sesión por falta de conexión

#### SharedPreferences — cola calendario (5 pts)
- `CalendarSyncManager` serializa los eventos de calendario pendientes como JSON bajo la clave `pending_calendar_events` en SharedPreferences
- Si no hay red al agregar una oferta al calendario, el evento queda en cola. `syncPendingEvents()` los procesa automáticamente cuando vuelve la conexión

### Código — buscar en Android Studio

#### BD Local Relacional — Room (10 pts)

**Buscar:** `Isabella — Sprint 3: Local Storage — Room Database`
**Archivo:** `data/local/GoatlyDatabase.kt`

```kotlin
// Isabella — Sprint 3: Local Storage — Room Database
@Database(entities = [OfferEntity::class], version = 1, exportSchema = true)
abstract class GoatlyDatabase : RoomDatabase() {
    abstract fun offerDao(): OfferDao
    companion object {
        @Volatile private var INSTANCE: GoatlyDatabase? = null
        fun getInstance(context: Context): GoatlyDatabase {
            return INSTANCE ?: synchronized(this) {
                Room.databaseBuilder(
                    context.applicationContext,
                    GoatlyDatabase::class.java,
                    "goatly_database"
                ).build().also { INSTANCE = it }
            }
        }
    }
}
```

#### SharedPreferences — perfil offline (5 pts)

**Buscar:** `Isabella — Sprint 3: Eventual Connectivity — persist profile for offline restore`
**Archivo:** `data/network/TokenManager.kt → saveUserProfile()`

```kotlin
fun saveUserProfile(user: UserModel) {
    prefs?.edit()
        ?.putString(KEY_USER_NAME, user.name)
        ?.putString(KEY_USER_EMAIL, user.email)
        ?.putString(KEY_USER_MAJOR, user.major)
        ?.putString(KEY_USER_ROLE, user.role)
        ?.putString(KEY_USER_LANGUAGE, user.language)
        ?.putBoolean(KEY_USER_DARK_MODE, user.isDarkMode)
        ?.apply()
}
```

#### SharedPreferences — cola calendario (5 pts)

**Buscar:** `Isabella — Sprint 3: Local Storage — calendar queue in SharedPreferences`
**Archivo:** `data/network/CalendarSyncManager.kt → enqueuePendingEvent()`

```kotlin
private fun enqueuePendingEvent(
    context: Context, offerId: String, title: String,
    dateTimeMillis: Long, durationHours: Int, location: String
) {
    val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
    val existing = getPendingEvents(context).toMutableList()
    if (existing.none { it.offerId == offerId }) {
        existing.add(PendingCalendarEvent(offerId, title, dateTimeMillis, durationHours, location))
        prefs.edit().putString(KEY_PENDING_EVENTS, serializeEvents(existing)).apply()
        Log.d("GOATLY_CAL", "Event queued for later sync: $offerId")
    }
}
```

### ¿Cómo demostrarlo?
1. Con red, filtrar Logcat por `GOATLY`:

```
Offers fetched from network and stored in LRU cache (81 items)
Offers persisted to Room (81 rows)
```

2. Apagar internet, cerrar y reabrir app:

```
Network failed — serving 81 offers from Room
```

3. Mostrar `GoatlyDatabase.kt`, `OfferDao.kt`, `OfferEntity.kt`
4. Mostrar `TokenManager.saveUserProfile()` y `CalendarSyncManager.enqueuePendingEvent()`

---

## 4. Eventual Connectivity — 5 Niveles de Fallback

### ¿Qué se hizo?
La app nunca muestra una pantalla bloqueada por falta de red. Se implementaron 5 niveles de fallback para ofertas, session restore offline para no forzar re-login, cola de calendario que se sincroniza cuando vuelve la red, y mensajes específicos en login y registro cuando no hay conexión.

### ¿Cómo se hizo?

**Los 5 niveles en `ApiOfferRepository.getAllSuspend()`**

| Nivel | Condición | Fuente |
|-------|-----------|--------|
| 1 | Cache fresco (`TTL < 5 min`) | `OfferCache.getAll()` — sin llamada de red |
| 2 | Red disponible | Fetch + actualiza cache + persiste en Room |
| 3 | Red falla, cache tiene datos | `OfferCache.getAllStale()` — aunque TTL expiró |
| 4 | Red falla, cache vacío | `GoatlyDatabase.offerDao().getAll()` |
| 5 | Todo falla | `MockOfferRepository` — último recurso |

**Session restore offline**
- `restoreSession()` en `AuthViewModel` intenta `GET /users/me`
- Si la red falla → usa `TokenManager.getUserProfile()` desde SharedPreferences
- El estudiante no pierde sesión por falta de red

**Vista protegida (+5 pts)**
- Login y registro sin red detectan el error de red en dos capas:
  - `ApiAuthRepository.isNetworkException()` relanza la excepción en vez de retornar `null`
  - `AuthViewModel.isNetworkError()` la captura y asigna el mensaje correcto a `_loginError`
- Login: `"Para iniciar sesión, por favor conéctese a internet."`
- Registro: `"Para crear una cuenta, por favor conéctese a internet."` via Snackbar en `StudentRegisterScreen`
- No hay mensaje genérico bloqueando toda la app — hay navegación y features offline reales

### Código — buscar en Android Studio

**Buscar:** `Isabella — Sprint 3: Eventual Connectivity — Session Restore`
**Archivo:** `ui/auth/AuthViewModel.kt → restoreSession()`

```kotlin
// Isabella — Sprint 3: Eventual Connectivity — Session Restore
fun restoreSession(onDone: () -> Unit) {
    viewModelScope.launch {
        try {
            val token = TokenManager.getAccessToken()
            if (token != null) {
                val me = RetrofitClient.api.getMe("Bearer $token")
                _user.value = UserModel(...)
                TokenManager.saveUserProfile(user)
                Log.d("GOATLY_EVC", "restoreSession — network ok, fresh profile loaded")
            }
        } catch (e: Exception) {
            val cachedUser = TokenManager.getUserProfile()
            if (cachedUser != null) {
                _user.value = cachedUser
                Log.d("GOATLY_EVC", "restoreSession — offline fallback ok, session restored for ${cachedUser.email}")
            } else {
                TokenManager.clear()
            }
        }
        onDone()
    }
}
```

**Buscar:** `Isabella — Sprint 3: EVC — vista protegida`
**Archivo:** `ui/auth/AuthViewModel.kt → login()`

```kotlin
private fun isNetworkError(e: Exception): Boolean {
    return e is java.net.UnknownHostException ||
            e is java.net.ConnectException ||
            e is java.net.SocketTimeoutException ||
            e is java.io.IOException ||
            e.cause is java.net.UnknownHostException ||
            e.cause is java.net.ConnectException ||
            e.cause is java.io.IOException ||
            e.message?.contains("Unable to resolve host") == true ||
            e.message?.contains("Failed to connect") == true ||
            e.message?.contains("ENETUNREACH") == true ||
            e.message?.contains("timeout") == true
}
```

**Buscar:** `Isabella — Sprint 4: EVC — registro sin red`
**Archivo:** `data/repository/ApiAuthRepository.kt → registerSuspend()`

```kotlin
// Isabella — Sprint 4: EVC — relanzar errores de red para que AuthViewModel
// muestre el mensaje correcto en registro sin internet
if (isNetworkException(e)) {
    android.util.Log.e("GoatlyNet", "REGISTER: network error, rethrowing: ${e::class.simpleName}")
    throw e
}
```

### ¿Cómo demostrarlo?
1. Apagar internet, cerrar y reabrir app. Filtrar `GOATLY_EVC`:

```
restoreSession — network failed, trying local profile
restoreSession — offline fallback ok, session restored for sprint3@uniandes.edu.co
```

2. Mostrar que las ofertas cargan desde Room. Filtrar `GOATLY`:

```
Network error loading offers: Unable to resolve host...
LRU getAllStale — serving 0 entries (cache vacío al reiniciar)
Network failed — serving 81 offers from Room
```

3. Intentar login sin internet — debe mostrar mensaje específico inmediato
4. Intentar registro sin internet — debe mostrar Snackbar con mensaje específico
5. Aplicar sin red para mostrar resiliencia. Filtrar `GOATLY_MT`:

```
backend POST failed on Dispatchers.IO
calendar insert on Dispatchers.IO result=true
updating UI on Dispatchers.Main — backend=false calendar=true
```

---

## 5. Caching — LRU OfferCache + Coil

### ¿Qué se hizo?
Se implementó un LRU cache Singleton para ofertas usando `LinkedHashMap` con `accessOrder=true`. El cache gestiona dos dimensiones independientes: recencia de acceso (LRU) y frescura de datos (TTL de 5 minutos). Capacidad máxima de 100 entradas. Incluye estadísticas de hit/miss en tiempo real para medir la efectividad del cache.

Adicionalmente, se usa **Coil** para cargar y cachear la imagen del carnet universitario desde Supabase Storage en `StudentProfileScreen`.

### ¿Cómo se hizo?

#### LRU OfferCache (10 pts)
- `16` → `initialCapacity`: tamaño inicial del mapa interno
- `0.75f` → `loadFactor`: el mapa se rehashea cuando está al 75% de capacidad
- `true` → `accessOrder`: cada `get()` mueve la entrada al final (MRU). Con `false` sería FIFO, no LRU
- `removeEldestEntry()` evicta la entrada del frente cuando `size > MAX_SIZE (100)`
- Cada entrada guarda un timestamp `Pair<OfferModel, Long>` para TTL independiente del LRU
- Contadores `hits` y `misses` calculan el hit rate en tiempo real

#### Coil — caché de imagen del carnet (5 pts)
- El estudiante sube su carnet desde `StudentProfileScreen` → se sube a Supabase Storage via `POST /users/me/carnet`
- La URL pública se guarda en `profile_picture` en la BD
- `AsyncImage` de Coil carga la imagen y la cachea automáticamente en memoria y disco
- En visitas posteriores la imagen se sirve desde cache sin llamada de red

### Código — buscar en Android Studio

#### LRU OfferCache

**Buscar:** `Isabella — Sprint 3: Caching — LRU structure`
**Archivo:** `data/network/OfferCache.kt`

```kotlin
// Isabella — Sprint 3: Caching — LRU structure
private val cache = object : LinkedHashMap<String, Pair<OfferModel, Long>>(
    16, 0.75f, true
) {
    override fun removeEldestEntry(
        eldest: Map.Entry<String, Pair<OfferModel, Long>>
    ): Boolean {
        val shouldEvict = size > MAX_SIZE
        if (shouldEvict) {
            Log.d(TAG, "LRU eviction triggered — removing least recently accessed offer: id=${eldest.key}")
        }
        return shouldEvict
    }
}
```

#### Hit/Miss Statistics

**Buscar:** `Isabella — Sprint 3: Caching — hit/miss statistics`
**Archivo:** `data/network/OfferCache.kt`

```kotlin
// Isabella — Sprint 3: Caching — hit/miss statistics
private var hits = 0
private var misses = 0

private fun hitRate(): String {
    val total = hits + misses
    if (total == 0) return "0%"
    return "${(hits * 100 / total)}%"
}
```

#### Coil — AsyncImage

**Buscar:** `Isabella — Sprint 3: Caching — Coil image cache`
**Archivo:** `ui/profile/StudentProfileScreen.kt`

```kotlin
// Isabella — Sprint 3: Caching — Coil image cache
AsyncImage(
    model = ImageRequest.Builder(context)
        .data(carnetUrl)
        .crossfade(true)
        .build(),
    contentDescription = "Carnet universitario",
    contentScale = ContentScale.Crop,
    modifier = Modifier.fillMaxSize().clip(CircleShape)
)
```

### ¿Cómo demostrarlo?

#### LRU + Hit/Miss
1. Con red, navegar a la lista de ofertas. Filtrar `GOATLY_LRU`:

```
LRU putAll — stored 81 offers, cache size now=81/100 | hits=0 misses=0 rate=0%
LRU cache HIT — served 81 fresh entries from memory | hits=1 misses=0 rate=100%
LRU cache HIT — served 81 fresh entries from memory | hits=2 misses=0 rate=100%
```

2. Navegar al detalle de una oferta. Filtrar `GOATLY_LRU`:

```
LRU single get — cache HIT for offer id=X (moved to MRU position) | hits=3 misses=0 rate=100%
```

#### Coil
3. Subir carnet desde perfil → mostrar que aparece la imagen
4. Cerrar app y volver a abrir → la imagen carga instantáneamente desde cache
5. Filtrar Logcat por `GOATLY_COIL`:

```
uploadCarnet — sending X bytes to /users/me/carnet on Dispatchers.IO
uploadCarnet — success, Coil will cache image from URL: https://...
```

---

## 6. RESUMEN

### BQ12
> *Implementé BQ12 Type 2 — GPA promedio de aplicantes por oferta. Es visible en OfferDetailScreen como card COMPETENCIA, consumiendo GET /analytics/gpa-by-offer via Retrofit en Dispatchers.IO con actualización en Dispatchers.Main.*

### Multi-threading
> *Usé tres dispatchers: dos async en Dispatchers.IO corriendo en paralelo — uno para el POST al backend y otro para el insert via CalendarContract — y withContext en Dispatchers.Main para actualizar el StateFlow. Categoría máxima Kotlin.*

### Local Storage
> *Room relacional con GoatlyDatabase, OfferDao y OfferEntity para persistir las 81 ofertas entre sesiones. SharedPreferences en dos usos: TokenManager para perfil offline y CalendarSyncManager para la cola de eventos pendientes.*

### Eventual Connectivity
> *Cinco niveles de fallback en ApiOfferRepository: LRU fresco, red, cache stale, Room y Mock. Session restore offline en AuthViewModel con perfil de SharedPreferences. Vista protegida en login y registro — ApiAuthRepository relanza excepciones de red y AuthViewModel las detecta con isNetworkError() mostrando mensajes específicos sin internet.*

### Caching
> *LRU cache Singleton con LinkedHashMap de accessOrder=true, capacidad 100, TTL de 5 minutos, y estadísticas de hit/miss en tiempo real. Coil cachea automáticamente la imagen del carnet universitario en memoria y disco desde Supabase Storage.*

---

## Tags de Logcat — Referencia rápida

| Tag | Acción para mostrar | Qué demuestra |
|-----|---------------------|---------------|
| `GOATLY_LRU` | Navegar offers ida y vuelta | Cache hits, misses, hit rate, evictions |
| `GOATLY` | Abrir app / apagar internet | Niveles 1-5 fallback + Room |
| `GOATLY_MT` | Aplicar con toggle calendario | 3 dispatchers en paralelo |
| `GOATLY_EVC` | Reiniciar app sin internet | Session restore offline |
| `GOATLY_BQ` | Abrir detalle de oferta | IO → Main del BQ12 |
| `GOATLY_CAL` | Toggle calendario | Estado sync / pending |
| `GOATLY_COIL` | Subir carnet en perfil | Upload + cache de imagen |
| `GoatlyNet` | Login/registro sin internet | isNetworkException rethrow |
