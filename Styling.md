LaTeX allows for the majority of the styles in a document to be defined once and used across multiple different documents, which is precisely what we're doing with the global preamble. However, there are some components which have to be styled locally (urgh!). 

## Emphasising Text
As mentioned above, the font which is used doesn't actually have an Italic variant (yes, it does have the Light-Oblique variant which sorta works but does look a bit strange). Therefore, any emphasised text should be made bold. 

## Floats
In an ideal world floats should be placed using the `ht` location. Floats must be centred within their environment using the `\centering` command.

Figures should be landscape and should occupy `0.8\textwidth` horizontal space and tables should be at least `0.8\textwidth` in total, however no more than `0.9\textwidth` (to account for vertical spacing). See [Tables](https://github.com/wcfolk/camp-100-docs/wiki/Custom-Document-Elements#tables) above for information on styling of tables and a template.

All floats should have a caption defined below the float. A label is optional, as the necessity for this depends on if you need to be able to reference the float or not.