*Note: This page is a draft. Will be updated.*

1. Functional Requirements  
&emsp;&emsp;1.1. System Requirements  
&emsp;&emsp;&emsp;&emsp;1.1.1. It shall use Telegram Chatbot API  
&emsp;&emsp;&emsp;&emsp;1.1.2. It shall use Google Books API and/or Goodreads API   
&emsp;&emsp;&emsp;&emsp;1.1.3. It shall have a use profile structure.   
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.1.3.1. Guests shall be able to search for books and read feedback.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.1.3.2. Logged in users shall be able to comment and give feedback.    
&emsp;&emsp;&emsp;&emsp;1.1.4. It shall be able to understand the requests from the natural language.   
&emsp;&emsp;&emsp;&emsp;1.1.5. It shall hold a database for feedbacks    
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.1.5.1. Conversation graph  
&emsp;&emsp;1.2. User Requirements    
&emsp;&emsp;&emsp;&emsp;1.2.1. User shall get information about books.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.1. User shall filter the books;  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.1.1. User should be able to search books by given name.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.1.2. User should be able to search books by specified genre.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.1.3. User should be able to search books by written language of the book.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.1.4. User should be able to search books being priced lower, higher, or around a given price value.   
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.1.5. User should be able to search books by specified author.   
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.1.6. User should be able to search books by an exact publish date or around a given date.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.1.7. User should be able to search books by specified publisher.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.1.8. User should be able to search the current newest books.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.1.9. User should be able to search the current bestseller books.   
 &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.2. User should be able to find books by famous quotes.   
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.3. Found books shall be sorted by;  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.4.1. Popularity    
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.4.2. Alphabetically  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.4.3. Publish date  
&emsp;&emsp;&emsp;&emsp;1.2.2. User shall give information about books.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.2.1. User shall rate a book by;  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.2.1.1. Overall experience  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.2.1.2. Translation quality  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.2.1.3. Price (is it worth the price?)  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.2.2. User shall comment on a book.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.2.2.1. User shall comment on a spesific page or quote.  
&emsp;&emsp;&emsp;&emsp;1.2.3 User shall get user recommendation.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.3.1 User can get user recommendations by their book ratings.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.3.2 User can see recommended users' book ratings and comments.  
&emsp;&emsp;1.3. Admin Requirements  
&emsp;&emsp;&emsp;&emsp;1.3.1. Admins should be able to login to the system.   
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.3.1.1. Admins shall fill the username and password section to login.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.3.1.2. Admins should be able to check their account settings.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.3.1.2.1. Admins should be able to change their password from their account settings.  
&emsp;&emsp;&emsp;&emsp;1.3.2. Admins should be able sign up to the system via invitation code.  
&emsp;&emsp;&emsp;&emsp;1.3.3. Admins should be able to edit conversation graph.  (Remove?)  
&emsp;&emsp;&emsp;&emsp;1.3.4. Admins should be able to change the template section;   
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.3.4.1. Admins should be able to add new templates.    
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.3.4.2. Admins should be able to change the existing templates.    
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.3.4.3. Admin should be able to delete any existing template.   
2. Non Functional Requirements   
&emsp;&emsp;2.1 Response time shall be fast enough for an average dialog. (No more than 5 sec delay.)   
&emsp;&emsp;2.2 App size shall be reasonable for mobile versions. (Say, less than 40mb)  
&emsp;&emsp;2.3 It should be easy to use. (There is no training time for this app.)  
&emsp;&emsp;2.4 It needs internet connection to work.  
&emsp;&emsp;2.5 It shall restart less than 5 seconds in case of a failure.  
&emsp;&emsp;2.6 Target devices are all devices that have internet connection and a browser;  

***

## Glossary

* **System:** The software that is being developed.
* **Guest User (Guest):** An unregistered user, only able to display and search the books.  
* **Registered User (User):** A user who is registered to the system.   
* **Comment:** Opinions of the registered users about the books. 
* **Rate:** The impressions of the books that the registered users have read. 
* **Admin:** A person who responsible for managing the templates and actions.
* **Comment:** Impressions about the book.
* **Register (Sign up):** Signing up with an email or username and password.
* **Log in (Sign in):** Registered users login to the system via e-mail or username and password.
* **Template:** Sentences that matches the user's sentences sent during chat
* **Action:** How to answer requests of the users in terms of the system
* **Chatbot:** A bot automatically understand and answers chat messages
* **Recommendation:** suggesting books to the users according to the search parameters
* **Label:** Categorization of the books(?)
