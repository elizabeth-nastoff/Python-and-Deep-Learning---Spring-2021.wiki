# A. Description about the ICP

This lesson covers basic python concepts. The goal is to assure we have foundation knowledge of working with python.

# B. Objective 

### Part 1

State differences between Python 2 and Python 3 version.

### Part 2

Write a python program for the following:

–Input the string “Python” as a list of characters from console, delete at least 2 characters, reverse the resultant string and print it.

Sample input:

python

Sample output:

ntyp

Take two numbers from user and perform arithmetic operations on them.

### Part 3

Write a program that accepts a sentence and replace each occurrence of ‘python’ with ‘pythons’ without using regex

Sample input:

I love playing with python

Sample output:

I love playing with pythons

# C. Design/ implementation

### Part 1

Python 2 vs Python 3:

There are no new versions of Python 2 being released. On April 20, 2020, Python 2.17.18 was the last release. Python 3 is of course, being actively updated.

There are basic syntax differences between the two. For example, Python 2 uses "print"hello"" while Python 3 is "print("hello"). Python 3 syntax is usually perceived to be simpler and easier.

Python 3 has better Unicode support.

The libraries compatible between the two are going to differ. Python 3 includes more modern support for common machine learning and data science tools. Therefore it is the obvious choice for this course.

### Part 2

All Code:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%201/Screen%20Shots/pt2_A_code.png)

The input string has to be a minimum of 5 characters due to how removal was implemented. First the input string is converted to a list of individual characters. The line "strList[:0] = string" was an easy way to do this. 

Since there was no specific instructions on which characters to remove, I removed the 1st and 5th character with the pop function. Since it does this by index, .pop(3) would remove the 4th character but is now the 5th since index 0 was already removed.

I used the built in function .reverse() to reserve the characters in a single line. 

Lastly, I iterated through the list with a for loop to change the values back into a string.

Here is the output, printing out every step:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%201/Screen%20Shots/pt2_A_output.png)

The next task was to take two numbers as input then preform mathematical operations on them.

Code:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%201/Screen%20Shots/pt2_B_code.png)

the input function takes values as floats, so they can be decimal numbers. 

four operations happen: addition, subtraction, multiplication, and division. I only did them going one way. So there is X/Y but not an Y/X. The operations were simple so they are preformed in the print statement.

output: 

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%201/Screen%20Shots/pt2_B_output.png)

Here it's shown that you can use negative numbers and decimals:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%201/Screen%20Shots/pt2_B_output2.png)

rounding results is not implemented but was not instructed. 

### Part 3

Code:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%201/Screen%20Shots/pt3_code.png)

A sentence is taken as input. The line senList.split(" ") separates the words and places them into values of a list. The list is then iterated through with a while loop. Each word is assigned to a new list but if it is "python" it is replaced by "pythons". This is case sensitive so if any letter in "python" is capital, it will not be switched to "pythons". Lastly the list is converted back to a string and outputted. 

Output:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%201/Screen%20Shots/pt3_output.png)

# D. Video link 

https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%201/Lesson1%20video.mkv

# E. Conclusion 
### I. What you have learned from the ICP 

This ICP was a fun review of some simple python tasks. Nothing was particularly new.

## II. What challenge you have faced

After working in other languages, it's easy to forget simple syntax rules and useful functions. So some of course some things I had to still look up and I couldn't 100% write this code from memory.