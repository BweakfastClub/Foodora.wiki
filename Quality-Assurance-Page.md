# Backend
## Integration tests
### Recipes
\- get all recipes
#### search 
\+ sends recipes for keyword  
\+ sends recipes for caloric value  
\+ sends recipes for keyword and caloric value  
\- sends result for empty value
#### id/:recipeID
\+ sends recipe when recipe is found   
\- sends 404 response when recipe is not found
#### recommend/:recipeID
\- sends 200 response when recommended recipe exist  
\- sends 404 response when recommended recipe does not exist
### Users
#### post (Create User)
\+ sends 400 response when name is not provided  
\+ sends 400 response when password is not provided    
\+ sends 400 response when email is not provided   
\+ sends 409 response for already registered user  
\+ sends 200 response when creates user successfully
#### delete
\+ sends 400 response when password is not provided    
\+ sends 400 response when email is not provided  
\+ sends 200 response when deletes user successfully
#### login
\+ sends 200 response for logging after creating new user  
\+ sends 401 response with incorrect password  
\+ sends 401 response with unregestered user  
\- sends 200 response for existing user
#### likes_recipe
\+ sends 200 response when recipe exist  
\+ sends error response when not logged in  
\+ sends 404 response when recipe doesn't exist
#### unlikes_recipe
\+ sends 200 response when recipe exist  
\+ sends error response when not logged in  
\+ sends 404 response when recipe doesn't exist
#### user_info
\+ sends 200 response when user exist  
\+ sends error response when not logged in  
\+ sends 404 response when user doesn't exist
# Front end
## UI testing
### Setup screen 1
\- shows error when age is a number  
\- shows error when age is letters or fraction   
\- shows error when both vegan and vegeterian  
\- opens setup screen 2 when tap forward button
### Setup screen 2
\- checkmark is disabled when 3 recipes are not selected  
\- enable checkmark when 3 recipes are selected  
\- opens home screen when tap forward button  
\- opens setup screen 1 when tap backward button
### Login Screen
\- shows error when email is blank  
\- shows error when password is blank  
\- shows error when email in invalid  
\- shows error when password is invalid  
\- opens home screen when taps login button  
\- opens register screen when taps register button
### Register Screen
\- shows error when name is blank  
\- shows error when email is blank  
\- shows error when password is blank  
\- shows error when email in invalid  
\- shows error when password is invalid  
\- opens login screen when taps login button  
\- opens home screen when taps sign up button
### Search Screen
\- Shows “You haven’t searched for anything” screen when the search field is empty  
\- Shows “There are no results available” screen when the search field has a query but no results exist
\- Shows results when results to a query do exist
### Navigation bar
\- opens home screen when taps home button  
\- opens search screen when taps search button
\- opens meal plan screen when taps meal plan button
### Home screen
\- opens recipe screen when taps a recipe on home screen  
\- opens user profile screen when taps user button
### Recipe screen
\- "Add to meal plan" button appears when recipe is not added in mealplan  
\- "Remove from meal plan" button appears when recipe is added in mealplan  
\- "Add to meal plan" button changes to "Remove from meal plan" button on tap  
\- "Remove from meal plan" button changes to "Add to meal plan" button on tap