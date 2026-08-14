# Pre-release checklist

Complete these items before making the repository public or citing it in the manuscript.

- [ ] Replace the generic author entry in `CITATION.cff` with the final author list.
- [ ] Create the public Git repository and record its permanent URL.
- [ ] Deposit the reproducibility data archive in Zenodo, Figshare, OSF, or another persistent archive.
- [ ] Add the final data DOI/URL to the manuscript and README where appropriate.
- [ ] Confirm whether NEMA coordinates may be redistributed. If not, keep `data/restricted/nema_flood_locations.csv` out of Git and out of the public data archive.
- [ ] Confirm whether the 14,998 reference coordinates may be redistributed. If not, provide a de-identified/derived reproducibility table only to the extent permitted.
- [ ] Verify that no private tokens, passwords, Earth Engine project IDs, Google Drive paths, or local absolute paths occur in the repository.
- [ ] Execute the notebook from a clean environment using the archived reproducibility package.
- [ ] Confirm that `VERIFY_PUBLISHED_RESULTS = True` completes without an integrity error.
- [ ] Inspect `results/reproducibility_manifest.json` and retain it in the archived release.
- [ ] Create a tagged release (recommended: `v1.0.0`).
- [ ] Mint the archive DOI after the tagged release is final.
- [ ] Replace the pre-deposit Code and Data Availability text with the post-deposit wording.
