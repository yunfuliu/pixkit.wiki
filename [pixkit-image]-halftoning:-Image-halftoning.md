### [dotdiffusion] NADD2013
Halftone image with the following dot diffusion technique:<br>
**[Reference]** _Yun-Fu Liu and Jing-Ming Guo, "New class tiling design for dot-diffused halftoning," IEEE Trans. Image Processing, vol. 22, no. 3, pp. 1199-1208, March 2013._

**C++:** class CNADDCT()

Operations:
* generation(cv::Size **ctSize**)
  - **ctSize** - Size of the class tiling (CT)
* save(char **name**[])
  - **name** - Name of the saved CT.
* load(char **name**[])
  - **name** - Name of the loaded CT.

**C++:** bool NADD2013(cv::Mat &**src**,cv::Mat &**dst**,pixkit::halftoning::dotdiffusion::CNADDCT &**cct**)

Parameters:
* **src** - The source image.
* **dst** - The destination image.
* **cct** - The used class tiling (CT).

Example:

    CNADDCT ct;
    ct.generation();
    NADD2013(src,dst,ct);

### [dotdiffusion] GuoLiu2009
Halftone image with the following dot diffusion technique:<br>
**[Reference]** _J. M. Guo and Y. F. Liu, "Improved dot diffusion by diffused matrix and class matrix co-optimization," IEEE Trans. Image Processing, vol. 18, no. 8, pp. 1804-1816, 2009._

**C++:** bool GuoLiu2009(const cv::Mat &**src**, cv::Mat &**dst**,const int **ClassMatrixSize**)

Parameters:
* **src** - The source image.
* **dst** - The destination image.
* **ClassMatrixSize** - Size of class matrix (CM). Allow only 8 and 16 these two sizes. 

Example:

    GuoLiu2009(src,dst,8);