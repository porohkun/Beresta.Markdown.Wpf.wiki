[English](Coordinates) | **Русский**

Приложение рисует своё поверх документа или рядом с ним: кнопки на полях, рамки, соединения между
двумя панелями. Вьюер говорит, где на экране куски текста и строки исходника, — сразу в координатах
элемента приложения — и когда раскладка меняется.

![Кнопки приложения у строк исходника](images/margin-buttons-ru.png)

## Одна точка входа

`GetCoordinates(element)` отдаёт `MdCoordinates` — геометрию документа в координатах элемента.
Считается при каждом вызове по нынешней раскладке.

| Член | Что даёт |
|---|---|
| `RangeRects(range)`, `RangeBounds(range)` | прямоугольники куска текстовой карты по экранным строкам и их общую рамку; есть только у созданных блоков |
| `LineTop(line)` | верх строки исходника; дробная часть — доля строки |
| `LinesRect(first, last)` | полосу строк исходника во всю ширину вьюера: от верха первой до верха строки за последней |
| `LineAt(point)` | строку исходника под точкой; дробная часть — доля строки |
| `PositionAt(point, snapToText)` | позицию текстовой карты под точкой; с `snapToText` — у ближайшего текста, без него вне текста — `null` |
| `VisibleLines()` | строки исходника у верхнего и нижнего краёв видимой области прокрутки |
| `VisibleRows()` | строки исходника, у которых есть своё место в видимой области, — там, где поля ставят их номера: верх и высоту каждой |

Строка внутри абзаца стоит там, где она начинается на экране: длинная строка исходника, которая
переносится на несколько экранных строк, следующую не сдвигает. Те же ответы в координатах самого
вьюера — `GetRangeRects`, `GetRangeBounds`, `GetSourceLineOffset`, `GetSourceLineAt` и
`GetPositionFromPoint` — см. [Выделение](Selection-ru#где-текст-на-экране) и
[Строки исходника и две панели](Source-Lines-and-Two-Panes-ru#строки-из-кода).

## Когда рисовать заново

`ViewportChanged` приходит, когда раскладка видимой части могла смениться: сдвинулась прокрутка снаружи
вьюера или внутри блока — блок кода или таблица прокрутились вбок; уточнились высоты блоков; пришёл новый
текст. По нему и перерисовывают своё.

## Кнопки на полях

Колонка приложения рядом с вьюером, в той же прокрутке. Кнопки создаются только для видимых строк,
стоят у своих строк и переставляются по `ViewportChanged`.

**`MainWindow.xaml`**:

```xml
<ScrollViewer>
    <Grid>
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="28" />
            <ColumnDefinition />
        </Grid.ColumnDefinitions>
        <Canvas x:Name="Marks" />
        <mdv:MarkdownViewer x:Name="Viewer"
                            Grid.Column="1"
                            Markdown="{Binding Text}"
                            ViewportChanged="OnViewportChanged" />
    </Grid>
</ScrollViewer>
```

**`MainWindow.xaml.cs`**, в классе окна (`using System.Windows.Controls.Primitives;`):

```csharp
private readonly HashSet<int> _bookmarks = [];

private void OnViewportChanged(object? sender, EventArgs e)
{
    Marks.Children.Clear();
    foreach (var (line, top, height) in Viewer.GetCoordinates(Marks).VisibleRows())
    {
        var button = new ToggleButton { Width = 12, Height = 12, IsChecked = _bookmarks.Contains(line), Tag = line };
        button.Click += OnBookmarkClick;
        Canvas.SetLeft(button, 8);
        Canvas.SetTop(button, top + (height - button.Height) / 2);
        Marks.Children.Add(button);
    }
}

private void OnBookmarkClick(object sender, RoutedEventArgs e)
{
    var line = (int)((ToggleButton)sender).Tag;
    if (!_bookmarks.Remove(line))
    {
        _bookmarks.Add(line);
    }
}
```

Сценарий витрины «Кнопки на полях» показывает закладки [пометками](Search-Highlighting-ru#слои-пометок)
своего слоя.

## Соединения между двумя панелями

Два вьюера в своих прокрутках и холст между ними: изменённый кусок — фигура от полосы его строк слева
к полосе справа. Обе полосы берутся из координат одного холста.

![Соединения между изменёнными кусками двух панелей](images/two-panes-connections-ru.png)

**`MainWindow.xaml.cs`**, рисуется заново по `ViewportChanged` обоих вьюеров (`using System.Windows.Shapes;`);
`_hunks` — изменённые куски вашего диффа: первая и последняя строка с каждой стороны:

```csharp
private void DrawConnections()
{
    Connections.Children.Clear();
    var left = LeftViewer.GetCoordinates(Connections);
    var right = RightViewer.GetCoordinates(Connections);

    foreach (var (leftFirst, leftLast, rightFirst, rightLast) in _hunks)
    {
        if (left.LinesRect(leftFirst, leftLast) is { } from && right.LinesRect(rightFirst, rightLast) is { } to)
        {
            Connections.Children.Add(new Polygon
            {
                Points = { new(0, from.Top), new(Connections.ActualWidth, to.Top), new(Connections.ActualWidth, to.Bottom), new(0, from.Bottom) },
                Fill = (Brush)FindResource("Md.Mark.Changed.Brush")
            });
        }
    }
}
```

Кусок, пустой с одной стороны, там — точка: `LineTop` строки, перед которой он стоит. Полный пример —
сценарий витрины «Две панели»; см. также [две панели](Source-Lines-and-Two-Panes-ru#две-панели).
