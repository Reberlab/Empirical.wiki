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

#### RCR Design Principles Behind Empirical 

While designed for ease of access to online experimentation, the infrastructure of Empirical reflects an attempt to encourage adherence to good RCR across experiments through two simple principles.
*Privacy.  All data are automatically solely associated with arbitrary session tokens that have no immediate connection to personal information.
*Permanence.  There is no facility within Empirical for deleting records from the database.  Given the ease of scalable database systems, new experiments and studies can simply be added.  This avoids user error mistakes leading to accidental loss and also allows for the potential of highly transparent research as every initial pilot study leading up to a published report could be retrieved and examined if desired.

##### Scalability and Data Formats

Even before the advent of easily scalable cloud computing facilities, disk space and database systems have been built to easily accommodate datasets far larger than anything likely to be collected in a cognitive psychology laboratory.  An online database server can easily store and serve all the data collected across many years in one (or more) lab.

Anticipating this design, information stored in the Empirical db is done on a session level.  That is, all the data records for an experimental session are stored as a single string of text.  For many designs, the string will be quite long (e.g., even 50-100k) if it captures all the potentially relevant events of the session as ours do.  This adds a small additional data processing cost that these logs need to be parsed before scoring and this will be done locally by experimenters (not on Empirical currently).  However, this approach allows for easily scalability to many experiments and studies, even if they each include detailed data logs.

Beyond storage as text on Empirical, no impositions are made on data format used by individual experiment apps.  Raw text, JSON or XML formats are all stored equivalently.

###### Transparency and Replicability 

Online data collection creates an opportunity for research procedures that should broadly increase the reliability and transparency of social science research.  One big advantage is the ability to run studies with larger N’s and to easily immediately replicate interesting results.

In addition, for traditional laboratory research, we rely entirely on Methods descriptions in published reports for attempts to replicate research.  For studies run online, we can do better.  The experimental app and configuration inputs can be directly provided to others who wish to replicate/extend published results.  Thus the process of replication can be as easy as supporting compensation for another group of online participants.

The permanence of data collection also provides a unique resource for exposing data processing and handling from pilot data through published results.  Inclusion/exclusion criteria, data transformation and statistical models can all be made public.  This potentially greatly improves on best current practice of providing external access to already processed data.

####### Future Development Directions 

Things not currently build into Empirical that would likely need to be:
*A system for app development, including version control and dependencies (especially for some general purpose .js functions we have build).  Storing the source code for the apps when experiments are run is probably another good piece of transparency.
*Supporting app development with templates aimed for general purpose experiment development should be possible.  Many experiments have similar styles involving stimulus presentation and response.  Survey templates should also generally be easy.
*It should be possible to build a data analysis backend, e.g. via R, that would allow preliminary or even final data analysis done on the server to make those processes as public as possible as well.  However, this involves both parsing the arbitrary data format files as well as being able to write arbitrarily complex analysis code.




