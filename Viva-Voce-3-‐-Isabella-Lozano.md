<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sprint 3 — Viva Voce</h1>
<hr>
<h2>1. BQ12 — Average GPA of Applicants</h2>
<h3>¿Qué se hizo?</h3>
<p>What is the average GPA of students who have applied to this offer?</p>
<p>BQ12 es Type 2 — la respuesta es visible directamente en la UI. El estudiante puede ver el GPA promedio de quienes ya aplicaron a una oferta para evaluar su competitividad antes de postularse. Solo aparece cuando hay aplicantes con GPA registrado.</p>
<h3>¿Cómo se hizo?</h3>
<ul>
<li>Endpoint <code>GET /analytics/gpa-by-offer</code> llamado via Retrofit en <code>ApiService.kt</code></li>
<li><code>loadGpaForOffer(offerId)</code> en <code>OfferDetailViewModel.kt</code> corre en <code>Dispatchers.IO</code></li>
<li>Filtra el resultado por el <code>offerId</code> actual de la pantalla</li>
<li>Actualiza el estado con <code>withContext(Dispatchers.Main)</code></li>
<li>La card solo aparece cuando <code>avgGpa != null</code></li>
</ul>
<h3>Código — buscar en Android Studio</h3>
<pre><code>Isabella — Sprint 3: BQ12 — Average GPA of applicants
Archivo: ui/home/OfferDetailViewModel.kt
</code></pre>
<pre><code class="language-kotlin">// Isabella — Sprint 3: BQ12 — Average GPA of applicants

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
</code></pre>
<h3>¿Cómo demostrarlo?</h3>
<ol>
<li>Abrir el detalle de una oferta con aplicantes</li>
<li>Mostrar la card <strong>COMPETENCIA</strong> con GPA promedio y total de aplicantes en pantalla</li>
<li>Filtrar Logcat por <code>GOATLY_BQ</code>:</li>
</ol>
<pre><code>loadGpaForOffer — fetching GPA data on Dispatchers.IO for offerId=X
loadGpaForOffer — result: avgGpa=3.8 totalApplicants=5
loadGpaForOffer — updating UI on Dispatchers.Main
</code></pre>
<hr>
<h2>2. Multi-threading — 3 Dispatchers en Paralelo</h2>
<h3>¿Qué se hizo?</h3>
<p>Al aplicar a una oferta con el toggle de calendario activado, se lanzan dos operaciones en paralelo: el POST al backend y el insert al calendario del dispositivo. Ninguna espera a la otra. Cuando ambas terminan, se actualiza la UI en el hilo Main.</p>
<h3>¿Cómo se hizo?</h3>
<ul>
<li><strong>Corrutina con un dispatcher (5 pts):</strong> <code>viewModelScope.launch(Dispatchers.IO)</code> en <code>loadGpaForOffer()</code> — una sola coroutine en IO que fetchea el GPA del backend y actualiza el estado</li>
<li><strong>Múltiples corrutinas con I/O (10 pts):</strong> dos <code>async(Dispatchers.IO)</code> corriendo en paralelo en <code>applyAndSyncCalendar()</code> — uno hace el POST al backend, el otro hace el insert via <code>CalendarContract</code>. Ninguno espera al otro</li>
<li><strong>Una I/O y una en Main (10 pts):</strong> <code>withContext(Dispatchers.Main)</code> al finalizar los dos async — actualiza el <code>StateFlow</code> en el hilo principal para que Compose pueda leer el nuevo estado</li>
</ul>
<h3>Código — buscar en Android Studio</h3>
<h4>Corrutina con un dispatcher (5 pts)</h4>
<pre><code>Isabella — Sprint 3: Multi-threading — Coroutine 1: Dispatchers.IO (network)
Archivo: ui/home/OfferDetailViewModel.kt → loadGpaForOffer()
</code></pre>
<pre><code class="language-kotlin">private fun loadGpaForOffer(offerId: String) {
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
</code></pre>
<h4>Múltiples corrutinas con I/O (10 pts)</h4>
<pre><code>Isabella — Sprint 3: Multi-threading — Coroutine 1 y 2: Dispatchers.IO paralelo
Archivo: ui/home/OfferDetailViewModel.kt → applyAndSyncCalendar()
</code></pre>
<pre><code class="language-kotlin">// Coroutine 1 — backend POST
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
</code></pre>
<h4>Una I/O y una en Main (10 pts)</h4>
<pre><code>Isabella — Sprint 3: Multi-threading — Coroutine 3: Dispatchers.Main
Archivo: ui/home/OfferDetailViewModel.kt → applyAndSyncCalendar()
</code></pre>
<pre><code class="language-kotlin">// Coroutine 3 — UI update en Main
Log.d("GOATLY_MT", "applyAndSyncCalendar — updating UI on Dispatchers.Main — backend=$backendSuccess calendar=$calendarSuccess")
withContext(Dispatchers.Main) {
    if (backendSuccess) {
        _state.value = _state.value.copy(
            hasApplied = true,
            isAddedToCalendar = addToCalendar &amp;&amp; calendarSuccess,
            isCalendarPending = addToCalendar &amp;&amp; !calendarSuccess
        )
        onSuccess()
    } else {
        onSuccess()
        _error.value = "No hay conexión a internet. Intenta de nuevo cuando tengas red."
    }
}
</code></pre>
<h3>¿Cómo demostrarlo?</h3>
<ol>
<li>Aplicar a una oferta con el toggle de calendario activado</li>
<li>Filtrar Logcat por <code>GOATLY_MT</code>:</li>
</ol>
<pre><code>applyAndSyncCalendar — launching backend POST on Dispatchers.IO
applyAndSyncCalendar — launching calendar insert on Dispatchers.IO (parallel)
applyAndSyncCalendar — backend POST success on Dispatchers.IO
applyAndSyncCalendar — calendar insert on Dispatchers.IO result=true
applyAndSyncCalendar — updating UI on Dispatchers.Main — backend=true calendar=true
</code></pre>
<ol start="3">
<li>Para demostrar resiliencia — apagar internet y aplicar:</li>
</ol>
<pre><code>applyAndSyncCalendar — backend POST failed on Dispatchers.IO
applyAndSyncCalendar — calendar insert on Dispatchers.IO result=true
applyAndSyncCalendar — updating UI on Dispatchers.Main — backend=false calendar=true
</code></pre>
<blockquote>
<p><strong>Clave:</strong> El calendario funciona aunque el backend falle — los dos <code>async</code> son completamente independientes.</p>
</blockquote>
<hr>
<h2>3. Local Storage — Room + SharedPreferences</h2>
<h3>¿Qué se hizo?</h3>
<p>Se implementaron tres mecanismos de almacenamiento local para garantizar que la app funcione sin red. Room persiste las ofertas en una base de datos relacional que sobrevive reinicios de la app. SharedPreferences se usa en dos contextos independientes: guardar el perfil del usuario para no forzar re-login sin red, y guardar una cola de eventos de calendario pendientes que se sincronizan cuando vuelve la conexión.</p>
<h3>¿Cómo se hizo?</h3>
<h4>BD Local Relacional — Room (10 pts)</h4>
<ul>
<li><code>GoatlyDatabase</code> — Singleton Room database anotado con <code>@Database</code>. Una sola instancia compartida en toda la app via <code>getInstance(context)</code></li>
<li><code>OfferEntity</code> — entidad que mapea cada oferta con los campos: <code>id</code>, <code>title</code>, <code>category</code>, <code>valueCop</code>, <code>dateTimeMillis</code>, <code>durationHours</code>, <code>isOnSite</code>, <code>lat</code>, <code>lng</code></li>
<li><code>OfferDao</code> — DAO con <code>insertAll</code> usando <code>OnConflictStrategy.REPLACE</code> para actualizar sin duplicar, más <code>getAll</code>, <code>getById</code>, <code>clearAll</code> y <code>count</code></li>
<li>Cada fetch exitoso de red llama <code>offerDao().insertAll()</code> — las ofertas persisten entre reinicios sin necesidad de red</li>
</ul>
<h4>SharedPreferences — perfil offline (5 pts)</h4>
<ul>
<li><code>TokenManager.saveUserProfile()</code> guarda <code>name</code>, <code>email</code>, <code>major</code>, <code>role</code>, <code>language</code>, <code>isDarkMode</code> en SharedPreferences</li>
<li>Se escribe al hacer login o registro, se lee en <code>restoreSession()</code> cuando la red falla — el estudiante no pierde sesión por falta de conexión</li>
</ul>
<h4>SharedPreferences — cola calendario (5 pts)</h4>
<ul>
<li><code>CalendarSyncManager</code> serializa los eventos de calendario pendientes como JSON bajo la clave <code>pending_calendar_events</code> en SharedPreferences</li>
<li>Si no hay red al agregar una oferta al calendario, el evento queda en cola. <code>syncPendingEvents()</code> los procesa automáticamente cuando vuelve la conexión</li>
</ul>
<h3>Código — buscar en Android Studio</h3>
<h4>BD Local Relacional — Room (10 pts)</h4>
<pre><code>Isabella — Sprint 3: Local Storage — Room Database
Archivo: data/local/GoatlyDatabase.kt
</code></pre>
<pre><code class="language-kotlin">// Isabella — Sprint 3: Local Storage — Room Database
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
</code></pre>
<h4>SharedPreferences — perfil offline (5 pts)</h4>
<pre><code>Isabella — Sprint 3: Eventual Connectivity — persist profile for offline restore
Archivo: data/network/TokenManager.kt → saveUserProfile()
</code></pre>
<pre><code class="language-kotlin">fun saveUserProfile(user: UserModel) {
    prefs?.edit()
        ?.putString(KEY_USER_NAME, user.name)
        ?.putString(KEY_USER_EMAIL, user.email)
        ?.putString(KEY_USER_MAJOR, user.major)
        ?.putString(KEY_USER_ROLE, user.role)
        ?.putString(KEY_USER_LANGUAGE, user.language)
        ?.putBoolean(KEY_USER_DARK_MODE, user.isDarkMode)
        ?.apply()
}
</code></pre>
<h4>SharedPreferences — cola calendario (5 pts)</h4>
<pre><code>Isabella — Sprint 3: Local Storage — calendar queue in SharedPreferences
Archivo: data/network/CalendarSyncManager.kt → enqueuePendingEvent()
</code></pre>
<pre><code class="language-kotlin">private fun enqueuePendingEvent(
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
</code></pre>
<h3>¿Cómo demostrarlo?</h3>
<ol>
<li>Con red, filtrar Logcat por <code>GOATLY</code>:</li>
</ol>
<pre><code>Offers fetched from network and stored in LRU cache (81 items)
Offers persisted to Room (81 rows)
</code></pre>
<ol start="2">
<li>Apagar internet, cerrar y reabrir app:</li>
</ol>
<pre><code>Network failed — serving 81 offers from Room
</code></pre>
<ol start="3">
<li>Mostrar <code>GoatlyDatabase.kt</code>, <code>OfferDao.kt</code>, <code>OfferEntity.kt</code></li>
<li>Mostrar <code>TokenManager.saveUserProfile()</code> y <code>CalendarSyncManager.enqueuePendingEvent()</code></li>
</ol>
<hr>
<h2>4. Eventual Connectivity — 5 Niveles de Fallback</h2>
<h3>¿Qué se hizo?</h3>
<p>La app nunca muestra una pantalla bloqueada por falta de red. Se implementaron 5 niveles de fallback para ofertas, session restore offline para no forzar re-login, y cola de calendario que se sincroniza cuando vuelve la red.</p>
<h3>¿Cómo se hizo?</h3>
<p><strong>Los 5 niveles en <code>ApiOfferRepository.getAllSuspend()</code></strong></p>

Nivel | Condición | Fuente
-- | -- | --
1 | Cache fresco (TTL < 5 min) | OfferCache.getAll() — sin llamada de red
2 | Red disponible | Fetch + actualiza cache + persiste en Room
3 | Red falla, cache tiene datos | OfferCache.getAllStale() — aunque TTL expiró
4 | Red falla, cache vacío | GoatlyDatabase.offerDao().getAll()
5 | Todo falla | MockOfferRepository — último recurso

</body></html><!--EndFragment-->
</body>
</html>