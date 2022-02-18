## Week 10 Collegeboard Work
### Big Idea 5 Quizzes
![](https://i.postimg.cc/hthQ4NMS/Screenshot-2022-02-17-190658.png)
### Collegeboard MCQ Score and Correction
![](https://i.postimg.cc/ydn7Z8Y2/Screenshot-2022-02-17-190726.png)
1. Q14 Error in isIncreasing procedure
>My Answer: In line 6, < should be changed to ≥.<br> Correct Answer: Lines 8 and 12 should be interchanged.
* I got this question wrong because I did not use an actual list to test each answer choice as I usually do. I thought that switching the sign to the opposite sign would easily solve the problem, but this just creates a larger problem because the return values will always be true if there is a value that increases. This means that it would not check each item in the list to see if the entire list is increasing. This was not an error in understanding but more just an error in my method for testing each solution. 

2. Q9 Digital representation of audio signal
>My Answer: An analog audio signal is measured as a sequence of operations that describe how the sound can be reproduced. The operations are represented at the lowest level as programming instructions. <br> Correct Answer: An analog audio signal is measured at regular intervals. Each measurement is stored as a sample, which is represented at the lowest level as a sequence of bits.
* I got this question wrong because I didn't know the content for that question. The correct answer is C because analog signals are sampled digitally at interviews and are represented by bit. This makes sense because audio signals are represented by data on a computer is made up of bits, so I should have assumed that bits were important to this question I can learn more about this topic by reviewing Big Idea 2 specifically 2.1 where Binary is covered. 

3. Q22 Code segments that move robot along same path
>My Answer: D <br> Correct Answer: A
* The initial code segment given makes the robot end in the bottom right corner. I was able to figure this part of the question right, but I selected the wrong code segment. In the code segment I chose the robot will end up in the upper right corner because it turns left initially then it proceeds to move forward, so it starts the wrong direction. Answer choice A is correct because the robot ends up in the lower righthand corner. I think I just need to be more careful with analyzing the code segments and making sure that they are returning the result that I think they are. 

4. Q23 True statement about the Internet
>My Answer: The Internet is a computer network that uses proprietary communication protocols. <br> Correct Answer: The Internet is designed to scale to support an increasing number of users.
* I got this question wrong because I still am having some trouble understanding the Internet unit and I have to go back and review Big Idea 4. 

5. Q32 Statement about public key encryption
>My Answer: Public key encryption is not considered a secure method of communication because a public key can be intercepted. <br> Correct Answer: Public key encryption enables parties to initiate secure communications through an open medium, such as the Internet, in which there might be eavesdroppers.
* My assumption was that public keys would be able to be intercepted because they are publicly communicated over the internet.However they are still secure even if a unauthorized individual accesses the public key. I still need to review this topic more from Big Idea 5 specifically topic 5.6.

6. Q36 Why information is hard to remove from Internet 
>My Answer: There are potentially an extremely large number of devices on the Internet that may contain the information. <br> Correct Answer: All personal information is stored online using authentication measures, making the information hard to access.
*  misread the problem because I thought it was asking what is the most likely reason that information is hard to remove from the internet. I was thinking that the personal information could be hard to remove because it is on many devices. However the question was asking the opposite, so answer choice D makes the most sense because the internet is so far reaching that personal information is pretty hard to keep secure. 

7. Q44 Storing real numbers values using an approximation
>My Answer: The account balances are represented using a fixed number of bits, resulting in overflow errors. <br> Correct Answer: The account balances are represented using a fixed number of bits, resulting in round-off errors.
* I got this question wrong because I confused the different types of errors that a program can have. I can review this idea by review Big Idea 2.1.

8. Q49 Ability of computers to solve problems
>My Answer: Any problem can be solved algorithmically, though some algorithmic solutions require a very large amount of data storage to execute. <br> Correct Answer: There exist some problems that cannot be solved algorithmically using any computer.
* I forgot about undecidable problems that we learned about in Big Idea 3.18. The correct answer is that some problems cannot be solved with an algorithm despite if there is a heuristic solution for it.

9. Q59 Data not provided by user device
>My Answer: Adrianna’s preferred running distance <br> Correct Answer: The current locations of other RunRoutr users
* I got this question wrong because the answer choice I selected would be something that you could get from Adrianna's phone. C would be the only option because it's the only option that can be obtained from Adrianna's phone. This was just a logistical error on my part. 

10. Q66 Set bonus points based on timer
>My Answer: A and C <br> Correct Answer: A and D
* I didn't know the difference between answer choice C and D, so I just picked a random one. I think in the future I need to test more values in all the code segments to make sure that the code segments I pick work for each test instance. 


## 4.1 The Internet:
* A packet - a small amount of data sent over a network that includes the sound and the destination info
* Computers are capable of sending and receiving data
* A computer network - a group of interconnected computing devices capable of send or receiving data
* A computer system - a ground of computer devices and programs working together for a joint purpose
* Packet switching -- the message file is broken up into a packet and sent in any order. The packets are reassembled by the recipient’s device
* A path - a sequence of directly connected computing devices that begins at the sender and ends at the receiver
* Routing is the process of finding a path from sender to receiver
* Bandwidth - the maximum of data that can be sent in a fixed amount of time on a computer network measured in bits per second
* A protocol is an agreed-upon set of rules that specify the behavior of a system
* Network Access Layer
* Focuses on the hardware and protocols that carry 0s and 1s between two devices
* Ethernet 
* Network Access/ Internet
* A packet contains data that is benign transmitted as well as meta data containing information used for routing information
* The internet was designed to be scalable- able to change in size to meet the demands
* Transport Layer - how packers are sent and for what
* Reliability -- sender gets a receipt back resend as needed
* TCP (transport control protocol) does error checking and error recovery so it is slower
* Unreliability -- send and forget
* UDP (user datagram protocol) performs error checking but it discords erroneous packets
* Port-- purpose -- number assigned to an application or service
* Application Layer
* DNS (domain name service) -- an app that has a DB matching human names with IPS
* Holds a database of mapping names to IPs
* The World Wide Web is a network of linked data and programs running over the Internet
## 4.2 Fault Tolerance
* Network with wires connect to every device is redundant because it allows communication between each device and it uses more resources
* If one of the path’s goes down then the devices can still communicate
* Its fault tolerant because you can still access that device through a different path
* Adding more devices with more network connections makes the network stronger
## 4.3 Parallel and Distributed Computing
* A computers needs to handle many tasks as it operates
* System tasks: the operating system has tasks like scheduling what it will be doing, managing hardware, and working with the network
* User Tasks: executing programs that the user has selected 
* Running tasks can be done sequentially  in parallel and be distribute to other computers
* Sequential computing: doing tasks one after another 
* In order, one at a time
* Limited hardware(its one has one CPU)
* Tasks are dependent (you need task a to do task b)
* Parallel Computing
* Program is broken into multiple smaller sequential computer operations some performed at the same time
* Normally done on the same computer
* Consists of a parallel portion and a sequential portion
* Pros: Hardware Driven, Faster Operations, Data Driven, Solutions using parallel computing are more effective then sequential computing
* Time equals the longest time taken on any given processor
* Speed Up time is the parallel total time divide by the sequential total time
* Distributed Computing
* Sending tasks from one computer to one or more others
* Can mix sequential and parallel computing
* The computers, data, and tasks can be very different from each other
* Needs a network
* Can take a longer time based on the network 
### Quizzes
![](https://i.postimg.cc/wxVW0wb9/Screenshot-2022-02-11-114016.png)
![](https://i.postimg.cc/SNxg5cwC/Screenshot-2022-02-11-114000.png)
![](https://i.postimg.cc/ZKswhCSg/Screenshot-2022-02-11-113942.png)




# TOC
1. [Week 1](https://github.com/nadirahaddach/4Gs/wiki/Bria%27s-Journal/_edit#week-1)
2. [Week 2](https://github.com/nadirahaddach/4Gs/wiki/Bria%27s-Journal/_edit#week-2)
3. [Week 3](https://github.com/nadirahaddach/4Gs/wiki/Bria%27s-Journal/_edit#week-3)
4. [Week 4](https://github.com/nadirahaddach/4Gs/wiki/Bria%27s-Journal/_edit#week-4)

## Week 1:
TPT Collegeboard Notes
* Ideas: Algorithm that sorts the list from greatest to least
* Having the user input the values for the list
* Maybe something that can have the user input their birth year/month and the program calculates their age
* Must give credit to any other authors of code in the program using comments in the pdf of the code
* Made up of 3 parts -- pdf of the code, a video (runtime demo), and questions
* Code must use lists and an algorithm with sequencing, selection, and iteration that calls to the procedure
* Must have at least 1 procedure with parameters
Video Notes
1.1 Collaboration:
* Effective collaboration produces a computing innovation that reflects the diversity of the people designing 
* Computing innovation includes program as an integral part of its function
* Can be physical or nonphysical
* Collaboration builds many interpersonal skills like communication and negotiation
* Pair programming -- one driver who writes the program code and the other navigator who reviews each line of program code as it is typed
* Think-Pair-Share -- think through a problem alone, pair with a partner to share ideas, then share with the class
* Leave comments in code -- to communicate to your partners and yourself
* Cite code segments and media used from other sources 
* Differentiate between you and your partner
* Ways to collaboration -- repl.it, girhub, shared document or folder, and ask friends and family to test drive your program and give feedback
* Consulting with users is important to getting users perspective
1.2 Program Function and Purpose:
* Computer innovations -- applications (games, social media, downloaded onto the device), physical devices (computers, tablets), systems (cloud services)
* Why does this computer innovation exist what problems does it solve and what new thing does it allow us to do
* Computer programs accept input in a variety of different forms -- touch, audio, visual, text
* Most programs are written in an event driven environment
* Events are triggered by some actions which sends input to the program
* Input usually affects the output
* An action triggered an event
* The program jumps to the code segment according to the event
* The code segment is executed
* Output is triggered by the code segment
* The program code is not necessarily executed in order
* Code segments are executed as they are called according to the events triggered
* Program -- a collection of statements aka software
* Statement -- a single command
* Code segment -- group of statements
* Code segments are executed according to the rules of the programming language
* Description should simply state what the code segment does and how someone could use the segment in a larger program
* Or explain how it does what it does and how it functions
![](https://i.postimg.cc/DfPk3gDP/collegeboard7.png)
![](https://i.postimg.cc/wjJQnW46/collegeboard9.png)




## Week 2:
### TT2
TT 2
* Defining the table in the model and its crud operations
* Must run it in the console log when adding more things to the table
* Parse
* Having a piece of data and wanting to extract some other data from it
* Create task
* Creating program 
* Code can be in any language
* Must have a list (an iterable collection of data)
* Must have a procedure that is called
* No built in functions
* Must have sequencing, selection, and iteration
* Possible ideas
*   Rock,paper, scissors game
* list would be use and the function would pull a random index from rock paper or scissor
* user would input or click one of the options
* if the user is the winning object then it would produce some sort of message to indicated that the user has won
* otherwise the message would indicate that the computer has won
* the game would be set up as best out of 3 rounds so that there is an element of iteration to the game
* then the final winner will be displayed 

### Video Notes
2.3 Extracting Information from Data
* Collecting data issues - source, tools needed to analyze the data
* Processing data is impacted by size
* How much info can your computer handle? 
* Parallel processing -- using two or more processors to handle different tasks
* Is there potential bias -- intentional or unintentional
* how/ who is collecting the data?
* Do they have an agenda?
* Data cleaning
* Identifying incomplete, corrupt, duplicate or inaccurate data
* Replacing modifying or deleting dirty data
* Make sure you remember why the data was gotten rid of/ don't jump to conclusions
* Metadata
* Data about data
* Information about itself
* Author. Date, length/size
* Can help organize the data
* Metadata can be used to give suggestions and organize inventory
* Finding pattern
* Data helps us by finding trends, patterns, and answering questions
* Look out for misleading trends/patterns!
* Correlation does not imply causation
2.4 Using Programs with Data
* datacan be stored in lists to be processed and sorted using programs. 
* You can use a program to highlight trends, summarize/transform data
* Users can filter sort combine transform cluster and classify data which can lead to more knowledge and insight
* Tables and graphs can help organize the data and tell a better story
![](https://i.postimg.cc/nLGMD7rK/collegeboard5.png)
![](https://i.postimg.cc/bYBrkqy5/collegeboard6.png)
## Week 3:
### Collegeboard MC Corrections
* Q53: I got this question wrong because I didnt know what crowd sourcing is I tried to use context clues to lick an option that related to more people being involved in the group. Choice A is correctly because it explains how crowdsourcing is something that occurs when you share data with coders. I can find more information about by reviewing Big Idea 5.
* Q58: I got this question wrong because I misinterpreted the algorithm. I thought that if the else statement was evaluated then it would display y=z, not true or false. Choice C is correct because the If statement and else statement will evaluate as false even thought x and z are a pair. I can find more information about this by reviewing the lessons on algorithms and but reviewing the collegeboard reference sheet to remember the different input types.
* Q59: I didn't know what open source software is and I'm still a bit confused as to what it is. I can learn more about this topic by reviewing Big Idea 5.
* Q: I knew that the second version would be slow than the first version because it has more of the function present in the algorithm. I thought that the getPrediction in the if statement would run simultaneously however they do not. This is why the answer is Choice C. I can learn more about this topic by reviewing Parallel structures.
* Q50: I thought that since there a are huge amount of elements in it so running any program with n would take a super long time. However, both the first option and second option are considered reasonable times 
* Q48: This question was confusing because I didnt understand what phishing is, so I just picked a random option choice. Phishing refers to when the user is tricked into sending personal information. I can learn more about this topic but reviewing Big Idea 5.
* Q47: I thought that inputting -1 as target would not be possible because I thought it would be impossible for it to be -1 since it would display -1 if the target does not occur. However, this is incorrect because the algorithm would just display the index where -1 occurs. The correct answer is choice C because if the list is not in order than the binary search will not execute properly. I can learn more about this by reviewing the algorithm videos. 
* Q36: I thought that removing some of the variables would lessen the accuracy of the model however it would not. The correct answer is Choice A because the updated model will decrease the run time because there is less variables to consider which will make it faster. 
* Q38: I got this question wrong because I don't know what IPv6 so there was no way for me to get this question right without guessing. I have to review the lesson about security and the Interview. 
* Q18: I accidentally switched the answer choices here. I meant to click B but I selected A on accident
* Q11: I accidentally switched my answers when I meant to click ivory.

![](https://i.postimg.cc/y8BHSGZ5/collegeboard4.png)
## Week 4:
### TPT Collegeboard Notes
* binary sort must be in ascending or descending order 
* take the first and last number and divide it by 2 to find the middle index in the list. then take the specific element value.
* from there go higher or lower depending on the element you are trying to find
* this will require less comparison so that a sequential search
* variable <—— procedure (arguement1, argument 2)
* think about what you are going to pass through as an argument and if it needs a variable 
* for improvement on collegeboard assignments I think I need to focus more on understanding the terms and vocabulary for each parts of code, so that I can apply them to my own code. One thing that was challenging for me with the TT4 this week was that there are so many different programming languages and everything is called a different name which makes it difficult to adjust. 
![](https://i.postimg.cc/tJ0Q5vYL/collegeboard1.png)
![](https://i.postimg.cc/2Sjp2ZS8/collegeboard2.png)
![](https://i.postimg.cc/FRLw7bDG/collegeboard3.png)
### TT 4
* Binary search refers to two
* Repeat until the selected value is found
* Parameters most likely take input values
* An example of a procedure in python is the def functions and the render template feature
* Render template calls the function and the parameters are the file that you include



