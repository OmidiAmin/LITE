# LITE: Layerwise wInning Ticket Estimator

This repository contains demo code for the following paper:

`
@article{omidi2026securing,
  author = {Omidi, Mohammad Amin and Seyfe, Babak and Valaee, Shahrokh},
  title = {Securing the Winning Ticket: Neural Network Architecture Learning},
  journal= {arXiv preprint},
  year = {2026},
  archivePrefix = {arXiv},
  primaryClass = {cs.ML}
}
`

**Abstract**

The substantial computational complexity of Deep
Neural Networks (DNN) remains a fundamental challenge. A
major source of this complexity arises from the need to compute
and update an extremely large number of parameters during
training. The Strong Lottery Ticket Hypothesis (SLTH) has been
proposed, suggesting that within sufficiently large networks, there
exists a randomly initialized sparse sub-network that can achieve
performance comparable to the full model. This paper proposes
a novel method, Layerwise wInning Ticket Estimator (LITE), to
identify a sparse sub-network that delivers optimal performance
with minimal computational cost among winning tickets.

Using this learning approach that adapts the architecture of
deep neural networks during training by incrementally adding a
few nodes and pruning redundant ones, LITE attains performance
comparable to conventionally trained networks while maintaining
a compact structure. This approach eliminates the need for
parameter updates and backpropagation entirely; all network
parameters, except those in the output layer, are assigned randomly.
Moreover, by employing Probably Approximately Correct
(PAC) bounds, we provide theoretical guarantees that the method
identifies a low-complexity, high-performance subnetwork with
high probability. Consequently, our framework yields the most
parsimonious model subnetwork that relies solely on these
randomly chosen parameters.


![Picture1](https://github.com/OmidiAmin/LITE/blob/main/img/Picture1.png)
![Picture1](https://github.com/OmidiAmin/LITE/blob/main/img/Picture2.png)
Fig.1. Intuition for learning without updating the network weights in the hidden layers. (a) In each layer of the FCN architecture, we assume that the layer weights are fixed after their initial random selection. Instead, the output node features are compressed by learning a compression function using a simple linear model. The compression function is then used to prune the node features. The retained node features and their transformed versions by the l-th layer are concatenated and used as the input for the next round of pruning. (b) For CNNs, before applying pruning, we apply global average pooling to convert the feature map of each node into a scalar.


![Picture1](https://github.com/OmidiAmin/LITE/blob/main/img/Picture3.png)
![Picture1](https://github.com/OmidiAmin/LITE/blob/main/img/Picture4.png)
![Picture1](https://github.com/OmidiAmin/LITE/blob/main/img/Picture5.png)
Fig. 4. Comparison of the performance of LITE-CNN with conventional
training of the unpruned CNN (with L = 10 layers and d = 300 nodes) on
the Fashion-MNIST dataset based on (a) test accuracy (%), (b) training time
(s), and (c) test time (s).
