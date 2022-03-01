# Create Task Outline
## Stress level Quiz Feature

* Program Purpose: Create a page to indicate stress levels based on the user’s inputs for questions related to stress evaluations.

* Input: The user can select quiz responses.

* Lists: The quiz choices will be stored in ordered sequences of elements.

* Procedure: When a user goes to the Stress Quiz page, they will be able to take a quiz that asks them questions about their daily life patterns and productivity levels (e.g. Hours spent on sports, sleep, study, etc). Their responses will be stored in values, and at the end, these values will be added numerically. The quiz will then give a result that has a numerical range that the final numerical answer value is in.

* Parameters: Categories of stress levels are displayed after the user finishes the quiz.

* Iteration: Users are able to take the quiz multiple times.

* Output: After taking the quiz, users will be able to view their stress level (from not stressed, slightly stressed, stressed, excessively stressed)

* Sequencing: Sequencing will be primarily be shown in the JavaScript code. 



## Code Snippets

### Code Snippet #1:

function loadPreviousQuestion() {currentQuestion--score pop(); generateQuestions(currentQuestion); }

![](https://i.postimg.cc/B609gKr2/Screen-Shot-2022-02-28-at-9-27-48-PM.png)

Code Snippet #2: 

let currentQuestion = 0; let score = []; let selectedAnswersData = []; cost totalQuestions = questions.length;
![](https://i.postimg.cc/fW1FjXYy/Screen-Shot-2022-03-01-at-2-14-46-AM.png)






## Creating a Stress Quiz
* Asks questions and each answers adds up numbers to calculate the level of stress the person has.
![](https://i.postimg.cc/B6102dCZ/Screen-Shot-2022-02-11-at-11-37-41-AM.png)

* Use at least one list
* Use return in the file