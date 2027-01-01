# Journal AI Policy Tracker (2026)

Structured, source-linked summary of **13 major publisher and academic AI-image, figure, and peer-review disclosure policies** (11 international publishers + 2 national academic guidelines).

> **Last reviewed:** 2026-12-26 (each publisher's own effective/revision date is tracked separately in `policies/policies.json`).  
> **Disclaimer:** This is an independent community reference table summarizing public policy documents. It does **not** constitute legal advice and does **not** claim endorsement or journal approval of any specific software tool. Always check the target journal's author instructions before submission.

## Interactive Comparison Table

For a searchable web view with copyable bilingual disclosure statement templates, see [yila.ai/publications#check](https://yila.ai/publications#check).

## Covered Policies (13 Total)

### Major International Publishers (11)
| Publisher | Key Highlights (Summary Only — Check Primary Source) | Primary Policy Source |
| :--- | :--- | :--- |
| **Elsevier** | Updated 2026-06 & 2026-12: allows AI-assisted explanatory diagrams with caption & disclosure; primary research images barred from AI creation/alteration; **graphical abstracts ban general-purpose GenAI** (ChatGPT/DALL-E/Midjourney) and require dedicated scientific/professional illustration tools under a plan permitting journal publication + caption credit. | https://www.elsevier.com/about/policies-and-standards/generative-ai-policies-for-journals |
| **Cell Press** | Graphical abstracts ban general-purpose GenAI, allow GenAI features inside dedicated scientific illustration tools (BioRender must comply with template & license), must differ from in-article figures and contain no data items; check in-article figure rules per journal. | https://www.cell.com/pb-assets/journals/trends/GA_guide.pdf |
| **Science (AAAS)** | Sept 2026 PDF: text drafting allowed with Acknowledgments model/version disclosure; clarity-only edits need no disclosure; **purely illustrative diagrams NOT allowed without editor approval** (no blanket roadmap exemption); **pasting peer-review reports into LLMs to generate/augment rebuttals is NOT allowed**. | https://www.science.org/content/page/science-journals-editorial-policies |
| **Springer Nature** | Distinguishes verifiable, credited sources/author drafts (human-verified + model/purpose disclosed in AI declaration & captions) from prompt-only AI images (not allowed). Verify current wording per journal. | https://www.nature.com/nature-portfolio/editorial-policies/ai |
| **Wiley** | Check target journal rules; generative AI generally prohibited for creating/altering research data images; disclose qualifying tools transparently. | https://authorservices.wiley.com/ethics-guidelines/index.html |
| **ACS** | Generative AI tools cannot be listed as authors; disclose substantive use in Methods/Acknowledgments and protect confidential manuscripts/reviews. | https://publish.acs.org/publish/publishing_policies |
| **Taylor & Francis** | Permits disclosed assistive AI under human responsibility; bars AI image fabrication/manipulation of primary research data. | https://authorservices.taylorandfrancis.com/editorial-policies/defining-authorship-research-misconduct/ |
| **IEEE** | Requires disclosure of AI-generated text/content and prohibits uploading unpublished manuscripts to public AI systems during peer review. | https://journals.ieeeauthorcenter.ieee.org/become-an-ieee-journal-author/publishing-ethics/guidelines-and-policies/submission-and-peer-review-policies/ |
| **PLOS** | Transparency-first disclosure for AI assistance in writing/code/visualization; primary data images must remain authentic and unmodified. | https://journals.plos.org/plosone/s/ethical-publishing-practice |
| **Frontiers** | Requires clear acknowledgment of any generative AI technology used (name, version, source) and human accountability for accuracy. | https://www.frontiersin.org/guidelines/policies-and-publication-ethics |
| **MDPI** | Requires full disclosure of generative AI tools in Acknowledgments/Methods; AI tools cannot author or fabricate primary research figures. | https://www.mdpi.com/ethics |

### National Academic Guidelines (2)
| Guideline | Key Update |
| :--- | :--- |
| **China ISTIC AIGC Boundary Guide 4.0** (presented 2026-11-27) | Explanatory diagrams & reproducible data plots conditionally allowed; evidentiary images barred from creation/local masking; **graphical abstracts shifted from 3.0's blanket ban to conditionally allowed** (if permitted by journal, human-reviewed, disclosed); qualitative research bars replacing human interviewees with AI. |
| **China Graduate Education Society Guideline** (2026-05-14) | Art. 4 (applicant responsibility, advisor review), Art. 7 (mandatory 7-item AI Usage Declaration: tool, version, URL, purpose, stage, parameters, verification), Art. 8 (defense AI questioning), Art. 11 (up to degree revocation). |

## Repository Structure

```text
journal-ai-policy-tracker/
├── policies/policies.json      # Machine-readable policy matrix (audited 2026-12-26)
├── docs/index.md               # ReadTheDocs / MkDocs landing page
├── CITATION.cff                # Citation File Format for Zenodo / OpenAIRE DOI archiving
├── mkdocs.yml                  # ReadTheDocs / GitHub Pages build config
└── .readthedocs.yaml           # ReadTheDocs v2 config
```

## Contributing Corrections

Publishers revise AI policies frequently. Pull requests updating a policy entry **must include**:
1. Direct primary source URL (official publisher policy page or PDF).
2. Revision/effective date printed on the source document.
3. Short verbatim or faithfully paraphrased summary — no speculation or tool-endorsement claims.

## License

MIT License — see `LICENSE`.
