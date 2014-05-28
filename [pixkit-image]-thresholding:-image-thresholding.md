### [local]  Lal2014
Local adaptive thresholding.

**[Abbr]** Local Adaptive Thresholding (LAT)

**[Reference]** _T.Romen Singh, Sudipta Roy, O.Imocha Singh, Tejmani Sinam and Kh.Manglem Singh, "A New Local Adaptive Thresholding Technique in Binarization," IJCSI International Journal of Computer Science Issues, Vol. 8, Issue 6, No 2, November 2011_

**[Developer]** Li-Ying Chang (dogru333338@gmail.com)

**C++:** bool thresholding::**LAT2011**(const cv::Mat &**src**,cv::Mat &**dst**, cv::Size **title**, float **L** = 0.03,float **K1** = 10,float **K2** =0.5)

Parameters:
* **src** - The source image.
* **dst** - The destination image.
* **title** - Divided number of non-overlapped blocks from the source image.
* **L** - Use to district the range of histogram. The range between 0 and 1.
* **K1** - Use to control the contrast. Recommend setting the range between 10 and 25.
* **K2** - 用來描述灰階值正規化其對比是增加或減少,範圍0~1

Example:

    Lal2014(src,dst,cv::Size(8,8));
