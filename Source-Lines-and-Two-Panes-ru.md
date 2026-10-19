[English](Source-Lines-and-Two-Panes) | **Русский**

Каждый элемент документа знает строки исходника, из которых он взят, а вьюер переводит строки
исходника в позиции на экране и обратно. Этого хватает, чтобы держать вьюер в ногу с редактором,
помечать строки или показывать две версии документа рядом.

![Две версии документа вровень, напротив правок — пустые места](images/two-panes-ru.png)

## Строки из кода

Строки считаются с 0, в отличие от [номеров строк](Line-Numbers-ru) на экране. Дробная часть — доля
строки: `12.5` — середина строки 12.

| Задача | Член |
|---|---|
| где строка | `GetSourceLineOffset(line)` — позиция в координатах вьюера |
| какая строка в позиции | `GetSourceLineAt(offset)` |
| какая строка видна | `GetVisibleSourceLine(fraction)` — строка в доле высоты прокрутки; событие `ViewportChanged` говорит, когда спросить снова |
| прокрутить к строке | `ScrollToSourceLine(line, fraction)` — строка встаёт в долю высоты прокрутки |
| кусок текстовой карты по строкам | `TextMap.RangeOfSourceLines(start, end)` — для [пометок](Search-Highlighting-ru#слои-пометок) или выделения |
| строка позиции текстовой карты | `TextMap.SourceLineOf(position)` |

Прокрутка вокруг вьюера должна быть попиксельной: `ScrollViewer` такой и есть, списку нужен
`VirtualizingPanel.ScrollUnit="Pixel"`.

## Вслед за редактором

Вьюер и редактор `TextBox` прокручиваются вместе: `MdTextBoxLines` находит строки исходника редактора по
позициям знаков, так что перенос строк не мешает, а `MdScrollSync` держит в точке привязки обоих одну и
ту же строку исходника. Ведёт тот, с которым работает пользователь.

**`MainWindow.xaml`**, окно обрабатывает `Loaded` и `Unloaded`:

```xml
<Grid>
    <Grid.ColumnDefinitions>
        <ColumnDefinition />
        <ColumnDefinition />
    </Grid.ColumnDefinitions>

    <TextBox x:Name="Editor"
             AcceptsReturn="True"
             TextWrapping="Wrap"
             FontFamily="Consolas"
             VerticalScrollBarVisibility="Auto"
             TextChanged="OnEditorChanged" />

    <ScrollViewer Grid.Column="1">
        <md:MarkdownViewer x:Name="Viewer" Margin="24,16" />
    </ScrollViewer>
</Grid>
```

**`MainWindow.xaml.cs`**, в классе окна (`using Beresta.Markdown.Wpf.Scrolling;`):

```csharp
private MdScrollSync? _sync;

private void OnLoaded(object sender, RoutedEventArgs e)
    => _sync = new MdScrollSync(new MdTextBoxLines(Editor), Viewer, MdLineMap.Identity);

private void OnUnloaded(object sender, RoutedEventArgs e)
{
    _sync?.Dispose();
    _sync = null;
}

private void OnEditorChanged(object sender, TextChangedEventArgs e) => Viewer.Markdown = Editor.Text;
```

`MdTextBoxLines` ещё отвечает, где стоят видимые строки исходника редактора: `VisibleRows(element)`
отдаёт каждую строку с верхом и высотой экранной строки, с которой она начинается, в координатах вашего
элемента, — этого хватает для номеров строк в колонке рядом с редактором. Всё, у чего есть строки
исходника в своей прокрутке, прокручивается вместе с вьюером, если реализует `IMdScrollSide`; вьюер — тоже
сторона.

## Две панели

Какие строки двух версий соответствуют друг другу, говорит `MdLineMap`: пары опорных строк — например,
неизменённые строки диффа, — а между опорами строки пересчитываются линейно; двум копиям одного текста
опоры не нужны, `MdLineMap.Identity`. Сам дифф считает приложение. С картой дифф рядом показывают
тремя способами:

| Способ | Что видит пользователь |
|---|---|
| `MdScrollSync` | у каждой панели своя высота и своя прокрутка; ведёт панель, с которой работает пользователь, вторая догоняет её так, чтобы в точке привязки соответствующие строки стояли на одной высоте |
| `MdPaneAligner` | соответствующие строки стоят на одной высоте по всему документу, а напротив правки в другой панели — пустое место |
| вручную | своя логика на `GetVisibleSourceLine`, `ScrollToSourceLine` и [`Gaps`](#пустые-места) |

Оба помощника берут два вьюера и карту, отцепляются по `Dispose()` и принимают новую карту в `Map` —
после нового диффа их не пересоздают. Это две разные вещи: на панели вровень `MdScrollSync` не ставят.

### Синхронная прокрутка

**`MainWindow.xaml`**, два вьюера в двух прокрутках; окно обрабатывает `Loaded` и `Unloaded`:

```xml
<Grid>
    <Grid.ColumnDefinitions>
        <ColumnDefinition />
        <ColumnDefinition />
    </Grid.ColumnDefinitions>
    <ScrollViewer>
        <md:MarkdownViewer x:Name="LeftViewer" Markdown="{Binding Old}" Margin="24,16" />
    </ScrollViewer>
    <ScrollViewer Grid.Column="1">
        <md:MarkdownViewer x:Name="RightViewer" Markdown="{Binding New}" Margin="24,16" />
    </ScrollViewer>
</Grid>
```

**`MainWindow.xaml.cs`**, в классе окна (`using Beresta.Markdown.Wpf.Scrolling; using Beresta.Markdown.Wpf.Selection;`):

```csharp
private MdScrollSync? _sync;

private void OnLoaded(object sender, RoutedEventArgs e)
{
    var left = (LeftViewer.Markdown ?? string.Empty).Split('\n');
    var right = (RightViewer.Markdown ?? string.Empty).Split('\n');
    var matches = MatchLines(left, right);

    var anchors = matches.SelectMany(match => new[]
    {
        ((double)match.Left, (double)match.Right),
        (match.Left + 1.0, match.Right + 1.0)
    });
    _sync = new MdScrollSync(LeftViewer, RightViewer, new MdLineMap(anchors));

    MarkChanges(LeftViewer, left.Length, matches.Select(match => match.Left), "Removed");
    MarkChanges(RightViewer, right.Length, matches.Select(match => match.Right), "Added");
}

private void OnUnloaded(object sender, RoutedEventArgs e)
{
    _sync?.Dispose();
    _sync = null;
}

private static List<(int Left, int Right)> MatchLines(string[] left, string[] right)
{
    var matches = new List<(int Left, int Right)>();
    var next = 0;
    for (var i = 0; i < left.Length; i++)
    {
        var j = Array.IndexOf(right, left[i], next);
        if (j >= 0)
        {
            matches.Add((i, j));
            next = j + 1;
        }
    }

    return matches;
}

private static void MarkChanges(MarkdownViewer viewer, int lineCount, IEnumerable<int> matched, string style)
    => viewer.MarkLayers.Add(new MdMarkLayer("Diff")
    {
        Marks = Enumerable.Range(0, lineCount)
            .Except(matched)
            .Select(line => new MdMark(line, line) { Style = style })
            .ToList()
    });
```

Каждая совпавшая строка закреплена в начале и в конце, поэтому стоит вровень по всей своей высоте.
`MatchLines` — наивная заглушка, которая находит равные строки по порядку; настоящее приложение берёт
пары из своего диффа. Изменённые строки — [пометки](Search-Highlighting-ru#слои-пометок) во всю ширину;
соединения между панелями рисует приложение — см.
[Координаты](Coordinates-ru#соединения-между-двумя-панелями).

### Панели вровень

`MdPaneAligner` расставляет [пустые места](#пустые-места) так, чтобы каждая пара карты стояла в обеих
панелях на одной высоте. Обычно панели стоят в одной общей прокрутке — тогда синхронизировать нечего;
если у каждой своя, выравниватель держит их смещения равными. Места пересчитываются, когда уточняются
высоты блоков и приходит новый текст; у блоков за пределами видимого высоты оценённые, и их места
поправляются по ходу прокрутки, а видимое при этом не прыгает.

**`MainWindow.xaml`**, одна прокрутка на обе панели:

```xml
<ScrollViewer>
    <Grid>
        <Grid.ColumnDefinitions>
            <ColumnDefinition />
            <ColumnDefinition />
        </Grid.ColumnDefinitions>
        <md:MarkdownViewer x:Name="LeftViewer" Markdown="{Binding Old}" Margin="24,16" />
        <md:MarkdownViewer x:Name="RightViewer" Grid.Column="1" Markdown="{Binding New}" Margin="24,16" />
    </Grid>
</ScrollViewer>
```

**`MainWindow.xaml.cs`**, то же, что выше, только с выравнивателем вместо синхронизации:

```csharp
private MdPaneAligner? _aligner;

private void OnLoaded(object sender, RoutedEventArgs e)
{
    // карта и пометки — как в примере выше
    _aligner = new MdPaneAligner(LeftViewer, RightViewer, new MdLineMap(anchors));
}

private void OnUnloaded(object sender, RoutedEventArgs e)
{
    _aligner?.Dispose();
    _aligner = null;
}
```

### Пустые места

`Gaps` у вьюера — список `MdGap(line, height)`: пустое место такой высоты перед строкой исходника. Оно
встаёт перед самым внешним элементом, который начинается с этой строки: между блоками, перед пунктом
списка, перед блоком в цитате или плашке, перед строкой таблицы, между строками абзаца или кода — в коде
и в колонке номеров. У закрывающей ограды кода место встаёт в код, под его последнюю строку. Элементы не
режутся. Если с этой строки ничего не начинается — подчёркивание `===`
заголовка, разделитель таблицы, — место встаёт на ближайшую границу блока. Пустое место — не текст: не
выделяется, не копируется, своего номера на полях у него нет. Вид — ключ темы `Md.Gap.Brush`, по
умолчанию штриховка. Место внутри блока, которого ещё нет на экране, входит в оценку его высоты. С
[`JoinSoftLineBreaks`](How-It-Renders-ru#документ-сохраняет-форму-исходника) место у строки внутри абзаца
встаёт на границу абзаца.

**`MainWindow.xaml.cs`** (`using Beresta.Markdown.Wpf.Scrolling;`):

```csharp
Viewer.Gaps = [new MdGap(12, 40), new MdGap(30, 18.5)];
```
