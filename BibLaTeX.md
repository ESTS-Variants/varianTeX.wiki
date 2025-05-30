# BibLaTeX

> [!CAUTION]
> This page is still a work in progress, with notes to self etc.

> [!IMPORTANT]
> From [[varianTeX v3.0.0](https://github.com/ESTS-Variants/varianTeX/releases/tag/v3.0.0)](https://github.com/ESTS-Variants/varianTeX/releases/tag/v3.0.0) onwards (and implemented in practice since [[Variants 17-18](https://github.com/ESTS-Variants/variants_17-18)](https://github.com/ESTS-Variants/variants_17-18)), varianTeX no longer uses [[BibTeX](https://bibtex.eu/)](https://bibtex.eu/) to format its references, but uses [[BibLaTeX](https://tug.ctan.org/info/biblatex-cheatsheet/biblatex-cheatsheet.pdf)](https://tug.ctan.org/info/biblatex-cheatsheet/biblatex-cheatsheet.pdf) instead. 
> Both formats are saved with the `.bib` extension, and are not necessarily mutually exclusive. 
> However, while our LaTeX template still accepts BibTeX data (which remains backwards compatible), its use should be avoided from varianTeX 3.0.0 onwards, because many of the useful solutions to bibliography issues are possible with BibLaTeX only. 
> BibLaTeX references are more precise, and allow us to reproduce our slight variation on the Chicago Manual of Style’s author-date system more accurately and with less effort.
> Switching to BibLaTeX also allowed us to stop designing and maintaining our own `.bst` style (which was forever causing errors), and to remove a series of makeshift solutions to formatting issues from our instructions. 

> [!WARNiNG]
> To be able to use BibLaTeX, you need to select a compatible LaTeX compiler. 
> We use `LuaLaTeX` for this. If you are using Overleaf and want to do the same: find your project, then go to `Menu > Settings > Compiler`, and select `LuaLaTeX` there. 

Switching from BibTeX to BibLaTeX gave us access to more precise bibliographical tags, and to resolve some issues with the references. 

As a first point of reference on how to use BibLaTeX, in the `.bib` file, as well as in the LaTeX commands in the text, check out the [BibLaTeX Cheat sheet]( https://tug.ctan.org/info/biblatex-cheatsheet/biblatex-cheatsheet.pdf).
More specialized uses and solutions are described below.

## Dates
### Forthcoming publications
To add publications as ‘forthcoming’ in the bibliography, use:
`pubstate = {forthcoming}` in the BibLaTeX.

### Including Original Dates
Using BibLaTeX has made it possible to print both the date of the original publication and the specific edition in the reference and bibliography by using the following in the biblatex file:
```
date = {2024},
origdate = {0000},
options = {cmsdate=both},

```
This will visualise both the original’s and edition’s dates correctly, both in the in-text reference, and in the bibliography.

### Date ranges
Date ranges in BibLaTeX should be entered with a `/` (following the ISO8601 standard). 
For example: 
`date = {1974/1975},`
Wil output:
`1974-75`

## Authors and Editors
### Referring to groups as authors or editors 

To add a group of people to the `author` or `editor` field in a reference, you can treat the whole group as a ‘first name’ by surrounding it with additional `author = {{curly brackets}}`

When the group is considered a collective of ‘editors’, and you need to address them as such (i.e. in the plural), you can force this in BibLaTeX by setting the `editortype` to `{editors}`. 

That is why, for example, the following reference:
```
@online{tei_consortium_history_2023,
	title = {History},
	titleaddon = {Paris: {TEI} Consortium, hosted by Huma-Num},
	editor = {{{TEI} Consortium}},
    editortype = {editors},
	date = {2023},
	url = {https://tei-c.org/about/history},
    urldate = {2023-06-30},
```

Outputs as: 
> TEI Consortium. 2023. “History.” Paris: TEI Consortium, hosted by Huma-Num. Accessed June 30, 2023. https://tei-c.org/about/history

==(From: Deicke 2024 in V17-18).==

## Referencing sources without a normal citation

> [!NOTE]
> Sometimes authors reference a work by naming the title and/or publication year, rather than by using a citation or parenthesis that requires a normal reference. 
> In these cases, we need to find another way to reference them with a BibLaTeX command, to make sure they are mentioned in the bibliography.
> We can do this by generating the title or date of the source in the text through a BibLaTeX command.

### Generating the source’s date

==SOME TESTING NEEDED==

- check if `pandoc` generates dates based on `\cite*{}`!
- Check if LaTeX generates date ranges with `\cite*{}
  - If so, recommend `\cite*{}` in all cases
  - If not, use `\citeyear{}` as much as possible, and `\citedate{}` when necessary (e.g. date ranges), keeping in mind that `pandoc` will miss these later on

==current recommendations==
### `\{citeyear}` and date ranges
If you need to cite the parenthesized year in the text (to make the reference show up in the bibliography, but the source’s year is actually a range of years, `\citeyear{}` will only cite the start year. Use `\citedate{}` instead. 

So for a reference like:
```
@book{jarry_oeuvres_1972,
	location = {Paris},
	title = {Oeuvres complètes},
	publisher = {Gallimard},
	author = {Jarry, Alfred},
	editor = {Arrivé, Michel and Bordillon, Henri},
	date = {1972/1988},
	note = {With the collaboration of Patrick Besnier and Bernard Le Doze. 3 vols},
}
```

`\citeyear{jarry_oeuvres_1972}` will output:
(1972)

While `\citedate{jarry_oeuvres_1972)` will output:
(1972–88)

**!!** use this sparingly! `\citedate{}` is not recognised by `pandoc`, and does not output a reference! Neither in-text, nor in the bibliography!

For next time: look into using `\cite*` instead. Read somewhere that that might work.

## `\citetitle{}`
`pandoc` also has an issue with `\citetitle{}` (not just `\citedate{}`, see above). So check for the command and make sure not text is missing. ==Use case in Robinson 2024.==

## Known problems with fixes
### Use of the word ‘and’ in BibLaTeX tags
> !CAUTION
> When `publisher = {}` contains `and`, this is changed into a `/`. 
> For example: `publisher = {Chapman and Hall}` becomes: `Chapman / Hall` in the Bibliography. 
> This can be fixed by surrounding the `and` with `{curly brackets}`, like so: `publisher = {Chapman {and}} Hall}` 

### Missing information in parenthesised reference because of repeated information

> [!CAUTION]
> Sometimes, BibLaTeX automatically skips `author-date` (e.g. only printing the page number) because it comes from the same source as the previous reference. 
> This is great when both references are close together, but sometimes they are further apart (perhaps even belonging to a previous section). 
> This can be fixed by using the `\mancite` command. 

For example, the default behaviour is as follows: 
`This ``is a quote’’ \parencite[1]{dillen_variantex_2024}, and ``this quote comes from the same source'' \parencite[2]{dillen_variantex_2024}.`

Which would output as:
> This “is a quote” (Dillen 2024, 1), and “this quote comes from the same source” (2).

To stop this behaviour, you can use:
`This ``is a quote’’ \parencite[1]{dillen_variantex_2024}, and ``this quote comes from the same source'' \mancite\parencite[2]{dillen_variantex_2024}.`

Which would output as:
> This “is a quote” (Dillen 2024, 1), and “this quote comes from the same source” (Dillen 2024, 2).




#service/journals/variants/docs/pipeline/citations/BibLaTeX