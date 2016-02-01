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

