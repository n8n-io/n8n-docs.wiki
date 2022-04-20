# n8n docs writing style

We base our styles on the [Microsoft Writing Style Guide](https://docs.microsoft.com/en-us/style-guide/welcome/)

## Quickstart

### Formatting

* Headings: sentence case ([more info](https://docs.microsoft.com/en-us/style-guide/scannable-content/headings#formatting-headings))
* UI elements: bold ([more info](https://docs.microsoft.com/en-us/style-guide/procedures-instructions/formatting-text-in-instructions))
* User input: bold, with italics for placeholders (see User input part way down [this page](https://docs.microsoft.com/en-us/style-guide/developer-content/formatting-developer-text-elements) for more info)

### Numbers

Write zero to nine in letters, 10 and above in numerals.

[More info](https://docs.microsoft.com/en-us/style-guide/numbers)

## Linting

n8n uses [Vale](https://docs.errata.ai/) to lint documentation. Linting supports writing quality, and helps writers use the style guide.

The setup comprises:

- A `.vale.ini` file in the root of the repo, containing the configuration
- A `styles` directory, containing the style definitions. This includes off-the-shelf style libraries for Microsoft, write-good, and alex.

### Using Vale

Vale can be run locally (on your machine) or remotely (as part of a CI process) Due to the current state of the docs, we are holding off on implementing the [Vale GitHub Action](https://github.com/errata-ai/vale-action) in our CI.

### Running Vale locally

1. Follow the Vale docs to [install Vale CLI](https://docs.errata.ai/vale/install)
2. Choose whether to lint from the command line, or install a text editor plugin:
    1. Running `vale --glob='*.md' docs` will lint all Markdown files in the `docs` directory
    2. Or install a plugin and view problems automatically in your text editor. Browse the [docs](https://docs.errata.ai/) to see options.