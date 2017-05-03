# System Inception
This system is designed to teach about the various trees, grass species, and repurposed pieces that are on the campus of Drury University. The model encompases the initial requirements, risk analysis, technology plan, and architecture for the system.
---
# Requirements
## Use Case Model
![Use Case Model](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/System%20Inception/UseCaseVer2.jpg)
----
## Actor Details
Actor | Description
--- | ---
User | A User is a person who uses the app to explore Drury’s buildings, grasses, and trees, and relocated pieces.
D.Eco Admin | A D.Eco admin is a person who can manage (add, delete) the building, grass, and tree information.
---

## Use Case Details
Use Case | Description
--- | ---
View Campus | A *User* looks at the campus map, which contains options to look at trees, buildings, relocated pieces, or grass. In addition, they can see their current location.
Take 21 Tree Tour | A *User* views trees on map and is able to see their current location. In addition, they can click on specific trees. (Subcase of Access Menu)
Access Menu | A *User* can select which tour they want to take (tree, repurposed pieces, grass or building).
Take Building Tour | A *User* views buildings on the campus map and is able to see their name and information about the building. (Subcase of Access Menu)
Take Sustainable Landscaping Tour | A *User* looks at different sustained landscapes located on campus and is able to see information about them. (Subcase of Access Menu)
Take Relocated Pieces Tour | A *User* looks at the different pieces on campus and can click on more information about the pieces. (Subcase of Access Menu)
Read About Trees | A *User* reads detailed information (species, paragraph about, in honor of person, and pictures) about the specific tree clicked. (Subcase of Take 21 Tree Tour)
Read About Buildings | A *User* reads detailed information about specific buildings clicked. (Subcase of Take Building Tour)
Read About Relocated Pieces | A *User* reads detailed information about specific relocated piece clicked. (Subcase of Take Relocated Pieces Tour)
Read About Sustainable Landscaping | A *User* reads detailed information about specific sustainable landscaping clicked. (Subcase of Take Sustainable Landscaping Tour)
Search Trees Species | A *User* uses a search bar to look for specific species on Drury’s campus. (Subcase of Take 21 Tree Tour)
Manage Relocated Pieces | A *D.Eco Admin* adds, deletes, or edit information about relocated pieces.
Manage Sustainable Landscaping | A *D.Eco Admin* adds, deletes, or edits information about sustainable landscaping.
Manage Trees | A *D.Eco Admin* adds, deletes, or edits information about trees.
Manage Buildings | A *D.Eco Admin* adds, deletes, or edits information about buildings.
---
## Technology Plan
**Technology** | **Experience Rating**
--- | ---
**Phone App technologies** | 
IOS | Tutorial
Android | none
Cordova | Tutorial
Windows 10 Phone | none
**Map Technologies** | 
Google Maps | Tutorial
Microsoft Bing Maps | none
OpenLayers | none 
OpenStreetMap | none
**Application & Web Development** | 
Java | Small Scale
Swift | Tutorial
HTML 5 | Small Scale
Javascript | Tutorial
JQuery Mobile | Tutorial
Bootstrap Framework | Tutorial
Iconic Framework | none
**Web Server Scripting** | 
PHP | Small Scale
Microsoft ASP.NET | none
---

## Risk Analysis
Risk | Mitigation
-----|-----------
No experience with IOS development | Schedule time and work through tutorials
Limited experience with app development | Schedule time and work through tutorials
Limited experience with tools (Cordova, Git, and Visual Paradigm) | Schedule time to learn about the tools and work through the tutorials 
Team member conflicting schedules | Plan meetings far in advance
No experience accessing GPS in mobile apps | Schedule time to learn and work through tutorials
Limited information on expected product | Walkthroughs with end users
Limited time to finish product | Manage time efficiently
---

## Effort Esitmate
**Screen/Report** | **Complexity** | **Obj Points** | **Notes** 
------------------|----------------|----------------|-------------------
View Campus | 1 | 1 | Screen will be constructed by reading Drury location from the data source.
Access Menu | 1 | 1 | Simple drop down with text tabs.
Take 21 Tree Tour | 2 | 2 | Screen will be constructed by Drury's location and individual location from the data source.
**Subscreen** | | | 
Read About Trees | 1 | 1 | Simple text with some images on screen.
Search Tree Species | 1 | 1 | Simple search bar that accesses data source.
View Specific Trees on Campus | 2 | 2 | Filter specified tree request from search bar, and access data source.
Take Building Tour | 2 | 2 | Screen will be constructed by Drury's location and individual location from data source.
**Subscreen** | | | 
Read About Repurposed Pieces | 1 | 1 | Simple text with some images on screen.
Take Grass Tour | 2 | 2 | Screen Will be constructed by Drury's location and individual location from data source with grass location.
**Subscreen** | | | 
Read About Grasses | 1 | 1 | Simple text with some images on screen.
Take Repurposed Pieces Tour | 2 | 2 | Screen will be constructed by Drury's location and individual location from data source with repurposed pieces location.
**Subscreen** | | | 
Read About Repurposed Pieces | 1 | 1 | Simple text with some images on the screen.
Manage Repurposed Pieces | 1 | 1 | Simple screen and access to the database.
Manage Grass | 1 | 1 | Simple screen and access to the database.
Manage Trees | 1 | 1 | Simple screen and access to the database.
Screen Total | | 20 | Total object points for screen.
**3GL Modules** | | | 
Map Modules | 5@10 | 50 | Module requiring scripting against a map API.
GPS Tour | 5@10 | 50 | Module to find individual location with GPS.
Server Modules | 4@10 | 40 | Data server for all 4 Map Modules.
3GL Total | | 140 | Total object points for 3GL Module.
Total Object Points | | 160 | Total object points for the project.
---

## Effort Estimate Assumptions 

+ Productivity (PROD)
  * PROD estimate is very low (5)
  * PROD = 160 NOP / 32 person months
  * PM = 8hr x 1 week x 4 weeks
  * Justification: students
+ Some code reuse is anticipated so adjusted effort = NOP
  * NOP = (160 Obj pts x (100-0.1)) / 100 = 159.8
+ Effort Estimate in person months (PM) (PM = 32)
  * Effort(PM) = 159/5 = 31.8 person months
+ Effort in Calendar Schedule
  * Fisal @ 4 hours per week
  * Kylie @ 4 hours per week
  * Cory @ 4 hours per week
  * Morgan @ 4 hours per week
  * Cyler @ 4 hours per week
  * Bijan @ 4 hours per week
  * 192 hours (48x4) per month on the project
  * 26.3 months - (159 hours/person month x 31.8 person months)/192 hours/month
----------------------------------------------------------------------------------

## Initial Architecture

![Initial Architecture](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/System%20Inception/intial_arch.png)












