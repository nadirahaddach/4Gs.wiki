# Week 4:
## TPT CB Quiz Results
### 3.11 Binary Search
![](https://i.postimg.cc/MZLScPzb/Screen-Shot-2022-01-07-at-11-33-05-AM.png)
### 3.12 Calling Procedures
![](https://i.postimg.cc/nhGVQ4RF/Screen-Shot-2022-01-07-at-11-33-19-AM.png)
### 3.13 Developing Procedures
![](https://i.postimg.cc/Bn44s8qd/Screen-Shot-2022-01-07-at-11-33-29-AM.png)
## TPT CB Quiz Notes
### 3.12 Calling Procedures
* Let the value of the variable xVal be 6 and the value of the variable yVal be 5. Which of the following code segments can be used to draw the figure?
* Incorrect answer: drawLine(1, 5, xVal, yVal)
drawline(1, 5, xVal, yVal + 2)
drawline(1, 5, xVal, yVal + 2)
* Why it's wrong: The first call to drawLine draws a line segment with endpoints (1, 5) and (6, 5). The second call to drawLine draws a line segment with endpoints (1, 5) and (6, 7). The third call to drawLine draws the same line segment as the second call to drawLine.
* Correct answer: drawLine(1, 5, xVal, yVal)
drawline(1, 5, xVal, yVal + 2)
drawline(1, 5, xVal, yVal - 2)
* Why it's correct: This code segment draws the three line segments shown in the figure. The first call to drawLine draws a line segment with endpoints (1, 5) and (6, 5). The second call to drawLine draws a line segment with endpoints (1, 5) and (6, 7). The third call to drawLine draws a line segment with endpoints (1, 5) and (6, 3).
### 3.13 Developing Procedures
* A computer science student completes a program and asks a classmate for feedback. The classmate suggests rewriting some of the code to include more procedural abstraction. Which of the following is NOT a benefit of procedural abstraction?
* Incorrect answer: Making the code more readable
* Why it's wrong: The use of procedures often makes code more readable.
* Correct answer: Making the code run faster
* Why it's correct: Modularity and code reuse do not necessarily lead to faster-running code.
