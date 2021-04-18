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

The code originally was set to run 25 epochs. This was taking a significant amount of time. I had to end the processing before it could finish.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%204%20(ICP%2011)/Screenshots/pt2_output_C.png)

I decided to set epochs to 5:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%204%20(ICP%2011)/Screenshots/pt1_output.png)

Even though accuracy is only 57%, you can see it increased with every epoch. So, I'd assume running it on the full 25 epochs would have produced very good results.

### Part 2

I used this code to view the first 4 images from the training data.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%204%20(ICP%2011)/Screenshots/pt2_code_A.png)

Output:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%204%20(ICP%2011)/Screenshots/pt2_output_A.png)

You can see the images are blurry, but there is a frog, truck, truck, and deer.

I implemented this code after the model ran:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%204%20(ICP%2011)/Screenshots/pt2_code_B.png)

Output:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%204%20(ICP%2011)/Screenshots/pt2_output_B.png)

it only prints "6, 8, 9, 6". This is how the photos are categorized.

Categories:

0: airplane
1: automobile
2: bird
3: cat
4: deer
5: dog
6: frog
7: horse
8: ship
9: truck

So, the frog and second truck are correct. The first truck was predicted to be a ship and the deer was predicted to be a frog.

However, you'll notice I only let it run for one epoch and produced an accuracy of only 32.28%. If I was able to let it process for longer, it would have changed the outcome.

### Part 3

Accuracy Graph:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%204%20(ICP%2011)/Screenshots/pt3_output_Acc.png)

Loss Graph:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%204%20(ICP%2011)/Screenshots/pt3_output_Loss.png)

You can see accuracy steadily increases while loss steadily decreases. This is good.

# D. Video link 

https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%204%20(ICP%2011)/ICP%2011%20video.mkv

# E. Conclusion 
### I. What you have learned from the ICP 

This ICP went over details of a Convolutional Neural Network. Since this is what my group is doing for a project, it was beneficial for me.

## II. What challenge you have faced

I was very confused about the original source code not running. It was a challenge to troubleshoot and correct the errors.

Additionally, the code taking so long to process is an issue. Therefore I'm unable to achieve the models full potential. I'm unsure if that's all my machine is capable of, or if I can alter settings or implement code aid in this issue.
