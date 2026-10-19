[English](Kit-Set-MkDocs) | **Русский**

`MkDocsSet` рисует предупреждения MkDocs и Material for MkDocs: `!!!` — плашка, `???` — сворачиваемая
плашка. Таблицам, сноскам, сокращениям, спискам определений и спискам задач набор не нужен.

![Предупреждения в синтаксисе MkDocs](images/kit-mkdocs-ru.png)

## Подключение

**`MainWindow.xaml`** (`xmlns:md="https://github.com/porohkun/Beresta.Markdown.Wpf"` на
корневом элементе):

```xml
<md:MarkdownViewer Markdown="{Binding Text}">
    <md:MarkdownViewer.Extensions>
        <md:MkDocsSet />
    </md:MarkdownViewer.Extensions>
</md:MarkdownViewer>
```

## Синтаксис

| Markdown | На экране |
|---|---|
| `!!! note "Заголовок"` и содержимое под отступом в четыре пробела | плашка; без заголовка — заголовок вида |
| `??? warning "Заголовок"` | сворачиваемая плашка, свёрнута |
| `???+ example "Заголовок"` | сворачиваемая плашка, развёрнута |

Виды и их другие имена — в [Плашках и сворачиваемом](Kit-Callouts-ru#виды).

**Любой `.md`-файл**:

```markdown
!!! note "Install"
    Run `dotnet add package Beresta.Markdown.Wpf`.

??? warning "Collapsed at first"
    Click the title to read.

???+ example "Open at first"
    A collapsible admonition that starts open.
```
