# How to edit an existing translation

To change an existing translation, you need to edit the `main_xx.ts`, `dynamic_xx.ts` and / or `installer_xx.ts` translation file of that language in the [translations directory](https://github.com/gyunaev/birdtray/tree/master/src/translations) (e.g. `main_de.ts`). The `xx` represents the [language tag](https://github.com/gyunaev/birdtray/wiki/Add-a-new-translation#language-tag) of the language you want to change.

To edit these files you can use a text editor, but it is much easier to use the [Qt Linguist](https://doc.qt.io/qt-5/linguist-translators.html). If you use the Qt Linguist, be aware that it will show warnings when you edit the `installer_xx.ts` file, but you can safely ignore them.

Once you are done, you can add your Github username (and real name, if you want) to the [translators file](https://github.com/gyunaev/birdtray/wiki/Add-a-new-translation#translators-file). All that is left to do now is to create a pull request with your changes to [the Birdtray repository](https://github.com/gyunaev/birdtray).

## ⚠️ Things to watch out for when editing
* `main_xx.ts` and `dynamic_xx.ts`:
  * If the original text contains a `%` followed by a number, that is a marker (e.g. `%1`). When Birdtray displays the text, it will replace the marker with some other text. It is therefore important, that your translation also contains the marker. Also make sure that you don't accidentally added a space between the `%` and the number.
  * If the original text contains spaces at the beginning or the end, or if it contains new lines, you will most likely want to keep them. For example, the text `<source> second delay</source>` is preceded by a number when displayed, which is why the text starts with a space.
  * If the original text contains [html](https://en.wikipedia.org/wiki/HTML#Markup) (e.g. `&lt;html&gt;&lt;head/&gt;&lt;body&gt;&lt;p&gt;`), don't translate the html elements (e.g. `head` or `body`).
* `installer_xx.ts`:
  * The translations in this file must not contain a new line. If you want to create a new line, add `$\r$\n` to the text.
  * If the original text contains a `$` followed by a number or `{XXX}` where `XXX` represents some text, that is a marker (e.g. `$3` or `${PRODUCT_NAME}`). When the installer displays the text, it will replace the marker with some other text. It is therefore important, that your translation also contains the marker. Also make sure that you don't accidentally added a space after the `$`.
