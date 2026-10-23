[English](Kit-Media) | **Русский**

Готовые расширения для медиа и данных: карточки видео, эмодзи-шорткоды, шорткоды Hugo и Jekyll,
таблицы из CSV и карточка свойств для front matter. По умолчанию выключены и подключаются каждое одной
строкой (`xmlns:md="https://github.com/porohkun/Beresta.Markdown.Wpf"`), как
[плашки](Kit-Callouts-ru#подключение).

![Карточка свойств, карточка видео, карточка-ссылка и таблица из CSV](images/kit-media-ru.png)

**`MainWindow.xaml`**:

```xml
<md:MarkdownViewer Markdown="{Binding Text}">
    <md:MarkdownViewer.Extensions>
        <md:VideoCards />
        <md:EmojiShortcodes />
        <md:Shortcodes />
        <md:CsvTables />
        <md:PropertiesCard />
    </md:MarkdownViewer.Extensions>
</md:MarkdownViewer>
```

## Карточки видео

`VideoCards`: картинка-ссылка на видео YouTube, Vimeo или RuTube — так видео показывают в README —
становится карточкой: превью, название из alt и значок воспроизведения. Картинка, у которой адрес —
видео, тоже становится карточкой: превью по адресу видео даёт YouTube, Vimeo и RuTube не дают, и их
карточка без превью. Щелчок идёт путём [ссылок](Application-Links-ru): событие `Navigate`, затем
открыватель ссылок.

**Любой `.md`-файл**:

```markdown
[![Обзор релиза](cover.png)](https://www.youtube.com/watch?v=VIDEO_ID)

![Демо](https://youtu.be/VIDEO_ID)
```

Превью грузит [загрузчик картинок](Images-ru#свой-загрузчик) вьюера. `LoadThumbnails="False"` не пускает
карточки в сеть: превью из интернета не грузится, локальное — грузится.

```xml
<md:VideoCards LoadThumbnails="False" />
```

## Эмодзи-шорткоды

`EmojiShortcodes`: имена эмодзи GitHub — `:smile:`, `:rocket:`, `:white_check_mark:` — становятся
эмодзи. Смайлики вида `:)` остаются текстом.

WPF рисует эмодзи одним цветом: цветных шрифтов в нём нет, и эмодзи берёт цвет текста вокруг.

## Шорткоды

`Shortcodes`: `{{< имя аргументы >}}` и `{{% имя аргументы %}}` из Hugo и `{% имя аргументы %}` из
Jekyll — виджеты по имени. Аргументы делятся пробелами, аргумент с пробелами берётся в кавычки,
`ключ=значение` — именованный аргумент. Шорткод, который никто не обрабатывает, остаётся текстом.

| Имя | Аргументы | Становится |
|---|---|---|
| `youtube` | id видео, название | карточкой видео |
| `vimeo` | id видео, название | карточкой видео без превью |
| `gist` | `user/id` или `user id` | карточкой-ссылкой на gist |
| `pdf` | адрес | карточкой-ссылкой с именем файла |
| `toc` | — | [оглавлением](Kit-Links-ru#оглавление) на месте, когда шорткод — отдельный абзац |

**Любой `.md`-файл**:

```markdown
{{< youtube VIDEO_ID "Обзор релиза" >}}

{% pdf "docs/guide.pdf" %}

{{< toc >}}
```

Карточки видео из шорткодов слушаются `LoadThumbnails` у `Shortcodes` — так же, как в `VideoCards`.

Свои имена приложение добавляет в `Handlers`. Обработчик получает шорткод — имя, аргументы,
именованные аргументы — и возвращает модель виджета: строчный виджет встаёт в строку, блочный —
вместо абзаца, в котором только этот шорткод. `null` оставляет шорткод текстом. Со своими
обработчиками длинный текст разбирается в потоке интерфейса, если объект метода каждого обработчика
не помечен `IMdBackgroundSafe`, — см. [Живой предпросмотр](Live-Preview-ru#длинный-текст-в-фоне).

**`MainWindow.xaml.cs`**, в конструкторе окна после `InitializeComponent()`
(`using Beresta.Markdown.Wpf.Kit;`, `using Beresta.Markdown.Wpf.ViewModels;`):

```csharp
var shortcodes = new Shortcodes();
shortcodes.Handlers["kbd"] = shortcode => new RunVm(string.Join(" ", shortcode.Arguments), Kbd: true);
Viewer.Extensions.Add(shortcodes);
```

Теперь `{{< kbd Ctrl+Shift+P >}}` — клавиша. `Argument(имя, номер)` возвращает именованный аргумент, а
без него — аргумент на этом месте. Виджет со своей моделью и шаблоном делается, как в
[Расширениях](Extensions-ru).

## Таблицы из CSV

`CsvTables`: блок кода на `csv` или `tsv` — таблица, первая строка — заголовок. Значения — по правилам
CSV: значение в кавычках держит запятые и переносы строк, `""` внутри него — кавычка; пробелы вокруг
значения без кавычек отбрасываются. Короткие строки добираются пустыми ячейками до самой широкой.

**Любой `.md`-файл**:

````markdown
```csv
Город,Население,"Площадь, км²"
Москва,13 010 112,2561
Новосибирск,1 633 595,502
```
````

Это обычная таблица темы: выделяется по ячейкам и копируется как Markdown таблицей. В исходнике
[редактора](Editor-ru#вид-исходника) блок стоит столбцами по своим разделителям.

## Карточка свойств

`PropertiesCard`: [front matter](How-It-Renders-ru#front-matter-не-рисуется) в начале документа — таблица
«ключ — значение»: `ключ: значение` в кавычках и без; списки `[a, b]` и строки `- a` — одной строкой
через запятую; текст `|` и `>` сохраняет строки; вложенное показывается текстом. Текст блока
по-прежнему в `FrontMatter`, а разбор YAML для своих нужд — дело приложения.

**Любой `.md`-файл**:

```markdown
---
title: Заметки к релизу
tags: [релиз, wpf]
author:
  name: Иван
---
```

Скопированная как Markdown целиком, карточка отдаёт front matter, как он написан.

### Правка значений

Пока включены `AreControlsEditable` и `IsFrontMatterEditable`, значение правится по своему типу, крестик
удаляет свойство, а последняя строка добавляет новое. Каждая правка идёт через `SourceEditRequested`, как
отметка задачи, — см. [Списки задач](Task-Lists-ru#отметка-задач); в [редакторе](Editor-ru#front-matter)
она попадает в его отмену. Вложенные и многострочные значения, словари `{…}`, якоря, ссылки на якоря и
теги только показываются.

![Карточка свойств по типам](images/properties-types-ru.png)

| Тип | Какие значения | Чем правится | Как пишется |
|---|---|---|---|
| `Text` | остальные | поле ввода: Enter и уход фокуса пишут значение, Esc возвращает записанное | так, как было записано прежнее значение, — см. ниже |
| `Bool` | `true`, `false`, `yes`, `no`, `on`, `off` без кавычек | флажок | `true` или `false`; значение, записанное `yes` или `on`, — своим словом в том же регистре |
| `Date` | дата `yyyy-MM-dd` | `DatePicker` | `yyyy-MM-dd` без кавычек |
| `List` | `[a, b]` и строки `- a` | чипы с крестиком и поле для нового пункта: Enter его добавляет | списком того же вида, каждый пункт — простым значением, пока оно прочтётся так же, иначе в двойных кавычках; в пункте может быть запятая |

Крестик строки удаляет все строки её свойства. Строка добавления принимает ключ и пишет строку `ключ: `
перед закрывающей `---`; ключ с `: ` или ` #` внутри или знаком разметки YAML в начале встаёт в двойные
кавычки, а ключ, который в карточке уже есть, не добавляется. Markdig читает `---` сразу после `---` как
две черты, поэтому в пустом front matter между ними остаётся строка: пустая или комментарий.

**`MainWindow.xaml`**:

```xml
<md:MarkdownViewer Markdown="{Binding Text, Mode=TwoWay}" AreControlsEditable="True" IsFrontMatterEditable="True">
    <md:MarkdownViewer.Extensions>
        <md:PropertiesCard />
    </md:MarkdownViewer.Extensions>
</md:MarkdownViewer>
```

### Поля приложения

`Fields` перечисляет свойства, которые знает приложение. Тип поля сильнее догадки по значению: поле
`List` показывает простое значение списком из одного пункта и после первой правки пишет его в скобках;
поле без типа даёт только ключ. Ключи полей, которых в карточке ещё нет, предлагает строка добавления.
Свой тип `X` рисуется шаблоном `Md.Properties.X.Template` — см. [Вид](#вид); без шаблона — текстом.

**`MainWindow.xaml`**:

```xml
<md:MarkdownViewer Markdown="{Binding Text, Mode=TwoWay}" AreControlsEditable="True" IsFrontMatterEditable="True">
    <md:MarkdownViewer.Extensions>
        <md:PropertiesCard>
            <md:PropertiesCard.Fields>
                <md:MdPropertyField Key="tags" Type="List" />
                <md:MdPropertyField Key="draft" Type="Bool" />
                <md:MdPropertyField Key="date" Type="Date" />
                <md:MdPropertyField Key="author" />
            </md:PropertiesCard.Fields>
        </md:PropertiesCard>
    </md:MarkdownViewer.Extensions>
</md:MarkdownViewer>
```

Текстовое значение пишется так, как было записано прежнее:

| Было | Пишется |
|---|---|
| `ключ: значение` | простым, пока это безопасно, иначе в двойных кавычках с экранированными `"` и `\`; пустое поле оставляет ключ без значения |
| `ключ: 'значение'` | в одинарных кавычках, `'` удваивается |
| `ключ: "значение"` | в двойных кавычках |

Простое значение небезопасно, если начинается или кончается пробелом, содержит `: ` или ` #`,
кончается `:`, начинается с одного из `-?:,[]{}#&*!|>'"%@` или обратной кавычки либо похоже на `true`,
`false`, `null`, `~`, `yes`, `no`, `on`, `off` или число, а прежнее не было похоже. Комментарий после
значения остаётся.

## Вид

| Ключ | Что это |
|---|---|
| `Md.VideoCard.Template` | шаблон карточки видео; `Md.VideoCard.Width`, `.PreviewHeight`, `.TitlePadding`, `.PreviewBackground`, `.PlayBackground`, `.PlayForeground`, `.PlaySize`, `.PlayIcon` (`Geometry` в квадрате: пропорции и сдвиг к оптическому центру — в самой геометрии), `.PlayIconSize` |
| `Md.VideoCard.PreviewStyle` | стиль `MdImage` для превью |
| `Md.LinkCard.Template` | шаблон карточки-ссылки; `Md.LinkCard.Padding`, `.Icon`, `.IconStrokeThickness`, размер и отступ значка `Md.Icon.Size`, `Md.Icon.Margin`; адрес — видом подписи фигуры: `Md.Figure.CaptionForeground`, `Md.Figure.CaptionFontSize` |
| `Md.Card.CornerRadius` | скругление карточки видео и карточки-ссылки |
| `Md.Properties.Template` | шаблон карточки свойств: `md:MdPropertiesPresenter` со строками и строкой добавления; `Md.Properties.KeyStyle` — стиль `MdTextBlock` для ключа |
| `Md.Properties.Text.Template`, `.Bool.Template`, `.Date.Template`, `.List.Template` | шаблоны значения по типу, их выбирает `md:MdPropertyValue`; поле ввода — `md:MdPropertyBox`, оно показывается вместо значения, пока включено его `IsActive`, дата — `md:MdPropertyDatePicker`. Шаблон своего типа пишет командами `MdPropertiesPresenter`: `SetValueCommand`, `AddItemCommand`, `RemoveItemCommand`, `RemoveCommand`, `AddCommand` |
| `Md.Properties.ChipPadding`, `.ChipMargin`, `.ChipCornerRadius` | чипы списка; фон — фон чипа, `Md.Chip.Background` |
| `Md.Properties.RemoveTemplate`, `.RemoveIcon` (`Geometry`), `.RemoveIconSize`, `.RemoveIconStrokeThickness`, `.RemovePadding` | крестик строки и чипа |
| `Md.Properties.Remove`, `.Add`, `.AddItem` | подписи крестика, строки добавления и поля для нового пункта |

Рамки карточек — как у таблицы, `Md.Table.BorderBrush` и `Md.Table.BorderThickness`; столбец ключей
карточки свойств — `Md.Table.HeaderBackground`.
