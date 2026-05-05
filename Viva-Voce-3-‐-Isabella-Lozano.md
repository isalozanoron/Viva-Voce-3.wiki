<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sprint 3 — Viva Voce</h1>
<hr>


## 1. BQ12 — Average GPA of Applicants


### ¿Qué se hizo?

What is the average GPA of students who have applied to this offer?

BQ12 es Type 2 — la respuesta es visible directamente en la UI. El estudiante puede ver el GPA promedio de quienes ya aplicaron a una oferta para evaluar su competitividad antes de postularse. Solo aparece cuando hay aplicantes con GPA registrado.

### ¿Cómo se hizo?
- Endpoint `GET /analytics/gpa-by-offer` llamado via Retrofit en `ApiService.kt`
- `loadGpaForOffer(offerId)` en `OfferDetailViewModel.kt` corre en `Dispatchers.IO`
- Filtra el resultado por el `offerId` actual de la pantalla
- Actualiza el estado con `withContext(Dispatchers.Main)`
- La card solo aparece cuando `avgGpa != null`

### Código — buscar en Android Studio
```
Isabella — Sprint 3: BQ12 — Average GPA of applicants
Archivo: ui/home/OfferDetailViewModel.kt
```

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
- **Corrutina con un dispatcher (5 pts):** Corrutina con un dispatcher (5 pts): viewModelScope.launch(Dispatchers.IO) en loadGpaForOffer() — una sola coroutine en IO que fetchea el GPA del backend y actualiza el estado
- **Múltiples corrutinas con I/O (10 pts):** dos async(Dispatchers.IO) corriendo en paralelo en applyAndSyncCalendar() — uno hace el POST al backend, el otro hace el insert via CalendarContract. Ninguno espera al otro
- **Una I/O y una en Main (10 pts):** withContext(Dispatchers.Main) al finalizar los dos async — actualiza el StateFlow en el hilo principal para que Compose pueda leer el nuevo estado

### Código — buscar en Android Studioo

#### Corrutina con un dispatcher (5 pts)
```
Isabella — Sprint 3: Multi-threading — Coroutine 1: Dispatchers.IO (network)
Archivo: ui/home/OfferDetailViewModel.kt → loadGpaForOffer()
```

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
```
Isabella — Sprint 3: Multi-threading — Coroutine 1 y 2: Dispatchers.IO paralelo
Archivo: ui/home/OfferDetailViewModel.kt → applyAndSyncCalendar()
```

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
```
Isabella — Sprint 3: Multi-threading — Coroutine 3: Dispatchers.Main
Archivo: ui/home/OfferDetailViewModel.kt → applyAndSyncCalendar()
```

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
```
Isabella — Sprint 3: Local Storage — Room Database
Archivo: data/local/GoatlyDatabase.kt

Isabella — Sprint 3: Local Storage — persist to Room after successful fetch
Archivo: data/repository/ApiOfferRepository.kt

Isabella — Sprint 3: Eventual Connectivity — persist profile for offline restore
Archivo: ui/auth/AuthViewModel.kt → login() y register()
```

```kotlin
// Isabella — Sprint 3: Local Storage — persist to Room after successful fetch
context?.let { ctx ->
    val db = GoatlyDatabase.getInstance(ctx)
    val entities = offers.map { offer ->
        OfferEntity(
            id = offer.id,
            title = offer.title,
            category = offer.category,
            valueCop = offer.valueCop,
            dateTimeMillis = offer.dateTime.time,
            durationHours = offer.durationHours,
            isOnSite = offer.isOnSite,
            latitude = offer.latitude,
            longitude = offer.longitude
        )
    }
    db.offerDao().insertAll(entities)
    Log.d("GOATLY", "Offers persisted to Room (${entities.size} rows)")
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

## 4. Eventual Connectivity — 4 Niveles de Fallback


### ¿Qué se hizo?
La app nunca muestra una pantalla bloqueada por falta de red. Se implementaron 4 niveles de fallback para ofertas, session restore offline para no forzar re-login, y cola de calendario que se sincroniza cuando vuelve la red.

### ¿Cómo se hizo?

**Los 4 niveles en `ApiOfferRepository.getAllSuspend()`**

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
- Login sin red muestra: `"Para iniciar sesión, por favor conéctese a internet."`
- Mensaje específico — no hay mensaje genérico bloqueando toda la app

### Código — buscar en Android Studio
```
Isabella — Sprint 3: Eventual Connectivity — 4-level fallback
Archivo: data/repository/ApiOfferRepository.kt

Isabella — Sprint 3: Eventual Connectivity — Session Restore
Archivo: ui/auth/AuthViewModel.kt → restoreSession()

Isabella — Sprint 3: Eventual Connectivity — vista protegida
Archivo: ui/auth/AuthViewModel.kt → login()
```

```kotlin
// Isabella — Sprint 3: Eventual Connectivity — Session Restore
fun restoreSession(onDone: () -> Unit) {
    viewModelScope.launch {
        try {
            val token = TokenManager.getAccessToken()
            if (token != null) {
                val me = RetrofitClient.api.getMe("Bearer $token")
                // red ok — perfil fresco
                _user.value = UserModel(...)
                TokenManager.saveUserProfile(user)
                Log.d("GOATLY_EVC", "restoreSession — network ok, fresh profile loaded")
            }
        } catch (e: Exception) {
            // Isabella — Sprint 3: Eventual Connectivity — offline fallback
            val cachedUser = TokenManager.getUserProfile()
            if (cachedUser != null) {
                _user.value = cachedUser
                Log.d("GOATLY_EVC", "restoreSession — offline fallback ok, session restored for ${cachedUser.email}")
            } else {
                TokenManager.clear() // último recurso
            }
        }
        onDone()
    }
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

3. Aplicar sin red para mostrar resiliencia. Filtrar `GOATLY_MT`:

```
backend POST failed on Dispatchers.IO
calendar insert on Dispatchers.IO result=true
updating UI on Dispatchers.Main — backend=false calendar=true
```

---

## 5. Caching — LRU OfferCache

### ¿Qué se hizo?
Se implementó un LRU cache Singleton para ofertas usando `LinkedHashMap` con `accessOrder=true`. El objetivo es evitar llamadas innecesarias a la red cuando el usuario navega entre pantallas — si las ofertas se cargaron hace menos de 5 minutos, se sirven directo desde memoria sin tocar el backend. El cache gestiona dos dimensiones independientes: recencia de acceso (LRU) que evicta las ofertas menos consultadas cuando se supera la capacidad, y frescura de datos (TTL de 5 minutos) que determina si los datos son válidos para mostrar. Capacidad máxima de 100 entradas.

### ¿Cómo se hizo?

#### Los 3 parámetros del constructor
- `16` → `initialCapacity`: tamaño inicial del mapa interno
- `0.75f` → `loadFactor`: el mapa se rehashea cuando está al 75% de capacidad
- `true` → `accessOrder`: cada `get()` mueve la entrada accedida al final (posición MRU). Con `false` sería `insertionOrder` (FIFO, no LRU)

#### Evicción automática por capacidad (LRU)
- `removeEldestEntry()` se evalúa en cada `put()`
- Retorna `true` cuando `size > MAX_SIZE (100)` → evicta automáticamente la entrada del frente
- La entrada del frente es siempre la **menos recientemente accedida**

#### Expiración por frescura (TTL)
- Cada entrada guarda un timestamp: `Pair<OfferModel, Long>`
- `getAll()` filtra entradas con `age < 5 min` → solo datos frescos para nivel 1 del fallback
- `getAllStale()` retorna todas sin filtro → para nivel 3 del fallback cuando la red falla


### Código — buscar en Android Studio
```
Isabella — Sprint 3: Caching — LRU OfferCache
Isabella — Sprint 3: Caching — LRU structure
Archivo: data/network/OfferCache.kt
```

```kotlin
// Isabella — Sprint 3: Caching — LRU structure
// accessOrder=true: on every get(), the accessed entry moves to the tail.
// removeEldestEntry evicts the head (least recently accessed) when size > MAX_SIZE.
// Constructor params: initialCapacity=16, loadFactor=0.75f, accessOrder=true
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

### ¿Cómo demostrarlo?
1. Con red, navegar a la lista de ofertas. Filtrar `GOATLY_LRU`:

```
LRU putAll — stored 81 offers, cache size now=81/100
LRU getAll — 81 fresh entries served, 0 expired entries skipped, capacity=100
```

2. Navegar al detalle de una oferta. Filtrar `GOATLY_LRU`:

```
LRU single get — cache hit for offer id=X (moved to MRU position)
```

3. Mostrar `OfferCache.kt` señalando el `LinkedHashMap` y `removeEldestEntry`
4. Explicar los 3 parámetros del constructor verbalmente

---

## 6. RESUMEN

### BQ12
> *Implementé BQ12 Type 2 — GPA promedio de aplicantes por oferta. Es visible en OfferDetailScreen como card COMPETENCIA, consumiendo GET /analytics/gpa-by-offer via Retrofit en Dispatchers.IO con actualización en Dispatchers.Main.*

### Multi-threading
> *Usé tres dispatchers: dos async en Dispatchers.IO corriendo en paralelo — uno para el POST al backend y otro para el insert via CalendarContract — y withContext en Dispatchers.Main para actualizar el StateFlow. Categoría máxima Kotlin.*

### Local Storage
> *Room relacional con GoatlyDatabase, OfferDao y OfferEntity para persistir las 81 ofertas entre sesiones. SharedPreferences en dos usos: TokenManager para perfil offline y CalendarSyncManager para la cola de eventos pendientes.*

### Eventual Connectivity
> *Cuatro niveles de fallback en ApiOfferRepository: LRU fresco, red, cache stale, Room. Más session restore offline en AuthViewModel que usa el perfil de SharedPreferences en vez de forzar re-login. Vista protegida en login sin red.*

### Caching
> *LRU cache Singleton con LinkedHashMap de accessOrder=true, capacidad 100, TTL de 5 minutos por entrada. El LRU evicta por recencia de acceso, el TTL evicta por frescura — dos mecanismos independientes implementados en OfferCache.kt.*

---

## Tags de Logcat — Referencia rápida

| Tag | Acción para mostrar | Qué demuestra |
|-----|---------------------|---------------|
| `GOATLY_LRU` | Navegar offers ida y vuelta | Cache hits, evictions, TTL |
| `GOATLY` | Abrir app / apagar internet | Niveles 1-4 fallback + Room |
| `GOATLY_MT` | Aplicar con toggle calendario | 3 dispatchers en paralelo |
| `GOATLY_EVC` | Reiniciar app sin internet | Session restore offline |
| `GOATLY_BQ` | Abrir detalle de oferta | IO → Main del BQ12 |
| `GOATLY_CAL` | Toggle calendario | Estado sync / pending |