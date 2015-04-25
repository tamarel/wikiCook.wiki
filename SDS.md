# SDS


## 1. Main Page
<p>1a. the main goal of design page are: </p>
<p>Prioritize the construction site preparation main screens and logging tests accessed, recipe simulation, test readiness and access to all the features, test streamlining access to information, test data security.</p>
<p>1b.</p>
|**number**|**Priority**                            | **Risks**                                              |         
| ----- |--------------------------------- | --------------------------------------------------------------- | 
|1|web-based service provider based Paas |that we can not provide all the functionality required time.       |
|2| User Authentication |prevention of attacks on the site, twill be solved by accessed by Google login.     |
|3| The effective access to information |Submit a giver while unlikely, we solve by testing data access time.|
|4| Checking accuracy.         |Search Results incorrectly recipes, we solve by correct planning and testing.|



## 2. Deployment Diagrams
<p>
<figure><img src="http://srv2.jpg.co.il/1/553a80aa94b4e.png" alt="image"></figure>  
 </p>


## 3. CRC Cards & Class/Object
<p>
<figure><img src="http://srv2.jpg.co.il/4/553a86d4a7894.png" alt="image"></figure>  
 </p>


## 4. Sequence Diagrams
<figure><img src="http://srv1.jpg.co.il/1/553b3c801e16f.png" alt="image"></figure>  
 </p>



## 5. Persistence
<p>The data will be saved in the Data store provided by Google App Engine, there will be a table that keeps Recipes: </p>According to these tables will be provided simulation data, and preparation of the recipe.</p>
<p>Table keeps the names of subscribers: by this table, we can see who ranks recipe.</p>
<p>2 Tables that their relationship is that the recipes stored in Table 1 will be able to rank customers stored in Table 2.</p>

## 6. Non-Functional Requirements
<p>Advertising of companies that provide products recipes, based on the design on this page, the spaces of the site, according to this page is provided priority to this requirement, in addition to table uml there is a demand and use this functionality.</p>
