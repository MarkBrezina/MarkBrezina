# WunderConnectome

[Portfolio](../README.md) · [Repository](https://github.com/MarkBrezina/WunderConnectome) · [Packaged model](https://github.com/MarkBrezina/WunderConnectome/tree/main/submission)

**A competition study in sequence prediction and streaming inference.** Final placement: **830**. Approximately 1,200 participants submitted solutions, within a wider field of roughly 6,000 participants.

## Problem and approach

Predict two targets from anonymised sequences with 112 input values per row. I first investigated the numerical structure and timing of the inputs, then compared recurrent models and added feature families against a common reference.

The available submission builds 225 features: the 112 inputs, their first differences and one time feature. It applies saved scaling and an `asinh` transform before a stateful GRU. Inference updates on every row, including warm-up rows, and resets on a new sequence. The implementation has a NumPy path and an optional Numba path.

## Results with the right scope

| Evidence | Result | Scope |
| --- | --- | --- |
| Final competition placement | Rank 830 | Author-reported; official result export is not included |
| Matched 300-sequence research screen | Masked weighted correlation 0.645729 to 0.646531 | Recorded local experiment; not the final leaderboard score |
| Same screen, changing versus constant FiLM context | Difference -0.003143 | The tested adaptive context was worse on this comparison |
| Packaged model documentation | Validation weighted correlation 0.653241 | A separate saved validation summary; not directly comparable to the above screen |

The small local improvement and the packaged model summary refer to different evaluations. The archived inference package is not automatically the ensemble with the highest local score. Matching the exact final submitted checkpoint to the rank requires its submission record.

## What I learned

Anonymised price-like values cannot be assumed to be directly comparable bid/ask prices. A feature that improves a Ridge model may add little to a GRU that already captures similar information. More elaborate heads, flow features and state conditioning did not consistently beat the simpler reference. Correct masks, matching samples and state handling were as important as the architecture.

The research log records both the ideas and these corrections. The project is most useful as an example of experimental judgement and constrained inference engineering.
