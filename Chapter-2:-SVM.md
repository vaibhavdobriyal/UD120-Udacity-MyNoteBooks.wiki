By the way brush up Python arrays in case you are new to Python.
[http://docs.scipy.org/doc/numpy/reference/arrays.ndarray.html](http://docs.scipy.org/doc/numpy/reference/arrays.ndarray.html)


Summary - SVM (Support Vector Machine) does outlier correction and then classifies and then maximises the Margins.

Play with C, Gamma and Kernel to present better and clearer Decision Surfaces - this may however lead to more overfitting.
The sample implementation code is here.

    from sklearn import svm
    clf=svm.SVC(kernel='linear')

    t0 = time()
    clf.fit(features_train,labels_train) 
    print "training time:", round(time()-t0, 3), "s"

    t0 = time()
    predict=clf.predict(features_test)
    print "predict time:", round(time()-t0, 3), "s"

    from sklearn.metrics import accuracy_score
    accuracy_score(labels_test,predict)

    print(accuracy_score(labels_test,predict))

Reducing the size of the dataset as expected reduces the time. 
Further introducing C introduced optimisations of the time. For example for the dataset provided the time taken for one tenth of the training data set decreased when we introduced C values and increased it from 1.0 to 10000 but then at 100000 the value again dropped. 

Notes to self (Stupid things in case you are not an expert in Python)
These are ndarray and following methods may help you explore your arrays like the pred one

    print(type(predict))
    print((predict.shape))
    print(predict.dtype)
    
    #Create a new array by iterating the result set and identifying if a value matches. The matched values are added
    n = []
    [n.append(e) for e in orig_Arrya if e == "condition to match"]
    print(len(n))
