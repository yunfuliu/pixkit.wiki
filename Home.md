Welcome to the pixkit wiki!  
Please go [Pages](https://github.com/yunfuliu/pixkit/wiki/_pages) for function definitions. 

---------------------------------------

For editors, please follow our format below to contribute your function instructions:

---------------------------------------

### Function name
A brief introduction of your function.

**[Abbr]** If this function has a short name, please provide it here.

**[Reference]** _Reference, in order to reference this article more conveniently._

**[Developer]** Your name (your email)

_An example is provided below_

**C++:** Example: bool **Lal2014**(const cv::Mat &**src**,cv::Mat &**dst**, cv::Size **title**, float **L** = 0.03,float **K1** = 10,float **K2** =0.5)

Parameters:
* **src** - The source image.
* **dst** - The destination image.
* **title** - Divided number of non-overlapped blocks from the source image.
* **L** - Use to district the range of histogram. The range between 0 and 1.
* **K1** - Use to control the contrast. Recommend setting the range between 10 and 25.
* **K2** - 用來描述灰階值正規化其對比是增加或減少,範圍0~1

Example:

    Lal2014(src,dst,cv::Size(8,8));


