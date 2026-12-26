# Cells as Attention States: Transcriptome-Wide Masked Diffusion with Linear Attention

By Wenjie Fan*, Matevz Matjasec*, Manfred Claassen, Antonio Orvieto

Modeling cellular responses to perturbations requires learning representations that integrate expression context across genes at broad transcriptomic coverage.
We introduce MDLA, a masked discrete diffusion model over count tokens with linear attention.
With linear attention, MDLA encodes each cell as a queryable state, the only channel through which its genes exchange context.
This per-layer state is shaped directly by the diffusion loss and reproduces the layer's output exactly, and its linear cost allows transcriptome-wide context.
Pretrained on the CZ CELLxGENE Census and cell-line data, then frozen and read by a self-supervised query, MDLA exceeds UCE and scLDM on COVID-19 and Tabula Sapiens classification and matches UCE on zero-shot embedding.
We then cast generation as conditional flow matching in the space of this state; for perturbations, the flow is conditioned on the control and on the perturbation's effects in other cell lines.
This approach outperforms the state of the art for conditional generation on Dentate Gyrus and perturbation prediction on Replogle--Nadig.

**Preprint (work in progress) attached to this repo.**
CC BY 4.0: Creative Commons Attribution

