# SDS


##  Main Page
<p>according to the use cases and the user stories we described on the SRS page before, we'll build a guideline scheme for our project.<p>
<p>the main page  we'll describe the structure of the project,.
<p> the main goal of design page are: </p>
<p>a. Preparation for the realization of our software.</p>
<p>b. Help us to split the tasks of the implementation between team members.</p>
<p>c. Checking correctness of software design..</p>


##   Capabilities
<br></br>
<p></p>
|**number**|**ability**  |**description**               | **Risks**                            |         
| ----- | ------------ | ------------------------------ | ------------------------------------ | 
|1|google login        |only user can add recipes               |high|
|2|add photo to recipe |user can upload picture to recipe       |low|
|3|add simulator to recipe |user can add steps to recipe to simulate it.|low|
|4|Rate a recipe |user can Rate a recipe after trying|low|
|5|watch a recipe |every one can watch a recipe |low|
|5|watch a top recipes |every one can watch the most seen recipes |low|
|6|watch my recipe |user can watch all recipes that he added |low|
|7|offers to improve  |every one can send offers to improve to web site |low|


<br></br>
## 2. Deployment Diagrams
<br></br>
<p>
<figure><img src="http://www.israup.net/images/937caaba1e8075a97b1aae1cedd8d4ba.PNG" alt="image"></figure>  
 </p>
<p>wiki-cook  work with python web and google data store to save the data, using google API service especially for the registration and works on devices that own browser.</p>


## 3. CRC Cards & Class/Object
<br></br>
<p>
<figure><img src="http://www.israup.net/images/b984614ee67fffa6a70133394783d27c.PNG" alt="image"></figure>  
 </p>
<br></br>
user -  can use  wiki-cook web side with corrent fetchers:
<br></br>
<br></br>
-watch recipes
<br></br>
<br></br>
-write complaint
<br></br>
<br></br>
-watch and rate recipe
<br></br>
<br></br>
-watch most seen recipes 
<br></br>
<br></br>
Registered User -  can use  wiki-cook web side with user fetchers In addition also this  fetchers:
<br></br>
<br></br>
-add recipe
<br></br>
<br></br>
-watch simulation
<br></br>
<br></br>
-add photo
<br></br>
<br></br>
-recipe By User page
<br></br>
<br></br>
Data store -  fetchers:
<br></br>
<br></br>-culc rate
<br></br>
<br></br>
-culc most seen recipes
<br></br>
<br></br>
-save recipe
<br></br>
<br></br>
-delete recipe
<br></br>
<br></br>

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
|1|Low security level|high|Medium|use googel login|
|2|Unstable web service|Low|Low	|Software testing and exceptions handling
|3|add simulator to recipe |user can add steps to recipe to simulate it.|low|||
|4|Rate a recipe |user can Rate a recipe after trying|low|||
|5|watch a recipe |every one can watch a recipe |low|||
|5|watch a top recipes |every one can watch the most seen recipes |low|||
|6|watch my recipe |user can watch all recipes that he added |low|||
|7|search recipe |every one can search recipe |low|||
|8|offers to improve  |every one can send offers to improve to web site |low|||