[English](Live-Preview) | **Русский**

Новое значение `Markdown` не пересобирает документ: вьюер сопоставляет новый документ с показанным
и применяет разницу правками. Блоки, которые не изменились или изменились на своём месте, сохраняют
контролы, измеренные высоты и состояние виджетов; выделение остаётся, пока живы его блоки; видимое
не уезжает, когда текст меняется выше него. Поэтому вьюер годится и для предпросмотра рядом с
редактором, и для ответов, которые приходят по кускам.

## Предпросмотр рядом с редактором

**`MainWindow.xaml`**:

```xml
<Grid>
    <Grid.ColumnDefinitions>
        <ColumnDefinition />
        <ColumnDefinition />
    </Grid.ColumnDefinitions>

    <TextBox x:Name="Editor"
             AcceptsReturn="True"
             AcceptsTab="True"
             TextWrapping="Wrap"
             VerticalScrollBarVisibility="Auto"
             FontFamily="Consolas" />

    <ScrollViewer Grid.Column="1">
        <mdv:MarkdownViewer Markdown="{Binding Text, ElementName=Editor}" Margin="24,16" />
    </ScrollViewer>
</Grid>
```

Вьюер получает каждое нажатие клавиши. Каждая правка разбирает весь текст; длинный документ лучше
разбирать в фоне — см. [Длинный текст в фоне](#длинный-текст-в-фоне). Чтобы предпросмотр стоял там же,
где правка, прокручивайте редактор и вьюер вместе — см.
[Вслед за редактором](Source-Lines-and-Two-Panes-ru#вслед-за-редактором).

## Ответ по кускам

Ответ модели или сети, который приходит кусками, отдают вьюеру через `MdMarkdownStream`. `Append`
принимает кусок из любого потока выполнения, а вьюер получает весь накопленный текст пачкой не чаще раза в
`Interval`, сколько бы кусков ни пришло за это время. По умолчанию интервал — 100 мс; ноль — отдавать как
можно скорее. Первый кусок после паузы уходит сразу. Текст ложится правками, поэтому меняется только
хвост. `Complete` завершает поток: остаток уходит во вьюер сразу, а новый кусок до `Reset` — ошибка.
`Reset` очищает вьюер и начинает заново.

**`MainWindow.xaml`** (`xmlns:b="clr-namespace:Beresta.Markdown.Wpf.Behaviors;assembly=Beresta.Markdown.Wpf"` на
корневом элементе):

```xml
<ScrollViewer b:StickyScroll.Edge="Bottom">
    <mdv:MarkdownViewer x:Name="Viewer" Margin="24,16" />
</ScrollViewer>
```

**`MainWindow.xaml.cs`**, обработчик кнопки (`using Beresta.Markdown.Wpf.Streaming;`); куски здесь — слова
строки, которые приходят из фонового потока:

```csharp
private async void OnAnswer(object sender, RoutedEventArgs e)
{
    const string answer = "## Answer\n\nThe viewer gets **the text so far** in batches, so a streamed answer does not flicker.";
    var stream = new MdMarkdownStream(Viewer);

    await Task.Run(async () =>
    {
        foreach (var word in answer.Split(' '))
        {
            stream.Append(word + " ");
            await Task.Delay(40);
        }

        stream.Complete();
    });
}
```

Прокрутка с `StickyScroll.Edge="Bottom"` держится у конца ответа, пока её не уведут вверх, — см.
[Прилипание к краю](Scrolling-and-Virtualization-ru#прилипание-к-краю).

## Длинный текст в фоне

Текст длиной от `BackgroundParseThreshold` знаков разбирается вне потока интерфейса, а результат
ложится на документ правками в нём. Правки, пришедшие, пока текст разбирается, схлопываются в одну:
следующий разбор берёт последний текст. Текст короче разбирается сразу; по умолчанию — `0` — так
разбирается любой.

**`MainWindow.xaml`**:

```xml
<mdv:MarkdownViewer Markdown="{Binding Text, ElementName=Editor}" BackgroundParseThreshold="50000" />
```

Пока длинный текст разбирается, вьюер показывает прежний: `TextMap`, выделение и `SelectedMarkdown`
относятся к нему, а новый текст появляется, когда меняется `TextMap`. Расширения, их резолверы и
обработчики тогда вызываются из фонового потока; если какой-то из них там бросит исключение — например,
тронет контрол, — текст разберётся заново в потоке интерфейса. Если там он разберётся без ошибок,
исключение фонового разбора придёт в `RenderFailed` с `IsBackground`: расширение не готово к фоновому
потоку — см. [Расширения](Extensions-ru#когда-расширение-бросает-исключение).

## Устойчивые идентификаторы

У каждого элемента модели есть `NodeId` — устойчивый идентификатор, который переживает новый текст,
пока элемент не изменился или изменился на своём месте. По нему вьюер хранит контролы и
[состояние виджетов](Extensions-ru#состояние-виджета). Чтобы виджет сохранял контрол, его расширение
должно каждый раз возвращать один и тот же экземпляр `DataTemplate`.

## Другой документ

Новый текст ложится на старый правками: элемент, которому нашлась пара, сохраняет контрол, состояние
виджета и выделение. Когда вьюер показывает другой документ — следующую страницу, другой файл, — дай
ему новый `DocumentKey`: тогда из прежнего документа ничего не переходит. Ключ и текст меняются в
любом порядке.

**`MainWindow.xaml`**:

```xml
<mdv:MarkdownViewer DocumentKey="{Binding Page.Id}" Markdown="{Binding Page.Text}" />
```
