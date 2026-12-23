# Jandira Technologies

We make open-source tools for Word documents, and we publish the benchmark that tests them against Microsoft Word.

<img src="https://raw.githubusercontent.com/jandira-tech/.github/main/profile/assets/fees-redline.png" alt="Two clauses of a services agreement drawn by Jubarte. In the fees clause, forty-five days becomes thirty and one percent becomes 1.5: inserted words are underlined, deleted words are struck through, and a change bar marks the margin." width="640">

*Tracked changes in a DOCX, drawn by Jubarte without Word.*

## Compare two Word files

```sh
uvx --from jubarte-docx jubarte redline before.docx after.docx -o redline.docx
```

You get a Word document with real tracked changes that you can accept or reject. If you use Node, run `npx jubarte-redlines redline before.docx after.docx -o redline.docx`.

## Projects

| Project | What it does |
|---|---|
| [**Jubarte**](https://github.com/jandira-tech/jubarte) | Redlines DOCX files and converts them to PDF or PNG without Word. For Rust, Python, Node and the browser, with a command line, a Mac app and an MCP server. |
| [**neurotic_docx_bench**](https://github.com/jandira-tech/neurotic_docx_bench) | Scores DOCX tools against Microsoft Word on 1,000 PDF conversions and 1,000 redlines, and tests them on hostile files. |
| [**docx-validate**](https://github.com/jandira-tech/docx-validate) | Checks that generated DOCX and PPTX files are valid before Word has to open them. TypeScript. |
| [**jubarte-pdf**](https://github.com/jandira-tech/jubarte-pdf) | Converts DOCX to PDF in one WebAssembly module, with no conversion server. |
| [**Live Contracts**](https://github.com/jandira-tech/live-contracts) | Publishes material contracts as companies file them with the SEC. [Browse them](https://live-contracts.arthur.law). |
| [**ptbr-sampler**](https://github.com/jandira-tech/ptbr-sampler) | Generates realistic synthetic Brazilian people and documents from 2022 census data. Python. |

## We make a tool and the benchmark that ranks it

You should know that before you read the scores. So:

- Jubarte's rows are marked †, and they can't win awards.
- A document that a tool fails to convert counts as zero, for Jubarte too.
- Maintainers can send the configuration they want tested. docx4j's did, and in the December 2026 edition it ranks above Jubarte in PDF conversion.
- The code, the scores and the failures are public. [Read the results](https://jandira-tech.github.io/neurotic_docx_bench/edition-2026-12/).

If you think a score is wrong, or you want your tool added, [open an issue](https://github.com/jandira-tech/neurotic_docx_bench/issues).

## Security

The benchmark includes hostile documents. When one makes a tool reach the network, we tell its maintainers privately and hold the case back from our reports. Two advisories have been published so far: [Gotenberg](https://github.com/gotenberg/gotenberg/security/advisories/GHSA-f6qc-32f9-m9cq), fixed in 9.13.0, and [docx4j](https://github.com/plutext/docx4j/security/advisories/GHSA-f54w-7x3c-3fvv), fixed in 17.3.8.

Maintained by [Arthur Souza Rodrigues](https://github.com/arthrod) · [jandira.tech](https://www.jandira.tech) · [contact@jandira.tech](mailto:contact@jandira.tech)
