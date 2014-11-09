Welcome to the JobPort wiki!

##Name - JobPort##
##version number - 0.3##
This project was undertaken by Romil and Naman to develop a placement software at IIIT - Delhi.

Key features

1) 
2) 
3) 

##Installation instructions ##

For this u need to clone our directory , a clone link or a download link would be there at the top right corner in the overview section. 

After doing this all our project files would be cloned in your current working directory.

Now u also need to install pip on your system this can be done by following commands 

    sudo apt-get install pip
    
We have used Google+ for authentication. To install all the requisite packages use this command iniside the project directory.

    pip install -r requirements.txt

Now you have everything installed on your sysytem , to run our project you need to follow these commands in your project directory
        
       python manage.py syncdb

Go on and create an admin account and remember its login details and run our project on your local machine by typing 
    
       python manage.py runserver

The site get hosted on your local machine go on and open the link shown in your terminal on a browser window.
