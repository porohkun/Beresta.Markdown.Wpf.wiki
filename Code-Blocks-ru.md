[English](Code-Blocks) | **Русский**

Блок кода в ограждении получает шапку с языком — первым словом после открывающего ограждения — и
моноширинный текст, который прокручивается вбок, а не переносит слова. Пока указатель над блоком, в
его углу видна кнопка копирования. Код с отступом в четыре пробела рисуется так же, только без шапки.
Блок на `csv` или `tsv` рисует таблицей готовое расширение [таблицы из CSV](Kit-Media-ru#таблицы-из-csv).

![Блок кода с кнопкой копирования](images/code-block-ru.png)

## Кнопка копирования

Кнопка копирует весь код, что бы ни было выделено: обычным текстом, блоком кода Markdown и HTML
`<pre><code class="language-…">`. Перед этим она поднимает `DataObject.Copying`, как и копирование
выделенного, — см. [Копирование](Copying-ru#своё-в-копировании). После щелчка значок ненадолго
становится галочкой.

`ShowCodeCopyButton` прячет кнопку. Это наследуемое вложенное свойство: его ставят на вьюер или один
раз на окно или список вьюеров.

**Окно или пользовательский контрол**:

```xml
<md:MarkdownViewer Markdown="{Binding Text}" ShowCodeCopyButton="False" />

<ItemsControl ItemsSource="{Binding Messages}" md:MarkdownViewer.ShowCodeCopyButton="False" />
```

Подсказка и имя для экранного диктора — ключ темы `Md.CodeBlock.CopyToolTip`; значки — ключи
`Geometry` `Md.CodeBlock.CopyIcon` и `Md.CodeBlock.CopiedIcon`. В своём шаблоне кнопка — часть
`PART_Copy`, а `CodeBlockPresenter.IsCopied` говорит, что код только что скопирован.

## Номера строк в коде

`ShowCodeLineNumbers` нумерует строки каждого блока кода с 1. Свойство тоже наследуется.

**Окно или пользовательский контрол**:

```xml
<md:MarkdownViewer Markdown="{Binding Text}" ShowCodeLineNumbers="True" />
```

Номера строк исходника всего документа — отдельная возможность, см. [Номера строк](Line-Numbers-ru).

## Вид

Цвета, шрифт и рамка — ключи `Md.CodeBlock.*`, см. [Тему](Theming-ru#все-ключи). Шаблон — стиль
`Md.CodeBlock.Style` или `CodeBlockTemplate` провайдера стилей, см.
[Стили и шаблоны](Styles-and-Templates-ru).

## Подсветка синтаксиса

Подсветчик красит куски кода по языку блока — первому слову после открывающего ограждения: ключевые
слова, типы, строки, числа, комментарии. По умолчанию подсветчика у вьюера нет, и код рисуется одним
цветом; [редактор](Editor-ru) подсвечивает сам.

![Подсвеченный код](images/code-highlight-ru.png)

Подсветка не меняет текст: выделение, поиск и копирование видят код как есть. Блок подсвечивается,
когда текст разбирается, а блок, который не изменился, заново не подсвечивается. Если подсветчик бросит
исключение, оно придёт в `RenderFailed`, а блок нарисуется одним цветом.

### Подсветчик AvalonEdit

`MdAvalonCodeHighlighter` из пакета редактора подсвечивает определениями, встроенными в AvalonEdit: C#,
JavaScript, HTML, XML, CSS, C++, Java, PHP, PowerShell, Python, SQL, VB, JSON, diff и Markdown. Он знает обычные имена этих языков — `cs`, `csharp`, `js`, `ts`, `xml`, `xaml`, `html`, `css`,
`cpp`, `java`, `php`, `ps1`, `powershell`, `vb`, `py`, `sql`, `json`, `diff` и другие — и расширения
файлов, которые знает AvalonEdit. TypeScript подсвечивается как JavaScript, C — как C++.

Редактор берёт его, если `CodeHighlighter` не задан. Чтобы подсвечивать им во вьюере, подключи пакет
`Beresta.Markdown.Wpf.Editor` — см. [Редактор](Editor-ru#установка) — и поставь `CodeHighlighter`. Это
наследуемое вложенное свойство: его ставят на вьюер или один раз на окно или список вьюеров.

**Окно или пользовательский контрол**:

```xml
<md:MarkdownViewer Markdown="{Binding Text}"
                   CodeHighlighter="{x:Static md:MdAvalonCodeHighlighter.Instance}" />

<ItemsControl ItemsSource="{Binding Messages}"
              md:MarkdownViewer.CodeHighlighter="{x:Static md:MdAvalonCodeHighlighter.Instance}" />
```

### Свой подсветчик

Подсветчик — это `IMdCodeHighlighter`: `Highlight(language, code)` возвращает куски кода — `MdCodeSpan`
с началом, длиной и видом — или `null`, если язык ему незнаком. Где куски перекрываются, побеждает
поздний. `IMdBackgroundSafe` говорит, что подсветчик можно звать из фонового потока: без него длинный
текст разбирается в потоке интерфейса — см. [Живой предпросмотр](Live-Preview-ru#длинный-текст-в-фоне).

**`LogHighlighter.cs`**, класс в приложении; он красит строки лога с ошибками, а остальные языки
оставляет AvalonEdit:

```csharp
using Beresta.Markdown.Wpf;
using Beresta.Markdown.Wpf.Editor;
using Beresta.Markdown.Wpf.Extensions;

public sealed class LogHighlighter : IMdCodeHighlighter, IMdBackgroundSafe
{
    public IReadOnlyList<MdCodeSpan>? Highlight(string language, string code)
    {
        if (language != "log")
        {
            return MdAvalonCodeHighlighter.Instance.Highlight(language, code);
        }

        var spans = new List<MdCodeSpan>();
        var start = 0;
        foreach (var line in code.Split('\n'))
        {
            if (line.Contains("ERROR"))
            {
                spans.Add(new(start, line.Length, "Deleted"));
            }

            start += line.Length + 1;
        }

        return spans;
    }
}
```

Вид `X` рисуется стилем темы `Md.Code.X.Style` — стилем `Span`. В теме есть виды `Keyword`, `Type`,
`String`, `Number`, `Comment`, `Preprocessor`, `Tag`, `Attribute`, `Punctuation`, `Inserted` и
`Deleted`; их цвета — ключи `Md.Code.<Вид>.Foreground`, см. [Тему](Theming-ru#все-ключи). Своему виду
нужен свой стиль.

**`App.xaml`**, после темы вьюера:

```xml
<Style x:Key="Md.Code.Warning.Style" TargetType="Span">
    <Setter Property="Foreground" Value="DarkOrange" />
    <Setter Property="FontWeight" Value="SemiBold" />
</Style>
```

Редактор рисует исходник кода теми же стилями.

Чтобы рисовать код своим контролом подсветки, замени `CodeBlockTemplate` шаблоном вокруг него или
преврати блоки одного языка в свой виджет расширением — см.
[Расширения](Extensions-ru#перекрытие-встроенного-синтаксиса). Блок, код которого нарисован без
`md:MdTextBlock`, выделяется только целиком.
