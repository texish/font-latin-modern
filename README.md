# Latin Modern

Latin Modern is a form of Computer Modern with many more accented letters, by B. Jackowski and J. M. Nowacki of the GUST e-foundry. Latin Modern Math is its font for mathematics, by B. Jackowski, P. Strzelczyk, and P. Pianowski.

| Typeface | Short name | Styles |
|---|---|---|
| Latin Modern Roman | `lmroman` | Regular, italic, bold, bold italic, slanted, small capitals, and small capitals italic |
| Latin Modern Sans | `lmsans` | Regular, italic, bold, and bold italic |
| Latin Modern Mono | `lmmono` | Regular, italic, bold, and bold italic |
| Latin Modern Math | `lmmath` | Regular |

Scripts: Latin, and the symbols of mathematics.

Letters for small type are cut wider and sturdier, and those for large type finer: regular for 5, 6, 7, 8, 9, 10, 12 and 17 points, bold for 5 to 10 and 12, italic for 7 to 10 and 12, slanted for 8, 9, 10, 12 and 17. Text is set in the one for its size, over the same sizes as in LaTeX. The other styles have one cut. Latin Modern Sans is cut for 8, 9, 10, 12 and 17 points, and Latin Modern Mono for 8, 9, 10 and 12.

The files of Latin Modern Roman, but for those of small capitals, are of version 2.007, from `Latin_Modern-otf-2_007-31_03_2026.zip` of the GUST e-foundry; those of small capitals, Sans and Mono are of version 2.004. None is changed.

The file of Latin Modern Math is changed from the published version 1.959: its table of characters gives a code in the private use area to each of 716 glyphs that had none. The file `README.txt` beside the font says more. The makers of the font had no part in the change.

Add all four to a project:

    texish add lmroman

and name the first in the document:

    \setmainfont{Latin Modern Roman}

`\textsf`, `\texttt` and formulas are then in the other three.

The package needs texish 0.0.7. Up to version 1.1.0 it had Latin Modern Roman alone, and Latin Modern Math was the package `lmmath`; a document that names that takes it out of `packages`.

The license is the GUST Font License. Its text is in `LICENSE` and beside the fonts.
