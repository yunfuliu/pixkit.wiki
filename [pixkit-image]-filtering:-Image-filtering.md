### medianfilter
Filtering with median filter.
 
**C++:** bool medianfilter(const cv::Mat &**src**,cv::Mat &**dst**,cv::Size **blocksize**)

Parameters: 
* **src** - The source image.
* **dst** - The destination image.
* **blocksize** - Size of the considered neighborhood. Size should be odd value (unit: number of pixels).

Example:

    medianfilter(src,dst,cv::Size(3,3));

### FBF
An integral image-based box filtering method.

**[nickname]** Fast box filtering (FBF)

**[reference]** _Y. F. Liu, C. Y. Lin, and J. M. Guo, "Impact of the lips for biometrics," IEEE Trans. Image Processing, vol. 21, no. 6, pp. 3092-3101, June 2012._
 
**C++:** bool FBF(const cv::Mat &**src**,cv::Mat &**dst**,cv::Size **blockSize**)

Parameters: 
* **src** - The source image.
* **dst** - The destination image.
* **blockSize** - Size of the considered neighborhood. Size should be odd value (unit: number of pixels).

Example:

    FBF(src,dst,cv::Size(3,3));