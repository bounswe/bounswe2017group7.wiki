## **Test Case ID:** FINDING_BOOK

**Test Priority:** High

**Test Scenario:** User wants to get information about a book.

**Test Purpose:** To test if the bot returns the book that is asked by the user.

**Designed by:** Ahmet Cihat Toplutaş

**Design date:** 08.05.2017

**Executed by:**

**Execution date:**

**Related Requirements:**  1.1.1. , 1.1.2. , 1.1.4. , 1.1.6. , 1.2.1.1.1.1.2. , 1.2.1.1.1.1.5. , 1.2.1.1.4.1.

**Preconditions:** User is logged in to the Telegram account.

<table>
  <tr>
    <th>Steps</th>
    <th>Test Steps</th>
    <th>Test Data</th>
    <th>Expected Data</th>
    <th>Actual Output</th>

  </tr>
  <tr>
    <td>1</td>
    <td>Searching a book</td>
    <td>"Can you find me an action book?"</td>
    <td>"I have found 1723 action books. Do you want to add any more spesifications or do you want to see the results?"</td>
    <td></td>
  
  </tr>

  <tr>
    <td>2</td>
    <td>Reducing the search results.</td>
    <td>"Yes. Show me the one's that are written by Michael Crichton."</td>
    <td>"I have found 17 action books that are written by Michael Crichton. Do you want to add any more spesifications or do you want to see the results?"</td>
    <td></td>
  </tr>

  <tr>
    <td>3</td>
    <td>Finalization.</td>
    <td>"Show me the most popular one."</td>
    <td>"OK. Jurassic Park by Michael Crichton, <i>http://bit.ly/2pm8gv4</i>"</td>
    <td></td>
  </tr>
</table>  
  

## **Test Case ID:**  RATING_BOOK

**Test Priority:** Moderate

**Test Scenario:** User wants to rate a book.

**Test Purpose:** To test if the bot can save the rating that is posted by the user.

**Designed by:** Ahmet Cihat Toplutaş

**Design date:** 08.05.2017

**Executed by:**

**Execution date:**

**Related Requirements:** 1.1.1. , 1.1.4. , 1.1.5. , 1.1.6. , 1.2.1.2.1.

**Preconditions:** User is logged in to the Telegram account, and starts a conversation with the chatbot.

<table>
  <tr>
    <th>Steps</th>
    <th>Test Steps</th>
    <th>Test Data</th>
    <th>Expected Data</th>
    <th>Actual Output</th>

  </tr>
  <tr>
    <td>1</td>
    <td>Specifying the action.</td>
    <td>"I want to rate a book."</td>
    <td>"OK. Which book would you like to rate?"</td>
    <td></td>
  
  </tr>

  <tr>
    <td>2</td>
    <td>Specifying the book.</td>
    <td>"I want to rate "The Code Book" by Simon Singh."</td>
    <td>"OK. What is your rating for "The Code Book" from 1 to 5?"</td>
    <td></td>
  </tr>

  <tr>
    <td>3</td>
    <td>Rating and Storing.</td>
    <td>"I rate it 4 points."</td>
    <td>"Your rating has been saved. Thank you for your feedback."</td>
    <td></td>
  </tr>
  
  
</table>  
  
## **Test Case ID:**  COMMENT_BOOK

**Test Priority:** Moderate

**Test Scenario:** User wants to leave a comment about a book.

**Test Purpose:** To test if the bot can save the comment that is posted by the user.

**Designed by:** Ahmet Cihat Toplutaş

**Design date:** 08.05.2017

**Executed by:**

**Execution date:**

**Related Requirements:** 1.1.1. , 1.1.4. , 1.1.5. , 1.1.6. , 1.2.1.2.2.

**Preconditions:** User is logged in to the Telegram account, and starts a conversation with the chatbot.

<table>
  <tr>
    <th>Steps</th>
    <th>Test Steps</th>
    <th>Test Data</th>
    <th>Expected Data</th>
    <th>Actual Output</th>

  </tr>
  <tr>
    <td>1</td>
    <td>Specifying the action.</td>
    <td>"I want to leave a comment about a book."</td>
    <td>"OK. Which book would you like to leave a comment about?"</td>
    <td></td>
  
  </tr>

  <tr>
    <td>2</td>
    <td>Specifying the book.</td>
    <td>"The book is called, "The Restaurant at the End of the Universe" by Douglas Adams."</td>
    <td>"OK. You can write your comment now."</td>
    <td></td>
  </tr>

  <tr>
    <td>3</td>
    <td>Commenting and Storing.</td>
    <td>User writes the comment about the book.</td>
    <td>"Your comment has been saved. Thank you for your feedback."</td>
    <td></td>
  </tr>
  
  
</table>  

## **Test Case ID:** RECOMMEND_USER

**Test Priority:** Moderate

**Test Scenario:** User wants to have user recommendations who can give detailed information about the book s/he was searching.

**Test Purpose:** To test if the bot gives user recommendations (rates and comments) who is already rated the same searched book.

**Designed by:** Salih Sevgican 

**Design date:** 08.05.2017

**Executed by:**

**Execution date:**

**Related Requirements:** 1.2.1.3

**Preconditions:** The book that user wants is recommended or rated by another user..

<table>
  <tr>
    <th>Steps</th>
    <th>Test Steps</th>
    <th>Test Data</th>
    <th>Expected Data</th>
    <th>Actual Output</th>

  </tr>
  <tr>
    <td>1</td>
    <td>Creating the query.</td>
    <td>"I'd like to get user recommendations about a book."</td>
    <td>"Allright. Which book you want to get recommendations about?"</td>
    <td></td>
  
  </tr>

  <tr>
    <td>2</td>
    <td>Specify the book.</td>
    <td>"Lord of the Rings Two Towers written by J.R.R. Tolkien"</td>
    <td>" Here is the user recommendation whose rating for this book is similar to yours: 
    
    Rating: 4 out of 5

    Comments: This book is my favourite among the triple books of Lord of the Rings. Very deep story and everything is 
    getting complicated in this one. I've read whole book in a time of breathing."

    </td>
    <td></td>
  </tr>

</table>

## **Test Case ID:** FILTER_BOOKS

**Test Priority:** High

**Test Scenario:** Filtering the books with some criteria given by user while searching a book.

**Test Purpose:** To test if the bot  correctly filters the data with some certain options given by user.  

**Designed by:** Salih Sevgican

**Design date:** 08.05.2017

**Executed by:**

**Execution date:**

**Related Requirements:** 1.2.1.1.1.1

**Preconditions:** User must be logged in to the Telegram account and starts a conversation with the chatbot.

<table>
  <tr>
    <th>Steps</th>
    <th>Test Steps</th>
    <th>Test Data</th>
    <th>Expected Data</th>
    <th>Actual Output</th>

  </tr>
  <tr>
    <td>1</td>
    <td>Searching a book</td>
    <td>"Can you find me an action book?"</td>
    <td>"I have found 1723 action books. Do you want to add any more spesifications or do you want to see the results?"</td>
  
  </tr>

  <tr>
    <td>2</td>
    <td>Try to narrow down the results.</td>
    <td>"I want to add more spesifications"</td>
    <td>"Sure. What is your criterias ?"</td>
    <td></td>
  </tr>


  <tr>
    <td>3</td>
    <td>Declare the spesifications</td>
    <td>"Show the ones that published after 2013, cheaper than 20 dollars and english books"</td>
    <td>"I have found 23 action books. Do you want to add any more spesifications or do you want to see the results?"</td>
    <td></td>
  </tr>

<tr>
    <td>4</td>
    <td>Finalization</td>
    <td>"Show the results."</td>
    <td>"OK. <i>http://bit.ly/4tgcfv1</i>"</td>
    <td></td>
  </tr>

</table>  
  
  

## **Test Case ID:** LOGIN_TO_WEBSITE

**Test Priority:** High

**Test Scenario:** Admin wants to login to the system.

**Test Purpose:** To test if the admin is able to enter the system without having trouble. 

**Designed by:** Çağdaş Tombul

**Design date:** 08.05.2017

**Executed by:**

**Execution date:**

**Related Requirements:**  1.2.2.1, 1.2.2.1.1

**Preconditions:** Admin should be signed up to the system.

<table>
  <tr>
    <th>Steps</th>
    <th>Test Steps</th>
    <th>Test Data</th>
    <th>Expected Data</th>
    <th>Actual Output</th>

  </tr>
  <tr>
    <td>1</td>
    <td>Reaching the login page</td>
    <td>Admin clicks the login button</td>
    <td>Login page is opened</td>
    <td></td>
  
  </tr>

  <tr>
    <td>2</td>
    <td>Entering the necessary data and the system</td>
    <td>Admin types what s/he needs to enter the system</td>
    <td>If s/he is authorized, s/he enters the webpage</td>
    <td></td>
  </tr>
</table>

## **Test Case ID:** SIGN_UP_TO_WEBSITE

**Test Priority:** High

**Test Scenario:** Non-registered admin wants to sign up to the system.

**Test Purpose:** To test if a non-registered admin is able to sign up the system without having trouble. 

**Designed by:** Çağdaş Tombul

**Design date:** 08.05.2017

**Executed by:**

**Execution date:**

**Related Requirements:** 1.2.2.1.2

**Preconditions:** Admin should have an invitation code.

<table>
  <tr>
    <th>Steps</th>
    <th>Test Steps</th>
    <th>Test Data</th>
    <th>Expected Data</th>
    <th>Actual Output</th>

  </tr>
  <tr>
    <td>1</td>
    <td>Reaching an invitation code.</td>
    <td>Admin types the invitation code to the appropriate place.</td>
    <td>The code should allow the non-registered admin to register the system.</td>
    <td></td>
  
  </tr>

  <tr>
    <td>2</td>
    <td>Entering the necessary data and registering the system.</td>
    <td>Admin types a valid e-mail, a valid username, a valid password and retypes it.</td>
    <td>If all data is valid, s/he registers the webpage.</td>
    <td></td>
  </tr>
</table>

## **Test Case ID:** NEW_TEMPLATE

**Test Priority:** High

**Test Scenario:** Admin wants to create a new template.

**Test Purpose:** To test if new template is added succesfully.

**Designed by:** Ebru Zorlu

**Design date:** 08.05.2017

**Executed by:**

**Execution date:**

**Related Requirements:** 1.2.2.3.1.3.1, 1.2.2.3.1.3.1.1

**Preconditions:** Admin is logged in to the admin panel.

<table>
  <tr>
    <th>Steps</th>
    <th>Test Steps</th>
    <th>Test Data</th>
    <th>Expected Data</th>
    <th>Actual Output</th>

  </tr>
  <tr>
    <td>1</td>
    <td>Adding a new template to a node.</td>
    <td>Admin clicks add new template. </td>
    <td>In admin panel a template box is opened. </td>
    <td></td>
  
  </tr>

  <tr>
    <td>2</td>
    <td>Typing variables and actions.</td>
    <td>S/he types the template giving proper variables and actions.</td>
    <td>If typed values are valid, the template is ready to save. </td>
    <td></td>
  </tr>

  <tr>
    <td>3</td>
    <td>Saving the template adding new template page.</td>
    <td>S/he clicks save.</td>
    <td>New template is succesfully added to conservation graph. </td>
    <td></td>
  </tr>
</table>


## **Test Case ID:** CHANGE_ADMIN_SETTINGS

**Test Priority:** Moderate

**Test Scenario:** Admin wants to change his/her settings.

**Test Purpose:** To test if the admin is able to change the settings correctly. 

**Designed by:** Çağdaş Tombul

**Design date:** 08.05.2017

**Executed by:**

**Execution date:**

**Related Requirements:** 1.2.2.2, 1.2.2.2.1, 1.2.2.2.2, 1.2.2.2.3

**Preconditions:** Having a valid admin account.

<table>
  <tr>
    <th>Steps</th>
    <th>Test Steps</th>
    <th>Test Data</th>
    <th>Expected Data</th>
    <th>Actual Output</th>

  </tr>
  <tr>
    <td>1</td>
    <td>Reaching profile page.</td>
    <td>Admin clicks the profile page button to view his/her profile.</td>
    <td>Profile page is opened.</td>
    <td></td>
  
  </tr>

  <tr>
    <td>2</td>
    <td>Changing password.</td>
    <td>Admin types the old password, a new pssword, and retypes it.</td>
    <td>If all data is valid, s/he changes his/her password.</td>
    <td></td>
  </tr>

  <tr>
    <td>3</td>
    <td>Filling personal information.</td>
    <td>Admin can enter his/her name and surname.</td>
    <td>His/her information is updated.</td>
    <td></td>
  </tr>

  <tr>
    <td>4</td>
    <td>Updating profile photo.</td>
    <td>Admin selects a photo and clicks the update button.</td>
    <td>His/her profile photo is updated.</td>
    <td></td>
  </tr>
</table>

## **Test Case ID:** EDIT_TEMPLATE

**Test Priority:** Moderate

**Test Scenario:** Admin wants to update an existing template.

**Test Purpose:** To test if the admin can successfully edit the template.

**Designed by:** Ebru Zorlu

**Design date:** 08.05.2017

**Executed by:**

**Execution date:**

**Related Requirements:** 1.2.2.3.1.3.1

**Preconditions:** Having an existing template and to be logged-in to the system.

<table>
  <tr>
    <th>Steps</th>
    <th>Test Steps</th>
    <th>Test Data</th>
    <th>Expected Data</th>
    <th>Actual Output</th>

  </tr>
  <tr>
    <td>1</td>
    <td>Editing a existing template.</td>
    <td>Admin clicks the edit(pen) button next to the existing template.</td>
    <td>A panel page is opened for modifying the template. </td>
    <td></td>
  
  </tr>

  <tr>
    <td>2</td>
    <td>Typing and updating the template.</td>
    <td>S/he changes the template by typing a new one and adding new variables and actions.</td>
    <td>If modified fields are valid they are ready to save. </td>
    <td></td>
  </tr>

  <tr>
    <td>3</td>
    <td>Saving the template edit page.</td>
    <td>S/he clicks save.</td>
    <td>The template is editted succesfully.</td>
    <td></td>
  </tr>
</table>

## **Test Case ID:** DELETE_TEMPLATE

**Test Priority:** Moderate

**Test Scenario:** Admin wants to delete a template.

**Test Purpose:** To test if the admin can delete template of a node from conservation graph.

**Designed by:** Ebru Zorlu

**Design date:** 08.05.2017

**Executed by:**

**Execution date:**

**Related Requirements:** 1.2.2.3.1.3.1.2

**Preconditions:** Having an existing template and to be logged-in to the system.

<table>
  <tr>
    <th>Steps</th>
    <th>Test Steps</th>
    <th>Test Data</th>
    <th>Expected Data</th>
    <th>Actual Output</th>

  </tr>
  <tr>
    <td>1</td>
    <td>Deleting a template.</td>
    <td>Admin clicks the delete(cross) button next to an existing template.</td>
    <td>System opens a dialog and asks "Do you want to delete this template?" </td>
    <td></td>
  
  </tr>

  <tr>
    <td>2</td>
    <td>Completing the delete operation.</td>
    <td>S/he clicks yes on confirmation dialog.</td>
    <td>The template is succesfully deleted.</td>
    <td></td>
  </tr>
  
</table>

## **Test Case ID:** ADDING_NEW_NODE

**Test Priority:** Moderate

**Test Scenario:** Admin wants to add new node to conversation graph.

**Test Purpose:** To test if the nodes are added successfully to the conversation graph.

**Designed by:** Ali Goksu Ozkan 

**Design date:** 08.05.2017

**Executed by:**

**Execution date:**

**Related Requirements:** 1.2.2.3.1.1.

**Preconditions:** Having a valid admin account and logging into the website with that account, viewing the conversation graph.

<table>
  <tr>
    <th>Steps</th>
    <th>Test Steps</th>
    <th>Test Data</th>
    <th>Expected Data</th>
    <th>Actual Output</th>

  </tr>
  <tr>
    <td>1</td>
    <td>Adding a node</td>
    <td>Admin clicks on add new node to some node as child node.</td>
    <td>Adding node page is opened.</td>
    <td></td>
  
  </tr>

  <tr>
    <td>2</td>
    <td>Filling the node adding page.</td>
    <td>Admin writes the name of the node, creates templates, actions and replies of this node.</td>
    <td>If modified fields are valid they set as specified.</td>
    <td></td>
  </tr>

<tr>
    <td>3</td>
    <td>Saving the node adding page.</td>
    <td>Admin clicks on save button.</td>
    <td>The node is successfully added to conversation graph.</td>
    <td></td>
  </tr>
</table>  
  


## **Test Case ID:** EDIT_NODE

**Test Priority:** Moderate

**Test Scenario:** Admin wants to edit a node to conversation graph.

**Test Purpose:** To test if the admins can edit nodes on the conversation graph.

**Designed by:** Ali Goksu Ozkan 

**Design date:** 08.05.2017

**Executed by:**

**Execution date:**

**Related Requirements:** 1.2.2.3.1.3.

**Preconditions:** Having a valid admin account and logging into the website with that account, viewing the conversation graph.

<table>
  <tr>
    <th>Steps</th>
    <th>Test Steps</th>
    <th>Test Data</th>
    <th>Expected Data</th>
    <th>Actual Output</th>

  </tr>
  <tr>
    <td>1</td>
    <td>Editing a node</td>
    <td>Admin clicks on edit the node which is wanted to be edited.</td>
    <td>Editing node page is opened.</td>
    <td></td>
  
  </tr>

  <tr>
    <td>2</td>
    <td>Filling the node editing page.</td>
    <td>Admin modifies some or all the followings; the name of the node, templates, actions and replies of this node. After filling clicks on save button.</td>
    <td>If modified fields are valid they set as specified.</td>
    <td></td>
  </tr>
  <tr>
    <td>3</td>
    <td>Saving the node editing page.</td>
    <td>Admin clicks on save button.</td>
    <td>The node is edited.</td>
    <td></td>
  </tr>
</table>  

## **Test Case ID:** DELETE_NODE

**Test Priority:** Moderate

**Test Scenario:** Admin wants to delete a node from conversation graph.

**Test Purpose:** To test if the admins can delete nodes from the conversation graph.

**Designed by:** Ali Goksu Ozkan 

**Design date:** 08.05.2017

**Executed by:**

**Execution date:**

**Related Requirements:** 1.2.2.3.1.2.

**Preconditions:** Having a valid admin account and logging into the website with that account, viewing the conversation graph.

<table>
  <tr>
    <th>Steps</th>
    <th>Test Steps</th>
    <th>Test Data</th>
    <th>Expected Data</th>
    <th>Actual Output</th>

  </tr>
  <tr>
    <td>1</td>
    <td>Deleting a node</td>
    <td>Admin clicks on delete the node which is wanted to be deleted.</td>
    <td>A dialog opens and asks admin "Do you want to delete this node?".</td>
    <td></td>
  
  </tr>

  <tr>
    <td>2</td>
    <td>Completing the deletion</td>
    <td>Admin clicks yes on confirmation dialog.</td>
    <td>The node is successfully deleted from the conversation graph.</td>
    <td></td>
  </tr>

</table>  

## **Test Case ID:** SEARCH_NODE

**Test Priority:** Moderate

**Test Scenario:** Admin wants to search a node from conversation graph.

**Test Purpose:** To test if the admins can search spesific nodes from the conversation graph.

**Designed by:** Salih Sevgican 

**Design date:** 08.05.2017

**Executed by:**

**Execution date:**

**Related Requirements:** 1.2.2.3.1.4.

**Preconditions:** Having a valid admin account and logging into the website with that account, viewing the conversation graph.

<table>
  <tr>
    <th>Steps</th>
    <th>Test Steps</th>
    <th>Test Data</th>
    <th>Expected Data</th>
    <th>Actual Output</th>

  </tr>
  <tr>
    <td>1</td>
    <td>Searching a node</td>
    <td>Admin writes the spesifications of a node in to the search area</td>
    <td>A list of nodes which meet the spesifications appears .</td>
    <td></td>
  
  </tr>
  
</table>  





  