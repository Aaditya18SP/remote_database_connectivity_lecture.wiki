# Deploying a project for no cost

The repository explains how to host your project (backend) using common technologies such as PHP+MySQL, NodeJS+MongoDB and NodeJS+MySQL. So lets dive into it.

## What is hosting?
Hosting your project simply means that you are renting a computer, that can run 24x7x365, so that your project is accessible anytime and anywhere, since running your local machine 24x7x365 might not be feasible. Hence, you go for a provider that can provide such services.

## Points to note before hosting
The approaches and providers that we are going to cover in this repository are not the only ways to host your project. Since, we are going for free of cost hosting, you will face multiple restrictions such as storage limit, database limit, no external access for the database and many more. So, you will have to be creative in order to go around those issues (eg: on Webhostmost.com, you have a storage limit of 125mb, so if you exceed this limit, then you might have to create multiple accounts and hence connect those computers together in order to overcome the storage limit.). _We will mention additional tips wherever possible._

Remember, the main thing is to understand the concept behind hosting, which can be generalized to any technology, any platform and any hosting provider. As you get the experience of hosting using different providers, you will notice a lot of similarities between them. So, have patience, and it can seem overwhelming at first but with time you will get the hang of it.

So with that in mind, lets get into it. :))

## Front-end to Back-end connection basics
There are 2 major ways you can connect you front-end and back-end in your project:-
1. Using server side rendering(SSR)
2. Using APIs.

### 1. Server Side Rendering (Not applicable for mobile apps)
This basically means that you request a webpage from the server, the server builds the webpage and returns the HTML, CSS and JS files. Sounds like how PHP works,doesn't it? 

Well, this can also be done using NodeJs and ExpressJS (namely using `.ejs` files). The concept is the same, the only thing that differs is the language.

Eg: You visit a travel booking website and search for *Bali*. Hence, this request is sent to the backend, where, in this case, PHP will fetch all the hotels and packages for *Bali*, insert it into the webpage, and then return the finished HTML, CSS and JS pages back to you. 
So here the entire page reloads and the information is updated. 


### 2. Using APIs (Applicable for both mobile apps and websites)
Another way the front-end and back-end can talk to each other is via APIs. So what happens here is that, the frontend has the HTML, CSS and JS files but the data is missing in it or you want to update the information.

Hence, instead of entire HTML,CSS and JS files being sent by the server, the server only sends JSON data, which the frontend uses and then updates the information on the webpage. 

Eg: You visit a travel booking website and search for *Bali*. Your computer requests the server and the server responds with JSON data including all the data related to Bali. Then the frontend uses this JSON data and builds the frontend again and you see the search results for *Bali*.

For using APIs, you can use any backend language. You can use HTML, CSS , JS and PHP and create a website using either of the two methods. Its Exciting, isn't or you can be utterly confused. Don't worry, just stick to what you know and try to think which method you are using.

_**NOTE: When you use PHP and AJAX, you are basically using a hybrid approach where you initially request the whole web page and the update the information of certain parts of a webpage using AJAX.**_

_**This can be done in other technologies as well. The concept remains the same.**_

So after you have understood that, lets jump into hosting.
## Index
1. [Hosting PHP+MySQL]()
2. [Hosting NodeJS+MongoDB]()
3. [Hosting NodeJS+MySQL]()