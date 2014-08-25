### readTrain
Read the training set data.

**[Abbr]** Read the training set data (readTrain).

**[Type]** Class-number feature1 feature2 feature3 ...

Example 1:

    pixkit::Timer tmr1("c1");
    for(int i=0;i<5;i++){
        tmr1.Start();
        func();
        tmr1.StopAndReport();
    }
    /////////////////////////
    // output
    [c1] CumuTime: 0.0349389s, #run:    1, AvgTime: 0.0349389s
    [c1] CumuTime: 0.0566038s, #run:    2, AvgTime: 0.0283019s
    [c1] CumuTime: 0.0779796s, #run:    3, AvgTime: 0.0259932s
    [c1] CumuTime: 0.0995171s, #run:    4, AvgTime: 0.0248793s
    [c1] CumuTime: 0.121104s, #run:    5, AvgTime: 0.0242207s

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