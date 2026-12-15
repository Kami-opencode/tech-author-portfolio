# Open-Source Documentation Contribution Demonstration

* **Portfolio Section:** Open-Source Documentation Contribution
* **Target Project:** Diátaxis Documentation Framework (`evildmp/diataxis-documentation-framework`)
* **Author:** Raghul Balaaji A B
* **Contribution Status:** **Planned / Prepared locally** — Not yet submitted or merged upstream.

---

## Selected Project & Official Links

* **Project Name:** Diátaxis Documentation Framework
* **Official Documentation Site:** [https://diataxis.fr/](https://diataxis.fr/)
* **Colophon & Contribution Notes:** [https://diataxis.fr/colophon/](https://diataxis.fr/colophon/)
* **Official GitHub Repository:** [https://github.com/evildmp/diataxis-documentation-framework](https://github.com/evildmp/diataxis-documentation-framework)

### Why This Project Fits a Canonical Junior Technical Author Portfolio
Diátaxis is authored by Daniele Procida and is widely used across Canonical's documentation methodology. Its repository is built with Sphinx and hosted on Read the Docs, making it an authentic, high-relevance project for a candidate applying to Canonical.

---

## Documentation Structure Research

Based on inspection of the public repository (`evildmp/diataxis-documentation-framework`) and published site (`diataxis.fr`):

* **Documentation Engine & Hosting:** Built with Sphinx and published on Read the Docs (using a customized Furo theme).
* **Source & Project Layout:** The repository includes top-level directories such as `source/` (documentation source files), `extensions/`, `_static/`, `_templates/`, and `tests/`, alongside configuration and metadata files including `Makefile`, `requirements.txt`, `spelling_wordlist.txt`, `CITATION.cff`, and `.readthedocs.yaml`.
* **Top-Level Navigation Themes:** The site organizes guidance around *Start here*, *Applying Diátaxis* (Tutorials, How-to guides, Reference, Explanation, The compass, Workflow), *Understanding Diátaxis* (Foundations, The map, Quality), and *Colophon*.

---

## Existing Documentation Problem

On the **Colophon** page (`https://diataxis.fr/colophon/`) under *Citation and contribution*, readers are told they can reference the framework via `diataxis.fr` or `CITATION.cff` and submit a pull request or file an issue. However, for a first-time contributor who is not yet familiar with Git, GitHub pull requests, or Sphinx/reStructuredText (`.rst`) markup, there is no brief, beginner-friendly pointer on that page explaining how a non-programmer or first-time writer can propose a small text edit or clarify where to look before opening a pull request.

---

## Proposed Improvement

Add a concise **First-Time Contributors** subsection under *Citation and contribution* in the Colophon documentation that:

1. Clarifies that small text or clarity improvements do not require deep programming expertise—just accurate plain-text edits following existing page conventions.
2. Directs contributors to check open issues or repository discussions first to confirm scope before opening a pull request.
3. Links clearly to standard GitHub pull request / issue workflow guidance.

---

## Revised Documentation (Draft Proposed Addition)

Below is a draft addition written in reStructuredText (`.rst`) style to match Sphinx documentation conventions:

```rst
First-time contributors
----------------------

You do not need to be a software engineer to suggest a clarity, grammar, or
navigation improvement. If you spot an unclear passage or broken cross-reference:

1. Check existing `issues [https://github.com/evildmp/diataxis-documentation-framework/issues](https://github.com/evildmp/diataxis-documentation-framework/issues)`_
   and `discussions [https://github.com/evildmp/diataxis-documentation-framework/discussions](https://github.com/evildmp/diataxis-documentation-framework/discussions)`_
   to see if the topic is already being addressed.
2. Fork the repository on GitHub and make a focused edit in a new branch.
3. Open a pull request describing *what* changed and *why* it helps readers.
