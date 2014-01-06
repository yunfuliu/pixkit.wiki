***
## medianfilter
Filtering with median filter.
 
**C++:** bool medianfilter(const cv::Mat &**src**,cv::Mat &**dst**,cv::Size **blocksize**)

Parameters: 
* **src** - The source image.
* **dst** - The destination image.
* **blocksize** - Size of the considered neighborhood. Size should be odd value (unit: number of pixels).

Example:<br>
`medianfilter(src,dst,cv::Size(3,3));`