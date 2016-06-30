Organizing my thoughts while redoing the Study/Experiment/Session model structure...

Basic functionality we need:

**Creating a new Experiment**

Method 1: Create a .zip file containing the cfgs and stimulus images offline to copy in via the Uploader app.  But first, you'll need to create a new, blank Study object through the web UI (if you don't have an existing Study to group the new Experiment with).  Study objects contain (1) name of the study, (2) the applet to be used (we will be requiring all Experiments in a Study to use the same applet, but that's normal, I think) and (3) consent form (currently editable, so it can be left blank initially).  The Uploader app should then trigger creation of a new Experiment object, linked to the specified Study, and allow you to set the conditional variables (recycle, None/Restart/Continue; unique_id required).  I don't think we need to specify the number of sessions to include any longer, defaulting to 'add all' should almost always be correct.  Limiting the number of participants to run can/is done a the HIT posting level and there's no need to risk these numbers getting out of sync.

Method 2: For some simple studies with minimal cfg information, it might be useful to just edit them by hand, so you won't use the Uploader.  In this case, you (if needed) create the Study object, then create a blank Experiment object where you link the Study and set the other variables.  This will create an Experiment with a blank list of sessions, which you'll have to populate with 'Edit Experiment/Session' methods below.

I was thinking it might be possible to want do have a third method where a new experiment is derived from an existing experiment, but maybe that's not common.  We will likely often want to add/modify conditions in an experiment that will likely get done through the add/restrict mechanism.  But since the Experiment object is designed to have a stable URL to allow mTurk to filter participants who try to re-participate, I'm not sure we'll ever be creating a new experiment just like an old one and allowing the prior participants back in.

**Edit Experiment/Session**

Use 1: Setting up the config files by hand.  The Edit Session functionality should require a link to an Experiment (previously, sessions could be 'orphans' but we aren't allowing this any longer).  We'll need a on option to start from blank cfg and create, edit existing cfg (changing only cfg text), and also some sort of 'copy from' an existing cfg -- this last option is a little trickier to implement (how important is it?).  For any of the options that create a new cfg, it should automatically be added to the front of the Experiment session token list.  And this is where the 'limit sessions' can get more complicated.  How flexibly do we need to allow for the session token list to be edited?  There is definitely a risk here of making the UI hard/error-prone to allow for maximum flexibility.

Use 2: Changing Experiment parameters.  The experiment name and configuration parameters should be editable.  Maybe allow the limit sessions variable to be editable here?  Allowing editing the actual session list string seems dangerous.

(Use 3: Duplicate current cfgs.  We have this currently, but I think it is subsumed by the 'recycle' option.)


