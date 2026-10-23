[English](Kit-Links) | **Русский**

Готовые расширения для связей между документами и людьми: вики-ссылки, встраивание картинок, теги,
упоминания, ссылки на задачи и оглавление на месте. По умолчанию выключены и подключаются каждое одной
строкой, как [плашки](Kit-Callouts-ru#подключение).

Смысл задаёт приложение. Щелчок по вики-ссылке, тегу или упоминанию идёт путём
[ссылок](Application-Links-ru): событие `MarkdownLink.Navigate` получает цель `wiki:Страница#Раздел`,
`tag:имя` или `mention:имя`, и обработчик приложения открывает то, что она значит. Есть ли страница и
как зовут человека, расширение спрашивает у резолвера — `IMdLinkResolver`, который реализует
приложение.

![Вики-ссылки, тег, упоминание, ссылка на задачу и оглавление](images/kit-links-ru.png)

## Подключение

**`MainWindow.xaml`** (`xmlns:md="https://github.com/porohkun/Beresta.Markdown.Wpf"` и
`xmlns:sys="clr-namespace:System;assembly=System.Runtime"` на корневом элементе; `local:NotesResolver` —
свой резолвер):

```xml
<md:MarkdownViewer Markdown="{Binding Text}" md:MarkdownLink.Navigate="OnMarkdownLink">
    <md:MarkdownViewer.Extensions>
        <md:WikiLinks Resolver="{x:Static local:NotesResolver.Instance}" />
        <md:WikiEmbeds />
        <md:Tags />
        <md:Mentions Resolver="{x:Static local:NotesResolver.Instance}" />
        <md:IssueLinks>
            <md:IssueLinks.Templates>
                <sys:String x:Key="#">https://github.com/org/repo/issues/{0}</sys:String>
            </md:IssueLinks.Templates>
        </md:IssueLinks>
        <md:TableOfContents />
    </md:MarkdownViewer.Extensions>
</md:MarkdownViewer>
```

**`NotesResolver.cs`**:

```csharp
using Beresta.Markdown.Wpf.Kit;

public sealed class NotesResolver : IMdLinkResolver
{
    public static NotesResolver Instance { get; } = new();

    public bool PageExists(string page) => page is "Home" or "Roadmap";

    public string? DisplayName(string user) => user == "anna" ? "Anna Smith" : null;
}
```

У обоих членов есть поведение по умолчанию — все страницы есть, имя остаётся как написано, — поэтому
реализуют только нужное.

Расширения спрашивают резолвер, пока разбирают текст. Поменялись его ответы — появилась страница, у
участника появилось имя, — вызови у вьюера `Refresh()`: он соберёт тот же текст заново, а выделение и
состояния виджетов сохранит. Резолвер, которого можно звать из фонового потока, помечают
`IMdBackgroundSafe` (`using Beresta.Markdown.Wpf.Extensions;`): тогда длинный текст разбирается в
фоне — см. [Живой предпросмотр](Live-Preview-ru#длинный-текст-в-фоне).

**`MainWindow.xaml.cs`**, в классе окна:

```csharp
private void OnMarkdownLink(object sender, MarkdownLinkEventArgs e)
{
    if (e.Href.StartsWith("wiki:") || e.Href.StartsWith("tag:") || e.Href.StartsWith("mention:"))
    {
        MessageBox.Show(e.Href);
        e.Handled = true;
    }
}
```

## Вики-ссылки

`WikiLinks`: `[[Страница]]`, `[[Страница#Раздел]]`, `[[Страница|подпись]]`. Ссылка — оформленный
текст: выделяется по буквам и находится поиском. Страница, которой резолвер не знает, рисуется своим
видом; `[[#Раздел]]` ведёт к заголовку этого документа.

**Любой `.md`-файл**:

```markdown
See [[Roadmap]], [[Roadmap#Stage 2|the next stage]] and [[#Links]].
```

## Встраивание картинок

`WikiEmbeds`: `![[файл.png]]` — картинка через [загрузчик картинок](Images-ru#откуда-берутся-картинки)
вьюера; `![[файл.png|200]]` и `![[файл.png|200x100]]` задают её размер в пикселях, любая другая подпись —
её alt. Встроенный файл, который не картинка, становится вики-ссылкой на него.

## Теги

`Tags`: `#тег` и `#тег/вложенный` — чипы с целью `tag:тег`. Не тег: одни цифры — это задача, —
`#` сразу после буквы или цифры, как в `C#`, и `#` внутри ссылки или кода.

## Упоминания

`Mentions`: `@имя` — чип с целью `mention:имя` и именем от резолвера. Не упоминание: `@` сразу после
буквы или цифры, как в адресе почты, и `@` внутри ссылки. Чип — шаблон темы `Md.Mention.Template`:
фон `Md.Mention.Background`, текст цветом ссылки; с прозрачным фоном он выглядит ссылкой. Тот же фон
у тегов.

## Ссылки на задачи

`IssueLinks` превращает `#123`, `org/repo#45` и `PROJ-45` в ссылки по шаблонам приложения. Шаблон —
префикс ровно как он написан перед номером — `#`, `org/repo#`, `PROJ-` — и адрес с `{0}` на месте
номера. По умолчанию шаблонов нет, и ничто не становится ссылкой, пока шаблон не добавлен.

**`MainWindow.xaml.cs`**, в конструкторе (`using Beresta.Markdown.Wpf.Kit;`):

```csharp
var issues = new IssueLinks();
issues.Templates["#"] = "https://github.com/org/repo/issues/{0}";
issues.Templates["PROJ-"] = "https://jira.example.com/browse/PROJ-{0}";
Viewer.Extensions.Add(issues);
```

## Оглавление

`TableOfContents`: абзац ровно из `[TOC]`, `[[_TOC_]]` или `[[toc]]` становится списком заголовков
документа. Пункт ведёт к своему заголовку ссылкой `#id`, а список следует за текстом, когда тот
меняется.

## В исходнике редактора

В [редакторе](Editor-ru) скобки вики-ссылки и встраивания, `|`, `#` и страница при подписи — знаки
разметки; подпись или страница выглядят ссылкой, несуществующая страница — цветом
`Md.WikiLink.Missing.Style`. Тег — ссылка с фоном своего стиля `Md.Tag.Style`, упоминание — ссылка с
фоном `Md.Mention.Background`.

## Вид

| Ключ | Что это |
|---|---|
| `Md.WikiLink.Style`, `Md.WikiLink.Missing.Style` | стили `Span` вики-ссылки и ссылки на страницу, которой нет; вторая — цветом опасности `Md.Callout.Danger.Brush` |
| `Md.Tag.Style` | стиль `Span` тега; фон — `Md.Mention.Background`, текст — цветом ссылки |
| `Md.Mention.Template` | шаблон чипа упоминания; `Md.Mention.Background`, `.Padding`, `.CornerRadius`; текст — цветом ссылки `Md.Paragraph.LinkForeground` |
| `Md.Toc.Template` | шаблон оглавления; `Md.Toc.Margin`, `Md.Toc.Level1.Margin` … `Md.Toc.Level6.Margin` |

«Копировать как Markdown» пишет вики-ссылки, встраивания, теги и задачи обратно их синтаксисом,
упоминание — как `@имя`.
