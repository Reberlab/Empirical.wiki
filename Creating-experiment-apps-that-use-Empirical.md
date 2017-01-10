Coming back to write/improve/debug some existing apps to run experiments, I've forgotten how the basic handshaking with Empirical works, so it's a good time to document this (Jan 2017).

JS apps need something like this at the start:
  <body onload="main()">
  <div>
      <canvas id="mainWin" width="600" height="600" style="border:1px solid #000000;"></canvas>
  </div>

This creates the html5 canvas that will be used to display the experiment and references a 'main()' function to call when the page is loaded.

It should look something like this:

    function main() {
        var url=document.URL;
        // function in server.js to set up everything
        var params=ServerHelper.empirical_start(url); 

        if (ServerHelper.fatal_error) {
            terminate(ServerHelper.error);
            return;
        }

        if (ServerHelper.demo_mode) {
            demo_mode=true;
            cfg['workerId']='demo';
            // run demo
            document.getElementById("mainWin").focus();
            requestId = window.requestAnimationFrame(preload_draw);
        } else {
            // copy params to cfg for saving in datalog
            for (var p in params) cfg[p]=params[p];

            window.onbeforeunload=warn_termination;
            document.getElementById("mainWin").focus();
            // Start preload loop to get all the starting info
            requestId = window.requestAnimationFrame(preload_draw);
        }
    }

ServerHelper.js needs to be loaded as a \<script\>.  This provides all the basic Empirical handshaking functions.

*cfg* is often used as a dictionary object that holds all the configuration information generally needed by the app.  The name is not required but is used in most existing apps.  Note that here, only the url level parameters are getting added to the cfg object.  The rest will get stored after the config file request is compelted.

The window.onbeforeunload sets a function to call if the user attempts to navigate away from the page.  This is helpful to prevent accidental early termination of the experiment.

These two lines are also generally needed to set up keyboard/mouse handlers.

    window.addEventListener("keydown",keypress,false);
    canvas.addEventListener("click",mouseClick,false);

*empirical_start(url)* does the main preparation to run the experiment using Empirical and extracts the needed information from the url that was used to call the experiment.  The *group* token is required here which is the id by which Empirical identifies what experiment is being run.  In addition, Mechanical Turk handshaking parameters can be on the command line here, which are parsed and stored.

If the app was called from an mTurk HIT, it will come with *assignmentId* set in the URL (this is needed and what is checked to determine that this is an mTurk assignment being done).  If detected, turkSubmitTo is also stored so that the HIT confirmation can be sent upon completion.

If assignmentId is set to the string 'ASSIGNMENT_ID_NOT_AVAILABLE' then it is a demo/display version being shown as a HIT ad and shouldn't store data (although it needs to load config information).  The same presentation style is invoked if 'demo' is included in the url.  Both lead to ServerHelper.demo_mode being set true.

The url can also contain a 'prompt' note which leads to a js pop-up box for entering a workerId.  This is expected to be used for non-mTurk interactions and can allow participants to enter a SONA number for tracking undergraduate experiment participation or for participants to continue a multi-session experiment from the generic experiment (group) url.  Probably it will be generally better for multi-session experiments to provide participants with a url that has the group token plus a *workerId* assignment embedded in the url to avoid errors entering the id as there is no currently easy option for validating/correcting entered id's.

*main()* turns execution over to *preload_draw()* which is a canvas draw loop function that cycles while the Empirical handshaking is carried out over https.

The hand shaking sequence in preload_draw is something like:

    ServerHelper.start_request();
    parse_config();
    load_images();
    ServerHelper.request_status();

Note that these have to be wrapped in a draw() loop with a state variable since the functions can take some time to complete.

*ServerHelper.start_request()* makes a request to empirical and sets a function to call on completion (ServerHelper.start_receive()) that parses the response and establishes the following variables.
* ServerHelper.sessionToken
* ServerHelper.workerId
* ServerHelper.config_file
* ServerHelper.consent_string

These are all parsed out of the XML response from Empirical (note that workerId is an echo since this is generally set prior to the start_request call).  The sessionToken is used internally for data and status, up and downloads communication with the Empirical server.  The config_file is a long string that contains the contents of the config file (could be >30k for some experiments) that is critical for the conditions of the experiment being administered.  The consent_string is a JSON wrapped object that contains the consent form that will be shown prior to start.

*parse_config()* appears to be generally necessary to convert the ServerHelper.config_file string into something the app can use.  For many apps, this is a keyword/value-list text file that needs some processing to convert numeric values and/or colors of onscreen elements.  It could also be JSON (XML not recommended since it is embedded in XML and could cause errors).  Each app provides it's own parse_config if needed.

If the app needs customized images, it is best to preload everything since these server calls can potentially be slow.  The *load_images()* function cycles through the names of all the images that be used and creates JS IMG objects to hold them for rapid display later.  Each app provides it's own load_images if needed.

Just before starting, request_status() is generally called.  This is not required but is good practice since it is possible to get to this point when partially complete, e.g., from a browser refresh, if you want to pick up from prior progress.  This is obviously required if the experiment is multi-session.  The logic of the content of the status report and what to do with it is left up to each app.  Note that status reports are limited to <256 characters (to avoid some possible server abuse of Empirical) so you can't put too many details in these.

At this point the experiment should be ready to run.  The preload_draw() loop is ended.  The consent form should be displayed at this point (using div's in the HTML appears to work best) and then control is handed to the main draw() loop where the state machine for the actual experimental protocol is instantiated.