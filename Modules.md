ScholarMarkdown consists of several modules that can be used to write your articles.

It is based on [nanoc filters](https://nanoc.ws/doc/reference/filters/) and preprocessors, which can be enabled or disabled in your `Rules` file.

This is an example of how these modules can be configured:
```ruby
require 'scholarmarkdown/preprocess/katex'
require 'scholarmarkdown/filter/acronym'
require 'scholarmarkdown/filter/citation'
require 'scholarmarkdown/filter/hyphenate_iri'
require 'scholarmarkdown/filter/include_code'
require 'scholarmarkdown/filter/labelify'
require 'scholarmarkdown/filter/references_to_footer'
require 'scholarmarkdown/filter/headerids_to_section'
require 'scholarmarkdown/filter/dokieli_ui'
require 'scholarmarkdown/filter/annotations'

preprocess do
  # Enables math-mode
  preprocess_katex_assets
end

compile '/index.*' do
  filter :erb
  filter :scholar_citation, bibfile: items['/references.bib'],
                            style: 'lncs-custom'
  filter :kramdown
  filter :scholar_acronym, acronyms: items['/acronyms.csv']
  filter :scholar_hyphenate_iri
  filter :scholar_include_code
  filter :scholar_labelify
  filter :scholar_references_to_footer
  filter :scholar_headerids_to_section
  filter :rubypants
  layout '/default.*'
  filter :scholar_dokieli_ui
  filter :scholar_annotations, notifications: '...',
                               annotations: '...'
end
```

All available modules are listed below.

# Math mode

LaTeX math equations are one of the most powerful ways to write mathematical equations.
Using the power of [KaTeX](https://khan.github.io/KaTeX/) and [SsKaTeX](https://github.com/ccorn/sskatex),
LaTeX equations can be written directly within your markdown documents,
and they will be displayed as nice equations.

## Usage

```
require 'scholarmarkdown/preprocess/katex'

preprocess do
  preprocess_katex_assets
end

compile '/index.*' do
  ...
  filter :kramdown, math_engine: 'sskatex',
                    math_engine_opts: {
                      :katex_js=> File.join(Katex.gem_path, 'vendor', 'katex', 'javascripts', 'katex.js')
                    }
  ...
end
```

After that, you will be able to write equations as explained in [Snippets - Math equations](https://github.com/rubensworks/ScholarMarkdown/wiki/Snippets#math-equations).

## Usage

# Acronym

## Usage

`acronyms.csv` (name can be changed) must exist in your `content/` folder.
It must have two columns: `abbreviation` and `full`.

Example of an acronyms file:
```csv
abbreviation,full
HTTP,Hypertext Transfer Protocol
RDF,Resource Description Framework
```

```ruby
require 'scholarmarkdown/filter/acronym'

filter :scholar_acronym, acronyms: items['/acronyms.csv']
```

# Citation

Define citations using [BibMarkdown](https://github.com/RubenVerborgh/BibMarkdown).

This allows you to make citations in Markdown as follows: `[Semantic Web](cite:cites semanticweb)`.

## Usage

`references.bib` (name can be changed) must exist in your `content/` folder.
This file must be a [BibTex](http://www.bibtex.org/) file.

```ruby
require 'scholarmarkdown/filter/citation'

filter :scholar_citation, bibfile: items['/references.bib'],
                          style: 'lncs-custom'
```

# Dokieli UI

[Dokieli](https://dokie.li/) is an editor that allows people to add annotations and interact socially on articles.

This Dokieli module adds the required scripts and stylesheets to plug Dokieli into your article so that readers can use it without having to install anything.

## Usage

```ruby
require 'scholarmarkdown/filter/dokieli_ui'

filter ::scholar_dokieli_ui
```

**Important:** This filter must be defined **after** the `layout` definition.

# Annotations and inbox links

This module adds the proper metadata to your document to enable people to annotate your article with comments, likes and so on.
For this, you will need a notifications and annotations server, which can be any Linked Data Platform-compatible service, such as [mayktso](https://github.com/csarven/mayktso), [trellis](https://github.com/trellis-ldp/trellis) or [solid](https://github.com/solid/node-solid-server).

When the Dokieli is enabled, annotations can be added via the UI.

## Usage

Fill in your [notifications](https://dokie.li/docs#html-notification) and [annotations](https://dokie.li/docs#html-annotation) URL.

```ruby
require 'scholarmarkdown/filter/annotations'

filter ::scholar_annotations, notifications: 'my notifications inbox URL',
                              annotations: 'my annotations URL'
```

**Important:** This filter must be defined **after** the `layout` definition.

# Header IDs to Section

Moves IDs on headings to their parent section.

```ruby
require 'scholarmarkdown/filter/headerids_to_section'

filter :scholar_headerids_to_section
```

# Hyphenate IRI

Hyphenate long IRIs.

This also enables links to be tagged with `[My Link](http://example.org/){:.mandatory}` so that they are always included in print-mode.

```ruby
require 'scholarmarkdown/filter/hyphenate_iri'

filter :scholar_hyphenate_iri
```

# Include Code

Includes code blocks from external files.

Example:
```html
````/code/my-code-snippet.js````
```
This will include the contents from `/content/code/my-code-snippet.js` in a `<pre />` tag.

```ruby
require 'scholarmarkdown/filter/include_code'

filter :scholar_include_code
```

# Labelify

Add labels to elements such as figures and sections, and make them referenceable.

Example:
```html
<figure id="my-figure">
<img src="img/my-figure.svg" alt="[figure alt]">
<figcaption markdown="block">
Some caption
</figcaption>
</figure>

Have a look at my figure in [](#my-figure).
```

`[](#my-figure)` will be automatically replaced by `Figure x`.

You can add `class="listing"` to the `<figure />` tag to make it a Listing instead of a Figure.

```ruby
require 'scholarmarkdown/filter/labelify'

filter :scholar_labelify
```

# References to Footer

Moves the references section into `<footer>`.

```ruby
require 'scholarmarkdown/filter/references_to_footer'

filter :scholar_references_to_footer
```
