# 4 Long Short-Term Memory

## Memory cells and gate units

To construct an architecture that allows constant error flow through special, self-connected units without the disadvantages of the naive approach, we extend the constant error carousel (CEC) embodied by the self-connected, linear unit `j` from Section 3.2 by introducing additional features. A multiplicative **input gate unit** is introduced to protect the memory contents stored in `j` from perturbation by irrelevant inputs. Likewise, a multiplicative **output gate unit** is introduced to protect other units from perturbation by currently irrelevant memory contents stored in `j`.

The resulting, more complex unit is called a **memory cell**. The `j`-th memory cell is denoted `c_j`. Each memory cell is built around a central linear unit with a fixed self-connection, the CEC. In addition to `net_{c_j}`, `c_j` receives input from a multiplicative unit `out_j`, the output gate, and from another multiplicative unit `in_j`, the input gate. The activation of `in_j` at time (t) is denoted by (y^{\mathrm{in}_j}(t)), and the activation of `out_j` by (y^{\mathrm{out}_j}(t)). We have

$$
y^{\mathrm{out}_j}(t)=f_{\mathrm{out}_j}(\operatorname{net}_{\mathrm{out}_j}(t));
\qquad
y^{\mathrm{in}_j}(t)=f_{\mathrm{in}_j}(\operatorname{net}_{\mathrm{in}_j}(t)).
$$

where

$$
\operatorname{net}_{\mathrm{out}_j}(t)=\sum_u w_{\mathrm{out}_j u}y^u(t-1),
$$

and

$$
\operatorname{net}_{\mathrm{in}_j}(t)=\sum_u w_{\mathrm{in}_j u}y^u(t-1).
$$

We also have

$$
\operatorname{net}_{c_j}(t)=\sum_u w_{c_j u}y^u(t-1).
$$

The summation indices (u) may stand for input units, gate units, memory cells, or even conventional hidden units, if there are any. All these different types of units may convey useful information about the current state of the network. For instance, an input gate or an output gate may use inputs from other memory cells to decide whether to store or access certain information in its memory cell. There may even be recurrent self-connections such as (w_{c_jc_j}). The network topology is left to the user to define.

At time (t), the output of (c_j) is computed as

$$
y^{c_j}(t)=y^{\mathrm{out}_j}(t)h(s_{c_j}(t)),
$$

where the internal state (s_{c_j}(t)) is

$$
s_{c_j}(0)=0,
\qquad
s_{c_j}(t)=s_{c_j}(t-1)+y^{\mathrm{in}_j}(t)g(\operatorname{net}_{c_j}(t))
\quad\text{for }t>0.
$$

The differentiable function (g) squashes `net_{c_j}`. The differentiable function (h) scales the memory-cell outputs computed from the internal state (s_{c_j}).

## Why gate units?

To avoid input-weight conflicts, `in_j` controls the error flow to the memory cell `c_j`'s input connections (w_{c_j i}). To circumvent `c_j`'s output-weight conflicts, `out_j` controls the error flow from the output connections of `c_j`. In other words, the network can use `in_j` to decide when to keep or override information in memory cell `c_j`, and `out_j` to decide when to access memory cell `c_j` and when to prevent other units from being perturbed by `c_j`.

Error signals trapped within a memory cell's CEC cannot change. Different error signals flowing into the cell at different times through its output gate may nevertheless be superimposed. The output gate has to learn which errors to trap in its CEC by scaling them appropriately. The input gate has to learn when to release errors, again by scaling them appropriately. In essence, the multiplicative gate units open and close access to constant error flow through the CEC.

Distributed output representations typically require output gates. Both gate types are not always necessary, however. For example, in Experiments 2a and 2b in Section 5, input gates alone are sufficient. Output gates are not required with local output encoding because memory cells can be prevented from perturbing already learned outputs simply by setting the corresponding weights to zero. Even in this case, output gates can be beneficial. They prevent attempts to store long time-lag memories, which are usually hard to learn, from perturbing activations that represent easily learned short time-lag memories. This is useful in Experiment 1.

## Network topology

We use networks with one input layer, one hidden layer, and one output layer. The fully self-connected hidden layer contains memory cells and their corresponding gate units. For convenience, both memory cells and gate units are regarded as being located in the hidden layer. The hidden layer may also contain conventional hidden units that provide inputs to gate units and memory cells. All units except gate units in all layers have directed connections that serve as inputs to all units in the layer above, or to all higher layers in Experiments 2a and 2b.

## Memory cell blocks

Several memory cells sharing the same input gate and the same output gate form a **memory cell block of size (S)**. Memory cell blocks facilitate information storage. As in conventional neural networks, it is not easy to encode a distributed input within a single cell. Since each memory cell block has as many gate units as a single memory cell, namely two, the block architecture can also be slightly more efficient. A memory cell block of size 1 is simply a single memory cell. The experiments in Section 5 use memory cell blocks of various sizes.

## Learning

We use a variant of RTRL that properly takes into account the altered, multiplicative dynamics caused by input and output gates. To ensure non-decaying error backpropagation through the internal states of memory cells, as with truncated BPTT, errors arriving at memory-cell net inputs do not get propagated further back in time. For cell (c_j), these inputs include `net_{c_j}`, `net_{in_j}`, and `net_{out_j}`. They still serve to change the incoming weights.

Only within memory cells are errors propagated back through previous internal states (s_{c_j}). Once an error signal arrives at a memory-cell output, it is scaled by the output-gate activation and (h'). It then travels within the memory cell's CEC, where it can flow backward indefinitely without being scaled. Only when it leaves the memory cell through the input gate and (g) is it scaled once more by the input-gate activation and (g'). It then serves to change the incoming weights before being truncated.

## Computational complexity

As in Mozer's focused recurrent backpropagation algorithm, only the derivatives

$$
\frac{\partial s_{c_j}}{\partial w_{il}}
$$

need to be stored and updated. The LSTM algorithm is therefore very efficient, with update complexity (O(W)), where (W) is the number of weights. LSTM and BPTT for fully recurrent networks have the same update complexity per time step, whereas RTRL is much more expensive.

Unlike full BPTT, LSTM is local in space and time. There is no need to store activation values observed during sequence processing in a stack with potentially unlimited size.

## Abuse problem and solutions

At the beginning of learning, error reduction may be possible without storing information over time. The network will therefore tend to abuse memory cells, for example as bias cells. It may make their activations constant and use their outgoing connections as adaptive thresholds for other units. The difficulty is that it may take a long time to release abused memory cells and make them available for further learning.

A similar abuse problem appears when two memory cells store the same redundant information. There are at least two solutions.

1. **Sequential network construction.** A memory cell and its corresponding gate units are added to the network whenever the error stops decreasing, as in Experiment 2 in Section 5.
2. **Output-gate bias.** Each output gate receives a negative initial bias, pushing initial memory-cell activations toward zero. Memory cells with more negative bias are automatically allocated later, as in Experiments 1, 3, 4, 5, and 6 in Section 5.

## Internal-state drift and remedies

If the inputs to a memory cell (c_j) are mostly positive or mostly negative, its internal state (s_j) will tend to drift over time. This is potentially dangerous because (h'(s_j)) will then become very small and the gradient will vanish.

One way to avoid this problem is to choose an appropriate function (h). The choice (h(x)=x), for instance, has the disadvantage of giving the memory-cell output an unrestricted range. Our simple and effective method for solving drift problems at the beginning of learning is to initially bias the input gate `in_j` toward zero.

There is a trade-off between the magnitude of (h'(s_j)), on the one hand, and the magnitudes of (y^{\mathrm{in}_j}) and (f'_{\mathrm{in}_j}), on the other. The potential negative effect of input-gate bias is negligible compared with the effect of drift. With logistic sigmoid activation functions, there appears to be no need to fine-tune the initial bias, as confirmed by Experiments 4 and 5 in Section 5.4.

### Notes

2. For intracellular backpropagation in a quite different context, see also Doya and Yoshizawa (1989).

3. Following Schmidhuber (1989), a recurrent-net algorithm is called local in space if the update complexity per time step and weight does not depend on network size. It is called local in time if its storage requirements do not depend on input-sequence length. For instance, RTRL is local in time but not in space. BPTT is local in space but not in time.
