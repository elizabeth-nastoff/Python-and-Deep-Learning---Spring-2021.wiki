# A. Description about the ICP

This lesson covers classification. Here we implement a few machine learning algorithms with the Scikit learn Python module

# B. Objective 

### Part 1

find the correlation between ‘survived’(target column) and ‘sex’ column for the Titanic use case in class. 

### Part 2

Implement Naive Bayes with the scikit-learn library

### Part 3

Implement linear SVM method using scikit library

# C. Design/ implementation

### Part 1

I created a new file importing pandas, seaborn, and matplotlib.pyplot. I aquired the data on Titanic Survival by reading in the provided CSV files. I then plotted a portion of this data to get a visual representation of the ages of people who died and who didn't. 

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%204/screenshots/Part1_a.png)

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%204/screenshots/Part1_b.png)

I think the plots differ enough to be relevant to the data. However, I think this shows it would not be practical to judge survival purely off age. The results aren't wildly different.

### Part 2

Here is my implementation of Naive Bayes used on the glass.csv file.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%204/screenshots/part2_a.png)

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%204/screenshots/part2_b.png)

Accuracy was never incredibly high. Running the code several times, I got results around 40 - 60. This particular screenshot is of course on the higher end. 

### Part 3

Next I used the Lincear SVC model on the same data as part 2. 

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%204/screenshots/Part3_a.png)

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%204/screenshots/Part3_b.png)

The accuracy of this algorithm sometimes scored the same as Naive bayes, but seemed to be lower overall. For both exercises, I used "Type" as the label for predicting types in y. All the other data is used as features in x. Type seemed to be the most distinct value.

# D. Video link 

https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%204/My_video4.mkv

# E. Conclusion 
## I. What you have learned from the ICP 

I have previously done these algorithms in R, so using the python scikit library is new to me. 

## II. What challenge you have faced

My first challenge was being unable to get PyPlot to output a graph. I had to use the code "plt.show()" at the end of my code for it to print.

next, I had warnings while running the ML algorithms. I'm unsure if these are a concern.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%204/screenshots/Part3_Warnings.png)


