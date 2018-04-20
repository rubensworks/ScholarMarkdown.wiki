This page contains a list of useful snippets that can be used in your Markdown files.

_Note that any [Markdown](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) or [Kramdown](https://kramdown.gettalong.org/quickref.html) notation will work right out-of-the-box._

## Citations

_Requires the [Citation](https://github.com/rubensworks/ScholarMarkdown/wiki/Modules#citation) module._

Input:
```
Have you heard about the [Semantic Web](cite:cites semanticweb)?
```

Output:
```
Have you heard about the Semantic Web [1]?
```

For each citation that is made, a reference will be added to a _References_ section.

This requires a `semanticweb` bibtex entry to exist in your `references.bib` file, as for example:
```bibtex
@article{semanticweb,
  title = {The semantic web},
  author = {Berners-Lee, Tim and Hendler, James and Lassila, Ora and others},
  journal = {Scientific American},
  volume = {284},
  number = {5},
  pages = {28--37},
  year = {2001},
  publisher = {New York, NY, USA:}
}
```
