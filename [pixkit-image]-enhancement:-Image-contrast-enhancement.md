### [local] LCE_BSESCS2014
A regional histogram-based contrast enhancement method. 

**[Abbr]** local contrast enhancement utilizing bidirectional switching equalization of separated and clipped subhistograms (LCE-BSESCS).

**[Reference]** _H. Ibrahim and S. C. Hoo, “Local contrast enhancement utilizing bidirectional switching equalization of separated and clipped subhistograms,” Mathematical Problems in Engineering, vol. 2014, 2014._

**[Developer]** Yun-Fu Liu (yunfuliu@gmail.com)
 
**C++:** bool enhancement::local::**LCE_BSESCS2014**(const cv::Mat &**src**,cv::Mat &**dst**,cv::Size **blockSize**)

Parameters: 
* **src** - The source image. Could be CV_8UC1 and CV_8UC3.
* **dst** - The destination image. The type will be same to that of the **src**.
* **blocksize** - Size of contextual region. Size should be odd value (unit: number of pixels).

Example:

    enhancement::local::LCE_BSESCS2014(src,dst,cv::Size(33,33));


### [global] RajuNair2014
Global contrast enhancement. It supports color enhancement. 

**[Reference]** _G. Raju and M. S. Nair, "A fast and efficient color image enhancement method based on fuzzy-logic and histogram," International Journal of Electronics and Communications, 2014._

**[Developer]** Yun-Fu Liu (yunfuliu@gmail.com)
 
**C++:** bool enhancement::global::**RajuNair2014**(const cv::Mat &**src**,cv::Mat &**dst**)

Parameters: 
* **src** - The source image. It could be CV_8UC1 or CV_8UC3.
* **dst** - The destination image. Its type will be same to that of the **src**.

Example:

    enhancement::global::RajuNair2014(src,dst);


### [local]  Lal2014
Local contrast enhancement.

**[Abbr]** Adaptive contrast enhancement based on modified sigmoid function (ACEBSF)

**[Reference]** _S. Lal and M. Chandra, "Efficient algorithm for contrast enhancement of natural images," The International Arab Journal of Information Technology, vol. 11, no. 1, January 2014._

**[Developer]** Jie-Cyun Yu (michec212@yahoo.com.tw)

**C++:** bool Lal2014(const cv::Mat &**src**,cv::Mat &**dst**, cv::Size **title**, float **L** = 0.03,float **K1** = 10,float **K2** =0.5)

Parameters:
* **src** - The source image.
* **dst** - The destination image.
* **title** - Divided number of non-overlapped blocks from the source image.
* **L** - Use to district the range of histogram. The range between 0 and 1.
* **K1** - Control the image contrast. Suggested `K1` lies between 10 ~ 25. 
* **K2** - To represent the normalized grayscale about which contrast is increased or decreased. The initial value of `K2`=[0,1] is 0.5, which represents the midpoint of the grayscale. 

Example:

    Lal2014(src,dst,cv::Size(8,8));



### [local]  MSRCP2014
A local contrast enhancement method. It takes single channel of a color image for enhancement, thus consuming less time during process in contrast to former arts.  

**[Abbr]** Multiscale retinex with chromaticity preservation (MSRCP, processed in intensity channel, including simplest color balance)

**[Reference]** _Ana Bel´en Petro1, Catalina Sbert2, Jean-Michel Morel3
, "Multiscale Retinex," Image Processing On Line, 2014._

**[Developer]** Jin-Yu Syue (mystory442t@hotmail.com)

**C++:** bool enhancement::local::**MSRCP2014**(const cv::Mat &**src**,cv::Mat &**dst**,const int  &**  *RetinexScales **)

Parameters:
* **src** - The source image in only CV_8UC3 format (color image). 
* **dst** - The destination image with identical format as that of **src**.
* **RetinexScales** - three input scale. Small scale: < 20. mid scale: < 200 & >20. Large scale: > 200 & < 256.

Example:

    enhancement::local::MSRCP2014(src,dst,RetinexScales);


### [local] WangZhengHuLi2013
Naturalness preserved enhancement algorithm for non-uniform illumination images.

**[Abbr]** Color image enhancement.

**[Reference]** _S. Wang, J. Zheng, H. Hu, and B. Li, “Naturalness preserved enhancement algorithm for non-uniform illumination images,” IEEE Trans. on Image Processing, vol. 22, no. 9, pp. 3538 – 3548, 2013._

**[Developer]** Jin-Yu Syue (mystory442t@hotmail.com)

**C++:** bool WangZhengHuLi2013(const cv::Mat &**src**,cv::Mat &**dst**)

Parameters:
* **src** - The source image. Color image, CV_8UC3.
* **dst** - The destination image.

Example:

    WangZhengHuLi2013(src,dst);
  


### [local] POHE2013
High efficient regional contrast enhancement method.

**[Abbr]** Parametric-oriented histogram equalization (POHE)

**[Reference]** _Y. F. Liu, J. M. Guo, B. S. Lai, and J. D. Lee, "High efficient contrast enhancement using parametric approximation," in Proc. IEEE ICASSP, pp. 2444-2448, 26-31 May 2013._

**[Developer]** Yun-Fu Liu (yunfuliu@gmail.com)

**C++:** bool enhancement::local::**POHE2013**(const cv::Mat &**src**,cv::Mat &**dst**,const cv::Size **blockSize**,cv::Mat &**sum**=cv::Mat(),cv::Mat &**sqsum**=cv::Mat())

Parameters:
* **src** - The source image. It supports CV_8UC1, CV_8UC3, and CV_32FC1 these types. 
* **dst** - The destination image of the **src**'s type.
* **blockSize** - Block size. Only odd size is available, and it should < the size of **src**.
* **sum and sqsum** - If these two are empty, function will calculate integral images by itself; if not, this function will ignore the calculation and pass to enhancement directly. 

Example:

    enhancement::local::POHE2013(src,dst,cv::Size(127,127));
    // or
    cv::integral(src,sum,sqsum,CV_64FC1); // for grayscale image only
    enhancement::local::POHE2013(src,dst,cv::Size(127,127),sum,sqsum);


### [local]  Kimori2013
Local contrast enhancement.

**[Reference]** _Y. Kimori, “Morphological image processing for quantitative shape analysis of biomedical structures: effective contrast enhancement,” Journal of Synchrotron Radiation, vol. 20, no. 6, pp. 848-853, Sept. 2013._

**[Developer]** Jie-Cyun Yu (michec212@yahoo.com.tw), simplified by Yun-Fu Liu (yunfuliu@gmail.com)

**C++:** bool  local::**Kimori2013**(const cv::Mat &**src**,cv::Mat &**dst**,const cv::Size **B**, const int **N** = 8)

Parameters:
* **src** - The source image.
* **dst** - The destination image.
* **B** - Size of the structuring element `B`. Odd value is used in paper. 
* **N** - Number of directions. Default value = 8 as defined in their work.

Example:

    Kimori2013(src,dst,cv::Size(33,33));


### [global] CelikTjahjadi2012
Global contrast enhancement.

**[Abbr]** 

**[Reference]** _T. Celik and T. Tjahjadi, “Automatic image equalization and contrast enhancement using Gaussian mixture modeling,” IEEE Trans. Image Process., vol. 21, no. 1, pp. 145-156, Jan. 2012._

**[Developer]** Jie-Cyun Yu (michec212@yahoo.com.tw)

**C++:** bool CelikTjahjadi2012(cv::Mat &**src**,cv::Mat &**dst**,int **N**)

Parameters:
* **src** - The source image.
* **dst** - The destination image.
* **N** - 給予最初值的高斯模型數量.

Example:

    CelikTjahjadi2012(src,dst,4);


### [local] LiuJinChenLiuLi2011
Local contrast enhancement.

**[Abbr]** non-overlapped sub-blocks and local histogram projection based contrast enhancement (NOSHP)

**[Reference]** _B. Liu, W. Jin, Y. Chen, C. Liu, and L. Li, "Contrast enhancement using non-overlapped sub-blocks and local histogram projection," TCE, vol. 57, no. 2, 2011._

**[Developer]** Yun-Fu Liu (yunfuliu@gmail.com)

**C++:** bool LiuJinChenLiuLi2011(const cv::Mat &**src**,cv::Mat &**dst**,const cv::Size **N**)

Parameters:
* **src** - The source image.
* **dst** - The destination image.
* **N** - Number of blocks (Due to this value will be divided by image size, so it can be regarded as 'block size').


### [local]  Sundarami2011
Local contrast enhancement.

**[Abbr]** Histogram modified contrast limited adaptive histogram equalization (HMCLAHE)

**[Reference]** _M. Sundaram, K. Ramar, N.Arumugam and G. Prabin, "Histogram based contrasr enhancement for mammogram images," International Conference on Signal Processing, Communication, Computing and Networking Technologies, 2011._

**[Developer]** Jie-Cyun Yu (michec212@yahoo.com.tw)

**C++:** bool Sundarami2011(const cv::Mat &**src**,cv::Mat &**dst**, cv::Size **N**, float **L** = 0.03, float **phi** = 0.5)

Parameters:
* **src** - The source image.
* **dst** - The destination image.
* **title** - The source image divide into several non-overlapping blocks.
* **L** - Use to district the range of histogram. The range between 0 and 1.
* **phi** - Use to adjust the histogram. The range between 0 and 1.

Example:

    Sundarami2011(src,dst,cv::Size(17,17));


### [global] MaryKim2008
Global contrast enhancement.

**[Abbr]** Recursively separated and weighted histogram equalization (RSWHE)

**[Reference]** _Mary Kim and Min Gyo Chung, "Recursively Separated and Weighted Histogram Equalization for Brightness Preservation and Contrast Enhancement," 2008._

**[Developer]** Jie-Cyun Yu (michec212@yahoo.com.tw)

**C++:** bool MaryKim2008(const cv::Mat &**src**, cv::Mat &**dst**,int **MorD** , int **r**=2)

Parameters:
* **src** - The source image.
* **dst** - The destination image.
* **MorD** - 1:直方圖用平均值去切割 2:直方圖用中位數去切割.
* **r** - 直方圖分割遞回的次數,論文建議給予2.


### [global] WadudKabirDewanChae2007
Global contrast enhancement.

**[Abbr]** dynamic histogram equalization (DHE)

**[Reference]** _M. Abdullah-Al-Wadud, Md. Hasanul Kabir, M. Ali Akber Dewan, and O. Chae, "A dynamic histogram equalization for image contrast enhancement," Intl. Conf. Consumer Electronics, pp. 1-2, 2007._

**[Developer]** Jie-Cyun Yu (michec212@yahoo.com.tw)

**C++:** bool WadudKabirDewanChae2007(const cv::Mat &**src**, cv::Mat &**dst**, const int **x**)

Parameters:
* **src** - The source image.
* **dst** - The destination image.
* **x** - It is a power-term, and it is suggested within [0 ~ 5].

Example:

    WadudKabirDewanChae2007(src,dst,1);


### [local] FAHE2006
Regional contrast enhancement. This function enhances a totally same result as that of the AHE1974, yet an extremely low complexity is required.

**[Abbr]** fast adaptive histogram equalization (FAHE)

**[Reference]** _Z. Wang and J. Tao, "A fast implementation of adaptive histogram equalization," in Proc. ICSP, 2006._

**[Developer]** Yun-Fu Liu (yunfuliu@gmail.com)

**C++:** bool enhancement::local::**FAHE2006**(const cv::Mat &**src1b**,cv::Mat &**dst1b**,cv::Size **blockSize**)

Parameters:
* **src1b** - The source image in CV_8UC1.
* **dst1b** - The destination image in CV_8UC1.
* **blockSize** - Block size, and it allows only odd size.

Example:

    enhancement::local::FAHE2006(src,dst,Size(11,11));


### [local] LambertiMontrucchioSanna2006			
Local contrast enhancement, KimKimHwang2001 POSHE's improvement.
		
**[Abbr]** cascaded multistep binomial filtering histogram equalization (CMBFHE)

**[Reference]** _F. Lamberti, B. Montrucchio, and A. Sanna, "CMBFHE: a novel contrast enhancement technique based on cascaded multistep binomial filtering histogram equalization," TCE, vol. 52, no. 3, 2006._

**[Developer]** Yun-Fu Liu (yunfuliu@gmail.com)
	
**C++:** bool LambertiMontrucchioSanna2006(const cv::Mat &**src**,cv::Mat &**dst**,const cv::Size **B**,const cv::Size **S**)

Parameters:
* **src** - The source image.
* **dst** - The destination image.
* **B** - Number of blocks.
* **S** - Number of regions divided by the step size. S should >2xB. .This should be the "Bx2" or "Bx4" or "Bx8" etc multiple of 2. "S" should be B's power (i.e., 2,4,8,16,32,64,128...). Bigger S, better image quality, and slower.


### [local] YuBajaj2004			
Local contrast enhancement.

**[Reference]** _Z. Yu and C. Bajaj, "A fast and adaptive method for image contrast enhancement," ICIP, vol. 2, pp. 1001-1004, 2004._

**[Developer]** Jie-Cyun Yu (michec212@yahoo.com.tw)

**C++:** bool YuBajaj2004(const cv::Mat &**src**,cv::Mat &**dst**,const int **blockheight**,const int **blockwidth**,const float **C**=0.85f,bool **anisotropicMode**=false,const float **R**=0.09f)

Parameters:
* **src** - The source image.
* **dst** - The destination image.
* **blockheight** - Block's height.
* **blockwidth** - Block's width.
* **C** - Within [0,1] - this is only for isotropic mode
* **anisotropicMode** - false-isotropic mode; true-anisotropic mode (iso needs C; ani needs R, respectively)
* **R** - within [0.01,0.1] - this is only for anisotropic mode


### [local] KimKimHwang2001			
Local contrast enhancement.	

**[Abbr]** partially overlapped sub-block histogram equalization (POSHE)

**[Reference]** _J. Y. Kim, L. S. Kim, and S. H. Hwang, "An advanced contrast enhancement using partially overlapped sub-block histogram equalization," TCSVT, vol. 11, no. 4, pp. 475-484, 2001._

**[Developer]** Yun-Fu Liu (yunfuliu@gmail.com)
		
**C++:** bool KimKimHwang2001(const cv::Mat &**src**,cv::Mat &**dst**,const cv::Size **B**,const cv::Size **S**)

Parameters:
* **src** - The source image.
* **dst** - The destination image.
* **B** - Number of blocks.
* **S** - Number of regions divided by the step size. S should >2xB. .This should be the "Bx2" or "Bx4" or "Bx8" etc multiple of 2. "S" should be B's power (i.e., 2,4,8,16,32,64,128...). Bigger S, better image quality, and slower.


### [local] Stark2000			
Local contrast enhancement.

**[Reference]** _J. A. Stark, "Adaptive image contrast enhancement using generalizations of histogram equalization," TIP, vol. 9, no. 5, pp. 889-896, 2000._

**[Developer]** Yun-Fu Liu (yunfuliu@gmail.com)
	
**C++:** bool Stark2000(const cv::Mat &**src**,cv::Mat &**dst**,const int **blockheight**,const int **blockwidth**,const float **alpha**=0.5f,const float **beta**=0.5f)

Parameters:
* **src** - The source image.
* **dst** - The destination image.
* **blockheight** - Block's height.
* **blockwidth** - Block's width.
* **alpha** - 0~1. 0: histogram equalization; 1: local-mean subtraction effect.
* **beta** - 0~1.


### [local] MSRCR1997
Local contrast enhancement.

**[Abbr]** Multi-Scale Retinex with Color Restoration (MSRCR)

**[Reference]**  _D. J. Jobson, Z.-U. Rahman, and G. A. Woodell, “A multiscale retinex for bridging the gap between color images and the human observation of scenes,” IEEE Trans. Image Process., vol. 6, no. 7, pp. 965–976, Jul. 1997._ 

**[Developer]** Jin-Yu Syue (mystory442t@hotmail.com)

**C++:** bool **MSRCR1997**(const cv::Mat &**src**,cv::Mat &**dst**,int Nscale);

Parameters:
* **src** - The source image.
* **dst** - The destination image.
* **Nscale** - Number of scale(between 1~3).

Example:

    MSRCR1997(src,dst,3);


### [global] GlobalHistogramEqualization1992
Global contrast enhancement.

**[Abbr]** global histogram equalization (GHE)

**[Reference]** _R. C. Gonzalez and R. E. Woods, Digital Image Processing, 2nd ed., Reading, MA: Addison-Wesley, 1992._

**[Developer]** Yun-Fu Liu (yunfuliu@gmail.com)

**C++:** bool GlobalHistogramEqualization1992(const cv::Mat &**src**,cv::Mat &**dst**)

Parameters:
* **src** - The source image.
* **dst** - The destination image.

Example:

    GlobalHistogramEqualization1992(src,dst);


### [local] AHE1974
Local contrast enhancement.

**[Abbr]** Adaptive histogram equalization (AHE)

**[Reference]** _D. J. Ketcham, R. W. Lowe & J. W. Weber: Image enhancement techniques for cockpit displays. Tech. rep., Hughes Aircraft. 1974._

**[Developer]** Yun-Fu Liu (yunfuliu@gmail.com)

**C++:** bool AHE1974(const cv::Mat &**src1b**,cv::Mat &**dst1b**,const cv::Size **blockSize**)

Parameters:
* **src1b** - The source image in CV_8UC1 format.
* **dst1b** - The destination image in CV_8UC1 format.
* **blockSize** - Block size.


### [local]  CLAHE1987
Regional contrast enhancement method.

**[Abbr]** Contrast limited adaptive histogram equalization (CLAHE)

**[Reference]** _S. M. Pizer, E. P. Amburn, J. D. Austin, et al.: Adaptive Histogram Equalization and Its Variations. Computer Vision, Graphics, and Image Processing 39 (1987) 355­-368._

**[Developer]** Jie-Cyun Yu (michec212@yahoo.com.tw)

**C++:** bool CLAHE1987(const cv::Mat &**src**,cv::Mat &**dst**, cv::Size **blockSize**, float **L** = 0.03);

Parameters:
* **src** - The source image.
* **dst** - The destination image.
* **blockSize** - Block's size. Should be an odd value.
* **L** - Clip limit. L=[0,1].

Example:

    CLAHE1987(src,dst,cv::Size(65,65));


### [local]  CLAHEnon1987
Non-overlapped version of the CLAHE (involves interpolation).

**[Abbr]** Contrast limited adaptive histogram equalization (CLAHE)

**[Reference]** _S. M. Pizer, E. P. Amburn, J. D. Austin, et al.: Adaptive Histogram Equalization and Its Variations. Computer Vision, Graphics, and Image Processing 39 (1987) 355­-368._

**[Developer]** Jie-Cyun Yu (michec212@yahoo.com.tw)

**C++:** bool CLAHEnon1987(const cv::Mat &**src**,cv::Mat &**dst**, cv::Size **nBlock**, float **L** = 0.03);

Parameters:
* **src** - The source image.
* **dst** - The destination image.
* **nBlock** - Number of blocks.
* **L** - Clip limit. L=[0,1].

Example:

    CLAHEnon1987(src,dst,cv::Size(8,8));


### [local]  SimplestColorBalance

**[Abbr]** It corrects underexposed images, or images taken in artificial lights or special natural lights in a simple way.

**[Reference]** Nicolas Limare, Jose-Luis Lisani, Jean-Michel Morel, Ana Belén Petro, and Catalina Sbert, Simplest Color Balance, Image Processing On Line, 1 (2011). http://dx.doi.org/10.5201/ipol.2011.llmps-scb

**[Developer]** Jin-Yu Syue (mystory442t@hotmail.com)

**C++:** bool SimplestColorBalance(const cv::Mat ori,cv::Mat ret,float upperthresh,float lowerthresh)

Parameters:
* **src** - The source image.
* **dst** - The destination image. The type is CV_32FC1 and the scale is between 0-255. 
* **upperthresh** - Input value 1~0. 0.01 is recommended.
* **lowerthresh** - Input value 1~0. 0.01 is recommended.

Example:

    	SimplestColorBalance(RetinexOut,RetinexOut,0.01,0.01);
