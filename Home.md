# Welcome to the train-tesseract wiki!

Tesseract 4.00 includes a new neural network-based recognition engine that delivers significantly higher accuracy (on document images) than the previous versions, in return for a significant increase in required compute power. On complex languages however, it may actually be faster than base Tesseract.

Neural networks require significantly more training data and train a lot slower than base Tesseract. For Latin-based languages, the existing model data provided has been trained on about 400000 text lines spanning about 4500 fonts. For other scripts, not so many fonts are available, but they have still been trained on a similar number of text lines. Instead of taking a few minutes to a couple of hours to train, Tesseract 4.00 takes a few days to a couple of weeks. Even with all these new training data, you might find it inadequate for your particular problem, and therefore you are here wanting to retrain it.

Setup required for training 


## Overview of the Training Process


1. Prepare the training text.
1. Render text to image + box file. (Or create hand-made box files for existing image data.)
1. Make unicharset file. (Can be partially specified, ie created manually).
1. Make a starter traineddata from the unicharset and optional dictionary data.
1. Run tesseract to process image + box file to make training data set.
1. Run training on training data set.
1. Combine data files.

