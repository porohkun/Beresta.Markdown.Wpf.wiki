[English](Kit-Callouts) | **Русский**

Готовые расширения для плашек и сворачиваемых блоков в синтаксисе Obsidian, MkDocs, Docusaurus,
VuePress и HackMD. Они поставляются с пакетом, по умолчанию выключены и подключаются каждое одной
строкой.

![Плашки Obsidian, MkDocs и Docusaurus](images/kit-callouts-ru.png)

## Подключение

Готовые расширения лежат в пространстве имён `Beresta.Markdown.Wpf.Kit`.

**`MainWindow.xaml`** (`xmlns:md="https://github.com/porohkun/Beresta.Markdown.Wpf"` на
корневом элементе):

```xml
<md:MarkdownViewer Markdown="{Binding Text}">
    <md:MarkdownViewer.Extensions>
        <md:ObsidianCallouts />
        <md:MkDocsAdmonitions />
        <md:CalloutContainers />
    </md:MarkdownViewer.Extensions>
</md:MarkdownViewer>
```

**`MainWindow.xaml.cs`**, в конструкторе (`using Beresta.Markdown.Wpf.Kit;`):

```csharp
Viewer.Extensions.Add(new ObsidianCallouts());
```

## Виды

Все три рисуют одни и те же [плашки](How-It-Renders-ru#плашка-любого-вида). Кроме пяти видов GitHub есть ещё
десять, у каждого свои цвет, значок и заголовок — ключи темы `Md.Callout.<Вид>.Brush`, `.Icon` и
`.Title`, см. [Тема → Виды плашек](Theming-ru#виды-плашек). Регистр букв не важен. Другое имя вида
получает вид того, чьё оно, а заголовком остаётся само.

| Вид | Другие имена |
|---|---|
| `note` | — |
| `tip` | `hint` |
| `important` | — |
| `warning` | `attention` |
| `caution` | — |
| `abstract` | `summary`, `tldr` |
| `info` | — |
| `todo` | — |
| `success` | `check`, `done` |
| `question` | `help`, `faq` |
| `failure` | `fail`, `missing` |
| `danger` | `error` |
| `bug` | — |
| `example` | — |
| `quote` | `cite` |

Любой другой вид рисуется заметкой со своим названием в заголовке. В Obsidian `important` и
`caution` — другие имена `tip` и `warning`; здесь они сохраняют вид GitHub.

## Плашки Obsidian

`ObsidianCallouts` добавляет к синтаксису GitHub то, что добавляет Obsidian: заголовок после вида и
`-` или `+` сразу после вида — плашка сворачивается; с `-` она сначала свёрнута. Плашки вкладываются.

**Любой `.md`-файл**:

```markdown
> [!faq]- Why is the sky blue?
> Because of Rayleigh scattering.

> [!example] Nested
> > [!quote]
> > A callout inside a callout.
```

## Предупреждения MkDocs

`MkDocsAdmonitions` читает `!!! вид "Заголовок"` с содержимым под отступом в четыре пробела; `???`
начинает свёрнутое сворачиваемое предупреждение, `???+` — развёрнутое. Заголовок — простой текст; без
него показывается заголовок вида.

**Любой `.md`-файл**:

```markdown
!!! warning "Breaking change"
    `Render` is gone, use `Draw`.

??? tip "More"
    Hidden until expanded.
```

## Контейнеры `:::вид`

`CalloutContainers` читает контейнеры Docusaurus, VuePress и HackMD: известный вид становится
плашкой, `details` и `spoiler` — сворачиваемым блоком. Заголовок идёт после имени или в квадратных
скобках, как в Docusaurus 3; `{state="open"}` сразу разворачивает спойлер HackMD. Контейнер с любым
другим именем показывает содержимое, как без расширения.

**Любой `.md`-файл**:

```markdown
:::tip Pro tip
Callouts cost nothing.
:::

:::details Click to expand
Hidden text.
:::
```

## Свёрнутость в исходнике

По умолчанию развёрнут ли блок, помнит только вьюер. Пока контролы правят исходник —
`AreControlsEditable`, см. [Отметка задач](Task-Lists-ru#отметка-задач), — разворачивание и
сворачивание пишется в исходник так, как его отмечает синтаксис, и HTML `<details>` тоже:

| Блок | Развёрнут | Свёрнут |
|---|---|---|
| `<details>` | `<details open>` | атрибут `open` убирается в любом написании: `open`, `open=""`, `open="open"` |
| плашка Obsidian | `> [!faq]+` | `> [!faq]-` |
| предупреждение MkDocs | `???+ tip` | `??? tip` |
| контейнер `:::details`, `:::spoiler` | `state="open"` в фигурных скобках после имени: `:::details {state="open"} Title` | параметры с `open` убираются, а пустые скобки — вместе с ними |

Остальное в строке остаётся как написано: другие атрибуты, заголовок, другие параметры.

## В исходнике редактора

В [редакторе](Editor-ru) строки плашки получают полосу цвета её вида, `Md.Callout.<Вид>.Brush`, а вид в
строке заголовка — `[!note]`, слово после `!!!` или `:::` — тот же цвет. Вид без своей кисти рисуется как
`note`, так же как в отрисовке.

## Копирование как Markdown

Плашки всех трёх расширений копируются синтаксисом Obsidian — `> [!ВИД]` со знаком сворачивания и
заголовком; сворачиваемые блоки — тегами `<details>` и `<summary>`.
