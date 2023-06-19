# Features

## Total counts within the text

### Length

### Word count and additional

The **WordCounter™** application is able to parse the total number of words within your text.

Additionally, several other niche (but still important) statistics are calculated:

- :de: List most popularly used words in the text :small_orange_diamond: 
- :de: Calculate the average length of words in the text :small_orange_diamond: 
- :us: Unique words in the text :small_blue_diamond:

### Sentences and document statistics

- Longest sentence (words) :small_orange_diamond:
- Shortest sentence (words) :small_orange_diamond:
- Average sentence (words) :small_orange_diamond:

... docs

- Lines (count) :small_orange_diamond:
- Paragraphs (count) :small_orange_diamond:
- Pages (count) :small_orange_diamond:

### Symbols (+punctuation)

The **WordCounter™** application is able to parse the total number of symbols within your text.

Java has no pre-defined list of symbols, as technically, all ASCII characters are symbols. As a sort of crude workaround, the developers have personally analyzed the full extended ASCII (256) character table, and determined for themselves what they constitute as a symbol or punctuation mark. This is not completely accurate, however, as the concept is up to individual interpretation. There is limited support for mathematical and other-locale character symbols.

[View the full list of defined symbols and punctuation marks](https://github.com/ST10257002/MP-WordCounter/wiki/List-of-symbols)

## Human cognition statistics

The **WordCounter™** application is able to calculate human cognition statistics.

- Human reading time :small_blue_diamond:
- Human verbal reading time :small_blue_diamond:
- Human handwriting time :small_blue_diamond:

#### Time to read

The average reading speed calculation was sourced from the [infusion](infusion.media/content-marketing/how-to-calculate-reading-time/) website.

1. Calculate the total word count
2. Divide that number by the desired words per-minute.[^1]
3. Times the decimal points by 0.60 to calculate seconds.

_Example:_

783 words + 200 wpm = 3.915 (3min) <br>
**seconds:** 0.915 × 0.60 = 0.549 (54sec) <br>
**result:** 3min 54sec

### Calculate complexity

Calculation for the reading level of the text.

## Individual occurrences of characters

***

[^1]: The average reading speed ranges from 180wpm to 230wpm.