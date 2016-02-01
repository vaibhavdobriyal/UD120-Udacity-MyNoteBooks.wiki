Following are my notes corresponding to the chapter one

# Bayes' Theorem

Bayes’ theorem is a classical law, stating that the probability of observing an outcome given the data is proportional to the probability of observing the data given the outcome, times the prior probability of the outcome. 

The **Naive probability** model assumes that the input data are independent of one another (a big assumption in real world), and conditional on the outcome.

Care for a simple example (helpful for those with zero or no statistics background).
![Sample Data Set](
http://drive.google.com/uc?export=view&id=0B8LDaGBU3yLsLUlySDAycUtaTEE)

**Prior probabilities** are based on the earlier experiment outcomes.

For example probability of an outcome being of "O" type is 30/45 or 2/3 or 66% where as the probability of an item being "X" is 15/45 or 1/3 or 33%.

Now given this information, let us introduce "N" a new observation. Now looking at it's new neighbours is 66% * 3/30 =0.06
3/30 comes from the fact that there are 3 "O" points in the immediate neighbourhood out of the total of 30 "O"s that we have. Similarly the probability of "N" being og type "X" is  33%*1/15 = 0.02.

These are called **posterior probabilities**.

## Let us move one step up
Problem statement:  
https://www.youtube.com/watch?time_continue=4&v=EL5z2lUuxY4

Solution:
https://www.youtube.com/watch?v=LIQrs3dviIs

Summary
![Summary Algo](http://drive.google.com/uc?export=view&id=0B8LDaGBU3yLsLVVlSHdjTmgtWnM)

Want to read in a more technical manner
http://scikit-learn.org/stable/modules/naive_bayes.html