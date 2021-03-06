
# A. Description about the ICP

The bulk of this lesson covers text processing. This is done using several functions from the NLTK module.

# B. Objective 

### Part 1

change the classifier to..

a) SVM and see how the accuracy changes

b) set the tfidf vectorizer parameter to use bigram and see how the accuracy changes

c) set tfidf vectorizer argument to use stop_words = 'english' and see how accuracy changes 

### Part 2

Extract the follwing web URL text using BeautifulSoup and save the results in a file "input.txt" 

Apply the flowing:
Tokenization
POS
Stemming
Lemmatization
Trigram
Named Entity Recognition


# C. Design/ implementation

### Part 1

Before changing to SVM, the original source code produced an accuracy of 77.39%.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%207/Screenshots/part%20A1.png)

Here, I commented out the lines that defined the previous model, and replaced them with an SVC classifier. This increased the accuracy to 83.47%

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%207/Screenshots/part%20A2.png)

Next, I changed line 13 to "tfidf_Vect = TfidfVectorizer(ngram_range=(1,2)). This only slightly increased the accuracy to 83.86%

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%207/Screenshots/part%20A3.png)

Lastly, I changed the tfidf vectorizer parameter to "stop_words='english'. This barely changed the accuracy to 83.497%.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%207/Screenshots/part%20A4.png)

### Part 2
First I extracted text from a URL and saved it as a text file using the BeautifulSoup module. 

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%207/Screenshots/part%20B1.png)

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%207/Screenshots/part%20B2.png)

Tokenization

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%207/Screenshots/part%20B3.png)

POS

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%207/Screenshots/part%20B4.png)

Stemming

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%207/Screenshots/part%20B5.png)

However, I decided to use .isalpha() to only process actual words, which cleaned up the output quite a bit

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%207/Screenshots/part%20B6.png)

Lemmatization

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%207/Screenshots/part%20B7.png)

Trigram

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%207/Screenshots/part%20B8.png)

Named Entity Recognition

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%207/Screenshots/part%20B9.png)
# D. Video link 

https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%207/Lesson%207%20Video.mkv

# E. Conclusion 
### I. What you have learned from the ICP 

The NLTK module is something I've never seen before, so learning my way around that was very interesting and useful.

## II. What challenge you have faced

Some of the tasks in part 1 ran very slow on my laptop. I'm unsure if this slow processing time is to be expected, or if my machine is not powerful enough. Perhaps a bit of both. 

In part 2, I was running into this error:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%207/Screenshots/part%20B_Error.png)

I solved it by implemented a try/except function
