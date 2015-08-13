Some ideas for a hypothetical version 2 of Sphinx.

* Equal Markdown + reST support (other formats?)

* Input for docutils XML

* Generate documents entirely in memory

* Better automatic search (elastic?)

* More language domains

* Integrate HTTP domain

* Better integrated auto api docs

* Autodoc without importing

* Fully parallel operation

* "Book" like target

* More integrated i18n

* PDF output with RinohType?

* More modular "web" support, e.g. extensions for comments using existing services

* More complete ebook support (validating etc.)



* Re-constructing Sphinx package

  * To distribute features/bugfixes to users faster than now
  * define dev API more clearly for other tools/libraries (as like as Tinkerer, RinohType)
  * for that, all code of a direcitve should be in 1 module, and that code uses sphinx dev API

    * sphinx.ext is the sample of that
    * currently implementation codelets for one feature are spreaded in many files.
    * current structure is hard to maintain and understanding

  * it makes easier to develop new directives/roles for developers

* Split out several bulider/writer, directive, sphinx.ext and other features (not all, but many)

  * To distribute features/bugfixes to users faster than now
  * for independent release cycle 
  * to do dogfooding for Sphinx dev APIs
  * easy to test
  * easy to understand
  * `pip install sphinx[all]` will install all dependencies like now.

* theme plugin for LaTeX classes/styles

* re-construct logger (optional), use python default logger instead of app.info

* Features

  * Supporting Type Hints (autodoc reference the hints to generate info field list)
  * I18N improvement
  * Support Markdown officially
  * render/parser extension feature like:

        .. image:: graphviz.dot
        .. image:: visio.vsdx
        .. image:: block.diag
        .. table:: foo.csv
        .. table:: bar.tsv
        .. table:: baz.xls

  * Customizable text writer: user specify text width, indent, blank lines, surrounded chars, so on.