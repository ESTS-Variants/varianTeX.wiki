> [!NOTE] 
> This page collects some more issues that are useful to know about, but don't surface all that often.

## Lessons Learned

Some symbols (incl. `\smile` and `\cup` are considered as mathematical symbols, and should be placed on a line that is surrounded by `$`-signs -- or LaTeX will throw an error. 
For an example, see [**Subacius** in _Variants 15-16_](https://github.com/ESTS-Variants/variants_15-16/blob/306c23539f61aad9396f29dc5a5ba43e6ff2060c/essays/subacius.tex#L217-L225): 

```
\begin{center}
$\cup - \cup - \cup \| \cup - \cup - \cup$

$\cup - \cup - \cup \| \cup - \cup - \cup$

$\cup - \cup - \cup \| \cup - \cup - \cup$

$\cup - \cup - \cup \| \cup - \cup - \cup$
\end{center}
```