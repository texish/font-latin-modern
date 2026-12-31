# Latin Modern

Latin Modern is a form of Computer Modern with many more accented letters, by B. Jackowski and J. M. Nowacki of the GUST e-foundry.

Scripts: Latin.

Styles: Regular, italic, bold, bold italic, slanted, small capitals, and small capitals italic.

Letters for small type are cut wider and sturdier, and those for large type finer: regular for 5, 6, 7, 8, 9, 10, 12 and 17 points, bold for 5 to 10 and 12, italic for 7 to 10 and 12, slanted for 8, 9, 10, 12 and 17. Text is set in the one for its size, over the same sizes as in LaTeX. The other styles have one cut.

`fonts/` also has Latin Modern Sans and Latin Modern Mono, which texish brings itself, as `lmsans` and `lmmono`.

The files of Latin Modern Roman, but for those of small capitals, are of version 2.007, from `Latin_Modern-otf-2_007-31_03_2026.zip` of the GUST e-foundry; those of small capitals, Sans and Mono are of version 2.004. None is changed.

Add it to a project:

    texish add lmroman

and name it in the document:

    \setmainfont{Latin Modern Roman}

The license is the GUST Font License. Its text is in `LICENSE` and beside the fonts.
