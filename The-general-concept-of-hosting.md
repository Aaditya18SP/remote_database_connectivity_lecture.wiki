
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

***


# Hosting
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

`database` = `your_db_name`

Providers like `infinityfree.com` allow only this kind of hosting ie, only the code that lives on the same machine as the database can access the database. However, `webhostmost.com` is more flexible in this matter, and allows code living on other machines to access the database on its machine. 

- If you return HTML, CSS, JS from the server, then you are following the [Server-side rendering](https://github.com/Aaditya18SP/remote_database_connectivity_lecture/wiki/The-general-concept-of-hosting#1-server-side-rendering-not-applicable-for-mobile-apps) method. 

- If you return JSON data from the server to the client, then you are following the [API](https://github.com/Aaditya18SP/remote_database_connectivity_lecture/wiki/The-general-concept-of-hosting#2-using-apis-applicable-for-both-mobile-apps-and-websites) method.

- Or you could be using a mix of the two.


![Same machine hosting image](https://raw.githubusercontent.com/Aaditya18SP/remote_database_connectivity_lecture/refs/heads/main/images/db_connect_localhost.png) 


## Scenario 2: Database and Backend code reside on different machines.
In this scenario, the database (could be MongoDB or MySQL) reside on one machine and the backend code (usually NodeJS but it can PHP as well) resides on a completely different machine. Both the machines can be provided by different hosting providers.

An example to hammer it home:
When you host `MongoDB` on a machine provided by `MongoAtlas`, say `Machine A` and you deploy the backend code using `Vercel` , which lives on a different machine , say `Machine B`. So in this scenario, the `Machine B` has to access `MongoDB` on `Machine A` and then return the fetched data or message to the client. 

Hence, `Machine A` has to allow access to `Machine B`. This is done in `Network Access` tab in `MongoAtlas` by adding ip-address `0.0.0.0` as hosts.

The same concept can be applied to `MySQL` and `NodeJS`. Consider that `NodeJS code` lives on `Machine B` provided by `render.com` and `MySQL` resides on `Machine A` provided by `webhostmost.com`. So, in order to access data stored in `Machine A` from `Machine B`, you need to allow access to `Machine B`. This is done by adding a user from the `manage users tab under SQL Database Manager` with access from any ip-address using the '%'(equivalent to giving 0.0.0.0 in MongoAtlas) in the hosts. Then give full-access to this user, for your database, and voila! You will be able to access the data in the `MySQL` database from `Machine A`. 

Here the database connection credentials become:

'host': `provided by Machine A` (for webhostmost its `server3.webhostmost.com` - may be different for you, please cross-check)
`username`: `new_added_user`
`password`: `password_for_new_user`
`database_name`: `your_db_name`

The same concept again can be applied to `PHP` and `MySQL`, where `PHP` code lives on `Machine B` provided by `webhostmost.com` and `MySQL` lives on `Machine A` again provided by `webhostmost.com` (using two different accounts for webhostmost.com). The rest is the same as above, where you create a user, with access from any ip-address using '%' (equivalent to giving 0.0.0.0 in MongoAtlas) in the hosts, and then giving full access to this user, for you database. 

The database connection credentials is the same as above.

You see the pattern right. Database on one machine, backend code on the other, give access of the database to the backend code, by allowing access from any ip-addresss and your code works!!. And this can concept can be extended to Flask (python framework) + MySQL, Flask+MongoDB, PHP+MongoDB, Java(spring boot) + MySQL, SpringBoot+MongoDB, and any possible language that you want. 

- If you return HTML, CSS, JS from the server, then you are following the [Server-side rendering](https://github.com/Aaditya18SP/remote_database_connectivity_lecture/wiki/The-general-concept-of-hosting#1-server-side-rendering-not-applicable-for-mobile-apps) method. 

- If you return JSON data from the server to the client, then you are following the [API](https://github.com/Aaditya18SP/remote_database_connectivity_lecture/wiki/The-general-concept-of-hosting#2-using-apis-applicable-for-both-mobile-apps-and-websites) method.

- Or you could be using a mix of the two.

***Note: Please check the documentation of the specific platform like MongoAtlas or Webhostmost on how to allow access from any ip-address and allow access from specific ip address*** 


![separate machines image](https://raw.githubusercontent.com/Aaditya18SP/remote_database_connectivity_lecture/refs/heads/main/images/external_db_connect.png) 
