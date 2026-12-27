# Dimensionality Reduction Playground

A single-file demonstration of PCA, LDA, QDA and t-SNE for students.

## Run it

Open `dimensionality_reduction_playground.html` in a modern browser. No installation, server or network access is needed, and nothing is stored.

## Use it

1. Pick an example, generate a random dataset, or edit the table.
2. Choose a method and its settings.
3. Press **Run**. After any change, press **Run** again.
4. Hover or tap points to see the original sample. Click a row number to circle that sample.
5. Use **Side by side** to compare the methods you have run on the current dataset.

| Method | Type | What it shows | Limits |
|---|---|---|---|
| PCA | Unsupervised, linear | 2D or 3D projection, explained variance, loadings | Ignores class labels |
| LDA | Supervised, linear | Directions that separate classes, coefficients | At most C−1 components |
| QDA | Supervised **classifier** | Curved decision regions, 2σ ellipses, confusion matrix | Regions are drawn on a 2D plane |
| t-SNE | Unsupervised, nonlinear | Animated 2D or 3D embedding, KL divergence | Gaps, sizes and axis values have no direct meaning |

## Classroom experiments

- **Noise hides the classes:** run PCA, then LDA. Then turn on *Standardize features* and run PCA again. What changed?
- **Curved boundary:** run QDA with *Show linear boundary*. Raise *Regularization* to 1. What happens to the curve?
- **Nested rings:** compare PCA, LDA and t-SNE. Run QDA on the features x1 and x2.
- **Five clusters:** run t-SNE with perplexity 5, 30 and 60. Then change only the seed.
- **Overfitting:** generate 16 samples, 14 features, 4 classes and run LDA. Also try Separation 0.

## Method notes

- Features can be standardized (z-score) before any method.
- Missing or non-numeric cells are filled with the column mean, or the row is dropped. Rows without a class are skipped by LDA and QDA.
- **PCA:** Jacobi eigen-decomposition of the sample covariance matrix.
- **LDA:** solves S_b w = λ S_w w using a Cholesky factor of S_w. A small ridge is added if S_w is nearly singular.
- **QDA:** one Gaussian per class with sample covariance and class-frequency priors. *Regularization* blends each covariance toward a circle.
- **t-SNE:** exact O(n²) version with perplexity search, early exaggeration, momentum and adaptive gains. A fixed seed gives repeatable results.

## Limits

- Up to 14 features and 600 rows. t-SNE slows down noticeably at several hundred rows.
- Accuracy figures are measured on the training data, so they are optimistic.
- The example datasets are synthetic. The "Flowers" set only imitates the shape of the classic iris data.

## Checks performed

On the six built-in examples, PCA eigenvalues and LDA ratios matched NumPy/SciPy to within 1e-12. QDA and shared-covariance training accuracy matched scikit-learn.
