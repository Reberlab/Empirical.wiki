# Participant 

From the perspective of the participant in an experiment, Empirical’s role is transparent.  One likely path of interaction is via Amazon’s Mechanical Turk (mTurk).  The participant finds a HIT posted on mTurk and examines the experiment ad (which may also be a demo of the experiment).  If accepted, the app launches in the browser and runs for the session duration (up to 30-60m).  When complete, a button is made available that ends the experiment and notifies the mTurk system that payment is due.

Participants might also come to the experiment via another recruiting route, e.g., an email with a URL sent in response to an offer to volunteer in an experiment.  This second route will run nearly the same way except that the experiment will appear in a browser window rather than a frame within the mTurk window.

Behind the scenes, Empirical is handling administration of the experiment and the server hosting Empirical is likely also hosting the code that administers the experiment apps.
*When the link is first clicked, the URL is pointing to an app (as .html) on the Empirical server with an identifying token embedded as “?sessionToken=XXXXX”
*When launched, the experimental app sends the token to empirical to request a configuration set that has information about how the current session is to be run.
*The app will typically make two other requests to Empirical.  FIrst, a ‘status’ report is requested that indicates any prior progress on the session.  This is used to support multi-session studies and can also be used to recover from a partially complete sessions.  Second, the app can request data to be formatted into the information needed to provide informed consent from the participant.  Separating the consent form from the app allows the experiment app to be reused across studies with different protocols/consent documentation.  Neither of these data requests are mandatory but are often useful.
*The app will then send periodic status and/or partial data uploads back to Empirical to document progress across the session.
*When complete, the app sends a ‘complete’ event with a full data record of the experimental session to be stored in the Empirical data db.
*If using mTurk, the app will trigger the HIT completion event on mTurk.  However, the experimenter will still normally have time to review the data to ensure reasonable compliance with the experimental protocol before compensation is granted (typically 1 week).

## Experimenter 

This role is for when the app to run the experiment is available, but the details of the experiment still need to be finalized and carried out.  This might be the typical role for a Research Assistant.

To set up and run an experiment in Empirical, the experimenter should be aware that there are 3 important “tables” within the Empirical database that support experiment administration.

The first is the set of Configurations.  The table that holds configuration information holds a list of the datafiles that will be sent to the app when the participant launches.  Each line in this db table holds the following information:
*Original name of the text file (“cfg file”)
*An identifying session token used for all db communication
*An experiment name
*The contents of the actual configuration file
*Creation (upload) date

When setting up an new experiment, the experimenter would upload a group of cfg files to Empirical, which would be stored in this db table.  When participants engage in the experiment, the experiment app communicates with this table to administer the experimental conditions for that participant.

The second important table is the Data table.  The Data table holds a record of everything that happens in every session of every experiment (including all the communication between the experiment app and Empirical).  The main way the experimenter will interact with the Data table is to download the data from completed experimental sessions.  Other events stored in the Data table are used for tracking progress and/or identifying problems with administration of the experiment.  The data table format is:
*Identifying session token for the data event
*The type of event for which the data is stored
*An arbitrary text file of the data log (this can be large, as much as 100k in some of our studies when it is the whole record of the experimental session responses)
*Upload date

A key design feature of Empirical is that the Data table is permanent.  All data records accumulate and are stored indefinitely.  This is to support archival re-analysis, post-hoc (forensic) examination of prior data, and encourage working in a transparent, auditable environment.  The main consequence of this design choice is that there is no facility for removing data from the Data table.  It will therefore not be uncommon to need to sift through the accumulated session data to identify the main data for an experiment.



