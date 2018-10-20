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
# Backend
## Integration tests
| Tests         |    Number     | 
| ------------- |:-------------:| 
| Implemented test case     | 28 |
| To be implemented test cases      | 6     | 
| Passing test cases | 28      | 
| Failing test cases | 0      |
### Recipes
- [ ] get all recipes
#### search 
- [x] sends recipes for keyword  
- [x] sends recipes for caloric value  
- [x] sends recipes for keyword and caloric value  
- [ ] sends result for empty value
#### id/:recipeID
- [x] sends recipe when recipe is found   
- [ ] sends 404 response when recipe is not found
#### recommend/:recipeID
- [ ] sends 200 response when recommended recipe exist  
- [ ] sends 404 response when recommended recipe does not exist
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
## Unit tests
| Tests         |    Number     | 
| ------------- |:-------------:| 
| Implemented test case     | 0 |
| To be implemented test cases      | 22     | 
| Passing test cases | 0      | 
| Failing test cases | 0      |
### Recipe Controller
- [ ] sends 404 response when recipeID is not provided for selecting recipe
### User Controller
- [ ] sends 404 response when name is not provided for registeration  
- [ ] sends 404 response when email is not provided for registeration
- [ ] sends 404 response when password is not provided for registeration  
- [ ] sends 409 response when email that already exists is provided for registeration  
- [ ] sends 404 response when email is not provided for deleting user  
- [ ] sends 404 response when password is not provided for deleting user  
- [ ] sends 404 response when email is not provided for logging in  
- [ ] sends 404 response when password is not provided for logging in  
### User Model
- [ ] selectAllUsers get all users  
- [ ] selectAllUsers gives error when client is invalid  
- [ ] selectAllUsers gives error when connect is invalid  
- [ ] deleteUser deletes user  
- [ ] deleteUser gives error when email is invalid 
- [ ] deleteUser gives error when client is invalid  
- [ ] deleteUser gives error when connect is invalid  
- [ ] storeUser stores user  
- [ ] storeUser gives error when email is invalid 
- [ ] storeUser gives error when name is invalid 
- [ ] storeUser gives error when password is invalid 
- [ ] storeUser gives error when client is invalid  
- [ ] storeUser gives error when connect is invalid 
# Frontend
## UI testing
| Tests         |    Number     | 
| ------------- |:-------------:| 
| Implemented test case     | 0 |
| To be implemented test cases      | 37    | 
| Passing test cases | 0    | 
| Failing test cases | 0      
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