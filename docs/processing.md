# Overview

After creating a phyloseq object, lab members have developed the below workflow for processing it. The rest of the pages in this section will walk you through each step:

``` mermaid
graph TD
    A[Raw Phyloseq] -->|Step 1: Assign common names| B[Phyloseq with Common Names]
    B -->|Step 2: Filter taxa — NAs, human reads, controls, cohort-specific removals| C[Taxa-Filtered Phyloseq]
    C <-->|Review NAs and BLAST unassigned ASVs| R[Reviewed NAs]
    C -->|Step 3: Filter samples — controls and other exclusions| D[Sample-Filtered Phyloseq]
    D -->|Step 4: Prune samples and taxa at 0 reads| E[Pruned Phyloseq]
    E -->|Step 5: Agglomerate taxa — differs for trnL and 12SV5| F[Agglomerated Phyloseq]
    F -->|Step 6a: Calculate diversity metrics| G[Diversity Metrics]
    F -->|Step 6b: Re-prune if you subset samples after step 4, then calculate relative abundance| H[Relative Abundance Phyloseq]
    H -->|Step 6c: CLR transform| I[CLR-Transformed Phyloseq]
```

Once you have a CLR-transformed phyloseq, continue to [Analysis](analysis.md).
