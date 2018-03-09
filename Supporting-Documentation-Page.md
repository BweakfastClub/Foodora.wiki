**DB Schemas and File Formats**

The schema is still a work in progress as we explore a happy medium between supporting the recommender system and user interactions. However currently we have three simple tables: user table, recipe table and reviews table. 
User table consists of: email, name, password(salted and hashed), liked recipes, id.
Recipe table consists of: ingredients, title, id, nutrition, servings.
Review table consists of: ratings, id, user id, text review.


Example of recipe data stored in DB:
```
[
   {
      "id":152211,
      "ingredients":[
         {
            "ingredientID":4544,
            "displayValue":"1 spaghetti squash, halved lengthwise and seeded",
            "grams":700.0,
            "displayType":"Normal"
         },
         {
            "ingredientID":3814,
            "displayValue":"1/4 cup toasted pine nuts",
            "grams":34.0,
            "displayType":"Normal"
         }...
      ],
      "title":"Spaghetti Squash with Pine Nuts, Sage, and Romano",
      "nutrition":{
         "calories":{
            "name":"Calories",
            "amount":150.2581,
            "unit":"kcal",
            "displayValue":"150",
            "percentDailyValue":"8",
            "hasCompleteData":true
         },
         "fat":{...},
         "cholesterol":{...},
         "sodium":{...},
         "carbohydrates":{...},
         "protein":{...},
         "folate":{...},
         "magnesium":{...}...
      },
      "servings":4,
      "prepMinutes":10,
      "cookMinutes":50,
      "readyMinutes":0
   } ...
]
```

***

**Algorithms**

We will be using information retrieval and ranking algorithms to support searching for recipes. Our algorithms will be able to support wildcard queries and rank the results based on the user's query. 

We will be performing data analytics to find recipes based on user's requirements. It will find recipes that meet user's weight and calorie intake goals and present it to them.

As one of the functions of the recommender, we will be using k means clustering and perhaps k nearest neighbours to suggest other recipes of similar ingredients. We will take a master list of all ingredients, use them as dimensions and each recipe will have values of 1 or 0 on each of the column (contains or does not contain the ingredient).

Data Scraping Algorithm:
With scraping, it will use a bunch of threads all inside a thread pool (so as to not overload the allrecipes server) which has all recipe categories predetermined. The scraper goes through the page count of each category to make it simpler to go through and retrieves each recipe asynchronously. After that, it uses channels to communicate with the reviews scraper when a recipe is retrieved, and passes a recipeID so it knows what set of reviews to get next.

Example using the example data:

<img src="https://i.imgur.com/zgiKvED.png" width="600">