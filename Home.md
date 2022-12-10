# IEEESBM ML Resources

Hey there! Here is a complete list of resources for someone looking forward to getting started with Machine Learning. 

Refer to the end of the list for interesting reads and real-life applications of ML.

### Python Basics
1] Resources:
* https://www.programiz.com/python-programming
* https://www.coursera.org/learn/python
* https://www.geeksforgeeks.org/python-basics/
* https://www.youtube.com/watch?v=eXBD2bB9-RA&list=PLQVvvaa0QuDeAams7fkdcwOGBpGdHpXln

2]  
##  **Task 1**

## Instructions:

**Try solving the questions on these platforms and upload them on your drive**
**Save each question as mentioned**
**Submit your solutions on the google form.**
**Please do not share this doc with others**


1] Write a program to print the 3rd element and the 2nd last element of a tuple. (Save as tuple.py)


2] Concatenate two Lists index-wise                                                        
List 1 = [ “Pro”, “t”, “b”, “pa”, “o”, “IEEE”, “fam”]
List 2 = [ “ud”, “o”, “e”, “rt”, “f”, “SBM”, “ily”]

Expected Output = [ “Proud “, “to”, “be”, “part”, “of”, “IEEESBM”, “family”]
(Save as list_index.py)


3] Given a nested list extend it with adding sub list ["h", "i", "j"] in a such a way that it will look like the following list
Given List:                                                                                                                                                    list1 = ["a", "b", ["c", ["d", "e", ["f", "g"], "k"], "l"], "m", "n"]                                          Sub List to be added = ["h", "i", "j"]
Expected output: ['a', 'b', ['c', ['d', 'e', ['f', 'g', 'h', 'i', 'j'], 'k'], 'l'], 'm', 'n']                           (Save as nestedlist.py)

4] Determines whether or not the following two sets have any elements in common. If yes display the common elements
set1 = {10, 20, 30, 40, 50}
set2 = {60, 70, 80, 90, 10}
Expected output: {10}                                                                                                          (Save as com_ele.py)
5] Given the participants' score sheet for your University Sports Day, you are required to find the runner-up score. You are given n  scores. Store them in a list and find the score of the runner-up.
Input Format : The first line contains n . The second line contains an array   of  integers each separated by a space.
Output Format: Print the runner-up score.
Sample Input 0
5
2 3 6 6 5
Sample Output 0
5                                                                                                                                       (Save as score.py)

6] Write a lambda function to print numbers from a given list that are divisible by 33 or 55.                                                                                                                             EXAMPLE:                                                                                                                      Input -> List = [ 20, 67, 385 ,165 , 52, 33, -19 , 0 , -220 , -66]                                     Output -> 385 165 33 0 -220 -66                                                                                      (Save as lambda_test.py)

7] Write a function that accepts a string and returns the number of uppercase characters in it. The string can contain alphanumeric characters only                   EXAMPLE:                                                                                                                  Input -> 01CoMputer07ScienCe                                                                             Output -> 4                                                                                                                                (Save as upper.py) 

8] Write a program which takes an input of age and name of a person and returns on output with the following conditions:
If 0 < age < 18 : print the name in all small 
If 18 < age < 30 : print the name where only first letter will be in caps
If age>30, then print the names all in capital letters

Example → i/p: 22 raj o/p: Raj
	        i/p: 10 ram o/p: ram
        i/p: 78 sam o/p: SAM
(Save as age.py)

9] Write a program that takes an input of a minimum of 5 numbers and o/p the third least number.

Example → i/p: 22, 10, 11, 32, 78
	        o/p: 22
(Save as minimum.py)


10] Write a Python program to count the number of strings where the string length is 4 or more and the first and last character are different from a given list of strings.
Input:['abca', 'xyzhgf', 'aba', '1225']
Expected Output: 2
(Save as string.py)


3] Python for Everybody Specialization by University of Michigan on Coursera

4] https://www.youtube.com/watch?v=eXBD2bB9-RA&list=PLQVvvaa0QuDeAams7fkdcwOGBpGdHpXln

5] https://youtu.be/GPVsHOlRBBI

### Numpy
1] Documentation - https://numpy.org/doc/

2] 
# Numpy

NumPy [Numerical Python] is a Python library used for working with arrays. It also has functions<br> for working in domain of linear algebra, fourier transform, and matrices.<br><br>
NumPy was created in 2005 by Travis Oliphant. 
<br>It is an open source project and you can use it freely.<br> 

### Installation

You can install numpy by using the command

     pip install numpy

Check more details <a href="https://pypi.org/project/numpy/">here</a>.

### Import NumPy

Once NumPy is installed, import it in your applications by adding the import keyword:

      import numpy

Now NumPy is imported and ready to use.

      import numpy
      arr = numpy.array([1, 2, 3, 4, 5])
      print(arr) // [1 2 3 4 5]

NumPy is usually imported under the np alias.

      import numpy as np

### Creating Arrays with Numpy

NumPy is used to work with arrays. The array object in NumPy is called ndarray.<br>
 We can create a NumPy ndarray object by using the array() function.

<b>INPUT</b>

      import numpy as np
      arr = np.array([1, 2, 3, 4, 5])
      print(arr)
      print(type(arr)) // type(): This built-in Python function tells us the type of the object passed to it.

<b>OUTPUT</b>

      [1 2 3 4 5]
      <class 'numpy.ndarray'>

### Array Indexing

It is the same as accessing an array element.  You can access an array element by referring to its index number.
<br>The indexes in NumPy arrays start with 0, meaning that the first element has index 0, and the second has index 1 etc.

      print(arr[1]) // prints the second element

### Array Slicing

Slicing in python means taking elements from one given index to another given index.
<br>
We pass slice instead of index like this: 

      [start:end].

We can also define the step, like this: 

      [start:end:step].

**Q. Return every other element from the entire array:**

       import numpy as np
       arr = np.array([1, 2, 3, 4, 5, 6, 7])
       print(arr[::2])

### Negative Slicing

Use the minus operator to refer to an index from the end:

**Q. Slice from the index 3 from the end to index 1 from the end:**

       import numpy as np
       arr = np.array([1, 2, 3, 4, 5, 6, 7])
       print(arr[-3:-1])

### Shape of Array

NumPy arrays have an attribute called shape that returns a tuple with each index having the number of corresponding elements.

**Q. Print the shape of a 2-D array:**

       import numpy as np
       arr = np.array([[1, 2, 3, 4], [5, 6, 7, 8]])
       print(arr.shape)

The example above returns (2, 4), which means that the array has 2 dimensions, and each dimension has 4 elements.

### Reshaping arrays

Reshaping means changing the shape of an array. The shape of an array is the number of elements in each dimension.
<br>By reshaping we can add or remove dimensions or change number of elements in each dimension.

**Q. Convert the following 1-D array with 12 elements into a 2-D array: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]**

      import numpy as np
      arr = np.array([1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12])
      newarr = arr.reshape(4, 3)
      print(newarr)

      <b>OUTPUT</b>
      [[ 1  2  3]
       [ 4  5  6]
       [ 7  8  9]
       [10 11 12]]

### Joining Arrays

Joining means putting contents of two or more arrays in a single array. In NumPy we join arrays by **axes**.
<br>We pass a sequence of arrays that we want to join to the **concatenate()** function, along with the axis. <br>
If axis is not explicitly passed, it is taken as 0.

      import numpy as np
      arr1 = np.array([1, 2, 3])
      arr2 = np.array([4, 5, 6])
      arr = np.concatenate((arr1, arr2))
      print(arr)  // [1,2,3,4,5,6]

### Generating Random Numbers

NumPy offers the random module to work with **random** numbers.

**Q. Generate a random integer from 0 to 100:**

      from numpy import random
      x = random.randint(100)   
      print(x)

The **randint()** method takes a **size** parameter where you can specify the shape of an array.

**Q. Generate a random float from 0 to 1:**

      from numpy import random
      x = random.rand() 
      print(x)

The random module's **rand()** method returns a random **float** between 0 and 1.

# Resources
* https://pypi.org/project/numpy/

* https://www.tutorialspoint.com/numpy/index.htm

* https://github.com/numpy/numpy



### Pandas
1] Documentation - https://pandas.pydata.org/pandas-docs/stable/

2] 
# Pandas

Pandas is a Python library used for working with data sets.
It has functions for analyzing, cleaning, exploring, and manipulating data.

The name "Pandas" has a reference to both "Panel Data", and "Python Data Analysis" and was created by Wes McKinney in 2008.

### Why Use Pandas?

* Pandas allows us to analyze big data and make conclusions based on statistical theories.
* Pandas can clean messy data sets, and make them readable and relevant.
* Relevant data is very important in data science.

### Installation 

If you have Python and PIP already installed on a system, then installation of Pandas is very easy.

Install it using this command:

       pip install pandas

### Import Pandas

Once Pandas is installed, import it in your applications by adding the import keyword:

       import pandas

Now Pandas is imported and ready to use.

       import pandas
       mydataset = {
          'cars': ["BMW", "Volvo", "Ford"],
          'passings': [3, 7, 2]
        }
       myvar = pandas.DataFrame(mydataset)
       print(myvar)

### Pandas as pd

Pandas is usually imported under the pd alias.

Create an alias with the as keyword while importing:

       import pandas as pd

Now the Pandas package can be referred to as pd instead of pandas.

       import pandas as pd
       mydataset = {
          'cars': ["BMW", "Volvo", "Ford"],
          'passings': [3, 7, 2]
        }
       myvar = pd.DataFrame(mydataset)
       print(myvar)

       <b>OUTPUT</b>
           cars  passings
       0    BMW         3
       1  Volvo         7
       2   Ford         2

### Pandas Series

A Pandas Series is like a column in a table. It is a one-dimensional array holding data of any type.

**Q. Create a simple Pandas Series from a list:**

       import pandas as pd
       a = [1, 7, 2]
       myvar = pd.Series(a)
       print(myvar)

       <b>OUTPUT</b>
       0    1
       1    7
       2    2
       dtype: int64

### Reading CSV Files

A simple way to store big data sets is to use CSV files (comma separated files). CSV files contains plain text and is a well know format that can be read by everyone including Pandas.

In our examples we will be using a CSV file called 'data.csv'.

<a href="https://www.w3schools.com/python/data.csv.txt">data.csv</a>

**Q. Load the CSV into a DataFrame:**

      import pandas as pd
      df = pd.read_csv('data.csv')
      print(df.to_string())  // use to_string() to print the entire DataFrame.

### Viewing the Data

One of the most used method for getting a quick overview of the DataFrame, is the** head()** method.

The **head()** method returns the headers and a specified number of rows, starting from the top.

**Q. Get a quick overview by printing the first 10 rows of the DataFrame:**

      import pandas as pd
      df = pd.read_csv('data.csv')
      print(df.head(10))

There is also a **tail()** method for viewing the last rows of the DataFrame.

The **tail()** method returns the headers and a specified number of rows, starting from the bottom.

**Q. Print the last 5 rows of the DataFrame:**

      print(df.tail()) 

The DataFrames object has a method called **info()**, that gives you more information about the data set.

      print(df.info()) 

### Cleaning the data

Data cleaning means fixing bad data in your data set.

Bad data could be:
* Empty cells
* Data in wrong format
* Wrong data
* Duplicates

**Q. Return a new Data Frame with no empty cells:**

     import pandas as pd
     df = pd.read_csv('data.csv')
     new_df = df.dropna()

# Resources
https://pypi.org/project/pandas/

https://pandas.pydata.org/docs/

https://www.tutorialspoint.com/python_pandas/index.htm

### Matplotlib
1] Documentation -  https://matplotlib.org/

2] 
# Matplotlib

Matplotlib is a low level graph plotting library in python that serves as a visualization utility.

Matplotlib was created by John D. Hunter.

Matplotlib is open source and we can use it freely.

Matplotlib is mostly written in python, a few segments are written in C, Objective-C and Javascript for Platform compatibility.

### Installation

If you have Python and PIP already installed on a system, then installation of Matplotlib is very easy.

Install it using this command:

      pip install matplotlib

### Import Matplotlib

Once Matplotlib is installed, import it in your applications by adding the import module statement:

     import matplotlib

Now Matplotlib is imported and ready to use.

### Pyplot

Most of the Matplotlib utilities lies under the **pyplot** submodule, and are usually imported under the **plt** alias:

     import matplotlib.pyplot as plt

Now the Pyplot package can be referred to as plt.

**Q. Draw a line in a diagram from position (0,0) to position (6,250):**

     import matplotlib.pyplot as plt
     import numpy as np
     xpoints = np.array([0, 6])
     ypoints = np.array([0, 250])
     plt.plot(xpoints, ypoints)
     plt.show()

### Plotting a graph

The **plot()** function is used to draw points (markers) in a diagram.

By default, the plot() function draws a line from point to point.

The function takes parameters for specifying points in the diagram.
* Parameter 1 is an array containing the points on the x-axis.
* Parameter 2 is an array containing the points on the y-axis.

**Q. Draw a line in a diagram from position (1, 3) to position (8, 10):**

     import matplotlib.pyplot as plt
     import numpy as np

     xpoints = np.array([1, 8])
     ypoints = np.array([3, 10])

     plt.plot(xpoints, ypoints)
     plt.show() // draws the graph

### Subplots

With the **subplots()** function you can draw multiple plots in one figure.

**Q. Draw 2 plots:**

     import matplotlib.pyplot as plt
     import numpy as np

     #plot 1:
     x = np.array([0, 1, 2, 3])
     y = np.array([3, 8, 1, 10])

     plt.subplot(1, 2, 1)
     plt.plot(x,y)

     #plot 2:
     x = np.array([0, 1, 2, 3])
     y = np.array([10, 20, 30, 40])

     plt.subplot(1, 2, 2)
     plt.plot(x,y)

     plt.show()

Try running these commands and see how it works.

# Resources
https://pypi.org/project/matplotlib/

https://www.tutorialspoint.com/matplotlib/index.htm

https://matplotlib.org/

3] https://www.youtube.com/watch?v=q7Bo_J8x_dw&list=PLQVvvaa0QuDfefDfXb9Yf0la1fPDKluPF

4] https://www.youtube.com/watch?v=u6Xd3kRHhJI&list=PLQVvvaa0QuDc2QjQOkZ4rtLYZVll_sZFZ

### Scikit-Learn
1] https://www.youtube.com/watch?v=URTZ2jKCgBc&list=PLQVvvaa0QuDd0flgGphKCej-9jp-QdzZ3

### Introduction to Machine Learning:
1] https://www.youtube.com/watch?v=jGwO_UgTS7I

2] https://developers.google.com/machine-learning/crash-course

3] https://www.coursera.org/learn/machine-learning

4] 
# Introduction to Machine Learning

Machine Learning algorithms enable the computers to learn from data, and even improve themselves, without being explicitly programmed.

Let’s try to understand Machine Learning in layman terms. Consider you are trying to toss a paper to a dustbin.

After first attempt, you realize that you have put too much force in it. After second attempt, you realize you are closer to target but you need to increase your throw angle. What is happening here is basically after every throw we are learning something and improving the end result. We are programmed to learn from our experience.

Read more about Machine Learning <a href="https://towardsdatascience.com/introduction-to-machine-learning-for-beginners-eed6024fdb08">here</a>

### Classification of Machine Learning

Machine learning implementations are classified into three major categories, depending on the nature of the learning “signal” or “response” available to a learning system which are as follows:-

**1] Supervised learning** : When an algorithm learns from example data and associated target responses that can consist of numeric values or string labels, such as classes or tags, in order to later predict the correct response when posed with new examples comes under the category of Supervised learning. This approach is indeed similar to human learning under the supervision of a teacher. The teacher provides good examples for the student to memorize, and the student then derives general rules from these specific examples.

**2] Unsupervised learning** :Whereas when an algorithm learns from plain examples without any associated response, leaving to the algorithm to determine the data patterns on its own. This type of algorithm tends to restructure the data into something else, such as new features that may represent a class or a new series of un-correlated values. They are quite useful in providing humans with insights into the meaning of data and new useful inputs to supervised machine learning algorithms.
As a kind of learning, it resembles the methods humans use to figure out that certain objects or events are from the same class, such as by observing the degree of similarity between objects. Some recommendation systems that you find on the web in the form of marketing automation are based on this type of learning.

**3] Reinforcement learning** : When you present the algorithm with examples that lack labels, as in unsupervised learning. However, you can accompany an example with positive or negative feedback according to the solution the algorithm proposes comes under the category of Reinforcement learning, which is connected to applications for which the algorithm must make decisions (so the product is prescriptive, not just descriptive, as in unsupervised learning), and the decisions bear consequences. 

In the human world, it is just like learning by trial and error.
Errors help you learn because they have a penalty added (cost, loss of time, regret, pain, and so on), teaching you that a certain course of action is less likely to succeed than others.

 An interesting example of reinforcement learning occurs when computers learn to play video games by themselves.
In this case, an application presents the algorithm with examples of specific situations, such as having the gamer stuck in a maze while avoiding an enemy. The application lets the algorithm know the outcome of actions it takes, and learning occurs while trying to avoid what it discovers to be dangerous and to pursue survival.

**4] Semi-supervised learning** : where an incomplete training signal is given: a training set with some (often many) of the target outputs missing. There is a special case of this principle known as Transduction where the entire set of problem instances is known at learning time, except that part of the targets are missing.

### Categorizing on the basis of required Output

Another categorization of machine learning tasks arises when one considers the desired output of a machine-learned system:

**1] Classification **: When inputs are divided into two or more classes, and the learner must produce a model that assigns unseen inputs to one or more (multi-label classification) of these classes. This is typically tackled in a supervised way. <br>Spam filtering is an example of classification, where the inputs are email (or other) messages and the classes are “spam” and “not spam”.

**2] Regression** : Which is also a supervised problem, A case when the outputs are continuous rather than discrete.

**3] Clustering** : When a set of inputs is to be divided into groups. Unlike in classification, the groups are not known beforehand, making this typically an unsupervised task.

# Resources

https://www.coursera.org/learn/machine-learning?trk_location=query-summary-list-link

https://github.com/amueller/introduction_to_ml_with_python/blob/master/01-introduction.ipynb

https://www.edureka.co/blog/introduction-to-machine-learning/

5] 
# Linear Regression

Linear regression is a statistical approach for modelling relationship between a dependent variable with a given set of independent variables.

### Simple Linear Regression

Simple linear regression is an approach for predicting a dependent variable using a single independent variable. It is assumed that the two variables are linearly related. Hence, we try to find a linear function that predicts the response value(y) as accurately as possible as a function of the feature or independent variable(x).

Let us consider a dataset where we have a value of response y for every feature x:

     x=[0,1,2,3,4,5,6,7,8,9]
     y=[1,3,2,5,7,8,,8,9,10,12]

A scatter plot of above dataset looks like:-

![](https://github.com/pskalbhav1/ML-IEEESBM/blob/main/python-linear-regression.png)

Now, the task is to find a **line which fits best** in above scatter plot so that we can predict the response for any new feature values. (i.e a value of x not present in dataset)

This line is called **regression line**.

The equation of regression line is represented as:

![](https://github.com/pskalbhav1/ML-IEEESBM/blob/main/lregression.svg)

Here,

* h(x_i) represents the predicted response value for ith observation.
* b_0 and b_1 are regression coefficients and represent y-intercept and slope of regression line respectively.

To create our model, we must “learn” or estimate the values of regression coefficients b_0 and b_1. And once we’ve estimated these coefficients, we can use the model to predict responses!

In this article, we are going to use the **Least Squares technique**.

![](https://github.com/pskalbhav1/ML-IEEESBM/blob/main/least%20squares.svg)

Here, e_i is residual error in ith observation.

So, our aim is to minimize the total residual error.

We define the squared error or cost function, J as:

![](https://github.com/pskalbhav1/ML-IEEESBM/blob/main/cost%20function.svg)

and our task is to find the value of b_0 and b_1 for which J(b_0,b_1) is minimum!
### CODE

     import numpy as np 
     import matplotlib.pyplot as plt 

     def estimate_coef(x, y): 
         # number of observations/points 
         n = np.size(x) 

         # mean of x and y vector 
         m_x, m_y = np.mean(x), np.mean(y) 

         # calculating cross-deviation and deviation about x 
         SS_xy = np.sum(y*x) - n*m_y*m_x 
         SS_xx = np.sum(x*x) - n*m_x*m_x 

         # calculating regression coefficients 
         b_1 = SS_xy / SS_xx 
         b_0 = m_y - b_1*m_x 

         return(b_0, b_1) 

    def plot_regression_line(x, y, b): 
        # plotting the actual points as scatter plot 
        plt.scatter(x, y, color = "m", 
               marker = "o", s = 30) 

        # predicted response vector 
        y_pred = b[0] + b[1]*x 

        # plotting the regression line 
        plt.plot(x, y_pred, color = "g") 

        # putting labels 
        plt.xlabel('x') 
        plt.ylabel('y') 

        # function to show plot 
        plt.show() 

    def main(): 
         # observations 
         x = np.array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9]) 
         y = np.array([1, 3, 2, 5, 7, 8, 8, 9, 10, 12]) 

         # estimating coefficients 
         b = estimate_coef(x, y) 
         print("Estimated coefficients:\nb_0 = {}  \ 
          \nb_1 = {}".format(b[0], b[1])) 

        # plotting regression line 
        plot_regression_line(x, y, b) 

    if __name__ == "__main__": 
        main() 
### PLOT

![](https://media.geeksforgeeks.org/wp-content/uploads/python-linear-regression-2.png)

### Multiple linear regression

Multiple linear regression attempts to model the relationship between two or more features and a response by fitting a linear equation to observed data.

Clearly, it is nothing but an extension of Simple linear regression.

Read more about it <a href="https://www.w3schools.com/python/python_ml_multiple_regression.asp">here</a>

# Resources

https://realpython.com/linear-regression-in-python/

https://www.w3schools.com/python/python_ml_multiple_regression.asp

https://www.w3schools.com/python/python_ml_linear_regression.asp

https://ml-cheatsheet.readthedocs.io/en/latest/linear_regression.html

6] https://towardsdatascience.com/beginner-friendly-resources-for-machine-learning-fd198f844dc3

7] https://openbook.pratyakshgupta.tech/ml-and-dl/types-of-machine-learning

8] https://www.udemy.com/course/python-for-data-science-and-machine-learning-bootcamp/

9] https://analyticsindiamag.com/arxiv-makes-all-its-research-papers-available-on-kaggle-to-boost-machine-learning-developments/

10] https://www.youtube.com/watch?v=OGxgnH8y2NM&list=PLQVvvaa0QuDfKTOs3Keq_kaG2P55YRn5v

11] https://microsoft.github.io/ML-For-Beginners/#/

### OpenCV
1] 
## ML Task 0 - Getting started 

Hey guys, as mentioned in the meeting yesterday, we will be starting with OpenCV Library.   

OpenCV is a huge open-source library for computer vision, machine learning, and image processing which is aimed at real time computer vision. By using it, one can process images and videos to identify objects, faces, or even handwriting of humans.

Now that said, Let's get started with installation. What I'll be focussing on is 'OpenCV with Python' i.e., we use OpenCV library in python, which makes life easy.
So of course, if you do not have python installed, go ahead and do that. There's loads of tutorials online, check them out. 

After that, look up what 'pip install' is and install OpenCV aswell.
https://youtu.be/Z78zbnLlPUA
This video should help if you're on windows. If you're using mac or linux, there's similar tutorials online.

Do the following for now:
1. Install Python (be sure NOT to install python 2.X)
2. Look up basic python syntax and play around with basic programs.
3. Install OpenCV.
4. Try out the programs in the mentioned video.

Do go through the documentation aswell. https://docs.opencv.org/2.4/modules/imgproc/doc/imgproc.html

2] 
## ML Task 1

Hope y'all have installed Python and OpenCV and gotten a little comfortable with Python.

Moving on to using OpenCV for using the 'computer vision' part.

We will be following the playlist 
https://www.youtube.com/playlist?list=PLQVvvaa0QuDdttJXlLtAJxJetJcqmqlQq
videos 2, 3, 4 for now.

### Project:
For the mentioned videos, I want you guys to do the following:
1. Get an image with you and your role model (or two celebrities). Swap their faces.
2. After swapping, create a box around their faces.
3. Below the box, write their names.

PS: one thing that helped me a lot was comments. Comment the details of functions wherever you first use it. You can get back anytime and understand what it's parameters are.

### Submission Details:
Create a branch on this repo and upload your solutions on your branch. Each task should be stored under separate folder named as "OpenCV- Task #".

3] 
# ML Task 2

✨✨✨✨

ML Task-2
Continuing with the playlist, watch and understand the 5th video.

Project:
For this task, you have to submit a saved videocapture of 1 min with a watermark in bottom right corner of the same.
You may use any logo of your choice. Video must be a live capture using the cv2.VideoCapture() function.
Review video 2 for sourcing and saving videos.

Submission:
The submission for this and the upcoming tasks is going to be same as the first task. Upload your code as well as the captured video on GitHub.

4]
# Task 3

### Instructions:<br>
<b>1.Try solving the questions and push them to your branch on this repo.<br></b>
<b>2.Save each question with their serial number (1.py, 2.py etc )<br></b>

1. Once you have gone through all the resources given, try implementing a simple linear regression model for the given dataset. <br>
**Dataset** : Click <a href="https://github.com/pskalbhav1/ML-IEEESBM/blob/main/salary_data.csv">here</a>

2. Implement a linear regression model for the given dataset.<br>
**Dataset** : Click <a href="https://github.com/pskalbhav1/ML-IEEESBM/blob/main/housing.csv">here</a>

5] 
# Task 4 (halfway done!)
### Edge and Feature Detection
(**Videos 10 and 14 respectively**)

Implement the laplacian, sobel and canny edge detectors and save the output for all. Vary the parameters and understand what happens to the image.
Rooms tend to have a lot of edges, so that should be in the saved output that you upload.

For feature detection, implement HoughLinesP, goodFeaturesToTrack, cornerHarris functions on the same image as for edge detectors and save the outputs.
Try HoughCircles and HoughLines aswell
https://docs.opencv.org/2.4/modules/imgproc/doc/feature_detection.html


6] 
# Task 5
### Foreground extraction and background reduction
(**Videos 12 and 15**)

**GrabCut Foreground Extraction** is a 'segmentation' based algorithm (Google!) and is quite heavy on processing. Using large images for this function is kind of impossible and will definitely crash your IDE. Use a small image (640x640 max I'd say).
If you have a strong PC, the task is live foreground extraction. Reduce the image capture size to increase the plots per second.
Otherwise, task is to obtain foreground from a photo with atleast two people standing apart. Two outputs should be obtained; one with 2 different areas selected for either person, and the other for a larger area selected containing both persons.

**MOG Background Reduction**<br>
Using live capture, obtain an output where video is saved only when there is motion detected. Motion enabled CCTV if you may.
Save about 10 seconds of feed with about 5 seconds of motion saved in output file.

7] 
# Task 6
### Feature and Template Matching
(**Videos 11 and 14**)

These are pretty straight forward functions but often really helpful.
For feature matching, download an image of a supermarket cereal aisle, and match instance of any one brand of your choice.
Try multiple features if you like.
Save the same input image with a border on the match.

For template matching, the task is to implement what sentdex mentions at the end of the video; provide multiple templates to match all or almost all instances .
Using a relatively high threshold value is compulsory for this task.

8]
# Task 7 (Almost done now)
### HaarCascades
DEFINITELY the most used and the most interesting part of OpenCV!!!
(**Video 16**)

Use 2 haarcascades of your choice and save output of live feed with matches in 2 colors.

The choice of haarcascades should be such that match of one should be only possible in the match area of the other (eyes in face/wheels in car/etc)
Subsequently, calculate the percentage of area that the inner match is of the total (ex. (area of eye/area of face)*100)

Skipping the making of your own haarcascade unless you want to try that. 
Quite frankly, I have never made one myself.

9] https://docs.opencv.org/master/d9/df8/tutorial_root.html

10] 
# Projects

### Mini Project (Optional)
Self Explanatory; create something from scratch or build upon something you've seen online.<br>
You can use anything in your arsenal. Go ahead and learn something new if you want, I don't mind.

Things you may explore to use along with OpenCV (feel free to use anything, even if it's not mentioned)<br>
- Interface an Arduino (Look up pyserial and pyautogui for a start)<br>
- Use a neural network model (many open source models for image classification are available online)(look up "inceptionv3" and "mobilenet" to start with)<br>
- Character Recognition (Research on how to install and use Tesseract OCR, which is a easy to use wrapper. Should be pretty straight forward.)<br>
- Make your own haardcascade and use it as a part of some function<br>
- Pattern Recognition (kNN algorithm, etc can be implemented to recognise patterns for classification. Much faster than a neural network)<br>

A few points to note:<br>
1. The aim here is to create something that can be used in real life. It may be a part of a bigger project as well.<br>
2. You may look for a project online and try to recreate it.<br>
3. Feel free to collaborate with each other. Let me know if you are doing so. Put it on the group.<br>
4. If you need help, I can provide you some resources to guide you.<br>

I would urge you to test out your skills with a mini project. Using each function separately and using them together is worlds apart.

11] https://analyticsindiamag.com/10-popular-computer-vision-projects-for-beginners/

12] https://www.kaggle.com/c/car-classificationproject-vision

13] https://www.quora.com/What-was-the-most-amazing-thing-you-have-done-with-Python/answer/Neeramitra-Reddy?ch=3&share=14458bef&srid=hMs04

14] https://nhancv.medium.com/opencv-python-solve-sudoku-from-image-8b4198a01285

15] https://medium.com/ieee-manipal/image-recognition-2c8468a3a91

16] https://www.pyimagesearch.com/2017/07/17/credit-card-ocr-with-opencv-and-python/

17] https://www.pyimagesearch.com/author/adrian/

### Neural Networks and Deep Learning
1] https://www.coursera.org/specializations/deep-learning

2] https://www.coursera.org/learn/introduction-tensorflow

3] http://www.wildml.com/deep-learning-glossary/

4] https://squadrick.dev/

5] https://opletts.github.io/blog/index.html

6] https://trello.com/b/v6Du2noN/ic-ml-resource-board

7] https://www.youtube.com/watch?v=wQ8BIBpya2k&list=PLQVvvaa0QuDfhTox0AjmQ6tvTgMBZBEXN

8] https://www.youtube.com/watch?v=Wo5dMEP_BbI&list=PLQVvvaa0QuDcjD5BAw2DxE6OF2tius3V3

9] https://www.youtube.com/watch?v=a7Og0ImTg9Q&list=PLQVvvaa0QuDdfN3lrO0NDYxa1JwCYes-E

10] Tensorflow - https://www.youtube.com/watch?v=COlbP62-B-U&list=PLQVvvaa0QuDcNK5GeCQnxYnSSaar2tpku

### Deploying Machine Learning Models - Flask
1] https://www.analyticsvidhya.com/blog/2020/04/how-to-deploy-machine-learning-model-flask/

2] https://hackersandslackers.com/flask-jinja-templates/

### Deploying Machine Learning Models - Django
1] https://hackernoon.com/my-top-5-django-resources-8yk2gwe

2] https://djangogirls.org/resources/

3] https://www.fullstackpython.com/django.html

4] https://www.youtube.com/watch?v=yD0_1DPmfKM&list=PLQVvvaa0QuDe9nqlirjacLkBYdgc2inh3

### Natural Language Processing
1] https://towardsdatascience.com/build-your-personal-voice-assistant-cec7785508da

2] https://www.youtube.com/watch?v=FLZvOKSCkxY&list=PLQVvvaa0QuDf2JswnfiGkliBInZnIC4HL

3] https://www.coursera.org/learn/language-processing

4] http://demo.clab.cs.cmu.edu/NLP/

5] https://github.com/oxford-cs-deepnlp-2017/lectures/blob/master/README.md

6] https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-864-advanced-natural-language-processing-fall-2005/index.htm

7] https://www.udemy.com/course/natural-language-processing-nlp-for-beginners-using-nltk-in-python/

### Pytorch
1] https://pytorch.org/tutorials/

### Dialogflow Chatbot
1] https://marutitech.com/build-a-chatbot-using-dialogflow/

2] https://chatbotsjournal.com/create-chatbots-using-dialogflow-advanced-tutorial-536e6995617f

3] https://chatbotslife.com/dialogflow-restaurant-bot-tutorial-1-45ce1d3c0ab5

4] https://cobusgreyling.medium.com/how-to-create-a-chatbot-with-google-dialogflow-60616c2b802f

5] https://developers.google.com/learn/pathways/chatbots-dialogflow

### RASA Chatbot
1] https://medium.com/voice-tech-podcast/how-to-create-chatbot-using-rasa-82954e141ae7

2] https://www.machinelearningplus.com/nlp/chatbot-with-rasa-and-spacy/

3] https://towardsdatascience.com/create-chatbot-using-rasa-part-1-67f68e89ddad

4] https://www.solutelabs.com/blog/chatbots-and-how-we-built-one-using-rasa

5] https://in.springboard.com/blog/chatbot-using-rasa/

### Additional Resources [Interesting ML Reads]
1] https://analyticsindiamag.com/big-tech-their-favourite-deep-learning-techniques/

2] https://towardsdatascience.com/interesting-ai-ml-articles-you-should-read-this-week-sep-19-92ee6b14c12c

3] https://blog.google/technology/ai/lamda/

4] https://blog.google/products/earth/ai-finds-where-the-wild-things-are/

### Submission Details:
Create a branch on this repo and upload your solutions on your branch. Each task should be stored under separate folder named as "OpenCV- Task #".
Guys, do send your GitHub usernames as soon as possible. Those who've yet to accept the invite, find it on your email account and do it.













