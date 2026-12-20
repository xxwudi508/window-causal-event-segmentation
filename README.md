# Window-Causal Event-Level Segmentation of Tiny UAVs With Multi-Scale Recurrent Memory

## Abstract

Short observation windows limit buffering delay in event cameras but provide sparse evidence for segmenting tiny unmanned aerial vehicles. We study how a sparse encoder and decoder can exploit earlier events while labeling each 50-millisecond window without access to future windows. On the EV-UAV benchmark, adding unaligned recurrent memory at three spatial scales increased pooled test intersection over union from 79.6% to 87.7% at a foreground probability threshold of 0.9. The gain averaged 8.12 percentage points across three matched training seeds, with a paired 95% sequence-bootstrap interval of 5.19 to 11.70 points, accounting for roughly 92% of the improvement up to full motion alignment (88.4%). Adding motion alignment, reliability gating, and centroid supervision reduced the mean official false-alarm rate by 37.9%, with reductions in all three runs (0.835 to 0.519 × 10⁻⁴). At comparable training-window counts, non-overlapping training outperformed overlapping training by 11.70 points on the test split. Weighting the injected residual by displacement magnitude improved test segmentation after training with overlapping windows, but this gain did not carry over to validation. With non-overlapping windows, the five-seed comparison showed no clear pooled segmentation advantage from the additional gate.

## Model and pretrained weights

The model implementation and pretrained weights will be released publicly in this repository upon acceptance of the paper.
