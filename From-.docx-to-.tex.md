## Install Pandoc

To transform `.docx` submissions into `.tex` files, we use the command line tool [pandoc](https://pandoc.org). This tool provides a first round of automated, simple transformations (such as transforming text formatting into the right LaTeX commands, such as \emph{} for italics). Download this open source tool from [the official pandoc website](https://pandoc.org), and follow the installation instructions.

## Transformation commands

In the terminal, `cd` to the directory that contains the revised paper, and enter: 

```
pandoc -o [OUTPUT].tex [INPUT].docx

```
For example:

```
pandoc -o martinez.tex V14_Martinez_final.docx
```

**NOTE:** Pandoc can't deal with Microsoft's proprietary document format. If the contribution is saved as `.doc`, open it and save it as `.docx` first. 