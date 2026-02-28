After adding compatible `.tex` files to your LaTeX project, referencing them in your `main.tex` file, and recompiling your PDF document, you will likely want to fix some formatting issues. 
The following methods can be used to make the contribution conform to the layout of the Variants journal. 

## Fix all unrecognized \(sub)sections

If the author didn't use Heading templates, (sub)section titles will just be treated as formatting. 
They still need to be manually changed into `\section{}`, `\subsection{}`, etc. where appropriate. Don't forget the asterix if sections have no section numbers (e.g., `\section*{Title}`). 

As a rule, (sub)section headings basically look like a regular sentence, but without the full stop. You can use \emph{} to italicise parts (e.g., titles of works), and you can use capital letters to start proper names etc., but otherwise words are not capitalised. For example:
```
\section{Main aspects of Fernando Pessoa's poetics}
```
(see [Defenu 2024](https://github.com/ESTS-Variants/variants_17-18/blob/7048c1385451fbd200dbf2afaa9babe779ee874b/essays/defenu.tex#L88))

## Change em-dashes

When authors want to use dashes to break up their sentences, use a single em-dash character (`—`), surrounded by spaces. 
Do not use double or triple dashes — be they hyphens (`-`) or en-dashes (`–`). 
Combinations of these may look the same in different fonts (and it will be difficult to distinguish them here, on GitHub), but they behave differently in PDF compilation, pandoc conversion, and HTML representation. 

> [!NOTE]
> We currently have no correct examples in our LaTeX repositories, because the issue was only discovered at a very late stage in the production pipeline of V17-18, and needed to be fixed in the styled Word files instead). 

For example, format the text as follows:

```
I want to explore the possibilities — and limitations — of collective genetic critical projects here.
```

(corrected version of a phrase in [Wiens 2024](https://github.com/ESTS-Variants/variants_17-18/blob/7048c1385451fbd200dbf2afaa9babe779ee874b/essays/wiens.tex))

To type an em-dash:

- on MacOS, press: `Option`+`Shift`+`-`
- on Windows, use an [Alt Code](https://en.wikipedia.org/wiki/Alt_code): `Alt`+`0151`

## Multilingual support
> [!TIP]
> It is useful to mark other-language text as such, for automatic lay-outing purposes. Since syllabification rules are langauge-dependent, marking other-language text as such in your `.tex` files will make sure that LaTeX automatically hyphenates words correctly at the end of the line where necessary, regardless of the language they were written in.

varianTeX uses [`\usepackage{poliglossia}`](https://github.com/ESTS-Variants/varianTeX/blob/4ac07314a5201c04318ceabc8f88cef42f398003/variantex.sty#L62) to enable multi-language support. While its default language is English, [this can be changed](https://github.com/ESTS-Variants/varianTeX/blob/4ac07314a5201c04318ceabc8f88cef42f398003/variantex.sty#L64)). Other languages than the default language need to be declared in [the style file](https://github.com/ESTS-Variants/varianTeX/blob/4ac07314a5201c04318ceabc8f88cef42f398003/variantex.sty#L62), using the`\setotherlanguages{}` command. Once this has been achieved, text written in any of the declared non-default languages can be marked as such by using `\textLANGUAGE{}` (where `LANGUAGE` is replaced by the name of the language).

For example, in V19, `italian` and `russian` were declared as other languages:

```
\setotherlanguages{italian, russian}
```

Which enables us to mark relevant text as Italian with `\textitalian{}`:

```
particularly in \textitalian{\emph{{[}Il ballo delle Baccanti I{]}} ``così la [danza] insegnarono le Grazie a
Proserpina Euridice e Galatea''} {[}so the Graces taught Pro\-serpina, Euridice and Galatea to dance{]}
```

(From: [Vagata 2025](https://github.com/ESTS-Variants/variants_19/blob/5afae487204094a81d50ca957169371405dddb5c/essays/vagata.tex#L1068C17-L1071C54))

### To use languages with other scripts

For texts that use languages written in different scripts, extra steps need to be taken in order for LaTeX to be able to access the right fonts for the characters used. varianTeX already has some fonts set up [in the style file](https://github.com/ESTS-Variants/varianTeX/blob/4ac07314a5201c04318ceabc8f88cef42f398003/variantex.sty#L75C1-L78C78) that would just need to be uncommented to allow you to use `\textarabic{}`, `\textcyrillic{}`, and `\texthindi{}` respectively. More scripts may be added later as use cases arise. 

> [!WARNING}
> Overleaf will flag that BibLaTeX does not support these languages and will report a 'warning' when they are used. That is why they are commented out of the style file by default. While I have not yet found a way to resolve this issue, so far the warning seems inconsequential, and can be ignored.

## Some useful text formatting commands

- `\sout{}` renders text as <del>struck out</del>. Peer reviewed full papers in _Variants_ start with a few words in small caps.
- `\textsc{}` renders text in '[small caps](https://en.wikipedia.org/wiki/Small_caps)'. 
- `\textit{}` renders text in _italics_.
- `\textbf{}` renders text in **bold**.
- `\underline{}` <u>underlines</u> text.
- `\textsuperscript{}` renderst text in <sup>superscript</sup>.
- `\textsubscript{}` renders text in <sub>subscript</sub>.
- `\hspace{1em}` provides a horizontal space of `1em` in size. Adjust the number to provide make the space longer or shorter.
- `\ldots` should be used to write three consecutive dots, as in an ellipsis. For example, `[\ldots]` becomes `[...]`.

