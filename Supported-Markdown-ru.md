[English](Supported-Markdown) | **Русский**

Всё, что рисует вьюер, — по строке на элемент разметки: все его записи, чем он включается и в какие
[наборы](Kit-Sets-ru) входит. Как ни запиши элемент, рисуется он одинаково. Как вьюер рисует документ в
целом — в [Как рисует вьюер](How-It-Renders-ru).

Чем включается элемент:

- **всегда** — вьюер рисует его с любым конвейером Markdig;
- **`UseXxx()`** — расширение Markdig из конвейера по умолчанию: включено сразу, а
  [свой конвейер](#включение-и-выключение) без него выключает элемент;
- **`kit:Xxx`** — готовое расширение вьюера: по умолчанию выключено, подключается одной строкой или в
  составе набора.

## Текст

| Элемент | Запись | Чем включается | В наборах |
|---|---|---|---|
| Жирный, курсив | `**жирный**`, `__жирный__`, `*курсив*`, `_курсив_`<br>`<b>`, `<strong>`, `<i>`, `<em>` | всегда | |
| Зачёркнутый | `~~текст~~`<br>`<s>`, `<del>`, `<strike>` | `UseEmphasisExtras()`<br>всегда | |
| Нижний и верхний индекс | `H~2~O`, `x^2^`<br>`<sub>`, `<sup>` | `UseEmphasisExtras()`<br>всегда | |
| Выделение маркером | `==текст==`<br>`<mark>` | `UseEmphasisExtras()`<br>всегда | |
| Вставка | `++текст++`<br>`<ins>`, `<u>` | `UseEmphasisExtras()`<br>всегда | |
| Название произведения | `""название""`<br>`<cite>` | `UseCitations()`<br>всегда | |
| Код в строке | `` `код` ``<br>`<code>` | всегда | |
| Клавиша | `<kbd>Ctrl</kbd>` | всегда | |
| Сокращение — подсказка с расшифровкой у каждого употребления | `*[HTML]: HyperText Markup Language` | `UseAbbreviations()` | |
| Перенос строки | два пробела или `\` в конце строки<br>`<br>` | всегда | |
| Ссылка на символ | `&copy;`, `&laquo;` | всегда | |
| Типографские замены | `"кавычки"`, `--`, `---`, `...`, `<<`, `>>` | `UseSmartyPants()`, по умолчанию выключено — см. [ниже](#включение-и-выключение) | |
| [Эмодзи](Kit-Media-ru#эмодзи-шорткоды) | `:smile:` — имена GitHub; `:)` остаётся текстом | `kit:EmojiShortcodes` | [GitHub](Kit-Set-GitHub-ru), [GitLab](Kit-Set-GitLab-ru), [Чат](Kit-Set-Chat-ru) |
| [Чип](Kit-Text-ru#чипы) | `::текст::`, `::текст::{.success}` | `kit:Chips` | |
| [Код цвета](Kit-Text-ru#коды-цветов) — кружок этого цвета у кода | `` `#0969DA` ``, `` `rgb(9, 105, 218)` ``, `` `hsl(212, 92%, 45%)` `` | `kit:ColorChips` | [GitHub](Kit-Set-GitHub-ru), [GitLab](Kit-Set-GitLab-ru) |
| [Правки](Kit-Text-ru#criticmarkup) | `{++добавлено++}`, `{--удалено--}`, `{~~было~>стало~~}`, `{==выделено==}`, `{>>комментарий<<}` | `kit:CriticMarkup` | |
| [Спойлер](Kit-Text-ru#спойлеры) | `\|\|текст\|\|` | `kit:Spoilers` | [Чат](Kit-Set-Chat-ru) |
| Формула — показывается исходным текстом | `$x^2$`<br>`$$` … `$$` — блоком кода | `UseMathematics()` | |

## Ссылки и медиа

| Элемент | Запись | Чем включается | В наборах |
|---|---|---|---|
| [Ссылка](Links-and-Anchors-ru) | `[текст](адрес "заголовок")`, `[текст][id]` с `[id]: адрес`<br>`<https://example.com>`, `<user@example.com>`<br>`www.example.com`, `https://example.com` в тексте<br>`[Текст заголовка]` — к заголовку с таким текстом<br>`<a href="…" title="…">` | всегда<br>всегда<br>`UseAutoLinks()`<br>`UseAutoIdentifiers()`<br>всегда | |
| [Якорь заголовка](Links-and-Anchors-ru#якоря) | сам, как на GitHub<br>собственный идентификатор Markdig<br>`## Заголовок {#id}` | всегда<br>`UseAutoIdentifiers()`<br>`UseGenericAttributes()` | |
| [Картинка](Images-ru) | `![alt](адрес "заголовок")`<br>размер `{width=120 height=40}`<br>`<img>`, `<a href><img></a>`, `<picture>` | всегда<br>`UseGenericAttributes()`<br>всегда | |
| [Встроенная картинка](Kit-Links-ru#встраивание-картинок) | `![[картинка.png]]`, `![[картинка.png\|200]]` | `kit:WikiEmbeds` | [Obsidian](Kit-Set-Obsidian-ru) |
| [Вики-ссылка](Kit-Links-ru#вики-ссылки) | `[[Страница]]`, `[[Страница#Раздел]]`, `[[Страница\|подпись]]`, `[[#Заголовок]]` | `kit:WikiLinks` | [Obsidian](Kit-Set-Obsidian-ru) |
| [Тег](Kit-Links-ru#теги) | `#тег`, `#вложенный/тег` | `kit:Tags` | [Obsidian](Kit-Set-Obsidian-ru) |
| [Упоминание](Kit-Links-ru#упоминания) | `@имя` | `kit:Mentions` | [GitHub](Kit-Set-GitHub-ru), [Чат](Kit-Set-Chat-ru) |
| [Ссылка на задачу](Kit-Links-ru#ссылки-на-задачи) | `#123`, `org/repo#45`, `PROJ-45` — по твоим шаблонам | `kit:IssueLinks` | [GitHub](Kit-Set-GitHub-ru), [GitLab](Kit-Set-GitLab-ru) |
| [Карточка видео](Kit-Media-ru#карточки-видео) — превью, название, значок воспроизведения | `[![alt](превью)](адрес видео)`, `![alt](адрес видео)` — YouTube, Vimeo, RuTube<br>`{{< youtube id >}}`, `{%youtube id %}`, `{{< vimeo id >}}` | `kit:VideoCards`<br>`kit:Shortcodes` | <br>[HackMD](Kit-Set-HackMD-ru) |
| [Карточка-ссылка](Kit-Media-ru#шорткоды) | `{{< gist user id >}}`, `{% pdf адрес %}` | `kit:Shortcodes` | [HackMD](Kit-Set-HackMD-ru) |
| [Свой шорткод](Kit-Media-ru#шорткоды) | `{{< имя аргументы >}}`, `{% имя аргументы %}` | `kit:Shortcodes` и твой обработчик | [HackMD](Kit-Set-HackMD-ru) |

Без `kit:VideoCards` ссылка на видео — обычная картинка: адрес видео — не картинка, поэтому
показывается её alt.

## Блоки

| Элемент | Запись | Чем включается | В наборах |
|---|---|---|---|
| Заголовок | `# Заголовок` … `###### Заголовок`<br>`Заголовок`, подчёркнутый `===` или `---`<br>`<h1>` … `<h6>` | всегда | |
| Абзац | текст; перенос строки в исходнике — перенос на экране | всегда | |
| Цитата | `> текст` | всегда | |
| [Плашка](Kit-Callouts-ru) — черта, значок и заголовок цвета её вида | `> [!NOTE]`, `> [!TIP]`, `> [!IMPORTANT]`, `> [!WARNING]`, `> [!CAUTION]` и любой другой вид<br>`> [!tip] Заголовок`, свёрнутая `> [!faq]-`, развёрнутая `> [!todo]+`<br>`!!! note "Заголовок"`, свёрнутая `??? note`, развёрнутая `???+ note`<br>`:::tip Заголовок`, `:::danger[Заголовок]` | `UseAlertBlocks()`<br>`kit:ObsidianCallouts`<br>`kit:MkDocsAdmonitions`<br>`kit:CalloutContainers` | <br>[Obsidian](Kit-Set-Obsidian-ru)<br>[MkDocs](Kit-Set-MkDocs-ru)<br>[Docusaurus](Kit-Set-Docusaurus-ru), [HackMD](Kit-Set-HackMD-ru) |
| [Сворачиваемый блок](Kit-Callouts-ru#контейнеры-вид) | `<details><summary>Заголовок</summary>` … `</details>`, `<details open>`<br>`:::details Заголовок`, `:::spoiler Заголовок` | всегда<br>`kit:CalloutContainers` | <br>[Docusaurus](Kit-Set-Docusaurus-ru), [HackMD](Kit-Set-HackMD-ru) |
| [Блок кода](Code-Blocks-ru) | ```` ```язык ```` … ```` ``` ````, `~~~`<br>отступ в четыре пробела | всегда | |
| Код диаграммы — показывается блоком кода; нарисовать её — дело [своего расширения](Extensions-ru#блок-кода-одного-языка) | ```` ```mermaid ```` | `UseDiagrams()` | |
| Разделитель | `---`, `***`, `___` | всегда | |
| [Оглавление](Kit-Links-ru#оглавление) | `[TOC]`, `[[_TOC_]]`, `[[toc]]` отдельным абзацем<br>`{{< toc >}}` | `kit:TableOfContents`<br>`kit:Shortcodes` | [GitLab](Kit-Set-GitLab-ru), [HackMD](Kit-Set-HackMD-ru)<br>[HackMD](Kit-Set-HackMD-ru) |
| Контейнер — показывается своим содержимым; [расширение](Extensions-ru#блочный-виджет) может нарисовать его по-своему | `:::имя` … `:::` | `UseCustomContainers()` | |
| Выровненные блоки | `<p align="center">`, `<div align="right">`, `<center>` | всегда | |
| Фигура — содержимое по центру, подпись под ним | `^^^` … `^^^ Подпись` | `UseFigures()` | |
| Подвал — мелкий текст | `^^ текст` | `UseFooters()` | |

## Списки и таблицы

| Элемент | Запись | Чем включается | В наборах |
|---|---|---|---|
| Список | `- пункт`, `* пункт`, `1. пункт`, `7) пункт` | всегда | |
| Список с буквами и римскими цифрами | `a. пункт`, `A. пункт`, `i. пункт`, `I. пункт` | `UseListExtras()` | |
| [Задача](Task-Lists-ru) | `- [ ] задача`, `- [x] задача` | `UseTaskLists()` | |
| [Статус задачи](Kit-Text-ru#статусы-задач) | `- [/]`, `- [-]`, `- [>]`, `- [?]`, `- [!]` | `kit:TaskStatuses` | [Obsidian](Kit-Set-Obsidian-ru) |
| Список определений | термин своей строкой, `:   определение` на следующей | `UseDefinitionLists()` | |
| Таблица | `\| a \| b \|` со строкой `\|---\|---\|`; выравнивание `:---`, `:---:`, `---:` | `UsePipeTables()` | |
| Сетка-таблица — в ячейке несколько абзацев, список или код, ячейка может занять несколько столбцов | рисуется `+---+` и `\|`; шапка — строки над `+===+` | `UseGridTables()` | |
| [Таблица из CSV](Kit-Media-ru#таблицы-из-csv) | ```` ```csv ````, ```` ```tsv ```` | `kit:CsvTables` | |

## Сноски и служебные блоки

| Элемент | Запись | Чем включается | В наборах |
|---|---|---|---|
| [Сноска](How-It-Renders-ru#сноска-остаётся-там-где-написана) | `[^1]` и `[^1]: текст` | `UseFootnotes()` | |
| [Сноска подсказкой](Kit-Text-ru#сноски-подсказкой) | так же | `kit:FootnoteTips` | |
| [Front matter](How-It-Renders-ru#front-matter-не-рисуется) — не рисуется, текст — в `FrontMatter` | `---` … `---` в начале документа | `UseYamlFrontMatter()` | |
| [Карточка свойств](Kit-Media-ru#карточка-свойств) — front matter таблицей «ключ — значение» | так же | `kit:PropertiesCard` | [GitHub](Kit-Set-GitHub-ru), [Obsidian](Kit-Set-Obsidian-ru) |
| Комментарий — не рисуется | `<!-- комментарий -->`<br>`%%комментарий%%`, блок между строками `%%` | всегда<br>`kit:Comments` | <br>[Obsidian](Kit-Set-Obsidian-ru) |

## HTML

HTML вьюер рисует по смыслу, когда знает все теги HTML-блока; незнакомый тег показывается текстом —
см. [Как рисует вьюер](How-It-Renders-ru#html-из-readme).

| Где | Теги |
|---|---|
| блоки | `<details>`, `<summary>`, `<p align>`, `<div align>`, `<center>`, `<h1>` … `<h6>` |
| внутри строки | `<a href title>`, `<img src alt width height title>`, `<picture>` с `<source>`, `<br>`, `<b>`, `<strong>`, `<i>`, `<em>`, `<s>`, `<del>`, `<strike>`, `<code>`, `<kbd>`, `<sub>`, `<sup>`, `<mark>`, `<ins>`, `<u>`, `<cite>` |

## Включение и выключение

**Элементы Markdig.** Вьюер разбирает текст конвейером по умолчанию `UseAdvancedExtensions()` +
`UseYamlFrontMatter()`. `MarkdownPipeline` заменяет его твоим: элемент, чьего `UseXxx()` в твоём
конвейере нет, не разбирается и показывается простым текстом. `UseYamlFrontMatter()` оставь: без него
front matter читается как Markdown — разделитель и заголовок.

**`MainWindow.xaml.cs`**, в конструкторе после `InitializeComponent()` (`using Markdig;`):

```csharp
Viewer.MarkdownPipeline = new MarkdownPipelineBuilder()
    .UsePipeTables()
    .UseTaskLists()
    .UseYamlFrontMatter()
    .Build();
```

Типографские замены по умолчанию выключены: в технических текстах они превращают `--force` в «–force».
Включают их в своём конвейере, оттуда же берётся таблица замен — её значения записаны HTML-сущностями.

**`MainWindow.xaml.cs`**, в конструкторе после `InitializeComponent()`
(`using Markdig; using Markdig.Extensions.SmartyPants;`):

```csharp
var typography = new SmartyPantOptions();
typography.Mapping[SmartyPantType.LeftDoubleQuote] = "&laquo;";
typography.Mapping[SmartyPantType.RightDoubleQuote] = "&raquo;";

Viewer.MarkdownPipeline = new MarkdownPipelineBuilder()
    .UseAdvancedExtensions()
    .UseYamlFrontMatter()
    .UseSmartyPants(typography)
    .Build();
```

С этой таблицей `"Цитата"` показывается как «Цитата».

**Настройки построителя рядом с расширениями.** Вьюер с расширениями собирает свой конвейер: из
готового `MarkdownPipeline` он берёт только расширения Markdig, а настройки построителя —
`DisableHtml()`, `UsePreciseSourceLocation()` и подобные — теряются. `PipelineSetup` настраивает
вместо него новый построитель: расширения вьюера добавляют своё поверх, а `MarkdownPipeline` не
используется.

**`MainWindow.xaml.cs`**, в конструкторе после `InitializeComponent()` (`using Markdig;`):

```csharp
Viewer.PipelineSetup = builder => builder
    .UseAdvancedExtensions()
    .UseYamlFrontMatter()
    .DisableHtml();
```

С ней `<b>bold</b>` остаётся текстом и рядом с расширениями.

**Готовые расширения** подключаются по одному поверх любого конвейера.

**`MainWindow.xaml`** (`xmlns:kit="clr-namespace:Beresta.Markdown.Wpf.Kit;assembly=Beresta.Markdown.Wpf"` на
корневом элементе):

```xml
<mdv:MarkdownViewer Markdown="{Binding Text}">
    <mdv:MarkdownViewer.Extensions>
        <kit:Mentions />
        <kit:Spoilers />
        <kit:EmojiShortcodes />
    </mdv:MarkdownViewer.Extensions>
</mdv:MarkdownViewer>
```

**Набор** подключает расширения одной программы разом, а `Without` оставляет часть из них за бортом —
см. [Наборы](Kit-Sets-ru).

```xml
<kit:ObsidianSet Without="Comments, TaskStatuses" />
```
