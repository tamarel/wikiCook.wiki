###
# SDS


##  1.Main Page
<p>According to the use cases and the user stories we described on the SRS page before, we'll build a guideline scheme for our project.<p>
<p>This Document will describe our patterns of system architecture.</p>
<p>External services - taking information and secondary access. 
<p>Distribution departments - bulid simple relationships as possible between departments and connect between our layers : database, logic, users, interface gui.</p>
<p> The goal of design page are: </p>
* <p>Preparation for the realization of our software.</p>
* <p>Help us to split the tasks of the implementation between team members.</p>
* <p>Checking correctness of software design..</p>
* <p>Save coding cumbersome</p>
* <p>Realizing preparation clearly code</p>
* <p>Focus on the developments we should think about in advance, before we start coding.</p>

This document contain 3 diagrams:

Deployment Diagram - this diagram describe the hardware with software components in the system and the interface between them.

CRC Cards & Class/Object Diagrams -
this department diagram describes the structure of the system by showing its departments, their properties and relationships between departments. The diagram describing the departments and their responsibilities and also show the connections between them.

Sequence Diagrams - this diagram describe the process and explain how the system and its components perform this process.

##   Capabilities

<p></p>
||**Main ability**  |**Description**               | **Risks**                            |         
| ----- | ------------ | ------------------------------ | ------------------------------------ | 
|1|Watch recipes        | Simple user(everyone) can watch recipes               |Low|
|2|Google login        | Registered users can connect and enjoy all features in the site               |High|
|3|Google logout        | Registered users can logout when they want               |High|
|4|Upload recipe        | Registered users can upload their own recipe               |Low|
|5|Add photo to recipe |Registered user can upload picture to recipe       |Low|
|6|Add simulator to recipe |Registered user can add steps to recipe to simulate it.|Low|
|7|Rate a recipe |User can rate a recipe after use|Low|
|8|Watch a top recipes |Simple user(everyone) can watch the most seen recipes |Low|
|9|Watch my recipe |User can watch the recipes he added |Low|
|10|Delete my recipes |User can delete the recipes he added |Low|
|11|Adveristing  |Companies can send us their logo to post them |Low|
|12|Offers to improve  |Simple user(everyone) can send offers to improve to web site |Low|


<br></br>
## 2. Deployment Diagrams
<br></br>
<p>
<figure><img src="http://www.israup.net/images/937caaba1e8075a97b1aae1cedd8d4ba.PNG" alt="image"></figure>  
 </p>
<p>wiki-cook  work with python web and google data store to save the data, using google API service especially for the registration and works on devices that own browser.</p>


## 3. CRC Cards & Class/Object

<p>
<figure><img src="http://www.israup.net/images/b984614ee67fffa6a70133394783d27c.PNG" alt="image"></figure>  
 </p>

**Simple user -  can use wiki-cook web site with the next features:**
* Watch recipes
* Write complaint
* Watch and rate recipe
* Watch most seen recipes 

**Registered User - can use  wiki-cook web site with more features than simple user , this is the features:**
* Add recipe
* Watch simulation
* Add photo
* Recipe page by user

**Data store -  features:**

* Calculation of the most seen recipes
* Save recipes
* Delete recipes


## 4. Sequence Diagrams
<figure><img src="http://www.israup.net/images/8a3814e758375bd5aebe1ebe233cd22c.PNG" alt="image"></figure>  



<br></br>
## 5. Persistence
<p>The data will be saved in the Data store provided by Google App Engine, there will be a table that keeps Recipes: </p>According to these tables will be provided simulation data, and preparation of the recipe.</p>
<p>Table keeps the names of subscribers: by this table, we can see who ranks recipe.</p>
<p>2 Tables that their relationship is that the recipes stored in Table 1 will be able to rank customers stored in Table 2.</p>
<br></br>
## 6. Non-Functional Requirements
<p>Advertising of companies that provide products recipes, based on the design on this page, the spaces of the site, according to this page is provided priority to this requirement, in addition to table uml there is a demand and use this functionality.</p>
<br></br>
##7.Risks Management
|number|Risk|Level of effect|Probability|Avoidance steps|         
| ----- | ------------ | ------------------------------ | ------------------------------- | ----------------- |
|1|Low security level|high|Medium|use google login|
|2|Unstable web service|Low|Low	|Software testing and exceptions handling|
|3|edit different user recipes |Low|Low|Software testing and exceptions handling|
|4|Lack of time for complete|High|High|Split the work between the members|
|5|Lack of space in datastore|Medium|High|Pay money to google and add more space , be efficent with our space.|

##<a href="https://github.com/tamarel/wikiCook/wiki/User-Manual">8.User Manual </a>