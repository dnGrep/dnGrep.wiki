If you would like to see dnGrep translated into your language or improve the existing translations, this is your opportunity to contribute to the community. 

dnGrep uses [Hosted Weblate](https://hosted.weblate.org/engage/dngrep/) for translations.

* If you don't have one, create an account on Weblate. If you use your github account, you will have the same user name on both sites.
* Log in to Weblate. You will see a list of languages in process, or currently translated.
* Click the 'Start new translation' button to begin a new language, or select a language and click the Translate button.
* Each string resource is used just one place in the application, and is identified by a Key. This allows different languages to translate fluently without needing to accommodate using the string in different contexts.
* The keys are named and grouped by where they are used in the application. Most entries have a screen shot of the application to show the context.
* There is a 'source string comment' at the top of each string resource, near the Key. These comments also provide some context of where and how the string is used in the application. 
* Many of the resources have a comment that ends with `(accel)`. These are text for menus and control labels, and these labels may have shortcut (accelerator) keys assigned to them.  The shortcut key letter is marked with an underscore in the text. For example, the text resource with the key `Main_SearchType_Regex` has the value of `_Regular expression` in English, and it will have a shortcut key of alt+R to select the Regular expression radio button on the main window. Only add shortcut keys to items with the (accel) annotation in the comment, otherwise the underscore may appear the text and do nothing.  The shortcut keys are optional, but recommended for keyboard navigation. On a given window, there should be only one item with each shortcut key, but having more than one will just cause the key action to cycle between them.
* Some of the strings to be translated contain placeholder tokens that get filled in at runtime by the application code.  The tokens look like these examples: `{0}` `{1}` `{2}` `{3}` and `{0:n0}`. Refer to the existing English text for where they appear.  When translating the text, you may change the order of the tokens if that works better in your language, but all of the tokens shown in the English text **must** appear somewhere in the translated text, or you will get an error.  The developer note describes what text will be inserted in each placeholder by the application.
* You can preview your translation in dnGrep: on the main Weblate page for each language, choose the menu `Files` -> `Download translation` to get a copy of the language as a 'resx' file, for example Weblate will download: `dngrep-dngrep-application-de.resx`. Start dnGrep, open the Options dialog, and choose "Load from file...", and select the downloaded resx file. The translations will be loaded and shown in dnGrep.

Translations entered in Weblate will be merged into the application code and included in the next dnGrep release.

[![Translation status](https://hosted.weblate.org/widgets/dngrep/-/multi-auto.svg)](https://hosted.weblate.org/engage/dngrep/?utm_source=widget)

You can always add other languages.