(Updated July 2018)

**Creating a new 'Experiment'**

Empirical has three levels of representation for experiment information: Study, Experiment & Session.  These are hierarchical.  A Study is a group of Experiments, an Experiment is a group of Sessions.

A Session means a configuration file ('config file', '.cfg') on Empirical.  When the experiment app runs, it requests a configuration file from the server that contains trial and condition information.  Upon completion, the data uploaded is associated with this session record in the db.

An Experiment is a group of config files.  These will be given out in a random order each time the experiment app is run (and requests one). If you have fewer cfg files than the number of participants you plan to run, turn on the 'recycle' option and after each one is given out, it will start over and use the ones least recently used.  This is currently the most common way to run experiments and produces reasonably even balanced across things like trial orders (n.b., there is no way currently to preferentially recycle cfg files that were started but not completed).

A Study is a group of Experiments that use the same experiment app and are linked to the same IRB protocol.  In this organization, Experiments can be follow-ups to each other, or rounds of data collection, or even pilot studies with minor parameter tweaks.  When you Create a Study on Empirical, you'll need a name for the study, name of the app that will run the experiment and a JSON formatting consent object to include.  These can be edited later if you change them.  The JSON formatted consent form is often the trickiest to construct.  It looks like this:

``{"consent_form": {"Title of Research Study": "Expertise in Skill Learning", "Investigator": "Paul J. Reber, Ph.D", "Demonstration version": "But your data may still be saved and/or analyzed"}}``

When parsed (by the app), this creates a variable called 'consent_form' that is an object with a set of index/value pairs (similar to a dict in Python) that us typically rendered as an HTML table (by the app) with an 'I Consent' button to be provided by the participant.

Creating an Experiment is most commonly done by uploading a .zip file that has a bunch of .cfg files an optionally some image files the app will be looking for when it runs (stimulus or instruction images typically).  The upload is done through the filer part of Empirical that sorts out the files by type.  At upload, you also set the conditional variables (recycle, None/Restart/Continue; unique_id required).  I don't think we need to specify the number of sessions to include any longer, defaulting to 'add all' should almost always be correct.  Limiting the number of participants to run can/is done a the HIT posting level and there's no need to risk these numbers getting out of sync.

You can also create the Experiment object by hand and potentially also the cfg files manually as well.

Creating the experiment creates a URL to connect to the experiment that will be a link to the Empirical installation, the name of the app to run and a unique arbitrary string to identify the experiment (called a 'group token' internally to reference the group of sessions).  The link can be given/sent to participants or used to create an mTurk HIT for the study.







