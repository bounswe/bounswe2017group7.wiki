##Project Requirements  

1. Functional Requirements  
&emsp;1.1. System Requirements  
&emsp;&emsp;1.1.1. It shall use Telegram Chatbot API to communicate with *users* via Telegram.  
&emsp;&emsp;1.1.2. It shall use Google Books API and/or Goodreads API to gather information about books.  
&emsp;&emsp;1.1.3. It shall have a user profile structure.  
&emsp;&emsp;&emsp;1.1.3.1. There shall be a generic *user* type, which is the type that allows users to chat with the *bot* through Telegram.  
&emsp;&emsp;&emsp;1.1.3.2. There shall be an *admin* type, which is the type that allows admins to manage the *conversation graphs*, edit *templates* and *nodes* and modify everything in the system.    
&emsp;&emsp;1.1.4. It shall be able to understand the requests from the natural language. This will be done by using *templates*.     
&emsp;&emsp;1.1.5. It shall hold a *database* for feedbacks and user information.    
&emsp;&emsp;1.1.6. It shall have a *conversation graph* to have a general track of the conversation.    
&emsp;1.2. User Requirements  
&emsp;&emsp;1.2.1 There will be Telegram users, referred as '**users**'.    
&emsp;&emsp;&emsp;1.2.1.1. User shall be able to get information about books.  
&emsp;&emsp;&emsp;&emsp;1.2.1.1.1. User shall be able to find books.  
&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.1.1.1. User shall be able to **filter** books by a given spesification.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.1.1.1.1. User should be able to search books by given *name*.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.1.1.1.2. User should be able to search books by specified *genre*.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.1.1.1.3. User should be able to search books by written *language* of the book.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.1.1.1.4. User should be able to search books being *priced* lower, higher, or around a given price value.   
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.1.1.1.5. User should be able to search books by specified *author*.   
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.1.1.1.6. User should be able to search books by an exact *publish date* or around a given date.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.1.1.1.7. User should be able to search books by specified *publisher*.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.1.1.1.8. User should be able to search the current *newest* books.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.1.1.1.9. User should be able to search the current *bestseller* books.   
&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.1.1.2. Found books shall be **sorted** by;  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.1.4.1. Popularity    
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.1.4.2. Alphabetically  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.1.4.3. Publish date  
&emsp;&emsp;&emsp;&emsp;1.2.1.1.2. User shall be able to get feedback about a book.  
&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.1.2.1. User shall be able to see the **comments** on a book.   
&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.1.2.2. User shall be able to see the **ratings** on a book.    
&emsp;&emsp;&emsp;1.2.1.2. User shall be able to give information about books.  
&emsp;&emsp;&emsp;&emsp;1.2.1.2.1. User shall be able to **rate** a book by;  
&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.2.1.1. Overall experience  
&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.2.1.2. Translation quality  
&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.2.1.3. Price    
&emsp;&emsp;&emsp;&emsp;1.2.1.2.2. User shall be able to **comment** on a book.  
&emsp;&emsp;&emsp;1.2.1.3 User shall be able to get user recommendation.  
&emsp;&emsp;&emsp;&emsp;1.2.1.3.1 User can get user recommendations by their book ratings.  
&emsp;&emsp;&emsp;&emsp;1.2.1.3.2 User can see recommended users' book ratings and comments.  
&emsp;&emsp;1.2.2. There will be admin users, referred as '**admins**'.    
&emsp;&emsp;&emsp;1.2.2.1. Admins should be able to **login** to the system.   
&emsp;&emsp;&emsp;&emsp;1.2.2.1.1. If the admin already has an account, s/he shall fill the username and password section to login.  
&emsp;&emsp;&emsp;&emsp;1.2.2.1.2. If the admin is new, s/he shall enter the system by using a admin **invitation code**.  
&emsp;&emsp;&emsp;1.2.2.2. Admins shall be able to check their **account settings**.  
&emsp;&emsp;&emsp;&emsp;1.2.2.2.1. Admins shall be able to change their password.  
&emsp;&emsp;&emsp;&emsp;1.2.2.2.2. Admins shall be able to change their profile photo.  
&emsp;&emsp;&emsp;&emsp;1.2.2.2.3. Admins shall be able to change their name and surname.  
&emsp;&emsp;&emsp;1.2.2.3. Admins shall be able to edit the **conversation graph**.      
&emsp;&emsp;&emsp;&emsp;1.2.2.3.1. Admins shall be able to manage **nodes**.  
&emsp;&emsp;&emsp;&emsp;&emsp;1.2.2.3.1.1. Admins shall be able to *add* new nodes.  
&emsp;&emsp;&emsp;&emsp;&emsp;1.2.2.3.1.2. Admins shall be able to *remove* nodes.  
&emsp;&emsp;&emsp;&emsp;&emsp;1.2.2.3.1.3. Admins shall be able to *edit* nodes.    
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.2.3.1.3.1. Admins shall be able to manage **templates** of a node.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.2.3.1.3.1.1. Admins shall be able to *add* new templates to a node.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.2.3.1.3.1.2. Admins shall be able to *remove* templates from a node.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.2.3.1.3.2. Admins shall be able to manage the **reply** of a node.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.2.3.1.3.2.1 Admins shall be able to edit the *reply sentence*.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.2.3.1.3.2.2 Admins shall be able to edit the *reply images*.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.2.3.1.3.2.3 Admins shall be able to edit the *reply buttons*.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.2.3.1.3.2.4 Admins shall be able to edit the *reply hyperlinks*.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.2.3.1.3.3. Admins shall be able to change the **parent** of a node.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.2.3.1.3.4. Admins shall be able to manage the **children** of a node.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.2.3.1.3.4.1. Admins shall be able to *add* new children to a node.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.2.3.1.3.4.2. Admins shall be able to *remove* children from a node.  
&emsp;&emsp;&emsp;1.2.2.4. Admins shall be able to **see/allow/block** users or comments.  
&emsp;&emsp;&emsp;&emsp;1.2.2.4.1. Admins shall be able to see all the comments made by Telegram Users.  
&emsp;&emsp;&emsp;&emsp;1.2.2.4.2. Admins shall be able to flag comments.  
&emsp;&emsp;&emsp;&emsp;1.2.2.4.3. Admins shall be able to see all the Telegram Users.  
&emsp;&emsp;&emsp;&emsp;1.2.2.4.4. Admins shall be able to block users.  
&emsp;&emsp;1.2.3. There will be moderator users, referred as '**mods**'.  
&emsp;&emsp;&emsp;1.2.3.1. Mods should be able to **login** to the system.   
&emsp;&emsp;&emsp;&emsp;1.2.3.1.1. If the mod already has an account, s/he shall fill the username and password section to login.  
&emsp;&emsp;&emsp;&emsp;1.2.3.1.2. If the mod is new, s/he shall enter the system by using a admin **invitation code**.  
&emsp;&emsp;&emsp;1.2.3.2. Mods shall be able to check their **account settings**.  
&emsp;&emsp;&emsp;&emsp;1.2.3.2.1. Mods shall be able to change their password.  
&emsp;&emsp;&emsp;&emsp;1.2.3.2.2. Mods shall be able to change their profile photo.  
&emsp;&emsp;&emsp;&emsp;1.2.3.2.3. Mods shall be able to change their name and surname.  
&emsp;&emsp;&emsp;1.2.3.3. Mods shall be able to see/allow/block users or comments.  
&emsp;&emsp;&emsp;&emsp;1.2.3.3.1. Mods shall be able to see all the comments made by Telegram Users.  
&emsp;&emsp;&emsp;&emsp;1.2.3.3.2. Mods shall be able to flag comments.  
&emsp;&emsp;&emsp;&emsp;1.2.3.3.3. Mods shall be able to see all the Telegram Users.  
&emsp;&emsp;&emsp;&emsp;1.2.3.3.4. Mods shall be able to block users.  

2. Non Functional Requirements   
&emsp;2.1 Response time shall be fast enough for an average dialog. (No more than 5 sec delay.)   
&emsp;2.2 App size shall be reasonable for mobile versions. (Say, less than 40mb)  
&emsp;2.3 It should be easy to use. (There is no training time for this app.)  
&emsp;2.4 It needs internet connection to work.  
&emsp;2.5 It shall restart less than 5 seconds in case of a failure.  
&emsp;2.6 Target devices are all devices that have internet connection and a browser;  

***

## Glossary

* **Admin User:** Alse referred as *admin*, any user that has the privilige of modifying the system.   
* **Action:** How to answer requests of the users in terms of the system
* **Bot:** Short for Book Bot / Chatbot.
* **Chatbot:** Our Book Bot which understands and answers chat messages.
* **Comment:** Telegram users's opinions about a certain book. 
* **Conversation Graph:** A preferred tree of the conversation. User may or may not follow the possible paths. The graph helps us with the performance, that is, we first search the templates that are more possible.  
* **Label:** Categorization of the books(?)
* **Log in (Sign in):** Registered users login to the system via e-mail or username and password.
* **Node:** A group of sentences that have approximately the same meaning. Nodes make up the *conversation graph*.  
* **Non-registered Admin:** An admin user that doesn't have an admin account yet but has an invitation code to create an admin account.
* **Rate:** Telegram user's ratings for a certain book, each rate is a number from 1 to 5. 
* **Recommendation:** suggesting books to the users according to the search parameters
* **Register (Sign up):** Signing up with an email or username and password.  
* **Reply:** Used to describe the Bot's replies. A reply can have a sentence, images, buttons or hyperlinks.  
* **System:** The software that is being developed.
* **Telegram User:** Also referred as *user*, any user that chats with the *Bot* through Telegram.  
* **Template:** Sentences that match the user sentences during chat.  
