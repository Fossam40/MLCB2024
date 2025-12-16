# Problemsets for MLCB2024

Here you will find my take on the problemsets of the MIT course MLCB2024. See bellow for details.

## Problemset 0 - Introduction (100% complete)
This problemset contains basic tensor manipulation problems, as well as Biopython exercices:
- CPU vs GPU storage of tensors.
- Indexing, slicing, broadcasting of tensors.
- Gradient computation.
- Fetching files from NCBI databases.
- Computing alignments.
- Parsing GenBank files.

## Problemset 1 - Single cell analysis (60% complete)
This problemset tackled data cleaning and interpretation of single-cell data.
- Doublet detection with Scrublet.
- Batch correction with k-means and Harmony.
- Cell type annotation.

## Problemset 2 - Protein folding and mutation prediction (100% complete)
Learnt how embeddings from protein language models can be used for transfer-learning, and about using Alphafold 2 and 3.
- Trained a classifier to detect membrane proteins based on ESM2 embeddings.
- Predicted mutation effects with ESM2 and PSSM.
- Compared Alphafold 2 and Alphafold 3 performance.
- Implemented a few-shot active-learning method to find best-performing protein mutants.


## Problemset 3 - Computation-assisted drug design (90% complete)
Learnt how different neural network architectures could be used to predict toxicity.
- Trained MLPs over the Tox21 dataset, using Morgan fingerprints as input.
- Trained RNNs over the Tox21 dataset, using SMILES strings as input.
- Trained GNN over the Tox21 dataset, using molecular representations as input.
- Implemented Equivariant Graph Neural Networks.
- Learned how to use the DiffDock diffusion model to produce candidate docking structures.