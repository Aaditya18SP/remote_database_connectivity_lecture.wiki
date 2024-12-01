# PHP + MySQL hosting
This can be done on 2 platforms:
1. [webhostmost.com](https://webhostmost.com/)
1. [infinityfree.com](https://www.infinityfree.com/)

Assuming that you have a working project on your local machine and that you have a`.sql` file for your database and a `.zip` file for your `PHP` files. If you don't have the `.sql` file, use the export option from `phpmyadmin`. Then follow the steps below.


## 1. Webhostmost
 
Steps:
1. Signup and create a account. 
- No need to mention actual details.
- Verify your email before proceeding forward.
2. Order a new service -> click on `free plan`-> Select `Mumbai` -> select `upi/credit card/debit card` -> checkout.
3. Once you have successfully ordered the new service, you will receive an email with all your credentials for `ssh`, `admin panel login`, `email server username and password`, etc.
4. Back on webhostmost.com, go the `direct admin panel`.
- The only 2 tabs we will be needing here are the `Database management` and `Files management`.
5. First go `Database management` -> `SQL Database Management` and create a new database by entering a name for it. 
- Note the credentials by copying them in your notepad.
6. Go to `Database Management` -> `phpmyadmin`. Select your database and import your `.sql` file.
7. Come back to the admin panel, and go to `Files Management`.
8. Go to `domains` -> `yourdomain.freewebhostmost.com` -> `public_html`. Upload your `.zip` file here and extract it. 
- If your want, you can rename the extracted folder. Make sure it doesn't have any spaces. Make it easier to type. 
9. Change your database connection credentials by using the ones that you copied in your notepad.
10. Open a new tab and enter the url => `yourdomain.freewebhostmost.com/`. Your should get a page saying everything works fine and a lot of documentation from webhostmost.com. If you get this page, then everything is working fine. 
11. In the url, type `yourdomain.freewebhostmost.com/extracted_folder_name/home_page_name.php`. You should see your website. Use it and check whether everything is working fine.
- if your home page is named 'index.php' then no need to enter the 'home_page_name.php'. It will automatically display the home page.


### Known issues
1. Problem: No such website/ Cannot access
- Solution: Enter ***http*** instead of ***https***
- check whether you are getting any response when you enter `yourdomain.freewebhostmost.com` in the url. If you are getting that "everything works fine" and a webpage, then you need to check your code. Else, you need to wait less than 48 hours in order for the DNS records to update themselves.

***


## 2. Infinity Free

_*Less preferred method due to common issues faced when uploading website files_

Steps:
1. Create an account. Login. 
2. Then start to create an free hosting account->Choose a subdomain->create.
3. Create SSL certificate for your website
- Click on `Free SSL certificate` tab -> enter your domain -> click on `set up cname records` -> wait for a few hours -> when the status is ready, generate the certificate -> then after some time the ssl certificate will be valid. SSL certificate is important for accessing the website via HTTPS.  
4. Create a new database and import data.
- Go to `control panel`-> `MySQL databases` ->enter a name -> create
- To import data into the database. Go to `phpmyadmin` -> import your `.sql` file. 
5. Upload your website files. 
- On your control panel again, go to `File manager`. Upload your `.zip` file inside the `ht_docs` folder and extract it.
6. Change the database connection credentials. Refer the control panel for the credentials.
7. Check whether everything is working.
8. If you just created your account, wait for approx 72 hours to be able to see your website.

***

# Want more help?

1. Refer the docs for any additional issues. Remember RTFM (Read the Friendly manual) that comes with the platform. All answers to your problems are in the manual. 
- [Webhostmost Documentation Link](https://docs.webhostmost.com/)

2. More resources
- [Infinity free creating account and setting up SSL certificates. View the first 7 mins](https://www.youtube.com/watch?v=GY0LWTXeZ78)
- You will find videos for webhostmost.com along with their documentation.

3. If you are still facing issues and want help, raise an issue in the `Issues` tab of this github repository [here](https://github.com/Aaditya18SP/remote_database_connectivity_lecture/issues).

