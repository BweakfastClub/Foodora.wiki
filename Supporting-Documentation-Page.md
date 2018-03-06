Indicate where useful documentation is found (wiki, source code, google drive etc.) including (if relevant):

**DB Schemas and File Formats**

The schema is still a work in progress as we explore a happy medium between supporting the recommender system and user interactions. However currently we have three simple tables: user table, recipe table and reviews table. 
User table consists of: email, name, password(salted and hashed), liked recipes, id.
Recipe table consists of: ingredients, title, id, nutrition, servings.
Review table consists of: ratings, id, user id, text review.

**Algorithms**

We will be using information retrieval and ranking algorithms to support searching for recipes. Our algorithms will be able to support wildcard queries and rank the results based on the user's query. 

We will be performing data analytics to find recipes based on user's requirements. It will find recipes that meet user's weight and calorie intake goals and present it to them.