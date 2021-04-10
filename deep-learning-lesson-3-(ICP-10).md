# A. Description about the ICP

This lesson covers types of ANNs and Recurrent Neural Network.

# B. Objective 

### Part 1

In the code provided, there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run

### Part 2

Add embedding layer to the model, did you experience any improvement?

### Part 3

Apply the code on 20_newsgroup data set we worked in the previous classes:

fromsklearn.datasets importfetch_20newsgroupsnewsgroups_train =fetch_20newsgroups(subset='train', shuffle=True, categories=categories,)


# C. Design/ implementation

Running the source code with no edits:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%203%20(ICP10)/Screenshots/1.PNG)

There is a NameError due to input_dim not being defined.

### Part 1

As mentioned above, the first error that had to be changed was declaring input_dim. I did this with the line "input_dim = len(sentences[0])". This must be done after "sentences" is tokenized.

Next I changed The number of neurons in the last layer to 10. Lastly, I changed the activation function to "softmax". While testing, it also worked with "relu". 

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%203%20(ICP10)/Screenshots/2.png)

Here is the output after all changes:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%203%20(ICP10)/Screenshots/3.png)

accuracy goes up to 0.85

### Part 2

By adding the embedding layer alone, my machine took about 20 minutes to run this script. The accuracy still seems low. Here is the output:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%203%20(ICP10)/Screenshots/pt2_attempt1.png)

I tried to add another dense layer, which cut the processing time in about half. however, the accuracy results are very similar. 

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%203%20(ICP10)/Screenshots/pt2%20attempt%202.png)

It was unclear if we were supposed to keep other layers, or have the embedding layer on its own.

# D. Video link 

https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%203%20(ICP10)/Video.mkv

# E. Conclusion 
### I. What you have learned from the ICP 
the Embedding layer is interesting but I'm unsure why it takes so long to run on my machine.

## II. What challenge you have faced

the CSV file used is too large to push to git. So I had to push it in a zip file. 

I am also lost at how to execute part 3. The input is completely different than the rest of this assignment, so I don't believe theres any way to smoothly implement it without completely typing new script. 