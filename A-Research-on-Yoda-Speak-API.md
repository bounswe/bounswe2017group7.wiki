# A Research on Yoda Speak API
***
## What is an API?

To be able to comprehend the Yoda Speak API, one needs to know what an API stands for. API is the abbreviation for Application Programming Interface. “API is a precise specification written by providers of a service that programmers must follow when using that service,” Kevin Stanton says. “It describes what functionality is available, how it must be used and what formats it will accept as input or return as output.”<sup>1</sup> More proper definition for it would be that “API is a set of clearly defined methods of communication between various software components.”<sup>2</sup> This means that when programs need to communicate with each other, APIs let them do so. In other words, APIs allow you to write applications that use other applications.

## Some Widely Known API Examples

[Fatih]

## Who is Yoda?

[Ebru]

## Yoda Speaks in a Different Syntax

As it’s known from the series, Yoda speaks in a very strange order. The first conversation between Luke and Yoda says it all. When Luke says “I’m looking for someone,” Yoda replies “Looking? Found someone, you have, I would say?” Most-spoken languages in the world are constructed in the same manner: subject, verb and object. But Yoda forms his sentences in a very unusual way: object, subject and verb. Some examples would be “Much to learn, you still have.” or “Lost a planet, Master Obi-Wan has.” Sometimes Yoda also speaks in regular order. This odd-mix makes him kind of unpredictable and more alien-like.

## Some Examples

[Melih]

## What is Yoda Speak API?

Yoda talks a little different language than formal English. So, Yoda Speak API helps to converting from formal English to Yodish. The service accepts user-submitted text and returns a translation. Output text rephrases jokes, email text, song lyrics, etc. API methods support submission of a text string or passage and return a translated version. This is the link where you can find the Yoda API, [https://market.mashape.com/ismaelc/yoda-speak](https://market.mashape.com/ismaelc/yoda-speak). This is the code snippet that includes necessary http request in Java language:

// These code snippets use an open-source library. http://unirest.io/java

HttpResponse<String> response = Unirest.get("https://yoda.p.mashape.com/yoda?sentence=You+will+learn+how+to+speak+like+me+someday.++Oh+wait.")
.header("X-Mashape-Key", "<required>")
.header("Accept", "text/plain")
.asString();

## Some Cases to Avoid (or to Pay Attention)

Using single word sentences doesn’t give any result because there is nothing to change in the structure of sentences. However, long sentences might result to total garbage so there are some cases to pay much attention or to avoid using them.
At first, proper punctuation is very important(commas, apostrophes etc.) in order for this API to work. Second point is English grammar, API cannot process the sentence unless it is written with proper grammar. Another point is the rule of dividing the sentence into the clauses, user should use commas after using conjunctions. The last thing that needs to be avoided is parentheses, the API most likely doesn’t work properly with a sentence which contains parentheses. 

## Where Can We Use Yoda Speak API?

[Seckin]

## What Do People Think About Yoda Speak API?

[Akin]

## What Do We Think About This API?

[Irmak]

### References:
<sup>1 http://sproutsocial.com/insights/what-is-an-api/ </sup>    
<sup>2 https://en.wikipedia.org/wiki/Application_programming_interface </sup>
<sup>3 https://market.mashape.com/ismaelc/yoda-speak </sup>