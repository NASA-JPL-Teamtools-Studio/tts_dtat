# tts_dtat

Data Trending and Analysis Tool Library: plotting and interactive exploration of telemetry.

## Pages

- [Chart design](chart-design.md): principles for complex telemetry plots.
- [Agent skills](agents/README.md): per-repo instance data for agent skills.

## Building the docs

Built HTML is never committed to a branch. `site/` is gitignored.

```
mkdocs build --strict --site-dir site
```

CI runs the build and then `tts-docs-publish` on every push that changes the docs, which publishes the site to `gh-pages` under the branch's folder.
