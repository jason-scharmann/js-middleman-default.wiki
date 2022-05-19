# Helper files

[Middleman Documentation - Custom Defined Helpers](https://middlemanapp.com/basics/helper-methods/#custom-defined-helpers)

```
helpers/
├── fonts.rb
└── page_title.rb
```

### GoogleFonts

The `GoogleFonts.get_fonts(str|arr|hash) => str` helper takes in a string, list
of strings, or a hash with name and weight keys that take both normal and italic
font faces in arrays, and outputs an html string used in the layout head.

Examples used interactively:

``` ruby
# irb -r "./helpers/fonts.rb"
use Fonts

GoogleFonts.get_fonts('Work Sans')
# => "<link rel='preconnect' href='https://fonts.googleapis.com'/>\n<link rel='preconnect' href='https://fonts.gstatic.com' crossorigin />\n<link href='https://fonts.googleapis.com/css2?family=Work+Sans&display=swap' rel='stylesheet' />"

GoogleFonts.get_fonts(['Work Sans', 'Montserrat'])
# => "<link rel='preconnect' href='https://fonts.googleapis.com'/>\n<link rel='preconnect' href='https://fonts.gstatic.com' crossorigin />\n<link href='https://fonts.googleapis.com/css2?family=Work+Sans&family=Montserrat&display=swap' rel='stylesheet' />"

GoogleFonts.get_fonts(
  {one: {name: "Work Sans", weights: {normal: ["300"], italic: ["300"]}},
   two: {name: "Montserrat", weights: {normal: ["500"], italic: ["400"]}}})
# => "<link rel='preconnect' href='https://fonts.googleapis.com'/>\n<link rel='preconnect' href='https://fonts.gstatic.com' crossorigin />\n<link href='https://fonts.googleapis.com/css2?family=Work+Sans:ital,wght@0,300;1,300&family=Montserrat:ital,wght@0,500;1,400&display=swap' rel='stylesheet' />"
```

Examples that would be used in `layouts/layout.erb`:

``` eruby
<%= GoogleFonts.get_fonts("Work Sans") %>
<%# OR %>
<%= GoogleFonts.get_fonts(['Work Sans', 'Montserrat']) %>
<%# OR %>
<%= GoogleFonts.get_fonts(
  {one: {name: "Work Sans", weights: {normal: ["300"], italic: ["300"]}},
   two: {name: "Montserrat", weights: {normal: ["500"], italic: ["400"]}}}) %>
```

### PageTitle

The `page_title(nil|str) => str` helper takes in either nothing or a string
and outputs a page title. In the first case, the title is return as the base
title "Document", in the second as "Title • Document", following the a
"page separator base" pattern. The title is taken in from the [frontmatter](https://middlemanapp.com/basics/frontmatter/):

``` ruby
use PageTitle

page_title() # => "Document"
page_title("About") # => "About • Document"
```

``` eruby
<title><%= page_title(current_page.data.title) %></title>
```


