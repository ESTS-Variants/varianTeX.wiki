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

