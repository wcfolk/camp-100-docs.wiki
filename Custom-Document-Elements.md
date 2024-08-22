A number of custom elements have been designed for the Camp 100 Document Template as this makes the documents look more visually interesting than the standard LaTeX document.

## Front Page
A front page has been developed using TikZ which inserts coloured bars at the top of the page, the title and other relevant text in the middle then the Woodcraft Folk and Camp 100 logos at the bottom of the page.

The front page is generated using the custom command `\makedocumenttitlepage`, with all the information provided in the preamble using the `\documentsetup` command.

## Back Page
A back page has been developed using TikZ which inserts coloured bars at the top of the page, then a series of information containing boxes at the bottom of the page. The boxes contain some basic information about Camp 100 and Woodcraft Folk as well as social media links for both. At the very bottom of the page is a box which contains some information about the build of the document including the filename which has been compiled, the version and the compile time. 

The back page is generated using the custom command `\makedocumentbackpage`, with all the information provided in the preamble using the `\documentsetup` command.

## Callouts
Callouts have been developed to be used to emphasise content to the reader of the document, three different colours have been made available which use shades of the Camp 100 orange, red and green colours. They are inserted as follows, where `color` is substituted for either `green`, `orange`, or `red`:
```latex
\begin{callout-color}{callout title}
callout content
\end{callout-color}
```

Alternatively, there are bold callouts which can be used. These do not have space for header text - rather they just contain body text. The colours used are the same as that of the standard callouts. The generic syntax can be seen below:
```latex
\begin{callout-bold-color}
blah
\end{callout-bold-color}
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

## QR Codes
It may be pertinent to add QR codes to documents to enable easy access to links when the document is printed. A wrapper for a number of commands has been constructed:
```latex
\insertqrcode{[URL]}{[link name]}
```

The URL should be a full URL, including protocol, for example `https://juiceofthecat.com`. The URL should be no longer than 80 characters, as that is the maximum size which the QR code is able to be - a short URL should be used in the event that the original URL is too long.

The link name is displayed below the QR code, which is a hyperlink to the same link for those readers who are reading the document on a computer / smart device where they cannot scan the QR code. The link name should be short enough that it fits directly under the QR code, on a single line. It **should not** split onto two lines.

An example of the command in action can be seen below:
```latex
\insertqrcode{https://juiceofthecat.com}{Juice of the Cat}
```

## Watermarks
A watermark has been configured to be automatically applied to the document when it is either in `draft` or `proof` status. This status is set through the `\documentsetup` command (further information on this available in [The Templates](https://github.com/wcfolk/camp-100-docs/wiki/The-Templates). 

A watermark will not be visible if the document is in any other version, however the document version will be printed on the back page of the document in the document build information box.

## TikZ Diagrams
For aesthetics (and because Thomas enjoys causing himself suffering), all diagrams should be constructed using TikZ where possible. Custom node styles should be designed where possible, and these should be put into the `global-preamble.tex` file. Where there are multiple styles of a single thing, a generic style should be created with the differentiating styles either applied locally to the node (at the use of the `\node` command) or in additional node styles which are defined globally only for that option.

Note in the examples shown as part of each styles explanation, the content should be placed within begin and end `tikzpicture` blocks.

### Speech Callouts
*Designed for Info Pack*

A speech callout has been designed. It has a number of different node definition options:
* `c100-speech-callout` defines all options for the callout, with a right pointing pointer
* `c100-sc-left` points the pointer left
* `fill=[accent_color]` allows the local definition of a different coloured callout (use the pre-defined accent colors). Note the callouts default to the `c100-green` so Green does not require local definition.

An example of a speech callout at (0,0) which is green and has a right pointing pointer:
```latex
\node[c100-speech-callout] at (0,0)
      {\parbox{0.4\textwidth}{1here is a thing blah blah blah blah blah blah blah blah} };
```

An example of a speech callout at (0,0) which is red and has a right pointing pointer:
```latex
\node[c100-speech-callout, fill=c100-red] at (0,0)
      {\parbox{0.4\textwidth}{1here is a thing blah blah blah blah blah blah blah blah} };
```

An example of a speech callout at (0,0) which is orange and has a left pointing pointer:
```latex
\node[c100-speech-callout, c100-sc-left, fill=c100-orange] at (0,0)
      {\parbox{0.4\textwidth}{1here is a thing blah blah blah blah blah blah blah blah} };
```

## Large Fonts
For large-font documents, the following line should be added as the first line of the document body (so directly after `\begin{document}`

```latex
\uselargefont
```

Standard font documents do not need defining as such.