# Decompose — Тестирование

## TestComponentContext

Decompose поставляет `TestComponentContext` для юнит-тестов — Android-инструментарий не нужен.

```kotlin
// build.gradle.kts
testImplementation("com.arkivanov.decompose:decompose", version)
// TestComponentContext входит в основной артефакт
```

## Базовый тест компонента

```kotlin
class CounterComponentTest {

    private val context = TestComponentContext()

    private fun createComponent() = DefaultCounterComponent(
        componentContext = context,
        storeFactory = DefaultStoreFactory(),
    )

    @Test
    fun `начальное значение счётчика — ноль`() {
        val component = createComponent()
        assertEquals(0, component.model.value.count)
    }

    @Test
    fun `инкремент увеличивает счётчик`() {
        val component = createComponent()
        component.onIncrement()
        assertEquals(1, component.model.value.count)
    }
}
```

## Тестирование навигации (Stack)

```kotlin
class RootComponentTest {

    private val context = TestComponentContext()
    private val component = DefaultRootComponent(context)

    @Test
    fun `начальный экран — Home`() {
        val active = component.stack.value.active
        assertTrue(active.instance is RootComponent.Child.Home)
    }

    @Test
    fun `переход к детальному экрану добавляет элемент в стек`() {
        (component.stack.value.active.instance as RootComponent.Child.Home)
            .component.onItemClicked(id = 42L)

        val stack = component.stack.value
        assertEquals(2, stack.items.size)
        val top = stack.active.instance
        assertTrue(top is RootComponent.Child.Detail)
        assertEquals(42L, (top as RootComponent.Child.Detail).component.itemId)
    }

    @Test
    fun `нажатие «назад» убирает верхний элемент стека`() {
        // Открываем детальный экран
        (component.stack.value.active.instance as RootComponent.Child.Home)
            .component.onItemClicked(id = 1L)
        assertEquals(2, component.stack.value.items.size)

        // Симулируем нажатие «назад»
        context.backHandler.back()

        assertEquals(1, component.stack.value.items.size)
        assertTrue(component.stack.value.active.instance is RootComponent.Child.Home)
    }
}
```

## Тестирование событий жизненного цикла

```kotlin
@Test
fun `компонент перестаёт загружать данные при паузе`() {
    val component = createComponent()

    context.lifecycle.resume()  // переходим в RESUMED

    context.lifecycle.pause()   // пауза

    assertFalse(component.model.value.isLoading)
}
```

## Тестирование с корутинами

```kotlin
@OptIn(ExperimentalCoroutinesApi::class)
class AsyncComponentTest {

    @get:Rule val mainDispatcherRule = MainDispatcherRule()

    private val fakeRepository = FakeItemRepository()
    private val context = TestComponentContext()

    @Test
    fun `загружает элементы при запуске`() = runTest {
        fakeRepository.items = listOf(Item(1, "Тест"))
        val component = DefaultListComponent(context, fakeRepository)

        advanceUntilIdle()

        assertEquals(1, component.model.value.items.size)
    }
}
```

## Фейковые компоненты для UI-тестов

Для Compose UI-тестов создавай фейковые реализации:

```kotlin
class FakeCounterComponent(initialCount: Int = 0) : CounterComponent {
    private val _model = MutableValue(CounterComponent.Model(initialCount, initialCount > 0))
    override val model: Value<CounterComponent.Model> = _model

    override fun onIncrement() = _model.reduce { it.copy(count = it.count + 1) }
    override fun onDecrement() = _model.reduce { it.copy(count = it.count - 1) }
}

// В Compose-тесте:
@Test
fun `отображает счётчик`() {
    composeTestRule.setContent {
        CounterContent(FakeCounterComponent(initialCount = 5))
    }
    composeTestRule.onNodeWithText("5").assertIsDisplayed()
}
```

## Советы

- Используй `TestComponentContext()` — в нём есть `TestLifecycle`, `TestStateKeeper`, `TestInstanceKeeper`, `TestBackHandler`
- **Не** тестируй навигацию внутри `Store` — тестируй её на уровне компонента
- Используй `Value.value` для синхронного чтения состояния в assert-ах
- Собирай события `Value` через `component.model.subscribe { ... }` для реактивных проверок