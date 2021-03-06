
# A. Description about the ICP

This ICP utilizes loops, lits tuples, and functions with python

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

Here, I commented out the lines that defined the previous model, and replaced them with an SVC classifier. This increased the accuracy to 83.47%

Next, I changed line 13 to "tfidf_Vect = TfidfVectorizer(ngram_range=(1,2)). This only slightly increased the accuracy to 83.86%

Lastly, I changed the tfidf vectorizer parameter to "stop_words='english'. This barely changed the accuracy to 83.497%.

### Part 2


# D. Video link 


# E. Conclusion 
### I. What you have learned from the ICP 


## II. What challenge you have faced

Some of the tasks in this lesson ran very slow on my laptop. I'm unsure if this slow processing time is to be expected, or if my machine is not powerful enough. Perhaps a bit of both. 

