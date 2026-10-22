[English](Comparison) | **Русский**

Как вьюер выглядит рядом с другими способами показать Markdown в приложении WPF. Факты взяты из
открытой документации, страниц пакетов и исходного кода каждого проекта и самого WPF, проверены
17 октября 2026 года; ссылки — [ниже](#источники). «Не указано» значит, что документация об этом молчит,
а не что возможности нет. Если здесь что-то неверно или устарело — открой, пожалуйста, issue.

Способы показать Markdown в WPF:

- **Элементы WPF:** абзац — текстовым блоком, таблица — сеткой — этот вьюер, MarkdownViewer.Wpf,
  MarkdownWPF.
- **Один `FlowDocument`** в `FlowDocumentScrollViewer` — MdXaml, Markdig.Wpf, WpfMarkdown,
  DotNetElements.Wpf.Markdown.
- **Строки рисует сам контрол** через `TextFormatter`, без элемента на каждый элемент разметки —
  WpfMarkdownViewer.
- **Платный контрол** — Syncfusion SfMarkdownViewer.
- **Браузер** — Markdig превращает текст в HTML, WebView2 его показывает.

## В чём этот вьюер сильнее

- **Элементы WPF есть только у видимых блоков.** `FlowDocumentScrollViewer` раскладывает весь документ одной
  бесконечной страницей и рисует только видимую часть; MarkdownWPF создаёт элементы всех блоков и в своей
  прокрутке раскладывает только видимые; вьюер блоки за краем экрана не создаёт и не раскладывает вовсе.
  Поэтому длинный документ и список сообщений не тормозят.
- **Он живёт в твоей прокрутке.** Своих полос прокрутки у вьюера нет: он стоит на странице рядом с другим
  содержимым или в виртуализированном списке и всё равно создаёт только видимые блоки.
  `FlowDocumentScrollViewer` сам — прокручиваемый контрол; MarkdownWPF умеет выключать свою прокрутку, но
  тогда раскладывает все блоки.
- **Новый текст ложится правками.** MdXaml, Markdig.Wpf, MarkdownWPF, WpfMarkdown и
  DotNetElements.Wpf.Markdown при каждом изменении строят документ из всего текста заново; вьюер
  сохраняет неизменные блоки, выделение и положение прокрутки — это годится для живого предпросмотра и
  ответов, которые приходят потоком.
- **Копирование даёт Markdown.** В буфер разом ложатся обычный текст, Markdown и HTML; из `FlowDocument`
  WPF копирует обычный текст, RTF и XAML, WpfMarkdown — только обычный текст, а MarkdownWPF и
  DotNetElements.Wpf.Markdown текст не выделяют вовсе.
- **Он знает исходник.** Номера строк исходника, прокрутка к строке, редактор, идущий в ногу; две панели
  диффа с синхронной прокруткой или вровень, с пустыми местами напротив правок.
- **Он размечает текст.** Слои пометок — заливки, черты, рамки, строки во всю ширину, полосы и значки на
  полях, — которые умеют следовать за новым текстом, и поиск, который помечает совпадения и ходит по ним,
  а поле поиска остаётся за приложением.
- **Он говорит, где текст на экране.** Прямоугольники любого куска текста и позиция любой строки исходника
  в координатах вьюера или любого своего элемента, и событие, когда раскладка меняется: ставь свои кнопки
  рядом с текстом или рисуй полосы между двумя панелями, которые соединяют изменённые части, как в
  программах сравнения.
- **Синтаксис других программ — готов.** GitHub, GitLab, Obsidian, MkDocs, Docusaurus, HackMD и чаты
  подключаются [наборами](Kit-Sets-ru) одной строкой, а свой синтаксис — [расширением](Extensions-ru).
- **Он правит там, где рисует.** Редактор из второго пакета показывает исходник блоков под кареткой в
  AvalonEdit, а остальной документ остаётся нарисованным, — см. [Редактор](Editor-ru).

## В чём другие сильнее

- **MdXaml и Markdig.Wpf** работают на .NET Framework, их `FlowDocument` — документ, который WPF умеет
  печатать, а у `FlowDocumentScrollViewer` есть свой диалог поиска. MdXaml подсвечивает код через
  AvalonEdit и объединяет ячейки таблиц.
- **WpfMarkdown** тоже работает на .NET Framework, его `FlowDocument` — документ, который WPF умеет
  печатать, а у его `FlowDocumentScrollViewer` есть свой диалог поиска; кроме того, он подсвечивает код,
  рисует формулы через WpfMath и сохраняет блок кода в файл.
- **DotNetElements.Wpf.Markdown** работает на .NET 9 и подсвечивает код.
- **MarkdownWPF** работает на .NET Framework 4.7.2 и .NET 8.
- **WpfMarkdownViewer** рисует формулы, диаграммы Mermaid и SVG и подсвечивает код плагинами, а ещё у
  него есть готовая оболочка чата.
- **Syncfusion SfMarkdownViewer** идёт с платной поддержкой и большим набором контролов и сам грузит
  Markdown из файла или по адресу.
- **Браузер** показывает любой HTML и CSS и рисует формулы и диаграммы библиотеками на JavaScript.
  Плата — среда WebView2 Runtime со своими процессами; поверх обычного контрола WebView2 элементы WPF
  не рисуются, только поверх `WebView2CompositionControl`.
- **Этому вьюеру** нужен .NET 7 или новее, и из коробки у него нет формул, диаграмм и печати: это
  оставлено [расширениям](Extensions-ru). Код подсвечивает подсветчик AvalonEdit из пакета редактора или
  свой.

## Проект

| | Как рисует | Разбор | Лицензия | .NET | Состояние на октябрь 2026 |
|---|---|---|---|---|---|
| Этот вьюер | элементами WPF | Markdig | MIT | .NET 7+ | 0.10.0 |
| MarkdownViewer.Wpf | элементами WPF | Markdig | MIT | .NET 10 | 2.0.4368 |
| MarkdownWPF | элементами WPF в `VirtualizingStackPanel` | Markdig | MIT | .NET Framework 4.7.2+, .NET 8 | 1.1.4 от июня 2026 |
| MdXaml | `FlowDocument` | свой, от Markdown.Xaml | MIT | .NET Framework 4.5+, .NET Core 3.0+, .NET 6 | 1.27.0 от февраля 2024, 2.0 в предварительной версии |
| Markdig.Wpf | `FlowDocument` | Markdig | MIT | .NET Framework 4.5.2+, .NET Core 3.1, .NET 5 | в архиве с марта 2024 |
| WpfMarkdown | `FlowDocument` | Markdig | MIT | .NET Framework 4.6.2+, .NET 6, .NET 8, .NET 10 | 1.0.0 от июля 2026 |
| DotNetElements.Wpf.Markdown | `FlowDocument` | Markdig | MIT | .NET 9 | 0.4.0 от декабря 2024 |
| WpfMarkdownViewer | сам рисует строки через `TextFormatter` | Markdig | MIT | .NET 10 | 0.1.0-preview.1 |
| Syncfusion SfMarkdownViewer | не указано | пакет `Syncfusion.Markdown` | платная; бесплатная лицензия сообщества для небольших компаний | .NET Framework 4.6.2+, .NET 8 | 35.1.40, появился в 2026 |
| WebView2 + Markdig | HTML в движке Edge | Markdig | нужна среда WebView2 Runtime | — | — |

## Длинный документ

| | Блоки за краем экрана | Прокрутка | Новый текст |
|---|---|---|---|
| Этот вьюер | не создаются | твоя: на странице, в списке | ложится правками, в том числе кусками из любого потока выполнения — [Живой предпросмотр](Live-Preview-ru#ответ-по-кускам) |
| MarkdownViewer.Wpf | не указано | не указано | не указано |
| MarkdownWPF | создаются; в своей прокрутке не раскладываются, в твоей раскладываются | своя или твоя, если выключить `IsScrollViewerEnabled` | весь текст заново |
| MdXaml | раскладываются, не рисуются | своя | весь текст заново |
| Markdig.Wpf | раскладываются, не рисуются | своя | весь текст заново |
| WpfMarkdown | раскладываются, не рисуются | своя | весь текст заново |
| DotNetElements.Wpf.Markdown | раскладываются, не рисуются | своя | весь текст заново |
| WpfMarkdownViewer | не создаются, и между сообщениями | не указано | потоком в последний блок |
| Syncfusion SfMarkdownViewer | не указано | не указано | не указано |
| WebView2 + Markdig | раскладывает браузер | своя, браузера | на совести твоих скриптов |

## Выделение и поиск

| | Выделение сквозь блоки | Копирование | Поиск |
|---|---|---|---|
| Этот вьюер | да | обычный текст, Markdown, HTML | помечает совпадения и ходит по ним — [Пометки и поиск](Search-Highlighting-ru); редактор ещё и заменяет в исходнике |
| MarkdownViewer.Wpf | не указано | не указано | не указано |
| MarkdownWPF | нет: текст в `TextBlock` | нет | не указано |
| MdXaml | да | обычный текст, RTF, XAML | диалог поиска WPF |
| Markdig.Wpf | да | обычный текст, RTF, XAML | диалог поиска WPF |
| WpfMarkdown | да | обычный текст | диалог поиска WPF |
| DotNetElements.Wpf.Markdown | нет: его `FlowDocumentScrollViewer` не берёт фокус | нет | не указано |
| WpfMarkdownViewer | да, и между сообщениями | Markdown текстом | не указано |
| Syncfusion SfMarkdownViewer | не указано | не указано | не указано |
| WebView2 + Markdig | да | обычный текст, HTML | на совести твоих скриптов |

## Связь с приложением

| | Строки исходника и две панели | Где текст на экране | Щелчки по ссылкам | Отметка задач | Редактирование |
|---|---|---|---|---|---|
| Этот вьюер | да; две панели прокручиваются вместе или стоят вровень — [Строки исходника и две панели](Source-Lines-and-Two-Panes-ru#две-панели) | прямоугольники текста и строк исходника относительно любого элемента — [Координаты](Coordinates-ru) | событие, команда, свой открыватель | да, если включить: щелчок пишется в исходник — [Списки задач](Task-Lists-ru#отметка-задач) | точечные правки; редактор — по блокам или весь текст, см. [Редактирование](#редактирование) |
| MarkdownViewer.Wpf | не указано | не указано | свой навигатор | не указано | не указано; в его примере рядом редактор |
| MarkdownWPF | не указано | не указано | нет: ссылки на сайты и почту открывает сам | нет: флажок недоступен | не указано; в его примере рядом редактор |
| MdXaml | не указано | позиции символов через `GetCharacterRect` из WPF | команда | не указано | не указано |
| Markdig.Wpf | не указано | позиции символов через `GetCharacterRect` из WPF | не указано | не указано | не указано |
| WpfMarkdown | не указано | позиции символов через `GetCharacterRect` из WPF | нет: открывает ссылки сам | нет | нет, задуман только для чтения |
| DotNetElements.Wpf.Markdown | не указано | не указано | событие | нет: флажок не принимает щелчков | не указано; в его примере рядом редактор |
| WpfMarkdownViewer | не указано | не указано | не указано | не указано | не указано |
| Syncfusion SfMarkdownViewer | не указано | не указано | событие с отменой | не указано | не указано |
| WebView2 + Markdig | на совести твоих скриптов | на совести твоих скриптов | события навигации WebView2 | на совести твоих скриптов | редактором на JavaScript |

## Вид и расширение

| | Вид | Свой синтаксис | Кнопка копирования у блока кода |
|---|---|---|---|
| Этот вьюер | ключи ресурсов, стили, шаблоны блоков | расширения: разбор, модель, шаблон | да |
| MarkdownViewer.Wpf | словари ресурсов | свои рендереры | да |
| MarkdownWPF | стили WPF по ключам ресурсов | расширения Markdig со своими рендерерами | нет |
| MdXaml | стили WPF | плагины | не указано |
| Markdig.Wpf | не указано | не указано | не указано |
| WpfMarkdown | светлая и тёмная темы, стили по ключам ресурсов | нет | да, и кнопка сохранения в файл |
| DotNetElements.Wpf.Markdown | объект темы: кисти, размеры, отступы | нет, в планах | нет |
| WpfMarkdownViewer | запись стиля, светлая и тёмная | плагины для кода, формул, SVG, Mermaid | да |
| Syncfusion SfMarkdownViewer | настройки стиля | не указано | не указано |
| WebView2 + Markdig | CSS | расширения Markdig и HTML | на совести твоих скриптов |

## Markdown

| | Таблицы | Списки задач | Сноски | Списки определений | Плашки `> [!NOTE]` |
|---|---|---|---|---|---|
| Этот вьюер | да, и сетки-таблицы, и CSV | да | да | да | да |
| MarkdownViewer.Wpf | да | да | не указано | не указано | не указано |
| MarkdownWPF | да | да | нет | нет | нет |
| MdXaml | да, с объединением ячеек | не указано | не указано | не указано | не указано |
| Markdig.Wpf | обычные и сетки, частично | да | не указано | не указано | не указано |
| WpfMarkdown | да, с объединением ячеек в строке | нет | да | нет | нет |
| DotNetElements.Wpf.Markdown | только обычные | да | нет, в планах | нет | да |
| WpfMarkdownViewer | да | да | нет, в планах | не указано | не указано |
| Syncfusion SfMarkdownViewer | да | не указано | не указано | не указано | не указано |
| WebView2 + Markdig | да | да | да | да | да, со своим CSS |

| | HTML | Подсветка кода | Формулы | Диаграммы Mermaid | Синтаксис других программ |
|---|---|---|---|---|---|
| Этот вьюер | теги README: `<details>`, `<p align>`, `<img>` и другие | да: AvalonEdit или свой — [Блоки кода](Code-Blocks-ru#подсветка-синтаксиса) | исходным текстом | кодом | [готовые расширения](Kit-Sets-ru) |
| MarkdownViewer.Wpf | частично | не указано | не указано | не указано | не указано |
| MarkdownWPF | отдельным пакетом: таблицы, списки, картинки, строчные теги | нет | нет | кодом | не указано |
| MdXaml | отдельным пакетом | да | не указано | не указано | не указано |
| Markdig.Wpf | не указано | не указано | не указано | не указано | не указано |
| WpfMarkdown | безопасное подмножество | да | да, через WpfMath | кодом | контейнеры `:::` |
| DotNetElements.Wpf.Markdown | нет и не планируется | да | нет | нет | шорткоды эмодзи |
| WpfMarkdownViewer | несколько строчных тегов | да, плагином | да, плагином | да, плагином | не указано |
| Syncfusion SfMarkdownViewer | не указано | не указано | не указано | не указано | не указано |
| WebView2 + Markdig | весь | скриптом | скриптом | скриптом | свои расширения Markdig |

## Редактирование

Остальные компоненты выше показывают Markdown, своего режима правки у них нет. Редакторы Markdown на WPF
есть, и они правят исходник; кроме этого проекта, компонента, который правит Markdown прямо там, где он
нарисован, не нашлось. Редактирование Markdown бывает четырёх видов:

| Вид | Что это | Где есть |
|---|---|---|
| Предпросмотр рядом с редактором исходника | исходник в текстовом редакторе, нарисованный документ рядом | компоненты: AvalonEdit, в котором есть подсветка Markdown, и Rhizine.AvalonEdit.MarkdownEditor на его основе — с любым вьюером отсюда рядом; RichMarkdownPad — редактор с предпросмотром в WebView2. Приложение на WPF: Markdown Monster, его редактор и предпросмотр — в WebView2. Этот вьюер кладёт каждое изменение правками, поэтому предпросмотр не прыгает — см. [Живой предпросмотр](Live-Preview-ru) |
| Точечные правки | контрол внутри документа меняет свой кусок исходника | этот вьюер: флажок задачи, сворачивание, поля карточки свойств и виджеты расширений пишут в исходник, если это включить, — [Списки задач](Task-Lists-ru#отметка-задач), [Медиа и данные](Kit-Media-ru#правка-значений); [правки](Kit-Text-ru#criticmarkup) только показываются |
| Правка нарисованного документа | текст правят таким, каким он выглядит, как в текстовом процессоре | WPF правит `FlowDocument` в `RichTextBox`, но MdXaml, Markdig.Wpf, WpfMarkdown и DotNetElements.Wpf.Markdown не говорят, что превращают правленый документ обратно в Markdown |
| Правка по блокам | блок под курсором показывает свой Markdown, остальное остаётся нарисованным | приложения: живой предпросмотр Obsidian, Typora. Компонент WPF: редактор этого проекта — см. [Редактор](Editor-ru) |

Исходник правимых блоков сохраняет вид отрисовки: заголовки — свой размер, таблица стоит столбцами, код
подсвечен, как в отрисовке, плашки, вики-ссылки, теги, упоминания и правки CriticMarkup — свои цвета.
Редактор ищет и заменяет в исходнике, вставляет HTML из буфера обмена Markdown-ом, обрамляет текст по
Ctrl+B и Ctrl+I, перенумеровывает нумерованный список и правит front matter по типам значений, — см.
[Редактор](Editor-ru).

## Источники

- MdXaml: [репозиторий](https://github.com/whistyun/MdXaml), [пакет](https://www.nuget.org/packages/MdXaml),
  [свой синтаксис](https://github.com/whistyun/MdXaml/blob/master/docs/original_enhance.md),
  [`MarkdownScrollViewer`](https://github.com/whistyun/MdXaml/blob/master/MdXaml/MarkdownScrollViewer.cs).
- Markdig.Wpf: [репозиторий](https://github.com/Kryptos-FR/markdig.wpf),
  [пакет](https://www.nuget.org/packages/Markdig.Wpf),
  [`MarkdownViewer`](https://github.com/Kryptos-FR/markdig.wpf/blob/master/src/Markdig.Wpf/MarkdownViewer.cs).
- Syncfusion SfMarkdownViewer: [документация](https://help.syncfusion.com/wpf/markdownviewer/overview),
  [API](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Markdown.SfMarkdownViewer.html),
  [пакет](https://www.nuget.org/packages/Syncfusion.SfMarkdownViewer.Wpf),
  [лицензия сообщества](https://www.syncfusion.com/products/communitylicense).
- WpfMarkdownViewer: [репозиторий](https://github.com/QuickerOrg/WpfMarkdownViewer),
  [пакет](https://www.nuget.org/packages/WpfMarkdownViewer).
- MarkdownViewer.Wpf: [репозиторий](https://github.com/KyleC69/MarkdownViewer.Wpf),
  [пакет](https://www.nuget.org/packages/MarkdownViewer.Wpf).
- MarkdownWPF: [репозиторий](https://github.com/IgorShaposhnikov/MarkdownWPF),
  [пакет](https://www.nuget.org/packages/MarkdownWPF),
  [пакет для HTML](https://www.nuget.org/packages/MarkdownWPF.Html),
  [`MarkdownViewer`](https://github.com/IgorShaposhnikov/MarkdownWPF/blob/master/src/MarkdownWPF/MarkdownViewer.cs),
  [рендереры](https://github.com/IgorShaposhnikov/MarkdownWPF/blob/master/src/MarkdownWPF/WpfVirtualizingRenderer.cs),
  [флажок задачи](https://github.com/IgorShaposhnikov/MarkdownWPF/blob/master/src/MarkdownWPF/Renderers/TaskListRenderer.cs),
  [ссылки](https://github.com/IgorShaposhnikov/MarkdownWPF/blob/master/src/MarkdownWPF/Renderers/LinkInlineRenderer.cs).
- WpfMarkdown: [репозиторий](https://github.com/iamlovedit/WpfMarkdown),
  [пакет](https://www.nuget.org/packages/WpfMarkdown),
  [`MarkdownViewer`](https://github.com/iamlovedit/WpfMarkdown/blob/master/WpfMarkdown.Controls/MarkdownViewer.cs),
  [рендерер](https://github.com/iamlovedit/WpfMarkdown/blob/master/WpfMarkdown.Controls/Rendering/MarkdownFlowDocumentRenderer.cs),
  [пример](https://github.com/iamlovedit/WpfMarkdown/blob/master/WpfMarkdown.Demo/MainWindow.xaml.cs).
- DotNetElements.Wpf.Markdown: [репозиторий](https://github.com/Felix-CodingClimber/DotNetElements.Wpf.Markdown),
  [пакет](https://www.nuget.org/packages/DotNetElements.Wpf.Markdown),
  [`MarkdownTextBlock`](https://github.com/Felix-CodingClimber/DotNetElements.Wpf.Markdown/blob/main/DotNetElements.Wpf.Markdown/MarkdownTextBlock.cs),
  [его шаблон](https://github.com/Felix-CodingClimber/DotNetElements.Wpf.Markdown/blob/main/DotNetElements.Wpf.Markdown/MarkdownTextBlock.xaml),
  [флажок задачи](https://github.com/Felix-CodingClimber/DotNetElements.Wpf.Markdown/blob/main/DotNetElements.Wpf.Markdown/TextElements/Extensions/MdTaskListCheckBox.cs).
- Редакторы: [AvalonEdit](https://github.com/icsharpcode/AvalonEdit),
  [Rhizine.AvalonEdit.MarkdownEditor](https://www.nuget.org/packages/Rhizine.AvalonEdit.MarkdownEditor),
  [RichMarkdownPad](https://www.nuget.org/packages/RichMarkdownPad.Controller),
  [Markdown Monster](https://weblog.west-wind.com/posts/2021/Jul/22/Markdown-Monster-20-is-here).
- Obsidian: [живой предпросмотр](https://obsidian.md/help/Live+preview+update); Typora: [сайт](https://typora.io/).
- WebView2: [WPF](https://learn.microsoft.com/microsoft-edge/webview2/platforms/wpf),
  [модель процессов](https://learn.microsoft.com/microsoft-edge/webview2/concepts/process-model).
- WPF: [раскладка `FlowDocument` в прокрутке](https://source.dot.net/PresentationFramework/MS/Internal/Documents/FlowDocumentFormatter.cs.html),
  [видимая область `VirtualizingStackPanel` без своей прокрутки](https://source.dot.net/PresentationFramework/System/Windows/Controls/VirtualizingStackPanel.cs.html),
  [форматы копирования](https://source.dot.net/PresentationFramework/System/Windows/Documents/TextEditorCopyPaste.cs.html),
  [привязки команд элемента раньше привязок его класса](https://source.dot.net/PresentationCore/System/Windows/Input/Command/CommandManager.cs.html),
  [выделение мышью только в контроле, который берёт фокус](https://source.dot.net/PresentationFramework/System/Windows/Documents/TextEditorMouse.cs.html),
  [выделение в `FlowDocumentScrollViewer`](https://learn.microsoft.com/dotnet/api/system.windows.controls.flowdocumentscrollviewer.isselectionenabled),
  [его диалог поиска](https://learn.microsoft.com/dotnet/api/system.windows.controls.flowdocumentscrollviewer.find),
  [`TextPointer.GetCharacterRect`](https://learn.microsoft.com/dotnet/api/system.windows.documents.textpointer.getcharacterrect),
  [`FlowDocument`](https://learn.microsoft.com/dotnet/api/system.windows.documents.flowdocument),
  [`RichTextBox`](https://learn.microsoft.com/dotnet/desktop/wpf/controls/richtextbox).
