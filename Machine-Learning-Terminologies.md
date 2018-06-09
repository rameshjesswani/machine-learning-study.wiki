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
