# scMGSH

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)

A novel multi-view deep learning framework designed to enhance generalizability in cell-type classification for single-cell RNA sequencing (scRNA-seq) data.

## Overview

scMGSH is a novel multi-view deep learning framework designed to enhance generalizability in cell-type classification. scMGSH first generates diverse representations of each cell by extracting embeddings from both Geneformer and scVI models, together with features from highly variable genes. These views are then projected and aligned in a shared latent space via contrastive learning, ensuring that multiple representations of the same cell are brought into close proximity. A multi-head self-attention module dynamically weights these views according to the specific characteristics of each cell type, yielding a unified embedding for classification. Finally, a mixture-of-experts classifier, incorporating a top-k expert selection and load-balancing mechanism, produces the final cell-type predictions.
![alt text](img.svg)

### Prerequisites

### Data Projection (Required First Step)

Before using scMGSH, you must first project your scRNA-seq data using the pretrained scVI and Geneformer models. scMGSH requires embeddings from both models as input.

1. **Project data using scVI pretrained model:**
   - Follow the [scVI data projection tutorial](https://chanzuckerberg.github.io/cellxgene-census/notebooks/analysis_demo/comp_bio_scvi_model_use.html)
   - This will generate scVI embeddings for your data
   - Save the embeddings (typically stored in `adata.obsm["scvi"]`)

2. **Project data using Geneformer fine-tuned model:**
   - Follow the [Geneformer data projection tutorial](https://chanzuckerberg.github.io/cellxgene-census/notebooks/analysis_demo/comp_bio_geneformer_prediction.html)
   - This will generate Geneformer embeddings for your data
   - Save the embeddings (typically stored in `adata.obsm["geneformer"]`)

3. **Prepare your data:**
   - Ensure your AnnData object contains:
     - `adata.obsm["scvi"]`: scVI embeddings
     - `adata.obsm["geneformer"]`: Geneformer embeddings

