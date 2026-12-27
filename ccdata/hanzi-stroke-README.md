# hanzi-stroke-data

Stroke-order data for the Chinese characters used in the language-learning app Harupio (하루피오).

## Source

`graphics.txt` in this folder is a subset of `graphics.txt` from **Make Me a Hanzi**
(https://github.com/skishore/makemeahanzi), which is derived from the fonts
Arphic PL KaitiM GB and Arphic PL UKai and distributed under the **Arphic Public License**
(see `ARPHICPL.TXT`, included unaltered).

## What was changed (Arphic Public License, section 2a)

- 2026-10-07: kept only the lines for the 1,764 characters that appear in the app's Chinese
  material (simplified and traditional). Each kept line is copied **byte for byte**; no stroke,
  median or other value was altered. Lines are sorted by character.
- The app embeds this file gzip-compressed and base64-encoded (`src/data/zh/05-stroke.part`),
  produced by `tools/zh/make_strokes.py`.
- 2026-10-10: widened the selection to the characters of the level vocabulary the app then had as well — 3,509 characters in total. The lines themselves are still copied unchanged.
- 2026-10-14: that level vocabulary was replaced by the app's own level words (jieba frequency list + AI judgement), so the selection was recomputed from the app's Chinese material: 2,861 characters in total. The lines themselves are still copied unchanged.
- 2026-10-18: the travel-scene sentences were expanded; the selection was recomputed from the original graphics.txt and 20 characters were added: 2,881 characters in total. The lines themselves are still copied unchanged.
- 2026-10-19: the pronunciation (pinyin) course was expanded; the selection was recomputed from the original graphics.txt and 10 characters were added: 2,891 characters in total. The lines themselves are still copied unchanged.
- 2026-10-21: part of the sentence course was rewritten; the 11 new characters were taken from the original graphics.txt and added, and no earlier line was removed: 2,902 characters in total. The lines themselves are still copied unchanged.
- 2026-11-04: the everyday-life scene sentences (300) were added; the 33 new characters were taken from the original graphics.txt and added, and no earlier line was removed: 2,935 characters in total. The lines themselves are still copied unchanged.
- 2026-11-09: the everyday-life scene sentences for steps 7–9 (150) were added; the 20 new characters were taken from the original graphics.txt and added, and no earlier line was removed: 2,955 characters in total (揹 is not in the source and has no stroke data). The lines themselves are still copied unchanged.
- 2026-11-16: example sentences of four level words were cleared and some example sentences were rewritten (content-safety review); the selection was recomputed from the original graphics.txt: 2,957 characters. The lines themselves are unchanged.
- 2026-11-17: a new level-word example sentence (压迫 · 坐姿) needed one more character (姿); the selection was recomputed from the original graphics.txt and earlier lines were kept: 2,958 characters. The lines themselves are unchanged.
- 2026-11-17 (later): the note on Taiwan readings in the app now names its source dictionary, which needed three more characters (灣 · 編 · 辭); the selection was recomputed from the original graphics.txt and earlier lines were kept: 2,961 characters in total. The lines themselves are still copied unchanged.
- 2026-12-03: new Chinese sentences and screen text (first-steps and everyday-life material) needed 12 more characters (側 傳 厢 抖 搐 築 籤 臟 藍 詢 諮 釦); the 12 lines were taken from the original graphics.txt and added, and no earlier line was removed: 2,973 characters in total. The lines themselves are still copied unchanged.
- 2026-12-07: a writing-check rule for Chinese (words in which a character is not counted as casual speech) needed 2 more characters (棒 绒); the 2 lines were taken from the original graphics.txt and added, and no earlier line was removed: 2,975 characters in total. The lines themselves are still copied unchanged.
- 2026-12-23: rewritten Chinese example sentences and Taiwan wording needed 2 more characters (帳 盔); the 2 lines were taken from the original graphics.txt and added, and no earlier line was removed: 2,977 characters in total. The lines themselves are still copied unchanged.
- 2026-12-26: Taiwan wording in the traditional text (人工智慧 · 智慧型手機) needed 1 more character (慧); the line was taken from the original graphics.txt and added, and no earlier line was removed: 2,978 characters in total. The lines themselves are still copied unchanged.

## License

This modified data is distributed under the Arphic Public License, the same terms under which
the original was received. You may copy, modify and redistribute it under those terms.
There is NO WARRANTY; see `ARPHICPL.TXT`.
