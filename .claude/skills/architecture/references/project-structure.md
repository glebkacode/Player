# Decompose Android — Структура проекта

## Мульти-модульная структура

```
app/                            # Только точка входа Android
├── src/main/
│   ├── MainActivity.kt         # setContent { RootContent(root) }
│   └── AndroidManifest.xml

shared/                         # KMP-модуль (опционально для чистого Android)
├── commonMain/
│   ├── root/
│   │   ├── RootComponent.kt            # интерфейс
│   │   └── DefaultRootComponent.kt     # реализация
│   ├── feature-list/
│   │   ├── ListComponent.kt
│   │   └── DefaultListComponent.kt
│   ├── feature-detail/
│   │   ├── DetailComponent.kt
│   │   └── DefaultDetailComponent.kt
│   └── di/
│       └── ComponentFactory.kt         # фабричные функции / Koin-модули
└── androidMain/
    └── ...                             # Android-специфичные переопределения

ui/                             # Compose UI (Android/Desktop)
├── root/
│   └── RootContent.kt
├── feature-list/
│   └── ListContent.kt
└── feature-detail/
    └── DetailContent.kt
```

## Одно-модульная структура (небольшие приложения)

```
src/main/kotlin/com/example/app/
├── root/
│   ├── RootComponent.kt
│   └── RootContent.kt
├── features/
│   ├── home/
│   │   ├── HomeComponent.kt
│   │   ├── HomeComponentImpl.kt
│   │   └── HomeContent.kt
│   ├── profile/
│   │   ├── ProfileComponent.kt
│   │   ├── ProfileComponentImpl.kt
│   │   └── ProfileContent.kt
│   └── settings/
│       ├── SettingsComponent.kt
│       ├── SettingsComponentImpl.kt
│       └── SettingsContent.kt
├── shared/
│   ├── ui/                    # переиспользуемые composable
│   └── utils/
└── MainActivity.kt
```

## Соглашения по именованию

| Роль | Паттерн имени | Пример |
|------|--------------|--------|
| Публичный интерфейс | `XxxComponent` | `ProfileComponent` |
| Реализация по умолчанию | `DefaultXxxComponent` | `DefaultProfileComponent` |
| Альтернативная реализация | `XxxComponentImpl` | `ProfileComponentImpl` |
| Конфиг навигации | `XxxConfig` (sealed) | `ProfileConfig` |
| Sealed-класс дочерних | `XxxComponent.Child` | `RootComponent.Child` |
| Compose-контент | `XxxContent` | `ProfileContent` |
| Состояние/Модель | `XxxComponent.Model` | `ProfileComponent.Model` |

## Шаблон RootComponent

```kotlin
// RootComponent.kt
interface RootComponent {
    val stack: Value<ChildStack<*, Child>>

    sealed class Child {
        class Home(val component: HomeComponent) : Child()
        class Profile(val component: ProfileComponent) : Child()
        class Settings(val component: SettingsComponent) : Child()
    }
}

// DefaultRootComponent.kt
class DefaultRootComponent(
    componentContext: ComponentContext,
    private val userRepository: UserRepository, // зависимости приходят через конструктор
) : RootComponent, ComponentContext by componentContext {

    private val navigation = StackNavigation<Config>()

    override val stack: Value<ChildStack<Config, RootComponent.Child>> =
        childStack(
            source = navigation,
            serializer = Config.serializer(),
            initialConfiguration = Config.Home,
            handleBackButton = true,
            childFactory = ::child,
        )

    private fun child(config: Config, ctx: ComponentContext): RootComponent.Child =
        when (config) {
            Config.Home -> RootComponent.Child.Home(
                DefaultHomeComponent(ctx, ::onGoToProfile)
            )
            Config.Profile -> RootComponent.Child.Profile(
                DefaultProfileComponent(ctx, userRepository, navigation::pop)
            )
            Config.Settings -> RootComponent.Child.Settings(
                DefaultSettingsComponent(ctx, navigation::pop)
            )
        }

    private fun onGoToProfile() = navigation.push(Config.Profile)

    @Serializable
    sealed class Config {
        @Serializable data object Home : Config()
        @Serializable data object Profile : Config()
        @Serializable data object Settings : Config()
    }
}
```