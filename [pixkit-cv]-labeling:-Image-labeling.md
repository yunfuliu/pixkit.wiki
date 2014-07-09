### twoPass
Label connected-components with two passes.

**[Reference]** http://en.wikipedia.org/wiki/Connected-component_labeling

**[Developer]** Cheng-Hsin Chang (b9707137@gmail.com)
 
**C++:** bool labeling::**twoPass**(const cv::Mat &**src**,cv::Mat &**dst**,const int **offset**)

Parameters: 
* **src** - The source image. The type should be CV_8UC1.
* **dst** - The destination image with type CV_32SC1. In this output, the value of the labelled components start at **offset**; otherwise, 0 will be assigned.  
* **offset** - The beginning value for the labelled components. For instance, the first component will be **offset**, and the next one should be **offset**+1.

Example:

    twoPass(src,dst,100);