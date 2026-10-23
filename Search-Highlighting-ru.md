[English](Search-Highlighting) | **Русский**

Вьюер находит места в тексте и красит их: найденное, изменённые строки, комментарии приложения. Поле
поиска, кнопки и всплывающие окна остаются за приложением; вьюер даёт готовый поиск, слои пометок и
ответ на вопрос, что лежит под мышью.

![Совпадения поиска и текущее своим цветом](images/search-ru.png)

## Поиск

`MdSearch` ищет по тексту вьюера: помечает каждое совпадение, текущее — своим цветом, и прокручивает
к нему. Поле поиска и кнопки — контролы приложения; `MdSearch` сообщает о смене своих свойств, так что
их можно к нему привязать.

**`MainWindow.xaml`**:

```xml
<DockPanel>
    <StackPanel x:Name="SearchBar" DockPanel.Dock="Top" Orientation="Horizontal">
        <TextBox Width="200"
                 Text="{Binding Query, UpdateSourceTrigger=PropertyChanged}"
                 KeyDown="OnSearchKeyDown" />
        <CheckBox Content="Регистр" IsChecked="{Binding MatchCase}" />
        <CheckBox Content="Слово целиком" IsChecked="{Binding WholeWord}" />
        <TextBlock Text="{Binding Count, StringFormat='Найдено: {0}'}" />
    </StackPanel>
    <ScrollViewer>
        <md:MarkdownViewer x:Name="Viewer" Markdown="{Binding Text}" Margin="24,16" />
    </ScrollViewer>
</DockPanel>
```

**`MainWindow.xaml.cs`**, в классе окна (`using System.Windows.Input; using Beresta.Markdown.Wpf.Search;`):

```csharp
private readonly MdSearch _search;

public MainWindow()
{
    InitializeComponent();
    _search = new MdSearch(Viewer);
    SearchBar.DataContext = _search;
}

private void OnSearchKeyDown(object sender, KeyEventArgs e)
{
    if (e.Key != Key.Enter)
    {
        return;
    }

    if (Keyboard.Modifiers.HasFlag(ModifierKeys.Shift))
    {
        _search.Previous();
    }
    else
    {
        _search.Next();
    }
}
```

| Член | Что делает |
|---|---|
| `Query`, `MatchCase`, `WholeWord` | что искать; новое значение ищется сразу, текущим становится совпадение у прежнего места или после него, и вьюер прокручивает к нему, если его не видно |
| `Next()`, `Previous()` | делают текущим следующее или предыдущее совпадение, за концом — с другого конца, и прокручивают к нему, если его не видно |
| `Matches`, `Count`, `CurrentIndex`, `Current` | совпадения в текстовой карте, их число, текущее; `CurrentIndex` считается с нуля, `-1` — совпадений нет |
| `Brush`, `CurrentBrush` | кисти совпадений; не заданы — оформления темы `Found` и `Current` |
| `Dispose()` | убирает пометки поиска из вьюера |

Новый текст ищется заново, и текущее совпадение остаётся возле прежнего места. Регистр поиск не
учитывает по своим правилам, без культуры; у слова целиком по обе стороны нет буквы, цифры и `_`.

## Поиск в ленте

В чате или ленте каждое сообщение — свой вьюер. `MdFeedSearch.Query` на списке помечает совпадения в
каждом созданном вьюере внутри — без текущего совпадения и без прокрутки: к какому сообщению
переходить, приложение решает по своим данным. `MdFeedSearch.MatchCase` и `MdFeedSearch.WholeWord`
ставятся так же.

**`MainWindow.xaml`** (`xmlns:md="https://github.com/porohkun/Beresta.Markdown.Wpf"`):

```xml
<DockPanel>
    <TextBox x:Name="SearchBox" DockPanel.Dock="Top" />
    <ListBox ItemsSource="{Binding Messages}"
             md:MdFeedSearch.Query="{Binding Text, ElementName=SearchBox}"
             VirtualizingPanel.ScrollUnit="Pixel">
        <ListBox.ItemTemplate>
            <DataTemplate>
                <md:MarkdownViewer Markdown="{Binding Text}" />
            </DataTemplate>
        </ListBox.ItemTemplate>
    </ListBox>
</DockPanel>
```

## Поиск и замена в редакторе

`MdSourceSearch` из пакета редактора ищет в исходнике [`MarkdownEditor`](Editor-ru), а не в нарисованном
тексте, поэтому находит и то, что отрисовка прячет: адрес ссылки, знак разметки. Совпадения закрашиваются
под исходником правимых блоков и пометками в отрисовке — там, где найденный текст нарисован, — теми же
оформлениями темы `Found` и `Current`. Он привязывается, как `MdSearch`, и умеет заменять.

**`MainWindow.xaml.cs`**, в классе окна (`using Beresta.Markdown.Wpf.Editor;`):

```csharp
private readonly MdSourceSearch _search;

public MainWindow()
{
    InitializeComponent();
    _search = new MdSourceSearch(Editor);
    SearchBar.DataContext = _search;
}

private void OnReplace(object sender, RoutedEventArgs e) => _search.Replace(ReplaceBox.Text);

private void OnReplaceAll(object sender, RoutedEventArgs e) => _search.ReplaceAll(ReplaceBox.Text);
```

| Член | Что делает |
|---|---|
| `Query`, `MatchCase`, `WholeWord` | что искать; новое значение ищется сразу, и текущим становится совпадение у каретки или после неё |
| `Next()`, `Previous()` | делают текущим следующее или предыдущее совпадение: в `Blocks` и `Full` оно выделяется в исходнике, и его блоки становятся правимыми, в `View` и `Controls` к нему прокручивается отрисовка |
| `Replace(text)` | заменяет текущее совпадение и переходит к следующему |
| `ReplaceAll(text)` | заменяет все совпадения одним шагом отмены и возвращает, сколько заменено |
| `Matches`, `Count`, `CurrentIndex`, `Current` | совпадения местами исходника — `MdSourceSpan` со строками с нуля, — их число, текущее |
| `Dispose()` | убирает пометки и фон поиска |

Совпадения сдвигаются вслед за каждой правкой исходника сразу, не дожидаясь отрисовки; совпадение, которое
правка задела, уходит, а заново исходник ищется, когда правки стихнут на четверть секунды. В `View` ничего не
заменяется. Совпадение находится в отрисовке через `TextMap.PositionOfSource(offset)` — см.
[Выделение](Selection-ru#позиции-текстовая-карта).

## Слои пометок

Пометка — кусок текстовой карты или строки исходника с оформлением. Пометки одного владельца — поиска,
диффа, комментариев приложения — живут в своём слое, `MdMarkLayer`. Слои в `MarkLayers` рисуются по
порядку, выделение — поверх всех. Контролов в пометке нет: то, что отвечает на мышь, рисует приложение —
см. [Координаты](Coordinates-ru).

![Виды пометок](images/marks-ru.png)

| Вид | Что рисуется |
|---|---|
| `Fill` | заливка текста |
| `Underline` | черта под текстом |
| `Frame` | рамка вокруг текста, у каждой экранной строки своя |
| `Row` | строки во всю ширину документа; строка таблицы — от рамки до рамки |
| `Bar` | полоса на [полях](Line-Numbers-ru), справа от номеров строк |
| `Icon` | фигура (`Geometry`) на полях, слева от номера первой строки |
| `Caret` | вертикальная черта в начале куска; у пустого куска — на его месте |

Пометка берёт кусок текстовой карты — `new MdMark(range, kind)` — или строки исходника —
`new MdMark(startLine, endLine, kind)`; любой подходит к любому виду: строки заливки становятся своим
текстом, кусок строк во всю ширину — своими строками. Пустой кусок рисует только вертикальная черта:
она показывает место, где в другой версии есть текст. Полосы и значки рисуются, только пока видны поля,
`ShowSourceLineNumbers="True"`. `Tag` хранит любые данные приложения: они приходят вместе с пометкой из
[ответа, что под мышью](#что-под-мышью).

**`MainWindow.xaml.cs`**, комментарии рецензии, которые подчёркивают свой текст
(`using Beresta.Markdown.Wpf.Selection;`):

```csharp
private readonly MdMarkLayer _comments = new("Comments");

public MainWindow()
{
    InitializeComponent();
    Viewer.MarkLayers.Add(_comments);
}

private void AddComment(string comment)
{
    var range = new MdTextRange(Viewer.SelectionStart, Viewer.SelectionLength);
    _comments.Marks = [.. _comments.Marks, new MdMark(range, MdMarkKind.Underline) { Style = "Comment", Tag = comment }];
}
```

### Оформление

Кисть задают прямо, `Brush`, или именем оформления темы, `Style`. Имя берёт кисть заливки и строк из
ключа `Md.Mark.<Имя>.Brush`, а кисть черты, рамки, вертикальной черты, полос и значков — из
`Md.Mark.<Имя>.LineBrush`, без него — ту же кисть заливки. Кисти имён следуют за сменой темы. В теме есть имена `Found`, `Current`,
`Added`, `Removed`, `Changed` и `Comment`; своё имя — два своих ключа в ресурсах. Пометки рисуются
поверх текста, поэтому кисти заливки делают полупрозрачными.

**`App.xaml`**, в ресурсах приложения:

```xml
<SolidColorBrush x:Key="Md.Mark.Spelling.Brush" Color="#E53935" Opacity="0.15" />
<SolidColorBrush x:Key="Md.Mark.Spelling.LineBrush" Color="#E53935" />
```

Толщина черты, рамки и вертикальной черты, ширина полосы и размер значка — ключи темы
`Md.Mark.UnderlineThickness`, `Md.Mark.FrameThickness`, `Md.Mark.CaretThickness`, `Md.Mark.BarWidth`,
`Md.Mark.IconSize`.

### Когда текст меняется

Новый `Markdown` строит новую текстовую карту. Слой с `FollowsText = true` переносит свои пометки в
новый текст так же, как выделение, — см. [места, которые переживают новый текст](Selection-ru#места-которые-переживают-новый-текст), —
и убирает пометки, чей текст пропал; об этом сообщает `Changed` слоя. Остальные слои пометки не
трогают: их пересчитывает владелец, как это делает поиск.

### Декорации

`Decorations` — нижний слой: список `MdDecoration(range, brush)`, которые заливают куски текстовой
карты; заменяется целиком. Он остаётся для простых случаев; слой умеет всё то же и больше.

## Что под мышью

`GetMarksAt(point)` отдаёт пометки под точкой вьюера в порядке рисования, каждую вместе с её слоем: над
текстом — пометки текста под точкой и строки во всю ширину на её строке, на полях — полосы и значки её
строки. `GetMarksAt(position)` делает то же для позиции текстовой карты. Так приложение дополняет своё
контекстное меню и показывает подсказки; сам вьюер на щелчки по пометкам не отвечает.

**`MainWindow.xaml.cs`**, комментарий под мышью — подсказкой; у вьюера стоит
`MouseMove="OnViewerMouseMove"`:

```csharp
private void OnViewerMouseMove(object sender, MouseEventArgs e)
{
    Viewer.ToolTip = Viewer.GetMarksAt(e.GetPosition(Viewer))
        .Where(hit => hit.Layer == _comments)
        .Select(hit => hit.Mark.Tag)
        .FirstOrDefault();
}
```
