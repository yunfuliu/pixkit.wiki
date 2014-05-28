### [local]  Lal2014
Local adaptive thresholding.

**[Abbr]** Local Adaptive Thresholding (LAT)

**[Reference]** _T.Romen Singh, Sudipta Roy, O.Imocha Singh, Tejmani Sinam and Kh.Manglem Singh, "A New Local Adaptive Thresholding Technique in Binarization," IJCSI International Journal of Computer Science Issues, Vol. 8, Issue 6, No 2, November 2011_

**[Developer]** Li-Ying Chang (dogru333338@gmail.com)

**C++:** bool thresholding::**LAT2011**(const cv::Mat &**src**,cv::Mat &**dst**, int **windowSize**, int **k**)

Parameters:
* **src** - The source image.
* **dst** - The destination image.
* **windowSize** - Local window of size.
* **K** - K is a bias which can control the level of adaptation varying threshold value. For different values of k, the adaptation level of threshold value can be adjusted.Its range is [0,1] only.


Example:

    LAT2011(src,dst,9,0.0001);
