### readTrain
Read the training set data.

**[Abbr]** Read the training set data (readTrain).

**[Reference]** _J. M. Guo and Y. F. Liu  "Improved Block Truncation Coding Using Optimized Dot Diffusion",  IEEE Trans. Image Process.,  vol. 23,  no. 3,  pp.1269-1275, 2014._

**[Developer]** Li-Ying Chang (dogru333338@gmail.com)

**C++:** void mldata::**readTrain**(std::vector<pixkit::classification::SSample>& **data**, const std::string **file**)

Parameters:

* **data** - Input the **file** data into the vector of data.
* **file** - The file Name.


Example:

    readTrain(dataset, "XXXXX.txt"); or tring file1 = "XXXXX.txt"; readTrain(dataset, file1.c_str());

### readTest
Read the testing set data.

**[Abbr]**
Read the testing set data (readTest).

**[Reference]** _ Non _

**[Developer]** Li-Ying Chang (dogru333338@gmail.com)

**C++:** void mldata::**readTest**(std::vector<pixkit::classification::SSample>& **data**, const std::string **file**)

Parameters:

* **data** - Input the **file** data into the vector of data.
* **file** - The file Name.

Example:

    readTest(sample, "XXXXX.txt"); or String file = "XXXXX.txt"; readTest(sample, file.c_str());

### write
Write the output information.

**[Abbr]**
Write the output information (write).

**[Reference]** _ Non _

**[Developer]** Li-Ying Chang (dogru333338@gmail.com)

**C++:** void mldata::**write**(std::vector<pixkit::classification::SSample>& **data**, const std::string **file**)

Parameters:

* **data** - Output the final data into the **file**.
* **file** - The file Name.

Example:

    write(sample, "XXXXX.txt"); or String file = "XXXXX.txt"; write(sample,file.c_str());