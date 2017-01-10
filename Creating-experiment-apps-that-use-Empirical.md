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

*cfg* is often used as a dictionary object that holds all the configuration information generally needed by the app.  The name is not required but is used in most existing apps.

The window.onbeforeunload sets a function to call if the user attempts to navigate away from the page.  This is helpful to prevent accidental early termination of the experiment.

These two lines are also generally needed to set up keyboard/mouse handlers.

    window.addEventListener("keydown",keypress,false);
    canvas.addEventListener("click",mouseClick,false);