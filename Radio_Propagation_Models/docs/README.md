# Documentation Guidelines

This document serves as the template for all future documentation that accompanies the Radio Propagation Models project. Adapt and expand the sections below when drafting tutorials, technical reports, validation notes, or publication-ready manuscripts.

## 1. Document Metadata
- **Title:** Use clear, descriptive titles (e.g., `Urban_Canyon_Loss_Model_Validation`). Separate words with underscores for source files and use Title Case for rendered outputs.
- **Author(s):** Include full names and affiliations where relevant.
- **Revision History:** Maintain a table tracking version, date (ISO 8601), author, and summary of changes.
- **Keywords:** Provide 4–6 keywords that capture the scope of the document (e.g., "mmWave", "path loss", "terrain diffraction").

## 2. File Naming Conventions
- Markdown files: `Topic_Audience_Version.md` (e.g., `LinkBudget_UserGuide_v1.md`).
- LaTeX sources: `topic-audience.tex`; compiled artefacts should be stored in `docs/output/` or excluded via `.gitignore`.
- Images and plots: place under `docs/media/` with descriptive snake_case names (e.g., `urban_path_loss.png`). Provide vector formats (`.pdf`, `.eps`) when possible.

## 3. Citation Requirements
- Cite foundational models, datasets, and standards using IEEE style within the text.
- Maintain a `references.bib` file within the document directory for LaTeX projects, or a `References` section in Markdown documents.
- For replicated results, cite the original publication and note any deviations in methodology or parameters.
- Include DOIs or permanent URLs where available to ensure traceability.

## 4. LaTeX Formatting Guidance
When preparing LaTeX documentation:
- Use the `article` class with the following common packages unless the journal or conference template dictates otherwise:
  ```latex
  \documentclass[11pt]{article}
  \usepackage{amsmath, amssymb}
  \usepackage{siunitx}
  \usepackage{graphicx}
  \usepackage{hyperref}
  \usepackage{cleveref}
  \usepackage{booktabs}
  ```
- Define commands for frequently used symbols (e.g., `\newcommand{\PL}{PL}` for path loss) to maintain consistency.
- Place raw data tables in `.csv` format within `data/` and import them using packages such as `pgfplotstable` when appropriate.
- Store compiled PDFs under `docs/output/` and exclude the directory from version control if outputs are large or auto-generated.

## 5. Structure Template
1. **Abstract:** Summarise objectives, methodology, and key findings in 150–200 words.
2. **Introduction:** Provide background, scope, and relevance to the project.
3. **Methodology:** Detail models, assumptions, simulation parameters, and experimental setups. Reference MATLAB scripts or functions by relative path.
4. **Results and Discussion:** Present figures, tables, and analysis. Use consistent units via `siunitx` and refer to figures with `\Cref` for automatic numbering.
5. **Conclusion and Future Work:** Highlight insights, limitations, and next steps.
6. **References:** Include citations adhering to the requirements above.
7. **Appendices (optional):** Reserve for derivations, supplementary plots, or extended tables.

## 6. Review Checklist
Before submitting documentation:
- [ ] Spelling and grammar checked (consider using MATLAB Editor or external tools).
- [ ] Figures labelled clearly with axis titles, units, and legends.
- [ ] Equations verified against MATLAB implementations.
- [ ] Citations cross-checked with the bibliography.
- [ ] Repository paths updated for scripts, data files, and figures.

## 7. Contribution Notes
- For substantial documentation tasks, create a dedicated subdirectory under `docs/` (e.g., `docs/itu_r_p1546/`). Include a `README.md` summarising the contents.
- Store intermediate notebooks or scripts under the corresponding `examples/` or `matlab/` directories and reference them from the documentation.
- Coordinate citation additions with the project maintainers to avoid duplicate or inconsistent sources.

Adhering to this template will keep project documentation coherent, reproducible, and ready for future publication or stakeholder review.
