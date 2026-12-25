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

![Picture1](https://github.com/OmidiAmin/LITE/blob/main/Picture1.png)
![Picture1](https://github.com/OmidiAmin/LITE/blob/main/Picture2.png)
Fig.1. Intuition for learning without updating the network weights in the hidden layers. (a) In each layer of the FCN architecture, we assume that the layer weights are fixed after their initial random selection. Instead, the output node features are compressed by learning a compression function using a simple linear model. The compression function is then used to prune the node features. The retained node features and their transformed versions by the l-th layer are concatenated and used as the input for the next round of pruning. (b) For CNNs, before applying pruning, we apply global average pooling to convert the feature map of each node into a scalar.
