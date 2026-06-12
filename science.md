# Biological significance of the shared circuit

## The shared structure

The largest shared structure is a directed star: a single hub neuron projecting to many leaf neurons, with no edges among the leaves. The same star, of size N = 733, is present in the MAOL, FAFB, and BANC datasets. Because a star is fixed in structure by the number of its leaves alone, any two clean stars of equal size are isomorphic by construction. This property is what made the structure recoverable across three independently reconstructed connectomes.

![FAFB identified circuit](figures/fafb_circuit_graph.png)

*Figure 1. The identified circuit in FAFB, drawn from network.csv. CT1 (centre) sends to all 732 leaves, with no edges among the leaves, so the induced subgraph is a clean directed star.*

## The matched hubs

Within a star, only the hub carries identity. The leaves form an interchangeable independent set and can be replaced by any equivalent set of the same size without affecting the match. The three hubs are distinct cell types:

| Dataset | Hub ID | Cell type | Transmitter | Region |
|---|---|---|---|---|
| MAOL | 10046 | ME.135 / MeVC11 | acetylcholine | medulla (visual centrifugal) |
| FAFB | 720575940628908548 | LO.5422 / CT1 | GABA | optic-lobe amacrine |
| BANC | 720575941652817905 | PVLP.LO.1 / PVLP132 | glutamate | posterior ventrolateral protocerebrum |

The three hubs differ in cell type, neurotransmitter, and brain region, so the correspondence is structural rather than biological. This is consistent with the challenge, which specifies that matched neurons need not occupy the same brain region across datasets.

## Reading the FAFB hub

The FAFB hub is the easiest of the three to read, and the best studied. It is CT1, a large GABAergic wide-field amacrine neuron with arbors in both the medulla and the lobula of the optic lobe. CT1 is one of the highest-out-degree neurons in the FAFB brain.

![Codex 3D meshes of the FAFB neurons](figures/fafb_meshes.png)

*Figure 2. Codex 3D meshes (FAFB v783) of the constituent neurons: CT1, the large cell filling the optic lobe, with four leaf neurons and the 53 synapses connecting them.*

CT1 is also well studied functionally. Its arbor is split into one compartment per visual column, and each compartment is electrically isolated and acts almost on its own, so one wide-field cell works like many columnar ones (Meier and Borst, 2019). In the OFF (dark-edge) motion pathway, CT1 takes excitatory input from Tm1 and Tm9 and sends back inhibitory GABA onto the direction-selective T5 neurons, which sharpens their tuning through the GABA-receptor subunit Rdl (Braun et al., 2023). In line with how widely it connects, CT1 is one of only three inputs present on Tm9 in every optic-lobe column (Cornean et al., 2024).

The other two hubs are also high-output neurons. The MAOL hub (MeVC11) is a cholinergic visual-centrifugal neuron of the medulla, and the BANC hub (PVLP132) is a glutamatergic neuron of the posterior ventrolateral protocerebrum. In every dataset, the largest clean star is built around a heavy broadcaster, which the code captures.

## Caveat

Although the three induced subgraphs are identical in wiring, they are not identical cells. A star is easy to match across datasets because its shape depends only on its size. Two stars with the same number of leaves are the same shape, no matter which neurons they are made of. However, the shape carries no biological information beyond the size. As such, the methodology only captures the largest possible N, and is unable to identify real shared circuits. 

## References

- FlyWire Codex, connectome data portal and source of all three datasets (snapshots used: MAOL v1.1, FAFB v783, BANC v626): https://codex.flywire.ai
- Braun, A., Borst, A. and Meier, M. Disynaptic inhibition shapes tuning of OFF-motion detectors in Drosophila. Current Biology 33, 2260-2269 (2023). https://doi.org/10.1016/j.cub.2023.05.007
- Meier, M. and Borst, A. Extreme compartmentalization in a Drosophila amacrine cell. Current Biology 29, 1545-1550 (2019). https://doi.org/10.1016/j.cub.2019.03.070
- Cornean, J. et al. Heterogeneity of synaptic connectivity in the fly visual system. Nature Communications 15, 1570 (2024). https://doi.org/10.1038/s41467-024-45971-z