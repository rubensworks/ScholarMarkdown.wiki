ScholarMarkdown consists of several modules that can be used to write your articles.

It is based on [nanoc filters](https://nanoc.ws/doc/reference/filters/), which can be enabled or disabled in your `Rules` file.

This is an example of how these filters can be configured:
```ruby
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
end
```

All available filters are listed below.

# Acronyms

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
filter :scholar_acronym, acronyms: items['/acronyms.csv']
```


