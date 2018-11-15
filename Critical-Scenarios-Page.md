## Critical Scenarios Interaction Diagrams

**Searching**

![Interaction Diagram for Searching](https://imgur.com/c2FJflM.png)

<!---
title Search

Mobile Applicatoin->Routes: Search Recipes HTTP Request(query)
Routes->Recipes Controller: Search Recipes Request(query)
Recipes Controller->Recipes Model: Search Recipes(query)
Recipes Model->MongoDB: Query Database(query)
MongoDB->Recipes Model: Return Query Result
Recipes Model-> Recipes Controller: Return Query Result
Recipes Controller-> Mobile Applicatoin: Returns HTTP Response
-->

**Recommend Recipe**

![Interaction Diagram for Meal Planning](https://imgur.com/TfwHZuy.png)

<!--
title Recommend Recipe 

Application->Routes: Recommend Recipe(recipeID)
Routes->Users Controller: Recommend Request(query)
Users Controller->*Recommender Script(Python): Recommend Recipe(recipeID)
alt perservedModelDoesNotExist
    Recommender Script(Python)->*Persisted Model: Generate a Recommendation Model
end
Recommender Script(Python)->Persisted Model: Get Recommendations(recipeID) 
Persisted Model->Recommender Script(Python): Return Recommendations
Recommender Script(Python)-> Users Controller: Return Recommendations
Users Controller->Application: Return Recommendations

-->
****

## Key Mechanisms

Example of error handling:
![](https://i.imgur.com/t1lTurE.jpg)

