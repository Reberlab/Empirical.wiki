Looking down the road, we are going to need ways to mark up data records.  One important one is separating information that could be used to identify participants from publicly sharable parts of the data record.  Currently, de-identification of records requires human oversight but it will be better to have that process automated to enhance the verification/authentication of records.

Once we've realized we need to use a markup system, it makes sense to use the same system to reduce the server load of apps running experiments.  So now, a single 'start' call prepares an app to run the experiment and produces an formatted return containing the sessionToken, consentForm JSON and configuration file.

We are defining the following XML format tags for organizing both config and data communications.

    <Empirical:session>      -- wraps the session Token
    <Empirical:config>       -- wraps the configuration file content
    <Empirical:consent>      -- wraps the JSON that holds the consent form
    <Empirical:workerid>     -- wraps the workerid
    <Empirical:privatedata>  -- marks info that needs to be removed to de-identify data records
    <Empirical:datalog>      -- data that can eventually be shared

Note that we are using a namespaced XML format to try to avoid any collisions with content the apps themselves might use for configuration or data records -- but it will probably be safer/recommended to still use JSON or raw text for those.

Requesting configuration information now works as follows (July 2016).  Two possible versions of the app call to start are:

    /<server>/exp/start/xxxgroupTokenxxx
    /<server>/exp/start/xxxgroupTokenxxx/xxxworkerIdxxx

Return will be:

    <root xmlns:Empirical="https://www.reberlab.org/">
    <Empirical:session> sessionToken </Empirical:session>
    <Empirical:workerid> workerid </Empirical:workerid>
    <Empirical:consent> consentJSON </Empirical:consent>
    <Empirical:config>
    [potentially lots of configuration information text]
    </Empirical:config>
    </root>

This format is easily parsed in javascript using standard xml parsers.  server.js has been revised to do this.

Note that workerid is handled a little differently than previously.  If provided, it is logged server side as before.  If it is not provided, a generic NoID_xxx tag is generated server-side and returned.  So apps no longer need to come up with their own ids if not provided.

Relatedly, the option to 'prompt' for information to be used for participant information (e.g., SONA number) now has to be placed in the URL since this information is needed before server communication starts (specifically, we can no longer wait until seeing the config file to see if a prompt flag is set).  As a result both 'demo' and 'prompt' are reserved tokens for the URL and/or values for the workerid variable.

Data upload will work just as before with the experiment app using the 'report' option to send unparsed text to store in the server.  However, this report will now be wrapped in XML tags for storage as follows:

    <root xmlns:Empirical="https://www.reberlab.org/">
    <Empirical:privatedata> workerid and ip address of client </Empirical:privatedata>
    <Empirical:config> Copy of config file at data collection </Empirical:config>
    <Empirical:datalog> 
    [potentially lots of detailed performance text]
    </Empirical:datalog>
    </root>

Before this revision, some apps tended to include the config file in the data record.  This is no longer necessary (but redundant storage is no big deal).  However, apps should no longer store workerid in the data log so that everything within the Empirical:datalog tags can be shared publicly later.

One of the issues with XML formatting is that everything is supposed to be xml parseable, so a lot of common characters (like ampersand, angle brackets) are reserved.  To avoid problems the config files and datalogs are further wrapped in !CDATA tags.  This could be broken by apps using the close CDATA syntax within their data or config logs.  So don't do that.

Currently, only the Empirical server can mark data as private.  We are tentatively planning to add a /privatereport/' upload option for apps that collect personally identifiable data that needs to be secured.  However, this will also allow for the potential for apps to mistakenly put core data intended to be reportable later into pricate storage, which is a mistake we want to minimize.
