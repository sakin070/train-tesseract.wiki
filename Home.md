# Welcome to the train-tesseract wiki!

Tesseract 4.00 includes a new neural network-based recognition engine that delivers significantly higher accuracy (on document images) than the previous versions, in return for a significant increase in required compute power. On complex languages however, it may actually be faster than base Tesseract.

Neural networks require significantly more training data and train a lot slower than base Tesseract. For Latin-based languages, the existing model data provided has been trained on about 400000 text lines spanning about 4500 fonts. For other scripts, not so many fonts are available, but they have still been trained on a similar number of text lines. Instead of taking a few minutes to a couple of hours to train, Tesseract 4.00 takes a few days to a couple of weeks. Even with all these new training data, you might find it inadequate for your particular problem, and therefore you are here wanting to retrain it.

## Setup required for training 

Additional Libraries Required

`sudo apt-get install libicu-dev libpango1.0-dev libcairo2-dev`

Once the above additional libraries have been installed, run the following from the Tesseract source directory:

`./configure`

if you plan to run in docker (or do not require graphics):

./configure --disable-graphics

If you have the required dependencies to train your output should look like:

`checking for pkg-config... [some valid path]`

`checking for lept >= 1.74... yes`

`checking for libarchive... yes`

`checking for icu-uc >= 52.1... yes`

`checking for icu-i18n >= 52.1... yes`

`checking for pango >= 1.22.0... yes`

`checking for cairo... yes`

`[...]`

`Training tools can be built and installed with:`

**If configure does not say the training tools can be built, you still need to add libraries or ensure that pkg-config can find them.**

After configuring, you can attempt to build the training tools:

`make`

`make training`

`sudo make training-install`

It is also useful, but not required, to build ScrollView.jar:

`make ScrollView.jar`

`export SCROLLVIEW_PATH=$PWD/java`

### Data files required

To train for another language, you have to create some data files in the `tessdata` subdirectory, and then crunch these together into a single file, using `combine_tessdata`. The naming convention is `languagecode.file_name` Language codes for released files follow the ISO 639-3 standard, but any string can be used. The files used for English are:
  * `tessdata/eng.config`
  * `tessdata/eng.unicharset`
  * `tessdata/eng.unicharambigs`
  * `tessdata/eng.inttemp`
  * `tessdata/eng.pffmtable`
  * `tessdata/eng.normproto`
  * `tessdata/eng.punc-dawg`
  * `tessdata/eng.word-dawg`
  * `tessdata/eng.number-dawg`
  * `tessdata/eng.freq-dawg`

... and the final crunched file is:
  * `tessdata/eng.traineddata`


## Overview of the Training Process


1. Prepare the training text.
1. Render text to image + box file. (Or create hand-made box files for existing image data.)
1. Make unicharset file. (Can be partially specified, ie created manually).
1. Make a starter traineddata from the unicharset and optional dictionary data.
1. Run tesseract to process image + box file to make training data set.
1. Run training on training data set.
1. Combine data files.

## Prepare the training text




## Requirements for text input files

Text input files (lang.config, lang.unicharambigs, font\_properties, box files, wordlists for dictionaries...) need to meet these criteria:
  * ASCII or UTF-8 encoding without [BOM](http://en.wikipedia.org/wiki/Byte_order_mark)
  * Unix [end-of-line marker](http://en.wikipedia.org/wiki/Newline) ('\n')
  * The last character must be an end of line marker ('\n'). Some text editors will show this as an empty line at the end of file. If you omit this you will get an error message containing `last_char == '\n':Error:Assert failed...`.

## How little can you get away with?

You **must** create `unicharset`, `inttemp`, `normproto`, `pffmtable` using the procedure described below. If you are only trying to recognize a limited range of fonts (like a single font for instance), then a single training page might be enough. The other files do not need to be provided, but will most likely improve accuracy, depending on your application.


## Prepare a text file

The first step is to determine the full character set to be used and prepare a text or word processor file containing a set of examples. The most important points to bear in mind when creating a training file are:

Make sure there are a minimum number of samples of each character. 10 is good, but 5 is OK for rare characters.

There should be more samples of the more frequent characters - at least 20.

Don't make the mistake of grouping all the non-letters together. Make the text more realistic.  
For example:
```
The quick brown fox jumps over the lazy dog. 0123456789 !@#$%^&(),.{}&lt;&gt;/?
```
is terrible! Much better is:
```
The (quick) brown {fox} jumps! over the $3,456.78 &lt;lazy&gt; #90 dog & duck/goose, as 12.5% of E-mail from aspammer@website.com is spam?
```
This gives the text-line finding code a much better chance of getting sensible baseline metrics for the special characters.


Prepare a UTF-8 text file (`training_text.txt`) containing your training text according to the above specification.

Obtain truetype/opentype font files for the fonts that you wish to recognize.
