# Backdoor Defense Research: Paper and Thesis Artifacts

This repository is the archival companion to [**backdoor-toolbox**](https://github.com/mr-pylin/backdoor-toolbox). It contains the LaTeX source of the ISeCure paper, the Persian M.Sc. thesis, the thesis defense presentation, and the figures used in the documents. The executable implementation, training routines, experiment configurations, checkpoints, and evaluation utilities live in the companion code repository.

**Paper:** <https://www.isecure-journal.com/article_240527.html>  
**DOI:** <https://doi.org/10.22042/isecure.2026.240527>  
**Code:** <https://github.com/mr-pylin/backdoor-toolbox>  
**This repository:** <https://github.com/mr-pylin/backdoor-defense-research>

## Repository purpose

This repository is intended for readers who want the manuscript, thesis, presentation, and publication figures rather than the runnable code. It is organized around two main folders: `paper/` for the ISeCure journal manuscript and `thesis/` for the M.Sc. thesis and defense slides.

## Contents at a glance

| Path | Description |
| :--- | :--- |
| `paper/` | ISeCure manuscript source, bibliography, and paper figures |
| `paper/Source/main.tex` | Main LaTeX source for the journal paper |
| `paper/Source/references.bib` | Bibliography database used by the paper |
| `paper/Source/figures/` | Paper figures, including main pipeline, trigger examples, Grad-CAM visualizations and ... |
| `paper/Style/` | ISeCure v24 class and auxiliary style files required by the LaTeX source |
| `thesis/` | Persian M.Sc. thesis and defense presentation |
| `thesis/main.docx` | Editable thesis manuscript |
| `thesis/main.pptx` | M.Sc. thesis defense slides |
| `README.md` | This file |

## Paper

**Title:** Backdoor Defense via Aggregation of Outsourced Models using Multi-Stage Knowledge Distillation  
**Authors:** Amirhossein Heydari, Azadeh Mansouri, and Ahmad Mahmoudi-Aznaveh  
**Journal:** ISeCure, Volume 18, Issue 3, 2026, pp. 255-266  
**DOI:** 10.22042/isecure.2026.240527  

The paper studies backdoor defense in outsourced training scenarios. It assumes that multiple teacher models may be untrusted and potentially backdoored, and that the defender has only a small trusted clean dataset and no knowledge of the trigger or the original training process. The proposed defense uses a two-stage knowledge-distillation pipeline: first, a Teacher-Aggregation model is trained from the averaged logits of the outsourced teachers; second, the aggregated knowledge is distilled into a lightweight student model. The paper evaluates the method on MNIST and CIFAR-10 and compares it with soft-voting and hard-voting ensemble defenses.

## Thesis

**Persian title:** دفاع در برابر حملات در پشتی از طریق تجمیع مدل‌های برون‌سپاری‌شده با استفاده از تقطیر دانش  
**English title:** Backdoor Defense via Aggregation of Outsourced Models using Knowledge Distillation  
**Degree:** M.Sc. in Computer Engineering - Artificial Intelligence and Robotics  
**Institution:** Kharazmi University, Faculty of Engineering, Department of Electrical and Computer Engineering, Tehran, Iran  
**Date:** Ordibehesht 1405 (Spring 2026)  
**Supervisor:** Dr. Azadeh Mansouri, Associate Professor, Kharazmi University  
**Advisor:** Dr. Ahmad Mahmoudi-Aznaveh, Assistant Professor, Shahid Beheshti University  
**Defense committee:** Dr. Manoochehr Kelarestaghi and Dr. Atieh Monemi

The thesis extends the paper with a fuller treatment of backdoor attacks, threat models, trigger types, ensemble learning, knowledge distillation, experimental setup, results, and discussion. The manuscript is written in Persian and follows Kharazmi University formatting.

## Defense pipeline

The proposed defense operates under a low-privilege and realistic threat model:

- The defender has access to multiple outsourced teacher models but no control over their training data or training process.
- Any teacher may be backdoored, and the trigger type, size, location, visibility, and target class are unknown.
- A small trusted clean dataset is available for aggregation and distillation.
- The defender does not know the original outsourced data subsets.

The pipeline has four conceptual stages:

1. **Stage 1 - Clean baseline:** Train a clean reference model on the original clean training set.
2. **Stage 2 - Simulated poisoned teachers:** Train multiple outsourced teacher models on poisoned subsets to represent untrusted service providers.
3. **Stage 3 - Baseline ensemble defense:** Evaluate soft voting and hard voting over the teacher models.
4. **Stage 4 - Proposed defense:**  
   **Stage 4.1 - Aggregation:** Average teacher logits and train a Teacher-Aggregation model using a combined KL-divergence and cross-entropy loss on the trusted clean set.  
   **Stage 4.2 - Distillation:** Transfer the aggregated knowledge to a lightweight student model using the same combined loss.

The final student model is intended to suppress backdoor behavior while remaining suitable for edge deployment or downstream fine-tuning.

## Experimental snapshot

The experiments use MNIST and CIFAR-10, with `N = 7` teacher models and a poisoning ratio of `gamma = 0.01`. All teachers are assumed to be backdoored and target the same class, making the evaluation a worst-case setting.

Key results reported in the paper and thesis include:

- **MNIST:** soft voting reduces ASR to `0.172`, hard voting to `0.056`, while the Teacher-Aggregation and student models reach ASR `0.001` with CDA `0.989` and R-ACC `0.986`.
- **CIFAR-10:** the Teacher-Aggregation model reaches ASR `0.026`, and the student model reaches ASR `0.054`; hard voting reaches ASR `0.051`. Clean accuracy is lower than on MNIST because of the limited trusted clean subset and the complexity of CIFAR-10.
- **Model size:** the final student model has about `2.8M` parameters, compared with `7 × 8.2M = 57.4M` parameters for the baseline ensemble of seven teacher models.

> These numbers are a summary. The exact tables, per-model results, and discussion are in the paper and the thesis.

## Building the paper

The manuscript uses the ISeCure v24 class. `paper/Source/main.tex` loads `paper/Style/isecure-v24` and related style files.

### Prerequisites

You need a TeX distribution providing `pdflatex` and `bibtex`. On Windows, [MiKTeX](https://miktex.org/download) is the easiest option.

1. Download and install MiKTeX from <https://miktex.org/download>.
2. Restart your terminal so the updated `PATH` is picked up.
3. Verify the install:

   ```powershell
   pdflatex --version
   bibtex --version
   ```

4. Install the extra packages this paper needs (scalable fonts are required - `microtype` font expansion fails on bitmap fonts):

   ```powershell
   miktex packages install cm-super
   miktex packages install lm
   initexmf --mkmaps
   initexmf --update-fndb
   ```

   If MiKTeX prompts to install missing packages on first build, accept, or enable auto-install in **MiKTeX Console → Settings → Always install missing packages on-the-fly**.

On Linux/macOS, install TeX Live instead (`sudo apt install texlive-full` or the MacTeX pkg) and skip the MiKTeX steps.

### Build

A typical build sequence is:

```powershell
cd paper\Source\
pdflatex -output-directory=..\Output main.tex
bibtex ..\Output\main
pdflatex -output-directory=..\Output main.tex
pdflatex -output-directory=..\Output main.tex
```

The result is `paper/Output/main.pdf`. Run from `paper/Source/` so that relative figure and bibliography paths resolve correctly.

The bibliography uses `unsrt` and `references.bib`. Figure paths are resolved from `paper/Source/figures/` and `paper/Style/`. Line numbers are enabled by default through the `lineno` package and its math-environment patches; comment out the relevant block in `main.tex` if you want a clean review copy without line numbers.

## Viewing the thesis and slides

Open `thesis/main.docx` in Microsoft Word or LibreOffice Writer and export it to PDF for a fixed-layout copy. Open `thesis/main.pptx` in PowerPoint or LibreOffice Impress.

The Persian text in the thesis uses **B Titr**, **IRANSansDN**, and **B Nazanin**. These fonts are not bundled with the repository - install them on your system before opening the files, or substitute a Persian-capable font. If the original fonts are unavailable, right-to-left text, line breaks, and page layout may change.

## Companion code repository

All attack and defense implementations, training routines, configuration files, model checkpoints, metrics, feature-map visualizations, and Grad-CAM utilities are in:

<https://github.com/mr-pylin/backdoor-toolbox>

Use the code repository to reproduce experiments or run new ones. This repository is for the manuscript, thesis, presentation, and publication figures. For exact reproduction, preserve the random seeds, dataset splits, trigger configurations, teacher checkpoints, and hyperparameters described in the paper and code repository.

## Citation

If you use this repository or build upon the proposed defense method in academic research, please cite the following publication:

**Heydari, A., Mansouri, A., & Mahmoudi-Aznaveh, A. (2026).** Backdoor Defense via Aggregation of Outsourced Models using Multi-Stage Knowledge Distillation. *ISeCure, 18*(3), 255-266.

- **Paper:** <https://www.isecure-journal.com/article_240527.html>
- **DOI:** <https://doi.org/10.22042/isecure.2026.240527>
- **Repository:** <https://github.com/mr-pylin/backdoor-defense-research>

### BibTeX

```bibtex
@article{heydari2026backdoor,
  title   = {Backdoor Defense via Aggregation of Outsourced Models using Multi-Stage Knowledge Distillation},
  author  = {Heydari, Amirhossein and
             Mansouri, Azadeh and
             Mahmoudi-Aznaveh, Ahmad},
  journal = {ISeCure},
  volume  = {18},
  number  = {3},
  pages   = {255--266},
  year    = {2026},
  doi     = {10.22042/isecure.2026.240527}
}
```

## Academic context

| Role | Name & affiliation |
| --- | --- |
| **University** | [Kharazmi University](https://khu.ac.ir/en) - Faculty of Engineering, Department of Electrical and Computer Engineering |
| **Supervisor** | Dr. Azadeh Mansouri, Associate Professor - [profile](https://eng.khu.ac.ir/cv.php?slc_lang=en&sid=60&cv=307) · [Google Scholar](https://scholar.google.com/citations?user=eK03yPgAAAAJ&hl=en&oi=ao) |
| **Advisor** | Dr. Ahmad Mahmoudi-Aznaveh, Assistant Professor, Cyberspace Research Institute, Shahid Beheshti University - [profile](https://cri.sbu.ac.ir/~a_mahmoudi) · [Google Scholar](https://scholar.google.com/citations?user=HlT_NN4AAAAJ&hl=en&oi=ao) |
| **Defense committee** | Dr. Manoochehr Kelarestaghi - [profile](https://eng.khu.ac.ir/cv.php?cv=315&slc_lang=en) · [Google Scholar](https://scholar.google.com/citations?user=OlhHVuAAAAAJ&hl=en) |
| | Dr. Atieh Monemi - [profile](https://eng.khu.ac.ir/cv.php?cv=16144&slc_lang=en) · [Google Scholar](https://scholar.google.com/citations?hl=en&user=098r0dMAAAAJ) |

## Contact

**Amirhossein Heydari**  
GitHub: <https://github.com/mr-pylin>  
Email: <amirhosseinheydari78@gmail.com>
