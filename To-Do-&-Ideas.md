On this page we can submit new ideas for Empirical, and keep a relevant To-Do list.

Redesign UI/DB -- June/July 2016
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

