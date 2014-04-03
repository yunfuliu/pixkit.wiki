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

### [dotdiffusion] LippensPhilips2007
Halftone image with the following green noise dot diffusion technique:<br>
**[Reference]** _S. Lippens and W. Philips, "Green-noise halftoning with dot diffusion," in Proc. SPIE/IS&T - The International Society for Optical Engineering, vol. 6497, no. 64970V, 2007._<br>
**[Additional setting]** hysteresis=0. is proposed by paper which is set in function 

**C++:** bool LippensPhilips2007(const cv::Mat &**src**, cv::Mat &**dst**)

Parameters:
* **src** - The source image.
* **dst** - The destination image.

Example:

    LippensPhilips2007(src,dst);

### [errordiffusion] Ostromoukhov2001
Halftone image with the following error diffusion technique:<br>
**[Reference]** _V. Ostromoukhov, "A simple and efficient error diffusion algorithm," in proc. Of SIGGRAPH, 2001._

**C++:** bool Ostromoukhov2001(const cv::Mat &**src**, cv::Mat &**dst**)

Parameters:
* **src** - The source image.
* **dst** - The destination image.

Example:

    Ostromoukhov2001(src,dst);

### [errordiffusion] ZhouFang2003
Halftone image with the following error diffusion technique:<br>
Extension research of [V. Ostromoukhov, "A simple and efficient error diffusion algorithm," in proc. Of SIGGRAPH, 2001.]<br>
**[Reference]** _B. Zhou and X. Fang, "Improving mid-tone quality of variable coefficient error diffusion using threshold modulation,"  ACM Trans. on Graphics, 2003._

**C++:** bool ZhouFang2003(const cv::Mat &**src**, cv::Mat &**dst**)

Parameters:
* **src** - The source image.
* **dst** - The destination image.

Example:

    ZhouFang2003(src,dst);

### [ordereddithering] KackerAllebach1998
Halftone image with the following ordered dithering technique:<br>
**[Reference]** _D. Kacker and J. P. Allebach, "Aperiodic micro screen design using DBS and training," in Proc. SPIE - The International Society for Optical Engineering, vol. 3300, pp. 386-397, 1998._<br>
**[Additional setting]** four dither arrays of size 32x32 are adopted in this function

**C++:** bool KackerAllebach1998(const cv::Mat &**src**, cv::Mat &**dst**)

Parameters:
* **src** - The source image.
* **dst** - The destination image.

Example:

    KackerAllebach1998(src,dst);


