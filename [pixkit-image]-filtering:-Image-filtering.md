### medianfilter
Filtering with median filter.
 
**C++:** bool medianfilter(const cv::Mat &**src**,cv::Mat &**dst**,cv::Size **blocksize**)

Parameters: 
* **src** - The source image.
* **dst** - The destination image.
* **blocksize** - Size of the considered neighborhood. Size should be odd value (unit: number of pixels).

Example:

    medianfilter(src,dst,cv::Size(3,3));
### PGF
**[nickname]** Peer Group Filtering (PGF)

**[reference]** Y. Deng, S.Kenney, M.S.Moore and B. S.Manjunath, "Peer group filtering and perceptual color image quantization", Proc. IEEE International Symposium on Circuits and Systems VLSI , (ISCAS'99), Orlando, FL,  vol 4, pp.21-4 , June 1999.

**C++:** bool PGF1999(const cv::Mat &src,cv::Mat &dst,int &blocksize,double &sigma,int &alpha)

Parameters: 
* **src** - The source image(gray/grb).
* **dst** - The destination image.
* **blockSize** - the blocksize is gaussion filter's blocksize.Size should be odd value. 
* **sigma** - the sigma is gaussion filter's standard variance.
* **alpha** - the alpha is distance's first derivative theshold(paper use alpha number is 16).

Example:

    PGF1999(src,dst,3,1.0,16);
### FBF
An integral image-based box filtering method.

**[nickname]** Fast box filtering (FBF)

**[reference]** _Y. F. Liu, C. Y. Lin, and J. M. Guo, "Impact of the lips for biometrics," IEEE Trans. Image Processing, vol. 21, no. 6, pp. 3092-3101, June 2012._
 
**C++:** bool FBF(const cv::Mat &**src**,cv::Mat &**dst**,cv::Size **blockSize**,cv::Mat &**sum**=cv::Mat())

Parameters: 
* **src** - The source image.
* **dst** - The destination image.
* **blockSize** - Size of the considered neighborhood. Size should be odd value (unit: number of pixels).
* **sum** - If the integral image of the src's first moment is provided, this function thus does not calculate it again for saving computations. 

Example:

    FBF(src,dst,cv::Size(3,3));
    // or
    cv::Mat sum;
    cv::integral(src,sum,CV_64FC1);
    FBF(src,dst,cv::Size(3,3),sum);