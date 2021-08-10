# Build various question types
### Create form elements
* As a logged in user, when I'm on the '/build-new-form' page:
  * I want to be able to click buttons on the webpage that will then render the form element on the page.
    * I will have the options to create a custom form element or the option to create a pre-made form element i.e. Date of Birth
### Read Form Elements
* As logged in user, when I'm on the '/build-new-form' page:
  * Form elements will be displayed to the right of the element creation buttons in an organized manner, ordered from oldest created at the top to newest at the bottom

### Update Form Elements:
* As logged in user, when I'm on the '/build-new-form' page:
  * Pieces of the form elements I currently have displaying can be edited by clicking on them
    * Such as if I click the title of that form element I can change it from 'first-name:' to 'First Name:'    
### Delete Form Elements:
* As logged in user, when I'm on the '/build-new-form' page:
  * I can click a delete button from a form element on my editable form and it will be removed from the forn.


# Share Forms
- As a logged in user, I would like to be able to share my form with others
  - When I'm on the [my form] page:
      - I can click a button to generate a link that I can share with registered and unregistered users
          - so they can fill out my form and submit the requested information

# Display Results
- As a logged in user that has created a form and shared it, I want to be able to view submissions from other users (logged in or logged out).
  * When I’m on the `/submitted-forms ` page:
    - I can view the oldest submission at the top of the list
      * So that I can take necessary action for users who submitted the form first.

- As a logged in user that has created a form and shared it, I want to be able to delete submissions from other users (logged in or logged out).
  * When I’m on the ` /submitted-forms`, or `/submitted-forms/:id` page:
    - I can delete any submission from the list
    * And delete any submission from a specific submission page
