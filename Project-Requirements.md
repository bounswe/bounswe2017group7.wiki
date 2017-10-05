### 1. Functional Requirements  
&emsp;1.1. System Requirements  
&emsp;&emsp;1.1.1. It shall use Telegram Chatbot API to communicate with *users* via Telegram.  
&emsp;&emsp;1.1.2. It shall use Google Books API and/or Goodreads API to gather information about books.  
&emsp;&emsp;1.1.3. It shall have different types of users.  
&emsp;&emsp;&emsp;1.1.3.1. There shall be a generic *user* type, which is the type that allows users to chat with the *bot* through Telegram.  
&emsp;&emsp;&emsp;1.1.3.2. There shall be an *admin* type, which is the type that allows admins to manage the *conversation graphs*, edit *templates* and *nodes* and modify everything in the system.    
&emsp;&emsp;&emsp;1.1.3.3. There shall be a *moderator* type, which is the type that allows mods to see and flag comments, see and block users.    
&emsp;&emsp;1.1.4. It shall be able to understand the requests from the natural language. This will be done by using an *nlp tool*.     
&emsp;&emsp;&emsp;1.1.4.1 It should provide the user with button options to choose from.     
&emsp;&emsp;&emsp;1.1.4.2 It should provide the user with photos of books.     
&emsp;&emsp;&emsp;1.1.4.3 It should provide the user with hyper links of the books.     
&emsp;&emsp;1.1.5. It shall hold a *database* for feedbacks, user information and conversation graph data.    
&emsp;&emsp;1.1.6. It shall have a *conversation graph* to have a general track of the conversation.    
&emsp;1.2. User Requirements  
&emsp;&emsp;1.2.1 There will be Telegram users, referred as '**users**'.    
&emsp;&emsp;&emsp;1.2.1.1. User shall be able to get information about books.  
&emsp;&emsp;&emsp;&emsp;1.2.1.1.1. User shall be able to find books.  
&emsp;&emsp;&emsp;&emsp;&emsp;1.2.1.1.1.1. User shall be able to **filter** books by a given specification.  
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
&emsp;&emsp;&emsp;&emsp;1.2.1.2.1. User shall be able to **rate** a book.  
&emsp;&emsp;&emsp;&emsp;1.2.1.2.2. User shall be able to **comment** on a book.  
&emsp;&emsp;&emsp;1.2.1.3 User shall be able to get book recommendations.    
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
&emsp;&emsp;&emsp;&emsp;&emsp;1.2.2.3.1.4. Admins shall be able to *search* for specific nodes.        
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.2.3.1.3.1. Admins shall be able to train the nlp for a specific node.  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1.2.2.3.1.3.1.1. Admins shall be able to *add* new templates for a node.  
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

### 2. Non Functional Requirements   
&emsp;2.1. **Speed**  
&emsp;&emsp;2.1.2. Response time shall be fast enough for an average dialog, that is, no more than 5 seconds.   
&emsp;2.2. **Size**  
&emsp;&emsp;2.2.1. Bot shall use Telegram interface, therefore it doesn't require any additional installation space.  
&emsp;&emsp;2.2.2. Admin panel shall be a website, therefore it doesn't require any additional installation place.  
&emsp;2.3. **Usage**  
&emsp;&emsp;2.3.1. Bot shall be easy to use, there shall be no training time.  
&emsp;&emsp;2.3.2. Bot shall understand natural language.    
&emsp;2.4. **Requirements**  
&emsp;&emsp;2.4.1. Bot needs internet connection to work.  
&emsp;&emsp;2.4.2. User needs the Telegram app and a Telegram account to chat with the Bot.  
&emsp;2.5. **Failures**  
&emsp;&emsp;2.5.1. If Bot fails to understand a sentence, it shall offer possible answers as a recovery strategy.  
&emsp;&emsp;2.5.2. If Admin Panel website crushes, it shall be recovered within a couple of hours.  
&emsp;&emsp;2.5.3. If database fails, it shall be recovered with a back-up version.  
&emsp;2.6. **Target devices**  
&emsp;&emsp;2.6.1. Bot shall work on any mobile device that has the Telegram app.  
&emsp;&emsp;2.6.2. Bot shall work on any device that can connect to Telegram web app via any browser.  
&emsp;&emsp;2.6.3. Admin panel shall work on any device that has a browser.     
&emsp;2.7. **User Satisfaction**  
&emsp;&emsp;2.7.1. Bot shall keep track of its book recommendations.  
&emsp;&emsp;2.7.2. Bot shall check the previous book recommendations for any ratings from the user.  
&emsp;&emsp;2.7.3. Bot shall get the satisfaction ratio using the ratings for previously recommended books.     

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
