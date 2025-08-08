# Tunic Script Changelog

## 1.2.2 - Thursday, 7th of August 2025

Made a pdf file explaining the script's glyphs, as well as how to read.

Since I believe the font should be able to take IPA as direct input (except for things like stress marks '), I made some modification to [Tunic_Script.fea](Tunic_Script.fea):
- Following X-SAMPA, ʃ is now inputted with "S" instead of "sh".
- Changed pairing and separated the LetterToGlyph lookup table into two so that the following diphthongs can directly be used as input:
    - ʊr
    - ɑr
    - ɔr
    - ɪr
    - ɛr
    - eɪ
    - aɪ
    - ɔɪ
    - aʊ
    - oʊ


## 1.2.1 – Friday, 16th of August 2024

Fixed yet another problem with y (/j/) being unusable. Probably because y→j→ʒ.
I decided to follow [X-SAMPA](https://en.wikipedia.org/wiki/X-SAMPA) nomenclature and use Z→ʒ.

Fixed the vowel-consonant pairs not pairing if they were in sequence. I added a second lookup to add the circle.

## 1.2 – Friday, 16th of August 2024

Added:
- ʌ  (same glyph as ə)
- ʊr (same glyph as ɚ)
- ɝ  (same glyph as ɚ)
- ɑ  (same glyph as ɔ)

Fixed the bottom part of the ʊ glyph.
Increased the punctuation to glyph kerning from 44 to 92 so that the question mark isn't in contact with a following glyph.


## 1.1.1 – Thursday, 15th of August 2024

Fixed the /j/ glyph being in "y" instead of "j".
The confusion comes from the fact that typing "j" outputs "ʒ" but typing "y" outputs "j".


## 1.1 – Thursday, 15th of August 2024

Added some punctuation:
- period .
- comma ,
- colon :
- semicolon ;
- hyphen -
- exclam !
- question ?

## 1.0 – Monday, 12th of August 2024

First release working as intended.
Typing a vowel-consonant pair now prepends the "°".


## 0.3 – Sunday, 11th of August 2024

Vowel-consonant pairs work, but only by prepending "°" manually, otherwise an infinite stacking of the glyphs would occur (infinite loops are not fun).


## 0.2 – Saturday, 10th of August 2024

Consonant-vowel pairs now work.



## 0.1 – Saturday, 10th of August 2024

First version.
All individual glyphs work, but don't pair up.
