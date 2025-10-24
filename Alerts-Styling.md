To make simple modifications to the general style, you can use the Config page found [here](https://g4pls.github.io/ArchipelagoOverlays/alert/config).
From this page, you can adjust basic settings such as:
- The alert timeout
- The audio played
- The image shown
- The animation that plays when the alert is triggered
- ...

These options provide an easy way to personalize your alerts without writing any code.

## Advanced Customization

If you want more fine-grained control over how alerts look and behave, you can customize them further using CSS.

When using OBS, you can add Custom CSS directly to your Browser Source — it will automatically apply to the overlay being displayed.

There are several CSS classes available to help you style the overlay exactly as you like.
Some are generic and affect multiple elements, while others are specific, allowing you to target precise parts of an alert.

### Generic CSS Classes

These classes modify the base structure and layout of alerts:

| CSS Class | Description | Example |
|-----------|-------------|---------|
| `.alert` | The container where all alerts are displayed. | ```.alert { background-color: black; } ``` |
| `.alert__image` | The image used by an alert. | ```.alert__image { width: 50%;  } ``` |
| `.alert__text` | The text displayed by an alert. | ```.alert__text { color: blue; } ``` |
| `.alert__audio` | The audio element used by an alert. | ```.alert__audio { background-color: red; }``` |
| `.variable` | Applied to every text variable in the alert text. | ```.variable { font-weight: bold; }``` |

These classes are useful when applying broad stylistic changes, such as adjusting font sizes, colors, or positioning.

### Dynamic CSS Classes

In addition to the generic classes, there are also dynamic CSS classes that are applied based on the specific alert being played.

To style the entire alert text at once, you can use: `.alert__text.<ALERT NAME>`

Each alert’s text is defined by a message template and variables.

As mentioned in [Generic CSS Classes](#generic-css-classes) you can use `.variable` to style all variables at once — but you can also target specific ones for finer control.

Let’s look at an example using the `failed-connection` alert.
The English text for this alert is: `{{slot}} failed to connect`
Here, `{{slot}}` is a variable that will be replaced with the slot name.
You can style this variable in several ways:

| CSS Class | Description | Example |
|-----------|-------------|---------|
| `.variable` | Styles all variables in all alerts | ```.variable { font-weight: bold; }``` |
| `.<VARIABLE NAME>` | Styles all variables sharing the same name. | ```.slot { color: red; } ``` |
| `.<ALERT NAME>-<VARIABLE NAME>` | Styles variables with a specific name within a specific alert. | ```.failed-connection-slot { text-transform: uppercase; }``` |

### Custom Fonts

You can customize the fonts in your alerts using CSS only. This allows you to change the look of all alert text or target specific parts of an alert without modifying the overlay HTML.
Meaning you dont have to run the project yourself.

#### Using Web Fonts
To use a custom font, you need to import it at the very top of your CSS. For this example, we’ll use the [ Press Start 2P ](https://fonts.google.com/specimen/Press+Start+2P?preview.text=This%20is%20an%20alert%20overview&query=pixel) font from Google Fonts:

```css
@import url('https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap');
```

#### Applying the Font

You can then define the font family and fallback fonts:
```css
.alert-text {
    font-family: "Press Start 2P", system-ui; /* fallback ensures readability */
    font-weight: 400;
    font-style: normal;
}
```

#### Target Specific Alerts or Variables

You can also apply custom fonts to specific alerts or variables using [dynamic CSS classes](#dynamic-css-classes):

```css
.failed-connection-slot {
    font-family: "Press Start 2P", system-ui;
}
```

This allows you to highlight certain variables or alerts with a different font without changing the rest of the overlay.

#### Best Practices

- Always import fonts at the top of your CSS file.
- Include fallback fonts to ensure text remains readable if the web font fails to load.
- Keep font weights and styles consistent across alerts to maintain a clean appearance.
- Combine custom fonts with dynamic CSS classes to target specific alerts or variables for maximum flexibility.


### Custom Images

You can even customize the images in your alerts using CSS by using the alert classes. Depending on the image it will be harder to setup but with this you can customize them if you want.

1. Choose the alert type you want to customize (e.g., `load`, `connected`, `progression-item`, ...).
2. Find an image you want to use. It needs to be available over an url.
3. Set the alert’s image to `empty` in your configuration.
    - We use the `empty` image because removing the image entirely hides the `.alert__image` container.
4. Apply custom CSS to the `.alert__image.<ALERT>` element to set your desired image.
```css
.alert__image.load {
    background-image: url("https://plus.unsplash.com/premium_photo-1701534008693-0eee0632d47a?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8MXx8d2Vic2l0ZSUyMGJhY2tncm91bmR8ZW58MHx8MHx8fDA%3D&fm=jpg&q=60&w=3000");
    background-size: cover;
}
```
**Tip: The image you use should ideally be 512×512px to fit perfectly in the alert container.**

#### Why we set image `empty`
- Setting the image to empty ensures the container is still present.
- If you remove the image entirely, the .alert__image element is hidden, so your CSS won’t have any effect.

#### Targeting multiple alerts
Targeting multiple alerts is as simple as doing the following:
```css
.alert__image.load {
    background-image: url("https://plus.unsplash.com/premium_photo-1701534008693-0eee0632d47a?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8MXx8d2Vic2l0ZSUyMGJhY2tncm91bmR8ZW58MHx8MHx8fDA%3D&fm=jpg&q=60&w=3000");
    background-size: cover;
}

.alert__image.failed-connection {
    background-image: url("https://img.freepik.com/free-vector/watercolor-soft-earth-tones-background_23-2151155668.jpg?semt=ais_hybrid&w=740&q=80");
    background-size: cover;
}
```