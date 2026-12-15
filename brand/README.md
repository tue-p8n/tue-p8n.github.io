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
It lives in the `brand` directory of this repository, tagged as `design-vX.Y.Z`.
Check out that directory at a tag inside the site's repository
and point `docyard.toml` at its `DESIGN.md`:

```toml
[site]
design = ".brand/brand/DESIGN.md"
```

In a workflow, add the checkout before the build:

```yaml
- uses: actions/checkout@v7
  with:
    repository: tue-p8n/tue-p8n.github.io
    ref: design-v1.1.1
    path: .brand
    sparse-checkout: brand
```

Add `.brand/` to the site's `.gitignore`.
To work on a site locally, clone the same tag into `.brand`:

```sh
git clone --branch design-v1.1.1 --depth 1 --filter=blob:none --sparse \
  https://github.com/tue-p8n/tue-p8n.github.io .brand
git -C .brand sparse-checkout set brand
```

## Develop

Run the specimen site with Docyard's design preview.
It restarts when `DESIGN.md` or `extra.css` changes.

```sh
docyard design preview brand
docyard design preview brand --host <address>
docyard design preview brand --check
```
