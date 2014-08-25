### readTrain
Read the training set data.

**[Abbr]** Read the training set data (readTrain).

**[Type]** Class-number feature1 feature2 feature3 ...

Example:
    pixkit::Timer tmr1("c1");
    Iris-setosa 5.100000 3.500000 1.400000 0.200000 
    Iris-setosa 4.900000 3.000000 1.400000 0.200000 
    Iris-setosa 4.700000 3.200000 1.300000 0.200000 
    Iris-setosa 4.600000 3.100000 1.500000 0.200000 
    Iris-setosa 5.000000 3.600000 1.400000 0.200000 

**[Developer]** Li-Ying Chang (dogru333338@gmail.com)

**C++:** void mldata::**readTrain**(std::vector < pixkit::classification::SSample >& **data**, const std::string **file**)

Parameters:

* **data** - Input the **file** data into the vector of data.
* **file** - The file Name.


Example:

    readTrain(dataset, "XXXXX.txt"); or String file = "XXXXX.txt"; readTrain(dataset, file.c_str());

### readTest
Read the testing set data.

**[Abbr]**
Read the testing set data (readTest).


**[Developer]** Li-Ying Chang (dogru333338@gmail.com)

**C++:** void mldata::**readTest**(std::vector < pixkit::classification::SSample >& **data**, const std::string **file**)

Parameters:

* **data** - Input the **file** data into the vector of data.
* **file** - The file Name.

Example:

    readTest(sample, "XXXXX.txt"); or String file = "XXXXX.txt"; readTest(sample, file.c_str());

### write
Write the output result.

**[Abbr]**
Write the output information (write).

**[Developer]** Li-Ying Chang (dogru333338@gmail.com)

**C++:** void mldata::**write**(std::vector < pixkit::classification::SSample >& **data**, const std::string **file**)

Parameters:

* **data** - Output the final data into the **file**.
* **file** - The file Name.

Example:

    write(sample, "XXXXX.txt"); or String file = "XXXXX.txt"; write(sample,file.c_str());