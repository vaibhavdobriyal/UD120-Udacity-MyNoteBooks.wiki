Target = Slope (Input) + Intercept (Yeah Linear)

y=mx+b

RegressionQuiz.py code was not working and the method submitFit() required changes

    def submitFit():
    # all of the values in the returned dictionary are expected to be
    # numbers for the purpose of the grader.
    return {"networth":km_net_worth[0,0],
            "slope":slope[0,0],
            "intercept":intercept[0],
            "stats on test":test_score,
            "stats on training": training_score

TODO - Minimising the sum of squared errors algorithms
Ordinary Least Squares (Used by sklearn linear regression)
gradient decent

Read more on these :)

Summary - Regression vs. Supervised Classification

![http://drive.google.com/uc?export=view&id=0B8LDaGBU3yLsU042S2VzWHg3OEU]

## Regression 
#score x,y - feature should not be run
print "R square train", reg.score(feature_train,target_train)