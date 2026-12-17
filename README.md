# LC3 report — Version 3: narrative results restructuring

Upload this ZIP directly into Overleaf (New Project > Upload Project). Select `main.tex` and pdfLaTeX. Biber is invoked automatically by Overleaf. All original report source files and image assets from the supplied ZIP remain in the project (including unused drafts); the active text uses the original selected section files, with design edits. Original duplicated transitional results text is archived under `Sections/Not used/Original Main results section.tex`.

## Editing
- `reportstyle.sty`: fonts, geometry, colours, heading hierarchy, objective navigation, table styles, TOC and page counters.
- `layouts.tex`: reusable two-column environment, key figures, information boxes, image/text layout and galleries.
- `frontmatter.tex`: abstract, at-a-glance statistics, partners, abbreviations and compact contents.
- `Sections/Title Page.tex`: cover; logos are in `Sections/Images/Logos` (supplied images, white space trimmed only).
- `Sections/Main results section.tex` and `Sections/Intervention Pathway 1.tex` through `3.tex`: one results chapter with three numbered objectives, unnumbered narrative transitions and thirteen creative-solution boxes. Six action levers remain in the framework, not as repeated headings. Original concept illustrations appear in the main text with academic captions; full-size versions remain in the appendix (labels ending `-detail`). Existing source images and appendix tables are retained. Some concepts have no standalone illustration in the source.
- `references.bib`: original bibliography, unchanged. Biber reports six duplicate entry keys; the first entry for each key is used. Please resolve these before final submission.

## Palette
CWSC screenshot-derived teal #005662 and yellow #FFD404, with muted green #3D7B52 as an objective accent, plus light tints and neutral text/white. Original artwork is not recoloured. Colours are sampled/selected for the report, not certified official brand specifications.

## Layout commands
`\begin{twocoltext} ... \end{twocoltext}` for text columns.
`\begin{insightbox}[Optional heading] ... \end{insightbox}` for a highlighted insight.
`\begin{validationbox} ... \end{validationbox}` for research conditions.
`\begin{distinctionbox} ... \end{distinctionbox}` for important qualifications.
`\begin{partnerbox} ... \end{partnerbox}` for Swisscontact alignment or partner notes.
`\conceptimage{filename}{short caption}{full caption}{label}` for use inside `\conceptpair{...}{...}` or `\concepttrio{...}{...}{...}`.
`\fullwidthfigure[height]{filename}{short caption}{full caption}{label}` for analytical figures.
`\statrow{number}{description}{number}{description}{number}{description}` for three headline statistics.

## Page budget
The compilation log prints both MAIN BODY and MAIN BODY PLUS REFERENCES. Target 30, maximum 33; cover, front matter and appendix excluded. Reference-count rule remains unconfirmed, so both counts are provided.

## Before submission
This is a design/content migration, not a substantive fact-check or final copyedit. Check draft wording, consistency of the framework's labels, AI-generated image attribution, reference duplicates, and original source claims. The original detailed landscape appendix is retained; some inherited spacing/line-breaking warnings remain. Review image readability at full size, especially complex moodboards, and the final page budget after editing. Verify logos and date with the team.

## Version 3 migration audit
- All thirteen concepts retain their substantive descriptions and all previously embedded concept illustrations. The digital and physical loyalty formats are two versions of one concept.
- The original six detailed validation blocks and six potential-partner paragraphs were transferred into the corresponding objective appendices B–D. The detailed audience-research method for posters and videos was moved to Appendix B. The three strategic alignment paragraphs now appear in a consolidated table in Appendix E. References to Swisscontact as an evidence source remain in the narrative.
- Original source files before restructuring are retained in `Sections/Not used/Before results restructuring/`. These are inactive.
- Corrected four inconsistencies: three rather than four demand-quality concepts; hearsay rather than documented unsuccessful LC3 trials; completed the Golden Ticket research question about frequency and type of prizes; consolidated duplicate cement-strength sections into Appendix A, retaining both former cross-reference labels.
- Clarified the conditional performance claim for hollow blocks in the cultural-event concept. Expanded the Mason Day main-text description using the existing appendix.
- All 12 existing appendix table environments containing data (11 tabular/tabularx blocks and one longtable) were compared against the preceding version and retained verbatim; one strategic-alignment table was added. All existing appendix labels remain.
- Final local compile: 22 main-body pages, 24 including references, 63 physical PDF pages including front matter and appendices. Checked rendered results and selected appendix pages. Six pre-existing duplicate bibliography keys and inherited minor layout warnings remain; substantive claims not independently verified.
- New reusable components: `\begin{solutionbox}{Title} ... \end{solutionbox}` and `\solutionimage{Figure component}{Text}`. Boxes are kept together to prevent orphan titles.


## Version 6: portrait appendix and solution navigation

Every solution has a provisional target audience and links to its validation table and full-size figures where available. The appendix now uses portrait A4 pages. The ten five-column hypothesis tables were reformatted as 34 records without removing the five original fields. The original landscape appendix is preserved in `Sections/Not used/Before portrait appendix/appendix-landscape.tex`. The older draft stakeholder-map image is still in `Sections/Images/Targets Intervention.png`. The new audience index reflects the current solution descriptions; align the labels in the original framework image (Figure 4) with these during the team review.

Compile with pdfLaTeX and Biber. All table and figure cross-references are automatic. Main body: 27 pages; with references: 30 pages in this build.
