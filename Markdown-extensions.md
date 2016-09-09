ReText supports [Python-Markdown extensions](http://pythonhosted.org/Markdown/extensions/).

[Extra extension set](http://pythonhosted.org/Markdown/extensions/extra.html) is enabled by default. [[Math]] extension is enabled and can be used with the WebKit renderer. You can disable Extra and Math by adding `remove_extra` to the extensions list.

## Enabling extensions for a particular document

The easiest way to enable additional extensions is listing their names (with options, if needed) in the first line of a document. For built-in extensions, you can use their short names (just `foo` instead of `markdown.extensions.foo`). For example:

    <!-- Required extensions: sane_lists, headerid(level=3) -->

## Enabling extensions globally

- If you want some extensions applied to all documents in a directory, list them in `markdown-extensions.txt` file in that directory.
- If you want some extensions applied to _all_ documents, list them in `$HOME/.config/markdown-extensions.txt` file. You can also use the “Markdown extensions” field in the Preferences dialog to edit that file.

In `markdown-extensions.txt`, extensions should be specified one on its own line, for example:

    sane_lists
    headerid(level=3)

## Third-party extensions

For third-party extensions, specify their full name that can be imported from Python, for example `mypackage.mymodule`.

All known third-party extensions are listed in [Python-Markdown wiki](https://github.com/waylan/Python-Markdown/wiki/Third-Party-Extensions).