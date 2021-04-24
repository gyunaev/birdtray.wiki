## How to add a new translation to Birdtray

Thank you very much for your time and effort! To help you add a new translation with as little effort as possible, you can follow these steps:

1. To add a new translation to Birdtray, you need to find out the [language tag](#language-tag) for the language you want to add.
2. Once you now the language tag of your language, crate a copy of the `main_en.ts`, `dynamic_en.ts` and `installer_en.ts` files from [the translations directory](https://github.com/gyunaev/birdtray/tree/master/src/translations) in the same directory and replace the `en` with your language tag. You can use the short language tag (e.g. `en` instead of `en_US`), if there isn't another translation with the same short language tag already.
   
   To create the copies and make the changes it it best to create a fork of this repository using the button on the upper right on GitHub. Then you can make the changes in your fork and create one pull request in the end with all of your changes included, instead of creating one pull request per file, which is not preferred. If you need some guidance on how to work with forks, there is some help [here](https://github.com/firstcontributions/first-contributions) (ignore the `git` part and everything involving the command line, it is not required, you can do everything online with GitHub).
3. Now open the new files with a text editor and find the line near the top that looks like this: `<TS version="2.1" language="en_US">`. Replace the `en_US` with your new language tag.
4. In order for Birdtray to find the new translation files, you need to edit the [CMakeLists.txt](https://github.com/gyunaev/birdtray/blob/master/CMakeLists.txt) file and add them to the appropriate list. (Replace the `main_xx.ts` and `dynamic_xx.ts` with the real names of your new translation files):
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
7. We also need to add the translation of your language name to all `installer_xx.ts` files (including your new one). To do so, start by adding the following to the end of the `installer_en.ts` file:
   ```xml
    <message>
        <source>XXX</source>
        <translation>Lang_xx</translation>
    </message>
   ```
   Replace the `xx` with the language code you used for your `installer_xx.ts` file and `XXX` with the English translation of your language name. You can search for the translation of your language name in English on the Internet.
   For example, if you were to add German translations, you would add the following to the end of `installer_en.ts`:
   ```xml
    <message>
        <source>German</source>
        <translation>Lang_de</translation>
    </message>
   ```
   Once that is complete, copy the whole new message entry and add it to the end of every remaining `installer_xx.ts` file:
   ```xml
    <message>
        <source>XXX</source>
        <translation>YYY</translation>
    </message>
   ```
   `XXX` should be the English translation. Now replace the `YYY`-part with the translation of your language name in the language of the current file. 
   Again, you can search for the translation of your language name in a particular language on the Internet.

Once you are done, you can add your GitHub username (and real name, if you want) to the [translators file](#translators-file) (Please read the [Translators file section](#translators-file) below before you do that). All that is left to do now is to create a pull request with your changes to [the Birdtray repository](https://github.com/gyunaev/birdtray). Please don't create a separate pull request per file, include all changes in one pull request. Thank you again for your effort!

###### After submitting the pull request

Once you submitted your pull request, you will see at the bottom of the pull request page that some automatic checks are performed. These can take a bit of time to complete, but once they are done they will tell you if they found some issues with your changes in the pull request.

If you see red in the circle, it means that at least one mayor problem was found:
![Red circle](https://user-images.githubusercontent.com/6966049/97811971-73408f80-1c7e-11eb-9212-01716d1fc46b.png)

If you see a green check mark, your changes don't have any major problems.
![Green check mark](https://user-images.githubusercontent.com/6966049/97811566-bc431480-1c7b-11eb-9691-88467a83f1ed.png)

But there might still be some minor issues. To see those, click on the ![Files changed](https://user-images.githubusercontent.com/6966049/97811626-20fe6f00-1c7c-11eb-8cb2-ba54c92a31ff.png) button and scroll down and look for comments like these:
![Warning comment](https://user-images.githubusercontent.com/6966049/97811733-bb5eb280-1c7c-11eb-95c4-e52f5b3ad2f0.png)

If the checks find a problem or some warnings, please edit the files in your pull request to address the problem.

If a warning is invalid (because your language handles things differently then what the checker expects), you can suppress the warning by adding a `translatorcomment` as shown here:

```xml
    <message>
        <source>Some source text that ends in a dot.</source>
        <translatorcomment>checkTranslation ignore: punctuation_end_differ</translatorcomment>
        <translation>Some translation that does not end in a dot</translation>
    </message>
```

<details>
  <summary>If you are using the Qt Linguist you can use the <code>Translator comments for ...</code> field.</summary>

  ![Qt Linguist UI](https://user-images.githubusercontent.com/6966049/105068973-bd692e00-5a81-11eb-98a5-0a0a7fd4c9ce.png)
</details>

<details>
  <summary>The <code>punctuation_end_differ</code> in the example above is the id of the warning. It is included in brackets at the end of the message.</summary>

  ![Warning with warning id in brackets at the end](https://user-images.githubusercontent.com/6966049/104781525-e5574980-5782-11eb-9587-0d5f15a409e8.png)
</details>

So if you want to suppress a different warning, then replace the `punctuation_end_differ` in the example above with the id of your warning. If you need to suppress multiple warnings for one translation, you can add multiple warning ids by separating them with a comma like this:
```xml
        <translatorcomment>checkTranslation ignore: punctuation_end_differ,indentation_wrong_end</translatorcomment>
```

###### Translators file

The [translators file](https://github.com/gyunaev/birdtray/blob/master/src/res/translators.md) will be displayed by Birdtray when somebody opens the `Translators` dialog in the `About` tab in the settings. The file contains two lists. If you want to keep your translation updated, you can add your name to the `Active maintainers` list and we will notify you on GitHub a few weeks before we create a new release of Birdtray. Birdtray is in active development, the texts of the user interface can change and new texts are added. We really appreciate it if you are able to keep the translation updated and we want to make that as easy as possible for you. This way you don't have to constantly update the translation, only when we release a new version. If at any time you don't want to maintain the translation anymore, just create a new pull request here on GitHub and move your name to the second list.

###### Language tag

All translation are connected to their language via the language tag of that language.
The language tag consists of the [ISO 639‑1 code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)
and optionally the [ISO 3166-1 alpha-2 country code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2#Officially_assigned_code_elements)
joined with a `_` (e.g. `en` for English or `en_US` for American English).