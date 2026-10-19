**English** | [Русский](Task-Lists-ru)

A list item that starts with `[ ]` or `[x]` gets a picture of a check box instead of that text: an empty
square or a filled one with a check mark. It is a picture, not a control: a click does nothing, and the
viewer never changes the text.

**Any `.md` file**:

```markdown
- [x] take screenshots
- [ ] write the docs
```

## Copying and the look

A task is copied as `[x]` or `[ ]` in plain text and as `- [x]` in Markdown. The picture is drawn by
`md:MdTaskMark` with the style `Md.Task.Style`; its keys are the size `Md.Task.Size`, the color
`Md.Task.Brush` — the frame of an empty box, the fill of a done one and the sign of a status — the check
mark `Md.Task.MarkBrush` and the margin `Md.Task.Margin`. The `TaskTemplate` of a style provider replaces the
picture — see [Styles and Templates](Styles-and-Templates).

**`App.xaml`**, the application resources after the theme of the viewer:

```xml
<SolidColorBrush x:Key="Md.Task.Brush" Color="#1A7F37" />
```

For screen readers a task is an unavailable check box with the state of the task — see
[Accessibility](Accessibility).

## Task statuses

Obsidian statuses `[/]`, `[-]`, `[>]`, `[?]` and `[!]` come with the
[ready-made extension](Kit-Text#task-statuses) `TaskStatuses`: a sign in the same box, and
`Task.Status` of the task model is the status character.
