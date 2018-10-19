# Backend
## Integration tests
### Recipes
\- get all recipes
#### search 
\+ for keyword  
\+ for caloric value  
\+ for keyword and caloric value  
\+ for empty value
#### id/:recipeID
\+ recipe is found   
\- recipe is not found
#### recommend/:recipeID
\- recommended recipe exist  
\- recommended recipe does not exist
### Users
#### post (Create User)
\+ requires name  
\+ requires password  
\+ requires email  
\+ fails for already registered user  
\+ creates user successfully
#### delete
\+ requires email   
\+ requires password  
\+ delete user successfully
#### login
\+ successful after creating new user  
\+ fails with incorrect password  
\+ fails with unregestered user  
\- successful for existing user
#### likes_recipe
\+ recipe exist  
\+ when not logged in  
\+ recipe doesn't exist
#### unlikes_recipe
\+ recipe exist  
\+ when not logged in  
\- recipe doesn't exist
#### user_info
\- user exists  
\- user doesn't exist  
\+ when not logged in

# Front end
## UI testing
### Setup screen 1
\- error when age is a number  
\- error when age is letters or fraction   
\- error when both vegan and vegeterian  
\- opens setup screen 2 when age and allergies are right
### Setup screen 2
\- checkmark is disbaled when 3 recipes are not selected  
\- enable checkmark when 3 recipes are selected  
\- opens home screen
### Login Screen
\- error when email is blank  
\- error when password is blank  
\- error when email in invalid  
\- error when password is invalid  
\- opens home screen
### Register Screen
\- error when name is blank  
\- error when email is blank  
\- error when password is blank  
\- error when email in invalid  
\- error when password is invalid  
\- opens setup screen 1
### Search Screen
\- Shows “You haven’t searched for anything” screen when the search field is empty  
\- Shows “There are no results available” screen when the search field has a query but no results exist
\- Shows results when results to a query do exist