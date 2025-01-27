> Work in Process: information specifically about how to deal with figures

## GENERAL EXAMPLE OF HOW TO CODE A FIGURE


### Note: Framing images

Automatically `\frame{}` all images:
**Find:** `\\includegraphics(.*)`
**Replace:** `\\frame{\includegraphics$1}`

### Note: References

When using parenthetical references, abbreviate ‘Figure’ to ‘Fig.’:
> `(see Fig. \ref{fig:id})`

When mentioning a figure in text, write the word in full:
> `As Figure \ref{fig:id} clearly demonstrates, […].`
## Footnotes inside figures or tables

Since figures and tables are special environments inside your document environment, they are notoriously difficult to add footnotes to. We found that the most elegant solution to this issue, is to separate the footnote text from the footnote marker (placing the latter *outside* of the table or figure environment), and to temporarily switch to symbols as footnote markers -- to make sure you don't interfere with the numbering of all the regular footnotes. In practice, applied to a table, this solution looks as follows:

```
\renewcommand*{\thefootnote}{\fnsymbol{footnote}}

\begin{table}[h!]
\begin{tabular}{c|c|c}

1a & 1b & 1c\footnotemark[1] \\
\midrule
2a & 2b & 2c\footnotemark[2] \\
  
\end{tabular}
\end{table}

\footnotetext[1]{a footnote to cell 1c}
\footnotetext[2]{a footnote to cell 2c}
\renewcommand*{\thefootnote}{\arabic{footnote}} 
```

Here, the first `\renewcommand{}` switches the footnote mark to symbols, the second one reverts it back to numbers.

## Visualizing complex tabular translations from figures
```
\begin{quote}
\begin{center}

\begin{tabular}{p{.45\textwidth} p{.25\textwidth}}
	original up-left  & original up-right \\ 
	original low-left & \\
\end{tabular}    
\end{center}

\begin{center}
\begin{equation*}
	\left[\begin{tabular}{p{.45\textwidth} p{.25\textwidth}}
   		\text{translation up-left} & \text{translation up-right} \\
    	\text{translation low-left} \\
	\end{tabular}\right]
\end{equation*}

\end{center}
\begin{flushright}
(Fig. \ref{fig:identifier})
\end{flushright}
\end{quote}
```

```
    \frame{\includegraphics[width=\textwidth]{media/defenu2.png}}
    \begin{center}
    \begin{tabular}{p{.80\textwidth}}
        \hspace{4.5em} \textsubscript{alma} \\
        E \sout{ha} minha é aquella luz que não mais haverá \\
        \hspace{13em} nos candelabros\ldots{} \\
    \end{tabular}
    \end{center}
    
    \begin{center}
    \begin{equation*}
	\left[\begin{tabular}{p{.80\textwidth}}
   		\text{\hspace{4em}\textsubscript{my soul}} \\
        \text{And \sout{mine} is the light that will never be again} \\
        \text{\hspace{12em}in the candelabrums\ldots{}} \\
	\end{tabular}\right]
    \end{equation*}
    \end{center}

\subfigure[Line 39]{
    \centering\small
    \hspace{\textwidth}
    \label{fig:defenu2a}
}
```

