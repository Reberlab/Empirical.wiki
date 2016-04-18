# What is Empirical?
 
A program that provides server infrastructure for running experiments online.  Rather than develop specific scripts for database access for each experiment, Empirical aims to provide a common API to support a wide range of online experiments.  A core goal of the system is to reduce the programming requirements for experimenters, specifically eliminating the need to build a robust and secure online db for experiment information and data.

## The General Experimentation Model 

An experimenter will implement their experiment so that it can be run online, typically via javascript/HTML5 so that it runs in a browser.  The experiment app is built general-purpose so that it can administer any of the conditions of the experiment and collect all the participant’s responses.  This creates two requirements for server-side support.  First, when a participant starts an experiment, the app needs to retrieve information about how to administer the session (i.e., condition, trial order, etc.).  Second, when complete, data needs to be uploaded and stored since javascript is transient.  The primary role for Empirical is to provide the infrastructure for serving this ‘configuration’ information and storing experiment data.  The design of Empirical’s database structure and API for access is aimed to meet standards for RCR and IRB requirements for secure, generally de-identified data.

Side notes:
*The system is not built to require the app be in javascript.  A mobile app, executable file or other browser system can communicate with the Empirical API just as well.
*There is still programming overhead in javascript development.  In theory, experience with any other experimental scripting language (Presentation, e-Prime, Psychopy, Matlab/Psychtoolbox) should provide a basis for this.
*Set-up and installation of Empirical is designed for a single-purpose web server, probably using a virtual machine.  Our development and testing is all done via cloud computing (Amazon Web Services) where low-power inexpensive servers work well.  Eventually, all steps for an AWS installation should be scriptable to make this process accessible.

### Empirical Users Model 

We anticipate four levels of users who will interact with Empirical:
*Participants.  Experiment participants will come to a web page where the experiment app is hosted, for example, as an external HIT posted on Amazon’s Mechanical Turk.  The link directing them to the page will have a ‘sessionToken’ embedded which functions as an identifier to Empirical.  No other identifying information is used, allowing the Empirical databases to meet IRB/RCR standards for privacy.  This token is used to retrieve conditions for this session and store data linked back to the session information.
*Experimenters. With an existing experiment app, an Experimenter can create a new experiment on Empirical, providing session configuration information, creating links on an existing mTurk account, and downloading collected data.  No programming knowledge is required.  It is expected that laboratory RAs would play this role.
*Developers. In addition to being able to field experiments, a Developer would also be writing new javascript apps to run novel experiments.  This requires programming knowledge, but no server-side programming beyond what is provided by empirical.  Note that there are constraints for interacting with Empirical’s databases that are imposed by default even on Developers (e.g., data report cannot be deleted).
*Sys admin.  The sys admin holds the keys to the server where Empirical is installed.  This provides global access to everything about Empirical’s implementation and the databases for all studies.  This level is used for developers of Empirical (although separate installations require somebody to have this level of access at least for installation).


