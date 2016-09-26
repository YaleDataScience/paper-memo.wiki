The paper is [here](https://arxiv.org/pdf/1605.07154v1.pdf)

*Note*:
It seems like no one has implemented this optimizer so far, so it would be "novel" if we could implement it. Also, implementation shouldn't be too hard. Anyone interested? 

# How to analyze the parameter-space geometry of recurrent neural networks (RNNs)

Observations:
- optimization is inherently tied to a choice of geometry
- A choice of geometry is represented by a choice of complexity measure or “norm” (some measure of magnitude on functions, not on weights)
## Answer
Step1: By investigating which transofrmation is invariant to an objective function. (this invariant transformation can be found by using Theorem 1 in the paper) 

"The above theorem shows that there are many transformations under which RNNs represent the same function....Therefore, we would like to have optimization algorithms that are invariant to these transformations and in order to do so, we need to look at measures that are invariant to such mappings."

Step2: After finding such invariant transformation,  we want to find an optimization algorithm that are invariant to these transformation.

Step3: In order to do so, we need to look at measure that are invariant to such mappings.

Step4: That measure is "path-norm" 

# What is path-norm?
(Read Section 4 in this paper Path-SGD: Path-Normalized Optimization in Deep Neural Networks: https://arxiv.org/pdf/1506.02617v1.pdf for details)

## Path-Reguralizer
Sum of the products of squared weights along the Path, where the Path is all pathes from input nodes to output nodes. 
Or equivalently, 
L_p path-reguralizer is
l_p norm on the path vector v, where the path vector v \in R^n, where n is the number of paths from the input to output nodes, and v_i = the product of weights from an input node to an output node. 


# What are invariance properties?
Does this mean scale invariance? Or linear transformation invariance? 
Answer: It was a linear transformation on weights.

# Importance of invariance on weights transformation in Neural Network Optimization
"Feedforward networks (with or without shared weights) are highly over-parameterized, i.e. there are many parameter settings p that represent the same function f_p. Since our true object of interest is the function f, and not the identity p of the parameters, it would be beneficial if optimization would depend only on f_p and not get “distracted” by difference in p that does not affect f_p. It is therefore helpful to study the transformations on the parameters that will not change the function presented by the network and come up with methods that their performance is not affected by such transformations.



# Motivation 
"Improving training RNNs with ReLU activations has been the subject of some recent attention, with most research focusing on different initialization strategies" 

50min up to here. 

"I wonder how this compares to batch normalization, which tends to enforce a per unit L2 regularization."
