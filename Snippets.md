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

## Todos

Input:
```
{:.todo}
Write this text!
```

Output:
```
TODO: Write this text!
```

## Comments

Input:
```
{:.comment data-author="RT"}
This is a comment about the text.
```

Output:
```
[RT: This is a comment about the text.]
```

## Figures

Input:
```
<figure id="my-figure">
<img src="img/my-figure.png" alt="[My Figure]">
<figcaption markdown="block">
This is a nice figure!
</figcaption>
</figure>
```

Output:
```
<figure id="my-figure">
<img src="img/my-figure.png" alt="[My Figure]" />
<figcaption>
<p><span class="label">Fig. 5:</span> This is a nice figure!</p>
</figcaption>
</figure>
```

This figure will be referenceable with the notation `[](#my-figure)`, which will output `Fig. 5`.

## Code

Input:
```
<figure id="my-code" class="listing">
````/code/my-code.js````
<figcaption markdown="block">
This is some nice code!
</figcaption>
</figure>
```

Output:
```
<figure id="my-code" class="listing">
<pre><code>console.log('Hello world!');</code></pre>
<figcaption>
<p><span class="label">Listing 1:</span> This is some nice code!</p>
</figcaption>
</figure>
```

This figure will be referenceable with the notation `[](#my-code)`, which will output `Listing 1`.
