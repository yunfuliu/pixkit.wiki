### [local]  Lal2014
Local contrast enhancement.

**[Abbr]** Adaptive contrast enhancement based on modified sigmoid function (ACEBSF)

**[Reference]** _S. Lal and M. Chand, "Efficient Algorithm for contrast enhancement of natural images," The International Arab Journal of Information Technology, vol. 11, no. 1, January 2014._

**[Developer]** Jie-Cyun Yu (michec212@yahoo.com.tw)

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
