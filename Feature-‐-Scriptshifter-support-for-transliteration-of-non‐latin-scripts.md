
In cataloging non-latin script based languages the native script is added for some fields to the record as well as a transliteration of the literal. In Voyager this was done using the tool Transliterator, in BF we developed at tool call Scriptshifter which is an API based tool to transliterate a large range of languages: https://github.com/lcnetdev/scriptshifter

This API is hosted and Marva talked to the API to do transliterations via this button in the interface:

![image](https://github.com/thisismattmiller/marva-quartz/assets/1336458/7058390a-246a-4261-bac5-fc5e4073d1d9)


This opens a mini editor window:

![image](https://github.com/thisismattmiller/marva-quartz/assets/1336458/32994c6b-ad49-44ab-8dcf-a23c5a78f00d)

You select the language you want to use and click the button it talks to the API returns the transliterated string so you can make edits/corrections:
![image](https://github.com/thisismattmiller/marva-quartz/assets/1336458/fa2f9eb5-4d40-4360-8d7d-9cd146cf6fb7)

Click save replaces the string in the field with the value in the mini-editor.


