# Latin Modern

Latin Modern is the Computer Modern of Donald E. Knuth, with many more accented letters, made by the GUST e-foundry for the TeX users groups: B. Jackowski and J. M. Nowacki, and for the math B. Jackowski, P. Strzelczyk and P. Pianowski.

Scripts: Latin; the math font has the signs of formulas.

| Folder | Styles | Version | In texish |
|---|---|---|---|
| `fonts/LatinModernRoman` | Regular, Italic, Bold, Bold Italic, Slanted; Caps upright and oblique | 2.007; the caps 2.004 | `lmroman` |
| `fonts/LatinModernMono` | Regular, Italic, Bold (light), Bold Oblique (light) | 2.004 | `lmroman`, its mono style |
| `fonts/LatinModernSans` | Regular, Oblique, Bold, Bold Oblique | 2.004 | `lmroman`, its sans style |
| `fonts/LatinModernMath` | Regular | 1.959, changed | `lmmath` |

## Where it is from

The faces of version 2.007 are from [GUST](https://www.gust.org.pl/projects/e-foundry/latin-modern), those of version 2.004 from [CTAN](https://ctan.org/pkg/lm), and the math font from [GUST](https://www.gust.org.pl/projects/e-foundry/lm-math).

The text fonts are the unmodified files of their makers. **The math font is not**: `LatinModernMath-SMaFL.otf` is Latin Modern Math 1.959 with one change, made for texish. Its table of characters (`cmap`) gives a code in the private use area, from U+E000, to each of the 716 glyphs that are a size or a part of a growing sign and had none. Nothing else is changed, and those who made the font have no part in it. They are collected here for [texish](https://github.com/texish/texish).

## In texish

    {\typeface{lmroman} …}

It comes with texish.

## License

Latin Modern is under the GUST Font License, which is the LaTeX Project Public License with a request about the names of derived fonts. The text is in `LICENSE`, and beside the fonts in each folder.
