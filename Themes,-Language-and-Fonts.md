The color theme, language and fonts may be selected in the [[Options]] window.

## Theme
If you are running on a version of Windows 10 or 11 that supports light and dark modes, dnGrep will switch modes based on that setting. On any version of Windows, you can choose a color theme from the Options dialog in dnGrep.

You can create your own theme, or modify one of the included themes.  New themes can be shared or included in future releases.

The installation of dnGrep comes with six themes: Light, Dark, Sunset, Dracula Soft, Quiet Light, and Tomorrow Night Blue. The Light and Dark themes are contained in the the application executable, and the other themes are in external files. The Sunset theme is an example of a theme file, and you can use it as a template for new custom themes. dnGrep will load theme files from the %APPDATA%\dnGrep folder (typically that is C:\Users\youraccount\AppData\Roaming\dnGrep), if you installed dnGrep in Program Files. If you use the zip installation or install in a writable directory, the themes are in the "Themes" subfolder.

The themed controls used in dnGrep were extracted from the default WPF controls using Blend. With a few exceptions, all the colors used in each control were extracted as named brush resources. Each control has a unique set of color names, which makes for a lot of named resources, but gives better control over the colors used. The theme files contain the collection of colored brushes, plus a few other options. The theme file must have a .xaml extension and follow the sample file format. All elements in the sample theme files are required, and the theme will not load if any are missing. Check the dnGrep error log if your theme does not load. If you are working on customizing a theme, you can quickly reload the theme by pressing ctrl+F5 on the main window, or from the Options dialog.

For reference, you can find the source for the Light and Dark themes in github and start from one of the default [[theme files|https://github.com/dnGrep/dnGrep/tree/master/dnGREP.WPF/Themes]]. For details on how each named color is used, see the files in the dnGREP.WPF/ ThemedControls directory.

The syntax highlighting colors in the preview and replace windows also change with the current theme, but these colors are not user customizable. There is one set of colors for each syntax, and those colors are modified in the code based on a flag in the theme file to work on either a white or black background.

There is a free [Theme Editor](https://github.com/doug24/ThemeEditor) available - see that page for more details.

## Language
dnGrep has been translated into several languages. Choose your preferred language from the drop down list.

If you would like to help translate dnGrep into more languages, or improve the existing translations, see the [[translations|Translate-dnGrep]] page

## Font
You can adjust the font and font size used in dnGrep. There are two font families used: one for the display font used throughout the application, and a second for the search results for selected controls in the main window, test window, the preview window, and the replace window. 

The display font is typically a variable width font such as Segoe UI. The size of the font may be adjusted independently for different windows. 

The search results font is typically a fixed width font, but does not need to be. The fixed width fonts are shown in bold in the font selection list.

<img src="https://github.com/dnGrep/dnGrep/wiki/Images/options-language.png" width="800"/>
