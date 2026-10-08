# Maintaining the publication collection

## Add a publication

1. Create `publications/<year>/<short-title>/`. Use a short, lowercase folder name with hyphens.
2. Copy `templates/publication.md` into that folder as `README.md` and replace its placeholders. Omit optional sections when there is no resource to link.
3. Add a `citation.txt` with the paper's citation. Prefer publisher-exported citation metadata, including DOI and page numbers when available.
4. Add a record to `publications.json`. Keep IDs unique, list authors in the published order, use `null` for unavailable links, and record which sources verify the metadata. Use `conference-paper`, `journal-article`, or `preprint` for the type.
5. Add a row to the root README's publication index, newest year first, and update its catalogued-paper count. Update the featured publication if desired.

For a preprint that later appears in a conference or journal, update the existing record and link both versions. Keep a separate entry only when it represents a distinct publication.

## Add related resources

Link code repositories and datasets from the publication page and structured record. If you add files such as slides or an author manuscript, store them in that paper's folder with descriptive names and document their sharing terms.

Keep large datasets, model weights, generated outputs, and local experiments in their appropriate repositories or external archives. This collection is the index connecting those resources.

## Verify metadata

Use the publisher's page or official conference record as the primary source. Record secondary-source information as reported until confirmed. Acceptance and proceedings publication are separate facts; track both accurately.

Keep missing metadata empty or omit it. Do not invent a DOI, publication date, page range, result, affiliation, or resource link.

## Local workflow

```powershell
git add README.md publications.json publications/
git commit -m "Add publication: short title"
git push
```

No package installation or build step is required. If Python is used for future tooling in this workspace, use the existing Conda `starGPU` environment.
