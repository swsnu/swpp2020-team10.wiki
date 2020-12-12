# Design and Planning : FRIDGE

***
## Document Revision History
- Ver 1.0 October 27, 2020 : Initial version
- Ver 1.1 October 31, 2020 : Submission for Sprint II
- Ver 1.2 November 14, 2020 : Submission for Sprint III
- Ver 1.3 November 28, 2020 : Submission for Sprint IV
- Ver 1.4 December 12, 2020 : Submission for Sprint V

***
## System Architectures 
#### ChangeLog (Ver 1.2)
- Change name `FoodInstance` to `FridgeItem`. Everything below (Functions, classes, etc) must be changed.
- Tag of `Food` and `Recipe` will be list of strings instead of JSON.
#### ChangeLog (Ver 1.3)
- Review, comment now has DateTimeField `time_posted`.
- Search setting model is added. Due to change of recommendation / search feature design, user-constrains are deleted.
- We will significantly change Food model during next sprint, to fit how raw data we have are formatted.
#### ChangeLog (Ver 1.4)
- Ingredient and IngredientIncidence are added. This is to replace the previous Food model.
- RatingProfile, ReviewProfile, CommentProfile are added.
- Preference, LabelPreference, IngredientPreference are added. These are for recipe recommendation.
- image field containing the url of the image is added to Recipe.
### Database Models
![ER DIAGRAM](https://github.com/swsnu/swpp2020-team10/blob/master/img/ERDiagram.svg)
#### User
- id: AutoField
- username: CharField
- password: CharField
- email: EmailField
#### SearchSetting
- user_id : IntegerField / user : OneToOneField
- diet_labels : ArrayField
- health_label : ArrayField
- calories : IntegerField
- cooking_time : IntegerField
- rating : FloatField
#### Ingredient
- id: AutoField
- name: CharField
- image: TextField
#### FridgeItem
- id: AutoField
- user_id: IntegerField / user: ForeignKey
- ingredient_id: IntegerField / ingredient: ForeignKey
- name: CharField (optional)
- quantity: IntegerField
- unit: CharField
- expiry_date: DateTimeField
#### Recipe
- id: AutoField
- title: CharField
- ingredient_lines: ArrayField
- content: TextField
- image: TextField
- rating: FloatField / DecimalField
- count_ratings: IntegerField
- diet_labels: ArrayField
- health_labels: ArrayField
- calories: IntegerField
- cooking_time : IntegerField
- serving: IntegerField
#### IngredientIncidence
- id: AutoField
- ingredient_id: IntegerField / ingredient: ForeignKey
- recipe_id: IntegerField / recipe: ForeignKey
- quantity: IntegerField
- unit: CharField
#### Review
- id: AutoField
- recipe_id: IntegerField / recipe: ForeignKey
- user_id: IntegerField / user: ForeignKey
- author_name: CharField
- title: CharField
- image_url: TextField
- content: TextField
- likes: IntegerField
- dislikes: IntegerField
- reports: IntegerField
- time_posted : DateTimeField
#### Comment
- id: AutoField
- review_id: IntegerField / review: ForeignKey
- user_id: IntegerField / user: ForeignKey
- content: CharField
- likes: IntegerField
- dislikes: IntegerField
- reports: IntegerField
- time_posted : DateTimeField
#### RecipeProfile
- id: AutoField
- user_id: IntegerField / user: ForeignKey
- recipe_id: IntegerField / recipe: ForeignKey
- rating: FloatField
#### ReviewProfile
- id: AutoField
- user_id: IntegerField / user: ForeignKey
- review_id: IntegerField / review: ForeignKey
- likes: IntegerField
- dislikes: IntegerField
- reports: IntegerField
#### CommentProfile
- id: AutoField
- user_id: IntegerField / user: ForeignKey
- comment_id: IntegerField / comment: ForeignKey
- likes: IntegerField
- dislikes: IntegerField
- reports: IntegerField
#### Preference
- id: AutoField
- user_id: IntegerField / user: ForeignKey
- label_norm: FloatField
- ingredient_norm: FloatField
#### LabelPreference
- id: AutoField
- user_id: IntegerField / user: ForeignKey
- name: CharField
- score: FloatField
#### IngredientPreference
- id: AutoField
- user_id: IntegerField / user: ForeignKey
- name: CharField
- score: FloatField

***
### Views
**`UI has gone through significant changes, such as usage of semanticUI-Tab instead of separate tab pages. This sketch will later be replaced by actual screenshot of our UI pages.`** 
![](https://github.com/swsnu/swpp2020-team10/blob/master/img/View.svg)

**Changelog (Ver 1.3)** : Notification will be displayed on index page-bulletin board. Notification will consist of recent(48h) comments to reviews one wrote and fridge items with expiry date less than 48h left.
**Changelog (Ver 1.4)** : Setting page is removed.
TODO: brief explanation about recommendation

#### Index page
- url: ‘/’
- Main page
- Get today’s recipe recommendation
- Show recent notifications
- navigate to myFridge page / settings page (which is possible only when logged in)
- navigate to login page
- sign out
- Bulletin board
#### Recommendation
- Show today's recipe recommendation based on user's preferences
#### Notification
- Show recent notifications
#### Sign in page
- url: ‘/signin’
- Get username and password from user input
- Check validity upon clicking the sign in button, and redirect to index page
- Link to sign up page
#### Sign up page
- url: ‘/signup’
- Get username, password, email from user input
- Check duplicates, create account, and redirect to index page
#### My Fridge page
- url: ‘/fridge’
- Manage FridgeItem’s
  - Get FridgeItems with user’s id
  - Add FridgeItem if Add Food button clicked
  - Clear all FridgeItems with user’s id if Clear Fridge button clicked
- Navigate to Recipe Search page if Search Recipe button clicked
- Navigate to Food detail page if FridgeItem button clicked (Overlay Food detail page)
- Navigate to Login page if Log Out button clicked
- Navigate to Settings page if Settings button clicked
#### Food create page
- Add FridgeItem
  - Get infos about fridge item
  - Add FridgeItem if Add button is clicked
- Navigate to My Fridge page if back button clicked
#### Food detail page
- Show details of selected FridgeItem(name, food, nutrition facts, quantity, expiry date)
- Manage FridgeItem
  - Get corresponding FridgeItem
  - Edit FridgeItem if Edit button for corresponding FridgeItem is clicked
  - Delete FridgeItem if Delete button for corresponding FridgeItem is clicked
- Navigate to My Fridge page if back button clicked
#### Recipe detail page
- url: ‘/recipe/:recipe_id’
- Show details of selected recipe (title, image, ingredients, serving, time, howto, rating)
- Show review headerlines (title, author, likes/dislikes) for the recipe
- Get rating as user input
- navigate to Review Detail page of selected review if review title clicked
- navigate to My Fridge page if MyFridge button clicked
- navigate to Review Editor page if Write button clicked
#### Review detail page
- url: ‘/review/:review_id’
- Show details of selected review (title, image, content, likes/dislikes, reports)
- Increment likes if Like button clicked (and never clicked before)
- Increment dislikes if Dislike button clicked (and never clicked before)
- Increment reports if Report button clicked (and never clicked before)
- navigate to Review Editor page with current content if Edit button clicked (only visible to the author)
- delete current review and navigate to Recipe Detail page if Delete button clicked (only visible to the author)
- navigate to Recipe Detail page if Back button clicked
- Manage comment
  - Get comment content as user input
  - Add comment if Write button clicked
  - Move cursor to input textarea with selected comment content if Edit button clicked (only visible to the author)
    - Update comment if Write button clicked
  - Delete comment if Delete button clicked (only visible to the author)
  - Increment likes if Like button clicked (and never clicked before)
  - Increment dislikes if Dislike button clicked (and never clicked before)
  - Increment reports if Report button clicked (and never clicked before)
#### Review Editor page
- url: ‘/recipe/:review_id/create-review’ or ‘/review/:review_id/edit’
- Get food image, review title, review content as user input
- Fill image, title, content input with selected review if editing
- Show editing screen (with inputs) if Write tab clicked
- Show preview screen (with inputs) if Preview tab clicked
- Save current work and navigate to Recipe Detail page if Submit button clicked
#### Recipe search page
- url: ‘/search/:q’
- Search recipes by keywords
  - Show list of relevant recipes dynamically according to search input
  - Each list item contains recipe title, image, tags, and rating
  - Each list item also contains list of unavailable ingredients when ‘check availability from My Fridge’ is set in the filter results tab
  - Link to recipe detail page (for each list item)
- ‘Sort by’ options
  - Relevance (default)
  - Rating
  - Cooking time
  - …
- Filter preferences tab
  - Expands upon clicking the filter preferences button
  - ‘Check availability from My Fridge’ checkbox
    - Recipes where most ingredients are available from My Fridge appear first in the list
    - Unavailable ingredients are shown along with each list items
  - Range sliders followed by number inputs (optional) representing filter criteria
    - Maximum cooking time
    - Maximum calorie intake
    - Minimum and maximum servings
    - …
    - Each slider has enable/disable checkbox
  - Input lists (2) of tags
    - Tags are separated by spaces
    - Inclusion list indicates that the results containing the tags should take higher priority
    - Exclusion list indicates that the results containing the tags should be excluded
  - ‘Save preferences’ button
    - Enabled only if the user is signed in
    - Saves the filtering options to user settings
- Link to My Fridge page
- Link to settings page
  - Redirect to sign in page if the user is unauthorized


### Axios Design
![](https://github.com/swsnu/swpp2020-team10/blob/master/img/controller.svg)


***
## Frontend Design Specifications
### Components
![FrontEndTable](https://github.com/swsnu/swpp2020-team10/blob/master/img/frontEndTable.svg)
#### Food
- editFoodButton: button
#### FoodDetail
- deleteFoodButton: button
- confirmEditButton: button
- backButton: button
- foodNameInput: input - ‘name’ of FridgeItem
- foodTypeInput: input - ‘food’ of FridgeItem
- expiryDateInput: input
- NutritionInput: input
- NutritionTypeInput: input - one for each nutrition type
#### Settings
- list of ConstraintSettings
- logoutButton: button
- changeUsername: input
- changeUsernameButton: button
- changeEmail: input
- changeEmailButton: button
#### ConstraintSettings
- constraintInput: Input (radio) - indicates how strong the constraint should be enforced
- activateConstraintButton: button - activates strict constraints
#### Index
- todayRecommendationButton: button - recommends today’s recipe
- myFridgeButton: button - redirect to my Fridge page
- searchRecipeInput: input - string input of keyword to search
- searchRecipeButton: button - redirect to recipe search page 
- settingsButton: button - redirect to setting page
- signInButton: button - redirect to sign in page
- signUpButton: button - redirect to sign up page
- signOutButton: button - calls sign out method
- onClickMyFridgeButton()
- onClickSearchRecipeButton()
- onClickSettingsButton()
- onClickSignUpButton()
- onClickSignInButton()
- onClickSignOutButton()
#### SignInPage
- usernameInput: input
- passwordInput: input
- signInConfirmButton: button
- onChangeUsernameInput()
- onChangePasswordInput()
- onClickSignInConfirmButton()
#### SignUpPage
- usernameInput: input
- passwordInput: input
- emailInput: input
- signUpConfirmButton: button
- onChangeUsernameInput()
- onChangePasswordInput()
- onClickSignUpConfirmButton()
#### MyFridge
- signOutButton: button - calls sign out method
- addFoodButton: button - add FridgeItem with input provided by user
- clearFridgeButton: button - delete all FridgeItems of user
- FridgeItemButton: button - redirect to food detail page
- searchRecipeButton: button
- foodNameInput: input - ‘name’ of FridgeItem
- foodTypeInput: input - ‘food‘ of FridgeItem
- expiryDateInput: input
- NutritionInput: input
- NutritionTypeInput: input - one for each nutrition type
- onClickSearchRecipeButton()
#### RecipeDetail
- recipeImage: image
- ratingInput: select (options: 1 to 5)
- myfridgeButton: button - redirect to MyFridge page
- writeButton: button - redirect to Review Editor page
- reviewTitle: a - link (content: the review title) to the corresponding review detail page
- onChangeRatingInput()
- onClickMyFridgeButton()
- onClickReviewTitle()
- onClickWriteButton()
#### ReviewDetail
- editReviewButton: button
- deleteReviewButton: button
- backButton: button
- likeReviewButton: button
- dislikeReviewButton: button
- reportReviewButton: button
- newCommentInput: input
- editCommentInput: input - comment content text changed to this input with value on edit button clicked
- writeCommentButton: button
- editCommentButton: button
- editCommentConfirmButton: button
- editCommentCancelButton: button
- deleteCommentButton: button
- likeCommentButton: button
- dislikeCommentButton: button
- reportCommentButton: button
- onClickEditReviewButton()
- onClickDeleteReviewButton()
- onClickBackButton()
- onClickLikeReviewButton()
- onClickDislikeReviewButton()
- onClickReportReviewButton()
- onClickWriteCommentButton()
- onClickEditCommentButton()
- onClickEditCommentConfirmButton()
- onClickEditCommentCancelButton()
- onClickDeleteCommentButton()
- onClickLikeCommentButton()
- onClickDislikeCommentButton()
- onClickReportCommentButton()
- onChangeNewCommentInput()
- onChangeEditCommentInput()
#### ReviewEditor
- titleInput: input
- contentInput: input
- imageInput: input - type: file
- writeTabButton: button - show input forms above
- previewTabButton: button - show preview of current review
- submitButton: button
- cancelButton: button
- onClickWriteTabButton()
- onClickPreviewTabButton()
- onClickSubmitButton()
- onClickCancelButton()
- onChangeTitleInput()
- onChangeContentInput()
- onChangeImageInput()
#### RecipeSearch
- searchInput: input
- recipeTitle: a - link (content: the recipe title) to the corresponding recipe detail page
- sortOptions: select - sorting criterion
- showFilterTabButton: button - toggles filter preferences tab
- onChangeSearchInput() - updates search input string on change
- onClickShowFilterTabButton()
#### SearchFilterTab
- enableFridge: input (checkbox) - toggles ‘check availability from My Fridge’ feature
- includeTagsInput: input - list of desired tags
- excludeTagsInput: input - list of unwanted tags
- savePreferencesButton: button
- onEnableFridge()
- onChangeIncludeTagsInput()
- onChangeExcludeTagsInput()
- onClickSavePreferencesButton()
### Action creators
#### User
- onLogin() - Call backend login API
- onLogout() - Call backend logout API
- checkLogin() - Check if current user is logged in 
- recommendRecipe() - Recommend a recipe by machine learning, returns Recipe object. 
- changeSetting() - Save changed settings
- changeUsername() - Changes username field
- changeEmail() - Changes email field
#### Food
- getUserFridgeItem() - Fetch all FridgeItem objects with corresponding user id
- getFridgeItem() - Fetch corresponding FridgeItem from backend DB
- postFridgeItem() - Post a FridgeItem to backend DB
- editFridgeItem() - Put corresponding FridgeItem to backend DB
- deleteFridgeItem() - Delete corresponding FridgeItem from backend DB
- clearFridgeItem() - Delete all FridgeItems with corresponding user id from backend DB
- getFood() - Fetch searched Food object
- postFood() - Post Food object to backend DB (Not for users)
- editFood() - Put corresponding Food object to backend DB (Not for users)
- deleteFood() - Delete corresponding Food object from backend DB (Not for users)
#### Recipe
- fetchRecipes() - fetch all recipes
- selectRecipeById() - return a recipe with given id
- addRecipeRatingById() - add the rating to a recipe with given id
- getSearchResult() - returns sorted subset of recipes given search input
- filterSearchResult() - returns filtered search result
#### Review
- getReviewList() - Fetch all reviews of specified recipe
- getReview() - Fetch corresponding review
- postReview() - Post Review object
- editReview() - Put Review object
- deleteReview() - Delete Review object
- likeReview() - Increment like count of specified review (if not liked before)
- dislikeReview() - Increment dislike count of specified review (if not disliked before)
- reportReview() - Increment report count of specified review (if not reported before)
#### Comment
- getCommentList() - Fetch all comments of specified review
- getComment() - Fetch corresponding comment
- postComment() - Post Comment object
- editComment() - Put Comment object
- deleteComment() - Delete Comment object
- likeComment() - Increment like count of specified review (if not liked before)
- dislikeComment() - Increment dislike count of specified review (if not disliked before)
- reportComment() - Increment report count of specified review (if not reported before)
### Relation
![](https://github.com/swsnu/swpp2020-team10/blob/master/img/componentRelations.svg)

***
## Backend Design : RESTful API
**Changelog(ver 1.2)** : We will not implement user delete.  
**Changelog(ver 1.3)** : `/api/user/notification/` is added. This handles notification.  
Search API `/api/search/:search_input/` is implemented
**Changelog(ver 1.4)** : user specific APIs are divided into `/api/user/status/`, `/api/user/profile` and `/api/user/setting/`.
Recommendation API `/api/recommendation/` and `/api/recommendation/reaction/` are implemented
| Model   	| API                                            	| GET                              	| POST                               	| PUT                    	| DELETE                   	|
|---------	|------------------------------------------------	|----------------------------------	|------------------------------------	|------------------------	|--------------------------	|
| User    	| /api/user/signup/                               | X                                	| create new user                    	| X                      	| X                        	|
|         	| /api/user/signin/                               | X                                	| sign in                            	| X                      	| X                        	|
|         	| /api/user/signout/                              | sign out                         	| X                                  	| X                      	| X                        	|
|         	| /api/user/status/                            	  | get auth status                  	| X                                  	| X                      	| X                         |
|         	| /api/user/profile/                            	| get user profile                 	| X                                  	| change password       	| X                         |
|         	| /api/user/setting/                            	| get search setting               	| X                                  	| change search setting  	| X                         |
|         	| /api/user/:user_id/notification/                | get notification                  | X                                 	| X                      	| X                        	|
| Recipe  	| /api/recipe/                                   	| fetch all recipes                	| X                                  	| X                      	| X                        	|
|         	| /api/recipe/:recipe_id/                        	| get recipe by id                 	| X                                  	| change recipe rating   	| X                        	|
| Review  	| /api/recipe/:recipe_id/review/                 	| get reviews of specified recipe  	| create review on specified recipe  	| X                      	| X                        	|
|         	| /api/review/:review_id/                        	| get review                       	| X                                  	| edit specified review  	| delete specified review  	|
|         	| /api/review/:review_id/reaction/               	| X                                	| X                                  	| like / dislike, report 	| X                        	|
| Comment 	| /api/review/:review_id/comment/                	| get comments of specified review 	| create comment on specified review 	| X                      	| X                        	|
|         	| /api/comment/:comment_id/                      	| get comment                      	| X                                  	| edit specified comment 	| delete specified comment 	|
|         	| /api/comment/:comment_id/reaction/             	| X                                	| X                                  	| like / dislike, report 	| X                        	|
| Food    	| /api/fridge/:user_id/user/                     	| get FridgeItem(s)               	| create new FridgeItem            	  | X                      	| delete all FridgeItems   	|
|         	| /api/fridge/item/:fridgeItem_id/             	  | get FridgeItem                  	| X                                  	| editFridgeItem info  	  | delete FridgeItem(s)   	  |
| Search    | /api/search/             	                      | get search results                | X                                  	| X  	                    | X   	                    | 
| Recommendation | /api/recommendation/             	        | get recipe recommendation         | X                                  	| X  	                    | X   	                    | 
|           | /api/recommendation/reaction/             	    | X                                 | make preference on recommendation  	| X  	                    | X   	                    | 
***
## Implementation Plan
**Changelog (ver 1.2)** : Due to mid-presentation, schedule has been changed. Review detail and Editor will be completed by sprint 4, but frontend and UI is done during sprint 3  
**Changelog (ver 1.3)** : Recommendation were originally planned to be done during sprint 5 and last update was a mistake.
|              Feature              	| Difficulty(1~10) 	| Estimated Time (Days) 	| Implement in 	|
|:---------------------------------:	|:----------------:	|:---------------------:	|:------------:	|
| Sign up                           	| 3                	| 1                     	| Sprint 3     	|
| Sign in / Sign out                	| 3                	| 1                     	| Sprint 3     	|
| Food List                         	| 2                	| 1                     	| Sprint 3     	|
| Food Component & Food Detail page 	| 5                	| 3                     	| Sprint 3     	|
| My Fridge page                    	| 4                	| 2                     	| Sprint 3     	|
| Index Page                        	| 2                	| 1                     	| Sprint 3     	|
| Bulletin Board                    	| 4                	| 2                     	| Sprint 4     	|
| User Setting Page                 	| 6                	| 5                     	| Sprint 4     	|
| Recipe Search Page                	| 7                	| 4                     	| Sprint 4     	|
| Recipe Detail Page                	| 3                	| 1                     	| Sprint 3     	|
| Review Detail Page                	| 3                	| 1                     	| Sprint 4     	|
| Review Editor Page                	| 2                	| 1                     	| Sprint 4     	|
| Recipe Recommendation             	| 10               	| 10+                   	| Sprint 5     	|
***
## Testing Plan
#### Unit Test
Every unit will be tested with appropriate unit tests, as follows.
- React, Redux Frontend
  - Use Jest to test React/Redux
- Django Backend
  - Use Python unit test framework

#### Functional Test
Every unit will be tested with appropriate unit tests, as follows.
- React, Redux Frontend
  - Use Jest / Enzyme. Each feature will be tested based on user story
  - Backend will be mocked
- Django Backend
  - Use django builtin test library
#### Integration Test
- User stories [link] will be covered
- Travis CI will be used


#### Misc
- ESLint, PyLint will be used for coding
- [Naming conventions](https://github.com/swsnu/swpp2020-team10/issues/6)