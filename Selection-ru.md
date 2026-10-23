[English](Selection) | **Русский**

Текст во вьюере выделяется как в одном документе, а не как в отдельных полях: одно выделение идёт
сквозь абзацы, списки, таблицы и код, в том числе сквозь блоки, прокрученные за край.

![Выделение сквозь блоки и подсвеченное найденное](images/selection-ru.png)

## Мышь и клавиатура

| Действие | Что выходит |
|---|---|
| протянуть мышью | выделение от точки нажатия до указателя; за краем прокрутки страница прокручивается следом |
| Shift + щелчок | конец выделения переезжает к щелчку |
| двойной щелчок | выделяет слово |
| тройной щелчок | выделяет абзац, заголовок, ячейку таблицы или блок кода |
| Ctrl+A | выделяет весь документ |
| Ctrl+C, Ctrl+Shift+C | копируют — см. [Копирование](Copying-ru) |

На интерактивных элементах выделение не начинается: кнопки, флажки, поля ввода, списки, полосы
прокрутки. Свой элемент, который сам обрабатывает мышь, получает то же обращение через
`sel:MdSelection.IsInteractive`.

**Шаблон своего виджета** (см. [Расширения](Extensions-ru)):

```xml
<Canvas sel:MdSelection.IsInteractive="True" MouseLeftButtonDown="OnSketchMouseDown" />
```

## Позиции: текстовая карта

Выделение — это кусок позиций **текстовой карты**: текста всего документа одной строкой,
`Viewer.TextMap.Text`. Это тот текст, который видно на экране: без разметки Markdown, блоки разделены
переводами строк, ячейки таблицы — табуляцией, картинка или неделимый виджет — один знак
`MdTextMap.ObjectMark`. Карта покрывает и несозданные блоки, поэтому искать в ней можно обычными
строковыми методами. Каждое новое значение `Markdown` строит новую карту.

Позиция карты ведёт обратно в исходник: `TextMap.SourceLineOf(position)` — её строка исходника,
`TextMap.SourceOffsetOf(position)` — её место в тексте исходника. В тексте, который исходник хранит как
есть, место — тот же знак; где отрисовка расходится с исходником — экранирование, сущности, ссылка без
адреса, — начало этого куска; в блоке кода — та же строка и столбец. `TextMap.PositionOfSource(offset)`
ведёт обратно: позиция карты на месте исходника, `null` там, где место не нарисовано, — адрес ссылки,
ограждение кода.

**`MainWindow.xaml.cs`**, место исходника под мышью:

```csharp
var place = Viewer.GetPositionFromPoint(e.GetPosition(Viewer), snapToText: true) is { } position
    ? Viewer.TextMap.SourceOffsetOf(position)
    : null;
```

## Выделение из кода

`Select(start, length)`, `SelectAll()` и `ClearSelection()` меняют выделение, `ScrollToRange`
прокручивает к нему.

**`MainWindow.xaml.cs`**, в классе окна (`using Beresta.Markdown.Wpf.Selection;`):

```csharp
private void SelectFirst(string word)
{
    var index = Viewer.TextMap.Text.IndexOf(word, StringComparison.OrdinalIgnoreCase);
    if (index >= 0)
    {
        Viewer.Select(index, word.Length);
        Viewer.ScrollToRange(new MdTextRange(index, word.Length), 0.3);
    }
}
```

## Что выделено

| Член | Что даёт |
|---|---|
| `SelectionStart`, `SelectionLength` | кусок текстовой карты; свойства зависимостей, к ним можно привязаться |
| `SelectedText` | выделенный текст, как его видит пользователь |
| `SelectedMarkdown` | разметка выделенного — см. [Копирование](Copying-ru) |
| `SelectionChanged` | событие после того, как выделение сдвинулось |

**`MainWindow.xaml`**, строка состояния рядом с вьюером:

```xml
<TextBlock Text="{Binding SelectionLength, ElementName=Viewer, StringFormat='Selected: {0}'}" />
```

Новый текст сохраняет выделение на его словах, пока живы его блоки, — см.
[места, которые переживают новый текст](#места-которые-переживают-новый-текст); исчезли блоки — выделение
снимается.

## Места, которые переживают новый текст

Позиция текстовой карты верна только в своей карте, а каждый новый `Markdown` строит новую.
`TextMap.Track(range)` запоминает кусок так, что `TextMap.Find(tracked)` находит его в карте любого
следующего текста — по блокам, где стоят его концы, и тексту вокруг них. Блок исчез или его текст
переписан так, что ни один конец не нашёл своих слов, — кусок пропал: `null`. Своё место нашёл только
один конец или удалён текст куска — там остаётся пустой кусок. Выделение вьюера в обоих случаях
снимается.

**`MainWindow.xaml.cs`**, в классе окна (`using Beresta.Markdown.Wpf.Selection;`):

```csharp
private MdTrackedRange? _remembered;

private void Remember()
    => _remembered = Viewer.TextMap.Track(new MdTextRange(Viewer.SelectionStart, Viewer.SelectionLength));

private void ShowNewText(string text)
{
    Viewer.Markdown = text;
    if (_remembered is not null && Viewer.TextMap.Find(_remembered) is { } range)
    {
        Viewer.Select(range.Start, range.Length);
    }
}
```

Строки исходника отслеживаются так же: `TextMap.TrackSourceLines(start, end)` запоминает диапазон строк,
а `TextMap.Find(trackedLines)` отдаёт его строки в новом тексте — по блокам, где они стоят, и тексту
строк. Слой [пометок](Search-Highlighting-ru#слои-пометок) с `FollowsText` переносит свои пометки так сам.

## Выключить выделение

`IsSelectionEnabled="False"` снимает выделение, и ни мышь, ни Ctrl+A, ни `Select` ничего не
выделяют, пока его не вернут. Ctrl+A тогда уходит приложению: его получает привязка команды
`ApplicationCommands.SelectAll` на окне или панели вокруг вьюера.

```xml
<md:MarkdownViewer Markdown="{Binding Text}" IsSelectionEnabled="False" />
```

Цвет выделения — ключ темы `Md.Selection.Brush` или свойство вьюера `SelectionBrush`. Кисть рисуется
поверх текста, поэтому её делают полупрозрачной.

## Где текст на экране

`GetRangeRects(range)` возвращает прямоугольники куска по строкам, `GetRangeBounds(range)` — их общую
рамку; оба в координатах вьюера. Есть они только у созданных блоков: кусок за пределами видимого даёт
пустой список и `Rect.Empty`. Этого хватает, чтобы поставить кнопку рядом с выделением. То же в
координатах своего элемента — см. [Координаты](Coordinates-ru).

**`MainWindow.xaml`**, вьюер и холст над ним в одной ячейке сетки:

```xml
<ScrollViewer>
    <Grid Margin="24,16">
        <md:MarkdownViewer x:Name="Viewer"
                            Markdown="{Binding Text}"
                            SelectionChanged="OnSelectionMoved"
                            ViewportChanged="OnSelectionMoved" />
        <Canvas>
            <Button x:Name="AskButton" Content="Explain" Visibility="Collapsed" Focusable="False" />
        </Canvas>
    </Grid>
</ScrollViewer>
```

**`MainWindow.xaml.cs`**, в классе окна (`using Beresta.Markdown.Wpf.Selection;`):

```csharp
private void OnSelectionMoved(object? sender, EventArgs e)
{
    var bounds = Viewer.GetRangeBounds(new MdTextRange(Viewer.SelectionStart, Viewer.SelectionLength));
    AskButton.Visibility = bounds.IsEmpty ? Visibility.Collapsed : Visibility.Visible;
    if (!bounds.IsEmpty)
    {
        Canvas.SetLeft(AskButton, bounds.Left);
        Canvas.SetTop(AskButton, bounds.Bottom + 4);
    }
}
```

Обратное направление — `GetPositionFromPoint(point, snapToText)`: позиция текстовой карты под точкой.
С `snapToText: false` точка вне текста даёт `null`, с `true` — ближайший текст. Вместе со строками
исходника из карты это говорит, какая строка исходника под мышью.

**`MainWindow.xaml.cs`**, обработчик `MouseMove` вьюера; `StatusText` — `TextBlock` окна:

```csharp
private void OnViewerMouseMove(object sender, MouseEventArgs e)
{
    StatusText.Text = Viewer.GetPositionFromPoint(e.GetPosition(Viewer), snapToText: false) is { } position
                      && Viewer.TextMap.SourceLineOf(position) is { } line
        ? $"Source line {line + 1}"
        : string.Empty;
}
```
