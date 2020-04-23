## How to add a new translation to Birdtray

Thank you very much for your time and effort! To help you add a new translation with as little effort as possible, you can follow these steps:

1. To add a new translation to Birdtray, you need to find out the [language tag](#language-tag) for the language you want to add.
2. Once you now the language tag of your language, copy the `main_en.ts`, `dynamic_en.ts` and `installer_en.ts` files from [the translations directory](https://github.com/gyunaev/birdtray/tree/master/src/translations) to the same directory and replace the `en` with your language tag. You can use the short language tag (e.g. `en` instead of `en_US`), if there isn't another translation with the same short language tag already.
3. Now open the new files with a text editor and find the line near the top that looks like this: `<TS version="2.1" language="en_US">`. Replace the `en_US` with your new language tag.
4. In order for Birdtray to find the new translation files, you need to add them to the [CMakeLists.txt](https://github.com/gyunaev/birdtray/blob/master/CMakeLists.txt) (Replace the `main_xx.ts` and `dynamic_xx.ts` with the real names of your new translation files):
```diff
    set(MAIN_TRANSLATION_FILES
            src/translations/main_en.ts
            src/translations/main_de.ts
            src/translations/main_nl.ts
+           src/translations/main_xx.ts
            )
    set(DYN_TRANSLATION_FILES
            src/translations/dynamic_en.ts
            src/translations/dynamic_de.ts
            src/translations/dynamic_nl.ts
+           src/translations/dynamic_xx.ts
            )
```
5. Now you can edit the new translation files as described [here](Edit-an-existing-translation).
6. The `installer_xx.ts` file requires some extra attention: Near the top of the file you will find a `__LANGUAGE_NAME__` entry. The translation **must** be the name of one of the NSIS translation files [here](https://sourceforge.net/p/nsis/code/HEAD/tree/NSIS/trunk/Contrib/Language%20files/) without the file extension (e.g. `English.nsh` becomes `English`).
7. We also need to add the translation of your language name to all `installer_xx.ts` files (including your new one). To do so add the following to the end of every `installer_xx.ts` file:
   ```xml
    <message>
        <source>Lang_xx</source>
        <translation>XXX</translation>
    </message>
   ```
   Replace the `xx` with the language code you used for your `installer_xx.ts` file and `XXX` with the translation of your    language name. You can use Google to find the translation of your language name in a particular language.
   For example, if you were to add German translations, you would add the following to the end of `installer_en.ts`:
   ```xml
    <message>
        <source>Lang_de</source>
        <translation>German</translation>
    </message>
   ```

Once you are done, you can add your Github username (and real name, if you want) to the [translators file](#translators-file). All that is left to do now is to create a pull request with your changes to [the Birdtray repository](https://github.com/gyunaev/birdtray). Please don't create a separate pull request per file, include all changes in one pull request. Thank you again for your effort!

###### Translators file

The [translators file](https://github.com/gyunaev/birdtray/blob/master/src/res/translators.md) will be displayed by Birdtray when somebody opens the `Translators` dialog in the `About` tab in the settings. The file contains two lists. If you want to keep your translation updated, you can add your name to the `Active maintainers` list and we will notify you on Github a few weeks before we create a new release of Birdtray. Birdtray is in active development, the texts of the user interface can change and new texts are added. We really appreciate it if you are able to keep the translation updated and we want to make that as easy as possible for you. This way you don't have to constantly update the translation, only when we release a new version. If at any time you don't want to maintain the translation anymore, just move your name to the second list.

###### Language tag

All translation are connected to their language via the language tag of that language.
The language tag consists of the [ISO 639‑1 code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)
and optionally the [ISO 3166-1 alpha-2 country code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2#Officially_assigned_code_elements)
joined with a `_` (e.g. `en` for english or `en_US` for american english).