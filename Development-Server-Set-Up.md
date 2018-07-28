To set up a development server to test code, you’ll need:
* GitHub desktop
* PyCharm
* Python (from python.org, make sure to get 3.x for Django2)
* You’ll also need a copy of local_settings.py (can be copied from the wiki section of the same name)

**GitHub**

Click on the plus sign in the top left, navigate to the Clone tab, and clone the repository Reberlab/Empirical. This will create a local copy on your computer. GitHub will default to cloning into your Documents folder—it’s fine to leave this alone, or you can choose another folder if you prefer.

As you edit code locally (in PyCharm, see below), updates will automatically be logged under the Changes tab on GitHub. Once you’ve made all the necessary updates, be sure to commit the changes through GitHub. You’ll need to enter something in the Summary box in order for the Commit to master checkmark to become clickable. The summary can just be a brief description of the updates you have made. Once your changes are committed, be sure to hit Sync in the upper right. At this point, the shared repository will update to reflect the changes you’ve made.

* Note that pushing changes to GitHub will NOT update the version of the files being used by Empirical. You will need to let Paul know so that he can sync it with the server.

**PyCharm**

Once you have installed PyCharm, open a new project that points to the local GitHub/Empirical folder you have cloned. Within the Empirical folder, you’ll most likely be editing files in the static subdirectory—this is where the main scripts that run each experiment (SISL.html, Falling_Cat.html, SeVi.html, etc.) are located.

To set up Python as PyCharm’s interpreter, go to File > Settings > Project: Empirical > Project Interpreter. From the dropdown menu, select the Python version you installed from python.org. Next, click on the green + to the right of the list of packages in the window below the dropdown menu. Install both Django and boto (the main packages, not any of the sub-packages that are also listed). Type the package name into the search bar to save time scrolling through the giant list of packages. Finally, copy local_settings.py and save it as a new .py file in the empirical subfolder (GitHub/Empirical/empirical).

From the Tools menu, click on Run manage.py Task. Next to the > type makemigrations and hit enter. Then type migrate and hit enter again. Both times, you should see the message Process finished with exit code 0. This means the command ran correctly.

Finally, type createsuperuser and hit enter. It will prompt you to enter several things—you can skip everything (by hitting enter) except username and password. These can be set to whatever you like. Since you’ll be creating a local server, the password doesn’t have to be secure (we usually use 1234).

Update (July 2018): looks like you also have to run this to force creations of the actual database from a clean install:
`python manage.py migrate --run-syncdb`

If you run it from PyCharm's 'run manage.py task' just type the last two parts of that.

Now you’re ready to run the development server. The command for this is runserver. If this executes correctly (you might have to hit enter twice to get it to run), you should see a link with an IP address. Click this and you’ll see the usual Empirical interface, but now it’s running locally. Log in with the username and password you entered in the previous step, and you’re ready to go! You’ll notice that this is essentially an “empty” version of the online app. To test your experiment(s), you’ll have to upload config files and generate group tokens as you would on the full version of the site.

**Note that if you switch computers, you’ll have to repeat this process again to get a working server. Additionally, anything you upload or run on a local version of Empirical is unique to that machine (e.g., you will get an empty version of Empirical again if you switch to another computer).**
