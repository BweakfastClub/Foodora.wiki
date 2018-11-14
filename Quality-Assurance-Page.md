# Test Stasus
![](https://scontent-yyz1-1.xx.fbcdn.net/v/t1.15752-9/44399606_263171471280974_5583720852194590720_n.png?_nc_cat=101&_nc_ht=scontent-yyz1-1.xx&oh=dbd441caf3d50b13ef68beed06691432&oe=5C4D123E)

| Tests         |    Number     | 
| ------------- |:-------------:| 
| Total Implemented test case     | 28 |
| Total To be implemented test cases      | 65     | 
| Total Passing test cases | 28      | 
| Total Failing test cases | 0      |
| Total bugs fixed | 4      |
| Total bugs to be fixed | 0      |
# Bugs status
|	| Low Priority	| Medium Priority	| High Priority	| Resolved |  
| ------------- |:-------------:| ------------- |:-------------:| ------------- |  
| Milestone 3	| 0	| 1	| 1	| 2 |  
| Alpha Release	| 1	| 0	| 2	| 3 |  
| Beta Release(planned)	| 2	| 1	| 0	| 3 |   
# Backend
## Integration tests
| Tests         |    Number     | 
| ------------- |:-------------:| 
| Implemented test case     | 51 |
| To be implemented test cases      | 5     | 
### Recipes
- [ ] get all recipes
#### search 
- [x] sends recipes for keyword  
- [x] sends recipes for caloric value  
- [x] sends recipes for keyword and caloric value  
- [ ] sends result for empty value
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
- [x] sends 200 response for logging after creating new user  
- [x] sends 401 response with incorrect password  
- [x] sends 401 response with unregestered user  
- [ ] sends 200 response for existing user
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
| Implemented test case     | 5 |
| To be implemented test cases      | 46   | 
### Recipe Controller
- [ ] sends 404 response when recipeID is not provided for selecting recipe
### User Controller
- [x] sends 400 response when name is not provided for registeration  
- [x] sends 400 response when email is not provided for registeration
- [x] sends 400 response when password is not provided for registeration  
- [x] registeration successful when name, email and password provided
- [ ] sends 409 response when email that already exists is provided for registeration  
- [ ] sends 404 response when email is not provided for deleting user  
- [ ] sends 404 response when password is not provided for deleting user  
- [ ] sends 404 response when email is not provided for logging in  
- [ ] sends 404 response when password is not provided for logging in  
### User Model
- [ ] selectAllUsers get all users   
- [ ] selectAllUsers gives error when collection is invalid  
- [x] countLikedRecipes get counts of liked recipes
- [x] countLikedRecipes gives error when collection is invalid  
- [ ] deleteUser deletes user  
- [ ] deleteUser gives error when email is invalid 
- [ ] deleteUser gives error when collection is invalid  
- [x] storeUser stores user  
- [ ] storeUser gives error when email is not provided 
- [ ] storeUser gives error when name is not provided 
- [ ] storeUser gives error when password is not provided 
- [ ] storeUser gives error when collection is not provided 
- [ ] fetchUserInfo gets user info  
- [ ] fetchUserInfo gives error when email is invalid 
- [ ] fetchUserInfo gives error when collection is invalid  
- [ ] dropUserTable user table gets dropped
- [ ] dropUserTable gives error when collection is invalid  
- [ ] likesRecipes adds recipe to user
- [ ] likesRecipes gives error when email is not provided 
- [ ] likesRecipes gives error when recipeID is not provided 
- [ ] likesRecipes gives error when collection is not provided 
- [ ] unlikesRecipes removes recipe from user
- [ ] unlikesRecipes gives error when email is not provided 
- [ ] unlikesRecipes gives error when recipeID is not provided 
- [ ] unlikesRecipes gives error when collection is not provided 
- [ ] addAllergies adds allergy to user
- [ ] addAllergies gives error when email is not provided 
- [ ] addAllergies gives error when recipeID is not provided 
- [ ] addAllergies gives error when collection is not provided 
- [ ] removeAllergies removes allergy from user
- [ ] removeAllergies gives error when email is not provided 
- [ ] removeAllergies gives error when recipeID is not provided 
- [ ] removeAllergies gives error when collection is not provided 
- [ ] addRecipesToMealPlan adds recipe to user's meal plan
- [ ] addRecipesToMealPlan gives error when email is not provided 
- [ ] addRecipesToMealPlan gives error when recipeID is not provided 
- [ ] addRecipesToMealPlan gives error when collection is not provided 
- [ ] removeRecipesFromMealPlan removes recipe from user's meal plan
- [ ] removeRecipesFromMealPlan gives error when email is not provided 
- [ ] removeRecipesFromMealPlan gives error when recipeID is not provided 
- [ ] removeRecipesFromMealPlan gives error when collection is not provided  
# Frontend
## UI testing
| Tests         |    Number     | 
| ------------- |:-------------:| 
| Implemented test case     | 0 |
| To be implemented test cases      | 37    | 
| Passing test cases | 0    | 
| Failing test cases | 0    |
### Setup screen 1
- [ ] shows error when age is a number  
- [ ] shows error when age is letters or fraction   
- [ ] shows error when both vegan and vegeterian  
- [ ] opens setup screen 2 when tap forward button
### Setup screen 2
- [ ] checkmark is disabled when 3 recipes are not selected  
- [ ] enable checkmark when 3 recipes are selected  
- [ ] opens home screen when tap forward button  
- [ ] opens setup screen 1 when tap backward button
### Login Screen
- [ ] shows error when email is blank  
- [ ] shows error when password is blank  
- [ ] shows error when email in invalid  
- [ ] shows error when password is invalid  
- [ ] opens home screen when taps login button  
- [ ] opens register screen when taps register button
### Register Screen
- [ ] shows error when name is blank  
- [ ] shows error when email is blank  
- [ ] shows error when password is blank  
- [ ] shows error when email in invalid  
- [ ] shows error when password is invalid  
- [ ] opens login screen when taps login button  
- [ ] opens home screen when taps sign up button
### Search Screen
- [ ] Shows “You haven’t searched for anything” screen when the search field is empty  
- [ ] Shows “There are no results available” screen when the search field has a query but no results exist
- [ ] Shows results when results to a query do exist
- [ ] opens recipe screen when taps a recipe on search screen 
### Navigation bar
- [ ] opens home screen when taps home button  
- [ ] opens search screen when taps search button
- [ ] opens meal plan screen when taps meal plan button
### Home screen
- [ ] opens recipe screen when taps a recipe on home screen  
- [ ] opens user profile screen when taps user button
### Recipe screen
- [ ] "Add to meal plan" button appears when recipe is not added in mealplan  
- [ ] "Remove from meal plan" button appears when recipe is added in mealplan  
- [ ] "Add to meal plan" button changes to "Remove from meal plan" button on tap  
- [ ] "Remove from meal plan" button changes to "Add to meal plan" button on tap
### Meal plan screen
- [ ] opens recipe screen when taps a recipe on meal plan screen 
### User profile screen
- [ ] shows correct user information 
- [ ] tap edit button takes to setup screen 1