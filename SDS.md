# SDS


## 1. Main Page
<p>1a. the main goal of design page are: </p>
<p>Prioritize the construction site preparation main screens and logging tests accessed, recipe simulation, test readiness and access to all the features, test streamlining access to information, test data security.</p>
<p>1b.</p>
|**number**|**ability**  |**description**               | **Risks**                            |         
| ----- | ------------ | ------------------------------ | ------------------------------------ | 
|1|google login        |only user can add recipes               |high|
|2|add photo to recipe |user can upload picture to recipe       |low|
|3|add simulator to recipe |user can add steps to recipe to simulate it.|low|
|4|Rate a recipe |user can Rate a recipe after trying|low|
|5|watch a recipe |every one can watch a recipe |low|
|5|watch a top recipes |every one can watch the most seen recipes |low|
|6|watch my recipe |user can watch all recipes that he added |low|
|7|search recipe |every one can search recipe |low|
|8|offers to improve  |every one can send offers to improve to web site |low|



## 2. Deployment Diagrams
<p>
<figure><img src="http://srv2.jpg.co.il/2/557dd32ddf54c.png" alt="image"></figure>  
 </p>


## 3. CRC Cards & Class/Object
<p>
<figure><img src="http://srv1.jpg.co.il/8/557dd64ee20fa.png" alt="image"></figure>  
 </p>


## 4. Sequence Diagrams
<figure><img src="http://srv1.jpg.co.il/9/557dda5ea959e.png" alt="image"></figure>  
 </p>



## 5. Persistence
<p>The data will be saved in the Data store provided by Google App Engine, there will be a table that keeps Recipes: </p>According to these tables will be provided simulation data, and preparation of the recipe.</p>
<p>Table keeps the names of subscribers: by this table, we can see who ranks recipe.</p>
<p>2 Tables that their relationship is that the recipes stored in Table 1 will be able to rank customers stored in Table 2.</p>

## 6. Non-Functional Requirements
<p>Advertising of companies that provide products recipes, based on the design on this page, the spaces of the site, according to this page is provided priority to this requirement, in addition to table uml there is a demand and use this functionality.</p>

##7.Risks Management
|**number**|**Risk**  |**Level of effect**               | **Probability**                |**Avoidance steps**|         
| ----- | ------------ | ------------------------------ | ------------------------------- | ----------------- |
|1|google login        |only user can add recipes               |high|||
|2|add photo to recipe |user can upload picture to recipe       |low|||
|3|add simulator to recipe |user can add steps to recipe to simulate it.|low|||
|4|Rate a recipe |user can Rate a recipe after trying|low|||
|5|watch a recipe |every one can watch a recipe |low|||
|5|watch a top recipes |every one can watch the most seen recipes |low|||
|6|watch my recipe |user can watch all recipes that he added |low|||
|7|search recipe |every one can search recipe |low|||
|8|offers to improve  |every one can send offers to improve to web site |low|||


