# A. Description about the ICP

This lesson covers types of ANNs and recurrent neural network. 

RNN - Recurrent Neural Network - networks contain loops instead of being feed-forward.

LSTM - Long Short Term Memory - uses "gates" that only lets select information though. 

Use case: Sentiment Analysis on the Twitter data set

# B. Objective 

### Part 1

Save the model and use the saved model to predict on new text data (ex, “A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump”)

### Part 2

Apply GridSearchCV on the source code provided in the class

### Part 3

Apply the code on spam data set available in the source code (text classification on the spam.csvdata set)Evaluation Criteria:

# C. Design/ implementation

Output without changes to source code:

SentimentAnalysis.py 

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%205%20(ICP%2012)/screenshots/1.png)

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%205%20(ICP%2012)/screenshots/2.png)

wordprediction.py

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%205%20(ICP%2012)/screenshots/3.png)

### Part 1

I commented out the original data text example and replaced it with the following text:

"A lot of good things are happening. We are respected again throughout the world, and that's a great thing. @realDonaldTrump"

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%205%20(ICP%2012)/screenshots/pt1_code.png)

nothing else to the script was changed. Here is the output:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%205%20(ICP%2012)/screenshots/pt1_output.png)

Since the instructions just said "use the saved model to predict on new text data" it was unclear to me which model is being referred to. So, I am assuming it meant to use the model given in wordprediction.py

I believe this would work better with more text data (of course more data is always a good thing). And I think I should have changed "Jack" and "Jill" to something more so related to the text

### Part 2

Here I implemented GridSearchCV. I commented out the previous creation and fitting of the model.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%205%20(ICP%2012)/screenshots/pt2_code.png)

Unchanged model : 

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%205%20(ICP%2012)/screenshots/pt2_model.png)

However, my script would not run. There are no errors, but after 15+ minutes, this is all that would output:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%205%20(ICP%2012)/screenshots/pt2_output.png)

I do believe I implemented the code correctly. 

### Part 3

With a different input file, a few different steps have to be made before running the model. Encoding had to be set to 'latin-1' and only the two columns, v1 and v2 are taken.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%205%20(ICP%2012)/screenshots/pt3_code.png)

When I thought all the appropriate changes were made, I kept receiving this error:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%205%20(ICP%2012)/screenshots/pt3_error.png)

I tried making changes to the loss function and encoding, but couldn't get the code to run. Then, I changed the last dense layer from size 3 to 2. This seems to be my solution, as the code ran.

Here is the edited model:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%205%20(ICP%2012)/screenshots/pt3_model.png)

output:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%205%20(ICP%2012)/screenshots/pt3_output.png)

The loss is very low and the accuracy is very high. 

# D. Video link 

https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Deep%20Learning%20Lesson%205%20(ICP%2012)/video_15.mkv

# E. Conclusion 
### I. What you have learned from the ICP 

The main thing I learned was implementation of a LSTM. With only 1 epoch, the model seemed to have produced good results.

Grid search is also an interesting concept. I would have really liked to see it's results.

## II. What challenge you have faced

The main challenge I faced was Grid search not working. I don't know what I could change to make it run.