<p align="center"><img src="assets/afribiolink-scientific-logo.png" alt="Afribiolink Scientific logo" width="260"></p>

<h1 align="center">Amplicon Primer Designer</h1>

<p align="center"><b>Afribiolink Academy</b> · Afribiolink Scientific</p>

<p align="center">
  <a href="https://afribiolinks.github.io/apd/">Live site</a> ·
  <a href="https://afribiolinks.github.io/apd/primer-designer.html">Open the tool</a> ·
  <a href="https://afribiolinks.github.io/apd/user-guide.html">User guide</a> ·
  <a href="https://afribiolinks.com">afribiolinks.com</a>
</p>

---

A free tool for designing PCR, qPCR and sequencing primers in the browser. Load one template, or many sequences of the same gene, and the tool returns **five primer pairs ranked by score**, each with Tm, annealing temperature, GC content, length, secondary-structure energies and a score from 0 to 100.

![The Primer Designer start screen](assets/screens/start.png)

## Features

**Single template mode**
- Load by GenBank accession, gene symbol plus organism, pasted sequence, or file upload
- Reads FASTA, GenBank, EMBL, SnapGene `.dna`, Sanger `.ab1`, plain text, CSV/TSV and `.gz`
- Presets for PCR (150–1,500 bp), qPCR, sequencing and long amplicons
- Target region and CDS-based placement

**Universal primers mode**
- 2–500 sequences, aligned or unaligned (FASTA, Clustal, Stockholm, PHYLIP, NEXUS, GenBank, accession lists)
- Built-in alignment with automatic orientation detection
- IUPAC degenerate primers with a degeneracy limit and a conserved 3′ end
- Coverage per primer and pair, and a binding-site viewer showing which sequences each primer misses

**Results**
- Nearest-neighbour Tm with salt, Mg²⁺ and dNTP correction; suggested Ta
- Hairpin, self-dimer and cross-dimer ΔG; 3′ stability; off-target matches in the template
- Score, Excellent/Good/Fair/Poor rating and star rating
- Amplicon map, simulated agarose gel and sequence viewer
- Copy a primer, a pair (with gene name and direction), the full table, or FASTA

![Universal primer results](assets/screens/universal-results.png)

## Repository contents

| File | Purpose |
|---|---|
| `index.html` | Introduction (home) page |
| `user-guide.html` | Full user guide |
| `primer-designer.html` | The Primer Designer tool (a single self-contained file) |
| `assets/` | Logo, favicon, shared stylesheet and screenshots |
| `examples/example-universal-24-sequences.fasta` | 24 simulated sequences for trying universal mode |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Publish on GitHub Pages

1. Create a public repository named `apd` under the `afribiolinks` account. GitHub Pages on a free account needs a public repository.
2. Click **Add file › Upload files**, then drag in **everything inside this folder**, including the `assets` and `examples` folders and the `.nojekyll` file. Commit the upload.
   - `.nojekyll` is hidden on some computers. If it doesn't upload, create it on GitHub with **Add file › Create new file**, name it `.nojekyll`, leave it empty and commit.
3. Go to **Settings › Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose the `main` branch and the `/ (root)` folder, then **Save**.
4. After a minute or two, the site is live at `https://afribiolinks.github.io/apd/`.

**Using your own domain (optional).** In **Settings › Pages › Custom domain**, enter a subdomain such as `primers.afribiolinks.com`, then add a `CNAME` record at your domain provider pointing to `afribiolinks.github.io`.

## Use it offline

Download `primer-designer.html` and open it in any modern browser. Everything works without a connection except NCBI accession lookups.

## Privacy

All calculations run in the browser. Sequences are not uploaded anywhere. The only network requests are to NCBI E-utilities, when you ask the tool to fetch records by accession, and to Google Fonts for the typefaces.

## Methods

- Tm: SantaLucia (1998) unified nearest-neighbour parameters, with Mg²⁺ converted to a Na⁺ equivalent (von Ahsen et al., 2001)
- Ta: Rychlik et al. (1990)
- Universal alignment: semi-global alignment with affine gaps to a reference sequence

See the [user guide](user-guide.html#methods) for details. Primer designs are computational predictions: check specificity with [NCBI Primer-BLAST](https://www.ncbi.nlm.nih.gov/tools/primer-blast/) and optimise conditions in the lab before use.

## Citation

> Afribiolink Academy (2026). *Amplicon Primer Designer*. Afribiolink Scientific. https://afribiolinks.com

## Contact

| | |
|---|---|
| Programme | Afribiolink Academy |
| Organisation | Afribiolink Scientific |
| Email | [contact@afribiolinks.com](mailto:contact@afribiolinks.com) |
| Website | [afribiolinks.com](https://afribiolinks.com) |

## Licence

No licence has been chosen yet. Until one is added, others may view the code but have no right to reuse it. To add one, use **Add file › Create new file**, name it `LICENSE`, and pick a template such as MIT.

© 2026 Afribiolink Scientific
