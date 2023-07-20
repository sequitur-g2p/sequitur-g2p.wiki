A short collection of notes and pointers for building models with G2P which are not well documented elsewhere.

==Data and format required==
To build a model, you need a file containing words in their normal orthography paired with their pronunciation. One word plus its phonetic representation per line, with a tab character between the normal orthography and the phonetic representation, plus a space character after each phoneme (including a space at the end of the line), for example (using ⇥ to represent the tab character):

:Aigidh⇥a ǵ i
:Albàinich⇥a ʟ ˈ b ē ɲ i ç
:Aoghas⇥Ɯ ~ ə s
:a-réir⇥ə ˈ r ē ð
:abaidh⇥a b i 

The spaces are required so that G2P knows where each phoneme starts and ends. When using IPA (which is possible), this is not a big issue but when using [SAMPA-like systems](https://en.wikipedia.org/wiki/SAMPA) for the phonetic transcriptions, parsing ambiguities may arise.