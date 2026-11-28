# Cosmology and cosmic structure

[Portfolio](../README.md) · [Repository](https://github.com/MarkBrezina/Cosmology-cosmic-structure) · [Findings](https://github.com/MarkBrezina/Cosmology-cosmic-structure/blob/main/FINDINGS.md)

**An independent study of whether proposed density and empty-space mechanisms fit astronomical observations.** Its relevance to this portfolio is model comparison and falsification. It is exploratory work and has not been peer reviewed.

## My contribution

I proposed the hypotheses and worked through their formulation, numerical tests and revisions. The repository discloses that implementation and falsification work were developed with AI assistance. Public data include galaxy rotation curves and cosmological distance measurements.

## A concrete result to inspect

The separate galaxy-development run covers **117 galaxies and 2,212 points**, with a reserved test set still unopened. Its density-gradient candidate has all-radii RMS log-speed error **0.186282 dex**, compared with **0.076218 dex** for the RAR benchmark. The candidate has one invalid point and is flagged **ineligible for the all-radii comparison**. These values belong to development evaluation, not the sealed test set.

The [run readout](https://github.com/MarkBrezina/Cosmology-cosmic-structure/blob/2cf6ebb3988f90adfa99d854681e65b03db51ef2/galaxy_run/READOUT.md) makes those limitations explicit. The findings also report that the density dependence did not establish an improvement over a simpler radius-gradient control on the stated outer-radius comparison.

## What this demonstrates

Turning a speculative idea into a measurable proposal, reproducing reference behaviour, tracking numerical failures, comparing simpler controls and retaining rejected explanations. The result does not establish a new cosmological theory or an investment signal.

Start with the findings and run readout. The executed notebook is a useful walkthrough; the repository's scratch scripts are exploratory and are not presented as a polished software package.
