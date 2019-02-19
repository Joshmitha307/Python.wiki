Name : Joshmitha Tammareddy

Class id : 36

Mail : jtgc3@mail.umkc.edu

********

Aim : 

1 . Implementing Naïve Bayes method using scikit-learn libraryUse iris dataset available in https://umkc.box.com/s/pm3cebmhxpnczi6h87k2lwwiwdvtxyk8Use cross validation to create training and testing partEvaluate the model on testing part

2. Implement linear SVMmethodusing scikit libraryUse the samedataset aboveWhich algorithm you got better accuracy? Can you justify why?

3. use the SVM with RBF kernel on the same dataset. How the result changed?

*********

Code Explanation :


sklearn is a library which contains all the algorithms and datasets. Using sklearn we import all the algorithms and datasets and matrics, which is a marix containing all the elements in a dataset, and train_test_split from sklearn.model_selection to split the data and perform training and testing on it.


![](https://github.com/Joshmitha307/Python/blob/master/ICP%204/Documentation/1(1).png?raw=true)

The datasets are loaded into Iris and Naive Bayes model is fitted to the data. The dataset is considered as iris.data which is X and iris.target which is Y and prediction is made. The expected result is iris.target and the predicted is iris.target.


![](https://github.com/Joshmitha307/Python/blob/master/ICP%204/Documentation/1(2).png?raw=true)

Cross validation is done to compare the predicted and expected results. A matrix is used to find the accuracy of the classification. Both X and Y are split into training and testing data sets and a test size is given and also the random state is given so that we can understand it easily.


![](https://github.com/Joshmitha307/Python/blob/master/ICP%204/Documentation/1(3).png?raw=true)

The model is then then trained on testing and training data set and the model is evaluated on testing part.


![](https://github.com/Joshmitha307/Python/blob/master/ICP%204/Documentation/1(4).png?raw=true)


Linear SVC model is imported from the sklearn library. The data is divided into X and Y. The SVM model is fitted to the data.


![](https://github.com/Joshmitha307/Python/blob/master/ICP%204/Documentation/2(1).png?raw=true)


The model is trained on testing set and prediction is made based on X and Y.


![](https://github.com/Joshmitha307/Python/blob/master/ICP%204/Documentation/2(2).png?raw=true)

Cross validation is done and the model is evaluated based on testing part.


![](https://github.com/Joshmitha307/Python/blob/master/ICP%204/Documentation/2(3).png?raw=true)


Accuracy score is also imported from sklearn library.


![](https://github.com/Joshmitha307/Python/blob/master/ICP%204/Documentation/3(1).png?raw=true)

The datasets are loaded and split and are trained and tested.


![](https://github.com/Joshmitha307/Python/blob/master/ICP%204/Documentation/3(2).png?raw=true)


RBF model is fitted to the training sets. And prediction is made based on X_test and the accuracy score is printed.


![](https://github.com/Joshmitha307/Python/blob/master/ICP%204/Documentation/3(3).png?raw=true)

*********

Output : 


The Guassian model accuracy is 93.33%


![](https://github.com/Joshmitha307/Python/blob/master/ICP%204/Documentation/1output.png?raw=true)


The accuracy of SVm classifer on training set is 0.98 and on testing set is 0.97


![](https://github.com/Joshmitha307/Python/blob/master/ICP%204/Documentation/2output.png?raw=true)


The RBF Kernel accuracy score is 0.9


![](https://github.com/Joshmitha307/Python/blob/master/ICP%204/Documentation/3output.png?raw=true)


***********

Conclusion : 

By using SVM with the RBF Kernel accuracy has decreased.
