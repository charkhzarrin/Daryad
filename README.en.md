<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/hero-dark.svg">
  <img src="docs/images/hero-light.svg" width="100%" alt="Sticky notes on a wall with everyday messages in Persian: buy bread, dinner is in the fridge, call when you arrive, do not forget to smile. The green one in front says Daryad">
</picture></p>

# Daryad font

On Thursday, 9 July 2026, we lost our friend Darya. At the gathering we held for Darya, Sima had written something in Darya’s memory on a sticky note. I had never seen Sima’s handwriting before, and I found it really interesting. These things coming together gave me the idea of making a typeface in that same style, in memory of Darya.

Now that handwriting is a typeface. You can write Persian, Arabic and English with it. It is free, and you can use it wherever you like.

I am grateful to the friends and loved ones who were with me along the way: to Sima, for the lovely handwriting and for the help with the handwritten test pages; to Hamideh, who suggested the name “Daryad”; to Samira, who kept everything moving; and to Edwin, for the expert advice that made the typeface better.

**Morteza Charkhzarrin**

A free handwriting typeface for Persian: nine weights, a variable font, and a Latin half drawn with the same pen.

A hand never writes a letter the same way twice, and a typeface has to. The letters of Daryad come from Sima’s handwriting. Every form of every letter was measured each time it came up, then drawn once, from the mean of them all. What is left is the handwriting without its accidents: steady enough for a page of a thousand words, and still plainly written by a person.

<p>
  <a href="https://github.com/charkhzarrin/Daryad/releases/latest/download/Daryad-Regular.ttf"><img src="docs/images/button-regular-en.svg" height="36" alt="Download Regular"></a>
  <a href="https://github.com/charkhzarrin/Daryad/releases/latest/download/Daryad.zip"><img src="docs/images/button-all-en.svg" height="36" alt="Download all weights"></a>
  <a href="https://github.com/charkhzarrin/Daryad/releases/latest"><img src="docs/images/button-page-en.svg" height="36" alt="Download page"></a>
</p>

[Which file?](#download) · [Install](#install) · [Questions](#faq) · [What has changed](CHANGELOG.en.md) · [This page in Persian](README.md)

[Weights](#weights) · [Dots and kashida](#dots) · [On a website](#web) · [Languages](#languages) · [Features](#features) · [How it was drawn](#drawn) · [Licence](#licence)

| At a glance | |
|---|---|
| Weights | nine, from Thin (100) to Black (900) |
| Variable font | three axes: weight, the shape of the dots, and kashida |
| Characters | 1,113, with Persian, Arabic and Latin figures |
| Languages | Persian and others in the Arabic script, and most of Europe's |
| Formats | TTF, OTF, WOFF2 and a variable font |
| Licence | free for any use, commercial too ([SIL OFL 1.1](OFL.txt)) |

The samples on the pictures are labelled in Persian; the tables below them say what each one shows.

## <a id="weights"></a>Nine weights

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/weights-dark.svg">
  <img src="docs/images/weights-light.svg" width="100%" alt="One line in each of the nine weights, from Thin to Black">
</picture></p>

## <a id="text"></a>In text

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/text-dark.svg">
  <img src="docs/images/text-light.svg" width="100%" alt="A few lines about handwriting, in Persian, at three sizes">
</picture></p>

It suits notes, cards, titles, packaging and texts that should sound like a person. Longer text can be set in it, too.

| Where | Advice |
|---|---|
| Text on a screen | 16 pixels and up |
| Smaller text | the dots as [a line or by themselves](#dots), which are clearer at small sizes |
| Line height | 1.6 times the size; browsers and most programs read it from the font |
| Titles | the bold weights, or a little [kashida](#dots) |

## <a id="download"></a>Download

If you do not know which file you need, take [all weights](https://github.com/charkhzarrin/Daryad/releases/latest/download/Daryad.zip): a zip with the nine weights, enough for most uses. [Regular](https://github.com/charkhzarrin/Daryad/releases/latest/download/Daryad-Regular.ttf) is a single font file, with nothing to unpack. Both links, like the buttons at the top, always give the latest release.

Everything else is on the [download page](../../releases/latest), under Assets. Every font is there as a file of its own: `Daryad-Bold.ttf` is the bold weight, `Daryad-Variable.ttf` the variable font. For a website the `webfonts` folder of the complete zip is better, since it has the style sheets beside the fonts. That zip has the version in its name, like `Daryad-1.121.zip`, and these folders inside:

| Folder | For |
|---|---|
| [`ttf`](fonts/ttf) | Windows, macOS and Linux, one file for each weight |
| `fanum` | PowerPoint, Excel and others that should show 0–9 as ۰–۹: *Daryad FaNum*, a family of its own that can be installed beside Daryad |
| [`variable`](fonts/variable) | programs that know variable fonts: every weight in one file, with axes for [dots and kashida](#dots) |
| `otf` | Adobe programs, if they ask for it |
| [`webfonts`](fonts/webfonts) | websites, WOFF2 and a style sheet |

`fanum` and `otf` are not in the repository, only on the download page. Install one of `ttf`, `otf` and `variable`, not more: all three have the same name.

## <a id="install"></a>Install

If you have an earlier version, remove it first, or programs may go on using it. Afterwards close the programs that are open and start them again.

| System | What to do |
|---|---|
| Windows | select the files, right-click and choose *Install for all users* |
| macOS | open the files and choose *Install* in Font Book |
| Linux | put the files in `~/.local/share/fonts` and run `fc-cache -f` |

**In Word** Persian text has a font of its own. Open *Font* (Ctrl+D), choose Daryad under *Complex scripts* as well, and turn on *Kerning for fonts* on the *Advanced* tab. Regular and Bold are the family Daryad; the other weights are listed by name, like Daryad Light or Daryad Medium.

**In InDesign and Illustrator** change the composer first, in the menu of the Paragraph panel: *Adobe World-Ready Paragraph Composer* in InDesign, *Middle Eastern Single-line Composer* in Illustrator. Set the leading to 160% yourself, since their automatic leading is not read from the font.

## <a id="dots"></a>Dots and kashida

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/axes-dark.svg">
  <img src="docs/images/axes-light.svg" width="100%" alt="The three ways to write two and three dots, and a line drawn out further and further">
</picture></p>

The variable font has three axes. Programs that know variable fonts show each as a slider.

| Axis | Tag | Range | Default | What it does |
|---|---|---|---|---|
| Weight | `wght` | 100 to 900 | 400 | any weight between Thin and Black, not only the nine |
| Dots | `DOTS` | 0, 1 or 2 | 0 | the shape of two and three dots |
| Kashida | `KSHD` | 0 to 100 | 0 | draws the joins and the bowls out along the line, for titles |

| Dots | What you see |
|---|---|
| `DOTS` 0 | the hand's own sign: an open loop for three dots, a dash for two. The other files have only this one |
| `DOTS` 1 | three dots as a line with a tick, which stays clear in small text |
| `DOTS` 2 | every dot by itself |

```css
.small { font-variation-settings: "DOTS" 1; }
.title { font-variation-settings: "KSHD" 60; }
```

## <a id="web"></a>On a website

Copy [`webfonts`](fonts/webfonts) to your site and link one of its two style sheets.

| File | For | Size of the font |
|---|---|---|
| `daryad-fa.css` | pages in Persian, Arabic and English: the variable font without the letters of other languages | 260 KB |
| `daryad.css` | all languages, and each weight as a single file too, under the name `Daryad Static` | 460 KB |

```html
<link rel="stylesheet" href="/webfonts/daryad-fa.css">
```

```css
body  { font-family: Daryad, sans-serif; }       /* line-height: normal is 1.6 */
h1    { font-weight: 850; }                      /* any weight from 100 to 900 */
.date { font-feature-settings: "ss01"; }         /* 1405 is shown as ۱۴۰۵ */
```

Until the font has loaded, text is shown in the next font of the list (`font-display: swap`). Mark Persian pages with `lang="fa"`, so that ك and ٤٥٦ typed with an Arabic keyboard are shown in their Persian forms.

## <a id="harakat"></a>Harakat

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/harakat-dark.svg">
  <img src="docs/images/harakat-light.svg" width="100%" alt="A verse of Rudaki with all its vowel signs, and the signs by themselves">
</picture></p>

Every vowel sign has its own place on every letter, and moves aside for a tall neighbour, for the bar of a ک, for dots and for other signs. In this hand two dots are a flat dash, so a fatha is kept short, steep and about a pen's width away from them.

## <a id="languages"></a>Languages

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/languages-dark.svg">
  <img src="docs/images/languages-light.svg" width="100%" alt="The first article of the Universal Declaration of Human Rights in twelve languages">
</picture></p>

| Script | Languages |
|---|---|
| Arabic | Persian, Arabic, Urdu, Pashto, Sindhi, Uyghur |
| Latin | the languages of western, central and northern Europe, the Baltic languages, Romanian and Turkish, and the letters that transliterate Persian and Arabic (ā ḍ ḥ ṣ ṭ ẓ ʾ ʿ) |

In Google's terms: Arabic Core and Plus, Latin Kernel, Core and Plus.

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/characters-dark.svg">
  <img src="docs/images/characters-light.svg" width="100%" alt="The letters, figures and signs of Persian and of the Latin half">
</picture></p>

## <a id="features"></a>OpenType features

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/features-dark.svg">
  <img src="docs/images/features-light.svg" width="100%" alt="What is typed (in the middle), and what it becomes when a feature is turned on (on the left)">
</picture></p>

Adobe programs turn them on in the OpenType panel, a style sheet with `font-feature-settings`.

| Tag | What it does |
|---|---|
| `ss01` | figures typed as 0–9 are shown as Persian ones |
| `ss02` | figures typed as 0–9 are shown as Arabic ones |
| `ss03` | لا as one stroke that crosses itself, instead of two upright strokes joined by a bowl |
| `tnum` | figures of one width, for tables: Persian, Arabic and Latin |
| `frac` | fractions |
| `sups` `subs` `ordn` | superiors, inferiors, ordinals (1ª 2º) |
| `locl` | in text marked as Persian, ٤٥٦ ك ى typed with an Arabic keyboard are shown as ۴۵۶ ک ی; in Romanian text Ş Ţ are shown as Ș Ț |
| `calt` `kern` `mark` `mkmk` | always on: dots and bars that step aside for a neighbour, even white, harakat in their place |

## <a id="faq"></a>Questions

**May I use it commercially?** Yes: for logos, packaging, books, websites, programs and films. You need not ask, or name anybody. See the [licence](#licence).

**Why are my figures Latin?** Because they were typed as 0–9. Turn on `ss01`, or install Daryad FaNum if the program has no such setting.

**Why does Persian text in Word not change?** The font was changed for Latin text only. Set it [under *Complex scripts*](#install) too.

**I installed a new version and nothing changed. Why?** The old one is still there. Remove all files of Daryad, close the program and install the new ones. The version stands in the description of the font.

**Where are the separate dots and the kashida in Word?** Only the variable font has them, and Word does not know its axes.

**Is there an italic?** No. If a program slants the text, it does so by itself.

**Does it work in Google Docs?** No: Google Docs offers the fonts of Google Fonts only, and Daryad is not one of them.

### What is not there yet

Vietnamese and most African languages are missing, and Urdu gets the Persian shapes of ۴ ۶ ۷. The fonts are not hinted: fine on screens of today, softer at small sizes on Windows with an old screen. They have been tested with HarfBuzz and CoreText, the text engines of browsers and of macOS, and their axes in Illustrator. If you see something wrong in any program, [tell me](../../issues/new/choose).

## <a id="drawn"></a>How it was drawn

This is Sima’s handwriting, on the right of each picture, and the same text in Daryad on the left. Click a picture to see it larger.

<p align="center">
  <a href="docs/images/sima-4-light.webp?raw=true"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/sima-4-dark.webp"><img src="docs/images/sima-4-light.webp" width="42.3%" alt="A short poem in Sima’s handwriting, signed, beside the same text in Daryad"></picture></a>
  <a href="docs/images/sima-3-light.webp?raw=true"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/sima-3-dark.webp"><img src="docs/images/sima-3-light.webp" width="55.7%" alt="Test sentences in Sima’s handwriting, beside the same text in Daryad"></picture></a>
</p>

<p align="center">
  <a href="docs/images/sima-1-light.webp?raw=true"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/sima-1-dark.webp"><img src="docs/images/sima-1-light.webp" width="50.1%" alt="Test sentences in Sima’s handwriting, beside the same text in Daryad"></picture></a>
  <a href="docs/images/sima-2-light.webp?raw=true"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/sima-2-dark.webp"><img src="docs/images/sima-2-light.webp" width="47.9%" alt="Test sentences in Sima’s handwriting, beside the same text in Daryad"></picture></a>
</p>

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/line-dark.svg">
  <img src="docs/images/line-light.svg" width="100%" alt="The same word at three weights, with the path of the pen drawn inside the letters">
</picture></p>

A letter here is not an outline but the path of a pen: the orange line above. The paths were read off scans of the handwriting, letter by letter, and brought to the parts that letters share, one bowl, one tooth, one height. An elliptical nib then draws them, a third heavier down than across, as the ballpoint did.

A weight is another nib on the same path. That is why the nine weights and everything between them agree: nothing was drawn twice.

Then came the letters that could be taken for another in a line of text: the ـهـ, the د, the bars of ک, the dots. They were drawn anew, on the same shared parts.

The dots were the hard part. They hang above and below the line, bump into the letter next door, and a broad pen leaves them no room. Rules of thumb get most of them right. What was left over was looked for in some 38,000 real words, and put right in just that spot.

## <a id="contributing"></a>Contributing

The most useful thing you can send is a word that looks wrong. [Open an issue](../../issues/new/choose) with the word, the program you saw it in and a picture; English is fine.

## <a id="thanks"></a>Thanks

Daryad is made with free tools: [fontTools](https://github.com/fonttools/fonttools) and [ufo2ft](https://github.com/googlefonts/ufo2ft) for the files, [HarfBuzz](https://github.com/harfbuzz/harfbuzz) for setting text, [Skia](https://github.com/fonttools/skia-pathops) for the shapes, [NumPy](https://numpy.org) and [SciPy](https://scipy.org) for the sums, and the [OpenType Sanitizer](https://github.com/khaledhosny/ots) for testing.

Thanks also to [Anthropic](https://www.anthropic.com). Claude helped to finish the typeface.

## <a id="licence"></a>Licence

Daryad is free, for any use, also in things you sell: it is under the [SIL Open Font License 1.1](OFL.txt). You may pass it on under the same licence, with its text; the fonts alone may not be sold.
