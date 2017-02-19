*Note: This page is a draft. Will be updated.*

1. Functional Requirements  
	1. System side   
		1. It shall use Telegram Chatbot API
		1. It shall use Google Books API and/or Goodreads API  
		1. It shall have a use profile structure.  
			1. Guests shall be able to search for books and read feedback. 
			1. Logged in users shall be able to comment and give feedback.   
		1. It shall be able to understand the requests from the natural language.  
		1. It shall hold a database for feedbacks   
	1. User side  
		1. User shall get information about books.
			1. User shall filter the books;
				1. By name
				1. By genre  
				1. By language  
				1. By price  
				1. By author  
				1. By publish date  
				1. By publisher  
                                1. By newest  
                                1. By bestseller
 			1. User should be able to find books by famous quotes.  
			1. User should be able to find bestseller books of a given time.  
			1. Found books shall be sorted by;
				1. Popularity  
				1. Alphabetically
				1. Publish date
		1. User shall give information about books.
			1. User shall rate a book by;
				1. Overall experience
				1. Translation quality
				1. Price (is it worth the price?)
			1. User shall comment on a book.
				1. User shall comment on a spesific page or quote.
1. Non Functional Requirements  
	1. Response time shall be fast enough for an average dialog.  
	1. App size shall be reasonable for mobile versions. (Say, less than 40mb)
	1. It should be easy to use. Training time should be less than 2 mins.
	1. It needs internet connection to work.
	1. It shall restart less than 5 seconds in case of a failure.
	1. Target devices are all devices that have internet connection and a browser.