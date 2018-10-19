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
#### /post (Create User)
\+ requires name  
\+ requires password  
\+ requires email  
\+ fails for already registered user  
\+ creates user successfully
#### /delete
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
