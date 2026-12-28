# Writing Ash guides

## Choose the reader

Publish guides for people using Ash or building extensions. Describe one task,
its prerequisites, the steps, and how to check the result. Include a recovery
step for the most likely failure.

Keep implementation notes, proposals, SDK declarations and runnable examples in
[the Ash repository](https://github.com/chogng/ash). Link to them from the relevant guide.

## Publish an article

Edit the Chinese Markdown under `docs/`. Link to other articles using relative
`.md` paths. Add new articles to the [home page](./) in `README.md`.

Push to `main`. GitHub Pages publishes [the guide](https://chogng.github.io/ash-docs/)
directly from the repository root. Open the changed page and check its links.
