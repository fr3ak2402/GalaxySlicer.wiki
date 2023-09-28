## Creating the language folder

In the folder `localization` there is a folder `i18n` and in this folder a folder must be created for the new language to be created. The folder name must be named after a language code. For each language a language code is defined, in GalaxySlicer this code must follow `ISO 639-1`.

A list of `ISO 639-1` language codes can be found at the following link: [ISO 639-1 Language Codes List](https://www.w3schools.com/tags/ref_language_codes.asp)



## Creating the translation files

To create the translation files, you need to run the script. This script creates all the files automatically. You open the console of the operating system and change to the folder of the GalaxySlicer source code and enter the following command:

> Windows

`run_gettext.bat --full`

> macOS

`run_gettext.sh --full`

After the script has run, you will find in the folder of the language. The new language to be added and translated is a `.po` file. This file is called `GalaxySlicer_{your language}.po`

## Writing the translation

When you open the created file in the language folder, you can enter the translation of the language to be translated under the English translation. When the translation is finished, save the changes in the file.

## Creation of the final translation files

To finalize the translation, you need to run the script again.

You open the console of the operating system and change to the folder of the GalaxySlicer source code and enter the following command:

> Windows

`run_gettext.bat --full`

> macOS

`run_gettext.sh --full`

## Testing the translation

To test the translation, the slicer must be compiled. For more information on compiling the slicer, see the following link: [Compile GalaxySlicer](https://github.com/fr3ak2402/GalaxySlicer/wiki/Compile-GalaxySlicer)