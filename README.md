These three files are my homeworks to the course Introduction to Artificial Intelligence, a course that I have studied during my ERASMUS mobility at the University 
of Skovde.
Assigment 1+Assigment 2:
  
From https://Links to an external site.scikit-learn.org/stable/datasets/toy_dataset.htmlLinks to an external site. we will use the WINE dataset. You should be able to load it directly in the jupyter notebook since you already have installed the scikit library.

 These two assignments belong together and you can hand in a single file. Just make sure to clearly say which part of your submission is w.r.t. assignment 1 or 2 respectively.

Assignment 1 is an exploratory data analysis of the dataset and provides useful information how to treat the data and how you might want to design the decision tree which you are to build in assignment 2.

In Assignment 2 you will go through a series of steps to find a decision tree classifier that achieves a good performance on the dataset. In order to find a good classifier, you need to develop, explore and compare several different classifiers.

The Jupyter notebook functions as the demonstration of your code as well as your report. Here you will describe what steps you are taking, and why, write the respective code and present its results, and write your thoughts, evaluations and conclusion about the results.

You need to hand in your notebook as an HTML. To create a pdf, you go to File/Save and expert notebook as … and choose HTML. Check the created HTML before you upload it on CANVAS.

 

Part 1 (Assignment 1): Exploratory Data Analysis (EDA)

Investigate the WINE dataset using the steps below and answer the questions below. You may use additional steps and functions for further investigation as well. Use the comment option only for very small comments in the code and the markdown option to describe your reasoning, thoughts, motivations and descriptions of what you are doing and why. Remember to motivate all the steps you take and to report and discuss your findings.

Load the wine dataset.
Investigate the wine dataset
What information does the dataset contain?
Is this dataset suitable for supervised leaning?
How can you see this from the dataset information?
What are the data features?
What are the targets?
How many classes is the data divided into and what are their names?
How many samples does the dataset contain?
Is the dataset ordered and why do you need this information?
Is the dataset well balanced?
How might the balance (or unbalance) in the dataset influence the machine leaning?
Create a data frame of the data and show the first five rows
The feature od280/od315_of_diluted_wines will, due to its syntax, will causes error messages
later on, therefore you need to rename it. (A reasonable name is ratio_of_diluted_wines.)
Create a scatter matrix of the features in the dataset. Make sure that the resulting picture fits
on the page and is readable by adjusting the size of the figure and the size of the dots in the
From the scatter matrix, identify three different subpictures that each show two features that
appear to be able to clearly separate the different classes. Print each of these in a separate plot. Assign a specific color to each class and describe which color is used for each class?
 

Part 2 (Assignment 2): Decision Tree Classifier

The aim is to find a good decision tree classifier that is a good general model for the wine dataset. In order to find the best suitable tree, you will need to build several decision trees and compare their outcomes, as well as reason about several design decisions.

Start by building a decision tree for the dataset as it is
Use cross validation and describe the performance, in terms of lowest, highest and average performance.
Print the tree and analyze it. Describe your analysis, what is good/bad about the tree? What do you see that could be improved? Does your tree have an accuracy that lies within the accuracy results from the cross validation above?
Improve the tree by adjusting its depth to a limit that you see fit.
Try to find a similarly good model as the one from 4. by using (separately or in combination) Motivate your choices with good reasoning.
Number of samples in leaves
Number of samples for a split
Note: Always use cross validation to show the accuracy for the tree design.

How good is the performance of your best tree design (in average using cross validation)?
Through different ways of manipulating the dataset, try to find a decision tree layout that has an even better performance. Use the following for different models that you try
Standardizing the data
and describe in general terms what standardization does
print a scatter matrix of the standardized data
Normalizing the data
and describe in general terms what normalization does
print a scatter matrix of the normalized data
Oversampling the data
and describe in general terms what oversampling does
Undersampling the data
and describe in general terms what undersampling does
With the help of the methods that we have learned (choose the ones that in combination provide the best results) try to find a decision tree design, that achieves a good general accuracy (average in cross validation should be around 0.93).
Note: The tree should be general (not overfitted = not too deep, not too few samples in the leaves)
Describe which methods you use and why?
Describe how and why you combine these methods?
Show that your final tree gets an average accuracy of approximately 0.93 in cross validation
Build one single tree that is a good example of this (one tree, designed in the same way as the trees in 9. for cross validation) that has an accuracy of approximately 0.93.
Print the tree.
Provide its accuracy
Analyze its performance further using the crosstab
Assignment 3:
On httpsLinks to an external site.Links to an external site.://Links to an external site.Links to an external site.scikit-learn.org/stable/datasets/toy_dataset.htmlLinks to an external site.Links to an external site. you find the Wine dataset which we will use for this assignment.

Please observe that the Wine dataset has labels/targets that have been assigned to the data by human experts and assigns the wine a class according to the winery it comes from. In this assignment we try instead to cluster the wine with regard to their chemical features
We therefore need to ignore the current labels and only work on the feature data. In the end we can compare the clustering of wine based on chemical features with the clustering by winery and see if the wines from the three different wineries can be easily distinguished by their chemical composition or not.

You will do the assignment in Jupyter notebook which functions as the demonstration of your code as well as your report where you describe, what you are doing and why, step by step along with the code and your thoughts and analysis of the outcome and results.

Create an html file from your Jupyter notebook: Make sure that your comments and markdowns are all readable and the text is well structured. You can use line breaks (<br>) in the markdown and \ for code.


K-means clustering

Load the wine dataset
Create the dataset that we can use for unsupervised learning, that means without the target data.
Create a data frame for that data (the dataset without the labels (targets)).
Visualize the dataset and investigate: How many clusters would you suspect be suitable for this dataset just by looking at the visualization?
Use the describe function and investigate: What features in the dataset might be of more or less importance for the clustering? Explain why?
Use the Elbow method to identify a suitable number of clusters
What number of clusters would you suggest based on the Elbow method?
Motivate that answer
Normalize the dataset
Explain what normalization does
In general
How would you expect this to influence the k-means clustering algorithm?
Visualize the normalized data and investigate: How many clusters would you suspect be suitable for this normalized dataset just by looking at the visualization?
Use the describe function and investigate: What features in the dataset might be of more or less importance for the clustering? Explain why?
Use the Elbow method to identify a suitable number of clusters
What number of clusters would you suggest based on the Elbow method?
Motivate that answer
Present the number of clusters that you would settle for (taking both, your investigation for the original and the normalized dataset into account) and motivate your answer.
Build two more cluster models: model_3 and modle_3N, with 3 clusters each and based on the original and the normalized dataset respectively.
Compare the clustering of wine by their chemical features with the original classification by winery (the original target values in the dataset).
You can use the crosstab for this analysis. (Be aware of e.g. randomness in the algorithms and how this will affect what you see in the crosstab.) Describe your findings carefully.
Assignment 4:
On httpsLinks to an external site.Links to an external site.://Links to an external site.Links to an external site.scikit-learn.org/stable/datasets/toy_dataset.htmlLinks to an external site.Links to an external site. you find the wine dataset which we will use for this assignment.

The Jupyter notebook functions as the demonstration of your code as well as your report. Where you can write the respective code and the conclusions or insights that you draw form the results, directly. Remember that it is very important the you motivate your steps, and results.

Create an html file from your Jupyter notebook: Make sure that your comments and markdowns are all readable and the text is well structured.

Development of an MLP classifier

Use Cross-Validation whenever it is useful!

Base line model
sometimes it is difficult to know how a base line model should look like, one solution would be to take the standard setup of the MLP as given by the programming library that you are using, another solution would be to use the rules of thumb to determine a model setup that seems reasonable for the task at hand.
Build an MLP classifier using the standard setup from SK-learn and evaluate its performance with regard to the performance measures that we have used during the lectures.
Build an MLP classifier in accordance with the rules of thumb and your knowledge about the dataset (complexity, balance, etc.)
Motivate how you used the rules of thumb and your EDA knowledge to establish your MLP setup
Build the model and evaluate it through the set of performance measures
Choose the best base line model out of the two above. Motivate why you deem this model setup to be better.
Try to find a model that outperforms the chosen base line model
You can use all the data preparation techniques that you have learned during the course. Motivate what steps you choose and why and the possible positive and negative consequences of those steps.
Grid search
Use Grid search to find a model layout. In order to use grid search you first need to specify the model parameters that you would like to investigate and specify the range of their values.
Which model parameters would you like to include in your grid search (choose at least 3, you may use more) motivate your choices?
Identify the value range for each of the selected model parameter and motivate why these ranges are appropriate.
Find the best combination of parameters using grid search
Evaluate the best set up of your MLP using cross validation and the performance measures that we discussed during the lectures.
Compare the performance of your model with the base line model.
Describe what the crosstab shows (generally and in this particular case)
Analyze its performance further using the classification report.
Describe how the numbers (for precision, recall and f1 and general accuracy) in the classification report can be explained by using the cross tab.
