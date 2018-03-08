**DB Schemas and File Formats**

The schema is still a work in progress as we explore a happy medium between supporting the recommender system and user interactions. However currently we have three simple tables: user table, recipe table and reviews table. 
User table consists of: email, name, password(salted and hashed), liked recipes, id.
Recipe table consists of: ingredients, title, id, nutrition, servings.
Review table consists of: ratings, id, user id, text review.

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
         },
         {
            "ingredientID":16244,
            "displayValue":"1/4 cup grated Pecorino Romano cheese",
            "grams":29.75,
            "displayType":"Normal"
         },
         {
            "ingredientID":18767,
            "displayValue":"2 tablespoons chopped fresh sage",
            "grams":4.0,
            "displayType":"Normal"
         },
         {
            "ingredientID":16157,
            "displayValue":"2 teaspoons butter, melted",
            "grams":10.0,
            "displayType":"Normal"
         },
         {
            "ingredientID":16421,
            "displayValue":"salt and pepper to taste",
            "grams":1.0,
            "displayType":"HideAmounts"
         }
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
         "fat":{
            "name":"Fat",
            "amount":9.384413,
            "unit":"g",
            "displayValue":"9.4",
            "percentDailyValue":"14",
            "hasCompleteData":true
         },
         "cholesterol":{
            "name":"Cholesterol",
            "amount":13.11,
            "unit":"mg",
            "displayValue":"13",
            "percentDailyValue":"4",
            "hasCompleteData":false
         },
         "sodium":{
            "name":"Sodium",
            "amount":230.675,
            "unit":"mg",
            "displayValue":"231",
            "percentDailyValue":"9",
            "hasCompleteData":true
         },
         "carbohydrates":{
            "name":"Carbohydrates",
            "amount":13.72868,
            "unit":"g",
            "displayValue":"13.7",
            "percentDailyValue":"4",
            "hasCompleteData":true
         },
         "protein":{
            "name":"Protein",
            "amount":5.585375,
            "unit":"g",
            "displayValue":"5.6",
            "percentDailyValue":"11",
            "hasCompleteData":true
         },
         "folate":{
            "name":"Folate",
            "amount":26.44063,
            "unit":"mcg",
            "displayValue":"26",
            "percentDailyValue":"15",
            "hasCompleteData":false
         },
         "magnesium":{
            "name":"Magnesium",
            "amount":45.50687,
            "unit":"mg",
            "displayValue":"46",
            "percentDailyValue":"16",
            "hasCompleteData":true
         },
         "vitaminB6":{
            "name":"Vitamin B6",
            "amount":0.1924969,
            "unit":"mg",
            "displayValue":"\u003c 1",
            "percentDailyValue":"12",
            "hasCompleteData":false
         },
         "niacin":{
            "name":"Niacin Equivalents",
            "amount":3.141356,
            "unit":"mg",
            "displayValue":"3",
            "percentDailyValue":"24",
            "hasCompleteData":false
         },
         "thiamin":{
            "name":"Thiamin",
            "amount":0.1364769,
            "unit":"mg",
            "displayValue":"\u003c 1",
            "percentDailyValue":"14",
            "hasCompleteData":false
         },
         "iron":{
            "name":"Iron",
            "amount":1.383094,
            "unit":"mg",
            "displayValue":"1",
            "percentDailyValue":"14",
            "hasCompleteData":false
         },
         "calcium":{
            "name":"Calcium",
            "amount":128.255,
            "unit":"mg",
            "displayValue":"128",
            "percentDailyValue":"16",
            "hasCompleteData":true
         },
         "vitaminC":{
            "name":"Vitamin C",
            "amount":3.8365,
            "unit":"mg",
            "displayValue":"4",
            "percentDailyValue":"6",
            "hasCompleteData":false
         },
         "vitaminA":{
            "name":"Vitamin A - IU",
            "amount":204.8056,
            "unit":"IU",
            "displayValue":"205",
            "percentDailyValue":"4",
            "hasCompleteData":true
         },
         "sugars":{
            "name":"Sugars",
            "amount":0.3226938,
            "unit":"g",
            "displayValue":"0.3",
            "percentDailyValue":"0",
            "hasCompleteData":false
         },
         "potassium":{
            "name":"Potassium",
            "amount":250.8313,
            "unit":"mg",
            "displayValue":"251",
            "percentDailyValue":"7",
            "hasCompleteData":true
         },
         "saturatedFat":{
            "name":"Saturated Fat",
            "amount":3.424623,
            "unit":"g",
            "displayValue":"3.4",
            "percentDailyValue":"17",
            "hasCompleteData":false
         },
         "caloriesFromFat":{
            "name":"Calories from Fat",
            "amount":84.45972,
            "unit":"kcal",
            "displayValue":"84",
            "percentDailyValue":"-",
            "hasCompleteData":true
         },
         "fiber":{
            "name":"Dietary Fiber",
            "amount":0.3825,
            "unit":"g",
            "displayValue":"0.4",
            "percentDailyValue":"2",
            "hasCompleteData":false
         }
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

As one functions of the recommender: we will be using k means clustering and perhaps k nearest neighbours to suggest other recipes of similar ingredients. We will take a master list of all ingredients: use them as dimensions and each recipe will have values of 1 or 0 (contains or does not contain the ingredient). Each recipe will have values of 1 or 0 on each of the column (contains or does not contain the ingredient).

Data Scraping Algorithm:
With scraping, it will use a bunch of threads all inside a thread pool (so as to not overload the allrecipes server) which has all recipe categories predetermined. The scraper goes through the page count of each category to make it simpler to go through and retrieves each recipe asynchronously. After that, it uses channels to communicate with the reviews scraper when a recipe is retrieved, and passes a recipeID so it knows what set of reviews to get next.