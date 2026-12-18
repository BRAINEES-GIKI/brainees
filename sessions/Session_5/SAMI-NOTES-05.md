# SAMI: SESSION 5 NOTES
# PAPER : ON LARGE-BATCH TRAINING FOR DEEP LEARNING: GENERALIZATION GAP AND SHARP MINIMA
### Main Idea:
During this era, a lot of work was being done in order to find the reason for generalization in neural networks. So in this paper researchers explored the impact of optimizer techniques on generalization.  
They found out that when optimization was done on small batches the models tend to perform better on test set compared to the one performed on large batches. They found out that its because large batch optimization converges to a sharp minima whereas small batch optimization converged to a flat minima. Sharp minima has higher precision and according to MDL Principle it would need more bits to define the solution weights hence its generalization capability would not be as much. Whereas a flat minima has lesser precision so its solution needs lesser weights to be defined and generalizes better

### Why we need large batch optimization?
So the question rises that if short batches perform better then why is there a need to move towards large batches.  
In todays world we are not short of compute. In short batches there are more iterations for one epoch compared to large batches. The weights of the next batch are dependent on the weights of the previous batch. If we have short batch then we might not be able to use our compute power as efficiently and parallelization cant be acheived properly. Whereas large batch would utilize our compute efficiently hence acheiving parallelization. This would reduce the training time by a great factor. 
### So how do short batches escape sharp minima?
Short batches contain noise and they have very less information about their parent dataset. Due to this noise the minima of a batch is different from the actual minima which makes it move away from the actual minima by some factor. If that actual minima is sharp then it becomes easier to escape due to the noise factor. But if the minima is flat then even after some movement it still stays within that given valley hence giving flat minima as the solution.
### Experimentation:
Researchers trained 6 types of neural networks with different dataset and different initialization strategies. For all experiments they took Large Batch = 10% of the dataset whereas small batch = 256 data points. Optimizer used is ADAM (experiments performed with other optimizers lead to similar results). They clearlly observe the testing accuracy for short batch excceeded the large batch solution. They imply that it was not due to overfitting. It was due to unability of large batch solution to find patterns as well as the short batch solution did
### Combinations of weights of small and large batches:
To observe the surroundings of the solutions of large batch and the small batch authors make a parametric plot for solution f(x) where:  
               x(a)= a.l + (1-a).s   (s is the solution for short batch, l is the solution for large batch)
               a lies between [-2,1]  
Through different combinations of a the solution weights are a mixture of small batch solution and large batch solution. They observed that the large batch solution was lying within a sharper region compared to the small batch region
### Sharpness:
#### Traditional Approach:
So far they had been talking with respect to sharp and flat minima but what actually is sharpness. There hasnt been any numerical value introduced to define sharpness. So they use the support of Hessian Matrix. Hessian Matrix consists of double derivatives of the weights hence defining the change in slope. If the change in slope is high then sharpness is high and vice versa. The eigenvalues of hessian matrix define the sharpness of a specific area. Sharp minimizers are characterized by having significant number of large eigenvalues whereas flat minimizers are characterized by numerous number of small eigenvalues of the hessian matrix.  
But in the given scenario if we have 'n' weights then the Hessian Matrix is nxn. For a neural network there are millions of weights so this solution is very costly.
#### Method Used by Authors:
To overcome this issue they give their own measure of sharpness. Let x be the solution vector we nudge they weights to some extent around the solution and measure the change in loss and find the weights that have maximum loss within that given boundary. If that change in loss is high then we say that it is sharp minima and vice versa. For that the authors have defined how they measure the sharpness in the paper.  
After giving this specific measure they tested the sharpness of small batch solutions and large batch solutions and found out that sharpness of large batch solutions exceeded short batch solution by a large margin.

### Piggyback LB:
To test if the short batch optimization was really able to escape sharp minima they conducted an experiment.
Let N1 = Neural Network trained on large batch optimization for 100 epochs (we call this piggybacked NN)  
N2 = Neural Network that is yet to be trained on SB  
Piggyback nn has already been trained on lb for 100 epochs means that it mustve found the lb solution. After that they train N2 and piggybacked nn for 100 epochs on Short batch and to their surprise the test accuracy of piggybacked nn increased further than before that goes to show on that it escaped the sharp minima and settledd on a minima that was able to generalize better hence increasing test accuracy

### Limitations:
Although the authors have given some numerical evidence showing that lb tends to find sharp minimum but there is no such mathematical proof that settles the evidences once and for all. It is said that large batch chooses the minima closer to it whereas short batch explores more (they mentioned that the distance of short batch solution weights was 3-10 times more than the distance of large batch solutioon weights from the initialized weights). If so then is the density of sharp minimas higher compared to flat minimas?  
Also the question that rises in my mind is that:  
Do all minima with similar sharpness generalize equally well?
What is the threshold for sharpness of a minima for it to be categorized into either sharp or flat minima?  

The authors also performed some experiments including data augmentation to modify the shape of loss function, conservative training and robust training but they didnt produce the desired results