# Decompose Android — Паттерны навигации

## Вложенная навигация (Stack внутри Stack)

```kotlin
// Нижняя навигация: у каждого таба свой back-стек
class DefaultRootComponent(ctx: ComponentContext) : ComponentContext by ctx {

    private val pagesNavigation = PagesNavigation<TabConfig>()

    val pages: Value<ChildPages<TabConfig, TabChild>> =
        childPages(
            source = pagesNavigation,
            serializer = TabConfig.serializer(),
            initialPages = {
                Pages(
                    items = listOf(TabConfig.Feed, TabConfig.Search, TabConfig.Profile),
                    selectedIndex = 0,
                )
            },
            childFactory = ::createTab,
        )

    private fun createTab(config: TabConfig, ctx: ComponentContext): TabChild =
        when (config) {
            TabConfig.Feed    -> TabChild.Feed(DefaultFeedTabComponent(ctx))
            TabConfig.Search  -> TabChild.Search(DefaultSearchTabComponent(ctx))
            TabConfig.Profile -> TabChild.Profile(DefaultProfileTabComponent(ctx))
        }

    fun selectTab(index: Int) = pagesNavigation.select(index)
}

// Каждый таб-компонент держит свой StackNavigation
class DefaultFeedTabComponent(ctx: ComponentContext) : ComponentContext by ctx {
    private val navigation = StackNavigation<FeedConfig>()

    val stack: Value<ChildStack<FeedConfig, FeedChild>> =
        childStack(
            source = navigation,
            serializer = FeedConfig.serializer(),
            initialConfiguration = FeedConfig.List,
            handleBackButton = true,
            childFactory = ::createChild,
        )
}
```

## Диалог + Stack одновременно

```kotlin
class DefaultFeatureComponent(ctx: ComponentContext) : ComponentContext by ctx {

    // Основная навигация
    private val stackNavigation = StackNavigation<ScreenConfig>()
    val stack: Value<ChildStack<ScreenConfig, ScreenChild>> = childStack(...)

    // Наложение диалога
    private val dialogNavigation = SlotNavigation<DialogConfig>()
    val dialog: Value<ChildSlot<DialogConfig, DialogChild>> =
        childSlot(
            source = dialogNavigation,
            serializer = DialogConfig.serializer(),
            handleBackButton = true,  // закрыть по кнопке «назад»
        ) { config, ctx -> createDialog(config, ctx) }

    fun showConfirmDialog(message: String) =
        dialogNavigation.activate(DialogConfig.Confirm(message))

    fun dismissDialog() = dialogNavigation.dismiss()
}

// В Compose
@Composable
fun FeatureContent(component: FeatureComponent) {
    Box {
        Children(stack = component.stack.subscribeAsState().value) { child ->
            // контент экрана
        }

        // Наложение диалога
        component.dialog.subscribeAsState().value.child?.instance?.also { dialog ->
            when (dialog) {
                is DialogChild.Confirm -> ConfirmDialogContent(dialog.component)
            }
        }
    }
}
```

## Deep Links

```kotlin
// Определяем роутер в Root
class DefaultRootComponent(
    ctx: ComponentContext,
    deepLink: DeepLink = DeepLink.None,
) : ComponentContext by ctx {

    private val navigation = StackNavigation<Config>()

    init {
        // Для deep link сразу пушим нужные экраны
        when (deepLink) {
            is DeepLink.PostDetail -> navigation.navigate { stack ->
                stack + Config.Post(deepLink.postId)
            }
            DeepLink.None -> Unit
        }
    }

    sealed interface DeepLink {
        data object None : DeepLink
        data class PostDetail(val postId: Long) : DeepLink
    }
}

// В Activity
val deepLink = intent?.data?.let { parseDeepLink(it) } ?: DeepLink.None
val root = DefaultRootComponent(defaultComponentContext(), deepLink)
```

## Передача результата (дочерний → родительский компонент)

```kotlin
// Вместо общего ViewModel — колбэк-лямбды:

interface EditComponent {
    fun onSaveClicked()
    fun onCancelClicked()
}

class DefaultEditComponent(
    ctx: ComponentContext,
    private val itemId: Long,
    private val onSaved: (updatedItem: Item) -> Unit,   // колбэк с результатом
    private val onCancelled: () -> Unit,
) : EditComponent, ComponentContext by ctx {

    override fun onSaveClicked() {
        // ... логика сохранения ...
        onSaved(updatedItem)  // передаём результат родителю
    }

    override fun onCancelClicked() = onCancelled()
}

// Родитель обрабатывает результат:
private fun createChild(config: Config, ctx: ComponentContext): Child =
    when (config) {
        is Config.Edit -> Child.Edit(
            DefaultEditComponent(
                ctx = ctx,
                itemId = config.id,
                onSaved = { item ->
                    navigation.pop()    // возвращаемся назад
                    updateItem(item)    // обновляем состояние
                },
                onCancelled = navigation::pop,
            )
        )
        // ...
    }
```

## Совместное использование Web/Desktop истории (KMP)

```kotlin
// Для Compose for Web / Desktop — WebHistoryController
val historyController = WebHistoryController()

// В Root подписываемся на изменения истории
init {
    historyController.attach(
        navigator = navigation,
        serializer = Config.serializer(),
        stack = stack,
        getPath = { config -> "/" + config.toPath() },  // Config → URL
        getConfig = { path -> path.toConfig() },        // URL → Config
    )
}
```