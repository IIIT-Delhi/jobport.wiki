Welcome to the JobPort wiki!

##Name - JobPort##
##version number - 2.0##
This project was undertaken by Romil and Naman to develop placement software at IIIT - Delhi.

Key features
* Easy and Intuitive interface to apply for Jobs, inspired by Material Design by Google.
* Notifications of new Job openings right in your inbox.
* Manage your CV online, no need to send emails to Placement Cell.
* Easy to use administration, with interactive controls.
* Batch Mail to students (Notifications)
* Bulk Resume download
* Intuitive placement statistics
* Search powered by Whoosh
* Block student from placements
* Static Files served using Nginx
* Resume file path protected from others using Nginx.


##Installation instructions ##

Clone the repo.
Install python and pip using https://pip.pypa.io/en/latest/installing.html.
Install all the package requirements using
   pip install -r requirements.txt

The Project uses postgresql (previously mysql), set it up using https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-django-with-postgres-nginx-and-gunicorn 
For any doubt feel free to contact me. 
   
    python manage.py syncdb && python manage.py migrate

Collect all the static files by running

    python manage.py collectstatic

Note down the admin credentials and access the admin side by visiting '/batcave'. Run the server using:
    
       python manage.py runserver

Visit localhost:8000 or localhost:8000/batcave (to access the admin side) on your favorite browser.

You would need to add groups (for users) in the admin side, to be able to acess personalized admin interface. To do that simply add two groups named "student" and "admin" (give all the admin rights to this group) and yourself in the admin group. Now go to "/", you'll be able to see your personal admin interface.

To setup the server, I have used nginx + uwsgi. The uwsgi_params can be found on the repo. You can use whatever you wish, but uwsgi (mod_wsgi or with nginx) is suggested.

The application also implements search using Whoosh. To update the indices, I have ran a cron job after every 5 minutes (but you can reduce that after all the students have signed up on JobPort).
To setup search features, 

First do, 
       `python manage.py build_index`

Add this to your crontab to update your indices after every 5 minutes.
       `5 * * * * cd ~/placement/placement/ && python manage.py update_index`



