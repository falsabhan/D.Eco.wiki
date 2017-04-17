# Sprint 1 Inception
Sprint 1 is designed to create a system that performs application's basic functionality. It focuses on getting a sample 21 tree tour to appear on the map with points of interest and the user's GPS location.
---
# Requirements
## Use Case Model
![Use Case Model](https://github.com/falsabhan/D.Eco/blob/Sprint1/Sprint1UseCaseModel.jpg)
----
## Actor Details
Actor | Description
--- | ---
Drury Visitor | A Drury Visitor is a person who uses the app to explore Drury’s buildings, grasses, and trees.
D.Eco Admin | A D.Eco admin is a person who can manage (add, delete) tree information.
---

## Use Case Details
Use Case | Description
--- | ---
View Campus | A *User* looks at the campus map, which displays the user's current GPS location and the option to take the 21 Tree Tour.
Take 21 Tree Tour | A *User* views trees on map and is able to see their current location. In addition, they can click on specific trees.
Read About Trees | A *User* reads detailed information (species, paragraph about, in honor of person, and pictures) about the specific tree clicked during the 21 Tree Tour.
---

## Technology Plan
**Technology** | **Experience Rating**
--- | ---
**Phone App technologies** | 
IOS | Tutorial
Android | none
**Map Technologies** | 
Google Maps | Tutorial
OpenLayers | none 
OpenStreetMap | none
**Application & Web Development** | 
Java | Small Scale
Swift | Tutorial
HTML 5 | Small Scale
Javascript | Tutorial
---

## Risk Analysis
Risk | Mitigation
-----|-----------
No experience with IOS development | Schedule time and work through tutorials
No experience with Android development | Schedule time and work through tutorials
Limited experience with app development | Schedule time and work through tutorials
Team member conflicting schedules | Plan meetings far in advance
No experience accessing GPS in mobile apps | Schedule time to learn and work through tutorials
No experience with utilizing Google Maps in mobile apps | Schedule time to learn and work through tutorials
---

## Effort Estimate

**Screen/Report** | **Complexity** | **Obj Points** | *Notes**
--------|---------|--------|--------
Take 21 Tree Tour | 2 | 2 | Screen will be constructed by Drury's location and individual location from the data source.
View Map | 1 | 1 | Screen will be constructed by reading Drury location from the data source.
Read About Trees | 1 | 1 | Simple text with some images on screen.
View Trees | 2 | 2 | Filter specified tree request with information about specified tree.
 | | | 
**3GL Module** | | 
GPS Tour | 1@10 | 10 | 
Server Module | 1@10 | 10 | 
**Total** | | 25 Object points | 

-------------------------------------
## Effort Estimate Assumptions

+ Productivity (PROD)
  * PROD estimate is low (7)
  * Justification: students
+ Some code reuse is anticipated so adjusted effort = NOP
  * NOP = ((obj pts) x (100 - %reuse)) / 100 
  * NOP = (25 obj pts x (100-0.1)) / 100 = 24.98
+ Effort Estimate in person months (PM) (PM = 32)
  * Effort(PM) = 24.98/7 = 3.56 person months
+ Effort in Calendar Schedule
  * Fisal @ 9 hours per week
  * Kylie @ 9 hours per week
  * Cory @ 9 hours per week
  * Morgan @ 9 hours per week
  * Cyler @ 9 hours per week
  * Bijan @ 9 hours per week
  * 54 hours total per week
  * 216 hours (54x4) per month on the project
  * 2.64 months - (160 hours/person month x 3.56 person months) / 216 hours/month
----------------------------------------------------------------------------------

## Communication Diagram 
![Communications Diagram](https://github.com/falsabhan/D.Eco/blob/464063339ab01c1b50f3b583a521195033e822c5/design/%D8%A7%D9%84%D8%AA%D9%88%D8%A7%D8%B5%D9%84.png)
## ______________________________________________________________________