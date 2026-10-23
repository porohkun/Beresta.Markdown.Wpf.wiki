[English](Theming) | **Русский**

Каждый цвет, размер, отступ и подпись интерфейса вьюера — ключ ресурса `Md.<Блок>.<Свойство>`.
Шаблоны берут их через `DynamicResource`, поэтому ключ, перекрытый в ресурсах приложения, окна или
вьюера, действует сразу — даже на работающем приложении.

![Тот же документ с тёмным набором ключей](images/dark-theme-ru.png)

## Перекрытие ключей

Ключ перекрывают в ресурсах приложения, окна или одного вьюера.

**`App.xaml`**, ресурсы приложения (`xmlns:sys="clr-namespace:System;assembly=System.Runtime"` на
корневом элементе):

```xml
<Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <ResourceDictionary Source="pack://application:,,,/Beresta.Markdown.Wpf;component/Themes/Generic.xaml" />
        </ResourceDictionary.MergedDictionaries>

        <SolidColorBrush x:Key="Md.Paragraph.LinkForeground" Color="#0969DA" />
        <SolidColorBrush x:Key="Md.CodeBlock.Background" Color="#F6F8FA" />
        <sys:Double x:Key="Md.Paragraph.FontSize">15</sys:Double>
    </ResourceDictionary>
</Application.Resources>
```

Один вьюер с текстом помельче:

```xml
<md:MarkdownViewer Markdown="{Binding Text}">
    <md:MarkdownViewer.Resources>
        <sys:Double x:Key="Md.Paragraph.FontSize">12</sys:Double>
    </md:MarkdownViewer.Resources>
</md:MarkdownViewer>
```

Ключ сохраняет тип своего значения по умолчанию: размеры — `sys:Double`, отступы — `Thickness`,
цвета — `Brush`, `Md.List.MarkerWidth` и `Md.Footnote.MarkerWidth` — `GridLength`. Значения по
умолчанию — в [`Themes/Generic.xaml`](https://github.com/porohkun/Beresta.Markdown.Wpf/blob/main/Beresta.Markdown.Wpf/Themes/Generic.xaml).

## Шрифт и цвет текста

Шрифт и цвет текста тема не задаёт: вьюер берёт их у приложения, как `TextBlock`. Ключи
`Md.Paragraph.FontFamily`, `Md.Paragraph.Foreground` и их пары для заголовков задают, только когда
текст во вьюере должен отличаться от остального приложения.

## Тёмная тема

Тёмная тема — ещё один словарь с теми же ключами: его вливают после темы вьюера и убирают, чтобы
вернуться. Цвет текста и фон дают окна приложения — их переключают там же.

**`Themes/MarkdownDark.xaml`**, словарь ресурсов в приложении:

```xml
<ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <SolidColorBrush x:Key="Md.Paragraph.LinkForeground" Color="#58A6FF" />
    <SolidColorBrush x:Key="Md.Heading.LinkForeground" Color="#58A6FF" />
    <SolidColorBrush x:Key="Md.InlineCode.Background" Color="#343942" />
    <SolidColorBrush x:Key="Md.InlineCode.Foreground" Color="#E6EDF3" />
    <SolidColorBrush x:Key="Md.InlineCode.BorderBrush" Color="#3D444D" />
    <SolidColorBrush x:Key="Md.CodeBlock.Background" Color="#161B22" />
    <SolidColorBrush x:Key="Md.CodeBlock.Foreground" Color="#E6EDF3" />
    <SolidColorBrush x:Key="Md.CodeBlock.BorderBrush" Color="#3D444D" />
    <SolidColorBrush x:Key="Md.Code.Keyword.Foreground" Color="#FF7B72" />
    <SolidColorBrush x:Key="Md.Code.Type.Foreground" Color="#FFA657" />
    <SolidColorBrush x:Key="Md.Code.String.Foreground" Color="#A5D6FF" />
    <SolidColorBrush x:Key="Md.Code.Number.Foreground" Color="#79C0FF" />
    <SolidColorBrush x:Key="Md.Code.Comment.Foreground" Color="#8B949E" />
    <SolidColorBrush x:Key="Md.Code.Preprocessor.Foreground" Color="#D2A8FF" />
    <SolidColorBrush x:Key="Md.Code.Tag.Foreground" Color="#7EE787" />
    <SolidColorBrush x:Key="Md.Code.Attribute.Foreground" Color="#79C0FF" />
    <SolidColorBrush x:Key="Md.Code.Inserted.Foreground" Color="#AFF5B4" />
    <SolidColorBrush x:Key="Md.Code.Deleted.Foreground" Color="#FFDCD7" />
    <SolidColorBrush x:Key="Md.Kbd.Background" Color="#161B22" />
    <SolidColorBrush x:Key="Md.Kbd.Foreground" Color="#E6EDF3" />
    <SolidColorBrush x:Key="Md.Kbd.BorderBrush" Color="#3D444D" />
    <SolidColorBrush x:Key="Md.Quote.BorderBrush" Color="#3D444D" />
    <SolidColorBrush x:Key="Md.Table.BorderBrush" Color="#3D444D" />
    <SolidColorBrush x:Key="Md.Table.HeaderBackground" Color="#161B22" />
    <SolidColorBrush x:Key="Md.Callout.Note.Brush" Color="#4493F8" />
    <SolidColorBrush x:Key="Md.Callout.Tip.Brush" Color="#3FB950" />
    <SolidColorBrush x:Key="Md.Callout.Important.Brush" Color="#AB7DF8" />
    <SolidColorBrush x:Key="Md.Callout.Warning.Brush" Color="#D29922" />
    <SolidColorBrush x:Key="Md.Callout.Caution.Brush" Color="#F85149" />
</ResourceDictionary>
```

## Подписи интерфейса

Пункты контекстного меню, имя кнопки копирования кода, заголовки видов плашек и сворачиваемого блока
без своего заголовка, подписи карточки свойств — тоже ключи, по умолчанию английские; редактор добавляет
подписи меню своего исходника, `Md.Source.ContextMenu.*`. Их переводят в ресурсах приложения.

**`App.xaml`**, ресурсы приложения:

```xml
<sys:String x:Key="Md.ContextMenu.Copy">Копировать</sys:String>
<sys:String x:Key="Md.ContextMenu.CopyMarkdown">Копировать как Markdown</sys:String>
<sys:String x:Key="Md.ContextMenu.SelectAll">Выделить всё</sys:String>
<sys:String x:Key="Md.CodeBlock.CopyToolTip">Копировать код</sys:String>
<sys:String x:Key="Md.Callout.Note.Title">Заметка</sys:String>
<sys:String x:Key="Md.Callout.Tip.Title">Совет</sys:String>
<sys:String x:Key="Md.Callout.Important.Title">Важно</sys:String>
<sys:String x:Key="Md.Callout.Warning.Title">Предупреждение</sys:String>
<sys:String x:Key="Md.Callout.Caution.Title">Осторожно</sys:String>
<sys:String x:Key="Md.Details.Title">Подробности</sys:String>
<sys:String x:Key="Md.Properties.Remove">Убрать</sys:String>
<sys:String x:Key="Md.Properties.Add">Добавить свойство</sys:String>
<sys:String x:Key="Md.Properties.AddItem">Добавить пункт</sys:String>
```

## Виды плашек

Вид [плашки](How-It-Renders-ru#плашка-любого-вида) выглядит так, как говорят три ключа:
`Md.Callout.<Вид>.Brush` — цвет черты, значка и заголовка, `Md.Callout.<Вид>.Icon` — `Geometry`,
`Md.Callout.<Вид>.Title` — заголовок. `<Вид>` — вид из Markdown с заглавной первой буквой:
`[!question]` берёт `Md.Callout.Question.*`. Вид со своим `Brush` получает свои цвет и значок, любой
другой рисуется заметкой; вид без своего `Title` подписан своим названием.

**`App.xaml`**, ресурсы приложения:

```xml
<SolidColorBrush x:Key="Md.Callout.Question.Brush" Color="#BF8700" />
<Geometry x:Key="Md.Callout.Question.Icon">F0 M0.5,8 A7.5,7.5 0 1 1 15.5,8 A7.5,7.5 0 1 1 0.5,8 Z M2,8 A6,6 0 1 0 14,8 A6,6 0 1 0 2,8 Z M7,7 L9,7 L9,9 L7,9 Z</Geometry>
<sys:String x:Key="Md.Callout.Question.Title">Вопрос</sys:String>
```

Теперь `> [!QUESTION]` рисуется своим цветом, со своими значком и заголовком.

## Все ключи

| Часть | Ключи |
|---|---|
| Абзац | `Md.Paragraph.FontFamily`\*, `Md.Paragraph.Foreground`\*, `Md.Paragraph.FontSize`, `Md.Paragraph.LinkForeground` |
| Заголовки | `Md.Heading.FontFamily`\*, `Md.Heading.Foreground`\*, `Md.Heading.LinkForeground`; `Md.Heading1.FontSize`, `Md.Heading1.FontWeight`, `Md.Heading1.Margin` и то же для уровней 2–6 |
| Код в строке | `Md.InlineCode.FontFamily`, `.FontSize`, `.Foreground`, `.Background`, `.BorderBrush`, `.BorderThickness`, `.Padding`, `.CornerRadius` |
| Клавиши, `<kbd>` | `Md.Kbd.FontFamily`, `.Foreground`, `.Background`, `.BorderBrush`, `.BorderThickness`, `.Padding`, `.CornerRadius` |
| Блок кода | `Md.CodeBlock.FontFamily`, `.FontSize`, `.Foreground`, `.Background`, `.BorderBrush`, `.BorderThickness`, `.Padding`, `.CornerRadius`, `.LineNumberForeground`, `.LineNumberMargin` |
| Шапка блока кода | `Md.CodeBlock.HeaderFontFamily`\*, `.HeaderForeground`, `.HeaderFontSize`, `.HeaderMargin` |
| Кнопка копирования кода | `Md.CodeBlock.CopyToolTip`, `Md.CodeBlock.CopyIcon`, `Md.CodeBlock.CopiedIcon` (обе `Geometry`), `.CopyIconSize`, `.CopyButtonPadding`, `.CopyButtonMargin`; рамка — `.BorderThickness` и `.CornerRadius` блока |
| Подсветка кода | `Md.Code.<Вид>.Foreground` и стили `Md.Code.<Вид>.Style` для видов `Keyword`, `Type`, `String`, `Number`, `Comment`, `Preprocessor`, `Tag`, `Attribute`, `Inserted`, `Deleted`; `Md.Code.Punctuation.Style` — см. [Блоки кода](Code-Blocks-ru#свой-подсветчик) |
| Цитата | `Md.Quote.BorderBrush`, `.BorderThickness`, `.Padding`, `.Margin` |
| Плашка | `Md.Callout.BorderThickness`, `.Padding`, `.Margin`, `.CornerRadius`, `.Background`, `.ChevronMargin`, `.ContentMargin`; стрелка сворачивания — `Md.Details.MarkerIcon` и `Md.Details.MarkerSize`; для видов `Note`, `Tip`, `Important`, `Warning`, `Caution` и, для [готовых расширений](Kit-Callouts-ru#виды), `Abstract`, `Info`, `Todo`, `Success`, `Question`, `Failure`, `Danger`, `Bug`, `Example`, `Quote` — `Md.Callout.<Вид>.Brush`, `.Icon` (`Geometry`), `.Title` |
| Сворачиваемый блок | `Md.Details.Title`, `.Margin`, `.ContentMargin`, `.MarkerForeground`, `.MarkerIcon` (`Geometry`), `.MarkerSize`, `.MarkerMargin` |
| Заголовки-подписи, подписи, значки | `Md.Title.FontWeight` — заголовки плашек и сворачиваемых блоков, термины списков определений, ключи свойств; `Md.Caption.FontStyle` — подписи фигур и alt-тексты картинок; `Md.Icon.Size`, `Md.Icon.Margin` — значки плашек и карточек-ссылок |
| Список | `Md.List.Margin`, `Md.List.MarkerWidth`, `Md.List.ItemSpacing` |
| Список определений | `Md.DefinitionList.Margin`, `.DefinitionMargin` |
| Таблица | `Md.Table.BorderBrush`, `.BorderThickness`, `.CellPadding`, `.HeaderBackground` |
| Маркер, сокращение | `Md.Marked.Background`, `Md.Abbreviation.UnderlineBrush` |
| Фигура | `Md.Figure.Margin`, `.CaptionForeground`, `.CaptionFontSize` |
| Подвал | `Md.Footer.Margin`, `.Foreground`, `.FontSize` |
| Картинка | `Md.Image.AltForeground` |
| Задача | `Md.Task.Size`, `.Margin`, `.Brush`, `.MarkBrush` |
| Сноска | `Md.Footnote.MarkerWidth`, `Md.Footnote.MarkerForeground`, `Md.Footnote.LinkFontSize` |
| Черта, пустая строка | `Md.HorizontalRule.Margin`, `Md.BlankLine.Height` |
| Номера строк | `Md.Gutter.FontFamily`\*, `Md.Gutter.Foreground`, `.FontSize`, `.Padding` |
| Выделение | `Md.Selection.Brush` |
| Пометки | `Md.Mark.<Имя>.Brush`, `Md.Mark.<Имя>.LineBrush` для имён `Found`, `Current`, `Added`, `Removed`, `Changed`, `Comment` — см. [Пометки и поиск](Search-Highlighting-ru#оформление); `Md.Mark.UnderlineThickness`, `.FrameThickness`, `.CaretThickness`, `.BarWidth`, `.IconSize` |
| Пустые места | `Md.Gap.Brush` — см. [две панели](Source-Lines-and-Two-Panes-ru#пустые-места) |
| Контекстное меню | `Md.ContextMenu` (само меню), `Md.ContextMenu.Copy`, `.CopyMarkdown`, `.SelectAll` |

\* По умолчанию не заданы: значение даёт приложение.

Стили блоков и начертаний целиком — тоже ключи, см. [Стили и шаблоны](Styles-and-Templates-ru).
