---
# NLP Tokenization Notes

## Key Definitions
- **Corpus:** Collection of text items (e.g., paragraphs, articles).
- **Document:** A unit within a corpus (paragraph, sentence, or article).
- **Token:** Atomic unit from tokenization (sentence, word, or subword).
- **Tokenization:** Splitting text into tokens (e.g., sentences, words).
- **Vocabulary:** Set of unique tokens in the corpus.

## Tokenization Levels
- **Sentence-level:** For classification, summarization, translation. Split on sentence delimiters (., ?, !), handle abbreviations carefully.
- **Word-level:** For language modeling, POS tagging, NER. Simple methods split on whitespace/punctuation; robust methods use libraries for contractions and languages.
- **Subword-level:** (BPE, WordPiece, SentencePiece) Used in transformer models to reduce vocabulary size and handle rare words.

## Tokenization Pipeline
1. Collect corpus (text data).
2. Choose tokenization level (sentence, word, subword).
3. Tokenize using a library (NLTK, spaCy, Hugging Face, SentencePiece).
4. Optionally normalize (lowercase, handle punctuation, map numbers).
5. Build vocabulary (unique tokens) and map tokens to IDs.

## Example
Text: "I like to drink Apple Juice. My friend likes Mango Juice."
- Sentences: 2
- Words: 11 (with duplicates)
- Unique words: 10 (if "like" and "likes" are different)
- Lowercasing/lemmatization reduces unique word count.

## Preprocessing Choices
- Lowercasing: Reduces vocabulary size, may lose proper names.
- Punctuation: Keep for some tasks (sentiment), remove for others (bag-of-words).
- Contractions: Expand ("don't" → "do not") or keep as is.
- Numbers/dates: Normalize if needed (e.g., <NUM>).
- Abbreviations: Use tokenizers that handle them.

## Python Example (NLTK)
```python
from nltk.tokenize import sent_tokenize, word_tokenize
corpus = "I like to drink Apple Juice. My friend likes Mango Juice."
sentences = sent_tokenize(corpus)
words = word_tokenize(corpus)

