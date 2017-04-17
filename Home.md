## Overview

This project consists of some simple toy examples of classifications with Random Forest in Matlab. 

The most basic setup consists in the classification of randomly generated clusters in a 2D feature space. So far the implementation allows for the following split types by the internal tree nodes:
* Axis-aligned splits
* Random oblique splits
* PCA-based splits (_similar to Rotation Forest by [Rodriguez et al.](https://www.ncbi.nlm.nih.gov/pubmed/16986543)_)
* CCA-based splits (_as used by the Canonical Correlation Forest by [Rainforth and Wood](https://arxiv.org/abs/1507.05444)_)

Although the classification can be applied to real-world data, the code is not well optimized, so that for serious applications the [Image & Video Matlab Toolbox](https://github.com/pdollar/toolbox/tree/master/classify) by Piotr Dollar might be a better choice.

___

## Examples

### Example A
Simple 2D clusters processed with both axis-aligned and random splits, both yielding good results. In both cases, just a single tree was used with a depth of 4 (including the leaf nodes).
![](https://github.com/mopladin/ObliqueForest/blob/master/example_images/result_2d_a_aligned.png)
![](https://github.com/mopladin/ObliqueForest/blob/master/example_images/result_2d_a_random.png)

### Example B
Similar setup, with the random projections faring worse than the aligned splits.
![](https://github.com/mopladin/ObliqueForest/blob/master/example_images/result_2d_b_aligned.png)
![](https://github.com/mopladin/ObliqueForest/blob/master/example_images/result_2d_b_random.png)

### Example C
Yet another setup, this time with ten trees in each forest. The probabilities are noticeably more smooth, with the random projections achieving a higher accuracy than the axis-aligned splits.
![](https://github.com/mopladin/ObliqueForest/blob/master/example_images/result_2d_c_aligned.png)
![](https://github.com/mopladin/ObliqueForest/blob/master/example_images/result_2d_c_random.png)

### Additional Examples
In the following examples, the classification results for various combinations of parameters and inputs are shown. The relevant parameters are listed in the figure titles. The three numbers atop the images of the bottom row show the accuracy, the count of false classifications and the average confidence of the classifications.

![](https://github.com/mopladin/ObliqueForest/blob/master/example_images/diagonal_high_t.png)

![](https://github.com/mopladin/ObliqueForest/blob/master/example_images/central_outlier_medium_depth_high_t.png)

![](https://github.com/mopladin/ObliqueForest/blob/master/example_images/letter_low_t_high_depth_cca.png)

![](https://github.com/mopladin/ObliqueForest/blob/master/example_images/letter_high_t_medium_depth_cca.png)
