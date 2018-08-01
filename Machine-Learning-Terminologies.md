## One-hot vector representation
* Representation in which vector is 0 in most of the dimensions and 1 in only one dimension
* For suppose, if we have 10 classes(10 digits), and we want to tell the classifier that Image contains the digit ``2``. We can represent it as follows:
```
[0,0,1,0,0,0,0,0,0,0]
```
## Loss or cost function
* It represents how far off our model is from our desired outcome. We try to minimize that error, and the smaller the error margin, the better our model is.
### Different Loss function
* **cross-entropy**

## Early stopping
* It is a form of regularization used to avoid over-fitting when training a model with an iterative method such as gradient descent. Furthermore, early stopping rules provide guidance as to how many iterations can be run before the models begins to over-fit. 
* Early stopping rules provide guidance as to how many iterations can be run before the learner begins to over-fit. Early stopping rules have been employed in many different machine learning methods, with varying amounts of theoretical foundation.

## Distant supervision
A Distant supervision algorithm usually has the following steps: 
* It may have some labeled training data 
* It "has" access to a pool of unlabeled data 
* It has an operator that allows it to sample from this unlabeled data and label them and this operator is expected to be noisy in its labels 
* The algorithm then collectively utilizes the original labeled training data if it had and this new noisily labeled data to give the final output.