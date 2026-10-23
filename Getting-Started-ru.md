[English](Getting-Started) | **Русский**

Вьюер — библиотека: её подключают к приложению WPF, один раз подключают тему и ставят
`MarkdownViewer` туда, где должен быть документ.

Нужны .NET 7 или новее (`net7.0-windows`) и WPF.

## Установка

Пакетом NuGet.

**Терминал**, в папке проекта приложения:

```bash
dotnet add package Beresta.Markdown.Wpf
```

Документация IntelliSense — на английском и русском: Visual Studio с русским интерфейсом показывает
русскую.

Чтобы править Markdown прямо там, где он нарисован, добавьте второй пакет, `Beresta.Markdown.Wpf.Editor`, —
см. [Редактор](Editor-ru#установка).

## Подключение темы

Вьюер рисует блоки шаблонами своей темы, `Themes/Generic.xaml`. Её один раз вливают в ресурсы
приложения: ключи темы работают только оттуда. Без неё вьюер вместо документа показывает подсказку с
этим адресом и пишет то же в `Trace`.

**`App.xaml`**, ресурсы приложения:

```xml
<Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <ResourceDictionary Source="pack://application:,,,/Beresta.Markdown.Wpf;component/Themes/Generic.xaml" />
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
</Application.Resources>
```

Свой словарь, который перекрывает ключи темы, идёт **после** этого — см. [Тема](Theming-ru).

## Показать документ

Своих полос прокрутки у вьюера нет: его ставят в `ScrollViewer`. Другие места для него — в
[Прокрутке и виртуализации](Scrolling-and-Virtualization-ru). Одно пространство имён XAML,
`xmlns:md="https://github.com/porohkun/Beresta.Markdown.Wpf"`, даёт все типы библиотеки: вьюер,
готовые расширения, презентеры — им пользуются примеры этой вики.

**`MainWindow.xaml`**, окно целиком:

```xml
<Window x:Class="YourApp.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:md="https://github.com/porohkun/Beresta.Markdown.Wpf"
        Title="Markdown" Width="800" Height="600">
    <ScrollViewer>
        <md:MarkdownViewer x:Name="Viewer" Margin="24,16" />
    </ScrollViewer>
</Window>
```

**`MainWindow.xaml.cs`**, в конструкторе после `InitializeComponent()`:

```csharp
Viewer.Markdown = """
    # Hello

    This is **Markdown** in a *WPF* window.

    - [x] theme connected
    - [ ] read the wiki
    """;
```

`Markdown` можно привязать: `Markdown="{Binding Text}"`. Новое значение ложится на показанный
документ правками, так что часто меняющийся текст — не проблема, см. [Живой предпросмотр](Live-Preview-ru).

Шрифт и цвет текста вьюер не задаёт: их даёт окно. Тема задаёт только размеры, отступы и акценты.

## Дальше

- Открывать ссылки своего приложения или решать, что происходит с любой ссылкой, —
  [Ссылки приложения](Application-Links-ru).
- Поменять цвета и шрифты, сделать тёмную тему — [Тема](Theming-ru).
- Подключить синтаксис GitHub, Obsidian или другой программы — [Наборы](Kit-Sets-ru).
- Показать чат или ленту — [Прокрутка и виртуализация](Scrolling-and-Virtualization-ru#в-виртуализированном-списке).
- Увидеть всё, что можно настроить и перехватить, — [Настройки и перехват](Settings-and-Hooks-ru).
