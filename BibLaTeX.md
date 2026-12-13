# BibLaTeX

> [!IMPORTANT]
> From [varianTeX v3.0.0](https://github.com/ESTS-Variants/varianTeX/releases/tag/v3.0.0) onwards (and implemented in practice since [Variants 17-18](https://github.com/ESTS-Variants/variants_17-18), varianTeX no longer uses [BibTeX](https://bibtex.eu/) to format its references, but uses [BibLaTeX](https://tug.ctan.org/info/biblatex-cheatsheet/biblatex-cheatsheet.pdf) instead. 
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

> [!NOTE]
> This only works when the bibliography includes the date range `date` field; it *does not work* if the date (range) is recorded in the deprecated `year` field. In most cases, when the is date range is not properly visualised, `year` still needs to be changed into `date`. Also note that, similarly, `\citeyear{}` will not work correctly with a date range (instead only rendering the startyear), and should be replaced by `citrate{}` to render the correct range.

## Authors and Editors
### Author names with complex (sur)names.
To make sure that author names with surname prepositions sort correctly (and place the preposition in the right position in the reference), you can enclose the full surname (or first name where relevant) in extra `{`curly brackets`}`.

For example: instead of `author = {de Biasi, Pierre-Marc}`, write: `author = {{de Biasi}, Pierre-Marc}`. See:

```
@article{biasi_what_1996,
	title = {What is a Literary Draft? Toward a Functional Typology of Genetic Documentation},
	doi = {10.2307/2930337},
	shorttitle = {What is a Literary Draft?},
	pages = {26--58},
	volume = {89},
	journaltitle = {Yale French Studies},
	author = {{de Biasi}, Pierre-Marc},
        translator = {Ingrid Wassenaar},
	date = {1996},
}
```
Will sort under `D` (rather than `B`). (From: [Frost 2025](https://github.com/ESTS-Variants/variants_19/blob/5afae487204094a81d50ca957169371405dddb5c/references/frost.bib#L307C1-L317C2))


### Referring to groups as authors or editors 

To add a group of people to the `author` or `editor` field in a reference, you can also treat the whole group as a ‘first name’ by surrounding in extra `{`curly brackets`}`.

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

(From [Deicke 2024](https://github.com/ESTS-Variants/variants_17-18/blob/7048c1385451fbd200dbf2afaa9babe779ee874b/references/deicke.bib#L158-L166))

## Referencing sources without a normal citation

> [!NOTE]
> Sometimes authors reference a work by naming the title and/or publication year, rather than by using a citation or parenthesis that requires a normal reference. 
> In these cases, we need to find another way to reference them with a BibLaTeX command, to make sure they are mentioned in the bibliography.
> We can do this by generating the title or date of the source in the text through a BibLaTeX command.

### Generate the source’s date with `\citedate{}`
Usually, it's possible to use either `\citeyear{}` or `\citedate{}`, but we prefer the latter, because it also generates date ranges correctly where relevant (which `\citeyear{}` does not). 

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
> (1972)

While `\citedate{jarry_oeuvres_1972)` will output:
> (1972–88)


### Generate titles with `\citetitle{}`
You can generate a source's title through `\citetitle{}`. For example, in [Frost 2025]https://github.com/ESTS-Variants/variants_19/blob/5afae487204094a81d50ca957169371405dddb5c/essays/frost.tex#L788(): 
```
in \citetitle{breton_magnetic_2020} (1920).
```

outputs as: 
> in _The Magnetic Fields_ (1920).


## Referencing online content
### Referencing open access journals, book chapters, monographs, edited volumes, etc.
Wherever possible, a permanent link to an authoritative open access version of referenced sources should be added to their BibLaTeX entry.  In many cases, especially recent academic literature will have a DOI associated with it, which can serve as such a link. If no DOI is available, other permalinks are acceptable too (and preferred to not including a link at all). 

#### Referencing content _with_ a DOI
When a reference has a DOI, the source's **identifier** should be added in the `doi` field in the `.bib` file. This identifier is basically everything after `https://doi.org/`.

```
@article{consalvo2017a,
  author = {Consalvo, Mia},
  date = {2017},
  title = {When Paratexts Become Texts: De-Centering the Game as Text},
  volume = {34},
  pages = {177--83},
  doi = {10.1080/15295036.2017.1304648},
  journal = {Critical Studies in Media Communication},
  number = {2}
}
```

Will output:
> Consalvo, Mia. 2017. “When Paratexts Become Texts: De-Centering the Game as Text.” Critical Studies in Media Communication 34 (2): 177–83. [https://doi.org/10.1080/15295036.2017.1304648.](https://doi.org/10.1080/15295036.2017.1304648)

(From: [Jones 2025](https://github.com/ESTS-Variants/variants_19/blob/5afae487204094a81d50ca957169371405dddb5c/references/jones.bib#L1C1-L10C2))

>[!NOTE]
When we include a DOI, we do not need to include an `urldate`.

#### Referencing content _without_ a DOI
When the referenced source does not have a DOI, but it **does** have another type of permalink, we can add that instead. 

For example:
```
@article{boyer_ricchezze_1965,
    title = {Le ricchezze artistiche della Toscana e l'occupazione Francese del 1799},
    volume = {123},
    url = {https://www.jstor.org/stable/26252376},
    pages = {80--93},
    number = {1},
    journaltitle = {Archivio Storico Italiano},
    author = {Boyer, Ferdinand},
    urldate = {2025-05-04},
    date = {1965},
}
```

Will output:
> Boyer, Ferdinand. 1965. “Le ricchezze artistiche della Toscana e l’occupazione Francese del 1799.” Archivio Storico Italiano 123 (1): 80–93. Accessed May 4, 2025. [https://www.jstor.org/stable/26252376.](https://www.jstor.org/stable/26252376)

>[!NOTE] 
> When the permalink is a regular `url` (not: a `doi`), we **do** require a `urldate` to record the time the link was last checked.

### Referencing websites
#### When to add a webpage to the bibliography
When authors reference a general website, a link to the homepage (in parenthesis in the text, or with more context in a footnote) suffices, and the web page does not need to be included in the references. For example, to refer to the Beckett Digital Manuscript Project in general (e.g. as an example of a Digital Scholarly Edition), it would be enough to just include the following in the text:

```
like, for example, the Beckett Digital Manuscript Project (\url{www.beckettarchive.org}). 
```

Conversely, when authors reference a specific web page, to describe its contents or layout, or quote from the web page in question, the reference needs to be included in the essay's bibliography (and hence: `.bib` file). In this case, we try to archive the web page using [the Wayback Machine](https://web.archive.org), and add the archive link and date to the reference (see below). If this fails (e.g. because the page keeps failing to archive), a `url` and 'urldate' date can suffice instead. 

#### Archiving web pages with the Wayback Machine
The easiest thing to do is to visit [the Wayback Machine](https://web.archive.org), enter the URL, and see if it has been archived recently. If it has, the application will show a calendar where you can hover over a highlighted date to reveal one or more timestamps. Click on a relevant time stamp, and it will load the archived page. 

If the page has not yet been archived, or you suspect the latest archived version to be too old, it is also possible to archive the web page yourself. To do so, it's best to install an Internet Archive extension in your preferred web browser. Extensions for Chrome, Firefox, and Safari can be found [on the Wayback Machine homepage](https://web.archive.org). This extension should allow you to 'Save Page Now', display the 'calendar' of archived pages, etc.

#### Adding the archived pages to the reference
Once you arrive at the archived page in the Wayback Machine, you can add it to the .bib reference using the `addendum` field, using the following formula: 
```
url      = {[BASEURL]},
addendum  = {\href{[ARCHIVE-URL]}{Archived using the Wayback Machine on [MONTH] [DAY], [YEAR]}},
```
Where: 
- BASEURL = the regular URL used for visiting the web page
- ARCHIVE-URL = the archived URL, usually starting with `https://web.archive.org/web/`. You can find this URL in the URL-field of your browser when you visit the archived page.

For example: 
```
@Online{Mooney_2011_DIMEV3000,
  date        = {2011/},
  editor      = {Mooney, Linne R. and Mosser, Daniel W. and Solopova, Elizabeth and others},
  title       = {{DIMEV} 3000},
  url         = {https://www.dimev.net/record.php?recID=3000},
  titleaddon  = {The {DIMEV}: An Open-Access, Digital Edition of the \emph{Index of Middle English Verse}},
  addendum  = {\href{https://web.archive.org/web/20210515195925/https://www.dimev.net/record.php?recID=3000}{Archived using the Wayback Machine on August 23, 2025}},
}
```

Will output the reference:
> Mooney, Linne R., Daniel W. Mosser, Elizabeth Solopova, et al., eds. 2011b–. “DIMEV 3000.” The DIMEV: An Open-Access, Digital Edition of the Index of Middle English Verse. [Archived using the Wayback Machine on August 23, 2025.](https://web.archive.org/web/20210515195925/https://www.dimev.net/record.php?recID=3000) [https://www.dimev.net/record.php?recID=3000.](https://www.dimev.net/record.php?recID=3000)

(From: [Sargent 2025](https://github.com/ESTS-Variants/variants_19/blob/5afae487204094a81d50ca957169371405dddb5c/references/sargent.bib#L613-L620))

> [!NOTE]
> By archiving the web page and recording the archival date, readers can always return to the web page in its current state (or, at least: as much as the Wayback Machine was able to archive), even if that page is updated or changed in any way, or even removed from the internet. This is a much more future-proof way of making the referenced content available for validating in the long term. Note also that doing so effectively makes the `urldate` field redundant, and no longer needs to be recorded in the reference.

## Referencing (BA, MA, PhD) theses
To specify the type of thesis that is referenced, the values in the `@thesis` `type` field follows a controlled vocabulary. Specifically:
- `type = {bathesis},` for a Bachelor's thesis;
- `type = {mathesis},` for a Master's thesis; and
- `type = {phdthesis},` for a PhD dissertation.

Please use this controlled vocabulary, because it is what generates the thesis type text in the full reference in the bibliography. For example: 

```
@thesis{pustarfi_reflection_2018,
	title = {A Reflection of Desire: The Collaborative Relationship of Marcel Moore and Claude Cahun},
	institution = {University of Arizona},
	type = {mathesis},
	author = {Pustarfi, Erin},
	date = {2018},
}
```

Will output: 
> Pustarfi, Erin. 2018. “A Reflection of Desire: The Collaborative Relationship of Marcel Moore and Claude Cahun.” Master’s thesis, University of Arizona.

(From: [Frost 2025](https://github.com/ESTS-Variants/variants_19/blob/5afae487204094a81d50ca957169371405dddb5c/references/frost.bib#L42-L48))

## Deleting irrelevant fields
The following fields should be deleted from the `.bib` files, because they do not add anything to the bibliography, or worse: provide unwanted reference content.

```
abstract = {},
isbn = {},
issn = {},
```

## Known problems with fixes
### Use of the word ‘and’ in BibLaTeX tags
> [!CAUTION]
> When `publisher = {}` contains `and`, this is changed into a `/`. 
> For example: `publisher = {Chapman and Hall}` becomes: `Chapman / Hall` in the Bibliography. 
> This can be fixed by surrounding the `and` with `{curly brackets}`, like so: `publisher = {Chapman {and} Hall}` 