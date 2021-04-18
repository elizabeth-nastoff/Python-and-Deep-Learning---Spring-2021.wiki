# A. Description about the ICP

This lesson covers Image classification with CNN

# B. Objective 

### Part 1

Follow the instruction below and then report how the performance changed.(apply all at once)
* Convolutional input layer, 32 feature maps with a size of 3×3 and a rectifier activation function.
* Dropout layer at 20%.
* Convolutional layer, 32 feature maps with a size of 3×3 and a rectifier activation function.
* Max Pool layer with size 2×2.
* Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.
* Dropout layer at 20%.
* Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.
* Max Pool layer with size 2×2.
* Convolutional layer, 128feature maps with a size of 3×3 and a rectifier activation function.
* Dropout layer at 20%.
* Convolutional layer,128 feature maps with a size of 3×3 and a rectifier activation function.
* Max Pool layer with size 2×2.
* Flatten layer.
* Dropout layer at 20%.
* Fully connected layer with 1024 units and a rectifier activation function.
* Dropout layer at 20%.
* Fully connected layer with 512 units and a rectifier activation function.
* Dropout layer at 20%.
* Fully connected output layer with 10 units and a Softmax activation function

Did the performance change?

### Part 2

Predict the first 4 images of the test data using the above model. Then, compare with the actual label for those 4 images to check whether or not the model has predicted correctly.

### Part 3

Visualize Loss and Accuracy using the history object

# C. Design/ implementation

The given source code would not run as is. In my files, it is left unedited as "image_classification.py". Here is the error given without any changes:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%204%20(ICP%2011)/Screenshots/1.png)

I suspect this is due to the source code not being compatible with the new versions of software (Keras) I have installed. After google searching the error, I saw it was suggested to change the syntax to "K.set_image_data_format('channels_first')". You can see that line commented out, because it didn't work either. Here is the error produced after trying that:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%204%20(ICP%2011)/Screenshots/2.png)

Commenting the line out completely wasn't a final solution either:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%204%20(ICP%2011)/Screenshots/3.png)

So this feature is not being utilized in my code at all. After implanting the full model and making a few other changes, I managed to get the code to run.

### Part 1

A portion of the model was already provided. So here is the complete model after adding additional layers:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%204%20(ICP%2011)/Screenshots/pt1_model.png)

I was forced to cut off the Epochs at 5, still taking a significant amount of time to run.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%204%20(ICP%2011)/Screenshots/pt1_output.png)

Even though accuracy is only 57%, you can see it increased with every epoch. So, i'd assume running it on the full 25 epochs would have produced very good results.

### Part 2


### Part 3




# D. Video link 


# E. Conclusion 
### I. What you have learned from the ICP 


## II. What challenge you have faced
