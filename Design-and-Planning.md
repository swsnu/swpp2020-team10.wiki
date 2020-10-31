# Design and Planning : FRIDGE

***
## Document Revision History
- Ver 1.0 October 27, 2020 : Initial version
- Ver 1.1 October 31, 2020 : Submission for Sprint II

***

## System Architectures 
### Database Models
![ER DIAGRAM](https://github.com/swsnu/swpp2020-team10/blob/master/img/ERDiagram.png)
#### User
- id: AutoField
- username: CharField
- password: CharField
- email: EmailField
- strict_constraints: (bool[])
- loose_constraints: (double[])
#### FoodInstance
- id: AutoField
- user_id: IntegerField / user: ForeignKey
- food_id: IntegerField / food: ForeignKey
- name: CharField (optional)
- quantity: IntegerField
- expiry_date: DateField
- nutrition_facts: (int[])
- calorie
#### Food
- id: AutoField
- name: CharField
- nutrition: (JSONField)
- tag: (JSONField)
- unit: CharField
#### Recipe
- id: AutoField
- title: CharField
- content: TextField
- rating: FloatField / DecimalField
- count_ratings: IntegerField
- ingredients: (JSONField)
- cooking_time : IntegerField
- tag: (JSONField)
- serving: IntegerField
#### Review
- id: AutoField
- recipe_id: IntegerField / recipe: ForeignKey
- user_id: IntegerField / user: ForeignKey
- title: CharField
- content: TextField
- likes: IntegerField
- reports: IntegerField
#### Comment
- id: AutoField
- review_id: IntegerField / review: ForeignKey
- user_id: IntegerField / user: ForeignKey
- content: CharField
- likes: IntegerField
- reports: IntegerField

***

### Views 
![](https://github.com/swsnu/swpp2020-team10/blob/master/img/View.svg)
#### 1. Index Page `/`
- Get today’s recipe recommendation
- Navigate to myFridge page / settings page (which is only able when logged in)
- Navigate to login page 
- Log out 
#### 2. Sign up Page `/signup`
- Sign up new user 
- Get ID, Username, Password from user input
- Check duplicates, create account
- (Maybe) Captcha, email verification, etc (Security)
#### 3. Login Page `/login`
- Get ID, Password from user input
- Check validity, login 
- Redirect to signup page on login
#### 4. Setting Page `/settings/:user_id`
- Change settings for recommendation
- Change username


### Axios Design



***
## Frontend Design Specifications
### Components
#### Foods
- editFoodButton: button
- deleteFoodButton: button
- searchRecipeButton: button
- foodNameInput: input → Name of FoodInstance
- foodTypeInput: input → Food of FoodInstance
- expiryDateInput: input
- calorieInput: input
- quantityInput: input
#### ConstraintSettings
- low/mid/highConstraintButton : button → only one of 3 should be activated, which indicates how strong the constraint should be enforced
- activateConstraintButton : button → activates strict constraints
### Containers
#### Index 
- todayRecommendationbutton : button - recommends today’s recipe
- myFridgeButton : button - redirect to my Fridge page
- searchRecipeInput : input - string input of keyword to search
- searchRecipebutton : button - redirect to search results page 
- settingsButton : button - redirect to setting page
- loginButton : button - redirect to login page
- logoutButton: button - calls logout method
#### Settings
- list of ConstraintSettings
- logoutButton : button
- changeUsername : input
- changeUsernameButton : button
#### LoginPage
- idInput : input
- passwordInput : input
- loginConfirmButton : button
#### MyFridge
- logoutButton: button
- addFoodButton: button
- clearFridgeButton: button
- list of Foods

### ActionCreators
- onLogin() : Call backend login API
- onLogout() : Call backend logout API
- checkLogin() : Check if current user is logged in 
- recommendRecipe() : Recommend a recipe by machine learning, returns Recipe object. 
- getSearchResult() : Fetch all search results 
- changeSetting() : Save changed settings
- getUserFoodInstance(): Fetch all FoodInstance objects with correspnding user id
- getFoodInstance(): Fetch corresponding FoodInstance from backend DB
- postFoodInstance(): Post a FoodInstance to backend DB
- editFoodInstance(): Put corresponding FoodInstance to backend DB
- deleteFoodInstance(): Delete corresponding FoodInstance from backend DB
- clearFoodInstance(): Delete all FoodInstances with corresponding user id from backend DB
- getFood(): Fetch searched Food object
- postFood(): Post Food object to backend DB(Not for users)
- editFood(): Put corresponding Food object to backend DB(Not for users)
- deleteFood(): Delete corresponding Food object from backend DB(Not for users)
- getRecipeInfo(): Fetch specified recipe object
- getReviewList(): 
- getReview(): 
- postReview(): 
- putReview(): 
- deleteReview(): 
- getCommentList(): 
- getComment(): 
- postComment(): 
- putComment(): 
- deleteComment(): 

***
## Backend Design : RESTful API
| API                                          	| GET                              	| POST                               	| PUT                    	| DELETE                   	|
|----------------------------------------------	|----------------------------------	|------------------------------------	|------------------------	|--------------------------	|
| api/signup                                   	| X                                	| create new user                    	| X                      	| X                        	|
| api/login                                    	| X                                	| log in                             	| X                      	| X                        	|
| api/logout                                   	| log out                          	| X                                  	| X                      	| X                        	|
| api/user/:user_id                            	| get user info                    	| X                                  	| change user info       	| delete user account      	|
| api/settings/:user_id                        	| get current settings             	| X                                  	| edit setting]          	| X                        	|
| api/recipe/:recipe_id                        	| get recipe info                  	| X                                  	| X (*)                  	| X (*)                    	|
| api/recipe/:recipe_id/review                 	| get reviews of specified recipe  	| create review on specified recipe  	| X                      	| X                        	|
| api/review/:review_id                        	| get review                       	| X                                  	| edit specified review  	| delete specified review  	|
| api/review/:review_id/like (*)               	| X                                	| X                                  	|                        	|                          	|
| api/review/:review_id/comment (*)            	| get comments of specified review 	| create comment on specified review 	| X                      	| X                        	|
| api/comment/:comment_id                      	| get comment                      	| X                                  	| edit specified comment 	| delete specified comment 	|
| api/fridge/:user_id                          	| get FoodInstance(s)              	| create new FoodInstance            	| editFoodInstance info  	| delete FoodInstance(s)   	|
| api/food (admin required for all except GET) 	| get food info                    	| create new food                    	| edit food info         	| delete food              	|

***
## Implementation Plan

***
## Testing Plan