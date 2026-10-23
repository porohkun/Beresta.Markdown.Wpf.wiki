**English** | [Русский](Settings-and-Hooks-ru)

Everything you can set on the viewer and every place to hook in, on one page. A row says what happens by
default and how to change it; the details and examples are on the linked pages. Properties marked
*inherited* can be set once on a window or a list of viewers.

## The document

| What | By default | How to change it |
|---|---|---|
| `Markdown` | empty | the text of the document; a new value is applied as edits — [Live Preview](Live-Preview) |
| `JoinSoftLineBreaks` — inherited | `False`: every source line starts a new line on the screen | `True` joins the lines of a paragraph with a space, as GitHub does — [How It Renders](How-It-Renders#the-document-keeps-the-shape-of-its-source) |
| `BackgroundParseThreshold` | `0`: every text is parsed on the interface thread | the length from which a text is parsed in the background — [Live Preview](Live-Preview#long-text-in-the-background) |
| `DocumentKey` | none | a new key — the text is another document: the selection and widget states do not move into it — [Live Preview](Live-Preview#another-document) |
| `MdMarkdownStream` | — | a text that comes in chunks: from any thread, to the viewer in batches — [Live Preview](Live-Preview#a-streamed-answer) |
| `MdMarkdownStream.Interval` | 100 ms | the shortest time between batches; zero — as soon as possible — [Live Preview](Live-Preview#a-streamed-answer) |
| `MarkdownPipeline` | `UseAdvancedExtensions()` + `UseYamlFrontMatter()` | your Markdig pipeline turns elements on and off — [Supported Markdown](Supported-Markdown#turning-elements-on-and-off) |
| `PipelineSetup` | none | setup of a fresh Markdig builder instead of `MarkdownPipeline`: its settings work next to extensions — [Supported Markdown](Supported-Markdown#turning-elements-on-and-off) |
| `Extensions` | empty | your extensions, ready-made ones and sets; asked before the shared ones — [Extensions](Extensions), [Sets](Kit-Sets) |
| `SharedExtensions` — inherited | none | one collection for many viewers: on a window, a panel or in a style — [Extensions](Extensions#shared-extensions-for-many-viewers) |
| `RenderFailed` — event | — | Markdig or an extension threw, and the viewer showed what it could: the exception and the extension — [Extensions](Extensions#when-an-extension-throws) |
| `BaseUri` | none: relative image addresses are not resolved | the address of the document — [Images](Images#where-images-come-from) |
| `FrontMatter` | read only | the text of front matter, unparsed — [How It Renders](How-It-Renders#front-matter-is-not-drawn) |
| `TextMap` | read only | the text of the document, its headings and anchors — [Selection](Selection#positions-the-text-map) |
| `Gaps` | none | empty places before source lines — [Source Lines and Two Panes](Source-Lines-and-Two-Panes#empty-places) |

## Editing the source

| What | By default | How to change it |
|---|---|---|
| `AreControlsEditable` — inherited | `False`: task boxes only show, whether a block is folded lives in the viewer | `True` — a click on a task box and folding write into the source — [Task Lists](Task-Lists#ticking-tasks), [Callouts](Kit-Callouts#folding-in-the-source) |
| `SourceEditRequested` — bubbling routed event | not handled: the viewer applies the edit to `Markdown` | handle it to apply the edit yourself — say, in an editor, with its undo — [Task Lists](Task-Lists#ticking-tasks) |
| `IsFrontMatterEditable` — inherited | `False`: the properties card only shows | `True` — while controls edit the source, values of the properties card are edited by their types, and properties are added and removed — [Media and Data](Kit-Media#editing-values) |
| `MarkdownEditor` from the second package | — | the source is edited right where it is drawn: modes, undo, the source from code — [Editor](Editor) |

## Links

| What | By default | How to change it |
|---|---|---|
| `MarkdownLink.Navigate` — bubbling routed event | not handled: an anchor scrolls, the rest goes to the link opener | handle it to take over a click: your own schemes, any link — [Application Links](Application-Links#the-navigate-event) |
| `MarkdownLink.Command` — attached property | none | a command instead of a handler; its parameter is the link — [Application Links](Application-Links#a-command-instead-of-a-handler) |
| `MarkdownLink.Opener` — attached property, inherited | `MdSystemLinkOpener`: web and mail addresses go to the system, the rest is not opened | your `IMdLinkOpener`; `{x:Null}` — no link leaves the application — [Application Links](Application-Links#your-own-link-opener) |
| `MarkdownLink.ActivateCommand`, `MarkdownLink.Activate(element, href)` | — | a control of your widget follows a link the same way a link in the text does — [Extensions](Extensions#links-from-a-widget) |

## Images

| What | By default | How to change it |
|---|---|---|
| `ImageLoader` | `MdImageLoader`: `http`, `https`, files, `pack://`, `data:` | your `IMdImageLoader`; `{x:Null}` — alt texts instead of images — [Images](Images#your-own-loader) |
| `ImagePolicy` — inherited | `MdImagePolicy.Default`: everything but files on other computers | `Offline`, `Untrusted` or your own: which schemes and hosts load — [Untrusted Text](Untrusted-Text) |
| `MdImageLoader.MaxDownloadBytes` | 20 MB | the largest image the default loader reads — [Images](Images#where-images-come-from) |
| `MdImageCache.Budget`, `.Clear()`, `.Invalidate(address)` | 128 MB, the long unused images leave first | the memory for loaded images; dropping images so that they load again — [Images](Images#the-cache) |

## Selection and copying

| What | By default | How to change it |
|---|---|---|
| `IsSelectionEnabled` | `True` | `False` — nothing is selected — [Selection](Selection#turning-selection-off) |
| `SelectionBrush` | the theme key `Md.Selection.Brush` | any semi-transparent brush — [Selection](Selection#turning-selection-off) |
| `MdSelection.IsInteractive` — attached property | a selection does not start on buttons, check boxes, text boxes, lists, scroll bars | `True` on your element that handles the mouse itself — [Selection](Selection#mouse-and-keyboard) |
| `SelectionChanged` — event | — | react to a new selection — [Selection](Selection#reading-the-selection) |
| `IsCopyEnabled` | `True`: the viewer handles Ctrl+C | `False` — Ctrl+C goes to your command binding — [Copying](Copying#giving-ctrlc-to-the-application) |
| `DataObject.Copying` — event raised before the clipboard | — | add your own format or cancel copying — [Copying](Copying#changing-what-is-copied) |
| `MarkdownViewer.CopyMarkdownCommand` | Ctrl+Shift+C and the context menu | your button — [Copying](Copying#copy-as-markdown) |
| `ContextMenu` | «Copy», «Copy as Markdown», «Select All»: the resource `Md.ContextMenu` | your menu; `{x:Null}` — no menu — [Copying](Copying#context-menu) |

## Marks and search

| What | By default | How to change it |
|---|---|---|
| `MarkLayers` | empty | layers of marks: a fill, a line, a frame, rows, bars and icons in the margin — [Marks and Search](Search-Highlighting#layers-of-marks) |
| `Decorations` | none | filled ranges, the lowest layer of marks — [Marks and Search](Search-Highlighting#decorations) |
| `MdSearch` | — | a search in a viewer: matches, the current one, next and previous — [Marks and Search](Search-Highlighting#search) |
| `MdFeedSearch.Query`, `.MatchCase`, `.WholeWord` — attached properties, inherited | none | a search in every viewer of a list — [Marks and Search](Search-Highlighting#search-in-a-feed) |
| `MdSourceSearch` | — | search and replace in the source of the editor — [Marks and Search](Search-Highlighting#search-and-replace-in-the-editor) |

## Code, line numbers

| What | By default | How to change it |
|---|---|---|
| `ShowCodeCopyButton` — inherited | `True` | `False` hides the copy button of code blocks — [Code Blocks](Code-Blocks#the-copy-button) |
| `ShowCodeLineNumbers` — inherited | `False` | `True` numbers the lines inside code blocks — [Code Blocks](Code-Blocks#line-numbers-inside-code) |
| `CodeHighlighter` — inherited | none; in the editor — `MdAvalonCodeHighlighter` | the highlighter of code blocks: AvalonEdit or your own — [Code Blocks](Code-Blocks#syntax-highlighting) |
| `ShowSourceLineNumbers` | `False` | `True` shows source line numbers in a margin — [Line Numbers](Line-Numbers) |

## Scrolling

| What | By default | How to change it |
|---|---|---|
| `ViewportChanged` — event | — | the layout of the visible part may have changed: scrolling outside and inside blocks, heights, a new text — a table of contents, your shapes over the text — [Links and Anchors](Links-and-Anchors#table-of-contents), [Coordinates](Coordinates#when-to-draw-again) |
| `NestedScroll.PassWheelToParent` — attached property | set on the tables and code blocks of the viewer | `True` on the `ScrollViewer` of your widget — [Scrolling and Virtualization](Scrolling-and-Virtualization#nested-scrolling) |
| `StickyScroll.Edge` — attached property | `None` | `Bottom` or `Top`: the scrolling sticks to the edge where new content comes — [Scrolling and Virtualization](Scrolling-and-Virtualization#sticking-to-the-edge) |
| `StickyScroll.CanUnstick` — attached property | `True`: comes unstuck when moved away from the edge | `False` — stays at the edge always — [Scrolling and Virtualization](Scrolling-and-Virtualization#sticking-to-the-edge) |
| `StickyScroll.IsStuck` — attached property, read-only | — | whether the scrolling is stuck now — [Scrolling and Virtualization](Scrolling-and-Virtualization#sticking-to-the-edge) |
| `MdScrollSync` | — | two viewers, or a viewer and an editor, scroll together — [Source Lines and Two Panes](Source-Lines-and-Two-Panes#scrolling-together), [Following an editor](Source-Lines-and-Two-Panes#following-an-editor) |
| `MdTextBoxLines` | — | the source lines of a `TextBox`: its side of scrolling together and the places of its line numbers — [Following an editor](Source-Lines-and-Two-Panes#following-an-editor) |
| `IMdScrollSide` | — | your own side of scrolling together — [Following an editor](Source-Lines-and-Two-Panes#following-an-editor) |
| `MdPaneAligner` | — | two viewers aligned with empty places — [Source Lines and Two Panes](Source-Lines-and-Two-Panes#panes-aligned) |

## Look

| What | By default | How to change it |
|---|---|---|
| theme keys `Md.<Block>.<Property>` | the theme of the viewer | override them in resources: colors, sizes, margins — [Theming](Theming) |
| interface strings: `Md.ContextMenu.*`, `Md.CodeBlock.CopyToolTip`, `Md.Callout.<Kind>.Title`, `Md.Details.Title`, `Md.Properties.Remove`, `.Add`, `.AddItem`; in the editor `Md.Source.ContextMenu.*` | English | translate them in resources — [Theming](Theming#interface-strings) |
| styles `Md.<Block>.Style` | the theme of the viewer | your control template of a block — [Styles and Templates](Styles-and-Templates#block-styles) |
| `StyleProvider` | `Md.DefaultStyleProvider` | `MdStyleProvider` with `BasedOn` and your templates of blocks — [Styles and Templates](Styles-and-Templates#block-templates) |
| `AutomationProperties.Name` | none | the name of the document for screen readers — [Accessibility](Accessibility) |
| mark styles `Md.Mark.<Name>.Brush`, `.LineBrush` | `Found`, `Current`, `Added`, `Removed`, `Changed`, `Comment` | your names and colors — [Marks and Search](Search-Highlighting#the-look) |
| `Md.Gap.Brush` | a hatching | the look of empty places — [Source Lines and Two Panes](Source-Lines-and-Two-Panes#empty-places) |
| highlighting styles `Md.Code.<Look>.Style`, `.Foreground` | `Keyword`, `Type`, `String`, `Number`, `Comment` and others | your looks and colors — [Code Blocks](Code-Blocks#a-highlighter-of-your-own) |

## Your own syntax

| What | How to use it |
|---|---|
| `MdExtension` | an extension: its parser, the model of a widget and its template — [Extensions](Extensions#anatomy) |
| `MdExtensionSet` | several extensions as one — [Extensions](Extensions#extension-sets) |
| `IMdTextSource`, `IMdCopyText`, `IMdMarkdownText` | how a widget is selected and copied — [Extensions](Extensions#text-of-a-widget) |
| `CreateState`, `MdWidget.State`, `IMdClickableState` | state of a widget that outlives its control — [Extensions](Extensions#widget-state) |
| `EditSource`, `MarkdownViewer.ActivateWidgetCommand` | what a widget writes into the source when it is pressed or its state changes — [Extensions](Extensions#writing-to-the-source) |
| `DescribeSource`, `MdSourceLook` | how a widget looks in the source of the editor — [Extensions](Extensions#the-look-in-the-source) |
| `IMdCodeHighlighter`, `MdCodeSpan` | a code highlighter of your own — [Code Blocks](Code-Blocks#a-highlighter-of-your-own) |
| `AllowsBackgroundParse`, `IMdBackgroundSafe` | whether an extension, a resolver, a handler or a code highlighter may be called from a background thread — [Live Preview](Live-Preview#long-text-in-the-background) |

## Ready-made extensions

| What | Where | By default | How to change it |
|---|---|---|---|
| `Without` | every set | all parts connected | parts the set does not connect — [Sets](Kit-Sets#switching-parts-off) |
| `Resolver` | `WikiLinks`, `WikiEmbeds`, `Mentions`, `GitHubSet`, `ObsidianSet`, `ChatSet` | every page exists, a name stays as written | your `IMdLinkResolver` — [Links and References](Kit-Links#connecting) |
| `Templates`, `IssueTemplates` | `IssueLinks`; `GitHubSet`, `GitLabSet` | no templates: `#123` stays text | a prefix and an address with `{0}` — [Links and References](Kit-Links#issue-links) |
| `LoadThumbnails` | `VideoCards`, `Shortcodes`, `HackMDSet` | `True` | `False` — no previews from the network — [Media and Data](Kit-Media#video-cards) |
| `Handlers`, `ShortcodeHandlers` | `Shortcodes`; `HackMDSet` | `youtube`, `vimeo`, `gist`, `pdf`, `toc` | your names with your widgets — [Media and Data](Kit-Media#shortcodes) |
| `Fields` | `PropertiesCard` | none: the type is guessed by the value | `MdPropertyField` with a key and a type, its key suggested by the row that adds a property — [Media and Data](Kit-Media#fields-of-the-application) |

## What you can call

| Members | What for |
|---|---|
| `Refresh()` | build the same text anew, so that extensions ask your application again — [Links and References](Kit-Links#connecting) |
| `Select(start, length)`, `SelectAll()`, `ClearSelection()` | change the selection — [Selection](Selection#selecting-from-code) |
| `SelectionStart`, `SelectionLength`, `SelectedText`, `SelectedMarkdown` | read the selection — [Selection](Selection#reading-the-selection) |
| `Copy()`, `CopyMarkdown()` | copy the selection — [Copying](Copying) |
| `ScrollToAnchor`, `ScrollToRange`, `ScrollToSourceLine` | scroll to a place — [Links and Anchors](Links-and-Anchors#scrolling-to-a-place) |
| `GetRangeRects`, `GetRangeBounds`, `GetPositionFromPoint` | where a piece of text is on the screen — [Selection](Selection#where-the-text-is-on-the-screen) |
| `GetSourceLineOffset`, `GetSourceLineAt`, `GetVisibleSourceLine` | source lines and positions — [Source Lines and Two Panes](Source-Lines-and-Two-Panes#lines-from-code) |
| `GetCoordinates(element)` | the geometry of the document in the coordinates of your element — [Coordinates](Coordinates) |
| `GetMarksAt(point)`, `GetMarksAt(position)` | the marks under the mouse: a context menu, tooltips — [Marks and Search](Search-Highlighting#what-is-under-the-mouse) |
| `TextMap.Track`, `TextMap.TrackSourceLines`, `TextMap.Find` | places that survive a new text — [Selection](Selection#places-that-survive-a-new-text) |
| `TextMap.RangeOfSourceLines`, `TextMap.SourceLineOf`, `TextMap.SourceOffsetOf`, `TextMap.PositionOfSource`, `TextMap.Headings`, `MdTextMap.AnchorOf` | text map, source lines and places, headings — [Selection](Selection#positions-the-text-map), [Links and Anchors](Links-and-Anchors#table-of-contents) |

## A control of your own

A control derived from `MarkdownViewer` can put its own element into the document in place of blocks —
the [editor](Editor) puts AvalonEdit there this way. Protected members:

| Members | What for |
|---|---|
| `SetSourceWindow(firstLine, lastLine, element, rows)`, `ClearSourceWindow()` | puts your element in place of the blocks on these source lines, counting from zero, and takes it out: at the top or inside a quote, a callout, a list item, when the lines lie on its blocks; a block that sticks out of the lines goes under the element as a whole |
| `SourceLevelsAt(line)`, `MdSourceLevel` | levels of editable units around a source line, from the top one to the deepest: the place of the container, the places of its units — blocks or list items — and how many characters at the start of their lines the container draws itself |
| `IMdSourceRows` | where the source lines are inside your element: line numbers, marks, scrolling to a line and `GetSourceLineOffset` of the viewer use it; `RowsChanged` tells the viewer the lines moved |
| `HoldSourceWindow()` | keeps your element where it stands on the screen while heights in the document change, until someone else scrolls |
| `ReleaseSourceWindow()` | lets your element go before it moves to other lines: the document does not scroll after it; `HoldSourceWindow()` keeps it again at the new place |
| `TopBlockSpans` | places of the top-level blocks of the last parse, blank lines included |
| `OnDocumentApplied()` | a new parse has been laid on the document |
| `OnMarkdownChanged()`, `ParseMarkdown()` | a new `Markdown` came: by default the viewer parses it at once, and your override may leave it to a later `ParseMarkdown()` — the editor parses its own typing so, a moment after the last edit |
| `ShownMarkdown` | the text of the shown document: places of the model and of edits are in it; while a long text is parsed in the background or the parse waits for `ParseMarkdown()`, it lags behind `Markdown` |
| `ApplySourceEdit(edit)` | applies an edit of the source that no handler of `SourceEditRequested` took; by default — to `Markdown` |
| `GetSourceLook()` | how the source of the shown document looks — [Extensions](Extensions#the-look-in-the-source) |

**`BlockSourceViewer.cs`**, a viewer that shows the source of the block on a line in place of the block:

```csharp
using System.Windows;
using System.Windows.Controls;
using System.Windows.Media;
using Beresta.Markdown.Wpf;
using Beresta.Markdown.Wpf.Scrolling;

public sealed class BlockSourceViewer : MarkdownViewer
{
    private const double Row = 20;

    public void ShowSource(int line)
    {
        var span = TopBlockSpans.First(span => span.StartLine <= line && line <= span.EndLine);
        var source = new TextBlock
        {
            Text = ShownMarkdown.Substring(span.Start, span.Length),
            FontFamily = new FontFamily("Consolas"),
            LineHeight = Row,
            LineStackingStrategy = LineStackingStrategy.BlockLineHeight
        };
        SetSourceWindow(span.StartLine, span.EndLine, source, new FixedRows(span.StartLine, span.EndLine, Row));
    }

    public void HideSource() => ClearSourceWindow();
}

public sealed class FixedRows(int firstLine, int lastLine, double row) : IMdSourceRows
{
    public event EventHandler? RowsChanged
    {
        add { }
        remove { }
    }

    public double? GetSourceLineOffset(double line) => (Math.Clamp(line, firstLine, lastLine + 1) - firstLine) * row;

    public double? GetSourceLineAt(double offset) => firstLine + Math.Clamp(offset / row, 0, lastLine + 1 - firstLine);

    public IReadOnlyList<(int Line, double Top, double Height)> VisibleRows()
        => Enumerable.Range(firstLine, lastLine - firstLine + 1)
            .Select(line => (line, (line - firstLine) * row, row))
            .ToList();
}
```

`ShowSource(2)` puts the source of the block on the third line in its place, `HideSource()` draws the
block again.
