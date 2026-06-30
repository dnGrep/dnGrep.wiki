The [[Preview Window|Preview-Window]] in dnGrep supports syntax highlighting for approximately 100 different file types. Highlighting is controlled by `.xshd` (XML Syntax Definition) files, which map file extensions to their corresponding language rules.

### Customizing or Adding Extensions

You can modify existing syntax rules, map new file extensions to current styles, or create entirely new definitions.

1. **Locate the template** — Find the standard `.xshd` files in the [dnGrep GitHub repository](https://github.com/dnGrep/dnGrep/tree/master/dnGREP.WPF/Resources).

2. **Modify the file** — Open the `.xshd` file and add your desired extensions or adjust the syntax rules. For example:
   `<SyntaxDefinition name="C#" extensions=".cs;.myext">`

3. **Locate the application data folder** — In dnGrep, go to the **About** menu and select **Open application data directory**.

4. **Save your changes** — Place your modified or new `.xshd` file into that directory.

> **Note:** Files placed in the application data directory automatically override the default `.xshd` files included with the application.

### Theme and Color Rendering

The colors defined in `.xshd` files are designed to work across different UI modes:

- **Light themes** — Colors are rendered as specified (optimized for text on a white or light background).
- **Dark themes** — dnGrep automatically inverts the colors to keep them visible against a dark background.

The inversion preserves the hue while moving the overall brightness to the opposite end of the spectrum.

> **Tip:** Not all colors invert perfectly. Test your custom syntax definitions in both light and dark themes to verify that contrast is high and text is legible.

### Troubleshooting Color Visibility

If your syntax highlighting looks good in one theme but is hard to read in the other, check for these common issues:

- **Avoid mid-range grays** — Grays near `#808080` often lack sufficient contrast against both white and black backgrounds. Use darker grays for light themes; they will invert to lighter grays in dark themes.

- **Avoid light blues** — Light blue on a white background becomes dark blue after inversion, which is very difficult to read on a dark background.

- **Watch for the "ghost" effect** — If text seems to disappear when you switch themes, the color's inverted value likely matches the background too closely.

> **Tip:** If a specific color does not work well in both modes, try shifting its luminosity (brightness) up or down by 10–20% in your hex editor. A small adjustment is usually enough to satisfy both themes.