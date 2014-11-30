Welcome to the pixkit wiki!  
Please go [Pages](https://github.com/yunfuliu/pixkit/wiki/_pages) for function definitions. 

---------------------------------------

For editors, please follow our format below to contribute your function instructions. Basically, it describes the **interface** of each function for the summary of how it's used: what are the parameters? What does the function do? And what is the return value? An interface is "clean" if it is _"as simple as possible, but not simpler. (Einstein)"_

---------------------------------------

### Function name
A brief introduction of your function.

**[Abbr]** If this function has a short name, please provide it here.

**[Reference]** _Reference, in order to reference this article more conveniently._

**[Developer]** Your name (your email)

_A practical example is provided below_
 
**C++:** bool **medianfilter**(const cv::Mat &**src**,cv::Mat &**dst**,cv::Size **blocksize**)

Parameters: 
* **src** - The source image.
* **dst** - The destination image.
* **blocksize** - Size of the considered neighborhood. Size should be odd value (unit: number of pixels).
* **return value** - true and false denotes that works successfully or not. 

Example:

    medianfilter(src,dst,cv::Size(3,3));


