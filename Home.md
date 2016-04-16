Welcome to the Empirical wiki!

Empirical is a Django based project to facilitate online data collection for controlled social science experiments.

The Empirical/Django layer sits between web pages (HTML5) and a database that holds experimental details and stores data.

To build a 'development' server to test, explore and expand on what we've done with Empirical, you'll need:

1. A good Python IDE environment.  We like PyCharm a lot due to it's easy ability to guide syntax and help debug code written in python, html, css, javascript and django's own template language fairly seamlessly.  It also installs Django with the needed addons easily (sqlite, development web server).

2. A local copy (clone) of the repository here.

3. Database setup including a 'local_settings.py' with a database secret key, plus running the needed 'manage.py' commands to initialize the database and create a superuser.

4. Then you can run the local server, connect through http://127.0.0.1:8000/ and explore the system.  You'll need a working knowledge of the Empirical API to the db to set up or modify existing experimental apps that deploy experimental protocols online.

The system was designed to facilitate data collection through Amazon's Mechanical Turk online marketplace where participants can be recruited and paid.  However, the system doesn't depend on mTurk and URLs to experiments can be provided directly once a production server is set up.

The Reberlab has a production server at www.reberlab.org where a publicly visible version of Empirical is hosted through an AWS linux server.  We are actively looking for collaborators to help develop the system, but have not decided whether the long-term plan is one big Empirical instantiation that supports many experimenters or whether it will be more efficient to have lots of smaller copies of the code running for different groups.  Setting up the necessary components of the web hosting server isn't trivial, but also isn't particularly onerous.