# Requirements and Specification
F.R.I.D.G.E.  
Requirements and Specification Document  
Version 1.0

## Project Abstract
F.R.I.D.G.E. helps streamline the decision process concerning one’s food choice and management. We aim to offer a recipe database with personalized recommendations for daily meals, based on ingredients at home, user’s preference history, predefined constraints such as calorie limits, etc.

## Revision History
* Rev. 1.0 2020-10-17 - initial version

## Customer
F.R.I.D.G.E. can serve as a general recipe database for anyone who needs to cook for themselves or others. An emphasis is on efficiency; finding the next meal of the day should not take more than 10 seconds even if you are not one of the more creative folks, while the satisfaction is not lost. Users don’t even need to manually search for ingredients and recipes once they maintain their virtual refrigerator.

## Competitive Landscape
Yummly provides personalized recipes and is testing management of individual pantry via Android app. BigOven allows users to share recipes online. Both of them provide shopping services, which enable users to buy additional ingredients needed to make the recommended menu from a local grocery store. Most websites do not keep track of users’ ingredients at hand in detail. Smart refrigerators are generally not web-based, so these services are not applicable to normal fridges. Currently refrigerators with such advanced features are assigned higher prices, compared to ones supporting basic functions only.

||F.R.I.D.G.E.|Yummly|Bigoven|
|---|---|---|---|
|Personalized recipe recommendation|O|O|O|
|Ingredient management|O|△|X|

## User Stories

### Virtual Fridge

1. Add an ingredient to MyFridge
    * As a fridge owner
    * I can add an ingredient I’ve bought to MyFridge service
    * So that I use the MyFridge service properly
    * Acceptance test: In the 'MyFridge' page, when I click the ‘Add ingredient’ button, a form pops up. Upon filling up all the information including name and expiry date, when I click the ‘OK’ button, the ingredient will be added to my ingredient list and be shown in the page.
    * Exceptions: I do not fill up mandatory fields (name, type, etc.)

2. Edit an ingredient in MyFridge
    * As a fridge owner
    * I can edit information about an ingredient I have from MyFridge service
    * So that I manage information state properly
    * Acceptance test: In the ‘MyFridge’ page, when I click the ‘Edit ingredient’ button for some ingredient in my ingredient list, a form similar to the one in the add case pops up. The form is already filled with the last modified information of that ingredient. Upon modifying one or more information, when I click the OK button, the ingredient will show up with modified information. If I click ‘OK’ without changing the information or click ‘CANCEL,’ nothing will change.

3. Remove an ingredient from MyFridge
    * As a fridge owner
    * I can remove an ingredient from MyFridge service
    * So that I use the MyFridge service properly
    * Acceptance test: In the ‘MyFridge’ page, when I click the ‘Delete ingredient’ button, an alert pops up. If I click the ‘OK’ button, the ingredient will be deleted from my ingredient list, such that I don’t see the ingredient anymore in the list. If I click ‘CANCEL,’ nothing will change.

4. Notify near the end of shelf life
    * As a fridge owner
    * I want the app to send notifications containing ingredients about to expire
    * So that I keep track of what I should buy, or consume, shortly, whether I'm at home or not
    * Acceptance test: I get push notifications, saying "[ingredient] expires in [n] days," where [n] is set beforehand by me.
    * Exceptions: The parameter [n] is not greater than 0.

5. Show list of registered ingredients
    * As a fridge owner
    * I can see the list of what I have in my fridge
    * So that I check ingredients without having to open my fridge physically
    * Acceptance test: Upon entering 'My fridge' page, I see the list of items displayed with names and auxiliary figures, sorted with criteria that I’ve previously specified.

6. Search registered ingredients from MyFridge service
    * As a fridge owner
    * I can search ingredients with “vegetable” tag
    * So that I know what kind of salad I can make without buying additional ingredients
    * Acceptance test: When I search ingredients by name with tags containing additional information such as quantity, expiry dates, etc, I should be able to see all of the ingredients satisfying the conditions.

### Recipes

7. Search recipes with constraints
    * As a vegetarian
    * I can search for vegetarian recipes
    * So that I don’t need to manually check if the recipe I’ve got entails animal slaughter
    * Acceptance test: When I check constraints and search for a recipe, those satisfying my constraints among all possible recipes should come up. With ‘strict’ options set, those violating the constraints are completely hidden.
    * Exceptions: Constraints conflict with each other. An example of an invalid constraint is ‘vegan recipes with beef.’

8. Recommendation
    * As a service user
    * I want the app to show me recipe recommendations on a daily basis
    * So that I immediately know what I’m able to cook today 
    * Acceptance test: I see recipes, presented with annotated figures, recommended in accordance with my preferences and ingredients as soon as I login.
    * Exceptions: User information not available

9. Add a review to a recipe
    * As a user who did not like the recipe
    * I can post a negative review
    * So that such an experience won’t be shared with others
    * Acceptance test: Given that I've provided content with ratings, when I click the submit button, I should be able to see my review on the details page.
    * Exceptions: The review content is empty, or contains whitespaces only. Ratings are not provided.

10. Edit/Remove my review
    * As a sensitive reviewer
    * I can edit/delete a review I posted previously
    * So that I do not spread misleading information
    * Acceptance test: Given that I've selected a review I wrote before, when I click the edit button, then I should be able to edit the comment and see the edited comment after confirming the change. If I click the remove button, all users should not be able to see the comment anymore.

## User Interface Requirements

![UI](https://user-images.githubusercontent.com/50579429/96328966-91559f80-1083-11eb-9176-daf164229f7f.jpg)

* User login status is maintained
* Index
    * Today’s recipe recommendation 
    * Link to My Fridge
    * Link to Recipe search
    * Link to Recommendation Settings
* My Fridge
    * List of registered ingredients
    * Add ingredient
    * Edit ingredient
    * Delete ingredient
    * Search filters (ingredient, expiry date, etc)
    * Link to Recipe Search
    * Link to Recommendation Settings
* Recommendation Settings
    * Add / Delete rules for recommendation
    * Link back to other pages
* Recipe Search
    * Search recipes
    * Search filters (dietary, ingredient, calories, etc)
    * Link to Recipe Details
    * Link to My Fridge
* Recipe Details
    * Each recipe can be rated by each user
    * Each recipe can be searched from Recipe Search page
    * Show ingredients that are not in My fridge ingredient list
    * Link to Recipe Search
    * Link to My Fridge
