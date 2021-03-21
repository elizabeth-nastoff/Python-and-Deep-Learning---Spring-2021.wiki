# A. Description about the ICP

This lesson we will use image classification on hand written digits in a dataset.

original source code:

https://umkc.box.com/s/10nrlk6216fncengv7qxbbw5o9vgc3hs

# B. Objective 

### Part 1

Plot the loss and accuracy for both training data and validation data using the history object in the source code.

### Part 2

Plot one of the images in the test data, and then do inferencing to check what is the prediction of the model on that single image

### Part 3

We had used 2 hidden layers and Relu activation. Try to change the number of hidden layer and the activation to tanh or sigmoid and see what happens

### Part 4

Run the same code without scaling the images and check the performance

# C. Design/ implementation

### Part 1

Here is the output without changing any of the code:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson2/screenshots/1.png)

Loss for training and validation data:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson2/screenshots/loss_graph.png)

Accuracy for training and validation data:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson2/screenshots/acc_graph.png)

### Part 2

This is how I picked out the image at test_data[0]. The title of the image outputted is the predicted value, 7, which is correct.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson2/screenshots/pt%202_code.png)

Output:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson2/screenshots/pt%202_output.png)

### Part 3

Here I replaced Relu activation with sigmoid

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson2/screenshots/pt%203_code.png)

Output:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson2/screenshots/pt%203_output.png)

The accuracy is nearly the same but loss has decreased.

### Part 4

All I did here was comment out the lines of code that scaled the data. This was still preformed using sigmoid activation.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson2/screenshots/pt4.png)

Accuracy has slightly lowered and loss has slightly increased. 

# D. Video link 

https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson2/ML%20ICP2%20Video.mkv

# E. Conclusion 
### I. What you have learned from the ICP 

This was my first time using images instead of numeric data on these types of algorithms. It's almost nicer to input and not spending as much time cleaning a numeric csv file.

## II. What challenge you have faced

Since accuracy and loss didn't appear to significantly change, I'm unsure if I followed the correct steps in altering the model.