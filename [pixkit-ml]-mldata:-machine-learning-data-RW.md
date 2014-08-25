### readTrain
Read the training set data.

**[Abbr]** Read the training set data (readTrain)

**[Reference]** _ Non _

**[Developer]** Li-Ying Chang (dogru333338@gmail.com)

**C++:** bool thresholding::**LAT2011**(const cv::Mat &**src**,cv::Mat &**dst**, int **windowSize**, int **k**)
**C++:** void mldata::**readTrain**(std::vector<pixkit::classification::SSample>& **data**, const std::string **file**)

Parameters:
* **data** - Put the **file** data into the vector of data.
* **file** - The file Name.


Example:

    readTrain(dataset, "XXXXX.txt");
or
    string file1 = "XXXXX.txt";
    readTrain(dataset, file1.c_str());
