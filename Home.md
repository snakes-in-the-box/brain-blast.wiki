# Background Research
##Non-negative Matrix Factorization
Non-negative matrix factorization is the process of decomposing a two dimensional dense matrix, V, into two matrices of lower dimensionality, W and H. W and H share a dimension, k, which represents the number of components (or features) of V which are being represented in the decomposed matrices. NMF is not a specific algorithm but instead a family of algorithms with a variety of implementations. These algorithms have applications in fields such as computer vision, audio processing, recommendation systems and a variety of other domains.

##The problem
Calcium imaging is a technique for identifying neurons. As calcium is inject the neurons activate, resulting in the neurons flashing white in the generated images. The issue is then identifying the individual neurons in this densely packed, complex system of cell. This problem set is known as neurofinder. Given a video (or time series of still images) of a section of brain, identify and output the number, center, and border of neurons.
![alt text](http://neurofinder.codeneuro.org/components/assets/movie.gif)
![alt text](http://neurofinder.codeneuro.org/components/assets/zooming.gif)

