# Causal graph representation learning for robust out-of-distribution crop pest recognition

Learning robust representations for pest recognition under distribution shifts is a crucial task for achieving out-of-distribution (OOD) generalization in smart agriculture. However, existing methods exhibit poor generalization due to the limited receptive fields of convolutional neural networks and the lack of explicit structural modeling in vision transformers, making them prone to capturing spurious correlations rather than latent causal factors. To address these challenges, we propose a Causal Graph Disentanglement (CGD) framework based on a structural causal model (SCM). We formalize causal effects through graph-based interventions to disentangle invariant causal representations from bias representations. Specifically, we construct multiscale graphs by modeling the dependencies among visual patches. Then, we disentangle the graphs into causal and bias subgraphs via a parameterized graph mask generator, further encoded into respective latent representations. Finally, we provide targeted loss supervision for subgraph separation and decorrelate causal and bias variables via representation-level causal interventions, mitigating spurious correlations. Extensive experiments are conducted on both specialized pest and general benchmark datasets under OOD settings, demonstrating the generalization and robustness of the proposed framework.

![Causal Graph Disentanglement Framework](assets/cgd-architecture.png)

The complete source code will be released after acceptance.

## Architecture

The original architecture diagram is available in [`assets/cgd-architecture.pdf`](assets/cgd-architecture.pdf).
