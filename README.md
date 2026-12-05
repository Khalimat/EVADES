# EVADES

Code, data and figure-generation scripts for the paper:

> Murtazalieva K, Karatzas E, Yang ALJ, Corona F, Wang J, Typas A, Finn RD (2026).
> **Mechanisms of action and evolutionary relationships of phage anti-defence proteins.**
> *Life Science Alliance* 10(1): e202603724. https://doi.org/10.26508/lsa.202603724

## About the paper

Bacteriophages encode anti-defence proteins (ADPs) to get past bacterial immune
systems, but how most ADPs work is still unknown. In this study we used
computational structural approaches, mainly AlphaFold3 co-folding and
structure-based homology searches, to:

- **Predict mechanisms of action for 19 uncharacterised ADPs** by co-folding them
  with the bacterial defence proteins they inhibit.
- **Link ADPs to defence triggers.** Many ADPs inhibit one defence system but
  activate another. We compared ADPs with known defence triggers and examined
  DNA-mimic ADPs co-folded against bacterial defence proteins.
- **Trace ADPs into eukaryotic viruses.** We found structural homologues of
  20 phage ADPs in eukaryotic viruses. A nucleotidyltransferase (NTase) is
  predicted to keep an analogous function.

Together, the results suggest that immune-evasion strategies may be conserved
between prokaryotic and eukaryotic viruses.

Predicted interactions can be browsed at
https://www.ebi.ac.uk/finn-srv/evades/protein_list/.

## Repository structure

```
Analysis/
├── data_collection/          Pfam annotation of ADPs
├── preprocessing/            FASTA / AlphaFold3 JSON input generation
├── run_alphafold3/           AlphaFold3 CPU/GPU pipelines and qDockQ scoring
├── foldseek_search/          Foldseek structural searches
├── triggers/                 Sequence and structure comparison of ADPs with defence triggers
├── hom_eukaryotic_viral_db/  Foldseek search of ADPs against eukaryotic viral proteins
└── ADP_homologs/             ADP homologue collection and taxonomy (Figure 3B)
Figures/
├── figure_putative_MoAs/     Predicted mechanisms of action
├── figure_ORF55/             ORF55 figure
├── figure_NTase/             Nucleotidyltransferase figure
├── sup_figure_*/             Supplementary figures (each with its own README where applicable)
└── final_figures/tiff/       Final main and supplementary figures (TIFF)
```

See [`Analysis/README.md`](Analysis/README.md) for how the analysis sections map
to the paper.

## Citation

If you use this code or data, please cite:

Murtazalieva K, Karatzas E, Yang ALJ, Corona F, Wang J, Typas A, Finn RD (2026).
Mechanisms of action and evolutionary relationships of phage anti-defence proteins.
*Life Science Alliance* 10(1): e202603724. doi:10.26508/lsa.202603724

```bibtex
@article{Murtazalieva2026EVADES,
  author  = {Murtazalieva, Khalimat and Karatzas, Evangelos and Yang, Alessio Ling Jie and
             Corona, Federico and Wang, Jiawei and Typas, Athanasios and Finn, Robert D.},
  title   = {Mechanisms of action and evolutionary relationships of phage anti-defence proteins},
  journal = {Life Science Alliance},
  year    = {2026},
  volume  = {10},
  number  = {1},
  pages   = {e202603724},
  doi     = {10.26508/lsa.202603724},
  url     = {https://www.life-science-alliance.org/content/10/1/e202603724}
}
```

The article is published under a [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) licence.
