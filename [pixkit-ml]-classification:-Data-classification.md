### KNN
Conventional K-Nearest Neighbor Algorithm.

**[Abbr]** Conventional K-Nearest Neighbor Algorithm (KNN)

**[Reference]** _[1] T.M. Mitchell, Machine Learning, McGraw-Hill, NewYork, 1997._ _[2] Nigsch F, Bender A, van Buuren B, Tissen J, Nigsch E, Mitchell JB (2006). "Melting point prediction employing k-nearest neighbor algorithms and genetic parameter optimization". Journal of Chemical Information and Modeling 46 (6): 2412–2422._ 

**[Developer]** Li-Ying Chang (dogru333338@gmail.com)

**C++:** bool thresholding::**LAT2011**(const cv::Mat &**src**,cv::Mat &**dst**, int **windowSize**, int **k**)
**C++:** bool classification::**KNN**(std::vector<SSample> &**sample**,cv::Mat &**dst**, const std::vector<SSample> &**dataset**, int **k**)

Parameters:
* **src** - The source image.
* **dst** - The destination image.
* **windowSize** - Window size.
* **K** - It's a bias to control the adaptation level for different threshold value. Its range is [0,1]. 

Example:

    LAT2011(src,dst,9,0.0001);
