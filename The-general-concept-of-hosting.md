
## The Front-end to Back-end connection basics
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


## Hosting
Various scenarios can occur when you try to host depending on the restrictions imposed by the hosting provider and various other constraints and issues that can occur.
Eg: 
- When creating a free account on `webhostmost.com`, `SMTP` service is disabled. So if you want to send emails, you will have to use a different platform to do so.
- `webhostmost.com` allows storage only upto 125mb on a single account. To overcome this, you can either create a new account and create a connection between the two machines or if you are going to store images, you can store the images on `Google drive` using `Google drive API`. There are other alternatives to `Google drive` such as `Cloudnary`.  

## Scenario 1: Hosting everything on a single machine.
This is the easiest way and is very typical when you are going to be using PHP to develop websites. Both your backend code and the database live on the same machine. 

Here the MySQL database is accessible via `localhost` as both the database and the code accessing it are on the same machine. Again, I am just using PHP as an example, the concept is the same when connecting to a database on the same machine as the backend code. 

So your database connect code looks like:

`host` = `localhost`

`username = xyz`

`password` = `xyz`

`database` = `db_name`

Providers like `infinityfree.com` allow only this kind of hosting ie, only the code that lives on the same machine as the database can access the database. However, `webhostmost.com` is more flexible in this matter, and allows external hosting. 