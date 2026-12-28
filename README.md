# Flashcards

(Yet another) Flashcard plugin for KOReader.

This plugin can:

- Add flashcards manually 
- Edit them
- Review them like a [Leitner box](https://en.wikipedia.org/wiki/Leitner_system)
- Automatically import .txt files with flashcards on the ```koreader``` folder [^1] [^3]
- Enable a background for the review screen.

To download:

- Please click the green ```Code``` button at the right corner and then click on Download ZIP
- Uncompress the file.
- Rename it to ```flashcardViewer.koplugin``` or whatever folder name you want as long as it ends on ```*.koplugin```
- Move it to your ```koreader/plugins``` folder
- Start KOReader and click on the Tools menu. You should find a menu called ```Flashcard Utilities``` on the second page.
- Enjoy!

This plugin would not be possible without [FourierTransformer's ```ftcsv```](https://github.com/FourierTransformer/ftcsv) and the KOReader community.

Why is the plugin like this?
It is loosely based on [this web comic](https://ncase.me/remember/) by nicky case

[^1]: The txt file should follow some rules, this is: 1) That the file is called "import.txt", 2) That there's 3 fields: one that corresponds to the ```back```, another for the ```box``` value and another for the ```front``` [^2], and 3) That they are in the correct order separated by commas: ```back,box,front``` (this is because of ```ftcsv.lua``` organizing fields in alphabetical order).

[^2]: It is recommended for ```box``` to always be 1

[^3]: [Just save yourself some trouble.](https://github.com/runixlad/flashcard-tools/tree/main)
