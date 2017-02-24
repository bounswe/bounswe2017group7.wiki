*Note: This page is a draft. Will be updated.*
<ol>
 <li> Functional Requirements</li>
<ol>
	 <li> System Requirements </li>
<ol>
<li>It shall use <i>Telegram Chatbot API</i></li>
<li>It shall use <i>Google Books API</i> and/or <i>Goodreads API</i></li>
<li> It shall have a use profile structure. </li>
<ol>
  <li>Guests shall be able to <b>search for books</b> and <b>read feedback</b>.</li>
  <li>Logged in users shall be able to <b>comment</b> and <b>give feedback</b>.</li></ol>
<li> It shall be able to understand the requests from the natural language.</li>  
<li> It shall hold a database for feedbacks </li>
<ol><li>Conservation Graph </li></ol>
</ol>
<li>User Requirements  </li>
<ol>
                  <li> User shall get information about books.</li>
			<ol> <li>User shall <b>filter</b> the books;</li>
				<ol><li> By name </li>
				<li> By genre  </li>
				<li> By language </li> 
				<li> By price  </li>
				<li> By author  </li>
				<li> By publish date </li> 
				<li> By publisher </li>
				<li> By newest</li>
				<li> By bestseller</li></ol>
 			<li> User should be able to find books by famous quotes. </li> 
			<li> User should be able to find bestseller books of a given time.</li>
			<li> Found books shall be <b>sorted</b> by </li>
                           <ol><li> Popularity </li> 
                               <li> Alphabetically </li>
                               <li> Publish date </li></ol>
                    </ol>
	        <li> User shall give information about books.</li>
	  <ol><li> User shall <b>rate</b> a book by;</li>
			        <ol><li>Overall experience</li>
				<li>Translation quality</li>
				 <li>Price (is it worth the price?)</li></ol>
		<li> User shall <b>comment</b> on a book.</li>
			<ol><li>User shall <i>comment on a spesific page</i> or quote.</li></ol>
 </ol></ol>
<li>Admin Requirements  </li>
<ol>
<li> Admins should be able to login to the system </l>
<li> Admins should be able to create, edit and delete templates </l>
</ol> 
</ol>

<li> Non Functional Requirements  </li>
	<ol><li>Response time shall be <i>fast</i> enough for an average dialog. </li> 
	<li> App size shall be reasonable for mobile versions. (Say, less than 40mb)</li>
	<li> It should be <i>easy to use</i>. Training time should be less than 2 mins.</li>
	<li> It needs internet connection to work.</li>
	<li> It shall restart less than 5 seconds in case of a failure.</li>
	<li> Target devices are all devices that have internet connection and a browser.</li></ol>
</ol>