[Middleman Documentation - Custom Defined Helpers](https://middlemanapp.com/basics/helper-methods/#custom-defined-helpers)

```
helpers/
├── fonts.rb
└── page_title.rb
```

### Fonts

The `Fonts::GoogleFonts.get_fonts(data.layout|str|arr|hash) => str` helper takes
in an object defined in `data/layout/fonts.yml` a string, list of strings, or a
hash with name and weight keys that take both normal and italic font faces in
arrays, and outputs an html string used in the layout head.

Examples used interactively:

``` ruby
# middleman console

Fonts::GoogleFonts.get_fonts(data.layout)
# => "<link rel='preconnect' href='https://fonts.googleapis.com'/>\n<link rel='preconnect' href='https://fonts.gstatic.com' crossorigin />\n<link href='https://fonts.googleapis.com/css2?family=Roboto:ital,wght@0,400;0,400&display=swap' rel='stylesheet' />"

Fonts::GoogleFonts.get_fonts('Work Sans')
# => "<link rel='preconnect' href='https://fonts.googleapis.com'/>\n<link rel='preconnect' href='https://fonts.gstatic.com' crossorigin />\n<link href='https://fonts.googleapis.com/css2?family=Work+Sans&display=swap' rel='stylesheet' />"

Fonts::GoogleFonts.get_fonts(['Work Sans', 'Montserrat'])
# => "<link rel='preconnect' href='https://fonts.googleapis.com'/>\n<link rel='preconnect' href='https://fonts.gstatic.com' crossorigin />\n<link href='https://fonts.googleapis.com/css2?family=Work+Sans&family=Montserrat&display=swap' rel='stylesheet' />"

Fonts::GoogleFonts.get_fonts(
  {one: {name: "Work Sans", weights: {normal: ["300"], italic: ["300"]}},
   two: {name: "Montserrat", weights: {normal: ["500"], italic: ["400"]}}})
# => "<link rel='preconnect' href='https://fonts.googleapis.com'/>\n<link rel='preconnect' href='https://fonts.gstatic.com' crossorigin />\n<link href='https://fonts.googleapis.com/css2?family=Work+Sans:ital,wght@0,300;1,300&family=Montserrat:ital,wght@0,500;1,400&display=swap' rel='stylesheet' />"
```

Examples that would be used in `layouts/layout.erb`:

``` eruby
<%= GoogleFonts.get_fonts(data.layout) %>
<%# or %>
<%= GoogleFonts.get_fonts("Work Sans") %>
<%# or %>
<%= GoogleFonts.get_fonts(['Work Sans', 'Montserrat']) %>
<%# or %>
<%= GoogleFonts.get_fonts(
  {one: {name: "Work Sans", weights: {normal: ["300"], italic: ["300"]}},
   two: {name: "Montserrat", weights: {normal: ["500"], italic: ["400"]}}}) %>
```

### PageTitle

The `PageTitle::page_title(nil|str) => str` helper takes in either nil or a
string and outputs a page title. In the first case, the title is return as the
base title "Document", in the second as "Title • Document", following the a
"page separator base" pattern. The title is taken in from the
[frontmatter](https://middlemanapp.com/basics/frontmatter/):

``` ruby
# irb -r "./helpers/page_title.rb"
# data.layout.base.title doesn't work when called this way, so use the base
# title as a second argument for testing
include PageTitle

page_title(nil, "My Website") # => "My Website"
page_title("About", "My Website") # => "About • My Website"
```

``` eruby
<title><%= page_title(current_page.data.title) %></title>
```
