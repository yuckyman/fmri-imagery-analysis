# fmri-imagery-analysis

fMRI visual imagery analysis — built to demonstrate neuroimaging analysis skills for the Monzel Lab PhD application.

---

## Project Goals

- Demonstrate practical competence in fMRI preprocessing, GLM, and multivariate analysis pipelines
- Replicate and extend foundational visual imagery decoding studies (Haxby 2001, Miyawaki 2008)
- Implement representational similarity analysis (RSA) to compare neural geometry across imagery and perception conditions
- Produce clean, well-documented notebooks suitable for a research portfolio

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Python 3.10+ | Primary language |
| [Nilearn](https://nilearn.github.io/) | fMRI data loading, masking, GLM, decoding |
| [nibabel](https://nipy.org/nibabel/) | NIfTI/CIFTI image I/O |
| [fMRIPrep](https://fmriprep.org/) | BIDS-compliant preprocessing pipeline |
| NumPy / SciPy | Numerical computing and stats |
| scikit-learn | Classification, cross-validation |
| matplotlib / seaborn | Visualization |

---

## TODO

### Haxby 2001 — Visual Category Decoding
- [ ] Download and inspect the Haxby 2001 dataset (via `nilearn.datasets`)
- [ ] Run a GLM to estimate per-condition beta maps
- [ ] Train a multi-class classifier (SVC) on ventral temporal cortex
- [ ] Cross-validate and report accuracy per category
- [ ] Visualize weight maps on the cortical surface

### Miyawaki 2008 — Visual Image Reconstruction
- [ ] Obtain or simulate a pixelwise encoding dataset
- [ ] Fit a voxel-wise encoding model (linear regression per voxel)
- [ ] Invert the encoding model to reconstruct stimulus images from held-out BOLD responses
- [ ] Evaluate reconstruction quality (correlation, SSIM)
- [ ] Visualize original vs. reconstructed stimuli

### RSA — Representational Similarity Analysis
- [ ] Compute pairwise neural RDMs (representational dissimilarity matrices) for imagery and perception conditions
- [ ] Compute model RDMs (e.g., pixel-level, semantic, DNN feature space)
- [ ] Compare neural and model RDMs using Spearman rank correlation
- [ ] Test significance via permutation
- [ ] Visualize RDMs and MDS embeddings

---

## Repository Structure

```
fmri-imagery-analysis/
├── notebooks/        # Analysis notebooks (one per study/analysis)
├── README.md
```

---

## References

- Haxby et al. (2001). Distributed and overlapping representations of faces and objects in ventral temporal cortex. *Science*, 293(5539), 2425–2430.
- Miyawaki et al. (2008). Visual image reconstruction from human brain activity using a combination of multiscale local image decoders. *Neuron*, 60(5), 915–929.
