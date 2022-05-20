```
data
└── layout
    ├── base.yml
    └── fonts.yml
```

The data directory is used to store data that will be accessed in helper files
in `helpers/`, in dynamic pages (not implemented for this project), or in the
templates and layouts.

## layout/base

This is where the title for the project is defined. Additional base data can be
defined here and utilized.

## layout/fonts

This is a file that defines a list of fonts, their name and weights(normal and
italic), to be used in the Fonts::GoogleFonts.get_fonts helper in
`helpers/fonts.rb`. See the example call in `layouts/layout.rb` to see how this
is called.

## Middleman Data Files Documentation

For information on data files and how they can be used in templates and dynamic
routes see the [documentation on Middleman datafiles](https://middlemanapp.com/advanced/data-files/).

