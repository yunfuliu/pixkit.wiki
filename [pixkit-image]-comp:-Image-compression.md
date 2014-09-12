### DDBTC2014
Compress image by block truncation coding (BTC) method.

**[nickname]** Dot-diffused block truncation coding (DDBTC)

**[Reference]** _J. M. Guo and Y. F. Liu  "Improved Block Truncation Coding Using Optimized Dot Diffusion",  IEEE Trans. Image Process.,  vol. 23,  no. 3,  pp.1269-1275, 2014._
 
**C++:** bool DDBTC2014(const cv::Mat &**src**,cv::Mat &**dst**,int **blockSize**);

Parameters: 
* **src** - Input data.
* **dst** - Output data.
* **blockSize** - Block size. Only even is available.

Return Value:
* **bool** - If the function is complete correctly, it will return true. 

Example:

    DDBTC2014(src,dst,8);


### DBSBTC2011
Compress image by block truncation coding (BTC) method.

**[nickname]** Direct binary search block truncation coding (DBSBTC)

**[Reference]** _J. M. Guo and C. C. Su, "Improved Block Truncation Coding Using Extreme Mean Value Scaling and Block-Based High Speed Direct Binary Search",  IEEE Signal Processing Letters,  vol. 18,  no. 11,  pp.694-697, Nov. 2011._
 
**C++:** bool DBSBTC2011(const cv::Mat &**src**,cv::Mat &**dst**,int **blockSize**=8);

Parameters: 
* **src** - Input data.
* **dst** - Output data.
* **blockSize** - Block size. Only size of 8 or 16 is available.

Return Value:
* **bool** - If the function is complete correctly, it will return true. 

Example:

    DBSBTC2014(src,dst,8);


### ODBTC
Compress image by block truncation coding (BTC) method.

**[nickname]** Ordered-dither block truncation coding (ODBTC)

**[Reference]** _J. M. Guo and M. F. Wu  "Improved block truncation coding based on the void-and-cluster ditheringapproach",  IEEE Trans. Image Process.,  vol. 18,  no. 1,  pp.211-213, 2009._
 
**C++:** bool ODBTC(const cv::Mat &**src**,cv::Mat &**dst**,int **blockSize**,ODBTC_TYPE **type**);

Parameters: 
* **src** - Input data.
* **dst** - Output data.
* **blockSize** - Block size. Only even is available.
* **type** - There are three types can be selected: 1. ODBTC_TYPE_ClusteredDot and 2. ODBTC_TYPE_DispersedDot, to change the dither array. 

Return Value:
* **bool** - If the function is complete correctly, it will return true. 

Example:

    ODBTC(src,dst,8,ODBTC_TYPE_ClusteredDot);

### EDBTC
Compress image by block truncation coding (BTC) method.

**[nickname]** Error-diffused block truncation coding (EDBTC)

**[Reference]** _J. M. Guo "Improved block truncation coding using modified error diffusion," Electronics Letters, 44(7), pp. 462-464, Mar. 2008._
 
**C++:** bool EDBTC(const cv::Mat &**src**,cv::Mat &**dst**,int **blockSize**,EDBTC_TYPE **type**);

Parameters: 
* **src** - Input data.
* **dst** - Output data.
* **blockSize** - Block size. Only even is available.
* **type** - There are three types can be selected: 1. EDBTC_TYPE_Floyd, 2. EDBTC_TYPE_Jarvis, and 3. EDBTC_TYPE_Stucki, to change the utilized error kernel. 

Return Value:
* **bool** - If the function is complete correctly, it will return true. 

Example:

    EDBTC(src,dst,8,EDBTC_TYPE_Floyd);


### YangTsai1998
A color image compression technique. 

**[Reference]** _C.-K. Yang and W.-H. Tsai, "Color image compression using quantization, thresholding, and edge detection techniques all based on the moment-preserving principle," Pattern Recognition Letters, vol. 19, pp. 205-215, 1998._

**[Developer]** Hong-Xuan Hung (s50199@kimo.com)
 
**C++:** bool comp::**YangTsai1998**(const cv::Mat &**src3b**,cv::Mat &**dst3b**,const int **K**=256)

Parameters: 
* **src3b** - The source image. It should be in CV_8UC3.
* **dst3b** - The destination image. It will be the same type of **src3b**.
* **K** - The number of color used to represent entire image. For instance, if K=1, entire image will be represented only one color.

Example:

    comp::YangTsai1998(src,dst);


### BTC
Compress image by block truncation coding (BTC) method.

**[nickname]** Block truncation coding (BTC)

**[Reference]** _E. J. Delp and O. R. Mitchell, "Image compression using block truncation coding," IEEE Trans. Commun., vol. COM-27, pp. 1335-1342, Sept. 1979._
 
**C++:** bool BTC(const cv::Mat &**src**,cv::Mat &**dst**,int **blockSize**);

Parameters: 
* **src** - Input data.
* **dst** - Output data.
* **blockSize** - Block size. Only even is available.

Return Value:
* **bool** - If the function is complete correctly, it will return true. 

Example:

    BTC(src,dst,8);