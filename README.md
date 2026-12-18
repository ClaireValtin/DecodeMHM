# DecodeMHM · Décodeur MHM

A learning tool for reading metabolic work-ups in inherited metabolic diseases (maladies héréditaires du métabolisme, interface in French).

**Open it:** https://clairevaltin.github.io/DecodeMHM/

## What it does

Enter a patient's results and the tool lists the abnormalities, explains them step by step, and ranks the diseases whose profile fits best.

- **Work-ups covered:** basic blood tests, amino acids (plasma, urine, CSF), urine organic acids and orotic acid, acylcarnitines, lysosomal and peroxisomal markers, sterols, CDG, purines, creatine, porphyrins (257 markers)
- **Four ways to enter results:** values with their reference ranges, simple ↑ / ↓ arrows, a pasted table, or a photo of the report
- **Ranked hypotheses:** for each one, what supports it, what goes against it, how to confirm it and the usual pitfall
- **Tests that help decide** between the leading hypotheses
- **Interactive pathways:** 34 metabolic pathway diagrams. Simulate an enzyme block and see which metabolites should rise or fall, colour the diagram with your own results, or play "find the block"
- **Practice mode:** randomly generated fictional cases, with a correction that shows what separates your answer from the right one
- **Reference pages:** 139 diseases or disease groups and 11 non-inherited causes (liver failure, fasting, valproate, poorly stored sample...), plus the causes of a rise or fall for each marker

## How to use

Open the link above. Nothing to install.

Reference ranges from the report always come first. If you leave them empty, the tool uses published ranges where it has them, mostly by age, so fill in the patient's age.

**Privacy:** results stay in your browser and nothing is saved. Photos are read on your own device; the first photo downloads the text-recognition module (Tesseract.js) from jsDelivr. Hide patient names anyway, and check every number after reading a photo.

## Sources and limits

Every disease–marker link shows its evidence on the disease page:

| Status | Links | Meaning |
|---|---|---|
| Sourced | 528 | A supporting passage or abstract was read while building the tool |
| Located | 253 | Found by automatic search in the source, passage still to be read |
| Deduced | 137 | Mostly "expected normal" results that no source states outright. Counts for half |
| Unsourced | 80 | Shown in grey, ignored by the ranking |

- Main source: [GeneReviews](https://www.ncbi.nlm.nih.gov/books/NBK1116/) (102 of the 150 profiles). The others rely on PubMed articles, sometimes read as abstracts only.
- Three French national protocols (PNDS) were read in part: urea cycle disorders, methylmalonic and propionic acidemia, homocystinuria. Where one was found to disagree with GeneReviews, the disease page says so.
- G2M emergency protocols are linked for each disease, but their text could not be opened, so it was not used.
- This checking was done by an AI (Claude), not by a biochemist. Mechanisms, clinical signs and pitfalls are a summary, only partly checked.
- Default reference ranges come from Labcorp, KK Women's and Children's Hospital and North Bristol NHS Trust, plus values cited in GeneReviews and the PNDS. A few are usual values without a source.
- The ranking measures how well a profile matches. It is not a probability, and its weights were chosen for teaching, not calibrated on patients.
- A normal work-up outside a crisis does not rule out a metabolic disease.

## Credits

Pathway diagrams: [WikiPathways, Inherited Metabolic Disorders community](https://www.wikipathways.org/communities/imd.html) (CC0). The drawings are unchanged; the colours, arrows and links are added by this tool.

## Disclaimer

**This tool is NOT validated for clinical or diagnostic use.** It is provided for research and educational purposes only, without any warranty.

## License & citation

© 2026 Rehioui Soufiyan. All rights reserved.

If this work helps you, please cite it or link back to this repository.
