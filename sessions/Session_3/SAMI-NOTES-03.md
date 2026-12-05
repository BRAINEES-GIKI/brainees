# SAMI : Session 03 Notes 
# Paper : A Closer Look at Memorization in Deep Networks
This is one of the papers that looks at the effects of datasets upon the generalization and memorization capabilities. Traditionally people believe that an over-parameterized model (with more parameters than training examples) always memorized data. But it was observed that neural networks have far more parameters yet they still were able to generalize real data. Zhang et al. "Understanding deep learning requires rethinking generalization" paper madde it clear that the models were able to memorize random noise and random datasets but did not really show how that memorization played a role in real data. So these researchers set out to check what differences there are in a random noise dataset vs real dataset that changed the behaviour of the models.

### Real Data Contains Patterns:
They proposed a hypothesis that real data contains some patterns that the model was able to pick up and hence generalize according to them.They trained MLP  on MNIST and CNN on CIFAR-10. In graph they have mentioned CIFAR-10 so we will discuss with respect to that. They took one real dataset and three randomized dataset with following properties  

| __DATASET__ | __PROPERTY__ |
| --- | --- |
| randX | Randomized inputs with real labels |
| randY | Real labels with randomized inputs |
| binomial_X | Artificially generated statistical data |
| CIFAR-10 | Real images with real labels |

They ran a single epoch and then tested the models and the results showed that there was a wide variety of data in real dataset whereas the results on the randomized datasets remained almost the same.  
They give us a graph on which they sort the examples based on the probability of correctness. They observe that in real data (CIFAR-10) there are easy examples as well as difficult examples. Some the model learned within one epoch and some it didnt learn as well which proves that patterns do exist in real data. Whereas for random data the graph didnt show a drastic curve showing that all the examples are of same difficulty and there are no patterns that could have helped the model predict some of them better than the others.
 
### Model is sensitive to individual exampels in Random Data:
To check further qualitative differences between real and randdom data they checked how sensitive is a model to a single example in real vs random dataset. If it changes the way it predicts with change in a single example of dataset then it means that the model is sensitive to that example in the dataset.
For this they measured the effect of a single sample on the average loss. If nudging a single example changes the average loss sharply then it means that model is sensitive to that sample.The observations were as follows.
| __DATASET__ | __OBSERVATION__ |
| --- | --- |
| Real Data | Only a subset of training set changed average loss sharply |
| Random Data | Almost all samples in the training set changed average loss sharply |
This showed that the model was sensitive to all the random ddadta andd some of the real data. This shows that there is inequality among all values in random data and that the model has to do memorization in order to classify them clearly

### Noisy datasets need more capacity andd time to reach higher accuracy:
To check the dependence of a dataset on the capacity of the model. Researchers took a neural network with 4096 hidden units. They observed that the accuracy curve of the dataset with no noise flattens out before whole 4096 but the datasets with more noise needed more capacity to reach the optimal accuracy. This raised the following contradiction from traditional belief
| __TRADITIONAL BELIEF__ | __OBSERVATION__ |
| --- | --- |
| If your dataset contains noise then reduce the capacity of the model such that it doesnt learn the noise and only learns the patters | If noise is included in the dataset then neural network is going to fit the noise either way but if the network is small that noise would get in the way of memorizing real patterns |
Also they observedd that if the size of the dataset and capacity of the model is fixed then the dataset containing more noise takes much more time to fit. Also it is shown that capacity of the model also has effect on the training time. Higher capacity leads to faster convergence. And obviously increasing the dataset size takes more time if the capacity is and noise is fixed. But there is a weird observation that at low noise increasing the dataset size decreases the traning time. That is because the next coming examples are similar to previous examples so the network does not need to much time in looking for a different pattern in them.

### Why neural networks learn patterns first:
Even though we saw that neural networks have the capability to memorize but on real world data they decide to extract the patterns that are sharedd among the images first rather than the unnecessary information. To prove this the authors check how many samples are critical samples. Critical samples are those images in which a small change can shift their predicion from one class to another.a higher CSR means the model has learned more complex decision boundaries. When the authors trained a model on a dataset with noisy labels and checked it on a clean validation set, the model reached high validation accuracy early in training while its CSR was still low showing that the model decided to learn patterns first even in the noisy dataset.  


In the end authors show that even if regularization is not the main explanation of good generalization (As said by zhang et al). It still limits the speedd of memorization of noise and hinders the memorization on random data. And as expected it wont impact learning on real sdata. Through some experiments they determine that dropout seemed to be the best regularizer and hinders memorization without reducing the model's ability to learn the best