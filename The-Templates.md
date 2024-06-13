There are two templates available, a shorter and a longer template. Both use the same front title page and back title page.

The templates are setup such that the only thing which differentiates between them is the document class provided to LaTeX's `\documentclass{}` command. Examples of the two document templates are given in their respective sections, both use common placeholder text:
* `[doc title]` - the title of the document
* `[doc subtitle]` - the subtitle of the document
* `[publish date]` - the date at which the document will be published
* `[internal doc id]` - an internal id used to represent the document, for example `payment-policy-v1a`
* `[version]` - the version of the document (see [Watermarks](https://github.com/wcfolk/camp-100-docs/wiki/Custom-Document-Elements#watermarks))
* `[language]` - the language of the document, using [ISO 639 Language Code](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes)
* `[content]` - the content in the document

## Long Document Template
The long document template uses the `report` LaTeX class, thus allowing us to use Chapters & Parts. Chapters are, realistically, the top-most heading that we will need to use; they are setup to force a new page at the start of a chapter and add a graphical element in the top right hand corner of the page in keeping with the overall document styling. [Example of the Long Document Template](https://wcfolk.github.io/camp-100-docs/00-templates/demo-doc-report.pdf).

An example of the Long Document Template outline code can be seen below:
```latex
\documentclass[a4paper, 11pt]{report}

\input{../global-preamble.tex}

\documentsetup{[doc title]}{[doc subtitle]}{[publish date]}{[internal doc id]}{[language]}{[version]}

\begin{document}
\makedocumenttitlepage

\tableofcontents

[content]

\makedocumentbackpage

\end{document}
```

## Short Document Template
The short document template uses the `article` LaTeX class, therefore the top-most heading we can use are Sections. These are styled the same as Sections in the long document therefore there is no page-break before the start of a new section. There is no table of contents in the Short Document Template. [Example of the Short Document Template](https://wcfolk.github.io/camp-100-docs/00-templates/demo-doc-article.pdf).

An example of the short document template outline code can be seen below:
```latex
\documentclass[a4paper, 11pt]{article}

\input{../global-preamble.tex}

\documentsetup{[doc title]}{[doc subtitle]}{[publish date]}{[internal doc id]}{[language]}{[version]}

\begin{document}
\makedocumenttitlepage

[content]

\makedocumentbackpage

\end{document}
```
