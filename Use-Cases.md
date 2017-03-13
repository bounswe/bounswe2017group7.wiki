## Admin 
### 1. Login to Website  
**Actor(s):** Admin  
**Goal:** To login the admin website   
**Preconditions:** To have a valid username and password  
**Steps:**  
* Open the admin web page.  
* Type username and password.  
* Enter the system by clicking the 'Login' button.  

**Postconditions:** The user enters the main page.


### 2. Sign up to Website  
**Actor(s):** Non-registered Admin  
**Goal:** To register the system  
**Preconditions:** To have an invitation code  
**Steps:**  
*  Acquire an invitation code by contacting an admin.  
*  Open the admin webpage.  
*  Click to sign up button to go to sign up page.  
*  Type a valid e-mail.  
*  Type a valid username.(ref.)  
*  Type a valid password and re-type the same password for confirmation.(ref.)  
*  Type the acquired invitation code.  
*  Click the sign up button to be registered.  

**Postconditions:** The non-registered admin becomes an admin.  

### 3. Change Admin Settings  
**Actor(s):** Admin  
**Goal:** To change the current settings.  
**Preconditions:** Having a valid admin account.  
**Steps:**  
* After logging in the admin website, click admin profile button.  
* To change the password:  
    *     Type the current password.  
    *     Type a new valid password and re-type it.  
    *     Click the update button.  
* To fill the personal information:  
    *     Type name and surname.  
    *     Click update button.  
* To upload a profile photo.
    *     Click upload image button. 
    *     Select an image from the device's library.  
    *     Click update button.  

**Postconditions:** The admin has new profile settings.  

### 4. Create New Template  
**Actor(s):** Admin  
**Goal:** To create a new template.  
**Preconditions:**  To be logged-in to the system.  
**Steps:**  
* Click add new template.  
* Type the template giving proper variables and actions.  
* Click save.  

**Postconditions:** A new template is added to the database.  

### 5. Edit Template
**Actor(s):** Admin  
**Goal:** To edit an existing template.  
**Preconditions:**  Having an existing template and to be logged-in to the system.  
**Steps:**  
* Click the edit(pen) button next to the existing template.  
* Change the template by typing a new one and adding new variables and actions.   
* Click save.  

**Postconditions:** The existing template is edited.  

### 6. Delete Template  
**Actor(s):** Admin  
**Goal:** To delete an existing template.  
**Preconditions:**  Having an existing template and to be logged-in to the system.  
**Steps:**  
* Click the delete(cross) button next to an existing template.   
* Click save.  

**Postconditions:** The existing template is deleted.  

### 7. Modify Variables  
**Actor(s):** Admin  
**Goal:** To edit and delete variables.  
**Preconditions:** Having an existing variable and to be logged-in to the system.    
**Steps:**  
* Click variables button in the main page.  
* To edit a variable:  
    *     Click the edit(pen) button to change the variable's name.  
    *     After changing the name, click confirm button to save the variable.  
* To delete a variable:  
    *     Click the delete(cross) button to delete the variable.  

**Postconditions:** If variable is modified, variable is updated. If variable is deleted, variable is removed.

### 8. Add Variables  
**Actor(s):** Admin  
**Goal:** To add a new variable.  
**Preconditions:** To be logged-in to the system.   
**Steps:**  
* Click variables button in the main page.  
* Type new variable's name in the appropriate text area.  
* Click add button.  

**Postconditions:** Variable is added.  

### 9. Modify Actions  
**Actor(s):** Admin  
**Goal:** To edit and delete actions.  
**Preconditions:** Having an existing action  and to be logged-in to the system.    
**Steps:**  
* Click actions button in the main page.  
* To edit an action:  
    *     Click the edit(pen) button to change the action's name.  
    *     After changing the name, click confirm button to save the action.  
* To delete a variable:  
    *     Click the delete(cross) button to delete the action.  
* Click save button.  

**Postconditions:** If action is modified, action is updated. If action is deleted, action is removed.

### 10. Add Actions  
**Actor(s):** Admin  
**Goal:** To add a new action.  
**Preconditions:** To be logged-in to the system.    
**Steps:**  
* Click actions button in the main page.  
* Click add action button.  
* Type new action's name in the appropriate text area.  
* Click save button.  

**Postconditions:** Action is added.  

## User  
### 1. Get information about a book  
**Actor(s):** User  
**Goal:** To find a book that is specified by users criteria.  
**Preconditions:** User is logged in to the Telegram account.    
**Steps:**  
* Start conversation with the chatbot.  
* Specify that search criteria is about getting information related to books.
* Create a query to chatbot in order to get suggestions.  
* Click send button.  
    
**Postconditions:** Chatbot gives the information according to user's needs.  
  
### 2. Give information about a book  
**Actor(s):** User  
**Goal:** To comment and rate a book  
**Preconditions:** User is logged in to the Telegram account, and starts a conversation with the chatbot.     
**Steps:**   
* Specify that search criteria is about giving information related to books.  
* Create a query to chatbot in order to comment or rate.  
* Click send button.  

**Postconditions:** The information is recorded to the database.  
  
### 3. Get User Recommendations  
**Actor(s):** User  
**Goal:** Recommending another user to get a more detailed information about a book.  
**Preconditions:** The book that user wants is recommended or rated by another user.   
**Steps:**  
* Create a query to chatbot to get recommendations about a specific book.  
* Click send.    

**Postconditions:** The information about the other user is shared with the user.  

### 4. Filter Results
**Actor(s):** User  
**Goal:** To filter the books with some criteria given by user while searching a book.  
**Preconditions:** User is logged in to the Telegram account and starts a conversation with the chatbot.    
**Steps:**  
* Create a query in order to narrow down the result which has given by the chatbot.(ref.)  
* Click send.  

**Postconditions:** System database is filtered with the information given by user. 

