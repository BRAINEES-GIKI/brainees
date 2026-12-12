# A Closer Look at Memorization in Deep Networks

This paper analyzed the behavior of generalization and memorization in deep neural networks (DNNs). It made three important claims:

1. DNNs are optimized differently when trained on real data than when trained on random data.
2. DNNs learn simpler patterns before memorization.
3. Regularization can be used to avoid memorization without affecting generalization.

DNNs tend to generalize better even with increasing complexity. Complexity is linked to representational capacity, which is the number of hypotheses that can be generated. However, the chosen hypothesis that determines the actual performance depends on optimization. Therefore, we need to examine optimization.
To understand optimization, we first find the effective capacity of DNNs, which is the subset of hypotheses from representational capacity that can actually be reached by the learning algorithm, given the initial parameters.

## 1. DNNs are optimized differently when trained on real data than on random data

There are three categories of datasets used:

- **Real data:** CIFAR-10 and MNIST.
- **randX:** Gaussian noise added to image pixels.
- **randY:** Randomized labels.

After training for a single epoch on all three datasets using 100 different random initializations, most examples were predicted correctly when trained on real data.
Predictions followed a binomial distribution when trained on randX data, which demonstrated their random behavior.
Models trained on randY picked up the wrong patterns, although their behavior was not fully random.

### Loss Sensitivity and Gini Coefficient

The authors introduced a proxy measure of memorization, i.e., loss sensitivity.
Loss sensitivity measures how much an example influences the loss.
Another term is the Gini Coefficient (GC), which measures the degree of inequality among values. It ranges from 0(equality) to 1(inequality):


In random data, GC is close to 0, whereas for real data, it is high.
For random data, all examples are equally important in finding complex features. For real data, the importance of examples keeps decreasing as the pattern becomes clearer.
For smaller SGD steps, random data is not memorized, and the pattern is not fully picked up in the case of real data. GC is lower for both, even if it is not close to 0 for real data.
For higher SGD steps, random data is memorized, and the pattern becomes clear for real data. GC is lower for random data because there is no loss for any example. For real data, it is higher because some examples are sensitive to loss and are responsible for pattern recognition, while others are not.

### Model Capacity and Dataset Size

Models need sufficient capacity to generalize. They need higher capacity to memorize when generalization is not possible. However, a further increase in capacity does not affect generalization.
This is evident for random inputs, not random labels, which shows that memorization is dependent on what is being used to identify patterns, i.e., the data inputs.

**When dataset size is fixed and capacity is increased:**

Training time can be reduced. For real data, we do not need a much higher capacity to reduce training time compared to random data.

**When dataset size is increased and capacity is fixed:**

Both real data and random data require more time to identify patterns or memorize, respectively.
The increase is still lower for real data because only some examples are needed to find patterns, while the remaining examples are redundant.

## 2. DNNs learn simpler patterns before memorization

The authors introduce the Critical Sample Ratio (CSR), which is the ratio of critical samples to the total number of data points.
A sample is critical if a different class is predicted for its adversarial example.
CSR is higher for noise than for real data. It increases for both as the number of epochs increases because the complexity of the decision boundary increases.
Since accuracy is achieved earlier on validation sets when trained on real data, we can say that DNNs learn simpler patterns faster.

## 3. Regularization can be used to avoid memorization without affecting generalization

Results showed that through regularization, we can reduce training performance on noise data without affecting generalization.
Regularization reduces capacity, which reduces memorization, allowing meaningful patterns to be learned more effectively.
Thus, training accuracy on noise decreases.