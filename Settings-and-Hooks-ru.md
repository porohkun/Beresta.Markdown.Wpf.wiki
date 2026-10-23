[English](Settings-and-Hooks) | **Русский**

Всё, что можно настроить у вьюера, и все места, где можно вмешаться, — на одной странице. В строке
сказано, что происходит по умолчанию и как это поменять; подробности и примеры — на страницах по
ссылкам. Свойства с пометкой *наследуется* можно задать один раз на окне или списке вьюеров.

## Документ

| Что | По умолчанию | Как поменять |
|---|---|---|
| `Markdown` | пусто | текст документа; новое значение ложится правками — [Живой предпросмотр](Live-Preview-ru) |
| `JoinSoftLineBreaks` — наследуется | `False`: каждая строка исходника начинается на экране с новой строки | `True` склеивает строки абзаца пробелом, как GitHub, — [Как рисует вьюер](How-It-Renders-ru#документ-сохраняет-форму-исходника) |
| `BackgroundParseThreshold` | `0`: любой текст разбирается в потоке интерфейса | длина, с которой текст разбирается в фоне — [Живой предпросмотр](Live-Preview-ru#длинный-текст-в-фоне) |
| `DocumentKey` | нет | новый ключ — текст считается другим документом: выделение и состояния виджетов в него не переходят — [Живой предпросмотр](Live-Preview-ru#другой-документ) |
| `MdMarkdownStream` | — | текст, который приходит кусками: из любого потока выполнения, во вьюер пачками — [Живой предпросмотр](Live-Preview-ru#ответ-по-кускам) |
| `MdMarkdownStream.Interval` | 100 мс | наименьшее время между пачками; ноль — как можно скорее — [Живой предпросмотр](Live-Preview-ru#ответ-по-кускам) |
| `MarkdownPipeline` | `UseAdvancedExtensions()` + `UseYamlFrontMatter()` | свой конвейер Markdig включает и выключает элементы — [Что поддерживается](Supported-Markdown-ru#включение-и-выключение) |
| `PipelineSetup` | нет | настройка нового построителя Markdig вместо `MarkdownPipeline`: её настройки работают и рядом с расширениями — [Что поддерживается](Supported-Markdown-ru#включение-и-выключение) |
| `Extensions` | пусто | свои расширения, готовые и наборы; опрашиваются раньше общих — [Расширения](Extensions-ru), [Наборы](Kit-Sets-ru) |
| `SharedExtensions` — наследуется | нет | одна коллекция на много вьюеров: на окне, панели или в стиле — [Расширения](Extensions-ru#общие-расширения-на-много-вьюеров) |
| `RenderFailed` — событие | — | Markdig или расширение бросили исключение, а вьюер показал, что смог: исключение и расширение — [Расширения](Extensions-ru#когда-расширение-бросает-исключение) |
| `BaseUri` | нет: картинка с относительным адресом показывает alt | адрес документа — [Картинки](Images-ru#откуда-берутся-картинки) |
| `FrontMatter` | только чтение | текст front matter без разбора — [Как рисует вьюер](How-It-Renders-ru#front-matter-не-рисуется) |
| `TextMap` | только чтение | текст документа, его заголовки и якоря — [Выделение](Selection-ru#позиции-текстовая-карта) |
| `Gaps` | нет | пустые места перед строками исходника — [Строки исходника и две панели](Source-Lines-and-Two-Panes-ru#пустые-места) |

## Правка исходника

| Что | По умолчанию | Как поменять |
|---|---|---|
| `AreControlsEditable` — наследуется | `False`: флажки задач только показывают, свёрнутость блоков помнит вьюер | `True` — щелчок по флажку задачи и сворачивание пишут в исходник — [Списки задач](Task-Lists-ru#отметка-задач), [Плашки](Kit-Callouts-ru#свёрнутость-в-исходнике) |
| `SourceEditRequested` — всплывающее маршрутизируемое событие | не обработано: вьюер применяет правку к `Markdown` | обработать, чтобы применить правку самому — например, в редакторе, с его отменой — [Списки задач](Task-Lists-ru#отметка-задач) |
| `IsFrontMatterEditable` — наследуется | `False`: карточка свойств только показывает | `True` — пока контролы правят исходник, значения карточки свойств правятся по своим типам, а свойства добавляются и удаляются — [Медиа и данные](Kit-Media-ru#правка-значений) |
| `MarkdownEditor` из второго пакета | — | исходник правится прямо там, где нарисован: режимы, отмена, исходник из кода — [Редактор](Editor-ru) |

## Ссылки

| Что | По умолчанию | Как поменять |
|---|---|---|
| `MarkdownLink.Navigate` — всплывающее маршрутизируемое событие | не обработано: якорь прокручивает, остальное уходит открывателю ссылок | обработать, чтобы взять щелчок на себя: свои схемы, любая ссылка — [Ссылки приложения](Application-Links-ru#событие-navigate) |
| `MarkdownLink.Command` — вложенное свойство | нет | команда вместо обработчика; параметр — ссылка — [Ссылки приложения](Application-Links-ru#команда-вместо-обработчика) |
| `MarkdownLink.Opener` — вложенное свойство, наследуется | `MdSystemLinkOpener`: веб и почту отдаёт системе, остальное не открывает | свой `IMdLinkOpener`; `{x:Null}` — ни одна ссылка не уходит из приложения — [Ссылки приложения](Application-Links-ru#свой-открыватель-ссылок) |
| `MarkdownLink.ActivateCommand`, `MarkdownLink.Activate(element, href)` | — | контрол твоего виджета идёт по ссылке так же, как ссылка в тексте — [Расширения](Extensions-ru#ссылка-из-виджета) |

## Картинки

| Что | По умолчанию | Как поменять |
|---|---|---|
| `ImageLoader` | `MdImageLoader`: `http`, `https`, файлы, `pack://`, `data:` | свой `IMdImageLoader`; `{x:Null}` — alt вместо картинок — [Картинки](Images-ru#свой-загрузчик) |
| `ImagePolicy` — наследуется | `MdImagePolicy.Default`: всё, кроме файлов на других компьютерах | `Offline`, `Untrusted` или своя: какие схемы и хосты грузятся — [Чужой текст](Untrusted-Text-ru) |
| `MdImageLoader.MaxDownloadBytes` | 20 МБ | самая большая картинка, которую читает стандартный загрузчик, — [Картинки](Images-ru#откуда-берутся-картинки) |
| `MdImageCache.Budget`, `.Clear()`, `.Invalidate(address)` | 128 МБ, давно не нужные картинки уходят первыми | память под загруженные картинки; сброс картинок, чтобы они загрузились заново, — [Картинки](Images-ru#кэш) |

## Выделение и копирование

| Что | По умолчанию | Как поменять |
|---|---|---|
| `IsSelectionEnabled` | `True` | `False` — ничего не выделяется — [Выделение](Selection-ru#выключить-выделение) |
| `SelectionBrush` | ключ темы `Md.Selection.Brush` | любая полупрозрачная кисть — [Выделение](Selection-ru#выключить-выделение) |
| `MdSelection.IsInteractive` — вложенное свойство | выделение не начинается на кнопках, флажках, полях ввода, списках, полосах прокрутки | `True` на своём элементе, который сам обрабатывает мышь — [Выделение](Selection-ru#мышь-и-клавиатура) |
| `SelectionChanged` — событие | — | отозваться на новое выделение — [Выделение](Selection-ru#что-выделено) |
| `IsCopyEnabled` | `True`: Ctrl+C берёт вьюер | `False` — Ctrl+C уходит к привязке команды приложения — [Копирование](Copying-ru#ctrlc-отдаётся-приложению) |
| `DataObject.Copying` — событие перед буфером обмена | — | добавить свой формат или отменить копирование — [Копирование](Copying-ru#своё-в-копировании) |
| `MarkdownViewer.CopyMarkdownCommand` | Ctrl+Shift+C и контекстное меню | своя кнопка — [Копирование](Copying-ru#копировать-как-markdown) |
| `ContextMenu` | «Копировать», «Копировать как Markdown», «Выделить всё»: ресурс `Md.ContextMenu` | своё меню; `{x:Null}` — без меню — [Копирование](Copying-ru#контекстное-меню) |

## Пометки и поиск

| Что | По умолчанию | Как поменять |
|---|---|---|
| `MarkLayers` | пусто | слои пометок: заливка, черта, рамка, строки во всю ширину, полосы и значки на полях — [Пометки и поиск](Search-Highlighting-ru#слои-пометок) |
| `Decorations` | нет | залитые куски, нижний слой пометок — [Пометки и поиск](Search-Highlighting-ru#декорации) |
| `MdSearch` | — | поиск во вьюере: совпадения, текущее, дальше и назад — [Пометки и поиск](Search-Highlighting-ru#поиск) |
| `MdFeedSearch.Query`, `.MatchCase`, `.WholeWord` — вложенные свойства, наследуются | нет | поиск в каждом вьюере списка — [Пометки и поиск](Search-Highlighting-ru#поиск-в-ленте) |
| `MdSourceSearch` | — | поиск и замена в исходнике редактора — [Пометки и поиск](Search-Highlighting-ru#поиск-и-замена-в-редакторе) |

## Код, номера строк

| Что | По умолчанию | Как поменять |
|---|---|---|
| `ShowCodeCopyButton` — наследуется | `True` | `False` прячет кнопку копирования блоков кода — [Блоки кода](Code-Blocks-ru#кнопка-копирования) |
| `ShowCodeLineNumbers` — наследуется | `False` | `True` нумерует строки внутри блоков кода — [Блоки кода](Code-Blocks-ru#номера-строк-в-коде) |
| `CodeHighlighter` — наследуется | нет; в редакторе — `MdAvalonCodeHighlighter` | подсветчик блоков кода: AvalonEdit или свой — [Блоки кода](Code-Blocks-ru#подсветка-синтаксиса) |
| `ShowSourceLineNumbers` | `False` | `True` показывает номера строк исходника на полях — [Номера строк](Line-Numbers-ru) |

## Прокрутка

| Что | По умолчанию | Как поменять |
|---|---|---|
| `ViewportChanged` — событие | — | раскладка видимой части могла смениться: прокрутка снаружи и внутри блоков, высоты, новый текст — оглавление, свои фигуры над текстом — [Ссылки и якоря](Links-and-Anchors-ru#оглавление), [Координаты](Coordinates-ru#когда-рисовать-заново) |
| `NestedScroll.PassWheelToParent` — вложенное свойство | стоит на таблицах и блоках кода вьюера | `True` на `ScrollViewer` своего виджета — [Прокрутка и виртуализация](Scrolling-and-Virtualization-ru#вложенная-прокрутка) |
| `StickyScroll.Edge` — вложенное свойство | `None` | `Bottom` или `Top`: прокрутка прилипает к краю, куда приходит новое — [Прокрутка и виртуализация](Scrolling-and-Virtualization-ru#прилипание-к-краю) |
| `StickyScroll.CanUnstick` — вложенное свойство | `True`: отлипает, если увести от края | `False` — держится у края всегда — [Прокрутка и виртуализация](Scrolling-and-Virtualization-ru#прилипание-к-краю) |
| `StickyScroll.IsStuck` — вложенное свойство, только чтение | — | прилипла ли прокрутка сейчас — [Прокрутка и виртуализация](Scrolling-and-Virtualization-ru#прилипание-к-краю) |
| `MdScrollSync` | — | два вьюера или вьюер и редактор прокручиваются вместе — [Строки исходника и две панели](Source-Lines-and-Two-Panes-ru#синхронная-прокрутка), [Вслед за редактором](Source-Lines-and-Two-Panes-ru#вслед-за-редактором) |
| `MdTextBoxLines` | — | строки исходника `TextBox`: его сторона синхронной прокрутки и места его номеров строк — [Вслед за редактором](Source-Lines-and-Two-Panes-ru#вслед-за-редактором) |
| `IMdScrollSide` | — | своя сторона синхронной прокрутки — [Вслед за редактором](Source-Lines-and-Two-Panes-ru#вслед-за-редактором) |
| `MdPaneAligner` | — | два вьюера вровень, с пустыми местами — [Строки исходника и две панели](Source-Lines-and-Two-Panes-ru#панели-вровень) |

## Вид

| Что | По умолчанию | Как поменять |
|---|---|---|
| ключи темы `Md.<Блок>.<Свойство>` | тема вьюера | перекрыть в ресурсах: цвета, размеры, отступы — [Тема](Theming-ru) |
| подписи интерфейса: `Md.ContextMenu.*`, `Md.CodeBlock.CopyToolTip`, `Md.Callout.<Вид>.Title`, `Md.Details.Title`, `Md.Properties.Remove`, `.Add`, `.AddItem`; в редакторе `Md.Source.ContextMenu.*` | по-английски | перевести в ресурсах — [Тема](Theming-ru#подписи-интерфейса) |
| стили `Md.<Блок>.Style` | тема вьюера | свой шаблон контрола блока — [Стили и шаблоны](Styles-and-Templates-ru#стили-блоков) |
| `StyleProvider` | `Md.DefaultStyleProvider` | `MdStyleProvider` с `BasedOn` и своими шаблонами блоков — [Стили и шаблоны](Styles-and-Templates-ru#шаблоны-блоков) |
| `AutomationProperties.Name` | нет | имя документа для экранных дикторов — [Доступность](Accessibility-ru) |
| оформления пометок `Md.Mark.<Имя>.Brush`, `.LineBrush` | `Found`, `Current`, `Added`, `Removed`, `Changed`, `Comment` | свои имена и цвета — [Пометки и поиск](Search-Highlighting-ru#оформление) |
| `Md.Gap.Brush` | штриховка | вид пустых мест — [Строки исходника и две панели](Source-Lines-and-Two-Panes-ru#пустые-места) |
| стили подсветки `Md.Code.<Вид>.Style`, `.Foreground` | `Keyword`, `Type`, `String`, `Number`, `Comment` и другие | свои виды и цвета — [Блоки кода](Code-Blocks-ru#свой-подсветчик) |

## Свой синтаксис

| Что | Зачем |
|---|---|
| `MdExtension` | расширение: свой разбор, модель виджета и его шаблон — [Расширения](Extensions-ru#устройство) |
| `MdExtensionSet` | несколько расширений как одно — [Расширения](Extensions-ru#наборы-расширений) |
| `IMdTextSource`, `IMdCopyText`, `IMdMarkdownText` | как виджет выделяется и копируется — [Расширения](Extensions-ru#текст-виджета) |
| `CreateState`, `MdWidget.State`, `IMdClickableState` | состояние виджета, которое живёт дольше его контрола — [Расширения](Extensions-ru#состояние-виджета) |
| `EditSource`, `MarkdownViewer.ActivateWidgetCommand` | что виджет пишет в исходник, когда его нажали или его состояние сменилось — [Расширения](Extensions-ru#запись-в-исходник) |
| `DescribeSource`, `MdSourceLook` | как виджет выглядит в исходнике редактора — [Расширения](Extensions-ru#оформление-в-исходнике) |
| `IMdCodeHighlighter`, `MdCodeSpan` | свой подсветчик кода — [Блоки кода](Code-Blocks-ru#свой-подсветчик) |
| `AllowsBackgroundParse`, `IMdBackgroundSafe` | можно ли звать расширение, резолвер, обработчик или подсветчик кода из фонового потока — [Живой предпросмотр](Live-Preview-ru#длинный-текст-в-фоне) |

## Готовые расширения

| Что | Где | По умолчанию | Как поменять |
|---|---|---|---|
| `Without` | любой набор | подключены все части | части, которые набор не подключает, — [Наборы](Kit-Sets-ru#выключение-частей) |
| `Resolver` | `WikiLinks`, `WikiEmbeds`, `Mentions`, `GitHubSet`, `ObsidianSet`, `ChatSet` | любая страница есть, имя — как написано | свой `IMdLinkResolver` — [Связи](Kit-Links-ru#подключение) |
| `Templates`, `IssueTemplates` | `IssueLinks`; `GitHubSet`, `GitLabSet` | шаблонов нет: `#123` остаётся текстом | префикс и адрес с `{0}` — [Связи](Kit-Links-ru#ссылки-на-задачи) |
| `LoadThumbnails` | `VideoCards`, `Shortcodes`, `HackMDSet` | `True` | `False` — без превью из сети — [Медиа и данные](Kit-Media-ru#карточки-видео) |
| `Handlers`, `ShortcodeHandlers` | `Shortcodes`; `HackMDSet` | `youtube`, `vimeo`, `gist`, `pdf`, `toc` | свои имена со своими виджетами — [Медиа и данные](Kit-Media-ru#шорткоды) |
| `Fields` | `PropertiesCard` | нет: тип угадывается по значению | `MdPropertyField` с ключом и типом, его ключ предлагает строка добавления, — [Медиа и данные](Kit-Media-ru#поля-приложения) |

## Что можно вызвать

| Члены | Зачем |
|---|---|
| `Refresh()` | собрать тот же текст заново, чтобы расширения снова спросили приложение — [Связи](Kit-Links-ru#подключение) |
| `Select(start, length)`, `SelectAll()`, `ClearSelection()` | поменять выделение — [Выделение](Selection-ru#выделение-из-кода) |
| `SelectionStart`, `SelectionLength`, `SelectedText`, `SelectedMarkdown` | прочитать выделение — [Выделение](Selection-ru#что-выделено) |
| `Copy()`, `CopyMarkdown()` | скопировать выделенное — [Копирование](Copying-ru) |
| `ScrollToAnchor`, `ScrollToRange`, `ScrollToSourceLine` | прокрутить к месту — [Ссылки и якоря](Links-and-Anchors-ru#прокрутка-к-месту) |
| `GetRangeRects`, `GetRangeBounds`, `GetPositionFromPoint` | где кусок текста на экране — [Выделение](Selection-ru#где-текст-на-экране) |
| `GetSourceLineOffset`, `GetSourceLineAt`, `GetVisibleSourceLine` | строки исходника и позиции — [Строки исходника и две панели](Source-Lines-and-Two-Panes-ru#строки-из-кода) |
| `GetCoordinates(element)` | геометрия документа в координатах своего элемента — [Координаты](Coordinates-ru) |
| `GetMarksAt(point)`, `GetMarksAt(position)` | пометки под мышью: контекстное меню, подсказки — [Пометки и поиск](Search-Highlighting-ru#что-под-мышью) |
| `TextMap.Track`, `TextMap.TrackSourceLines`, `TextMap.Find` | места, которые переживают новый текст — [Выделение](Selection-ru#места-которые-переживают-новый-текст) |
| `TextMap.RangeOfSourceLines`, `TextMap.SourceLineOf`, `TextMap.SourceOffsetOf`, `TextMap.PositionOfSource`, `TextMap.Headings`, `MdTextMap.AnchorOf` | текстовая карта, строки и места исходника, заголовки — [Выделение](Selection-ru#позиции-текстовая-карта), [Ссылки и якоря](Links-and-Anchors-ru#оглавление) |

## Свой контрол

Наследник `MarkdownViewer` может поставить в документ свой элемент вместо блоков — так
[редактор](Editor-ru) ставит туда AvalonEdit. Защищённые члены:

| Члены | Зачем |
|---|---|
| `SetSourceWindow(firstLine, lastLine, element, rows)`, `ClearSourceWindow()` | ставит твой элемент вместо блоков на этих строках исходника, считая с нуля, и убирает его: наверху или внутри цитаты, плашки, пункта списка, если строки лежат на его блоках; блок, который вылезает за строки, уходит под элемент целиком |
| `SourceLevelsAt(line)`, `MdSourceLevel` | уровни правимых единиц вокруг строки исходника, от верхнего до самого глубокого: место контейнера, места его единиц — блоков или пунктов списка — и сколько знаков в начале их строк контейнер рисует сам |
| `IMdSourceRows` | где строки исходника внутри твоего элемента: по нему работают номера строк, пометки, прокрутка к строке и `GetSourceLineOffset` вьюера; `RowsChanged` говорит вьюеру, что строки сдвинулись |
| `HoldSourceWindow()` | держит твой элемент там, где он стоит на экране, пока высоты в документе меняются, — до прокрутки кем-то другим |
| `ReleaseSourceWindow()` | отпускает твой элемент перед переходом на другие строки: документ не прокручивается вслед за ним; на новом месте его снова держит `HoldSourceWindow()` |
| `TopBlockSpans` | места блоков верхнего уровня последнего разбора, пустые строки тоже |
| `OnDocumentApplied()` | новый разбор лёг на документ |
| `OnMarkdownChanged()`, `ParseMarkdown()` | пришёл новый `Markdown`: по умолчанию вьюер сразу его разбирает, а твоё перекрытие может оставить разбор на потом — на `ParseMarkdown()`; так редактор разбирает свой набор, вскоре после последней правки |
| `ShownMarkdown` | текст показанного документа: места модели и правок — в нём; пока длинный текст разбирается в фоне или разбор ждёт `ParseMarkdown()`, он отстаёт от `Markdown` |
| `ApplySourceEdit(edit)` | применяет правку исходника, которую не взял ни один обработчик `SourceEditRequested`; по умолчанию — к `Markdown` |
| `GetSourceLook()` | как выглядит исходник показанного документа — [Расширения](Extensions-ru#оформление-в-исходнике) |

**`BlockSourceViewer.cs`**, вьюер, который показывает исходник блока на строке вместо самого блока:

```csharp
using System.Windows;
using System.Windows.Controls;
using System.Windows.Media;
using Beresta.Markdown.Wpf;
using Beresta.Markdown.Wpf.Scrolling;

public sealed class BlockSourceViewer : MarkdownViewer
{
    private const double Row = 20;

    public void ShowSource(int line)
    {
        var span = TopBlockSpans.First(span => span.StartLine <= line && line <= span.EndLine);
        var source = new TextBlock
        {
            Text = ShownMarkdown.Substring(span.Start, span.Length),
            FontFamily = new FontFamily("Consolas"),
            LineHeight = Row,
            LineStackingStrategy = LineStackingStrategy.BlockLineHeight
        };
        SetSourceWindow(span.StartLine, span.EndLine, source, new FixedRows(span.StartLine, span.EndLine, Row));
    }

    public void HideSource() => ClearSourceWindow();
}

public sealed class FixedRows(int firstLine, int lastLine, double row) : IMdSourceRows
{
    public event EventHandler? RowsChanged
    {
        add { }
        remove { }
    }

    public double? GetSourceLineOffset(double line) => (Math.Clamp(line, firstLine, lastLine + 1) - firstLine) * row;

    public double? GetSourceLineAt(double offset) => firstLine + Math.Clamp(offset / row, 0, lastLine + 1 - firstLine);

    public IReadOnlyList<(int Line, double Top, double Height)> VisibleRows()
        => Enumerable.Range(firstLine, lastLine - firstLine + 1)
            .Select(line => (line, (line - firstLine) * row, row))
            .ToList();
}
```

`ShowSource(2)` ставит исходник блока на третьей строке на его место, `HideSource()` рисует блок снова.
