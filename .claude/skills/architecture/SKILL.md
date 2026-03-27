---
name: decompose-android
description: >
  Архитектурный skill для Android-приложений на библиотеке Decompose (Arkivanov) + Kotlin Multiplatform.
  Используй этот skill для ЛЮБОЙ задачи на Android (или KMP), связанной с навигацией, декомпозицией
  компонентов, экранами или фичами, построенными на Decompose. Триггеры: создание новых экранов и фич
  с Decompose, написание компонентов на базе ComponentContext, построение навигации через
  StackNavigation / SlotNavigation / PagesNavigation, настройка RootComponent и дочерних компонентов,
  интеграция Decompose с Jetpack Compose или XML-вьюхами, обработка кнопки «назад» через BackHandler,
  работа с InstanceKeeper / StateKeeper для сохранения состояния, связка Decompose с MVI (MVIKotlin),
  настройка DI (Koin/Hilt) с Decompose, структурирование общей KMP-логики. Всегда используй этот skill,
  если пользователь упоминает Decompose, ComponentContext, StackNavigation, DefaultComponentContext,
  Child Stack или просит создать экран/фичу в приложении, которое уже использует Decompose.
---

# Decompose — Архитектурный Skill для Android

Decompose — это KMP-библиотека Аркиванова для **lifecycle-aware декомпозиции компонентов с навигацией**.
Представь дерево компонентов, где каждый узел имеет свой `ComponentContext` (lifecycle, хранение состояния,
хранение экземпляров, обработчик «назад»).

---

## Ключевая модель

```
ComponentContext
 ├── lifecycle        → ComponentLifecycle (CREATED → STARTED → RESUMED → ...)
 ├── stateKeeper     → Переживает смерть процесса (Parcelable-состояние)
 ├── instanceKeeper  → Переживает смену конфигурации (не-Parcelable, например CoroutineScope)
 ├── backHandler     → Регистрация колбэков на кнопку «назад» с приоритетом
 └── childContext()  → Создаёт дочерний ComponentContext (пробрасывает lifecycle вниз)
```

Каждый компонент — просто класс, принимающий `ComponentContext` первым параметром конструктора.
**Базовый класс не нужен** — только интерфейсы + делегирование.

---

## Структура проекта

```
feature-name/
├── api/
│   └── FeatureComponent.kt          # Публичный интерфейс (что видит родитель)
├── internal/
│   ├── FeatureComponentImpl.kt      # Реализация с ComponentContext
│   ├── FeatureStore.kt              # Бизнес-логика (MVIKotlin Store или аналог)
│   └── children/
│       ├── ChildAComponent.kt
│       └── ChildBComponent.kt
└── ui/
    └── FeatureContent.kt            # Composable / привязка к Fragment
```

Подробная структура нескольких модулей → читай `references/project-structure.md`

---

## Анатомия компонента

### Минимальный компонент

```kotlin
interface CounterComponent {
    val model: Value<Model>
    fun onIncrement()
    fun onDecrement()

    data class Model(val count: Int)
}

class CounterComponentImpl(
    componentContext: ComponentContext,
    private val onFinished: () -> Unit,
) : CounterComponent, ComponentContext by componentContext {

    private val _model = MutableValue(CounterComponent.Model(count = 0))
    override val model: Value<CounterComponent.Model> = _model

    override fun onIncrement() { _model.reduce { it.copy(count = it.count + 1) } }
    override fun onDecrement() { _model.reduce { it.copy(count = it.count - 1) } }
}
```

### Корутины в компоненте

```kotlin
class MyComponentImpl(
    componentContext: ComponentContext,
) : ComponentContext by componentContext {

    // Переживает смену конфигурации, отменяется при уничтожении компонента
    private val scope: CoroutineScope = instanceKeeper.getOrCreate {
        object : InstanceKeeper.Instance {
            val scope = CoroutineScope(SupervisorJob() + Dispatchers.Main)
            override fun onDestroy() { scope.cancel() }
        }
    }.scope

    init {
        scope.launch { /* работа */ }
    }
}
```

---

## Паттерны навигации

Decompose предоставляет три навигационных примитива:

| Примитив | Сценарий использования | Класс |
|----------|------------------------|-------|
| **Child Stack** | Линейный стек «назад» (экраны A → B → C) | `StackNavigation` |
| **Child Slot** | Опциональный одиночный дочерний элемент (диалоги, шторки) | `SlotNavigation` |
| **Child Pages** | Фиксированное число страниц (табы, онбординг) | `PagesNavigation` |

### Child Stack — самый распространённый

```kotlin
// 1. Sealed-конфиг (обязательно Parcelable для восстановления состояния)
@Serializable
sealed class Config : Parcelable {
    @Serializable data object List : Config()
    @Serializable data class Detail(val id: Long) : Config()
    @Serializable data class Edit(val id: Long) : Config()
}

// 2. В родительском компоненте
class RootComponentImpl(
    componentContext: ComponentContext,
) : RootComponent, ComponentContext by componentContext {

    private val navigation = StackNavigation<Config>()

    val stack: Value<ChildStack<Config, RootComponent.Child>> =
        childStack(
            source = navigation,
            serializer = Config.serializer(),
            initialConfiguration = Config.List,
            handleBackButton = true,   // автоматический pop по кнопке «назад»
            childFactory = ::createChild,
        )

    private fun createChild(config: Config, ctx: ComponentContext): RootComponent.Child =
        when (config) {
            Config.List        -> RootComponent.Child.List(ListComponentImpl(ctx, ::onItemSelected))
            is Config.Detail   -> RootComponent.Child.Detail(DetailComponentImpl(ctx, config.id))
            is Config.Edit     -> RootComponent.Child.Edit(EditComponentImpl(ctx, config.id))
        }

    private fun onItemSelected(id: Long) = navigation.push(Config.Detail(id))

    fun onEditClicked(id: Long) = navigation.push(Config.Edit(id))
    fun onBackClicked() = navigation.pop()
}
```

### Child Slot — диалоги / модальные окна

```kotlin
private val dialogNavigation = SlotNavigation<DialogConfig>()

val dialog: Value<ChildSlot<DialogConfig, DialogComponent>> =
    childSlot(
        source = dialogNavigation,
        serializer = DialogConfig.serializer(),
        handleBackButton = true,
    ) { config, ctx -> DialogComponentImpl(ctx, config) }

fun showDialog(config: DialogConfig) = dialogNavigation.activate(config)
fun dismissDialog() = dialogNavigation.dismiss()
```

### Child Pages — нижняя навигация по табам

```kotlin
private val pagesNavigation = PagesNavigation<TabConfig>()

val pages: Value<ChildPages<TabConfig, TabComponent>> =
    childPages(
        source = pagesNavigation,
        serializer = TabConfig.serializer(),
        initialPages = { Pages(items = TabConfig.all, selectedIndex = 0) },
        childFactory = ::createTab,
    )

fun selectTab(index: Int) = pagesNavigation.select(index)
```

Сложные примеры вложенной навигации → читай `references/navigation-patterns.md`

---

## Интеграция с Compose

```kotlin
// В Activity / Fragment
setContent {
    val stack by root.stack.subscribeAsState()
    Children(
        stack = stack,
        animation = stackAnimation(fade() + scale()),
    ) { child ->
        when (val instance = child.instance) {
            is RootComponent.Child.List   -> ListContent(instance.component)
            is RootComponent.Child.Detail -> DetailContent(instance.component)
            is RootComponent.Child.Edit   -> EditContent(instance.component)
        }
    }
}
```

Для Slot:
```kotlin
val dialog by root.dialog.subscribeAsState()
dialog.child?.instance?.also { DialogContent(it) }
```

---

## Сохранение состояния

### stateKeeper — смерть процесса (нужен Parcelable)

```kotlin
@Serializable
data class SavedState(val query: String, val page: Int)

// Восстановить или инициализировать
private var savedState: SavedState =
    stateKeeper.consume(key = "MY_STATE", strategy = SavedState.serializer())
        ?: SavedState(query = "", page = 0)

init {
    stateKeeper.register(key = "MY_STATE", strategy = SavedState.serializer()) { savedState }
}
```

### instanceKeeper — смена конфигурации (Parcelable не нужен)

```kotlin
private val viewModel: MyViewModel = instanceKeeper.getOrCreate { MyViewModel() }

class MyViewModel : InstanceKeeper.Instance {
    val state = MutableStateFlow(UiState())
    override fun onDestroy() { /* очистка ресурсов */ }
}
```

---

## Обработка кнопки «назад»

```kotlin
private val backCallback = BackCallback(priority = BackCallback.PRIORITY_DEFAULT) {
    // кастомная логика: сначала свернуть поиск, потом pop
    if (searchExpanded) collapseSearch() else navigation.pop()
}

init {
    backHandler.register(backCallback)
    // динамически включаем/выключаем:
    backCallback.isEnabled = true
}
```

---

## Интеграция с DI

### Koin

```kotlin
val featureModule = module {
    factory { params -> FeatureComponentImpl(params.get(), get()) }
}

// В родительском компоненте
private fun createChild(config: Config, ctx: ComponentContext): Child =
    when (config) {
        Config.Feature -> Child.Feature(getKoin().get { parametersOf(ctx) })
    }
```

### Hilt (только Android, Activity-scoped)

```kotlin
@AndroidEntryPoint
class MainActivity : ComponentActivity() {
    @Inject lateinit var rootComponentFactory: RootComponent.Factory

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val root = rootComponentFactory.create(defaultComponentContext())
        setContent { RootContent(root) }
    }
}
```

---

## Настройка в Activity

```kotlin
class MainActivity : ComponentActivity() {
    private val root by lazy {
        RootComponentImpl(defaultComponentContext())
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { RootContent(root) }
    }
}
```

`defaultComponentContext()` связывает lifecycle Activity, SavedState и BackDispatcher.

---

## Частые ошибки и правила

1. **Config обязан быть Parcelable/Serializable** — используй `@Parcelize` или `kotlinx.serialization`.
2. **Никогда не храни сам `ComponentContext`** — делегируй: `class Foo(ctx: ComponentContext) : ComponentContext by ctx`.
3. **Не создавай корутин-скоупы через `GlobalScope`** — всегда привязывай к lifecycle через `instanceKeeper`.
4. **`childStack` с `handleBackButton = true` жадный** — ставь только на верхний навигатор, который должен перехватывать «назад».
5. **Дочерние компоненты по умолчанию пересоздаются при смене конфигурации** — используй `instanceKeeper` для тяжёлых объектов.
6. **Не клади UI-состояние в Config** — Config это навигационное состояние, держи его минимальным и сериализуемым.

---

## Версии зависимостей (2024)

```toml
[versions]
decompose = "3.1.0"
essenty  = "2.1.0"   # примитивы ComponentContext

[libraries]
decompose                    = { module = "com.arkivanov.decompose:decompose", version.ref = "decompose" }
decompose-extensions-compose = { module = "com.arkivanov.decompose:extensions-compose", version.ref = "decompose" }
essenty-lifecycle            = { module = "com.arkivanov.essenty:lifecycle", version.ref = "essenty" }
essenty-statekeeper          = { module = "com.arkivanov.essenty:state-keeper", version.ref = "essenty" }
essenty-instancekeeper       = { module = "com.arkivanov.essenty:instance-keeper", version.ref = "essenty" }
essenty-backhandler          = { module = "com.arkivanov.essenty:back-handler", version.ref = "essenty" }
```

---

## Файлы с расширенной документацией

- `references/project-structure.md` — подробная структура мульти-модульного проекта с Decompose
- `references/navigation-patterns.md` — вложенная навигация, deep links, передача результата через колбэки
- `references/mvi-integration.md` — связка Decompose с MVIKotlin (Store, Executor, Reducer)
- `references/testing.md` — юнит-тестирование компонентов через TestComponentContext