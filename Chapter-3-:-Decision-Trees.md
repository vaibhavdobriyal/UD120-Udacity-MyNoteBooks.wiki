### your code goes here--now create 2 decision tree classifiers,
Following is the sample code
    
    from sklearn import tree
	clf2=tree.DecisionTreeClassifier(min_samples_split=2)
	clf50=tree.DecisionTreeClassifier(min_samples_split=50)
	### one with min_samples_split=2 and one with min_samples_split=50

	clf2=clf2.fit(features_train,labels_train)
	clf50=clf50.fit(features_train,labels_train)

	predict2=clf2.predict(features_test)
	predict50=clf50.predict(features_test)

	### compute the accuracies on the testing data and store
	### the accuracy numbers to acc_min_samples_split_2 and
	### acc_min_samples_split_50, respectively

	from sklearn.metrics import accuracy_score
	acc_min_samples_split_2=accuracy_score(labels_test,predict2)
	acc_min_samples_split_50=accuracy_score(labels_test,predict50)