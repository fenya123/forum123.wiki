## What is a "user session"?

When we talk about user sessions in the context of web application, the word "session" has a following meaning:
user session is a sequence of user's actions he is doing while interacting with application.

Here is an example - user "John" buys something online:

  1. add item "chair" to the basket
  2. add item "table" to the basket
  3. go to the basket to see added items
  4. make a payment

This is the simple sequence of John's actions in our website, they all tied together because all of them are from the same user. Let's imagine that our web application has a lot of users online, and all of them buy something right now. It means that each of them has its own basket with its own items in it.

So when we get an HTTP request in our backend side we need to understand what user sent this request. If request of storing "chair" item was sent by "John" we need to place it to the John's basket. If Bob sent a request to get items in his basket, we need to return him only items which Bob added to its own basket.

Therefore we need to keep track of each user's actions to know how to respond for their requests correctly - we need some sort of "session management" on the backend.


## How to manage user session on the backend?

Let's talk about implementation - how we can keep track of each user's actions on the backend and respond them depending on previous user's actions.

First of all, let's look at the database schema for the app:
```
User:
    - id (integer, unique, required)
    - name (string, unique, required)  # "John" for example

Item:
    - id (integer, unique, required)
    - name (String, required)  # "Chair" for example

Basket:
    - id (integer, unique, required)
    - user_id (foreign key to "User.id")
    - item_id (foreign key to "Item.id")
```

Looking at this database schema we see that it can store all information we need for each user. So if "John" wants to look at his basket items we need to do something like
```
johns_basket_item_ids = SELECT item_id from Basket WHERE user_id={john_id};
```
Yep, to get item names we need to make JOIN for Basket and Item tables, but we will not go deep into that. For simplicity let's think that it's enough to get at least item ids from John's basket.

And the only one question remains here - how can we know that request for basket items was sent from John?
If Bob wants to get its basket items it will make a same request, how can we know that we need to get items only for Bob's basket?

It will be very easy for us if the HTTP request we get from browser had some user identificator (user id or something else), so that we can exactly know who sent this request, and we can get items for exact this user.

And we can achieve that - we can ask a browser to send us a some special data with every request. For example, we can ask John's browser to send us John's id with every request, also we can ask Bob's browser to send us Bob's id with every request. This can be achieved using browsers feature called "Cookies". 


## What  "Cookies" are and how to use them?

Let's look at one more example - some user works with our website under his account:
  1. user signing in, puts its username and password into form and submits
  2. user goes to any page of our website and expect to see its username at the top right corner

Again if we assume that there are a lot of users working with our website at the same time, we need to render a different username for different users. If John is signed in we need to render "John" for any page he visits. At the same time "Bob" is signing in and we need to render "Bob" for any page Bob visits. But how do we know which user sent us a request for a page? Is it Bob or John or somebody else? As we mentioned earlier we have an ability to force each user's browser to send us some identificator, which we can use to define what user sent a request.
Each web browser has an ability to store so called "cookie" - its just some data which browser will add to any further request it sends to backend. Browser gets this cookie data from HTTP header `Set-Cookie: <some data>` which backend can add to response.

So when user submits the form, backend validates user's credentials and sends a response (redirect to index page for example). Backend can add to this response http header `Set-Cookie: user_id={user_d}`, where `{user_id}` is the actual id of user got from the database by its credentials.

After browser get redirect response with `Set-Cookie` header it will remember the data from the header. All further requests from this browser will contain a `Cookie: <some data>` header with data got from `Set-Cookie` header.

So after John is signed in, all requests from its browser will contain header `Cookie: user_id=42` and we can use this id on the backend to understand which user sent a request.


## Shortly speaking:

1. user submits the form and browser sends `POST` request with form data
2. backend will check user credentials and if they are correct return a response with header `Set-Cookie: user_id=42`
3. browser gets response from the server, renders new page and remembers cookie data from `Set-Cookie` header
4. same user goes to another page and his browser sends `GET` request for another page and adds a `Cookie: user_id=42` to the request
5. backend parses user id from `Cookie` header of the request, uses id to get a user name from the database and returns a page with correct user name in it.

So when different users interact with our application at the same time, their browsers send requests with different `user_id`s in `Cookie: user_id=...` header. And backend can understand what user sent the request.

-----------------------------------------------------------------------------------------------------------------------

## Some quotes from [wikipedia](https://en.wikipedia.org/wiki/HTTP_cookie)

### Origin of the name:

The term cookie was coined by web-browser programmer Lou Montulli. It was derived from the term magic cookie, which is a packet of data a program receives and sends back unchanged, used by Unix programmers.[6][7] The term magic cookie itself derives from the fortune cookie, which is a cookie with an embedded message.[8]

### Session management:

Cookies were originally introduced to provide a way for users to record items they want to purchase as they navigate throughout a website (a virtual shopping cart or shopping basket).[10][11] Today, however, the contents of a user's shopping cart are usually stored in a database on the server, rather than in a cookie on the client. To keep track of which user is assigned to which shopping cart, the server sends a cookie to the client that contains a unique session identifier (typically, a long string of random letters and numbers). Because cookies are sent to the server with every request the client makes, that session identifier will be sent back to the server every time the user visits a new page on the website, which lets the server know which shopping cart to display to the user. 

### Setting a cookie

Cookies are set using the Set-Cookie header field, sent in an HTTP response from the web server. This header field instructs the web browser to store the cookie and send it back in future requests to the server (the browser will ignore this header field if it does not support cookies or has disabled cookies).

As an example, the browser sends its first HTTP request for the homepage of the www.example.org website:
```
GET /index.html HTTP/1.1
Host: www.example.org
...
```

The server responds with two Set-Cookie header fields:

```
HTTP/1.0 200 OK
Content-type: text/html
Set-Cookie: theme=light
Set-Cookie: sessionToken=abc123; Expires=Wed, 09 Jun 2021 10:18:14 GMT
...
```

The server's HTTP response contains the contents of the website's homepage. But it also instructs the browser to set two cookies.

Next, the browser sends another request to visit the spec.html page on the website. This request contains a Cookie header field, which contains the two cookies that the server instructed the browser to set:
```
GET /spec.html HTTP/1.1
Host: www.example.org
Cookie: theme=light; sessionToken=abc123
...
```
This way, the server knows that this HTTP request is related to the previous one.


***


Also [this](https://stackoverflow.com/questions/3804209/what-are-sessions-how-do-they-work#answer-38865458) stackoverflow answer may help to understand.