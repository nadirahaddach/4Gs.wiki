## Vocab:
### Binary/Hexadecimal, Bit, Nibble, Byte

**Binary:** A 2 digit system used to represent data.

**Hexadecimal:** A system made up of 0-9 and A-F characters used to represent data.

**Bit:** A unit of data made up of binary numbers.

**Nibble:** A half of a byte.

**Byte:** A 8 bit set of data.
![](https://www.oreilly.com/library/view/ccentccna-icnd1-100-105/9781788621434/assets/efe86350-3634-427b-b62c-399cf3b624b0.jpg)

***

### Data, Data Abstraction 

**Data:** Information processed by a computer.

**Data Abstraction:** Reduces complexity of code, getting rid of anything unnecessary and helps understanding.


***

### Lossless/Lossy Compression

**Lossless Compression:** Compressing data by reducing the number of bits stored, still guarantees everything in the data can be recovered precisely as the original. 

**Lossy Compression:** Compressing data by reducing the number of bits stored but does not guarantee complete recovery, only the most important details. 


***

### Metadata

**Metadata:** Data about data, background information about data.


***

### Computer Network, Parallel/Distributed Computing

**Computer Network:** A set of interconnected computers who can transfer data among themselves. 

**Parallel Computing:** Breaking a task into smaller pieces and using multiple processors/computers all working on the task.

**Distributed Computing:** Multiple computers all running on one system.


***

### Protocol, TCP/IP, HTTP, GET, POST
![](https://i.postimg.cc/Hnk56BQC/Screen-Shot-2022-01-18-at-12-28-35-PM.png)

**Protocol:**
The picture above is an example of a protocol, it is a list of policies that each group member must follow. This allows the group to stay organized. Keeping our group working under the same conditions allows for fewer issues to occur. For example, it was important for us to make a protocol for the deployment of the website. Setting a time to freeze commits made sure the website would be up to date and ready for review.
 
**TCP/IP:**
Transmission Control Protocol/Internet Protocol specifies how devices exchange data and communicate. TCP defines how applications can create communication channels and how messages are broken down and transmitted to another device. IP addresses the route making sure it goes to the correct place. 

**HTTP:** 
Hypertext Transfer Protocol is a communication server that gives users a way to interact with web resources. It is usually used between a client communicating to a server. HTTP is the language two computers use to communicate with each other. It helps communicate between two computers what needs to be displayed. It helps with websites, images, and pretty much everything you can google. 

**GET:**
These are GET request. For code is simply GET then the name of the document you are requesting. For example, when you are on a computer and trying to log into a website, your computer sends a GET request to the server of that website. Then the server sends back the code to display the website on your computer. 

**POST:**
This is a HTTP POST request, these contain data. This is used when a user inputs information into a website. This information is sent to the server as a POST request where the information is then taken and used as needed. These are used for search bars, log ins, and anything that a user inputs information. 


***

### Library, Dependencies, Import

**Library:**
Collection of prewritten code and definitions

**Dependencies:**
Is when you get a library from another place. 

**Import:**
How you get a dependency. So what you type in order to get dependencies. 

**Example:**
![](https://i.postimg.cc/3rCGRSZ7/Screenshot-2022-01-20-101218.png)
This is a game created to allow users to guess a random number. Takes from random.radiant which is a Python Library. Dependencies. 

***

### Web API, REST, FETCH, Async, Request, Response
![](https://i.postimg.cc/vZV8wfhF/Screen-Shot-2022-01-18-at-12-17-53-PM.png)
![](https://i.postimg.cc/4NKspVr7/Screen-Shot-2022-01-18-at-12-18-27-PM.png)

**Web API:** 
This calls data from an outside source to be used in code. It is able to take information from a database then transport it back to be used for data. For example, the screenshots above show a population API I created. I searched rapid API to find the one I wanted to use. Then I made a place where the information can be taken from then displayed. 

**REST:**
Structure for APIs so that they are all formatted the same. Architectural style. 

**FETCH:** Gets information from a webpage using HTTP and gives it to the computer. 

**Async:** Async is when the process is running separately. Instead of the process going through steps and waiting to run, it runs automatically without waiting for the above steps to be completed. It can also help run the page faster because it runs part of the code individually while the rest of it is loading. 

**Request:** Request is usually sent to another computer or server from one device. It is a type of communication between computers. The computer requests something like data and in turn, the response is that data. 

**Response:** When a request is communicated from another computer there is a response that happens and returns the data to the original computer. 


***

### Blueprints
Blueprints allow coders to make their data more organized in the python files. These allow coders to make flask routes outside of their main.py. It is registered in main.py when the structure is created in a python file. Blueprint helps organize your files in crub. It helps with organization so that we can put the files in here and not in main.py. 
![](https://i.postimg.cc/dtp8C7gj/Screenshot-2022-01-20-100350.png)

***

### MVC
MVC stands are Model, View, Control and represent the process of accessing data from a database to a user interface. 

**Model:** The database in defined with a table and that's where the CRUD (create, read, update, delete) operations are built in functions. The model basically handles all the logic behind the database. In the example of the SQL database from class, the data is defined in the model.py using a class. 

**View:** This is the user interface where the data is made accessible to the user and that the user can interact with. An example of this from the SQL database is the Javascript fetch function and the search.html page here the data is accessed. In this the data is modified to fit the search page.

**Control:** The control serves as a connection between the model and view and depends on both. It basically handles all the updates from the view to the model and vice versa.


***

### Code Sequence, Procedures/Functions, Procedural Abstraction
**Code Sequence:** The order in which the code is executed in a program or algorithm.

**Procedures/Functions:** A group of programming instructions that perform a specific task.

**Procedural Abstractions:** When you use procedures that have general variables and that can be adapted to your code specifically. Usually you don't have to know how the procedure works if you are using one from another source.

![](https://i.postimg.cc/Wbdf5npV/Screenshot-2022-01-18-121019.png)


***

### OOP, Class, Attribute, Method, Object
**OOP:** Object Oriented Programming is a programming pattern that relies on the concept of classes and objects.

**Class:** A class is an abstract data structure with different attributes.

**Attribute:** Attributes are data stored inside a class or instance.

**Method:** Methods are the functions that are stored in a class.

**Object:** Objects are instances of classes created with specific data.
[https://github.com/nadirahaddach/4Gs/blob/main/crud/app_crud.py](https://github.com/nadirahaddach/4Gs/blob/main/crud/app_crud.py)


***

### CRUD
CRUD stands for Create, Read, Update, and Delete. These words describe the basic functions of a database that a user can do. An example of this is seen in the SQL database in our code in which users are able to do CRUD operations on their information located in a table.
![](https://i.postimg.cc/h49YGBwj/Screenshot-2022-01-20-101924.png)

***

### Sort, Search-Linear/Binary
**Sort:** This is when data is organized in a specific order.

**Linear Search:** This is when an algorithm goes through every item in a list sequentially to find the item that it is looking for. 

**Binary Search:** This is when an algorithm searches through an organized list (ie. alphabetical or numerical order) to look for an item by looking at the middle item and moving higher or lower.