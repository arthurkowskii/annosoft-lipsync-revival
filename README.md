# Annosoft Lipsync Revival

This project aims to revive the Annosoft Lipsync abandonware so modders of games that used this technology can use it again. In my case, this supports the development of the Quake 4: The Awakening Complete Edition mod.

![Lightwave Morph Mixer](4.0/lightwave_morphmixer.jpg)
# Annosoft Lipsync Revival

here are the file used by quake 4:
### .alex
this is a sort of dictionary mapping spelling to pronunciation. quake 4 used :
1. english_lexicon.alex
2. french_lexicon.alex
3. italian_lexicon.alex
4. spanish_lexicon.alex


### .hmm
these are the acoustic models. each model has its specialty :
1. hiq40_20_38male.hmm
2. hiq40_20_38female.hmm
3. hiq40_20_38generic.hmm

### .viseme
maps recognized and generated phonemes to Quake 4 animation frames. viseme is the visible mouth pose show in the documents below.

### .lipsync
final exported file, read by quake 4 at startup


[Watch the lip-sync GUI demonstration](testing_gui.mp4)

![Phonems Demo page 2](docs/phonemsdemo_2004_02_page2.png)

![Phonems Demo page 3](docs/phonemsdemo_2004_02_page3.png)
