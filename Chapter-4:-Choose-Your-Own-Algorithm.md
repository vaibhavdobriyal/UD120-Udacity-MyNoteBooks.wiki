I am going to try all the three options.

# K Nearest Neighbours 
Reference http://scikit-learn.org/stable/modules/neighbors.html
Remember to focus on Classifiers and not on the Regression

Neighbors-based classification is a type of instance-based learning or non-generalizing learning: it does not attempt to construct a general internal model, but simply stores instances of the training data. Classification is computed from a simple majority vote of the nearest neighbors of each point: a query point is assigned the data class which has the most representatives within the nearest neighbors of the point.

## OSX Mathplotlib Issues

Traceback (most recent call last):
  File "your_algorithm.py", line 3, in <module>
    import matplotlib.pyplot as plt
  File "/usr/local/Cellar/python/2.7.11/Frameworks/Python.framework/Versions/2.7/lib/python2.7/site-packages/matplotlib/pyplot.py", line 114, in <module>
    _backend_mod, new_figure_manager, draw_if_interactive, _show = pylab_setup()
  File "/usr/local/Cellar/python/2.7.11/Frameworks/Python.framework/Versions/2.7/lib/python2.7/site-packages/matplotlib/backends/__init__.py", line 32, in pylab_setup
    globals(),locals(),[backend_name],0)
  File "/usr/local/Cellar/python/2.7.11/Frameworks/Python.framework/Versions/2.7/lib/python2.7/site-packages/matplotlib/backends/backend_macosx.py", line 24, in <module>
    from matplotlib.backends import _macosx
RuntimeError: _Python is not installed as a framework. The Mac OS X backend will not be able to function correctly if Python is not installed as a framework. See the Python documentation for more information on installing Python as a framework on Mac OS X. Please either reinstall Python as a framework, or try one of the other backends. If you are Working with Matplotlib in a virtual enviroment see 'Working with Matplotlib in Virtual environments' in the Matplotlib FAQ_

This causes issue as the program will run only with the system Python and not with the virtual environment set up.
http://matplotlib.org/faq/virtualenv_faq.html

I gave up!
Instead I have relied on Pycharm which is able to run my program for now.

Here is the code for Nearest Centroid

        from sklearn.neighbors.nearest_centroid import NearestCentroid
	clf = NearestCentroid()

	t0 = time()
	clf.fit(features_train,labels_train) 
	print "training time:", round(time()-t0, 3), "s"
	try:
	    prettyPicture(clf, features_test, labels_test)
	except NameError:
	    pass

	t0 = time()
	predict=clf.predict(features_test)
	print "predict time:", round(time()-t0, 3), "s"
	from sklearn.metrics import accuracy_score
	accuracy_score(labels_test,predict)
	print(accuracy_score(labels_test,predict))

Want to read more Adaboost
https://chrisjmccormick.wordpress.com/2013/12/13/adaboost-tutorial/

## Adaboost and Random-Forest need more attention and will have to be parked for now.
These are part of the ensemble 