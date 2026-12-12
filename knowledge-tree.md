# Knowledge tree

This diagram shows how each paper connects to our question. After each session, the session leads add a node for their paper.

## How to add your paper

1. Open this file on github.com. Click the pencil icon.
2. Copy the code between ```` ```mermaid ```` and ```` ``` ````.
3. Paste the code into https://mermaid.live. You can see the diagram there while you edit.
4. Add one node for the paper. Add one or more arrows to show where it connects.
5. Copy the code back into this file. Click **Preview** to make sure that the diagram shows correctly.
6. Add one row to the table below the diagram.
7. Make a pull request.

## Symbols

| Item | Code |
|---|---|
| Paper (use the session number) | `P01["Author Year<br/>main claim in a few words"]` |
| Sub-question | `Q1["sub-question"]` |
| Open question | `O1(("open: ..."))` |
| Builds on | `A --> B` |
| Challenges | `A ==>|challenges| B` |
| Leaves open | `A -.-> O1` |

Do not delete a node that another person added. If you disagree with it, add a "challenges" arrow.

## Diagram

```mermaid
flowchart TD
    ROOT(["Why do neural networks generalize?"])

    P01["Zhang et al. 2017<br/>nets fit random labels;<br/>capacity and regularization<br/>do not explain generalization"]
    ROOT --> P01

    O1(("open: same model, true vs random labels:<br/>what makes it generalize?"))
    O2(("open: generalization = finding a rule<br/>(compression)? memorization = no rule?"))
    P01 -.-> O1
    P01 -.-> O2

    P02["Belkin et al. 2019<br/>double descent: past interpolation,<br/>more parameters lower test error;<br/>smaller L2 norm goes with it"]
    P01 --> P02
    O1 --> P02

    O3(("open: what makes a model generalize<br/>after interpolation? the optimizer<br/>picking the min-norm solution?"))
    P02 -.-> O3

    P03["Arpit et al. 2017<br/>memorization happens on real and random data;<br/>on real data, nets learn shared simple<br/>patterns first, then memorize the rest"]
    P02 --> P03
    O3 --> P03
    O1 --> P03

    O4(("open: what makes a pattern simple<br/>for a network? fewer bits to describe?"))
    P03 -.-> O4
    O2 -.-> O4

    P04["Hinton and van Camp 1993<br/>learning as compression: minimize bits<br/>for the weights plus the errors;<br/>noisy weights need fewer bits"]
    O4 --> P04
    O2 --> P04
    P03 --> P04

    P05["Keskar et al. 2017<br/>large batches find sharp minima and<br/>generalize worse; small-batch noise<br/>finds flat minima"]
    P04 --> P05
    O3 --> P05

    O5(("open: is flatness well defined<br/>in high dimensions?"))
    O6(("open: does SGD noise help the optimizer<br/>explore instead of settling in narrow solutions?"))
    O7(("open: is compression intelligence?<br/>how do generalization and intelligence connect?"))
    P05 -.-> O5
    P05 -.-> O6
    P04 -.-> O7

    %% Add nodes and arrows below this line.

    classDef root fill:#1f2937,stroke:#1f2937,color:#fff;
    classDef p fill:#d9ecff,stroke:#2f6db5,color:#000;
    classDef q fill:#fff4d6,stroke:#c99a2e,color:#000;
    classDef o fill:#fff,stroke:#999,stroke-dasharray:4 3,color:#555;

    class ROOT root;
    class P01,P02,P03,P04,P05 p;
    class O1,O2,O3,O4,O5,O6,O7 o;
```

## Papers in the tree

| Node | Paper (link) | Session | What it adds | What it leaves open |
|---|---|---|---|---|
| P01 | [Zhang et al. 2017, Understanding deep learning requires rethinking generalization](https://arxiv.org/abs/1611.03530) | [1](sessions/Session_1/) | Shows that model capacity and regularization do not explain why deep networks generalize: the same model fits true and random labels. | What does explain generalization? Is it about finding a rule (compression)? |
| P02 | [Belkin et al. 2019, Reconciling modern machine-learning practice and the classical bias–variance trade-off](https://arxiv.org/abs/1812.11118) | [2](sessions/Session_2/) | One curve (double descent) joins the classical U-shaped curve and modern large models: past the interpolation point, more parameters give lower test error. The L2 norm of the solution gets smaller at the same time. | Why does the min-norm solution generalize better? Is it the optimizer that picks it? The norm is a correlation, not a full explanation. |
| P03 | [Arpit et al. 2017, A Closer Look at Memorization in Deep Networks](https://arxiv.org/abs/1706.05394) | [3](sessions/Session_3/) | Memorization and generalization happen together. On real data, the network first learns simple patterns that many examples share, and memorizes only some examples. On random labels, every example must be memorized (each one has a larger effect on the loss). | What makes a pattern "simple" for a network? Is simple the same as "needs fewer bits to describe" (compression)? |
| P04 | [Hinton and van Camp 1993, Keeping Neural Networks Simple by Minimizing the Description Length of the Weights](https://www.cs.toronto.edu/~hinton/absps/colt93.pdf) | [4](sessions/Session_4/) | Treats learning as compression: the model must encode its weights and its errors on the training data. Penalizing the bits in the weights (using noisy weights) favours simple solutions that capture patterns instead of memorizing noise. | How do we measure the bits of a large network in practice? Is compression the same as intelligence? |
| P05 | [Keskar et al. 2017, On Large-Batch Training for Deep Learning: Generalization Gap and Sharp Minima](https://arxiv.org/abs/1609.04836) | [5](sessions/Session_5/) | Large-batch training trains efficiently but generalizes worse. Large batches converge to sharp minima, small batches to flatter ones. Links the geometry of the loss landscape to generalization, and the optimizer (batch size) to which solution is found. | Is flatness well defined in high dimensions? Does the noise of small batches help the optimizer explore? |
