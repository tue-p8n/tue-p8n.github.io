# brand

The design of the P8N documentation sites, for Docyard.
White paper, near-black ink, and one institutional red,
with Montserrat for headings and labels, Lato for running text, and JetBrains Mono for code.
Every site that uses it shows the same bar above its header,
so a reader can move between the sites of the organization.

The TU/e logo and typeface are not included.
Montserrat stands in for the typeface of the TU/e identity.

## Use

The design needs Docyard 1.1.0 or later.
A documentation site on `tue-p8n.github.io` takes it, the favicon, and the bar from this repository
with one setting in its `docyard.toml`:

```toml
[family]
root = "git+https://github.com/tue-p8n/tue-p8n.github.io"
```

The site must be listed in `[[family.sites]]` of this repository's `docyard.toml`.
Its `docyard.lock` pins the commit of this repository that it builds with,
and `docyard update` moves it to the latest one.

## Develop

Run the specimen site with Docyard's design preview.
It restarts when `DESIGN.md` or `extra.css` changes.

```sh
docyard design preview brand
docyard design preview brand --host <address>
docyard design preview brand --check
```
