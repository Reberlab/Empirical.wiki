# Participant 

From the perspective of the participant in an experiment, Empirical’s role is transparent.  One likely path of interaction is via Amazon’s Mechanical Turk (mTurk).  The participant finds a HIT posted on mTurk and examines the experiment ad (which may also be a demo of the experiment).  If accepted, the app launches in the browser and runs for the session duration (up to 30-60m).  When complete, a button is made available that ends the experiment and notifies the mTurk system that payment is due.

Participants might also come to the experiment via another recruiting route, e.g., an email with a URL sent in response to an offer to volunteer in an experiment.  This second route will run nearly the same way except that the experiment will appear in a browser window rather than a frame within the mTurk window.

Behind the scenes, Empirical is handling administration of the experiment and the server hosting Empirical is likely also hosting the code that administers the experiment apps.
* When the link is first clicked, the URL is pointing to an app (as .html) on the Empirical server with an identifying token embedded as “?sessionToken=XXXXX”
* When launched, the experimental app sends the token to empirical to request a configuration set that has information about how the current session is to be run.
* The app will typically make two other requests to Empirical.  FIrst, a ‘status’ report is requested that indicates any prior progress on the session.  This is used to support multi-session studies and can also be used to recover from a partially complete sessions.  Second, the app can request data to be formatted into the information needed to provide informed consent from the participant.  Separating the consent form from the app allows the experiment app to be reused across studies with different protocols/consent documentation.  Neither of these data requests are mandatory but are often useful.
* The app will then send periodic status and/or partial data uploads back to Empirical to document progress across the session.
* When complete, the app sends a ‘complete’ event with a full data record of the experimental session to be stored in the Empirical data db.
* If using mTurk, the app will trigger the HIT completion event on mTurk.  However, the experimenter will still normally have time to review the data to ensure reasonable compliance with the experimental protocol before compensation is granted (typically 1 week).

# Experimenter 

This role is for when the app to run the experiment is available, but the details of the experiment still need to be finalized and carried out.  This might be the typical role for a Research Assistant.

To set up and run an experiment in Empirical, the experimenter should be aware that there are 3 important “tables” within the Empirical database that support experiment administration.

The first is the set of Configurations.  The table that holds configuration information holds a list of the datafiles that will be sent to the app when the participant launches.  Each line in this db table holds the following information:
* Original name of the text file (“cfg file”)
* An identifying session token used for all db communication
* An experiment name
* The contents of the actual configuration file
* Creation (upload) date

When setting up an new experiment, the experimenter would upload a group of cfg files to Empirical, which would be stored in this db table.  When participants engage in the experiment, the experiment app communicates with this table to administer the experimental conditions for that participant.

The second important table is the Data table.  The Data table holds a record of everything that happens in every session of every experiment (including all the communication between the experiment app and Empirical).  The main way the experimenter will interact with the Data table is to download the data from completed experimental sessions.  Other events stored in the Data table are used for tracking progress and/or identifying problems with administration of the experiment.  The data table format is:
* Identifying session token for the data event
* The type of event for which the data is stored
* An arbitrary text file of the data log (this can be large, as much as 100k in some of our studies when it is the whole record of the experimental session responses)
* Upload date

A key design feature of Empirical is that the Data table is permanent.  All data records accumulate and are stored indefinitely.  This is to support archival re-analysis, post-hoc (forensic) examination of prior data, and encourage working in a transparent, auditable environment.  The main consequence of this design choice is that there is no facility for removing data from the Data table.  It will therefore not be uncommon to need to sift through the accumulated session data to identify the main data for an experiment.

### Experimenter Use Details: The Uploader

When setting up the configuration files for an experiment, these should be organized into a single.zip file (compressed folder) for upload.  The Uploader unpacks all the config files and enters them individually into the Configuration table.  The name of the zip file also serves as the name of the experiment that groups these configuration files (and session tokens).

Multiple uploads with a file that has the same .zip name will add new cfgs to an existing experiment.  Reuploading the same zip file is a fine way to increase the number of sessions in the db to allow for running more participants.  There is no constraint on uniqueness for cfg file names (each will get an internally generated unique session token value).

Note that there is no table of Experiments in Empirical.  When experiment information is presented, it is constructed dynamically from the configuration table.

The Uploader can also take.zip compressed folders of collections of images for experiments that use image stimuli.  These are stored and served through the /images/ directory on the server hosting Empirical.  Images that are available to be shown via the experiment apps can be browsed through the Upload page.  

Navigating to the Experiments page will show a list of all the experiments currently available.  Clicking an experiment name will show a list of all the cfg files associated with that experiment (and any data that is available).  Clicking a cfg file will show the contents of the cfg file.

### The Study Table and Consent Forms 

Before generating the links/external HITs to make the experiment available to participants, it might be useful to construct a Study.  The Study table is not actually currently used for anything except storing the specific information to be presented as part of the informed consent process.  It is also possible to build the consent information directly into the app.  The Study element is available for conditions in which the experiment app is used across multiple studies that have different consent approvals.

### Experiments & Link/Token Generation 

The ‘Generate Tokens’ page provides an interface to make the study available to outside participants.  There are three ways that this can be used:
Creating links.  This will create a list of URLs that will point directly to the app with the session information embedded into the URL.  This list can be given out manually to participants (e.g., via email).  Typical use would be for situations where recruiting is done locally but participants are able to complete the experiment session at home, especially for a multi-session experiment.  It is also used for testing purposes.
MTurk External HITs.  Filling in the credentials and other information on the mTurk form will lead Empirical to post the HITs to Amazon’s mTurk and make the experiment available to workers there.  It will be necessary to have an account set up and funded and to have the credential information (account id, secret key) available.  Login credentials are not stored on Empirical.  Other form information is stored in the Data table as a token creation event and used for both record keeping and to support generation of the next set of tokens with the same parameters.

Note that currently, tokens will not be generated for sessions that have data.  To re-enable a session, it is necessary to re-upload the cfg file and create a new session entry.

### Downloading Data

Navigating the list of cfg files available in an experiment will also show a list of all data events in the Data table associated with that session token.  Viewing the current data list by session will show progress in data collection so far. The data events are inspectable (the data log will be rendered in page) and can also be downloaded as individual files.  Selecting Download Data from the experiment browsing page will produce a .zip file of every data event associated with every session in the experiment.  The file names will embed the original cfg file name and the data event type recorded.

Our apps typically upload a series of ‘partial’ data events as the experiment is carried out.  Upon completion, a ‘complete’ event data log is uploaded.  Data analysis will be undertaken on just the ‘complete’ events (and currently carried out offline after download)

### Overview 
The process of setting up an experiment:
* Identify the experiment app (see Developer if an app isn’t available)
* Create configuration files, one for each planned participant, stored in a single .zip file
* Upload the .zip file
* Review experiment structure
* Add study consent form (optional)
* Create access links to the experiment (manual or mTurk) and provide to potential participants
* Wait for data
* Download the data and analyze

# Developer 

To write an app to administer an experiment, it is necessary to have code that can run externally.  Currently, we are developing in Javascript expecting users to complete the experiment in a browser.  However nothing in the structure of Empirical precludes using other app forms (e.g., mobile apps, local executables, Unity web plug-ins, etc.).  Any external app just need to be able to interact with the Empirical API.

All communication with Empirical is done via https get/post.  Requests for information or data uploads need to be tagged with a valid session token.  The incoming URL is parsed by Empirical (via Django) to access the db and return data in raw text format.

### Empirical API Calls
**Requests**:
<server>/exp/start/xxx (e.g., https://reberlab.org/exp/start/xxx) will produce a text response that is the content of the configuration file (read from the db) for the session ’xxx’.  It is expected that this is the first call an app makes when a participant begins the experiment.  A ‘start’ data event is recorded in the Data table indicating that the cfg file was requested and the time/date of the request is stored.

<server>/exp/status/xxx will return the contents of the last ‘status’ even recorded for session xxx in the Data table.  For a new session, this will return ‘None.’  The existence of a prior status event means the app uploaded a status report previously, typically meaning either the experiment didn’t complete or that it is a multi-session experiment.

<server>/exp/consent/xxx will return a JSON object with a ‘consent_form’ value that is a list of key/value pairs to be rendered on screen as part of the consent process.  This is optional but handy for apps that are used in multiple different studies.

**Posts:**
<server>/data/xxx will accept a forms (POST) that contains data to be stored in the Data table.  The form contains just two fields (post date/time will be added to the event server-side).
* Event type: status, partial, complete
* Datalog: Arbitrary text file containing data to be stored

There is only one upload link and there are no constraints on the event types that can be posted.

**Security:** currently, Empirical does not try to protect the db at all from malicious uploads.  We anticipate building some constraints on upload file size (especially for status events since these can be both posted and retrieved), locking sessions at some point after initial data is recorded and/or app/server credentialing.

For app development, we have a general purpose code utility, server.js, that handles creation of the Empirical requests and uploads.  The functions embedded in the ServerHandler object create asynchronous connections and can queue a series of upload requests (e.g., we typically do both status and partial events at the end of each block of trials, but the second of these needs to wait on completion of the first).

**Files Served on Empirical**
Via the Django infrastructure, two directories on the server that hosts Empirical are exposed for external access.  One is a ‘static’ folder that currently holds all the experiment apps (.html, .js) and all supporting scripting files to make those function (this directory also holds the .css for the Empirical interface).  Currently access to ‘static’ must be done through Sys Admin level access.

In addition, uploaded image files are available through <server>/images/ in order that stimuli needed for experiments can be accessed for display during an experiment.  Note that these files are not necessarily served very rapidly, so it is strongly encouraged that experiment app pre-load all the images needed at the beginning of the experiment before trial administration begins.  The images are uploaded to Empirical via the Uploader (see above as well) by uploading a .zip file that contains all the stimulus images.  All path information is removed from the image .zip files and they are stored in a subdirectory that has the same name as the .zip file (minus the extension).  For example, you can put all the stimulus images in a file called study1.zip, upload it and then access the files through the URL <server>/images/study1/<filename>.  

Uploading a new .zip with the same name as an existing directory will add those images to the existing directory (without overwriting).  The zip files themselves are stored in /images/zip_tmp.

# Sys Admin 
The system administrator for the Empirical server has access to everything, including reseting the database, etc. (of course).  Knowledge of server setup and administration is highly recommended.  However, the current Empirical server is hosted on Amazon Web Services at the ‘tiny’ server level and has adequate performance for online experimentation.

One development path for Empirical is to include instructions and scripts for setting up individual servers for each laboratory that wants to use the system for online data collection (e.g., distributing the Empirical code through GitHub).  This can be done now, although it does require setting up the server, the DNS registration and an SSL security certificate to provide access to https (required by Amazon mTurk).  Each installation will have it’s own Sys Admin to manage and monitor the system.

Another development path under exploration is to scale up the server infrastructure (done easily through cloud computing) to provide single-site access to a number of laboratories.  This will likely require some extensions (e.g., a security model that compartmentalizes experiments across individuals or labs) and possibly shifting to an internal db system that scales to large and rapid db access more effectively (currently we rely on SQlite for simplicity).


