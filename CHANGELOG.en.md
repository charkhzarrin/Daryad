# Changelog

[فارسی](CHANGELOG.md)

If a change below does not show in a program, an older copy of the font is still installed: the version stands in the description of the font.

## Daryad 1.121 (2026-12-31)

No letter has changed. The address and the licence written in the fonts are new, and "Daryad" and «دریاد» are now Reserved Font Names of the SIL Open Font License.

## Daryad 1.120 (2026-12-29)

Text with a لا in it changes its look and may change its line breaks. In all other text a dot sits a little elsewhere here and there, mostly in the heavy weights.

**Better**

- لا is again the plain one of 1.100, two upright strokes joined by a bowl, which is easier to read.

**New**

- `ss03`, *Crossed lam-alef*: the لا of 1.110, one stroke that crosses itself, for who asks for it.

## Daryad 1.110 (2026-12-26)

Three more letters are easier to read. Text set with 1.100 may change its line breaks.

**Better**

- The bar of a ک or گ has one slope wherever the letter stands in the word, so the two of «کمک» match. Only where the letter before is tall or carries three dots, as in «فکر», «شکر» and «مژگان», does it stand up, to leave that letter free.
- لا is one stroke that crosses itself, with a loop at its foot.
- م has a larger, rounder eye at the end of a word and alone, too.
- The bar of a ک or گ is written short less often, and in the heaviest weights ٹ ڈ ڑ have more room in Urdu words.

## Daryad 1.100 (2026-12-24)

The corrections in this version are about being read: the hand stays, and gives way where a letter or its dots could be taken for something else. Text set with 1.000 changes its look, its line breaks and its line height.

**New**

- The variable font has two axes besides weight. `DOTS` steps between three ways to write two and three dots: 0 is the hand's open loop, which all fonts have by themselves, 1 a line with a tick, the clearest in small text, 2 every dot by itself. `KSHD` (kashida) draws the letters out along the line, from 0 to 100.
- Its file is now called `Daryad[DOTS,KSHD,wght].ttf`.

**Better**

- Three dots are an open, lower loop instead of a closed balloon, two dots a short and level dash: two of them side by side (ییـ) no longer run into each other.
- ک and گ that begin a piece have a belly, their bars are steeper and as heavy as the stem, and after ش, ث and another ک the join before them is drawn out, so that dots and bars keep apart.
- ا and ل are 14% taller in every form.
- د closes its angle, the medial ـهـ is two eyes crossed on the line instead of a loop on a stem, a lone ه is no longer an egg, م has a larger eye.
- ج چ ح خ at the end of a word have a rounder, roomier bowl, with smaller dots inside چ; a lone ی sinks into the line and is never taller than ا.
- Dots and bars keep clear of the next letter in words where they touched it, «اثرگذار» and «آتشکده» at nearly every weight and, in the heaviest one, some 140 more of the 30,000 most frequent Persian words.
- Automatic line height is 160% of the size.
- The stylistic sets have their names, *Persian figures* and *Arabic figures*, in the OTF files too, where Adobe's programs look for them.
- The files are a third smaller.

## Daryad 1.000 (2026-12-23)

The first release.

- Nine weights, from Thin to Black, and a variable font with everything between them.
- 1,113 characters: Persian, Arabic, Urdu, Pashto, Sindhi and Uyghur, most European languages written in Latin letters, and the letters that transliterate Persian and Arabic.
- Currencies, arrows and mathematical signs.
- Figures of one width for tables, raised, lowered and in fractions, and stylistic sets that show 0–9 as Persian or Arabic figures.
- *Daryad FaNum*, the same fonts with Persian figures for 0–9, for programs that cannot turn on a stylistic set.
- Web fonts with style sheets, among them a small one for pages in Persian and Arabic.
