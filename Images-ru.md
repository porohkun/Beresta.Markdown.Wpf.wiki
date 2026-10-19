[English](Images) | **Русский**

Картинки рисуются внутри текста и грузятся в фоне. Пока картинка грузится и если загрузка не
удалась, на её месте виден её alt.

## Синтаксис и размер

**Любой `.md`-файл**:

```markdown
![Logo](images/logo.png "Tooltip of the image")

![A narrow logo](images/logo.png){width=120}

The logo in a line of text: <img src="images/logo.png" alt="Logo" width="120" height="40">

[![A logo that is a link](images/logo.png)](https://github.com/porohkun/Beresta.Markdown.Wpf)
```

Без размера картинка берёт свой размер в пикселях, как в браузере, и сжимается до ширины текста,
если шире него. Размер в атрибутах, `{width=120 height=40}`, или в HTML — в пикселях, можно с `px`;
если задана одна сторона, вторая сохраняет пропорции. Заголовок — подсказка, а картинка-ссылка
открывает свою ссылку, как текстовая.

Тег `<img>` своей строкой, `<a href><img></a>` и `<picture>` — тоже картинки, а `<p align="center">`
ставит их по центру — см. [Как рисует вьюер → HTML из README](How-It-Renders-ru#html-из-readme).

## Откуда берутся картинки

Стандартный загрузчик картинок читает:

- адреса `http://` и `https://`;
- файлы: абсолютные пути и адреса `file://`;
- ресурсы WPF: `pack://application:,,,/YourApp;component/images/logo.png`;
- адреса `data:image/png;base64,…`.

Относительный адрес разбирается от `BaseUri` — адреса документа. Для документа, открытого из файла,
это сам файл.

**`MainWindow.xaml.cs`**, открытие файла (`using System.IO;`):

```csharp
private void Open(string path)
{
    Viewer.BaseUri = new Uri(Path.GetFullPath(path));
    Viewer.Markdown = File.ReadAllText(path);
}
```

Какие картинки грузятся вообще, решает `ImagePolicy`: по умолчанию все, кроме файлов на других
компьютерах, — см. [Чужой текст](Untrusted-Text-ru).

Картинки декодирует WPF: PNG, JPEG, BMP, GIF (без анимации), TIFF, ICO. Формат, который WPF не
декодирует, например SVG, показывает alt — или нужен загрузчик, который его умеет. Большая картинка
декодируется не шире экрана или ширины из разметки.

Стандартный загрузчик читает из сети, файла или `data:` не больше `MdImageLoader.MaxDownloadBytes` —
по умолчанию 20 МБ: картинка больше показывает alt. Серверам он представляется в `User-Agent` как
`Beresta.Markdown.Wpf/<версия>`.

**`App.xaml.cs`**, при запуске приложения (`using Beresta.Markdown.Wpf;`):

```csharp
MdImageLoader.MaxDownloadBytes = 5 * 1024 * 1024;
```

## Кэш

Загруженные картинки хранятся в пределах `MdImageCache.Budget` — по умолчанию 128 МБ, — давно не
нужные уходят первыми, поэтому блок, вернувшийся в видимое или переживший новый текст, показывает
картинку сразу. Картинка, которая не загрузилась, грузится снова, когда её покажут в следующий раз, а
загрузка, которую не ждёт ни одна картинка — блок ушёл с экрана, окно закрыли, — отменяется.

Когда картинка поменялась там, где лежит, — файл сохранили заново, на сервере новая, — её сбрасывают:
`MdImageCache.Invalidate(address)` берёт адрес таким, каким его разобрал вьюер от `BaseUri`,
`MdImageCache.Clear()` сбрасывает все картинки. Вьюеры, которые её показывают, загружают её заново.

**`MainWindow.xaml.cs`**, когда файл картинки сохранён (`using Beresta.Markdown.Wpf;`):

```csharp
private void OnPictureSaved(string path) => MdImageCache.Invalidate(new Uri(path));
```

## Свой загрузчик

У `IMdImageLoader` один метод: по адресу из разметки (`url`), тому же адресу, разобранному от
`BaseUri` (`uri`), и ширине в пикселях, шире которой картинку не декодируют (`decodeWidth`, 0 — в
полный размер), он возвращает замороженный `ImageSource` или `null`, чтобы показать alt. Исключение
загрузчика тоже показывает alt. Его токен отменяется, когда загрузку больше не ждёт ни одна картинка.
Свой загрузчик берёт картинки из базы, архива, с сервера с авторизацией или добавляет форматы;
`MdImageLoader.Decode(bytes, decodeWidth)` декодирует байты так же, как стандартный загрузчик.

Картинки по имени из папки `attachments` приложения: `![Chart](attachment:chart.png)`.

**`AttachmentImageLoader.cs`**:

```csharp
using System.IO;
using System.Windows.Media;
using Beresta.Markdown.Wpf;

public sealed class AttachmentImageLoader : IMdImageLoader
{
    private const string Scheme = "attachment:";

    public async Task<ImageSource?> LoadAsync(string url, Uri? uri, int decodeWidth, CancellationToken cancellationToken)
    {
        if (!url.StartsWith(Scheme, StringComparison.Ordinal))
        {
            return await MdImageLoader.Instance.LoadAsync(url, uri, decodeWidth, cancellationToken);
        }

        var path = Path.Combine(AppContext.BaseDirectory, "attachments", Path.GetFileName(url[Scheme.Length..]));
        if (!File.Exists(path))
        {
            return null;
        }

        var bytes = await File.ReadAllBytesAsync(path, cancellationToken);
        return await Task.Run(() => MdImageLoader.Decode(bytes, decodeWidth), cancellationToken);
    }
}
```

**`MainWindow.xaml.cs`**, в конструкторе после `InitializeComponent()`:

```csharp
Viewer.ImageLoader = new AttachmentImageLoader();
```

`ImageLoader="{x:Null}"` выключает картинки: каждая показывает свой alt.

## Вид

Цвет alt — ключ `Md.Image.AltForeground`, весь контрол — стиль `Md.Image.Style`, а `ImageTemplate`
провайдера стилей заменяет его совсем — см. [Стили и шаблоны](Styles-and-Templates-ru). Экранные
дикторы называют картинку её alt — см. [Доступность](Accessibility-ru).
