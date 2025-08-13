# Creating-a-new-environment-for-Woo-commerce-Website-deploymennt-

This will be done using XAMPP. Easiest method is to use different ports.

## Steps

1. Stop Apache in XAMPP.
   ![alt text](image.png)

![alt text](image-1.png)

2. Go to XAMPP Control Panel → Apache → Config → httpd.conf
   ![alt text](image-2.png)

3. Find the line Listen 80 and add Listen 8081 below it.  
   ![alt text](image-3.png)

4. Save the document and close the text editor.
5. Start Apache.
   In XAMPP Control Panel, click Start next to Apache
   Apache should start successfully
   ![alt text](image-4.png)
6. Test It Works

Go to your browser
Test your existing site: localhost/wordpress/ (should still work)
Test the new port: localhost:8081/ (should show XAMPP dashboard)
![alt text](image-5.png)

6. Create Your New Project

find the location of your htdocs from yoour first installation. fo me it was F:\wordpress\htdocs. others may have it in C:\xampp\htdocs\ Mine is F:\wordpress\htdocs
Create a new folder called website3 in F:\wordpress\htdocs
Access it via: localhost:8081/website3/

![alt text](image-6.png)

7. Download WordPress

Go to wordpress.org/download
Click Download WordPress (it's a .zip file)
Save it to your Downloads folder

8. Copy the downloaded folder to a new folder you create in downloads or any where of your choice.

9. Extract all contents of the wordpress folder (not the folder itself)
10. Copy all these files to: F:\wordpress\htdocs\website3\
    ![alt text](image-7.png)
11. The website3 folder should now contain files like:

wp-admin (folder)
wp-content (folder)
wp-includes (folder)
wp-config-sample.php
index.php
And many other files

![alt text](image-8.png)

12. Create a New Database

Open your browser and go to: localhost/phpmyadmin
![alt text](image-9.png)
Click Databases tab
In "Create database" field, type: website3_db
Click Create
![alt text](image-10.png)

![alt text](image-11.png)

13. Start WordPress Installation

Go to: localhost:8081/website3/
You should see the WordPress installation screen
Click Let's go!
![alt text](image-12.png)

![alt text](image-13.png)

![alt text](image-14.png)

14. Database Connection
    Enter these details:

Database Name: website3*db
Username: root
Password: (leave blank)
Database Host: localhost
Table Prefix: wp* (keep default)
![alt text](image-15.png)

![alt text](image-16.png)

15. Fill in these fields:

Site Title: Enter whatever you want to call your website (e.g., "My New Website", "Test Site 2", "Learning WordPress", etc.)
Username: Choose your admin username (e.g., "admin", "myusername", or your name - avoid "admin" for security, but it's fine for local development)
Password: WordPress has generated a strong password for you (S#%^gnMf9)GVxnbIW4). You can:

Keep it (recommended for security) - just copy it somewhere safe
Or change it to something you'll remember easier for local development

16. Important Notes:

Write down your username and password - you'll need these to log into your WordPress admin
The password shows "Strong" which is good for security
You can always change these settings later from the WordPress dashboard 17. WordPress installations will run:

Original site: localhost/wordpress/
New site: localhost:8081/website3/

18. Copy localhost:8081/website3/ to the browser

# Get your WordPress Environment Ready.

see guide https://www.youtube.com/watch?v=IfBqRAOocgM

1. Delete all plugins for the environment.
2. Delete all pages for the environment.
3. Delete all post for the environment.
4. Delete trash for the post.
5. Delete trash for the pages.
6. Install and activate Astra theme or any theme of your choice.
7. Delete all other themes.
8. Install and activate Elementor plugin
9. Set the Global color. Click appearance, customize,

…or create a new repository on the command line

echo "# Creating-a-new-environment-for-Woo-commerce-Website-deploymennt-" >> README.md

git init

git add README.md

git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/AforOdoma/Creating-a-new-environment-for-Woo-commerce-Website-deploymennt-.git
git push -u origin main
…or push an existing repository from the command line
git remote add origin https://github.com/AforOdoma/Creating-a-new-environment-for-Woo-commerce-Website-deploymennt-.git
git branch -M main
git push -u origin main
