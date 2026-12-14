# Kanji Review

Use `kanji-review.csv` as a sortable study sheet or import source.

The file contains 813 unique kanji: 79 N5, 166 N4, 367 N3, and 201 additional WaniKani kanji through level 20. JLPT groups use KANJIDIC2's level classifications. WaniKani coverage uses the source dataset's level metadata and includes 686 kanji through level 20.

JLPT has published no fixed kanji lists since its 2010 redesign. Published N5–N3 lists are study estimates, and counts differ by source. This sheet uses one consistent classification so you can review it without duplicates.

Columns include JLPT level, WaniKani level, meaning, on'yomi, kun'yomi, an example word and reading, a Japanese sentence, and its English translation. On'yomi appear in katakana; kun'yomi appear in hiragana. A period marks okurigana boundaries, as in `た.べる`.

The iteration mark `々` appears as a WaniKani item, but is not a kanji and has no conventional on'yomi or kun'yomi, so it is not included.

## Sources

- Kanji readings and meanings: [KANJIDIC2](https://www.edrdg.org/wiki/index.php/KANJIDIC_Project).
- JLPT classifications, example words, and sentences: [bagustris/kanji-data](https://github.com/bagustris/kanji-data), based on KANJIDIC2, JMdict, and Tanaka Corpus.
- WaniKani levels: `wk_level` metadata in [bagustris/kanji-data](https://github.com/bagustris/kanji-data), snapshot dated 2026-09-08.
- Full upstream attribution and license details: [`CREDITS.md`](CREDITS.md).

The derived data is distributed under CC BY-SA 4.0, consistent with its upstream source.
