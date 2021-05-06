# A. Description about the ICP

An introduction to using Deep Learning programming on Keras.

Use case- Predicting the diabetes disease

# B. Objective 

### Part 1

Use the use case in the class:

a. Add more Dense layers to the existing code and check how the accuracy changes.

### Part 2

Change the data source to Breast Cancer dataset * available in the source code folder and make required changes. Report accuracy of the model.

### Part 3

Normalize the data before feeding the data to the model and check how the normalization change your accuracy (code given below).

fromsklearn.preprocessing 

importStandardScalersc = StandardScaler()

# C. Design/ implementation

Source code before changes:

**basicOp.py**

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%201%20(ICP%208)/screenshots%20NEW/1.png)

acc: 69.79%

### Part 1

Here I added 3 additional dense layers. They are the same as the first.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%201%20(ICP%208)/screenshots%20NEW/part1_model.png)

Output:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%201%20(ICP%208)/screenshots%20NEW/part1_output1.png)

The accuracy improved a bit to 71%

### Part 2

Changing the dataset required different prepossessing. There was a blank column that needed to be deleted. And I changed "M" and "B" in the diagnosis column to values of 1 and 0. I set the diagnosis as y and everything else as x

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%201%20(ICP%208)/screenshots%20NEW/part2_code.png)

Output:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%201%20(ICP%208)/screenshots%20NEW/part2_output1.png)

accuracy is 92.3%.

### Part 3

Code used to utilize standard scaling:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%201%20(ICP%208)/screenshots%20NEW/part3_code.png)

Output:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%201%20(ICP%208)/screenshots%20NEW/part3_output.png)

accuracy increased to 95.8%

# D. Video link 

https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%201%20(ICP%208)/icp8%20video.mkv

# E. Conclusion 
### I. What you have learned from the ICP 

This lesson was a good review on how to initialize a basic ML algorithm

## II. What challenge you have faced

installation was initially an issue for me. It took me several hours to finally get everything running properly 
