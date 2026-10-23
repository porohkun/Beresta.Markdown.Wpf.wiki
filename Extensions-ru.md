[English](Extensions) | **Русский**

Расширение учит вьюер своему синтаксису: добавляет конструкцию в разбор Markdig, превращает её узлы
в свои модели и даёт этим моделям шаблоны. Такая модель со своим шаблоном — **виджет**. Тем же
способом перекрывается и встроенный синтаксис.

![Строчный и блочный виджеты](images/widgets-ru.png)

## Устройство

Расширение — наследник `MdExtension`, который перекрывает то, что ему нужно:

| Член | Что делает |
|---|---|
| `SetupPipeline(builder)` | добавляет расширения и разборщики Markdig для своего синтаксиса |
| `ConvertBlock(block, context)` | превращает блок Markdig в свою модель блока; `null` — не свой |
| `ConvertBlocks(block, context)` | превращает блок Markdig в несколько моделей блоков; пустой список прячет блок; `null` — не свой |
| `ConvertInline(inline, context)` | превращает инлайн Markdig в свою строчную модель; `null` — не свой |
| `ConvertInlines(inline, context)` | превращает инлайн Markdig в несколько строчных моделей — текст, [оформленный текст](#оформленный-текст), виджеты; `null` — не свой |
| `SelectTemplate(item, container)` | возвращает шаблон своей модели; `null` — не своя |
| `CreateState(node)` | создаёт состояние виджета, которое переживает его контрол; `null` — состояния нет |
| `EditSource(node, state, context)` | что записать в исходник, когда твой виджет нажали или его состояние сменилось; `null` — ничего |
| `DescribeSource(node, look)` | как твой виджет выглядит в исходнике [редактора](Editor-ru), поверх вида по умолчанию |

Вьюер опрашивает расширения по порядку, раньше своего разбора и раньше провайдера стилей, так что
побеждает первое ответившее. `MdConvertContext` разбирает содержимое своего узла так же, как остальной
документ: `ConvertChildren` — вложенные блоки, `ConvertInlines` — строчное содержимое; `GetSource` и
`GetSpan` дают исходный текст и позицию узла.

Модели наследуются от `BlockVm` или `InlineVm`. Это записи, поэтому и свои модели — неизменяемые
записи.

## Блочный виджет

Заметка: свой контейнер `:::note Заголовок` с Markdown внутри. Свои контейнеры уже есть в стандартной
настройке разбора, поэтому расширение их только превращает.

**Любой `.md`-файл**:

```markdown
:::note Your own block
A container with **markdown inside**.
:::
```

**`NoteVm.cs`**:

```csharp
using Beresta.Markdown.Wpf.Selection;
using Beresta.Markdown.Wpf.ViewModels;

public sealed record NoteVm(string Title, IReadOnlyList<BlockVm> Blocks) : BlockVm, IMdTextSource
{
    public void WriteText(MdTextWriter writer)
    {
        writer.Text(Title);
        writer.Text("\n");
        writer.Blocks(Blocks);
    }
}
```

**`NoteExtension.cs`**:

```csharp
using System.Windows;
using Markdig.Extensions.CustomContainers;
using Markdig.Syntax;
using Beresta.Markdown.Wpf.Extensions;
using Beresta.Markdown.Wpf.ViewModels;

public sealed class NoteExtension : MdExtension
{
    public DataTemplate? Template { get; set; }

    public override BlockVm? ConvertBlock(Block block, MdConvertContext context)
        => block is CustomContainer { Info: "note" } container
            ? new NoteVm(container.Arguments ?? string.Empty, context.ConvertChildren(container))
            : null;

    public override DataTemplate? SelectTemplate(object item, DependencyObject container)
        => item is NoteVm ? Template : null;
}
```

**`MainWindow.xaml`**, вьюер:

```xml
<md:MarkdownViewer Markdown="{Binding Text}">
    <md:MarkdownViewer.Extensions>
        <local:NoteExtension>
            <local:NoteExtension.Template>
                <DataTemplate>
                    <Border Margin="0,4,0,8" Padding="12,8" CornerRadius="4" BorderThickness="4,0,0,0"
                            BorderBrush="#326CF3" Background="#F0F4FD">
                        <StackPanel>
                            <TextBlock Text="{Binding Title}" FontWeight="SemiBold" Margin="0,0,0,4" />
                            <md:MdBlocksPresenter Blocks="{Binding Blocks}" />
                        </StackPanel>
                    </Border>
                </DataTemplate>
            </local:NoteExtension.Template>
        </local:NoteExtension>
    </md:MarkdownViewer.Extensions>
</md:MarkdownViewer>
```

`md:MdBlocksPresenter` рисует вложенные блоки теми же шаблонами и с той же виртуализацией, что
документ. Контейнер, который не взяло ни одно расширение, рисуется своим содержимым.

## Строчный виджет со своим синтаксисом

Упоминание `@имя`. Такого синтаксиса Markdig не знает, поэтому расширение добавляет в разбор строчный
разборщик. Сам разборщик — обычный Markdig: разборщики других видов описаны в
[документации Markdig](https://github.com/xoofx/markdig).

**`Mentions.cs`**:

```csharp
using System.Windows;
using Markdig;
using Markdig.Helpers;
using Markdig.Parsers;
using Markdig.Renderers;
using Markdig.Syntax.Inlines;
using Beresta.Markdown.Wpf.Extensions;
using Beresta.Markdown.Wpf.Selection;
using Beresta.Markdown.Wpf.ViewModels;

public sealed class MentionInline : LeafInline
{
    public required string Name { get; init; }
}

public sealed class MentionParser : InlineParser
{
    public MentionParser()
    {
        OpeningCharacters = ['@'];
    }

    public override bool Match(InlineProcessor processor, ref StringSlice slice)
    {
        var start = slice.Start;
        var length = 0;
        while (char.IsLetterOrDigit(slice.PeekChar(length + 1)))
        {
            length++;
        }

        if (length == 0)
        {
            return false;
        }

        var position = processor.GetSourcePosition(start, out var line, out var column);
        processor.Inline = new MentionInline
        {
            Name = slice.Text.Substring(start + 1, length),
            Span = new(position, position + length),
            Line = line,
            Column = column
        };

        slice.Start += length + 1;
        return true;
    }
}

public sealed class MentionMarkdigExtension : IMarkdownExtension
{
    public void Setup(MarkdownPipelineBuilder pipeline)
    {
        if (!pipeline.InlineParsers.Contains<MentionParser>())
        {
            pipeline.InlineParsers.Insert(0, new MentionParser());
        }
    }

    public void Setup(MarkdownPipeline pipeline, IMarkdownRenderer renderer)
    {
    }
}

public sealed record MentionVm(string Name) : InlineVm, IMdCopyText
{
    public string CopyText => "@" + Name;
}

public sealed class MentionExtension : MdExtension
{
    public DataTemplate? Template { get; set; }

    public override void SetupPipeline(MarkdownPipelineBuilder pipeline)
        => pipeline.Extensions.AddIfNotAlready<MentionMarkdigExtension>();

    public override InlineVm? ConvertInline(Inline inline, MdConvertContext context)
        => inline is MentionInline mention ? new MentionVm(mention.Name) : null;

    public override DataTemplate? SelectTemplate(object item, DependencyObject container)
        => item is MentionVm ? Template : null;
}
```

**`MainWindow.xaml`**, внутри `<md:MarkdownViewer.Extensions>`:

```xml
<local:MentionExtension>
    <local:MentionExtension.Template>
        <DataTemplate>
            <Border Padding="6,0" CornerRadius="8" Background="#326CF3">
                <TextBlock Text="{Binding Name, StringFormat='@{0}'}" Foreground="White" />
            </Border>
        </DataTemplate>
    </local:MentionExtension.Template>
</local:MentionExtension>
```

Строчный виджет стоит в строке как один знак: выделяется целиком и вставляется своим `CopyText`.

## Текст виджета

Как виджет участвует в [выделении](Selection-ru) и [копировании](Copying-ru), зависит от его модели:

| Модель реализует | В текстовой карте | В скопированном тексте |
|---|---|---|
| `IMdTextSource` | свой текст и вложенные блоки, записанные `WriteText`; вложенные блоки выделяются как обычные | этот текст |
| `IMdCopyText` | один знак | `CopyText` |
| ничего | один знак | ничего |

Если виджет выделен целиком, «Copy as Markdown» записывает его исходный текст. Строчный виджет, который
лишь помогает — кнопки рядом с куском текста из того же узла, — реализует `IMdMarkdownText` с пустым
`MarkdownText`, чтобы исходник узла не записался дважды.

## Состояние виджета

Контрол виджета живёт недолго: он исчезает, когда блок уходит из видимого, и может пересоздаться
новым текстом. То, что должно пережить контрол, — свёрнут ли, какая вкладка выбрана, — кладут в
объект от `CreateState`. Вьюер хранит его по устойчивому идентификатору модели, пока модель есть в
документе, а шаблон читает его через наследуемое вложенное свойство `md:MdWidget.State`.

**`NoteState.cs`**:

```csharp
using System.ComponentModel;

public sealed class NoteState : INotifyPropertyChanged
{
    private bool _isExpanded = true;

    public event PropertyChangedEventHandler? PropertyChanged;

    public bool IsExpanded
    {
        get => _isExpanded;
        set
        {
            _isExpanded = value;
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(IsExpanded)));
        }
    }
}
```

**`NoteExtension.cs`**, ещё одно перекрытие:

```csharp
public override object? CreateState(NodeVm node) => node is NoteVm ? new NoteState() : null;
```

**`MainWindow.xaml`**, шаблон заметки; `BooleanToVisibility` — `BooleanToVisibilityConverter` в
ресурсах окна:

```xml
<DataTemplate>
    <StackPanel Margin="0,4,0,8">
        <ToggleButton Content="{Binding Title}"
                      HorizontalAlignment="Left"
                      IsChecked="{Binding (md:MdWidget.State).IsExpanded, RelativeSource={RelativeSource Self}}" />
        <md:MdBlocksPresenter Blocks="{Binding Blocks}"
                             Visibility="{Binding (md:MdWidget.State).IsExpanded, RelativeSource={RelativeSource Self}, Converter={StaticResource BooleanToVisibility}}" />
    </StackPanel>
</DataTemplate>
```

## Встроенные блоки для своего синтаксиса

Своему синтаксису не нужен свой шаблон, если подходит встроенный блок: расширение возвращает плашку
`CalloutVm` или сворачиваемый блок `DetailsVm`, а вьюер рисует его темой и сам помнит, свёрнут ли он.

**`SpoilerExtension.cs`**:

```csharp
using Markdig.Extensions.CustomContainers;
using Markdig.Syntax;
using Beresta.Markdown.Wpf.Extensions;
using Beresta.Markdown.Wpf.ViewModels;

public sealed class SpoilerExtension : MdExtension
{
    public override BlockVm? ConvertBlock(Block block, MdConvertContext context)
        => block is CustomContainer { Info: "spoiler" } container
            ? new DetailsVm([new RunVm(container.Arguments ?? "Spoiler")], context.ConvertChildren(container))
            : null;
}
```

**Любой `.md`-файл**, когда расширение подключено:

```markdown
:::spoiler The ending
The butler did it.
:::
```

Сворачиваемая плашка — `CalloutVm` с `IsFoldable = true`; с `IsFolded = true` она сначала свёрнута.

## Запись в исходник

Пока контролы правят исходник — `AreControlsEditable`, см. [Отметка задач](Task-Lists-ru#отметка-задач), —
виджет может менять свой кусок исходника. Вьюер спрашивает расширение, создавшее модель:
`EditSource(node, state, context)` возвращает `MdSourceEdit` — начало и длину заменяемого куска и новый
текст — или `null`. `state` — новое состояние, когда состояние от `CreateState` или свёрнутость
встроенного блока сообщает о смене через `INotifyPropertyChanged`, и `null`, когда виджет нажали.
`context.Text` — показанный текст исходника, `node.Source` — место узла в нём. Правка проходит через
`SourceEditRequested`, как отметка задачи.

Спойлер из раздела выше помнит в исходнике, развёрнут ли он: `:::spoiler+`.

**`SpoilerExtension.cs`**:

```csharp
using Markdig.Extensions.CustomContainers;
using Markdig.Syntax;
using Beresta.Markdown.Wpf;
using Beresta.Markdown.Wpf.Extensions;
using Beresta.Markdown.Wpf.ViewModels;

public sealed class SpoilerExtension : MdExtension
{
    public override BlockVm? ConvertBlock(Block block, MdConvertContext context)
        => block is CustomContainer { Info: "spoiler" or "spoiler+" } container
            ? new DetailsVm([new RunVm(container.Arguments ?? "Spoiler")], context.ConvertChildren(container))
            {
                IsOpen = container.Info == "spoiler+"
            }
            : null;

    public override MdSourceEdit? EditSource(NodeVm node, object? state, MdSourceContext context)
    {
        if (node is not DetailsVm details || state is not MdFoldState fold)
        {
            return null;
        }

        var mark = context.Text.IndexOf("spoiler", details.Source.Start, StringComparison.Ordinal) + "spoiler".Length;
        var open = mark < context.Text.Length && context.Text[mark] == '+';
        return open == fold.IsExpanded ? null : new MdSourceEdit(mark, open ? 1 : 0, open ? "" : "+");
    }
}
```

Контрол своего шаблона нажимается командой `MarkdownViewer.ActivateWidgetCommand` с моделью в
параметре; пока контролы не правят исходник, команда недоступна.

**`MainWindow.xaml`**, в шаблоне своего виджета:

```xml
<Button Content="Done"
        Command="{x:Static md:MarkdownViewer.ActivateWidgetCommand}"
        CommandParameter="{Binding}" />
```

## Оформление в исходнике

В [редакторе](Editor-ru) правимые блоки показывают свой исходник, нарисованный ключами темы. Встроенная
модель, которую сделало расширение, рисуется как встроенная. Своя модель рисуется по тому, что она пишет
в текстовую карту, — см. [Текст виджета](#текст-виджета): инлайны и блоки, которые она пишет, выглядят
как везде в документе, а текст вокруг них — знаки разметки; модель, которая не пишет ни того ни другого,
остаётся простым текстом. Поверх этого расширение описывает свой виджет в `DescribeSource(node, look)`
видами по имени: `look.Mark(start, length, name)` — для куска исходника,
`look.MarkLines(firstLine, lastLine, name)` — для строк исходника, считая с нуля. Поздняя пометка
рисуется поверх ранней, а пометки расширений — поверх встроенных. `look.MarkIndent(line, length)`
отмечает первые знаки строки её маркером: перенесённые строки этой строки начинаются после него — пункты
списков и цитаты отмечают свои маркеры сами. `look.MarkColumns(rows, alignments)` отмечает таблицу, чьи
столбцы редактор выравнивает: строки — строки исходника с местами разделителей, которыми кончаются их
ячейки. `look.Text` — показанный исходник, в котором места: в нём расширение находит свои знаки.

Вид с именем `X` берёт ключи темы `Md.X.*`:

| Ключи | Что дают |
|---|---|
| `Md.X.Foreground`, `Md.X.Background`, `Md.X.FontFamily`, `Md.X.FontWeight`, `Md.X.FontStyle`, `Md.X.FontSize` | цвет текста, фон и шрифт куска |
| `Md.X.Background`, `Md.X.BorderBrush`, `Md.X.BorderThickness` | фон строк во всю ширину и полоса слева от них: её цвет и толщина слева |
| `Md.X.Margin` | строки: верхнее поле перед первой строкой и нижнее после последней — высота, которая у блока в рисунке |
| `Md.X.Height` | строки: высота пустой строки — ею встаёт пустая строка вида или строка из пробелов |

Свойство без своего ключа берётся из сеттера стиля `Md.X.Style`, если он есть: `Foreground`,
`Background`, `FontFamily`, `FontWeight`, `FontStyle`, `FontSize` и `TextDecorations`.

Встроенные имена — `Heading1`–`Heading6`, `InlineCode`, `CodeBlock`, `Quote`, `Callout.<Вид>` для
плашек, `BlankLine` для пустых строк между блоками, `Code.<Вид>` для подсвеченного кода и `Source.Markup` для знаков разметки, см. [Редактор](Editor-ru#вид-исходника); у `Bold`, `Italic`, `Strike` и `Link` своих ключей
нет: это жирный, курсив, зачёркнутый и цвет `Md.Paragraph.LinkForeground`.

Заметка из [блочного виджета](#блочный-виджет) пишет в текстовую карту свои вложенные блоки, поэтому в
исходнике они выглядят как везде, а её строки `:::note` — знаки разметки. Расширение добавляет фон и
полосу.

**`NoteExtension.cs`**, в расширении:

```csharp
public override void DescribeSource(NodeVm node, MdSourceLook look)
{
    if (node is NoteVm note)
    {
        look.MarkLines(note.Source.StartLine, note.Source.EndLine, "Note");
    }
}
```

**`App.xaml`**, после темы редактора:

```xml
<SolidColorBrush x:Key="Md.Note.Background" Color="#F0F4FD" />
<SolidColorBrush x:Key="Md.Note.BorderBrush" Color="#326CF3" />
<Thickness x:Key="Md.Note.BorderThickness">4,0,0,0</Thickness>
```

## Перекрытие встроенного синтаксиса

Расширения видят узлы Markdig раньше вьюера, поэтому могут взять на себя любую встроенную
конструкцию.

### Сноски подсказкой

Вьюер рисует определение сноски там, где оно написано. Чтобы показывать его у ссылки, расширение
превращает каждую ссылку на сноску в виджет с текстом сноски в подсказке, а каждое определение — в
пустой блок.

**`FootnoteTips.cs`**:

```csharp
using System.Windows;
using Markdig.Extensions.Footnotes;
using Markdig.Syntax;
using Markdig.Syntax.Inlines;
using Beresta.Markdown.Wpf.Extensions;
using Beresta.Markdown.Wpf.Selection;
using Beresta.Markdown.Wpf.ViewModels;

public sealed record FootnoteTipVm(int Order, string Markdown) : InlineVm, IMdCopyText
{
    public string CopyText => $"[{Order}]";
}

public sealed record HiddenBlockVm : BlockVm, IMdTextSource
{
    public void WriteText(MdTextWriter writer)
    {
    }
}

public sealed class FootnoteTipExtension : MdExtension
{
    private static readonly DataTemplate Nothing = new();

    public DataTemplate? TipTemplate { get; set; }

    public override InlineVm? ConvertInline(Inline inline, MdConvertContext context)
        => inline is FootnoteLink { IsBackLink: false } link
            ? new FootnoteTipVm(link.Footnote.Order, string.Join("\n\n", link.Footnote.Select(context.GetSource)))
            : null;

    public override BlockVm? ConvertBlock(Block block, MdConvertContext context)
        => block is Footnote ? new HiddenBlockVm() : null;

    public override DataTemplate? SelectTemplate(object item, DependencyObject container)
        => item switch
        {
            FootnoteTipVm => TipTemplate,
            HiddenBlockVm => Nothing,
            _ => null
        };
}
```

**`MainWindow.xaml`**, вьюер; подсказка показывает сноску ещё одним вьюером:

```xml
<md:MarkdownViewer Markdown="{Binding Text}">
    <md:MarkdownViewer.Extensions>
        <local:FootnoteTipExtension>
            <local:FootnoteTipExtension.TipTemplate>
                <DataTemplate>
                    <TextBlock Text="{Binding Order, StringFormat='[{0}]'}" Foreground="#326CF3" Cursor="Help">
                        <TextBlock.ToolTip>
                            <ToolTip MaxWidth="400">
                                <md:MarkdownViewer Markdown="{Binding Markdown}" />
                            </ToolTip>
                        </TextBlock.ToolTip>
                    </TextBlock>
                </DataTemplate>
            </local:FootnoteTipExtension.TipTemplate>
        </local:FootnoteTipExtension>
    </md:MarkdownViewer.Extensions>
</md:MarkdownViewer>
```

Пустые строки вокруг определения остаются отступами. То же самое есть готовым, с шаблоном темы:
[`FootnoteTips`](Kit-Text-ru#сноски-подсказкой).

### Блок кода одного языка

Так же блоки одного языка становятся виджетом — например, диаграммами, которые рисует свой контрол:

```csharp
public sealed record DiagramVm(string Code) : BlockVm;

public override BlockVm? ConvertBlock(Block block, MdConvertContext context)
    => block is FencedCodeBlock { Info: "mermaid" } code ? new DiagramVm(code.Lines.ToString()) : null;
```

## Ссылка из виджета

Кнопка или другой контрол своего виджета переходит по ссылке так же, как ссылка в тексте: сначала
обработчики `MarkdownLink.Navigate` приложения, затем якорь документа, затем открыватель ссылок — см.
[Ссылки приложения](Application-Links-ru). В шаблоне для этого есть команда
`MarkdownLink.ActivateCommand`, её параметр — ссылка; здесь это `Url` модели виджета.

**`MainWindow.xaml`**, в шаблоне своего виджета:

```xml
<Button Content="Open the plan"
        Command="{x:Static md:MarkdownLink.ActivateCommand}"
        CommandParameter="{Binding Url}" />
```

Из кода то же делает `MarkdownLink.Activate(element, href)`; `element` — контрол своего виджета.

## Оформленный текст

Не всякому своему синтаксису нужен виджет: кусок текста со своим видом — чип, вставка или удаление
правки — может остаться текстом. Тогда он выделяется кусками, находится поиском и переносится, как
остальной текст. Кусок текста `RunVm` несёт имя своего оформления в `StyleName` и рисуется стилем
`Span` с ключом темы `Md.<StyleName>.Style`; `Markup` — обрамление, с которым он попадает в
«Копировать как Markdown». В исходнике [редактора](Editor-ru) кусок рисуется видом своего `StyleName`,
а обрамление — знаками разметки там, где исходник им начинается и кончается, — см.
[Оформление в исходнике](#оформление-в-исходнике).

Один узел Markdig часто даёт несколько кусков — простой и жирный текст в одном чипе, — поэтому их
возвращают из `ConvertInlines`. Пустой список прячет узел. Кусок текста, созданный с нуля, берёт
начертание своего места — жирный, курсив, ссылку вокруг — из `context.CreateRun(text)`. Когда
обрамление само записывает ссылку куска, как `[[Страница]]`, `ReplacesLink = true` не даёт поставить
вокруг него разметку ссылки Markdown.

У оформленного куска тоже бывает [состояние](#состояние-виджета): `CreateState` получает его `RunVm`,
стиль `Span` читает состояние через `md:MdWidget.State`, а состояние с `IMdClickableState` получает
щелчок по куску, который ничего не выделил, — так раскрывается спойлер.

**`ChipExtension.cs`**, для `::text::` — строчного контейнера Markdig:

```csharp
using Markdig.Extensions.CustomContainers;
using Markdig.Syntax.Inlines;
using Beresta.Markdown.Wpf.Extensions;
using Beresta.Markdown.Wpf.ViewModels;

public sealed class ChipExtension : MdExtension
{
    public override IReadOnlyList<InlineVm>? ConvertInlines(Inline inline, MdConvertContext context)
        => inline is CustomContainerInline chip
            ? context.ConvertInlines(chip)
                .Select(converted => converted is RunVm run ? run with { StyleName = "Chip", Markup = new("::", "::") } : converted)
                .ToList()
            : null;
}
```

**`App.xaml`**, ресурсы приложения:

```xml
<Style x:Key="Md.Chip.Style" TargetType="Span">
    <Setter Property="Background" Value="#DDF4FF" />
    <Setter Property="Foreground" Value="#0969DA" />
</Style>
```

## Наборы расширений

`MdExtensionSet` подключает несколько расширений одним: вьюер опрашивает набор, набор — свои расширения
по порядку. Набор ставится в `Extensions` рядом с одиночными расширениями; собирают его до
подключения.

**`MainWindow.xaml`**:

```xml
<md:MarkdownViewer Markdown="{Binding Text}">
    <md:MarkdownViewer.Extensions>
        <md:MdExtensionSet>
            <local:ChipExtension />
            <local:SpoilerExtension />
        </md:MdExtensionSet>
        <local:MentionExtension />
    </md:MarkdownViewer.Extensions>
</md:MarkdownViewer>
```

Свой набор наследуется от `MdExtensionSet` и заполняет `Extensions` в конструкторе — тогда он
подключается одной строкой.

**`ReviewSet.cs`**:

```csharp
using Beresta.Markdown.Wpf.Extensions;

public sealed class ReviewSet : MdExtensionSet
{
    public ReviewSet()
    {
        Extensions.Add(new ChipExtension());
        Extensions.Add(new SpoilerExtension());
    }
}
```

**`MainWindow.xaml.cs`**, в конструкторе:

```csharp
Viewer.Extensions.Add(new ReviewSet());
```

Готовые наборы под синтаксис GitHub, Obsidian и других программ — в [Наборах](Kit-Sets-ru).

## Общие расширения на много вьюеров

`SharedExtensions` даёт многим вьюерам одну коллекцию. Свойство наследуется: заданное на окне или
панели, оно доходит до всех вьюеров внутри; задать его можно и стилем. Вьюер опрашивает сначала свои
`Extensions`, потом общие.

**`App.xaml`**, ресурсы приложения, после шаблонов `NoteTemplate` и `MentionTemplate`:

```xml
<md:MdExtensionCollection x:Key="AppExtensions">
    <local:NoteExtension Template="{StaticResource NoteTemplate}" />
    <local:MentionExtension Template="{StaticResource MentionTemplate}" />
</md:MdExtensionCollection>
```

**`MainWindow.xaml`**, на окне:

```xml
<Window ...
        md:MarkdownViewer.SharedExtensions="{StaticResource AppExtensions}">
```

Или для всех вьюеров приложения — **`App.xaml`**, после коллекции:

```xml
<Style TargetType="md:MarkdownViewer">
    <Setter Property="SharedExtensions" Value="{StaticResource AppExtensions}" />
</Style>
```

Расширение, добавленное в общую коллекцию или убранное из неё, доходит до всех вьюеров с ней.
Вьюеры коллекция в памяти не держит.

## Когда расширение бросает исключение

Исключение расширения вьюер ловит, чтобы ошибка в нём не роняла окно:

- узел, на котором бросил `ConvertBlock` или `ConvertInline`, достаётся следующему расширению, а
  потом встроенному разбору;
- `SetupPipeline`, который бросил, не оставляет ни одного своего расширения Markdig;
- `SelectTemplate`, который бросил, уступает шаблону темы, `CreateState` — следующему расширению;
- `EditSource`, который бросил, оставляет исходник как был;
- виджет, у которого бросил `WriteText`, становится неделимым; в скопированной разметке виджет, у
  которого бросил текст, пишется своим исходником.

Текст, который не разобрал сам Markdig, показывается строками исходника. Каждое пойманное исключение
приходит в `RenderFailed` вместе с расширением, чей метод или виджет его бросил.

**`MainWindow.xaml.cs`**, в конструкторе после `InitializeComponent()` (`using System.Diagnostics;`):

```csharp
Viewer.RenderFailed += (_, e) => Trace.TraceError($"{e.Extension?.GetType().Name ?? "Markdig"}: {e.Exception}");
```

Событие приходит в потоке интерфейса, когда документ уже показан. `IsBackground` отмечает исключение
фонового разбора, после которого тот же текст разобрался без ошибок в потоке интерфейса — см.
[Живой предпросмотр](Live-Preview-ru#длинный-текст-в-фоне).

## Что полезно знать

- Для одного вида модели возвращай один и тот же экземпляр `DataTemplate`, а не новый на каждый
  вызов: тогда виджет сохраняет контрол, когда текст вокруг меняется.
- Виджет может поменять высоту после загрузки — картинка, диаграмма: видимая часть документа при
  этом стоит на месте.
- Добавление или удаление расширения заново разбирает документ и пересоздаёт его блоки.
- Длинный текст может разбираться в фоновом потоке — см.
  [Живой предпросмотр](Live-Preview-ru#длинный-текст-в-фоне). Расширение, которому нужен поток
  интерфейса, перекрывает `AllowsBackgroundParse` и возвращает `false`.
