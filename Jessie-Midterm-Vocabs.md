# Vocab:
## Binary/Hexadecimal, Bit, Nibble, Byte

**The binary system** :the way computers count by using 0’s and 1’s. This is also known as base 2. 

**Hexadecimal** :represents numbers up to 16, and is also known as base 16.

**Bit** :the smallest unit of data in the computer and consists of a single binary value. 

**Nibble** :represented by four binary digits, or half a byte. 

**Byte** :reduces information and detail to facilitate focus on relevant concepts

![](https://i.postimg.cc/ydrFy5Hn/Screen-Shot-2022-01-26-at-1-15-07-AM.png)

## Data, Data Abstraction

**Data** :Information that computers use in order to run programs

**Data abstraction** :Simplifies a set of data by representing it in a general way and gets rid of unnecessary information

![](https://i.postimg.cc/Prg9vSzr/Screen-Shot-2022-02-10-at-9-03-33-AM.png)

## Lossless, lossy compression

**Lossless compression** : Compressing data by reducing the number of bits stored, still guarantees everything in the data can be recovered precisely as the original.

**Lossy compression** : Compressing data by reducing the number of bits stored but does not guarantee complete recovery, only the most important details.
![](https://i.postimg.cc/ZYBYqgCH/Screen-Shot-2022-01-26-at-12-11-16-AM.png)


## Metadata

**Metadata** :data that provides information about other data.
![](https://i.postimg.cc/fWCCPNNY/Screen-Shot-2022-02-07-at-9-30-42-AM.png)


## Computer Network, Parallel/Distributed computing

**Computer network** :a set of computers sharing data with each other via communications protocols. 

**Parallel computing** :when a single computer uses multiple processors to process tasks in parallel. A computing system where one sequential computing is broken into little

**Distributed computing** :uses multiple computers to complete those tasks, thus “distributing” the work.
![](https://i.postimg.cc/MTsWjGGh/Screen-Shot-2022-01-26-at-10-29-28-AM.png)
* This page allows users to still interact with it while it is loading other data


## Protocol, TCP/IP, HTTP, GET, POST

**Network protocols** :established rules that dictate the transmission of data between different devices that are part of the same network. 

**TCP/IP protocols** :connect computer systems in a network. TCP stands for transmission control protocol and IP stands for internet protocol. It defines how applications can create communication channels and how messages are broken down and transmitted to another device. IP addresses the route making sure it goes to the correct place.

**HTTP** :Stands for hypertext transfer protocol. HTTP is used to send and receive documents in HTML and other files/data on the internet. It gives access to many other web resource interactions. 

**GET and POST** :two different HTTP methods. 

* GET :requests data from a specific resource in a pair of names and values. 

* POST :sends data to a server to either update or create a resource. It is in the request part of the HTTP request.

![](https://i.postimg.cc/qMr7ZwvG/Screen-Shot-2022-01-26-at-1-10-54-AM.png)

## Library, Dependencies, Import

**Libraries** :collections of programs, files, scripts, or functions that are referenced in the code. Examples include videos, music, documents, and pictures. 
**Dependencies** :a state in which a certain object borrows from the function of another object. 

**Import** :means to bring data in from an external source. It may require conversion of data to another format through certain filters.

[In our CRUD files, you can see many examples of importing data from python library.](https://github.com/nadirahaddach/4Gs/commit/081fd74c6cdb421e6475153908d46e5b5cab61c3)



## Web API, REST, FETCH, Async, Request, Response

**Web API** :an acronym. API stands for Application Programming Interface, which is a collection of definitions and protocols for building and integrating application software. 

**REST** :Acronym that stands for Representational State Transfer, which is a software architectural style that serves the role of guiding the design and development of the architecture for the World Wide Web. REST basically lays a set of constraints for how the architecture of an Internet-scale distributed hypermedia system(e.g. Web) should act. 

**FETCH** :the process where each row/line of a code is retrieved. It ultimately enables the sequential processing of records. 

**Async (Asynchronous Operation)** :a process that runs independently of other processes. 

**Request** :a type of communication between computers. 

**Response** :answers and replies to the request by providing the data, service, or action.

![](https://i.postimg.cc/VkkmxL07/Screen-Shot-2022-01-26-at-1-31-37-AM.png)
* The API's results from the code would be a response to the import request.

### Blueprints

**Blueprints** :Allow coders to make their data more organized in the python files which allows them to make flask routes outside of their main.py. Blueprint helps organize your files in crub. It helps with organization so that we can put the files in here and not in main.py. 
![](https://i.postimg.cc/h4J0D9Tx/Screen-Shot-2022-01-26-at-1-47-16-AM.png)

## MVC

**MVC** :Acronym for Model, View, and Control. Represents the process of accessing data from a database to a user interface.
* Model: the data used by a program- this may be a database or a file. 
* View: displays the objects within an application, and includes anything that the user can see. 
* Controller: updates both model and view.	
![](https://i.postimg.cc/G3T6yDNq/Screen-Shot-2022-02-10-at-12-09-36-PM.png)


## Code Sequence, Procedures/Functions, Procedural Abstraction

**Code sequence** :a series of codes or actions that is in a specific order. 

**Procedure/function** :a section of a program that can perform a specific task. 

**Procedural abstraction** :procedures that have general variables and that can be adapted to your code specifically. Most times you don't have to know how the procedure works if you are using one from another source.


![](https://i.postimg.cc/SKj1fv1s/Screen-Shot-2022-01-26-at-2-18-08-AM.png)
* Mini Lab that uses procedure and function

## OOP, Class, Attribute, Method, Object

**OOP** :an abbreviation of object-oriented programming. It is a computer programming model that organizes software design around data or objects. Building blocks of OOP: class, attribute, method, and object. 

**Classes** :user defined data types; where we create a blueprint for a structure for methods and attributes. Objects are instances of classes created with specific data. 

**Attributes** :the information stored; defined in the class. An object is defined by the data in the object’s attributes. 

**Methods** :functions stored in a class.

**Objects** :instances of classes created with specific data.

[webModel.py uses a class](https://github.com/nadirahaddach/4Gs/blob/main/model.py)

## CRUD

**CRUD** :an acronym that stands for Create, Read, Update, and Delete. These are the four most basic operations that can be performed with most traditional database systems. CRUD is the foundation of a database and refers to the four functions that are necessary and important for successful implementation of a persistent storage application.

![](https://i.postimg.cc/y8JnMp99/Screen-Shot-2022-01-26-at-10-36-26-AM.png)

## Sort, Search-Linear/Binary

**Sort** :the arrangement of an ordered sequence. It is a common operation that is found in many applications, due to its effectiveness in making algorithms more efficient.

**Linear search** :a sort/search algorithm that finds an element or value in a list by searching each element/value in the list sequentially until the desired element/value is found in the list.

**Binary Search** :finds the middle element recursively until the middle element matches with a searched element
![](https://i.postimg.cc/Cx4G5Fgw/Screen-Shot-2022-02-10-at-2-04-06-PM.png)
![](https://i.postimg.cc/Cx4G5Fgw/Screen-Shot-2022-02-10-at-2-04-06-PM.png)


