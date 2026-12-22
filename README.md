# Student_pass_preditor
## Summary
This project uses AI to predict whether a student will pass or fail based on study hours and sleep hours. I used k-Nearest Neighbours (k-NN) to compare a new student with old students and predict the result from the closest students. The accuracy on test data was about 85%.

Problem
Many students do not know if their preparation is enough to pass the exam.

Solution
I used k-Nearest Neighbours (k-NN). A new student is compared with old students. The result is predicted from the 3 closest students.

How it works
1. Data is divided into training and test sets
2. Nearest neighbours are found using Euclidean distance
3. Pass / Fail is decided by majority vote
4. Accuracy is checked

How to run
python main.py
