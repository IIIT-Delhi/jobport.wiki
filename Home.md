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