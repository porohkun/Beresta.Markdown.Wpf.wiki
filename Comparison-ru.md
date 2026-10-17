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
- **Этому вьюеру** нужен .NET 10, и из коробки у него нет подсветки кода, формул, диаграмм и печати:
  это оставлено [расширениям](Extensions-ru).

## Проект

| | Этот вьюер | MdXaml | Markdig.Wpf | Syncfusion SfMarkdownViewer | WpfMarkdownViewer | MarkdownViewer.Wpf | MarkdownWPF | WpfMarkdown | DotNetElements.Wpf.Markdown | WebView2 + Markdig |
|---|---|---|---|---|---|---|---|---|---|---|
| Как рисует | элементами WPF | `FlowDocument` | `FlowDocument` | не указано | сам рисует строки через `TextFormatter` | элементами WPF | элементами WPF в `VirtualizingStackPanel` | `FlowDocument` | `FlowDocument` | HTML в движке Edge |
| Разбор | Markdig | свой, от Markdown.Xaml | Markdig | пакет `Syncfusion.Markdown` | Markdig | Markdig | Markdig | Markdig | Markdig | Markdig |
| Лицензия | MIT | MIT | MIT | платная; бесплатная лицензия сообщества для небольших компаний | MIT | MIT | MIT | MIT | MIT | нужна среда WebView2 Runtime |
| .NET | .NET 10 | .NET Framework 4.5+, .NET Core 3.0+, .NET 6 | .NET Framework 4.5.2+, .NET Core 3.1, .NET 5 | .NET Framework 4.6.2+, .NET 8 | .NET 10 | .NET 10 | .NET Framework 4.7.2+, .NET 8 | .NET Framework 4.6.2+, .NET 6, .NET 8, .NET 10 | .NET 9 | — |
| Состояние на октябрь 2026 | 0.6.0 | 1.27.0 от февраля 2024, 2.0 в предварительной версии | в архиве с марта 2024 | 35.1.40, появился в 2026 | 0.1.0-preview.1 | 2.0.4368 | 1.1.4 от июня 2026 | 1.0.0 от июля 2026 | 0.4.0 от декабря 2024 | — |

## Работа с документом

| | Этот вьюер | MdXaml | Markdig.Wpf | Syncfusion SfMarkdownViewer | WpfMarkdownViewer | MarkdownViewer.Wpf | MarkdownWPF | WpfMarkdown | DotNetElements.Wpf.Markdown | WebView2 + Markdig |
|---|---|---|---|---|---|---|---|---|---|---|
| Блоки за краем экрана | не создаются | раскладываются, не рисуются | раскладываются, не рисуются | не указано | не создаются, и между сообщениями | не указано | создаются; в своей прокрутке не раскладываются, в твоей раскладываются | раскладываются, не рисуются | раскладываются, не рисуются | раскладывает браузер |
| Прокрутка | твоя: на странице, в списке | своя | своя | не указано | не указано | не указано | своя или твоя, если выключить `IsScrollViewerEnabled` | своя | своя | своя, браузера |
| Выделение сквозь блоки | да | да | да | не указано | да, и между сообщениями | не указано | нет: текст в `TextBlock` | да | нет: его `FlowDocumentScrollViewer` не берёт фокус | да |
| Копирование | обычный текст, Markdown, HTML | обычный текст, RTF, XAML | обычный текст, RTF, XAML | не указано | Markdown текстом | не указано | нет | обычный текст | нет | обычный текст, HTML |
| Новый текст | ложится правками; куски потока приходят из любого потока выполнения и попадают во вьюер пачками — [Живой предпросмотр](Live-Preview-ru#ответ-по-кускам) | весь текст заново | весь текст заново | не указано | потоком в последний блок | не указано | весь текст заново | весь текст заново | весь текст заново | на совести твоих скриптов |
| Поиск | поиск, который помечает совпадения и ходит по ним, слои пометок поверх текста — [Пометки и поиск](Search-Highlighting-ru) | диалог поиска WPF | диалог поиска WPF | не указано | не указано | не указано | не указано | диалог поиска WPF | не указано | на совести твоих скриптов |
| Строки исходника: номера, прокрутка к строке, две панели | да; две панели прокручиваются вместе или стоят вровень с пустыми местами — [Строки исходника и две панели](Source-Lines-and-Two-Panes-ru#две-панели) | не указано | не указано | не указано | не указано | не указано | не указано | не указано | не указано | на совести твоих скриптов |
| Где текст на экране | прямоугольники куска текста, позиция строки исходника в координатах вьюера или своего элемента — [Координаты](Coordinates-ru) | позиции символов через `TextPointer.GetCharacterRect` из WPF | позиции символов через `TextPointer.GetCharacterRect` из WPF | не указано | не указано | не указано | не указано | позиции символов через `TextPointer.GetCharacterRect` из WPF | не указано | на совести твоих скриптов |
| Задачи, которые отмечает пользователь | нет: задача — картинка своего состояния | не указано | не указано | не указано | не указано | не указано | нет: флажок недоступен | нет | нет: флажок не принимает щелчков | на совести твоих скриптов |
| Редактирование | нет, вьюер только показывает документ — см. [Редактирование](#редактирование) | не указано | не указано | не указано | не указано | не указано; в его примере редактор стоит рядом с предпросмотром | не указано; в его примере редактор стоит рядом с предпросмотром | нет, задуман только для чтения | не указано; в его примере редактор стоит рядом с предпросмотром | редактором на JavaScript |
| Кнопка копирования у блока кода | да | не указано | не указано | не указано | да | да | нет | да, и кнопка сохранения в файл | нет | на совести твоих скриптов |
| Приложение перехватывает щелчки по ссылкам | событие, команда, свой открыватель | команда | не указано | событие с отменой | не указано | свой навигатор | нет: ссылки на сайты и почту открывает сам | нет: открывает ссылки сам | событие | события навигации WebView2 |
| Вид | ключи ресурсов, стили, шаблоны блоков | стили WPF | не указано | настройки стиля | запись стиля, светлая и тёмная | словари ресурсов | стили WPF по ключам ресурсов | светлая и тёмная темы, стили по ключам ресурсов | объект темы: кисти, размеры, отступы | CSS |
| Свой синтаксис | расширения: разбор, модель, шаблон | плагины | не указано | не указано | плагины для кода, формул, SVG, Mermaid | свои рендереры | расширения Markdig со своими рендерерами | нет | нет, в планах | расширения Markdig и HTML |

## Markdown

| | Этот вьюер | MdXaml | Markdig.Wpf | Syncfusion SfMarkdownViewer | WpfMarkdownViewer | MarkdownViewer.Wpf | MarkdownWPF | WpfMarkdown | DotNetElements.Wpf.Markdown | WebView2 + Markdig |
|---|---|---|---|---|---|---|---|---|---|---|
| Таблицы | да, и сетки-таблицы, и CSV | да, с объединением ячеек | обычные и сетки, частично | да | да | да | да | да, с объединением ячеек в строке | только обычные | да |
| Списки задач | да | не указано | да | не указано | да | да | да | нет | да | да |
| Сноски | да | не указано | не указано | не указано | нет, в планах | не указано | нет | да | нет, в планах | да |
| Списки определений | да | не указано | не указано | не указано | не указано | не указано | нет | нет | нет | да |
| Плашки `> [!NOTE]` | да | не указано | не указано | не указано | не указано | не указано | нет | нет | да | да, со своим CSS |
| HTML | теги README: `<details>`, `<p align>`, `<img>` и другие | отдельным пакетом | не указано | не указано | несколько строчных тегов | частично | отдельным пакетом: таблицы, списки, картинки, ссылки, строчные теги | безопасное подмножество | нет и не планируется | весь |
| Подсветка кода | нет | да | не указано | не указано | да, плагином | не указано | нет | да | да | скриптом |
| Формулы | исходным текстом | не указано | не указано | не указано | да, плагином | не указано | нет | да, через WpfMath | нет | скриптом |
| Диаграммы Mermaid | кодом | не указано | не указано | не указано | да, плагином | не указано | кодом | кодом | нет | скриптом |
| Синтаксис других программ: вики-ссылки, плашки Obsidian, шорткоды | [готовые расширения](Kit-Sets-ru) | не указано | не указано | не указано | не указано | не указано | не указано | контейнеры `:::` | шорткоды эмодзи | свои расширения Markdig |

## Редактирование

Компоненты выше показывают Markdown, своего режима правки у них нет. Редакторы Markdown на WPF есть, и
они правят исходник; компонента, который правит Markdown прямо там, где он нарисован, не нашлось.
Редактирование Markdown бывает четырёх видов:

| Вид | Что это | Где есть |
|---|---|---|
| Предпросмотр рядом с редактором исходника | исходник в текстовом редакторе, нарисованный документ рядом | компоненты: AvalonEdit, в котором есть подсветка Markdown, и Rhizine.AvalonEdit.MarkdownEditor на его основе — с любым вьюером отсюда рядом; RichMarkdownPad — редактор с предпросмотром в WebView2. Приложение на WPF: Markdown Monster, его редактор и предпросмотр — в WebView2. Этот вьюер кладёт каждое изменение правками, поэтому предпросмотр не прыгает — см. [Живой предпросмотр](Live-Preview-ru) |
| Точечные правки | контрол внутри документа меняет свой кусок исходника | не в этом вьюере: [задачи](Task-Lists-ru) и [правки](Kit-Text-ru#criticmarkup) только показываются |
| Правка нарисованного документа | текст правят таким, каким он выглядит, как в текстовом процессоре | WPF правит `FlowDocument` в `RichTextBox`, но MdXaml, Markdig.Wpf, WpfMarkdown и DotNetElements.Wpf.Markdown не говорят, что превращают правленый документ обратно в Markdown |
| Правка по блокам | блок под курсором показывает свой Markdown, остальное остаётся нарисованным | приложения: живой предпросмотр Obsidian, Typora. Компонента WPF, который так умеет, не нашлось |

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
