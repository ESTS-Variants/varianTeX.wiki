After adding compatible `.tex` files to your LaTeX project, referencing them in your `main.tex` file, and recompiling your PDF document, you will likely want to fix some formatting issues. The following methods can be used to make the contribution conform to the layout of the Variants journal. 


## Fix all unrecognized \(sub)sections

If the author didnt use Heading templates, (sub)section titles will just be treated as formatting. They still need to be manually changed into `\section{}`, `\subsection{}`, etc. where appropriate. Don't forget the asterix if sections have no section numbers (e.g. `\section*{TITLE}`. 

## Change m-dashes

All dashes should be `---`. 

**Find:**
`-- ` 

**Replace:** 
`--- ` 

**NOTE:** Make sure to include the whitespace at the end of both _Find_ and _Replace_.

## Change all URLs

**Find:**
`\s?\\url{([\w:/.\-\?]*)}\s?`

**Replace:** 
`href{$1}{$1}`

### NOTE:
If any `URL` has an underscore in it, this will cause an error in the _second_ `{$1}` after the replace. Go to the places where Overleaf throws an error, and place an escape character `\` before all underscores in this part of the link. 

### NOTE: 
When links are too long, they will keep going beyond the text margin. Also in the second `{$1}`, add whitespace where necessary to break the link in the layout.

## Lessons Learned

1. Some symbols (incl. `\smile` and `\cup` are considered as mathematical symbols, and should be placed on a line that is surrounded by `$`-signs -- or LaTeX will throw an error. For an example, see **Subacius** in _Variants 15_.