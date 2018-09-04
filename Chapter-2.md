# Overview of Supervised Learning

### Proof 2.9:
![EPE(f)](https://latex.codecogs.com/gif.latex?E%28Y%20-%20f%28X%29%29%5E%7B2%7D%20%3D%20%5Cint%20%5By-f%28x%29%5D%5E%7B2%7D%20Pr%28dx%2Cdy%29)

**Pre-requisites:**
* Expectation(Mean)
* Multivariate Joint probability

_**Expectation**_ : 
Defined as,

 
![](https://latex.codecogs.com/gif.latex?E%5Bx%5D%20%3D%20%5Csum_%7B1%7D%5E%7Bx%7D%20x%5Ccdot%20P_%7BX%7D%20%5Cleft%20%28%20x%20%5Cright%20%29) 

Example, if x has 3 possible values associated 1,2,4 with probabilities 2/10,5/10,3/10, then the average would be
1.2/10+2.5/10+4.3/10


**_Multivariate Joint probability_** : 
Defined as,


![](https://latex.codecogs.com/gif.latex?P%28%28X%2CY%29%20%5Cepsilon%20B%29%20%3D%20%5Cint%5Cint%20f_%7BX%2CY%7D%20%28x%2Cy%29%20dx%20dy)

Where X and Y two random continous variables and two random variables are jointly continous if they can be described by a joint PDF and we should be able to calculate the associated probability using the above formula.

As in the below diagram, joint PDF is basically the volume under the curve on set B

![](https://github.com/Satyajitv/ESL/blob/master/Screen%20Shot%202018-09-04%20at%204.52.53%20PM.png)