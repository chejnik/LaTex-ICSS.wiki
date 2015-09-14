## Dictionary alphabet command

    \dicLetter{a}{letter1} - displays large and small letters to introduce new letter in the dictionary, the second argument {letter1} should be unique including only ASCII information, it servers only PDF bookmarks purpose

## Dictionary entry commands

    \dicEntry[aðalmaður] - headword that appears in headers. No symbols here.
    \dicTerm{aðal··|maður} - headword as it appears in dictionary. Symbols of word devision, endings devision go here.
     \dicIPA{{a}{\textlengthmark}{ð}{a}{l}{m}{a}{ð}{\textscy}{\textsubring{r}}} - phonetic transliteration using TIPA
     \dicPos{m}[13] - wordgroup with optional argument displaying the grammatical category
     \dicFlx{(‑manns, ‑menn)}[2] - inflectional endings with optiional argument displaying grammatical subcategory
     \textbf{1.} - no special command for displaying the markers (1., 2., .., a., b., etc.)
     \dicDirectTranslationCS{hlavní / ústřední postava, lídr, leader} - direct translations (by default set to Czech language)
     \dicExampleIS{aðalmaður í framkvæmdum} - example sentence (by default set to Icelandic language), and arrow appears
     \dicExampleCS{ústřední postava v~realizaci} - example sentence translation (by default set to Czech language), differenct arrow appears


## Second example - including images

    \dicFieldCat{zool.} - field category
    \textit{(l.~{\textLA{Perca fluviatilis}})} - no special command for displaying latin name of the species 
    \dicsymPhoto\ - photo icon placed after the meaning, informs user that image will be displayed
    \dicFigure{ds_image_aborri_0_1.jpg}{Aborri}{Aborri - Karelj, PD} - command for displaying the image (the name of the file, the caption, the index information (Headword - Author, Licence))

    \dicEntry[aborri] \dicTerm{aborr|i} \dicIPA{{a}{\textsubring{b}}{\textlengthmark}{\textopeno}{r}{\textsci}} \dicPos{m}[1] \dicFlx{(‑a, ‑ar)}[1] \dicFieldCat{zool.} \dicDirectTranslationCS{okoun, okoun říční} \textit{(l.~{\textLA{Perca fluviatilis}})}  \dicsymPhoto\ 
    \dicFigure{ds_image_aborri_0_1.jpg}{Aborri}{Aborri - Karelj, PD}

## Remaining commands
    
    \dicSynonym{leið} - shows an arrow that points to other headword in the dictionary
    \dicSynonym*{helsta leið} - starred version of this command wont display the arrow (it means that pointed headword does not exist in the dictionary, no direct link)
    \dicAntonym{útfall} - the same behaviour as \dicSynonym command, display antonyms or headwords to compare
    \dicAntonym*{útfall}
    \dicLink{kona} - shows an arrow, direct link to headword in the dictionary, displayd in different bold font
    


