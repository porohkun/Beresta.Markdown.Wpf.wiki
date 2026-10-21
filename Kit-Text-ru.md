[English](Kit-Text) | **Русский**

Готовые расширения для вида и вычитки текста: чипы, коды цветов, CriticMarkup, скрытые комментарии,
спойлеры, статусы задач и сноски подсказкой. По умолчанию выключены и подключаются каждое одной строкой
(`xmlns:md="https://github.com/porohkun/Beresta.Markdown.Wpf"`), как
[плашки](Kit-Callouts-ru#подключение).

![Чипы, код цвета, правки, спойлер и статусы задач](images/kit-text-ru.png)

**`MainWindow.xaml`**:

```xml
<md:MarkdownViewer Markdown="{Binding Text}">
    <md:MarkdownViewer.Extensions>
        <md:Chips />
        <md:ColorChips />
        <md:CriticMarkup />
        <md:Comments />
        <md:Spoilers />
        <md:TaskStatuses />
        <md:FootnoteTips />
    </md:MarkdownViewer.Extensions>
</md:MarkdownViewer>
```

## Чипы

`Chips`: `::текст::` — чип, `::текст::{.вид}` — чип вида `info`, `success`, `warning` или `danger`;
любой другой вид — обычный чип. Чип — оформленный текст: выделяется по буквам, находится поиском.

**Любой `.md`-файл**:

```markdown
Status: ::done::{.success}, ::blocked::{.danger}, ::draft::.
```

## Коды цветов

`ColorChips`: код в строке, который целиком — цвет (`#RGB`, `#RRGGBB`, `#RRGGBBAA`, `rgb()`, `rgba()`,
`hsl()`, `hsla()`), получает рядом кружок этого цвета.

**Любой `.md`-файл**:

```markdown
The accent is `#0969DA`, the hover is `rgba(9, 105, 218, 0.8)`.
```

## CriticMarkup

`CriticMarkup` рисует правки оформленным текстом: `{++вставка++}`, `{--удаление--}`,
`{~~было~>стало~~}`, `{==выделение==}`; `{>>комментарий<<}` — значок с комментарием в подсказке.

**Любой `.md`-файл**:

```markdown
The draft was {~~rough~>polished~~}{>>ask the editor<<} and {++checked++}.
```

## Комментарии

`Comments`: `%%комментарий%%` внутри строки и блок между строками `%%` не рисуются.

**Любой `.md`-файл**:

```markdown
Visible text %%and a hidden note%%.

%%
A hidden block
of several lines.
%%
```

## Спойлеры

`Spoilers`: `||текст||` закрашен, пока по нему не щёлкнут; щелчок открывает его и закрывает снова, а
открытый спойлер остаётся открытым, пока меняется текст. В строке таблицы `|` делит ячейки, поэтому
спойлера там нет.

## Статусы задач

`TaskStatuses`: `- [/]` в работе, `- [-]` отменена, `- [>]` перенесена, `- [?]` под вопросом, `- [!]`
важная — знак в том же квадрате, что у [задачи](Task-Lists-ru), её цветом `Md.Task.Brush`;
`Task.Status` — знак статуса. Пока контролы правят исходник, щелчок пишет следующий статус в этом
порядке, а после последнего — снова первый, — см. [Отметка задач](Task-Lists-ru#отметка-задач).

## Сноски подсказкой

`FootnoteTips`: ссылка на сноску показывает сноску во всплывающей подсказке, а определение не рисуется
там, где написано.

## В исходнике редактора

В [редакторе](Editor-ru) чипы, правки и спойлеры рисуются своими стилями `Span`: фон, цвет и черта — как в
отрисовке; их обрамления — `::`, `{++` и `++}`, `||` и другие — знаки разметки, комментарий `{>>…<<}` —
знаки разметки целиком. Спойлер в исходнике не закрашен.

## Вид

| Ключ | Что это |
|---|---|
| `Md.Chip.Style`, `Md.Chip.Info.Style`, `Md.Chip.Success.Style`, `Md.Chip.Warning.Style`, `Md.Chip.Danger.Style` | стили `Span` чипов: фон `Md.Chip.Background`, у чипа `info` — фон упоминания `Md.Mention.Background`, у `success`, `warning` и `danger` — `Md.Chip.Success.Background`, `.Warning.Background`, `.Danger.Background`; текст — цветом плашки того же вида `Md.Callout.<Вид>.Brush` |
| `Md.ColorCode.Template` | шаблон кода цвета; `Md.ColorCode.SwatchSize`, `.SwatchMargin`, `.SwatchBorder`, `.SwatchBorderThickness` |
| `Md.Critic.Insertion.Style`, `Md.Critic.Deletion.Style`, `Md.Critic.Highlight.Style` | стили `Span` правок: вставка и удаление — цветами добавленного и удалённого у [пометок](Search-Highlighting-ru#слои-пометок) `Md.Mark.Added.LineBrush` и `Md.Mark.Removed.LineBrush`, выделение — фоном маркера `Md.Marked.Background` |
| `Md.Critic.Comment.Template` | значок комментария `Md.Critic.CommentIcon` видом пометки-комментария: цвет `Md.Mark.Comment.LineBrush`, размер `Md.Mark.IconSize`; `Md.Critic.CommentPadding` |
| `Md.Spoiler.Style` | стиль `Span` спойлера; `Md.Spoiler.Cover`, раскрытый спойлер — с фоном чипа `Md.Chip.Background` |
| `Md.TaskStatus.Template` | задача со статусом; знаки `Md.TaskStatus.InProgress.Icon`, `.Cancelled.Icon`, `.Forwarded.Icon`, `.Question.Icon`, `.Important.Icon` в квадрате 16 на 16 |
| `Md.FootnoteTip.Template` | ссылка на сноску с подсказкой; `Md.FootnoteTip.MaxWidth` |

«Копировать как Markdown» пишет чипы, правки, спойлеры и статусы задач обратно их синтаксисом.
