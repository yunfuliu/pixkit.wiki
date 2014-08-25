### [struct] SSample
This is a common struct for all classification algorithms for storing their class number and corresponding feature vector. 

**C++:** struct **SSample**()

Values:
* std::string **classnumber**
  - **classnumber** - Class of the sample.
* std::vector < double > **features**
  - **features** - Sample's feature vector.

### KNN
Conventional K-Nearest Neighbor Algorithm.

**[Abbr]** Conventional K-Nearest Neighbor Algorithm (KNN)

**[Reference]** _T. M. Mitchell, Machine Learning, McGraw-Hill, NewYork, 1997._ 

**[Reference]** _Nigsch F, Bender A, van Buuren B, Tissen J, Nigsch E, Mitchell JB (2006). "Melting point prediction employing k-nearest neighbor algorithms and genetic parameter optimization". Journal of Chemical Information and Modeling 46 (6): 2412–2422._

**[Developer]** Li-Ying Chang (dogru333338@gmail.com)

**C++:** bool classification::**KNN**(std::vector<SSample> &**sample**,std::vector<SSample> &**dataset**, int **k**)

Parameters:
* **sample** - The testing data. Notably, the length of feature vector should be identical to that of the **dataset**.
* **dataset** - The training data. Notably, the length of feature vector should be identical to that of the **sample**.
* **k** - K-closest (in some distance sense) neighbors from the training set posses. 

Example:

    KNN(sample,dataset,k);