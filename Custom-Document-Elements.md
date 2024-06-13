A number of custom elements have been designed for the Camp 100 Document Template as this makes the documents look more visually interesting than the standard LaTeX document.

## Front Page
A front page has been developed using TikZ which inserts coloured bars at the top of the page, the title and other relevant text in the middle then the Woodcraft Folk and Camp 100 logos at the bottom of the page.

The front page is generated using the custom command `\makedocumenttitlepage`, with all the information provided in the preamble using the `\documentsetup` command.

## Back Page
A back page has been developed using TikZ which inserts coloured bars at the top of the page, then a series of information containing boxes at the bottom of the page. The boxes contain some basic information about Camp 100 and Woodcraft Folk as well as social media links for both. At the very bottom of the page is a box which contains some information about the build of the document including the filename which has been compiled, the version and the compile time. 

The back page is generated using the custom command `\makedocumentbackpage`, with all the information provided in the preamble using the `\documentsetup` command.

### Callouts
Callouts have been developed to be used to emphasise content to the reader of the document, three different colours have been made available which use shades of the Camp 100 orange, red and green colours. They are inserted as follows, where `color` is substituted for either `green`, `orange`, or `red`:
```latex
\begin{callout-color}{callout title}
callout content
\end{callout-color}
```

## Internal Links
Due to the desire to apply non-standard styling to links, a command has been developed to be used where an internal link is required. The command will apply the desired styling then pass the content of the link to the `\hyperref` command for that to insert the actual link. The `\internallink` command is used as follows:
```latex
\internallink{sec:link-to}{link text}
\internallink{fig:link-to}{link text (Figure \ref*{fig:link-to})}
```
NB. references within the link text section should be un-linked (ie use the `\ref*{}` command).

## Tables
Tables should be defined using `tabular` environments, which are encased in `table` environments. The contents of the `table` environment should be centred, and the content of the table set to `RaggedRight`. 

The header cells should be defined using the `\tablehead{}`. The body cells of the table do not require special styling, other than a `\hline` after every row other than the header row. There should be no vertical lines in the table.

The column widths should be defined using the `p{decimal\textwidth}` option. The table width, in totality should be between `0.8\textwidth` and `0.9\textwidth`.

An example of a table is shown below:
```latex
\begin{table}[ht]
    \centering
    {\RaggedRight
    \begin{tabular}{p{0.2\textwidth} p{0.2\textwidth} p{0.5\textwidth}}
    \tablehead{Left} & \tablehead{Middle} & \tablehead{Right}\\
    a1 & a2 & a3 \\
    \hline
    b1 & b2 & b3 \\
    \hline
    c1 & c2 & c3\\
    \hline
    d1 & d2 & d3\\
    \hline
    \end{tabular}
    } % end of rr     
    \caption{Example Table}
    \label{tab:example-table}
\end{table}
```

## Watermarks
A watermark has been configured to be automatically applied to the document when it is either in `draft` or `proof` status. This status is set through the `\documentsetup` command (further information on this available in [The Templates](https://github.com/wcfolk/camp-100-docs/wiki/The-Templates). 

A watermark will not be visible if the document is in any other version, however the document version will be printed on the back page of the document in the document build information box.