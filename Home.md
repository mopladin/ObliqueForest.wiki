##Overview

This project consists of some simple toy examples of classifications with Random Forest in Matlab. 

The most basic setup consists in the classification of randomly generated clusters in a 2D feature space. So far the implementation allows for the following split types by the internal tree nodes:
* Axis-aligned splits
* Random oblique splits
* PCA-based splits (_similar to Rotation Forest by [Rodriguez et al.](https://www.ncbi.nlm.nih.gov/pubmed/16986543)_)
* CCA-based splits (_as used by the Canonical Correlation Forest by [Rainforth and Wood](https://arxiv.org/abs/1507.05444)_)

Although the classification can be applied to real-world data, the code is not well optimized, so that for serious applications the [Image & Video Matlab Toolbox](https://github.com/pdollar/toolbox/tree/master/classify) by Piotr Dollar might be a better choice.

___

##Examples
![](https://github.com/mopladin/ObliqueForest/blob/master/example_images/result_2d_a_aligned.png)
![](https://github.com/mopladin/ObliqueForest/blob/master/example_images/result_2d_a_random.png)
