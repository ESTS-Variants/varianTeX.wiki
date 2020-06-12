In the terminal, `cd` to the directory that contains the revised paper, and enter: 

```
pandoc -o [OUTPUT].tex [INPUT].docx

```
For example:

```
pandoc -o baillot.tex V15_BaillotBusch_04_acceptedchanges.docx
```

**NOTE:** Pandoc can't deal with Microsoft's proprietary document format. If the contribution is saved as `.doc`, open it and save it as `.docx` first. 