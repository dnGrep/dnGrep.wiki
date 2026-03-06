### Overview
dnGrep’s file preview window supports syntax highlighting for approximately 100 different file types. This highlighting is controlled by `.xshd` (XML Syntax Definition) files, which map specific file extensions to their corresponding language rules.

### How to Customize or Add Extensions
You can modify existing syntax rules, map new file extensions to current styles, or create entirely new definitions.

1. Download a Template: Locate the standard `.xshd` files in the [dnGrep GitHub repository](https://github.com/dnGrep/dnGrep/tree/master/dnGREP.WPF/Resources).

1. Modify the File: Open the `.xshd` file and add your desired extensions to the list or adjust the syntax rules.
    > Example: > `<SyntaxDefinition name="C#" extensions=".cs;.myext">`

1. Locate the AppData Folder: In dnGrep, go to the **About** menu and select **Open application data directory**.

1. Save Your Changes: Place your modified or new `.xshd` file into this directory.

Note: Files placed in the application data directory will automatically override the default `.xshd` files included with the application.

### Theme and Color Rendering
The colors defined in `.xshd` files are designed to be dynamic, ensuring readability across different UI modes:

* Light Themes: The colors specified in the file are rendered directly (best for text on a white/light background).

* Dark Themes: dnGrep automatically inverts these colors to ensure they remain visible against a black/dark background.

    > Pro Tip: Not all colors invert perfectly. For the best results, we recommend testing your custom syntax definitions in both light and dark themes to ensure the contrast remains high and the text is legible.

### Troubleshooting: Visibility & Color Inversion
If your syntax highlighting looks great in one theme but is hard to read in another, check for these common issues:

* **Avoid "Middle" Grays**: Mid-range grays (Hex: \#808080) often lack enough contrast against both white and black backgrounds. Opt for darker grays for light themes, which will invert to lighter grays for dark themes.

* **The "Yellow" Trap**: Bright yellows are highly visible on dark backgrounds but can be nearly invisible on white. If you use a color like Yellow, ensure it has enough saturation or a slight orange tint to remain legible in Light Mode.

* **Saturated Blues**: Pure, dark blues (Hex: \#0000FF) can become neon-bright when inverted. If the color feels "vibrant" or distracting in Dark Mode, try a slightly muted shade.

* Test the "Ghost" Effect: If text seems to disappear when you switch themes, the color's inverted value likely matches the background too closely.

    > Quick Fix: If a specific color refuses to work in both modes, try shifting its Luminosity (brightness) up or down by 10–20% in your hex editor. Usually, a small nudge is all it takes to satisfy both themes.