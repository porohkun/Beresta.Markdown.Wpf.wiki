**English** | [Русский](Supported-Markdown-ru)

Everything the viewer draws, one row per Markdown element: every way to write it, what turns it on and
which [sets](Kit-Sets) include it. An element is drawn the same way however it is written. How the
viewer draws a document in general is in [How It Renders](How-It-Renders).

What turns an element on:

- **always** — the viewer draws it with any Markdig pipeline;
- **`UseXxx()`** — an extension of Markdig in the default pipeline: on by default, and a
  [pipeline of your own](#turning-elements-on-and-off) without it turns the element off;
- **`kit:Xxx`** — a ready-made extension of the viewer: off by default, connected in one line or as a
  part of a set.

## Text

| Element | Written as | Turned on by | In sets |
|---|---|---|---|
| Bold, italic | `**bold**`, `__bold__`, `*italic*`, `_italic_`<br>`<b>`, `<strong>`, `<i>`, `<em>` | always | |
| Strikethrough | `~~text~~`<br>`<s>`, `<del>`, `<strike>` | `UseEmphasisExtras()`<br>always | |
| Subscript, superscript | `H~2~O`, `x^2^`<br>`<sub>`, `<sup>` | `UseEmphasisExtras()`<br>always | |
| Marked text | `==text==`<br>`<mark>` | `UseEmphasisExtras()`<br>always | |
| Inserted text | `++text++`<br>`<ins>`, `<u>` | `UseEmphasisExtras()`<br>always | |
| Title of a work | `""title""`<br>`<cite>` | `UseCitations()`<br>always | |
| Inline code | `` `code` ``<br>`<code>` | always | |
| Key | `<kbd>Ctrl</kbd>` | always | |
| Abbreviation — a tooltip with the expansion on every use | `*[HTML]: HyperText Markup Language` | `UseAbbreviations()` | |
| Line break | two spaces or `\` at the end of a line<br>`<br>` | always | |
| Character reference | `&copy;`, `&laquo;` | always | |
| Typographic replacements | `"quotes"`, `--`, `---`, `...`, `<<`, `>>` | `UseSmartyPants()`, off by default — see [below](#turning-elements-on-and-off) | |
| [Emoji](Kit-Media#emoji-shortcodes) | `:smile:` — GitHub names; `:)` stays text | `kit:EmojiShortcodes` | [GitHub](Kit-Set-GitHub), [GitLab](Kit-Set-GitLab), [Chat](Kit-Set-Chat) |
| [Chip](Kit-Text#chips) | `::text::`, `::text::{.success}` | `kit:Chips` | |
| [Color code](Kit-Text#color-codes) — a circle of the color next to the code | `` `#0969DA` ``, `` `rgb(9, 105, 218)` ``, `` `hsl(212, 92%, 45%)` `` | `kit:ColorChips` | [GitHub](Kit-Set-GitHub), [GitLab](Kit-Set-GitLab) |
| [Review marks](Kit-Text#criticmarkup) | `{++added++}`, `{--removed--}`, `{~~old~>new~~}`, `{==marked==}`, `{>>comment<<}` | `kit:CriticMarkup` | |
| [Spoiler](Kit-Text#spoilers) | `\|\|text\|\|` | `kit:Spoilers` | [Chat](Kit-Set-Chat) |
| Formula — shown as its source text | `$x^2$`<br>`$$` … `$$` — as a code block | `UseMathematics()` | |

## Links and media

| Element | Written as | Turned on by | In sets |
|---|---|---|---|
| [Link](Links-and-Anchors) | `[text](address "title")`, `[text][id]` with `[id]: address`<br>`<https://example.com>`, `<user@example.com>`<br>`www.example.com`, `https://example.com` in text<br>`[Heading text]` — to the heading with this text<br>`<a href="…" title="…">` | always<br>always<br>`UseAutoLinks()`<br>`UseAutoIdentifiers()`<br>always | |
| [Heading anchor](Links-and-Anchors#anchors) | automatic, like on GitHub<br>Markdig's own identifier<br>`## Title {#id}` | always<br>`UseAutoIdentifiers()`<br>`UseGenericAttributes()` | |
| [Image](Images) | `![alt](address "title")`<br>size `{width=120 height=40}`<br>`<img>`, `<a href><img></a>`, `<picture>` | always<br>`UseGenericAttributes()`<br>always | |
| [Embedded image](Kit-Links#embedded-images) | `![[picture.png]]`, `![[picture.png\|200]]` | `kit:WikiEmbeds` | [Obsidian](Kit-Set-Obsidian) |
| [Wiki link](Kit-Links#wiki-links) | `[[Page]]`, `[[Page#Section]]`, `[[Page\|label]]`, `[[#Heading]]` | `kit:WikiLinks` | [Obsidian](Kit-Set-Obsidian) |
| [Tag](Kit-Links#tags) | `#tag`, `#nested/tag` | `kit:Tags` | [Obsidian](Kit-Set-Obsidian) |
| [Mention](Kit-Links#mentions) | `@name` | `kit:Mentions` | [GitHub](Kit-Set-GitHub), [Chat](Kit-Set-Chat) |
| [Issue link](Kit-Links#issue-links) | `#123`, `org/repo#45`, `PROJ-45` — by your templates | `kit:IssueLinks` | [GitHub](Kit-Set-GitHub), [GitLab](Kit-Set-GitLab) |
| [Video card](Kit-Media#video-cards) — a preview, a title, a play icon | `[![alt](preview)](video address)`, `![alt](video address)` — YouTube, Vimeo, RuTube<br>`{{< youtube id >}}`, `{%youtube id %}`, `{{< vimeo id >}}` | `kit:VideoCards`<br>`kit:Shortcodes` | <br>[HackMD](Kit-Set-HackMD) |
| [Link card](Kit-Media#shortcodes) | `{{< gist user id >}}`, `{% pdf address %}` | `kit:Shortcodes` | [HackMD](Kit-Set-HackMD) |
| [Your own shortcode](Kit-Media#shortcodes) | `{{< name arguments >}}`, `{% name arguments %}` | `kit:Shortcodes` and your handler | [HackMD](Kit-Set-HackMD) |

Without `kit:VideoCards` a link to a video is an ordinary image: the address of a video is not a
picture, so its alt text is shown.

## Blocks

| Element | Written as | Turned on by | In sets |
|---|---|---|---|
| Heading | `# Title` … `###### Title`<br>`Title` underlined with `===` or `---`<br>`<h1>` … `<h6>` | always | |
| Paragraph | text; a line break in the source is a line break on the screen | always | |
| Quote | `> text` | always | |
| [Callout](Kit-Callouts) — a bar, an icon, a title in the color of its kind | `> [!NOTE]`, `> [!TIP]`, `> [!IMPORTANT]`, `> [!WARNING]`, `> [!CAUTION]` and any other kind<br>`> [!tip] Title`, folded `> [!faq]-`, unfolded `> [!todo]+`<br>`!!! note "Title"`, folded `??? note`, unfolded `???+ note`<br>`:::tip Title`, `:::danger[Title]` | `UseAlertBlocks()`<br>`kit:ObsidianCallouts`<br>`kit:MkDocsAdmonitions`<br>`kit:CalloutContainers` | <br>[Obsidian](Kit-Set-Obsidian)<br>[MkDocs](Kit-Set-MkDocs)<br>[Docusaurus](Kit-Set-Docusaurus), [HackMD](Kit-Set-HackMD) |
| [Collapsible block](Kit-Callouts#containers-kind) | `<details><summary>Title</summary>` … `</details>`, `<details open>`<br>`:::details Title`, `:::spoiler Title` | always<br>`kit:CalloutContainers` | <br>[Docusaurus](Kit-Set-Docusaurus), [HackMD](Kit-Set-HackMD) |
| [Code block](Code-Blocks) | ```` ```lang ```` … ```` ``` ````, `~~~`<br>indented by four spaces | always | |
| Diagram code — shown as a code block; drawing it is up to [your extension](Extensions#a-code-block-of-one-language) | ```` ```mermaid ```` | `UseDiagrams()` | |
| Horizontal rule | `---`, `***`, `___` | always | |
| [Table of contents](Kit-Links#table-of-contents) | `[TOC]`, `[[_TOC_]]`, `[[toc]]` as a paragraph<br>`{{< toc >}}` | `kit:TableOfContents`<br>`kit:Shortcodes` | [GitLab](Kit-Set-GitLab), [HackMD](Kit-Set-HackMD)<br>[HackMD](Kit-Set-HackMD) |
| Container — shown as its content; [an extension](Extensions#a-block-widget) can draw it its own way | `:::name` … `:::` | `UseCustomContainers()` | |
| Aligned blocks | `<p align="center">`, `<div align="right">`, `<center>` | always | |
| Figure — the content centered, a caption under it | `^^^` … `^^^ Caption` | `UseFigures()` | |
| Footer — small text | `^^ text` | `UseFooters()` | |

## Lists and tables

| Element | Written as | Turned on by | In sets |
|---|---|---|---|
| List | `- item`, `* item`, `1. item`, `7) item` | always | |
| Lettered and roman list | `a. item`, `A. item`, `i. item`, `I. item` | `UseListExtras()` | |
| [Task](Task-Lists) | `- [ ] task`, `- [x] task` | `UseTaskLists()` | |
| [Task status](Kit-Text#task-statuses) | `- [/]`, `- [-]`, `- [>]`, `- [?]`, `- [!]` | `kit:TaskStatuses` | [Obsidian](Kit-Set-Obsidian) |
| Definition list | a term on its own line, `:   definition` on the next one | `UseDefinitionLists()` | |
| Table | `\| a \| b \|` with `\|---\|---\|`; alignment `:---`, `:---:`, `---:` | `UsePipeTables()` | |
| Grid table — a cell can hold several paragraphs, a list or code and span several columns | drawn with `+---+` and `\|`; the header is the rows above `+===+` | `UseGridTables()` | |
| [Table from CSV](Kit-Media#tables-from-csv) | ```` ```csv ````, ```` ```tsv ```` | `kit:CsvTables` | |

## Notes and service blocks

| Element | Written as | Turned on by | In sets |
|---|---|---|---|
| [Footnote](How-It-Renders#footnotes-stay-where-they-are-written) | `[^1]` and `[^1]: text` | `UseFootnotes()` | |
| [Footnote in a tooltip](Kit-Text#footnotes-as-tooltips) | the same | `kit:FootnoteTips` | |
| [Front matter](How-It-Renders#front-matter-is-not-drawn) — not drawn, the text is in `FrontMatter` | `---` … `---` at the start of the document | `UseYamlFrontMatter()` | |
| [Properties card](Kit-Media#properties-card) — front matter as a «key — value» table | the same | `kit:PropertiesCard` | [GitHub](Kit-Set-GitHub), [Obsidian](Kit-Set-Obsidian) |
| Comment — not drawn | `<!-- comment -->`<br>`%%comment%%`, a block between `%%` lines | always<br>`kit:Comments` | <br>[Obsidian](Kit-Set-Obsidian) |

## HTML

The viewer draws HTML by meaning when it knows every tag of an HTML block; an unknown tag is shown as
text — see [How It Renders](How-It-Renders#html-from-readmes).

| Where | Tags |
|---|---|
| blocks | `<details>`, `<summary>`, `<p align>`, `<div align>`, `<center>`, `<h1>` … `<h6>` |
| inside a line | `<a href title>`, `<img src alt width height title>`, `<picture>` with `<source>`, `<br>`, `<b>`, `<strong>`, `<i>`, `<em>`, `<s>`, `<del>`, `<strike>`, `<code>`, `<kbd>`, `<sub>`, `<sup>`, `<mark>`, `<ins>`, `<u>`, `<cite>` |

## Turning elements on and off

**Markdig elements.** The viewer parses with the default pipeline `UseAdvancedExtensions()` +
`UseYamlFrontMatter()`. `MarkdownPipeline` replaces it with yours: an element whose `UseXxx()` is not in
your pipeline is not parsed and is shown as plain text. Keep `UseYamlFrontMatter()`: without it front
matter is read as Markdown — a rule and a heading.

**`MainWindow.xaml.cs`**, in the constructor after `InitializeComponent()` (`using Markdig;`):

```csharp
Viewer.MarkdownPipeline = new MarkdownPipelineBuilder()
    .UsePipeTables()
    .UseTaskLists()
    .UseYamlFrontMatter()
    .Build();
```

Typographic replacements are off by default, because in technical texts they turn `--force` into
«–force». They are switched on in your own pipeline, and the table of replacements comes from there —
its values are HTML entities.

**`MainWindow.xaml.cs`**, in the constructor after `InitializeComponent()`
(`using Markdig; using Markdig.Extensions.SmartyPants;`):

```csharp
var typography = new SmartyPantOptions();
typography.Mapping[SmartyPantType.LeftDoubleQuote] = "&laquo;";
typography.Mapping[SmartyPantType.RightDoubleQuote] = "&raquo;";

Viewer.MarkdownPipeline = new MarkdownPipelineBuilder()
    .UseAdvancedExtensions()
    .UseYamlFrontMatter()
    .UseSmartyPants(typography)
    .Build();
```

With this table `"Quote"` is shown as «Quote».

**Builder settings next to extensions.** A viewer with extensions builds its own pipeline: from a
ready `MarkdownPipeline` it takes only the Markdig extensions, and settings of the builder —
`DisableHtml()`, `UsePreciseSourceLocation()` and the like — are lost. `PipelineSetup` sets up a fresh
builder instead: the extensions of the viewer add their parts on top of it, and `MarkdownPipeline` is
not used.

**`MainWindow.xaml.cs`**, in the constructor after `InitializeComponent()` (`using Markdig;`):

```csharp
Viewer.PipelineSetup = builder => builder
    .UseAdvancedExtensions()
    .UseYamlFrontMatter()
    .DisableHtml();
```

With it `<b>bold</b>` stays text even next to extensions.

**Ready-made extensions** are connected one by one, on top of any pipeline.

**`MainWindow.xaml`** (`xmlns:kit="clr-namespace:Beresta.Markdown.Wpf.Kit;assembly=Beresta.Markdown.Wpf"` on
the root element):

```xml
<mdv:MarkdownViewer Markdown="{Binding Text}">
    <mdv:MarkdownViewer.Extensions>
        <kit:Mentions />
        <kit:Spoilers />
        <kit:EmojiShortcodes />
    </mdv:MarkdownViewer.Extensions>
</mdv:MarkdownViewer>
```

**A set** connects the extensions of one program at once, and `Without` leaves some of them out — see
[Sets](Kit-Sets).

```xml
<kit:ObsidianSet Without="Comments, TaskStatuses" />
```
