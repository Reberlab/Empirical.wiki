On this page we can submit new ideas for Empirical, and keep a relevant To-Do list.

Redesign UI/DB -- June/July 2016

EDIT: 6/30/16.  I was thinking the 'recycle' option was none/recycle/continue, but I think it is really binary yes/no and how to handle the 'recycle/continue' option has to be done at the app level (e.g., multi-day apps will probably handle this differently than an experiment aimed for one session but for which the user has reloaded their browser).

However, any restart requires looking up the workerid to see if they have already started the experiment.  We have this currently disabled due to performance problems.  The current method requires a large number of database calls the get all the data records from all the related sessions to look for the workerid information in a data record.  Now that we know that database calls get slow as the db grows, we need to make this process more efficient.

Options for workerid tracking:

    1 Create a participant table that links to all the data and experiments that participant has been in.  I had initially avoided this approach because it feels like it exposes individual identification information too directly.
    1 The participant list string already in the Study object could be structured to link the session token of that participant so that if a participant is identified as returning, we immediately have the related session token.

The advantage of the second option is that we get all we need about returning participants in a single db call to the Study object.  However, the participant string list would then be somewhat complexly formatted meaning there are chances for things to go wrong (but we need some admin views with check/edit/correct functions anyway).

The advantage of the first option is that we want to be able to find a participant's data based on workerid when questions come up.  This could be figured out from organization like option 2 with a little work thought (and this function is probably not super common so it's ok if it is a bit slow).

Note: there's an interaction between restart/repeat that is going to require a new view function.  If participants are allowed to repeat the study, there can be two different states at launch -- the existing session token for that participant could be partial or complete and there is no immediate way to tell.  The app can make a 'status' request and then determine if the correct action is to continue an existing session (e.g., browser refresh) or start over with a new session.  But to start over, we need the apps to be able to request a session token in a 'force new' mode that does not return the same session token as previously used.

-----


*Database:* Create an Experiment object (table) that will replace TokenGeneration.  Link to a Study object will now be required to be linked.  All interaction with Empirical will be through a groupToken created with an associated with the Experiment object.

This forces a more natural hierarchy: Study -> Experiment -> Session (expecting multiple Sessions in an Experiment, multiple Experiments in a Study).

The Experiment object will now hold the flags to allow re-participation and to allow recycling of sessiontokens.  Allowing participants to re-participate will be extended to a choice: None, Restart, Continue.  The first option precludes re-participating in this Experiment, the second produces a new sessiontoken to do a fresh session, the third returns the same sessiontoken as previously used (e.g., to allow for multi-day experiments).

The Study object will continue to hold the list of participants (by workerid) who have been in any of the linked Experiments under the assumption that exclusion is always Study-wide (which might not be strictly true).

When uploading cfgs, these will be attached to an Experiment rather than tagged with ExpName from the name of the .zip file.


*UI:* Overall Index view will now be based on Study, Study views will show linked Experiments, Experiment view will show the sessions and data.  Study view will also provide information on the participants to see which Experiment(s) they were in and which data they produced.

Data download allowed to filter by record type: All, Complete, Complete&Status


Given that interactions with Empirical from the apps seems to risk running slowly, we'll try to reduce these a bit and bundle information together with some XML structure rather than the current plan/raw text.


*App UI:* App initialization can be simplified to one call rather than the group/start/config sequence currently used.  All calls will come from a group token with an optional workerid (userid/name).  This 'start' call will return a 3-section XML file:

    <Empirical:session> sessionToken </Empirical:session>
    <Empirical:workerid> workerid </Empirical:workerid>
    <Empirical:config> [config.txt] </Empirical:config>

If workerid is provided, it is simply echoed back.  If not, Empirical will generate a unique workerid for the session.  sessionToken is basically just an authorized token for allowing data upload since it won't be used for anything else.

Note that I'm leaving the consent form out of this block and it will require another call.  I have a hunch we may want to handle the consent process separately later on (plus it is another internally formatted text object that might best not be embedded within another XML format).


*Data files:* Upload will be as is currently based on a raw text file associated with a sessiontoken.  However, it will be stored in the database as an XML object will the following format

    <Empirical:private> [workerid, IP address, source] </Empirical:private>
    <Empirical:config> [contents of the cfg file> </Empirical:config>
    <Empirical:datalog> [uploaded data] </Empirical:datalog>

We will no longer need to embed the cfg file into the datalog from the app side and should no longer include an identifiable information.  The goal is that if we withhold access to the <Empirical:private> section, the data are de-identified.


To do
* Get everything out of /static (exp apps and eventually images into the database)
* Some admin/cleanup views for fixing bad table elements, helping update for upgrades, cleaning out the ziptmp folder


Ideas    
*  We've run into the issue of "minimally compliant" users who claim they're engaged though their performance indicates otherwise, or who have high rates of non-responses (>10%) etc. If we were in the lab, we would need to pay them, but it's not entirely clear what the "best practices" in these scenarios are. Currently we've been erring on the side of payment, and given that participants can no longer participate, the risk of further junk-data from that person is minimal. At some point we'll need to codify all this (perhaps with IRB consultation).  

