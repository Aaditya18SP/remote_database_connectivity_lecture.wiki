# Pre-requisites
1. You have the `.sql` file for your database.
2. You have a github account

# Technologies used
1. ExpressJs for backend
2. Webhostmost.com for hosting MySQL database
3. Render.com for hosting the NodeJS backend. You can use Vercel or any other platform you are comfortable with. 

_Note: You can host the `NodeJS` backend on `webhostmost.com` as well, just keep in mind the space constraints._

# Steps

A. **Deploying database on webhostmost.com**

1. Signup and create a account. 
- No need to mention actual details.
- Verify your email before proceeding forward.
2. Order a new service -> click on `free plan`-> Select `Mumbai` -> select `upi/credit card/debit card` -> checkout.
3. Once you have successfully ordered the new service, you will receive an email with all your credentials for `ssh`, `admin panel login`, `email server username and password`, etc.
4. Back on webhostmost.com, go the `direct admin panel`.
- The only  tab we will be needing here is the `Database management`.
5. First go `Database management` -> `SQL Database Management` and create a new database by entering a name for it. 
- Note the credentials by copying them in your notepad.
6. Go to `Database Management` -> `phpmyadmin`. Select your database and import your `.sql` file.
7. Adding a user that has external access to the database.
- Go to `SQL Database Management`-> `Manage Users` in the top right corner.
- give a name and password -> click `create`.
- Note down the username and password.
- The new user will pop up in the `Users list` just above. Click `Manage` next to the newly added user.
- Scroll down to `Access databases` section and select your database by clicking on the dropdown. Hit `Grant Access`.
- Continue to scroll down to `Allowed Hosts` section. Here in the input field type `%` and click on `Add Host`.
- Then from the `Allowed Hosts` list, remove the `localhost` option.
8. Connecting to the database from your local machine. 
- Enter the database credentials in your code. It would look something like this:-
`host` = `server3.freewebhostmost.com` (check this in your email provided by webhostmost that has your other credentials in it)
`user` = `your newly created user`
`password` = `password for that user`
`database name` = `the name of your database created on webhostmost`
9. Run the code on your machine and check whether you can access the database.
10. If successful, then move on deploying your backend.

Additional step: It is advised to store your database credentials in an `.env` file.


B. **On Render.com** 

1. Sign in using your github account. Verify if asked to do so.
2. After successfully signing in, you will arrive at the home page.
3. Create a new web-service. 
- Click on `New` in the right hand corner -> select `web service`.
- Enter the name of the web-service. 
- Select the git branch to deploy here. (Eg: you can have 2 branches in your github. One is main ie production and another one is development)
- Select region as `Singapore` since it is closest to you. 
- Select the directory in which your `package.json` is the direct child. If it is the root directory then leave it blank.
- Enter your build command. Eg: npm install 
- Enter your start command. Eg: npm start 
- Select free instance.
- Add environment variables, if your are using them or skip.
- Deploy web service.
4. Then the project will be deploy automatically using the latest changes from github. 
5. ***Everytime you push new changes to this branch, the changes will be auto deployed.***
6. Test whether the project is working. 
- You can use simply test your APIs in the browser by entering the URL.
- Or you can use Postman or any other API client. 
- You can see the results on the frontend as well.

# Note
1. This can be generalized to any technology that you want to deploy along with MySQL.

# Want more help?

1. Refer the docs for any additional issues. Remember RTFM (Read the Friendly manual) that comes with the platform. All answers to your problems are in the manual. 
- [Webhostmost Documentation Link](https://docs.webhostmost.com/)
- [Render docs](https://render.com/docs)

2. More resources
- [Hosting on render- Youtube video](https://www.youtube.com/watch?v=lOZYGjKsFEU)
- You will find videos for webhostmost.com along with their documentation.

3. If you are still facing issues and want help, raise an issue in the `Issues` tab of this github repository [here](https://github.com/Aaditya18SP/remote_database_connectivity_lecture/issues).
