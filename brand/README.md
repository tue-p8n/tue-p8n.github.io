# brand

The design of the P8N documentation sites, for Docyard.
White paper, near-black ink, and one institutional red,
with Montserrat for headings and labels, Lato for running text, and JetBrains Mono for code.
Every site that uses it shows the same bar above its header,
so a reader can move between the sites of the organization.

The TU/e logo and typeface are not included.
Montserrat stands in for the typeface of the TU/e identity.

## Use

The design needs Docyard 1.0.3 or later.
Check out a tagged release of this repository inside the site's repository
and point `docyard.toml` at its `DESIGN.md`:

```toml
[site]
design = ".brand/DESIGN.md"
```

In a workflow, add the checkout before the build:

```yaml
- uses: actions/checkout@v7
  with:
    repository: tue-p8n/brand
    ref: v1.0.0
    path: .brand
```

Add `.brand/` to the site's `.gitignore`.
To work on a site locally, clone the same tag into `.brand`.

## Develop

Run the specimen site with Docyard's design preview.
It restarts when `DESIGN.md` or `extra.css` changes.

```sh
docyard design preview .
docyard design preview . --host <address>
docyard design preview . --check
```
