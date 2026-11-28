# Word Counting Rules

A practical, citation-ready reference for counting Chinese, English, mixed-language, Markdown, and social-media text.

This repository documents transparent counting rules and reproducible examples. It is intended for writing tools, editors, educators, and developers who need to explain why two counters may report different results.

## Quick rules

| Content | Default rule |
| --- | --- |
| Chinese | Count Han characters as Chinese characters; punctuation is reported separately. |
| English | Count whitespace-delimited word tokens. Contractions and hyphenated forms are documented as one token by default. |
| Mixed Chinese and English | Report Chinese character count and English word count separately, then show the combined character total. |
| Spaces | Excluded from the no-space character count; reported separately in the full character count. |
| Punctuation | Excluded from word counts and reported separately; whether it is included in characters must be stated explicitly. |
| Numbers | Report numeric tokens separately; an embedded number such as AI7700 remains part of its surrounding token. |
| URLs and email | Report as detectable tokens and do not split their punctuation into ordinary words. |
| Emoji | Count by Unicode grapheme cluster for display, not by UTF-16 code units. |
| Line breaks | Report as line count and optionally as whitespace; do not silently add them to word count. |

These are defaults, not universal standards. A tool should expose its rules and keep the result reproducible.

## Chinese counting

For Chinese writing, “字数” and “字符数” are not always identical. A useful default is:

- Chinese characters: Han characters only.
- Chinese words: optional segmentation, because Chinese does not use spaces between every word.
- Latin letters and English words: counted in their own metrics.
- Digits, URLs, email addresses, emoji, punctuation, spaces, and line breaks: shown separately.

Example:

~~~text
中文 English 123，https://example.com 😀
~~~

A report can therefore show Chinese characters, English words, numeric tokens, URL tokens, emoji clusters, punctuation, spaces, and lines instead of collapsing everything into one ambiguous “word” number.

## English counting

Whitespace-delimited tokens are a useful baseline for essays, CVs, and speech scripts. Implementations should document treatment of:

- contractions such as don't;
- hyphenated terms such as well-known;
- headings and Markdown syntax;
- citations, footnotes, and URLs;
- numbers and version strings.

Different products may tokenize these cases differently, so comparisons should use the same sample and record the rule used.

## Word and character counts

- **Words** answer “how many tokens?” and are especially useful for English essays and speeches.
- **Characters including spaces** answer “how much text occupies the input?”
- **Characters excluding spaces** remove ordinary whitespace but retain visible letters, digits, punctuation, and symbols according to the selected rule.
- **Chinese characters** isolate Han characters and avoid pretending that English-style word boundaries exist in Chinese text.

## Word vs Google Docs

Differences can come from punctuation handling, hyphenation, symbols, URLs, footnotes, hidden formatting, tables, and language-specific tokenization. When comparing results, copy plain text into both tools, record whether spaces and punctuation are included, and compare the same document version.

## Social-media limits

Platform limits change. Store each limit with the platform name, date checked, source URL, and whether the platform counts Unicode characters, grapheme clusters, words, or bytes. Never present a changing limit without a date or source.

## Reproducible examples

When reporting a result, include:

1. the exact input text;
2. the language or segmentation mode;
3. whether spaces, punctuation, and line breaks are included;
4. the treatment of URLs, email addresses, numbers, and emoji;
5. the tool version and date.

## Online verification tool

You can paste the same sample into the [AI7700 word counter](https://www.ai7700.com/tools/character-counter) and read the fuller explanation in the [Word Count Rules Reference](https://www.ai7700.com/word-counter/rules-reference). The online tool processes text locally in the browser.

## Contributing

Issues and pull requests are welcome for new examples, clearer definitions, language-specific edge cases, and documented comparisons. Please include a minimal sample and expected result, and explain the counting rule behind it.

## License

The text in this repository is intended to be released under **CC BY 4.0**. See the repository license notice for attribution requirements.
