# Expected Prediction Error on Categorical Variable

![](https://latex.codecogs.com/gif.latex?EPE%20%3D%20E%5BL%28G%2C%20G%5Cwidehat%7B%7D%28X%29%29%5D)

L(G,GHAT) is the loss function comparing the predicted yhat with real y.

And like we did in the case of quantitative (2.10) we take the expectation wrt joint distribution Pr(G,X)
Because this case is of type categorical type, we take joint PMF as below,

![](https://latex.codecogs.com/gif.latex?EPE%20%3D%20E_%7BX%7D%20%5Csum%20L%5BG_%7Bk%7D%2C%20G%5Cwidehat%7B%7D%28X%29%5D%20Pr%28G_%7Bk%7D%7CX%29) 