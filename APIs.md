Get Recommended Recipes Based on RecipeID	
* HTTP Method: Get
* URL: /recipes/recommend/<recipeID>
* Response: 
    ```
    {
          "recipes": [
            "recipe_id_1", 
            "recipe_id_2", 
            "recipe_id_3"
          ]
    }
    ```
Login
* HTTP Method: POST
* URL: /users/login
* Body: 
    ```
    {
        "email": "example@email.com",
        "password": "password"
    }
    ```
* Response:
    ```
    {
         "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6Imt5bG9Aa3lsby5jb20iLCJuYW1lIjpudWxsLCJpYXQiOjE1Mzk5NjI0ODB9.QdgsjfFszOzFOl62FuXZu6rb1WAuGBQZm0mhLTG5-Yk"
    }
    ```
Likes Recipe
* HTTP Method: POST
* URL: /users/likes_recipe
* Body: 
    ```
    {
        "recipeId": "123454"
    }
    ```
* Headers:
    ```
    {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6Imt5bG9Aa3lsby5jb20iLCJuYW1lIjpudWxsLCJpYXQiOjE1Mzk5NjI0ODB9.QdgsjfFszOzFOl62FuXZu6rb1WAuGBQZm0mhLTG5-Yk"
        "Content-Type": "application/json"
    }
Get User Info
* HTTP Method: GET
* URL: /users/user_info
* Response: 
```
    {
        "email": "example@email.com",
        "name": "person",
        "likedRecipes": [
            "123454",
            "1234154"
        ],
        "foodAllergies": [
            "Peanuts"
        ],
        "mealPlan": [
            "12823",
            "123492"
        ]
    }
```