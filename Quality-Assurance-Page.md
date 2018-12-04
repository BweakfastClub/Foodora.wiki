# Test Status
| Tests         |    Number     | 
| ------------- |:-------------:| 
| Total Implemented test case     | 102 |
| Total number of planned tests      | 125     |
| Total Passing test cases | 101      | 
| Total Failing test cases | 1      |
# Bugs status
|	| Low Priority	| Medium Priority	| High Priority	| Resolved |  
| ------------- |:-------------:| ------------- |:-------------:| ------------- |  
| Milestone 3	| 0	| 1	| 1	| 2 |  
| Alpha Release	| 1	| 0	| 2	| 3 |  
| Beta Release(planned)	| 2	| 1	| 0	| 3 |   
# Backend
Tests are run for every PR before merging in master
## Integration tests
| Tests         |    Number     |
| ------------- |:-------------:|
| Implemented test case by alpha release    | 28 |
| Implemented test case by beta release    | 54 |
| Total number of planned tests      | 56     |
## Status
[[images/integration_test.png]]
### Recipes
- [x] get all recipes
#### search 
- [x] sends recipes for keyword  
- [x] sends recipes for caloric value  
- [x] sends recipes for keyword and caloric value  
- [x] sends result for empty value
#### id/:recipeID
- [x] sends recipe when recipe is found   
- [x] get recipe by Id should return null for non existing recipe (42ms)
- [x] the get recipes by Id should return null for non existing recipe for logged in user (152ms)
- [x] the get recipes endpoint should return a list of all available recipes with user information when token is provi
#### recommend/:recipeID
- [ ] sends 200 response when recommended recipe exist  
- [ ] sends 404 response when recommended recipe does not exist
#### top_recipes
- [x] gets 8 random recipes as suggestion if there are not 8 top liked recipes (58ms)
- [x] gets the top 8 liked recipes (387ms)
#### random
- [x] gets 1 random recipes (73ms)
- [x] gets 10 random recipes
- [x] gets 50 random recipes
### Users
#### post (Create User)
- [x] sends 400 response when name is not provided  
- [x] sends 400 response when password is not provided    
- [x] sends 400 response when email is not provided   
- [x] sends 409 response for already registered user  
- [x] sends 200 response when creates user successfully
#### delete
- [x] sends 400 response when password is not provided    
- [x] sends 400 response when email is not provided  
- [x] sends 200 response when deletes user successfully
#### login
- [x] sends authentication token as response for logging after creating new user  
- [x] sends 401 response with incorrect password  
- [x] sends 401 response with unregestered user  
- [x] sends authentication token as response for existing user
#### likes_recipe
- [x] sends 200 response when recipe exist  
- [x] sends error response when not logged in  
- [x] sends 404 response when recipe doesn't exist
#### unlikes_recipe
- [x] sends 200 response when recipe exist  
- [x] sends error response when not logged in  
- [x] sends 404 response when recipe doesn't exist
#### add_allergies
- [x] sends 200 response when allergy is added  
- [x] sends error response when not logged in  
#### remove_allergies
- [x] sends 200 response when allergy is removed    
- [x] sends error response when not logged in  
#### user_info
- [x] sends 200 response when user exist  
- [x] sends error response when not logged in  
- [x] sends 404 response when user doesn't exist
- [x] changing user info must include correct password
- [x] changes the user name successfully (268ms)
- [x] changes the user password successfully (382ms)
- [x] changes the user password and name successfully (411ms)
- [x] leaves the username and password unchanged if not inclued in request
#### liked_recipes
- [x] likes a recipe successfully (80ms)
- [x] only likes a recipe once (89ms)
- [x] ignores liking invalid recipeIds (44ms)
- [x] ignores liking an invalid recipeId while adding a valid recipeId (76ms)
- [x] unlikes a recipe successfully (114ms)
#### allergies
- [x] add an allergy successfully (61ms)
- [x] only add an allergy once (64ms)
- [x] removes an allergy successfully (62ms)
#### meal_plan
- [x] adds recipes to the breakfast meal plan successfully (73ms)
- [x] adds recipes to the lunch meal plan successfully (84ms)
- [x] adds recipes to the dinner meal plan successfully (93ms)
- [x] adds recipes to the multiple meals successfully (190ms)
- [x] ignores adding invalid recipes to breakfast (180ms)
- [x] ignores adding invalid recipes to lunch (182ms)
- [x] ignores adding invalid recipes to dinner (208ms)
- [x] ignores adding invalid recipes to multiple meals (458ms)
- [x] removes a recipe from breakfast successfully (82ms)
- [x] removes a recipe from lunch successfully (110ms)
- [x] removes a recipe from dinner successfully (117ms)
- [x] removes a recipe from multiple meals successfully (137ms)
- [x] adds recipes to the breakfast meal only once - ignoring the second time adding the same recipe (94ms)
## Unit tests
| Tests         |    Number     |
| ------------- |:-------------:|
| Implemented test case by alpha release    | 0 |
| Implemented test case by beta release    | 32 |
| Total number of planned tests      | 33     |
## Status
[[images/unit_test.png]]
### Recipe Controller
- [ ] sends 404 response when recipeID is not provided for selecting recipe
### User Controller
- [x] calls verify token
- [x] recieves error for invalid token 
- [x] calls store users 
- [x] does not calls store users due to missing password 
- [x] does not calls store users due to missing email
- [x] does not calls store users due to missing name 
- [x] gives error when storing same user 
- [x] gives error when store users fails 
- [x] calls delete users 
- [x] does not calls delete users due to missing password 
- [x] does not calls delete users due to missing email 
- [x] gives error when delete users fails 
- [x] calls login 
- [x] does not calls login users due to missing password 
- [x] does not calls login users due to missing email
- [x] gives error when login users fails 
- [x] calls change users info 
- [x] does not calls change users info due to missing password
- [x] does not calls change users info due to missing name and missing new password 
- [x] gives error when verify token fails
- [x] gives error when authorize users fails 
- [x] gives error when change users info fails 
### User Model
- [x] selectAllUsers get all users 
- [x] countLikedRecipes get counts of liked recipes
- [x] deleteUser deletes user
- [x] storeUser stores user
- [x] fetchUserInfo gets user info
- [x] dropUserTable user table gets dropped
- [x] likesRecipes adds recipe to user
- [x] unlikesRecipes removes recipe from user
- [x] addRecipesToMealPlan adds recipe to user's meal plan
- [x] removeRecipesFromMealPlan removes recipe from user's meal plan
## Load tests
[[images/load_test.png]]
# Frontend
Tests are run before merging in master
## Status
[[images/ui_test.png]]
## UI testing
| Tests         |    Number     |
| ------------- |:-------------:|
| Implemented test case by alpha release    | 0 |
| Implemented test case by beta release    | 16 |
| Total number of planned tests      | 36     |
| Passing test cases     | 15 |
| Failing test cases      | 1    |
### Setup screen 1   
- [x] shows error when both vegan and vegetarian are checked  
- [x] opens setup screen 2 when tap forward button
### Setup screen 2
- [x] shows error when less than 3 recipes are selected  
- [x] opens home screen when the user is successfully setup  
- [x] opens setup screen 1 when the user clicks the back button
### Login Screen
- [x] shows error when email is blank  
- [x] shows error when password is blank  
- [x] shows error when email in invalid  
- [x] shows error when password is invalid  
- [ ] opens home screen when login is successful
- [x] shows toast saying "Invalid username/password combination" when user enters incorrect login info  
- [ ] opens register screen when "Don't have an account? Sign up!" is clicked
### Register Screen
- [ ] shows error when name is blank  
- [ ] shows error when email is blank  
- [ ] shows error when password is blank  
- [ ] shows error when email in invalid  
- [ ] shows error when password is invalid  
- [ ] opens login screen when "Already have an account? Login!" is clicked
- [ ] opens setup screen when user successfully registers
### Search Screen
- [ ] Shows “You haven’t searched for anything” screen when the search field is empty  
- [ ] Shows “There are no results available” screen when the search field has a query but no results exist
- [ ] Shows results when results to a query do exist
- [ ] opens recipe screen when taps a recipe on search screen 
### Navigation bar
- [x] opens home screen when taps home button  
- [x] opens search screen when taps search button
- [x] opens meal plan screen when taps meal plan button
### Home screen
- [ ] opens recipe screen when taps a recipe on home screen  
- [x] opens user profile screen when user taps top-left button and they are logged in
- [x] opens login screen when user taps top-left button and they aren't logged in
- [x] opens settings screen when user taps top-right button and they are logged in
### Recipe screen
- [ ] "Add to meal plan" button appears when recipe is not added in mealplan  
- [ ] "Remove from meal plan" button appears when recipe is added in mealplan  
- [ ] "Add to meal plan" button changes to "Remove from meal plan" button on tap  
- [ ] "Remove from meal plan" button changes to "Add to meal plan" button on tap
### Meal plan screen
- [ ] opens recipe screen when taps a recipe on meal plan screen 
### User profile screen
- [ ] shows correct user information