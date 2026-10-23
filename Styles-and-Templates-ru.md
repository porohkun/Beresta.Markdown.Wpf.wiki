[English](Styles-and-Templates) | **Русский**

Вид вьюера меняется на трёх уровнях, от малого к большому: [ключи темы](Theming-ru) для отдельных
значений, стили для начертаний и блоков целиком, шаблоны для блоков, нарисованных по-своему. Бери
самый маленький уровень, которого хватает.

## Начертания

Жирный, курсив, зачёркнутый и ссылки оформляются стилями `Span` и `Hyperlink` с ключами
`Md.Strong.Style`, `Md.Emphasis.Style`, `Md.Strike.Style` и `Md.Link.Style`. У маркера, вставки,
названия произведения и сокращения — тоже стили `Span`: `Md.Marked.Style`, `Md.Inserted.Style`,
`Md.Cite.Style`, `Md.Abbreviation.Style`.

**`App.xaml`**, ресурсы приложения:

```xml
<Style x:Key="Md.Strong.Style" TargetType="Span">
    <Setter Property="FontWeight" Value="Bold" />
    <Setter Property="Foreground" Value="#B35900" />
</Style>

<Style x:Key="Md.Link.Style" TargetType="Hyperlink">
    <Setter Property="TextDecorations" Value="{x:Null}" />
</Style>
```

## Стили блоков

У каждого контрола блока есть ключ стиля; его перекрывают, чтобы поменять шаблон контрола и оставить
остальную тему.

| Ключ | Тип | Что рисует |
|---|---|---|
| `Md.Paragraph.Style` | `md:MdTextBlock` | абзацы и ячейки таблиц |
| `Md.Heading.Style` | `md:MdHeadingBlock` | заголовки, с триггерами по `Level` |
| `Md.CodeBlock.Style` | `md:CodeBlockPresenter` | блоки кода |
| `Md.CodeBlock.HeaderStyle` | `TextBlock` | шапку языка блока кода |
| `Md.CodeBlock.CopyButtonStyle` | `Button` | кнопку копирования блока кода |
| `Md.Quote.Style` | `md:QuotePresenter` | цитаты |
| `Md.List.Style` | `ItemsControl` | списки |
| `Md.List.MarkerStyle` | `TextBlock` | маркеры списков |
| `Md.Table.Style` | `md:MdTablePresenter` | таблицы |
| `Md.Paragraph.InlineCodeStyle`, `Md.Heading1.InlineCodeStyle` … `Md.Heading6.InlineCodeStyle` | `md:InlineCodePresenter` | код в строке абзацев и заголовков |
| `Md.Kbd.Style` | `md:InlineCodePresenter` | клавиши, `<kbd>` |
| `Md.Image.Style` | `md:MdImage` | картинки |
| `Md.Task.Style` | `md:MdTaskMark` | флажки задач |
| `Md.FootnoteLink.Style` | `md:MdFootnoteLink` | ссылки на сноски и `↩` |
| `Md.Footnote.MarkerStyle` | `TextBlock` | номер в определении сноски |
| `Md.Figure.CaptionStyle` | `md:MdTextBlock` | подписи фигур |
| `Md.Callout.Style` | `md:MdCalloutPresenter` | плашки |
| `Md.Callout.HeaderStyle` | `ToggleButton` | строку заголовка плашки; щелчок по ней сворачивает сворачиваемую плашку |
| `Md.Callout.TitleStyle`, `Md.Callout.DefaultTitleStyle` | `md:MdTextBlock`, `TextBlock` | свой заголовок плашки и заголовок её вида |
| `Md.Details.Style` | `md:MdDetailsPresenter` | сворачиваемые блоки |
| `Md.Details.HeaderStyle` | `ToggleButton` | строку заголовка сворачиваемого блока |
| `Md.Details.SummaryStyle`, `Md.Details.DefaultSummaryStyle` | `md:MdTextBlock`, `TextBlock` | свой заголовок сворачиваемого блока и `Md.Details.Title` |
| `Md.DefinitionList.Style` | `ItemsControl` | списки определений |
| `Md.DefinitionList.TermStyle` | `md:MdTextBlock` | термины списка определений |

Заголовок плашки цветом текста, а не цветом её вида:

**`App.xaml`**, ресурсы приложения:

```xml
<Style x:Key="Md.Callout.DefaultTitleStyle" TargetType="TextBlock" BasedOn="{StaticResource Md.Callout.DefaultTitleStyle}">
    <Setter Property="Foreground" Value="{DynamicResource Md.Paragraph.Foreground}" />
</Style>
```

Цитата на подкрашенном фоне вместо черты слева:

**`App.xaml`**, ресурсы приложения:

```xml
<Style x:Key="Md.Quote.Style" TargetType="md:QuotePresenter">
    <Setter Property="Template">
        <Setter.Value>
            <ControlTemplate TargetType="md:QuotePresenter">
                <Border Background="#FFF8E1" CornerRadius="4" Padding="12,8" Margin="0,0,0,4">
                    <md:MdBlocksPresenter Blocks="{TemplateBinding Blocks}" />
                </Border>
            </ControlTemplate>
        </Setter.Value>
    </Setter>
</Style>
```

## Шаблоны блоков

Шаблон заменяет то, как рисуется вид блока. Шаблоны держит `MdStyleProvider`; с `BasedOn` на
стандартный провайдер задаются только заменяемые шаблоны, остальные остаются стандартными.

![Свой шаблон заголовка](images/custom-template-ru.png)

**`App.xaml`**, ресурсы приложения:

```xml
<md:MdStyleProvider x:Key="MyStyleProvider" BasedOn="{StaticResource Md.DefaultStyleProvider}">
    <md:MdStyleProvider.HeadingTemplate>
        <DataTemplate DataType="{x:Type vm:HeadingVm}">
            <Border Margin="0,12,0,4" Padding="10,0,0,0" BorderThickness="4,0,0,0" BorderBrush="#326CF3">
                <md:MdHeadingBlock Level="{Binding Level}"
                                  Runs="{Binding Inlines}"
                                  Style="{DynamicResource Md.Heading.Style}"
                                  FontFamily="Georgia"
                                  Margin="0" />
            </Border>
        </DataTemplate>
    </md:MdStyleProvider.HeadingTemplate>
</md:MdStyleProvider>
```

**Окно или пользовательский контрол**:

```xml
<md:MarkdownViewer Markdown="{Binding Text}" StyleProvider="{StaticResource MyStyleProvider}" />
```

Всем вьюерам окна провайдер задают стилем. Шаблон вьюера приходит из стиля его темы, поэтому своему
стилю `BasedOn` не нужен.

**`MainWindow.xaml`**, ресурсы окна:

```xml
<Style TargetType="md:MarkdownViewer">
    <Setter Property="StyleProvider" Value="{StaticResource MyStyleProvider}" />
</Style>
```

### Что получает шаблон

Контекст данных шаблона — модель его блока, неизменяемая запись:

| Свойство провайдера | Модель | Члены модели |
|---|---|---|
| `ParagraphTemplate` | `vm:ParagraphVm` | `Inlines` |
| `HeadingTemplate` | `vm:HeadingVm` | `Level`, `Inlines`, `Id` |
| `CodeBlockTemplate` | `vm:CodeBlockVm` | `InfoString`, `Syntax`, `Code`, `Runs`, `IsFenced` |
| `QuoteTemplate` | `vm:QuoteVm` | `Blocks` |
| `ListTemplate` | `vm:ListVm` | `Ordered`, `Start`, `Depth`, `Items` из `vm:ListItemVm` (`MarkerText`, `Blocks`) |
| `TableTemplate` | `vm:TableVm` | `ColumnCount`, `Rows`, `Alignments`; у строки `IsHeader`, у ячейки `Inlines` или, в сетке-таблице, `Blocks` и `ColumnSpan` |
| `HorizontalRuleTemplate` | `vm:ThematicBreakVm` | — |
| `BlankLineTemplate` | `vm:BlankLineVm` | — |
| `FootnoteTemplate` | `vm:FootnoteVm` | `Order`, `Label`, `Blocks` |
| `FigureTemplate` | `vm:FigureVm` | `Blocks`, подписи — среди них |
| `FigureCaptionTemplate` | `vm:FigureCaptionVm` | `Inlines` |
| `FooterTemplate` | `vm:FooterVm` | `Blocks` |
| `CalloutTemplate` | `vm:CalloutVm` | `Kind`, `Title`, `Blocks`, `IsFoldable`, `IsFolded` |
| `DetailsTemplate` | `vm:DetailsVm` | `Summary`, `Blocks`, `IsOpen` |
| `DefinitionListTemplate` | `vm:DefinitionListVm` | `Items` из `vm:DefinitionItemVm` (`Terms`, `HasTerms`, `Blocks`); пункт без терминов — ещё одно определение пункта перед ним |
| `AlignedTemplate` | `vm:AlignedVm` | `Alignment` (`Left`, `Center`, `Right`, `Justify`), `Blocks` — HTML `align` и `<center>` |
| `ImageTemplate` | `vm:ImageVm`, строчный | `Url`, `Alt`, `Title`, `Width`, `Height`, `Href`, `LinkTitle` |
| `TaskTemplate` | `vm:TaskVm`, строчный | `IsChecked` |
| `FootnoteLinkTemplate` | `vm:FootnoteLinkVm`, строчный | `Order`, `Index`, `IsBack`, `Target` |

Стандартные шаблоны лежат в
[`Themes/Generic.xaml`](https://github.com/porohkun/Beresta.Markdown.Wpf/blob/main/Beresta.Markdown.Wpf/Themes/Generic.xaml)
под ключом `Md.DefaultStyleProvider` — их удобно брать за основу.

Свёрнута ли плашка или сворачиваемый блок — в его [состоянии виджета](Extensions-ru#состояние-виджета),
`MdFoldState` со свойством `IsExpanded`: оно переживает прокрутку и новый текст, а пока контролы правят
исходник — пишется в него, см. [Плашки](Kit-Callouts-ru#свёрнутость-в-исходнике). Свой шаблон
привязывает к нему презентер так же, как стандартный
(`xmlns:md="https://github.com/porohkun/Beresta.Markdown.Wpf"`):

```xml
<md:MdDetailsPresenter Summary="{Binding Summary}"
                      Blocks="{Binding Blocks}"
                      Style="{DynamicResource Md.Details.Style}"
                      IsExpanded="{Binding Path=(md:MdWidget.State).IsExpanded, RelativeSource={RelativeSource Self}, FallbackValue=True}" />
```

### Чтобы выделение работало

- Текст рисуют `md:MdTextBlock Runs="{Binding Inlines}"` (для заголовков — `md:MdHeadingBlock`): в нём
  работают выделение, подсветка, ссылки и строчные виджеты. Блок, который рисует текст иначе,
  выделяется только целиком.
- Вложенные блоки рисуют `md:MdBlocksPresenter Blocks="{Binding Blocks}"`: они получают те же шаблоны
  и ту же виртуализацию, что документ.
- Свой шаблон со своим `ScrollViewer` отдаёт колесо мыши странице через
  `md:NestedScroll.PassWheelToParent="True"` — см. [Прокрутку и виртуализацию](Scrolling-and-Virtualization-ru#вложенная-прокрутка).

## Шаблон вьюера

Если заменить шаблон самого `MarkdownViewer`, в нём должны остаться `ItemsPresenter` для блоков,
`md:MdLineGutter x:Name="PART_Gutter"` для [номеров строк](Line-Numbers-ru) и
`md:MdRowMarks x:Name="PART_RowMarks"` поверх блоков для [пометок во всю ширину](Search-Highlighting-ru#слои-пометок).
