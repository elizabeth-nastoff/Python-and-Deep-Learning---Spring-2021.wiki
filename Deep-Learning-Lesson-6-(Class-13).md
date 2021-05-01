# A. Description about the ICP

This lesson covers types and applications of Autoencoder.

# B. Objective 

### Part 1

Add one more hidden layer to autoencoder

### Part 2

Do the prediction on the test data and then visualize one of the reconstructed version of that test data. Also, visualize the same test data before reconstruction using Matplotlib

### Part 3

Repeat the question 2 on the denoisening autoencoder

### Part 4

plot loss and accuracy using the history object

# C. Design/ implementation

Running source code with no changes -

**autoencoder.py**

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%206%20(ICP%2013)/screen%20shots/1.png)

Loss after 5 epochs: 0.6926

**Denosing_Autoencoder.py**

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%206%20(ICP%2013)/screen%20shots/2.png)

Loss after 10 epochs: 0.6956

### Part 1

I added a second layer with the line, "encoded = Dense(encoding_dim, activation='relu')(encoded). The new layer is still size 32 but the first encoded layer is increased to a size of 64.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%206%20(ICP%2013)/screen%20shots/part%201_model.png)

output: 

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%206%20(ICP%2013)/screen%20shots/part%201_output.png)

This didn't really have much of an effect on the loss. At least nothing noticeable with 5 epochs. It went from 0.6945 to 0.6938

### Part 2

Original image:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%206%20(ICP%2013)/screen%20shots/part%202_output3.png)

prediction output:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%206%20(ICP%2013)/screen%20shots/part%202_output4.png)

Loss is still 0.6945:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%206%20(ICP%2013)/screen%20shots/part%202_output5.png)

I decided to see what would happen if I increased the epochs to 1000. You can see, this produced the closest image to a shoe:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%206%20(ICP%2013)/screen%20shots/part%202_output1.png)

Loss after 1000 epochs: 0.4546

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%206%20(ICP%2013)/screen%20shots/part%202_output2.png)

### Part 3

The image is still the same shoe shown in part 2.

As expected, with the original code set to epochs of 10, the prediction was just a blur.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%206%20(ICP%2013)/screen%20shots/part%203_output2.png)

Loss is 0.6937 -

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%206%20(ICP%2013)/screen%20shots/part%203_output3.png)

I decided to see what would happen at epochs=500. The results were better, but still not quite a shoe.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%206%20(ICP%2013)/screen%20shots/part%203_output4.png)

However, the loss was 0.5063 after 500. So I suspect if I had 1000 epochs, it would have predicted a similar, if not better image than we got in part 2.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%206%20(ICP%2013)/screen%20shots/part%203_output5.png)

### Part 4

I created accuracy and loss graphs based off the denosing autoencoder. Results left with 10 epochs:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%206%20(ICP%2013)/screen%20shots/part%204_output3.png)

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%206%20(ICP%2013)/screen%20shots/part%204_output1.png)

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%206%20(ICP%2013)/screen%20shots/part%204_output2.png)

You can see the loss steadily but slowly decreases. For accuracy, the training set doesn't change much but the testing set is higher and goes up and down a bit. But you can see from the scale of 0.0016 to 0.0022, it is low accuracy with not much variation.

So I decided to run the graphs with 100 epochs.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%206%20(ICP%2013)/screen%20shots/part%204_output4.png)

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%206%20(ICP%2013)/screen%20shots/part%204_output5.png)

Both graphs still show a similar pattern as before, but with some more detail. You can see the testing set begins to have better accuracy than the training set after about 40 epochs.

### bonus

Visualize the compressed version of the input data in the middle layer

I took the encoded layer with the code "encoder = Model(input_img, encoded)" then used the lines of code below to try and get a plot.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%206%20(ICP%2013)/screen%20shots/bonus_code.png)

Output:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%206%20(ICP%2013)/screen%20shots/bonus_output.png)

I don't believe this is what we're looking for here. But maybe its a start to get there.

# D. Video link 

https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%206%20(ICP%2013)/video16.mkv

# E. Conclusion 
### I. What you have learned from the ICP 

I've never used autoencoders before so it was an interesting topic.

### II. What challenge you have faced

The prediction images produced were not good until I made a massive increase to the number of epochs ran.