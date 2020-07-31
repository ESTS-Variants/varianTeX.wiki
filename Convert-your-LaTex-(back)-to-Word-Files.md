## Why convert your LaTeX (back) to Word Files?
Since moving to [OpenEdition](https://journals.openedition.org) for the publication of [Variants](https://journals.openedition.org/variants/) (issues 12/13 and up), our journal exists in three parallel forms: a web-version (e.g. that of [Variants 14](https://journals.openedition.org/variants/497)), an ePub version (e.g. [this version of the same issue](https://journals.openedition.org/variants/epub/497)), and a PDF version (currently only for individual articles, like this PDF of [Martinez et al. 2019](https://journals.openedition.org/variants/pdf/1070)). For _Variants_, we use a PDF-first workflow. This means that in practice, we first like to prepare everything in LaTeX (using this template), trying to make it look perfect in the resulting PDF. Then, we use that fine-tuned LaTeX file as a base text to produce the files that OpenEdition's publication platform requires for its web and ePub versions. At the moment, OpenEdition's platform can only process documents that are saved in the `.doc` format (using very specific Word Styles), or in the `.xml` format (following a specific TEI-XML stylesheet). In the future, it is our goal to automatically transform our LaTeX into `XML` using the command line tool [LaTeXML](https://dlmf.nist.gov/LaTeXML/), and then to write an `XSLT` stylesheet to transform the result into a valid TEI-XML document. But since we do not have such an XSLT stylesheet yet, we have to work with the `.doc` format to upload the journal's articles at the moment.

For Issues 12/13 and 14, these `.doc` files were prepared in parallel to the `.tex` files. But this workflow produced too much extra work, because any time a small change was made in one document, that same change had to be made in the parallel document. From Issue 15 onwards, we therefore tried to _chain_ these steps in our workflow: to use the finished, proofread text of the LaTeX project as a basis for the `.doc` files we needed to upload to the OpenEdition platform. If you are in a similar situation, or have any other reason to turn your VariantX LaTeX files into Word documents (e.g. because your publisher only accepts Word files, and no PDFs), you can follow these steps to produce the same result, using the open source command line tool [pandoc](https://pandoc.org) to manage the transformation.

## Step 1: Prepare the `.tex` files for transformation
Pandoc doesn't work well with complex documents like our LaTeX project (where the `main.tex` file includes a bunch of articles), nor with all the custom environments we designed (for papers, reviews, etc.). Such customisation are great for producing nice looking PDF documents, but include a lot of redundant information for the online versions (that don't need headers, footers, etc.). So we have to simplify our articles a little before we can use pandoc to transform them into Word files. 

## Step 2: Move/copy your files to the root of your LaTeX project
It's the easiest if the files you're transforming are all in the root of your LaTeX project. So if your articles are in subfolders (such as `/essays/` or `/reviews/`), move or copy them into the root of your project first. 

## Step 3: Simplify the preamble
The VariantX template uses a lot of custom classes and environments, that pandoc has trouble with. To solve these issues, we will simplify the preamble of our documents, and switch custom commands for more mainstream alternatives. In short, we will make the following changes:
1. Get rid of the short forms for contribution metadata (`\shortcontribution{}` and `\shortcontributor{}`).
2. Turn the long forms into mainstream alternatives (`\title{}` and `\author{}`)
3. Declare that we are using the {article} document class (rather than KOMA-script's `scrbook` document class)
4. Include all the necessary commands and packages, should pandoc need them (e.g. to construct `\longtable{}`s). 
5. Make sure the author and title are also printed in the new Word document by running the `\maketitle` command inside the {document} environment

We do this by changing the preamble from something like this:
```
\contributor{Merisa Martinez, Wout Dillen, Elli Bleeker, Anna-Maria Sichani, \mbox{and Aodhán Kelly}}
\contribution{Refining our Conceptions of
Access in Digital Scholarly Editing: Reflections on a Qualitative Survey
on Inclusive Design and Dissemination.}
\shortcontributor{Merisa Martinez et al.}
\shortcontribution{Refining our Conceptions of
Access}
```

into this:
```
\documentclass{article}
\include{preamble/all}
\author{Merisa Martinez, Wout Dillen, Elli Bleeker, Anna-Maria Sichani, \mbox{and Aodhán Kelly}}
\title{Refining our Conceptions of
Access in Digital Scholarly Editing: Reflections on a Qualitative Survey
on Inclusive Design and Dissemination.}
```

And exchanging the contribution's custom environment (such as {paper} or {review}) into {document} instead. So this:

```
\begin{paper}

[...]

\end{paper}
```

Will turn into this:
```
\begin{document}
\maketitle

[...]

\end{document}
```

## Step 4: execute the transformation command

Now, we should be ready to use pandoc to transform the `.tex` file into a `.docx` file. In the command line, `cd` into the root of your LaTeX folder, that now contains the adapted `.tex` files, and enter the following command (exchanging `martinez` with the name of the relevant document):

```
pandoc martinez.tex -o martinez.docx
```

**NOTE**
If you are using BibTeX to manage your references, pandoc will not find the bibliography file you've referenced in the `\bibliography{}` command. You can make this work by adding the path to the relevant `.bib` file into the transformation command as such:

```
pandoc martinez.tex -o --bibliography=references/martinez.bib martinez.docx
```
