# Sharp Replicability Bounds for Top-k Selection and Principal Component Analysis

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/sharp-replicability-bounds-for-top-k-selection-and-principal-component-analysis.html) | [DOI](https://doi.org/10.5281/zenodo.25791655)

Two teams receive independent samples and share a random seed. How many observations suffice for their answers to be accurate and identical? Selecting k of m bounded coordinates with each selected mean within α of or above the kth largest requires order k log²(m/k)/(ρ²α²) samples for disagreement probability ρ and k ≤ m/2. The lower bound holds for independent coordinates. For rank-k principal component analysis of centered Gaussians with spectrum in [1,2] and eigengap at least γ, the sharp rate for excess variance α per component is kd²/(ρ²α(γ+α)) in dimension d ≥ 2k. These rates are for constant confidence. We also determine the additive cost of higher confidence and extend the PCA rate to linear images of independent sub-Gaussian coordinates. We differentiate three-run majority probabilities to bound the total size of output gradients by the disagreement probability times the square root of sample size. Matching upper bounds use censored noisy rankings for selection and a midpoint contraction on the Grassmannian for principal components.

Research question: How much data do two independent runs need to select exactly the same top-k set or principal subspace with high probability? The guarantees combine accuracy with shared-seed replicability.

Keywords: replicability, principal component analysis, top-k selection, correlated sampling
