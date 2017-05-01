Sprint 1 is designed to create a system that performs application's basic functionality. It focuses on getting a sample 21 tree tour to appear on the map with points of interest and the user's GPS location.

---
# **Requirements**
### Use Case Model
![Use Case Model](https://github.com/falsabhan/D.Eco/blob/master/design/Sprint1ConstructionUCD.jpg)
### Actor Details
Actor | Description
--- | ---
User | A User is a person who uses the app to take a tree tour on campus.
### Use Case Details
Use Case | Description
--- | ---
View Campus | A *User* looks at the campus map, which displays the user's current GPS location and the option to take the 21 Tree Tour.
Take 21 Tree Tour | A *User* views trees on map and is able to see their current location. In addition, they can click on specific trees.
Read About Trees | A *User* reads detailed information (species, paragraph about, in honor of person, and pictures) about the specific tree clicked during the 21 Tree Tour.

*Note: the use case Take 21 Tree Tour is included for completeness. In this sprint, the functionality of the use case that will be implemented is the link to View Campus function*

![Sequence Diagram](https://github.com/falsabhan/D.Eco/blob/master/design/Sprint1ConstructionSequence.jpg)

---
# **Design**

### Class Design Diagram
![Class Diagram](https://github.com/falsabhan/D.Eco/blob/master/design/ConstructionClassDiagram.jpg)

### User Interface
![User Interface Design](https://github.com/falsabhan/D.Eco/blob/master/design/UI%20Tree%20Tour.png)
![User Interface Design](https://github.com/falsabhan/D.Eco/blob/master/design/UI%20Read%20Trees.png)

### Data Design
For this sprint, the application will not be using data from any database or server. Information required for the nodes will be hard-coded into the app. 
![Data Design](url)

### Component and Deployment Design
![Component and Deployment Design](https://github.com/falsabhan/D.Eco/blob/master/design/Component%26DeploymentDiagram.png)

