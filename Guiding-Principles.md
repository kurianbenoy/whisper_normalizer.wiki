This document details the guiding principles behind the whisper-normalizer python package. These help us take decisions and ensure consensus on opinionated changes.

## Be simple

This package is intended to be as simple for end users to use, regardless of how complex things are really under the hood with all the rules.
Users needn't care about all these things and just use it easily. One of the main reason why this package became this much popular is because how simple it is to use, while packages like transformers where making it complex to use.

```
from whisper_normalizer.english import EnglishTextNormalizer

english_normalizer = EnglishTextNormalizer()
english_normalizer("I'm a little teapot, short and stout. Tip me over and pour me out!")
``


## Welcome Changes

- We should support changes on top of original `whisper_normalizer` implementation, if it's helpful for the user
- Support normalizer in as many languages as possible.

