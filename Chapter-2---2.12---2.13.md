![](https://latex.codecogs.com/gif.latex?f%28x%29%20%3D%20argmin%20E_%7BY/X%7D%20%28%5BY-c%5D%5E%7B2%7D%7C%20X%3Dx%5D%29)

![](https://latex.codecogs.com/gif.latex?%5Cint%20%5By-f%5D%5E%7B2%7D%20Pr%28y%7Cx%29dy)

To get the minimum value of the convex equation, we will have to just apply derivative and equate to 0, as below,

![](https://latex.codecogs.com/gif.latex?%5Cint%20%5Cpartial%20%5By-f%5D%5E%7B2%7D%20/%20%5Cpartial%20f%20%5Ccdot%20Pr%28y%7CX%29%20dy%20%3D%200)

![](https://latex.codecogs.com/gif.latex?%5Cint%20%282y%20-%202f%29%20%5Ccdot%20Pr%28y%7Cx%29%20dy%20%3D%200)

![](https://latex.codecogs.com/gif.latex?%5Cint%202y%20Pr%28y%7Cx%29%20dy%20%3D%20%5Cint%202f%20Pr%28y%7Cx%29%20dy)

![](https://latex.codecogs.com/gif.latex?2%5Cint%20y%20Pr%28y%7Cx%29%20dy%20%3D%202f%20%5Cint%20Pr%28y%7Cx%29%20dy)

![](https://latex.codecogs.com/gif.latex?2%20E%5By%7Cx%5D%20%3D%202f)

f(x) = E[Y|X =x]