### readTrain / readTest / write
Read the training set data / Write the output information.

**[Abbr]** Read the training set data (readTrain) / Read the testing set data (readTest) / Write the output information (write) .

**[Reference]** _ Non _

**[Developer]** Li-Ying Chang (dogru333338@gmail.com)

**C++:** void mldata::**readTrain**(std::vector<pixkit::classification::SSample>& **data**, const std::string **file**) / 
**C++:** void mldata::**readTest**(std::vector<pixkit::classification::SSample>& **data**, const std::string **file**) / 
**C++:** void mldata::**write**(std::vector<pixkit::classification::SSample>& **data**, const std::string **file**)

Parameters:
readTrain / readTest
* **data** - Input the **file** data into the vector of data.
* **file** - The file Name.


Example:

    readTrain(dataset, "XXXXX.txt"); or tring file1 = "XXXXX.txt"; readTrain(dataset, file1.c_str());

### readTest
Read the testing set data 

**[Abbr]**
Read the testing set data (readTest)

**[Reference]** _ Non _

**[Developer]** Li-Ying Chang (dogru333338@gmail.com)