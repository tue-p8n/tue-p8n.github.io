# tue-p8n.github.io

The landing page of the P8N documentation sites, at <https://tue-p8n.github.io>.
It links to the documentation site of each project.
The page is a [Docyard](https://github.com/docyard-project/docyard) site
that uses the P8N design in [brand](brand).
The other P8N documentation sites are its [family](https://docyard-project.github.io/docs/configuration#family):
they take the design, the favicon, and the bar from this repository.
To add one, give it a `[[family.sites]]` entry in `docyard.toml`
and set `[family] root` in its own `docyard.toml`.

## Develop

Build or serve the site:

```sh
docyard dev
docyard build
```

Pushing to `main` publishes the site with GitHub Pages.
