Theas is designed to work with Microsoft SQL (version 2008R2 or later).  More specifically, Theas was designed with the MSSQL-based OpsStream (http://opsstream.com) business process execution system in mind--but Theas can be run with or without OpsStream.

Theoretically, Theas can work with any database environment of your choosing with only minor modification.

Theas directly calls 7 required stored procedures:

1. theas.spInitSession
    * **Purpose:** Get SQL statements needed to run on a new SQL connection (i.e. for a new session) to initialize things. 
    * -> sws.spInitSession
1. theas.spAuthenticateUser
    * **Purpose:** Verify credentials (username/password) for a user login, and if successful establish a new application session. 
    * -> opsstream.spactAuthenticateUser
1. theas.spGetWebResources
    * **Purpose:** Get web resources, such as HTML templates, static HTML blocks, javascript and CSS files, logos, etc.
    * -> opsusr.spapiGetSysWebResources
1. theas.spGetAttachments
    * **Purpose:** Get a specific blob attachments to a data record. 
    * -> opsstream.spgetQuestAttachments
1. theas.spInsFiles
    * **Purpose:** When processing uploaded files, insert the files received from the client browser into a temporary SQL table. After that, a normal stored procedure (such as an APIStoredProc referenced in the web resource record) can take responsibility for processing these and permanently storing them as required.
    * -> sws.spinsFiles2
1. theas.spUpdSessionData
    * **Purpose:** Non-essential, but provides a way to save transitory data to a user session.  (Generally the TheasServer keeps session data in memory as long as the session is active.  Writing session data to the database is needed only if you need session data to survive a TheasServer restart.)
    * -> opsstream.spudSessionData
1. theas.spGetSessionData
    * **Purpose:** Non-essental, but provides a way to retrieve transitory session data stored in the database by theas.spUpdSessionData.
    * -> opsstream.spgetSessionData


All other stored procedures are web resource-specific.  These are created to return data needed by a particular page, process HTTP posted data from a particular page (API StoredProc) or in the case of API AsyncStoredProc to process async (i.e. AJAX) requests from the browser.