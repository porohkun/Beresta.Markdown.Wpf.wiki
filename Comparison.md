**English** | [Русский](Comparison-ru)

How the viewer compares with other ways to show Markdown in a WPF application. The facts come from the
public documentation, package pages and source code of each project and of WPF, checked on 17 October
2026; the links are [below](#sources). «Not stated» means the documentation says nothing about it, not
that the feature is missing. If something here is wrong or out of date, please open an issue.

The ways to show Markdown in WPF:

- **WPF elements:** a text block for a paragraph, a grid for a table — this viewer, MarkdownViewer.Wpf,
  MarkdownWPF.
- **One `FlowDocument`** in a `FlowDocumentScrollViewer` — MdXaml, Markdig.Wpf, WpfMarkdown,
  DotNetElements.Wpf.Markdown.
- **Lines drawn by the control itself** with `TextFormatter`, without an element per Markdown element —
  WpfMarkdownViewer.
- **A commercial control** — Syncfusion SfMarkdownViewer.
- **A browser** — Markdig turns the text into HTML, WebView2 shows it.

## Where this viewer is stronger

- **Only the visible blocks get WPF elements.** A `FlowDocumentScrollViewer` lays out the whole document
  as one endless page and draws only the visible part; MarkdownWPF creates elements for all blocks and,
  in its own scrolling, lays out only the visible ones; the viewer does not create or lay out the blocks
  out of view at all. That is what keeps a long document or a list of messages fast.
- **It lives in your scrolling.** The viewer has no scroll bars of its own: it stands on a page next to
  other content or in a virtualized list and still creates only the visible blocks.
  A `FlowDocumentScrollViewer` is a scrolling control itself; MarkdownWPF can turn its own scrolling
  off, but then lays out all blocks.
- **A new text is applied as edits.** MdXaml, Markdig.Wpf, MarkdownWPF, WpfMarkdown and
  DotNetElements.Wpf.Markdown build the document from the whole text on every change; the viewer keeps
  the unchanged blocks, the selection and the scroll position — fit for a live preview and streamed
  answers.
- **Copying gives Markdown.** The clipboard gets plain text, Markdown and HTML at once; from a
  `FlowDocument` WPF copies plain text, RTF and XAML, WpfMarkdown copies only plain text, and MarkdownWPF
  and DotNetElements.Wpf.Markdown do not select text at all.
- **It knows the source.** Source line numbers, scrolling to a line, an editor kept in step; two panes
  of a diff scrolled together or aligned, with empty places opposite the changes.
- **It marks the text.** Layers of marks — fills, lines, frames, rows across the width, bars and icons in
  the margin — that can follow a new text, and a search that marks the matches and steps through them
  while the search field stays yours.
- **It tells where the text is on the screen.** The rectangles of any piece of text and the position of
  any source line, in the coordinates of the viewer or of any element of yours, and an event when the
  layout changes: draw your own buttons next to the text, or bands between two panes that join the
  changed parts, as diff tools do.
- **Syntax of other programs is ready.** GitHub, GitLab, Obsidian, MkDocs, Docusaurus, HackMD and chats
  are connected as [sets](Kit-Sets) in one line, and your own syntax is an [extension](Extensions).

## Where others are stronger

- **MdXaml and Markdig.Wpf** run on .NET Framework, their `FlowDocument` is a document WPF can print,
  and `FlowDocumentScrollViewer` has a find dialog of its own. MdXaml highlights code with AvalonEdit and
  spans table cells.
- **WpfMarkdown** runs on .NET Framework too, its `FlowDocument` is a document WPF can print, and its
  `FlowDocumentScrollViewer` has a find dialog of its own; besides, it highlights code, draws formulas
  with WpfMath and saves a code block to a file.
- **DotNetElements.Wpf.Markdown** runs on .NET 9 and highlights code.
- **MarkdownWPF** runs on .NET Framework 4.7.2 and .NET 8.
- **WpfMarkdownViewer** draws formulas, Mermaid diagrams and SVG and highlights code through plugins,
  and has a ready chat shell.
- **Syncfusion SfMarkdownViewer** comes with commercial support and a large suite of controls, and loads
  Markdown from a file or an address by itself.
- **A browser** shows any HTML and CSS and draws formulas and diagrams with JavaScript libraries. The
  price is the WebView2 Runtime with its own processes; WPF elements cannot be drawn over the ordinary
  WebView2 control, only over `WebView2CompositionControl`.
- **This viewer** needs .NET 10 and has no code highlighting, formulas, diagrams or printing out of the
  box: they are left to [extensions](Extensions).

## The project

| | This viewer | MdXaml | Markdig.Wpf | Syncfusion SfMarkdownViewer | WpfMarkdownViewer | MarkdownViewer.Wpf | MarkdownWPF | WpfMarkdown | DotNetElements.Wpf.Markdown | WebView2 + Markdig |
|---|---|---|---|---|---|---|---|---|---|---|
| How it draws | WPF elements | a `FlowDocument` | a `FlowDocument` | not stated | draws the lines itself with `TextFormatter` | WPF elements | WPF elements in a `VirtualizingStackPanel` | a `FlowDocument` | a `FlowDocument` | HTML in the Edge engine |
| Parser | Markdig | its own, from Markdown.Xaml | Markdig | the `Syncfusion.Markdown` package | Markdig | Markdig | Markdig | Markdig | Markdig | Markdig |
| License | MIT | MIT | MIT | commercial; free community license for small companies | MIT | MIT | MIT | MIT | MIT | needs the WebView2 Runtime |
| .NET | .NET 10 | .NET Framework 4.5+, .NET Core 3.0+, .NET 6 | .NET Framework 4.5.2+, .NET Core 3.1, .NET 5 | .NET Framework 4.6.2+, .NET 8 | .NET 10 | .NET 10 | .NET Framework 4.7.2+, .NET 8 | .NET Framework 4.6.2+, .NET 6, .NET 8, .NET 10 | .NET 9 | — |
| State in October 2026 | 0.6.0 | 1.27.0 of February 2024, 2.0 in preview | archived in March 2024 | 35.1.40, new in 2026 | 0.1.0-preview.1 | 2.0.4368 | 1.1.4 of June 2026 | 1.0.0 of July 2026 | 0.4.0 of December 2024 | — |

## Working with the document

| | This viewer | MdXaml | Markdig.Wpf | Syncfusion SfMarkdownViewer | WpfMarkdownViewer | MarkdownViewer.Wpf | MarkdownWPF | WpfMarkdown | DotNetElements.Wpf.Markdown | WebView2 + Markdig |
|---|---|---|---|---|---|---|---|---|---|---|
| Blocks out of view | not created | laid out, not drawn | laid out, not drawn | not stated | not created, also across messages | not stated | created; not laid out in its own scrolling, laid out in yours | laid out, not drawn | laid out, not drawn | laid out by the browser |
| Scrolling | yours: on a page, in a list | its own | its own | not stated | not stated | not stated | its own, or yours with `IsScrollViewerEnabled` off | its own | its own | the browser's own |
| Selection across blocks | yes | yes | yes | not stated | yes, also across messages | not stated | no: the text is in `TextBlock`s | yes | no: its `FlowDocumentScrollViewer` is not focusable | yes |
| Copying | plain text, Markdown, HTML | plain text, RTF, XAML | plain text, RTF, XAML | not stated | Markdown as text | not stated | no | plain text | no | plain text, HTML |
| A new text | applied as edits; chunks of a stream come from any thread and reach the viewer in batches — [Live Preview](Live-Preview#a-streamed-answer) | the whole text again | the whole text again | not stated | streamed into the last block | not stated | the whole text again | the whole text again | the whole text again | up to your scripts |
| Search | a search that marks the matches and steps through them, layers of marks over the text — [Marks and Search](Search-Highlighting) | the find dialog of WPF | the find dialog of WPF | not stated | not stated | not stated | not stated | the find dialog of WPF | not stated | up to your scripts |
| Source lines: numbers, scrolling to a line, two panes | yes; two panes scroll together or stand aligned with empty places — [Source Lines and Two Panes](Source-Lines-and-Two-Panes#two-panes) | not stated | not stated | not stated | not stated | not stated | not stated | not stated | not stated | up to your scripts |
| Where the text is on the screen | rectangles of a piece of text, the position of a source line, in the coordinates of the viewer or of your element — [Coordinates](Coordinates) | positions of characters with `TextPointer.GetCharacterRect` of WPF | positions of characters with `TextPointer.GetCharacterRect` of WPF | not stated | not stated | not stated | not stated | positions of characters with `TextPointer.GetCharacterRect` of WPF | not stated | up to your scripts |
| Tasks users tick | no: a task is a picture of its state | not stated | not stated | not stated | not stated | not stated | no: the check box is disabled | no | no: the check box ignores clicks | up to your scripts |
| Editing | no, the viewer only shows the document — see [Editing](#editing) | not stated | not stated | not stated | not stated | not stated; its sample puts an editor next to the preview | not stated; its sample puts an editor next to the preview | no, read-only by design | not stated; its sample puts an editor next to the preview | with a JavaScript editor |
| Copy button of a code block | yes | not stated | not stated | not stated | yes | yes | no | yes, and a save-to-file button | no | up to your scripts |
| The application takes link clicks | an event, a command, its own opener | a command | not stated | an event that can cancel | not stated | its own navigator | no: it opens web and mail links itself | no: it opens links itself | an event | navigation events of WebView2 |
| Look | resource keys, styles, block templates | WPF styles | not stated | style settings | a style record, light and dark | resource dictionaries | WPF styles by resource key | light and dark themes, styles by resource key | a theme object of brushes, sizes and margins | CSS |
| Your own syntax | extensions: parser, model, template | plugins | not stated | not stated | plugins for code, formulas, SVG, Mermaid | own renderers | Markdig extensions with renderers of their own | no | no, planned | Markdig extensions and HTML |

## Markdown

| | This viewer | MdXaml | Markdig.Wpf | Syncfusion SfMarkdownViewer | WpfMarkdownViewer | MarkdownViewer.Wpf | MarkdownWPF | WpfMarkdown | DotNetElements.Wpf.Markdown | WebView2 + Markdig |
|---|---|---|---|---|---|---|---|---|---|---|
| Tables | yes, also grid tables and CSV | yes, with cell spans | pipe and grid, partly | yes | yes | yes | yes | yes, cells span columns | pipe tables only | yes |
| Task lists | yes | not stated | yes | not stated | yes | yes | yes | no | yes | yes |
| Footnotes | yes | not stated | not stated | not stated | no, planned | not stated | no | yes | no, planned | yes |
| Definition lists | yes | not stated | not stated | not stated | not stated | not stated | no | no | no | yes |
| Callouts `> [!NOTE]` | yes | not stated | not stated | not stated | not stated | not stated | no | no | yes | yes, with your CSS |
| HTML | the tags of READMEs: `<details>`, `<p align>`, `<img>` and more | a separate package | not stated | not stated | a few inline tags | some | a separate package: tables, lists, images, links, inline tags | a safe subset | no, not planned | all |
| Code highlighting | no | yes | not stated | not stated | yes, a plugin | not stated | no | yes | yes | with a script |
| Formulas | shown as source | not stated | not stated | not stated | yes, a plugin | not stated | no | yes, WpfMath | no | with a script |
| Mermaid diagrams | shown as code | not stated | not stated | not stated | yes, a plugin | not stated | shown as code | shown as code | no | with a script |
| Syntax of other programs: wiki links, Obsidian callouts, shortcodes | [ready-made extensions](Kit-Sets) | not stated | not stated | not stated | not stated | not stated | not stated | `:::` containers | emoji shortcodes | your Markdig extensions |

## Editing

The components above show Markdown and have no editing mode of their own. Markdown editors for WPF exist,
and they edit the source; a component that edits Markdown right where it is drawn was not found.
Editing Markdown comes in four forms:

| Form | What it is | Where it is |
|---|---|---|
| A preview next to a source editor | the source in a text editor, the drawn document next to it | components: AvalonEdit, which has Markdown highlighting, and Rhizine.AvalonEdit.MarkdownEditor built on it — with any viewer here next to them; RichMarkdownPad — an editor with a WebView2 preview. An application on WPF: Markdown Monster, with its editor and preview in WebView2. This viewer applies every change as edits, so the preview does not jump — see [Live Preview](Live-Preview) |
| Point edits | a control inside the document changes its own piece of the source | not in this viewer: [tasks](Task-Lists) and [review changes](Kit-Text#criticmarkup) are only shown |
| Editing the rendered document | text is edited the way it looks, as in a word processor | WPF edits a `FlowDocument` in a `RichTextBox`, but MdXaml, Markdig.Wpf, WpfMarkdown and DotNetElements.Wpf.Markdown do not say they turn an edited document back into Markdown |
| Editing block by block | the block under the cursor shows its Markdown, the rest stays rendered | applications: the live preview of Obsidian, Typora. A WPF component that does it was not found |

## Sources

- MdXaml: [repository](https://github.com/whistyun/MdXaml), [package](https://www.nuget.org/packages/MdXaml),
  [its own syntax](https://github.com/whistyun/MdXaml/blob/master/docs/original_enhance.md),
  [`MarkdownScrollViewer`](https://github.com/whistyun/MdXaml/blob/master/MdXaml/MarkdownScrollViewer.cs).
- Markdig.Wpf: [repository](https://github.com/Kryptos-FR/markdig.wpf),
  [package](https://www.nuget.org/packages/Markdig.Wpf),
  [`MarkdownViewer`](https://github.com/Kryptos-FR/markdig.wpf/blob/master/src/Markdig.Wpf/MarkdownViewer.cs).
- Syncfusion SfMarkdownViewer: [documentation](https://help.syncfusion.com/wpf/markdownviewer/overview),
  [API](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Markdown.SfMarkdownViewer.html),
  [package](https://www.nuget.org/packages/Syncfusion.SfMarkdownViewer.Wpf),
  [community license](https://www.syncfusion.com/products/communitylicense).
- WpfMarkdownViewer: [repository](https://github.com/QuickerOrg/WpfMarkdownViewer),
  [package](https://www.nuget.org/packages/WpfMarkdownViewer).
- MarkdownViewer.Wpf: [repository](https://github.com/KyleC69/MarkdownViewer.Wpf),
  [package](https://www.nuget.org/packages/MarkdownViewer.Wpf).
- MarkdownWPF: [repository](https://github.com/IgorShaposhnikov/MarkdownWPF),
  [package](https://www.nuget.org/packages/MarkdownWPF),
  [HTML package](https://www.nuget.org/packages/MarkdownWPF.Html),
  [`MarkdownViewer`](https://github.com/IgorShaposhnikov/MarkdownWPF/blob/master/src/MarkdownWPF/MarkdownViewer.cs),
  [renderers](https://github.com/IgorShaposhnikov/MarkdownWPF/blob/master/src/MarkdownWPF/WpfVirtualizingRenderer.cs),
  [task check box](https://github.com/IgorShaposhnikov/MarkdownWPF/blob/master/src/MarkdownWPF/Renderers/TaskListRenderer.cs),
  [links](https://github.com/IgorShaposhnikov/MarkdownWPF/blob/master/src/MarkdownWPF/Renderers/LinkInlineRenderer.cs).
- WpfMarkdown: [repository](https://github.com/iamlovedit/WpfMarkdown),
  [package](https://www.nuget.org/packages/WpfMarkdown),
  [`MarkdownViewer`](https://github.com/iamlovedit/WpfMarkdown/blob/master/WpfMarkdown.Controls/MarkdownViewer.cs),
  [renderer](https://github.com/iamlovedit/WpfMarkdown/blob/master/WpfMarkdown.Controls/Rendering/MarkdownFlowDocumentRenderer.cs),
  [demo](https://github.com/iamlovedit/WpfMarkdown/blob/master/WpfMarkdown.Demo/MainWindow.xaml.cs).
- DotNetElements.Wpf.Markdown: [repository](https://github.com/Felix-CodingClimber/DotNetElements.Wpf.Markdown),
  [package](https://www.nuget.org/packages/DotNetElements.Wpf.Markdown),
  [`MarkdownTextBlock`](https://github.com/Felix-CodingClimber/DotNetElements.Wpf.Markdown/blob/main/DotNetElements.Wpf.Markdown/MarkdownTextBlock.cs),
  [its template](https://github.com/Felix-CodingClimber/DotNetElements.Wpf.Markdown/blob/main/DotNetElements.Wpf.Markdown/MarkdownTextBlock.xaml),
  [task check box](https://github.com/Felix-CodingClimber/DotNetElements.Wpf.Markdown/blob/main/DotNetElements.Wpf.Markdown/TextElements/Extensions/MdTaskListCheckBox.cs).
- Editors: [AvalonEdit](https://github.com/icsharpcode/AvalonEdit),
  [Rhizine.AvalonEdit.MarkdownEditor](https://www.nuget.org/packages/Rhizine.AvalonEdit.MarkdownEditor),
  [RichMarkdownPad](https://www.nuget.org/packages/RichMarkdownPad.Controller),
  [Markdown Monster](https://weblog.west-wind.com/posts/2021/Jul/22/Markdown-Monster-20-is-here).
- Obsidian: [live preview](https://obsidian.md/help/Live+preview+update); Typora: [site](https://typora.io/).
- WebView2: [WPF](https://learn.microsoft.com/microsoft-edge/webview2/platforms/wpf),
  [process model](https://learn.microsoft.com/microsoft-edge/webview2/concepts/process-model).
- WPF: [layout of a `FlowDocument` in scrolling](https://source.dot.net/PresentationFramework/MS/Internal/Documents/FlowDocumentFormatter.cs.html),
  [viewport of a `VirtualizingStackPanel` without its own scrolling](https://source.dot.net/PresentationFramework/System/Windows/Controls/VirtualizingStackPanel.cs.html),
  [formats of copying](https://source.dot.net/PresentationFramework/System/Windows/Documents/TextEditorCopyPaste.cs.html),
  [command bindings of an element before those of its class](https://source.dot.net/PresentationCore/System/Windows/Input/Command/CommandManager.cs.html),
  [mouse selection only in a focusable control](https://source.dot.net/PresentationFramework/System/Windows/Documents/TextEditorMouse.cs.html),
  [selection in `FlowDocumentScrollViewer`](https://learn.microsoft.com/dotnet/api/system.windows.controls.flowdocumentscrollviewer.isselectionenabled),
  [its find dialog](https://learn.microsoft.com/dotnet/api/system.windows.controls.flowdocumentscrollviewer.find),
  [`TextPointer.GetCharacterRect`](https://learn.microsoft.com/dotnet/api/system.windows.documents.textpointer.getcharacterrect),
  [`FlowDocument`](https://learn.microsoft.com/dotnet/api/system.windows.documents.flowdocument),
  [`RichTextBox`](https://learn.microsoft.com/dotnet/desktop/wpf/controls/richtextbox).
