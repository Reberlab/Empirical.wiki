Most of the interactions with Empirical are via the ‘exp’ app within Django.  Django parses URLs and renders ‘views’ built from the db.  The urls.py file defines the types of interactions that are available.  The exp/urls.py file:

`urlpatterns = [`
   `url(r'^$',views.index,name='exp_index'),`
   `url(r'^group/(?P<groupToken>[0-9a-z]+)', views.get_session, name='get_session'),`
   `url(r'^group/(?P<groupToken>[0-9a-z]+)/(?P<workerId>[0-9a-z])', views.get_session, `
`name='get_session'),`
   `url(r'^start/(?P<sessionToken>[0-9a-z]+)', views.start, name='start_exp'),`
   `url(r'^consent/(?P<sessionToken>[0-9a-z]+)', views.get_consent, name='get_consent'),`
   `url(r'^report/(?P<sessionToken>[0-9a-z]+)', views.report, name='report_exp'),`
   `url(r'^experiment/(?P<sessionToken>[0-9a-z]+)', views.experiment, `
`name='display_exp_info'),`
   `url(r'^tokens/(?P<sessionToken>[a-z0-9]+)', views.make_link_tokens, `
`name='exp_tokens'),`
   `url(r'^config/(?P<sessionToken>[a-z0-9]+)', views.show_config, name='display_config'),`
   `url(r'^data/(?P<sessionToken>[0-9a-z]+)$', views.show_data, name='display_data'),`
   `url(r'^data/(?P<sessionToken>[0-9a-z]+)/(?P<pkid>[0-9]+)$', views.show_data, `
`name='display_data'),`
   `url(r'^data/(?P<sessionToken>[0-9a-z]+)/(?P<pkid>[0-9]+)/file$', views.one_data_file, `
`name='one_data_file'),`
   `url(r'^status/(?P<sessionToken>[0-9a-z]+)$', views.return_status, name='show_status'),`
   `url(r'^download/(?P<sessionToken>[0-9a-z]+)$', views.download_data, name='download'),`
   `url(r'^study/', views.studies, name='study_index'),`
`]`



Some of the URLs are rendered as HTML pages that it is expected that experimenters will browse when setting up, reviewing experiment designs: experiment, tokens, data, download, study.  These all require a user to be logged in to empirical for the views to be rendered.

The other URLs are expected to be used from experiment apps (e.g., server.js) to retrieve configuration information and upload data: group, start, consent, status, report

`‘^$’ == reberlab.org/exp/`
This returns a view to the main page

`/exp/group/012abc/345xyz` 012abc is a ‘grouptoken’ created for a group of HITs uploaded to amazon this view returns one of the sessions linked and marks it internally as assigned to workerId 345xyz. If this workerId is already assigned to one of the sessions, that session will be returned instead (which catches page refreshes or re-starts without giving that worker another session to start over in).

Note: that the workerId is technically optional (the URL will match) although it’s probably a bad idea to use this         
bad idea to use this option without the workerId because every URL refresh will use up a sessionToken in the group,  
meaning you’ll run out.

`/exp/start/012abc` 012abs is a sessionToken that indicates that a participant has started the experiment. This view adds a ‘start’ event for this sessionToken in the datalog and returns the cfg file associated with that session.  This view is essentially mandatory as the first thing an exp app needs to do on launch.

`/exp/consent/012abc`
The consent view returns the JSON formatted consent information associated with the Study associated with the 
session token (via the token creation event)

`/exp/status/012abc`
The status view returns the last status event associated with the sessiontoken in the db. The intended use is for  
apps to periodically update status while running to allow for restarts or multi-session events.  No processing of the status information is done server side so this can be used flexibly.  Note that this is the only method an app (or any non-logged in user) can retrieve arbitrary data from the db and may reflect a security hole in some
circumstances (i.e., no participant or private information should ever be stored in a status report).

`/exp/report/012abc`
The report ‘view’ is actually for all POST uploads that go into the db.  Tagging an event as ‘status’ makes the 
content available for retrieval via the status view (but all imposes length constraints to avoid abuse of the db as an arbitrary file server). Any other tag is stored in the db and viewable through the web UI (for a logged in user). Typical tags will be ‘partial’ and ‘complete’ to denote where the app is in the process of administering the experiment (i.e., periodic partial uploads mean some data can be recovered if the participant doesn’t successfully complete the experiment).  No type checking or event type checking is enforced server side. As long as the data log is associated with a valid session token, any amount of data can be uploaded.

The views designated as: experiment, tokens, data, download, study, are all browsed via the web UI for a user with an account starting from the main /exp/ page.

