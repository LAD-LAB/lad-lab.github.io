# Pruning Taxa and Samples

After filtering samples, some taxa may have zero total reads across the remaining samples — for example, a taxon that was only present in a control sample you just removed, or one that was only detected in samples excluded for low read counts. These zero-read taxa should be pruned from the phyloseq before proceeding to diversity calculations, as they can interfere with downstream analyses.

Samples can end up empty too. Filtering taxa removes reads, so a sample whose reads were all non-food (for example, a 12SV5 sample with only human reads) is left with zero reads. An empty sample gives diversity values of 0 and NaN relative abundances, so prune these as well:

``` r
ps.trnL <- prune_samples(sample_sums(ps.trnL) > 0, ps.trnL)
ps.trnL <- prune_taxa(taxa_sums(ps.trnL) > 0, ps.trnL)

ps.12S  <- prune_samples(sample_sums(ps.12S) > 0, ps.12S)
ps.12S  <- prune_taxa(taxa_sums(ps.12S) > 0, ps.12S)
```

You can check how many taxa were removed by comparing the count before and after:

``` r
# Before pruning:
ntaxa(ps.trnL)

# After pruning:
ps.trnL <- prune_taxa(taxa_sums(ps.trnL) > 0, ps.trnL)
ntaxa(ps.trnL)
```

Zero-count taxa will inflate richness metrics and add empty rows to ordination matrices.
