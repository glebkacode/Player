# Decompose + MVIKotlin — Интеграция

MVIKotlin — MVI-фреймворк Аркиванова, естественный напарник Decompose.
Store живёт в `instanceKeeper` (переживает смену конфигурации), компонент — мост к UI.

## Определение Store

```kotlin
// CounterStore.kt
interface CounterStore : Store<Intent, State, Label> {

    sealed interface Intent {
        data object Increment : Intent
        data object Decrement : Intent
        data class SetValue(val value: Int) : Intent
    }

    data class State(val count: Int = 0)

    sealed interface Label {
        data class LimitReached(val limit: Int) : Label
    }
}

// CounterStoreFactory.kt
class CounterStoreFactory(private val storeFactory: StoreFactory) {

    fun create(): CounterStore =
        object : CounterStore, Store<CounterStore.Intent, CounterStore.State, CounterStore.Label>
        by storeFactory.create(
            name = "CounterStore",
            initialState = CounterStore.State(),
            bootstrapper = null,
            executorFactory = ::ExecutorImpl,
            reducer = ReducerImpl,
        ) {}

    private inner class ExecutorImpl :
        CoroutineExecutor<CounterStore.Intent, Nothing, CounterStore.State, Msg, CounterStore.Label>() {

        override fun executeIntent(intent: CounterStore.Intent) {
            when (intent) {
                CounterStore.Intent.Increment      -> dispatch(Msg.Increment)
                CounterStore.Intent.Decrement      -> dispatch(Msg.Decrement)
                is CounterStore.Intent.SetValue    -> dispatch(Msg.SetValue(intent.value))
            }
        }
    }

    private object ReducerImpl : Reducer<CounterStore.State, Msg> {
        override fun CounterStore.State.reduce(msg: Msg): CounterStore.State =
            when (msg) {
                Msg.Increment      -> copy(count = count + 1)
                Msg.Decrement      -> copy(count = count - 1)
                is Msg.SetValue    -> copy(count = msg.value)
            }
    }

    private sealed interface Msg {
        data object Increment : Msg
        data object Decrement : Msg
        data class SetValue(val value: Int) : Msg
    }
}
```

## Компонент со Store

```kotlin
interface CounterComponent {
    val model: Value<Model>
    fun onIncrement()
    fun onDecrement()

    data class Model(val count: Int, val canDecrement: Boolean)
}

class DefaultCounterComponent(
    componentContext: ComponentContext,
    storeFactory: StoreFactory,
) : CounterComponent, ComponentContext by componentContext {

    // Store переживает смену конфигурации
    private val store: CounterStore =
        instanceKeeper.getOrCreate { CounterStoreFactory(storeFactory).create() }

    override val model: Value<CounterComponent.Model> =
        store.stateAsValue().map { state ->
            CounterComponent.Model(
                count = state.count,
                canDecrement = state.count > 0,
            )
        }

    init {
        // Обрабатываем побочные эффекты (Labels)
        store.labels
            .onEach { label ->
                when (label) {
                    is CounterStore.Label.LimitReached -> { /* показать снэкбар и т.д. */ }
                }
            }
            .launchIn(coroutineScope())
    }

    override fun onIncrement() = store.accept(CounterStore.Intent.Increment)
    override fun onDecrement() = store.accept(CounterStore.Intent.Decrement)
}
```

## Асинхронный Executor (сеть/база данных)

```kotlin
private inner class ExecutorImpl :
    CoroutineExecutor<Intent, Action, State, Msg, Label>(Dispatchers.Main) {

    // Вызывается при инициализации (замена bootstrapper в корутин-стиле)
    override fun executeAction(action: Action) {
        when (action) {
            Action.LoadInitialData -> scope.launch {
                dispatch(Msg.Loading)
                try {
                    val data = withContext(Dispatchers.IO) { repository.load() }
                    dispatch(Msg.Loaded(data))
                } catch (e: Exception) {
                    dispatch(Msg.Error(e.message ?: "Неизвестная ошибка"))
                }
            }
        }
    }

    override fun executeIntent(intent: Intent) {
        when (intent) {
            is Intent.Refresh -> scope.launch {
                dispatch(Msg.Loading)
                val data = withContext(Dispatchers.IO) { repository.load() }
                dispatch(Msg.Loaded(data))
            }
        }
    }
}
```

## Bootstrapper (начальные побочные эффекты)

```kotlin
storeFactory.create(
    bootstrapper = SimpleBootstrapper(Action.LoadInitialData),
    executorFactory = ::ExecutorImpl,
    // ...
)
```

## Value-расширения для Compose

```kotlin
// stateAsValue() — конвертирует состояние Store в Decompose Value
override val model: Value<Model> = store.stateAsValue().map { it.toModel() }

// В Compose:
val model by component.model.subscribeAsState()
```

## Зависимость: StoreFactory

Передавай `DefaultStoreFactory()` сверху (из Activity) вниз через конструкторы или через DI.

```kotlin
// Koin
val appModule = module {
    single<StoreFactory> { DefaultStoreFactory() }
    // или с логированием:
    single<StoreFactory> { LoggingStoreFactory(DefaultStoreFactory()) }
}
```