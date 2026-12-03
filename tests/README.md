The website is served directly as static HTML, CSS, and JavaScript. There is no package manifest, compilation, lint, or type-check command.

Run the static-site checks with the Python standard library only:

```sh
python3 -m unittest discover -s tests
```

The checks verify the expected page set, page metadata and unique element ids, that every internal link and asset resolves, that no external executable assets are loaded, that the optional Cloudflare analytics is explicit and fail-closed, that the Agent Security Toolkit keeps its release scope (one nav tab, absent from footers, RC8 strings intact), and that the sitemap matches the page set exactly.
