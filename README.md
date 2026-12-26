# Tool Differentia

**Which tool should fetch a print book?** A library offers `get_book`
(“Fetch title from library”) and `retrieve_book` (“Read title in library”).
Both descriptions make sense on their own. Neither tells the reader which
tool handles print and which handles ebooks.

[Read the note](https://hermes-labs.ai/research/tool-differentia) ·
[PDF 1.0.1](tool-differentia-technical-note-v1.0.1.pdf) ·
[Open in Colab](https://colab.research.google.com/github/hermes-labs-ai/research-playground/blob/22a00128633538ecdbf8b2bd55e046de1e836013/notebooks/differentia.ipynb) ·
[View notebook on GitHub](https://github.com/hermes-labs-ai/research-playground/blob/22a00128633538ecdbf8b2bd55e046de1e836013/notebooks/differentia.ipynb)

A *tool differentia* is the information that distinguishes one tool from
its neighbors. This note shows how to check for a missing distinction
before an AI agent makes a call.

## Compare four pairs in 15 minutes

In Colab, choose **Runtime → Run all**. The exercise uses term sets recorded
from LintLang 0.3.8. It needs no package installation or model calls. After
normalizing selected synonyms, the two tools share `book`, `get`, `library`
and `title`. Compare the terms left over on each side.

| Edit to the fictional pair | Only in `get_book` | Only in `retrieve_book` | Result |
| --- | --- | --- | --- |
| Original wording | — | — | Neither tool stands out |
| Add “for ebooks” to the second | — | `ebooks` | The second covers every term in the first |
| Also add “for print” to the first | `print` | `ebooks` | Both formats are explicit |
| Replace the formats with colors | `indigo` | `lavender` | Both have unique terms, but the format is unclear |

The last two rows produce the same term comparison. Ask a colleague to
choose a tool for “I need a paperback” using only the color labels. What
would they have to guess?

## Check the result with LintLang

[LintLang](https://github.com/hermes-labs-ai/lintlang) compares pairs of tool
names and descriptions in one parsed input. Its
[H1.6 rule in 0.3.8](https://github.com/hermes-labs-ai/lintlang/tree/v0.3.8#h16-tool-descriptions-without-a-differentia)
flags the first row for *mutual nondistinction* and the second for
*directional domination*. The last two yield no pair finding.

To run the scanner itself, follow the notebook’s optional final section.
Install `lintlang==0.3.8` in a separate cell as shown there, set
`RUN_REFERENCE = True`, and rerun that final cell. The scan runs locally
without model or network calls. The default exercise leaves this step off.

H1.6 uses a finite English synonym list and omits parameter schemas. It
cannot infer which tools a model sees together across files. A finding
identifies a gap under this term model. To assess actual tool choice, test
requests with known formats and record which tool the agent calls. The
[note explains the limits of a finding](https://hermes-labs.ai/research/tool-differentia#sec-3).

## Cite the note

Rolando Bosch (2026). *Tool Differentia: Relational Static Analysis for AI
Agent Tool Descriptions*. Technical note, version 1.0.1. Zenodo.
[10.5281/zenodo.21820025](https://doi.org/10.5281/zenodo.21820025).

[BibTeX](CITATION.bib) · [Citation File Format](CITATION.cff) ·
[All versions](https://doi.org/10.5281/zenodo.21817243) ·
[Publication index and Spanish summary](https://github.com/hermes-labs-ai/hermes-publications/tree/main/papers/tool-differentia)

## Verify the archive

The [archived PDF](tool-differentia-technical-note-v1.0.1.pdf) matches the
570,171-byte Zenodo deposit. A [hosted PDF](https://hermes-labs.ai/papers/tool-differentia-technical-note-v1.0.1.pdf)
is also available. From the repository root, run
`shasum -a 256 -c SHA256SUMS` to verify the files in the
[checksum manifest](SHA256SUMS).

[Sources](SOURCES.md) · [Article metadata](metadata.json) ·
[CodeMeta](codemeta.json) · [Zenodo metadata](.zenodo.json) ·
[Machine-readable guide](llms.txt) · [CC BY 4.0](LICENSE.md)
