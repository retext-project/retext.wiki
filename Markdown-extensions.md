ReText supports [Python-Markdown extensions](https://python-markdown.github.io/extensions/).

[Extra extension set](https://python-markdown.github.io/extensions/extra/) is enabled by default. [[Math]] extension is enabled and can be used with the WebKit or WebEngine renderer. You can disable Extra and Math by adding `remove_extra` to the extensions list.

See the [Python-Markups documentation](https://pymarkups.readthedocs.io/en/latest/standard_markups.html#markdown-markup) for details on configuring extensions.

## Enabling extensions for a particular document

The easiest way to enable additional extensions is listing their names (with options, if needed) in the first line of a document. For built-in extensions, you can use their short names (just `foo` instead of `markdown.extensions.foo`). For example:

    <!-- Required extensions: sane_lists, headerid(level=3) -->

## Enabling extensions globally

- If you want some extensions applied to all documents in a directory, list them in `markdown-extensions.txt` or `markdown-extensions.yaml` in that directory.
- If you want some extensions applied to _all_ documents, list them in `$HOME/.config/markdown-extensions.txt` or `$HOME/.config/markdown-extensions.yaml`. Alternatively, you can use the “Markdown syntax extensions” field in the Preferences dialog to edit `$HOME/.config/markdown-extensions.txt` directly.

In `markdown-extensions.txt`, extensions should be specified one on its own line, for example:

    sane_lists
    headerid(level=3)

In `markdown-extensions.yaml`, extensions should be specified as a YAML list, for example:

    - sane_lists
    - headerid:
        level: 3
    - smarty:
        substitutions:
          left-single-quote: "&sbquo;"
          right-single-quote: "&lsquo;"
        smart_dashes: False

Note that YAML support works only when the [PyYAML](https://pypi.org/project/PyYAML/) module is installed.

## Third-party extensions

For third-party extensions, specify their full name that can be imported from Python, for example `mypackage.mymodule`.

All known third-party extensions are listed in [Python-Markdown wiki](https://github.com/waylan/Python-Markdown/wiki/Third-Party-Extensions).

If you want to get an experience similar to [GitHub Flavored Markdown](https://github.github.com/gfm/), take a look at the PyMdown Extensions’ [GitHub-ish Configuration](https://facelessuser.github.io/pymdown-extensions/faq/#github-ish-configurations) (see [#369](https://github.com/retext-project/retext/issues/369#issuecomment-390983311) for details on how to enable it).

For [Mermaid](https://mermaid.ai/open-source/) charts and diagrams, you can use [`markdown_mermaid`](https://pypi.org/project/markdown-mermaid/) extension (see [#681](https://github.com/retext-project/retext/issues/681#issuecomment-4092077129) for details).
